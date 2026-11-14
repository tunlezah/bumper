# A. Bumper codebase audit for DEEBOT T9+ (`lhbd50`) support

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Repository: `/home/user/bumper` (fork `tunlezah/bumper`), HEAD `f3115b9`. Nothing under the repository was modified, created or deleted; all experiments ran from the scratchpad with `PYTHONDONTWRITEBYTECODE=1` and a virtualenv outside the repo (`git status --short --ignored` was empty before and after every run).

**Claim markers.** `VERIFIED` = I read the cited lines or ran it here (Python 3.13.18, amqtt 0.12.1, aiohttp 3.14.5, OpenSSL 3.5.9). `INFERRED` = deduced, or a statement about a real T9+/app that only hardware can confirm.

**Simulated bot, not a real one.** Every "probe" result below comes from a paho-mqtt fake bot that connects as `<did>@lhbd50/<resource>`. Nothing here says what a real T9+ sends; it says what Bumper does when something shaped like one connects.

Reproduction scripts (scratchpad, not in the repo): `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/A_work/` — `probe.py` (black-box T9+ probe), `p443.py`, `keepalive.py`, `f02.py`, `static_checks.py`, `routes.py`, `hcopy/tests/harness/test_t9sim.py` (dry-run harness case).

---

## 0. Headline findings

| # | Finding | Status |
|---|---|---|
| H1 | The generic MQTT/JSON path already carries a simulated `lhbd50` bot end to end: CONNECT, DB record, both device lists, `iot/` and `dim/devmanager.do` JSON round trips, `iot/atr` relay. | VERIFIED (probe) |
| H2 | No code branches on device class. Class only selects a row of `EcoVacsHomeProducts`. `lhbd50` and `ucn2xe` are already in the product map and in `productConfigBatch`; they are **absent** from `getConfignetAll` and `getConfigGroups` (app pairing/add-robot lists). | VERIFIED |
| H3 | A client that presents **any** TLS client certificate to MQTT 8883 fails the handshake, and Bumper logs nothing. | VERIFIED (probe) |
| H4 | MQTT on port 443 only works behind the nginx SNI proxy from the compose example. Bumper itself answers an MQTT CONNECT on 443 with `HTTP/1.0 400 Bad Request`. | VERIFIED (probe) |
| H5 | Only MQTT 3.1.1 is accepted. MQTT 3.1 (`MQIsdp`) is closed without CONNACK; MQTT 5 gets CONNACK `0x01`. | VERIFIED (probe) |
| H6 | Payload size is not a problem: 4 MiB bot replies, 300 kB commands and a 500 kB `atr` broadcast all pass. | VERIFIED (probe) |
| H7 | F-02 is a real memory leak that scales with map payloads: every command response stays in the helperbot client's unbounded queue forever (50 × 100 kB replies → 5.0 MB held). | VERIFIED (`f02.py`) |
| H8 | The DB record of a bot is never updated after first sight: reconnecting the same DID with another class/resource/username leaves the old values. | VERIFIED (probe) |
| H9 | The broker never enforces MQTT keep-alive, so a robot that drops off Wi-Fi stays `mqtt_connection: true`. | VERIFIED (`keepalive.py`) |
| H10 | `lg/log.do` (clean logs) is XML-only: it sends `<ctl count="30"/>` to the robot and parses an XML answer. | VERIFIED (code); effect on a T9+ INFERRED |
| H11 | Harness goldens may only be recorded from the **legacy** code (commit `df36bdd`, Python 3.9). Any new route, new static data or changed response therefore needs a legacy golden plus a `golden_changes/` override, a predicate and a `### C-00N` section. This workflow works in this environment. | VERIFIED (ran it) |
| H12 | Baseline: unit suite 98 passed (11.9 s); harness 56 passed (52.7 s modern; 67.2 s against legacy code). | VERIFIED |

---

## 1. Lifecycle of an MQTT robot

### 1.1 Process start and listeners

| Step | What | Where | Status |
|---|---|---|---|
| Config | Env read at import: `BUMPER_LISTEN` (else `gethostbyname(gethostname())`), `BUMPER_ANNOUNCE_IP`, `BUMPER_CA/CERT/KEY`, `BUMPER_DATA/CERTS/LOGS`, `BUMPER_DEBUG`, `LOG_TO_STDOUT` | `bumper/__init__.py:31-59` | VERIFIED |
| Ports | `BUMPER_PORT_MQTT` 8883, `BUMPER_PORT_HTTPS` 443, `BUMPER_PORT_HTTP` 8007, `BUMPER_PORT_XMPP` 5223 | `bumper/__init__.py:208-211` | VERIFIED |
| Auth switch | `use_auth = False` (app clients are never rejected) | `bumper/__init__.py:60` | VERIFIED |
| Plugins | Every importable top-level module named `bumper_*` on `sys.path` (`bumper/plugins/` and `<data_dir>/plugins/` are appended) is imported | `bumper/__init__.py:72-79` | VERIFIED |
| Start order | MQTT broker (awaited) → helperbot → XMPP → wait until helperbot is connected → HTTPS 443 and HTTP 8007 sites → maintenance loop every 5 s | `bumper/__init__.py:246-281` | VERIFIED |
| Same app on both ports | 443 and 8007 serve the **same** aiohttp application (`conf_server.app`); every route exists on both | `bumper/__init__.py:274-276` | VERIFIED |

### 1.2 TLS accept (MQTT, port 8883)

- The TLS socket is an `asyncio.start_server` owned by `BumperBroker`, not amqtt; each connection is handed to amqtt with `Broker.external_connected()` — `bumper/mqttserver.py:313-322`, `347-357`. VERIFIED.
- Context: `tls.server_context(cert, key, request_client_cert=True)` — `bumper/mqttserver.py:308-311`. That is `ssl.create_default_context(Purpose.CLIENT_AUTH)`, the single server cert, minimum TLS 1.0 by default with cipher string `DEFAULT:!aNULL:!eNULL:!MD5:!3DES:!DES:!RC4:!IDEA:!SEED:!aDSS:!SRP:!PSK:@SECLEVEL=0`, and `verify_mode = CERT_OPTIONAL` — `bumper/tls.py:44`, `58-77`. VERIFIED.
- One INFO line per accepted connection on logger `bumper.tls`: `TLS MQTT connection from <ip>:<port>: <version> <cipher>` — `bumper/tls.py:87-97`, called at `bumper/mqttserver.py:348`. VERIFIED.
- No SNI handling and no ALPN: a client offering ALPN `mqtt` gets no ALPN selected and the handshake still completes. VERIFIED (`p443.py`).
- A failed handshake is logged nowhere: it fails before `_bumper_tls_connected` runs, and the `asyncio` logger is set to `CRITICAL + 1` at `bumper/__init__.py:188`. VERIFIED (probe log contains no line for the two failed client-cert handshakes).

### 1.3 MQTT CONNECT and authentication

amqtt requirements before Bumper's plugin runs (`amqtt/mqtt/protocol/broker_handler.py:158-225` in the installed 0.12.1): protocol name must be `MQTT`, protocol level must be 4, client id must be present. VERIFIED.

`BumperMQTTServer_Plugin.authenticate` — `bumper/mqttserver.py:380-456`:

| Client id shape | Branch | Effect | Lines |
|---|---|---|---|
| contains `@`, and the part after `@` contains neither `ecouser` nor `bumper` | **bot** | `bot_add(username, did, class, resource, "eco-ng")`; always authenticated; password ignored | `389-403` |
| `helperbot@bumper/helperbot` | helperbot | authenticated | `411-413` |
| `<userid>@<realm containing ecouser or bumper>/<resource>` | app client | accepted if `check_authcode(userid, password)` **or** `use_auth == False`; `client_add(userid, realm, resource)` | `405-427` |
| anything else with a username | file auth | passlib hash from `<data_dir>/passwd` | `430-439` |
| otherwise | anonymous | only if `allow_anonymous` (default `False`) | `447-454` |

Bot client id format: `{did}@{class}/{resource}`; `username` becomes the stored `name` (logged as "SN"). Log line: `Bumper Authentication Success - Bot - SN: <username> - DID: <did> - Class: <class>` (`mqttserver.py:402`). VERIFIED.

Probe results for odd client ids (VERIFIED):

| Client id | Username | Result |
|---|---|---|
| `E000NOSLASH@lhbd50` (no `/resource`) | `sn` | CONNACK "Not authorized"; `IndexError` logged from `mqttserver.py:399` |
| `E000NOAT` (no `@`) | none | "Not authorized" |
| `E000EMPTYUSER@lhbd50/abcd` | none | accepted; bot stored with `"name": null` |
| `@lhbd50/abcd` | `sn` | accepted; bot stored with `"did": ""` |
| `E000ECOUSERRES@lhbd50/ecouser1` | `sn` | accepted **as an app client**, not a bot (substring test on everything after `@`) |

### 1.4 DB record (TinyDB, `<data_dir>/bumper.db`, table `bots`)

`bot_add(sn, did, devclass, resource, company)` — `bumper/db.py:342-358`; document shape from `VacBotDevice.asdict()` — `bumper/models.py:10-33`. VERIFIED.

| Field | Source | Default |
|---|---|---|
| `class` | client id, between `@` and `/` | `""` |
| `company` | literal `"eco-ng"` for MQTT (`mqttserver.py:400`); `"eco-legacy"` for XMPP (`xmppserver.py:541`) | `""` |
| `did` | client id, before `@` | `""` |
| `name` | MQTT username | `""` |
| `nick` | set later by `SetDeviceNick` / `AddOneDevice` | `""` |
| `resource` | client id, after `/` | `""` |
| `mqtt_connection` | connect/disconnect events | `false` |
| `xmpp_connection` | XMPP server | `false` |

Recorded for a simulated T9+ (VERIFIED, probe):

```json
{"class": "lhbd50", "company": "eco-ng", "did": "8c2b1a7e-1f0d-4a6b-9c3e-5d7f9a1b2c3d",
 "name": "botsn_8c2b1a7e-1f0d-4a6b-9c3e-5d7f9a1b2c3d", "nick": "", "resource": "Xy7z",
 "mqtt_connection": true, "xmpp_connection": false}
```

(The UUID-style DID is my test value, not a claim about real T9+ DIDs.)

- **Insert-only.** `bot_add` writes only when `bot_get(did)` finds nothing (`db.py:350-358`). VERIFIED by probe: reconnecting the same DID as `ucn2xe` / resource `NEWR` / username `othername` left `class: lhbd50`, `resource: Xy7z`, `name: botsn_…`.
- The guard at `db.py:352-354` (`not devclass == "" or "@" not in sn or "tmp" not in sn`) is true for practically any input. VERIFIED (reading).
- Other tables created at open: `users`, `clients`, `tokens`, `oauth` — `db.py:58-62`. VERIFIED.

### 1.5 Connected flag

- `on_broker_client_connected`: `bot_get(<part before @>)` → `bot_set_mqtt(did, True)` — `bumper/mqttserver.py:475-482`. VERIFIED.
- `on_broker_client_disconnected`: `bot_set_mqtt(did, False)` — `mqttserver.py:553-560`. VERIFIED.
- The flag is persisted in the DB and is not reset at startup: I found no code that clears `mqtt_connection` on boot (grep of `bot_set_mqtt` callers: only the two above). VERIFIED by reading; not exercised by a restart test.
- Keep-alive is not enforced (see D-09), so the flag only flips on a clean DISCONNECT or a TCP-level close. VERIFIED.

### 1.6 How an app or client sees the robot

| Call | Request | Response | Where |
|---|---|---|---|
| `POST /api/users/user.do` `{"todo":"GetDeviceList"}` | any body with that `todo` | `{"devices": [<raw bot documents, every bot>], "result": "ok", "todo": "result"}` | `bumper/plugins/bumper_confserver_portal_users.py:91-96` |
| `POST /api/appsvr/app.do` `{"todo":"GetGlobalDeviceList"}` | any body with that `todo` | `{"code": 0, "devices": [...], "ret": "ok", "todo": "result"}`; only bots with `class != ""` **and** a matching `classid` in the product map | `bumper/plugins/bumper_confserver_portal_appsvr.py:39-57`, `bumper/db.py:374-397` |
| `* /api/pim/product/getProductIotMap` | none | `{"code": "0000", "data": EcoVacsHomeProducts}` (85 entries) | `bumper/plugins/bumper_confserver_portal_pim.py:29-35` |
| `POST /api/pim/product/software/config/batch` `{"pids":[...]}` | list of product `_id`s | `{"code": 200, "data": [...], "message": "success"}` | `bumper_confserver_portal_pim.py:77-99` |
| `* /api/dim/devmanager.do` | — | commands only, no listing | `bumper/plugins/bumper_confserver_portal_dim.py:29-73` |

All VERIFIED. Neither list is filtered by user: every bot in the DB is returned to every caller. Login also attaches every bot to the user (`bumper/confserver.py:767-771`), but nothing reads that list back for device listing.

`GetGlobalDeviceList` entry for a simulated T9+ (VERIFIED, probe):

```json
{"class": "lhbd50", "company": "eco-ng", "did": "…", "name": "botsn_…", "nick": "", "resource": "Xy7z",
 "mqtt_connection": true, "xmpp_connection": false,
 "UILogicId": "T9_PRO_G", "ota": true,
 "icon": "https://portal-ww.ecouser.net/api/pim/file/get/603f51243b03f50007b6c2ca",
 "model": "DEEBOT_OZMO_T9PLUS", "pip": "5f88195e6cf8de0008ed7c11", "deviceName": "DEEBOT T9+",
 "materialNo": "110-2010-1001", "product_category": "DEEBOT", "status": 1}
```

- `status` = 1 if `mqtt_connection or xmpp_connection` else 0 — `db.py:393`. VERIFIED.
- `product_category` = `"DEEBOT"` if the product name starts with `DEEBOT`, else `"UNKNOWN"` — `db.py:384`. VERIFIED.
- `updateInfo` and `service` (`jmq`/`mqs` host names) are commented out — `db.py:385-392`. VERIFIED. Whether current apps need them is not determinable here.

### 1.7 How a command travels

```
app --POST /api/iot/devmanager.do--> handler --send_command--> helperbot --PUBLISH QoS0--> broker --> robot
app <------------- JSON ------------ handler <--wait_for_resp-- command_responses <-- broker plugin <-- robot PUBLISH
```

**Request body the handler needs** (keys read at `bumper/mqttserver.py:180-197`): `toId`, `toType`, `toRes`, `cmdName`, `payloadType` (`"j"` or `"x"`), `payload`. `td`, `auth` and the query string are ignored when `toId` is present. VERIFIED.

**Topic published by the helperbot** — `mqttserver.py:180-187`:

```
iot/p2p/{cmdName}/helperbot/bumper/helperbot/{toId}/{toType}/{toRes}/q/{requestid}/{payloadType}
```

- Payload for `"j"`: `json.dumps(payload).encode()` — Python default separators, so the robot receives `{"header": {"pri": "1", …}}` **with spaces** — `mqttserver.py:194-197`. VERIFIED (probe, and golden `mqtt/helperbot_round_trips`). Whether T9+ firmware tolerates the whitespace is INFERRED-unknown.
- Payload for `"x"`: `str(payload).encode()` — `mqttserver.py:189-192`.
- QoS 0, no retain. Any other `payloadType` publishes nothing and still waits the full timeout (VERIFIED: `"b"` → 10.05 s).
- `toType` and `toRes` come from the app's request, not from the DB. A wrong class or resource means the robot never sees it → 10 s timeout (VERIFIED).

**Request id** — `"".join(random.sample(string.ascii_letters, N))`: N = 4 for `iot` (`bumper_confserver_portal_iot.py:32`), N = 6 for `dim` (`…_dim.py:33`) and `lg` (`…_lg.py:29`). VERIFIED.

**Reply topic the robot must use** (12 levels; matched by index, `mqttserver.py:144-145`):

```
iot/p2p/{cmdName}/{did}/{class}/{resource}/helperbot/bumper/helperbot/p/{requestid}/{j|x}
        idx 2      3      4        5          6        7       8      9     10        11
```

- Capture: the broker plugin's `on_broker_message_received` → `handle_helperbot_msg` appends `{"time", "topic", "payload": <utf-8 str>}` to `bumper.mqtt_helperbot.command_responses` when `topic.split("/")[6] == "helperbot"` — `mqttserver.py:490-508`. It does **not** use the helperbot's own subscriptions. VERIFIED.
- Match: `topic[6] == "helperbot" and topic[10] == requestid`; did, class and cmd name are not compared — `mqttserver.py:144-145`. VERIFIED.
- Decode: `json.loads` if `topic[11] == "j"`, else the string — `mqttserver.py:146-149`.
- Polling: `await asyncio.sleep(0.1)` before each scan — `mqttserver.py:140-141`. Measured round trip 0.105–0.107 s (VERIFIED).
- Timeout: `wait_resp_timeout_seconds = 10` — `mqttserver.py:91`. Stored responses expire after `expire_msg_seconds = 10` but are pruned only when another message passes through the broker — `mqttserver.py:92`, `538-550`.

**Success response** (HTTP 200, `application/json; charset=utf-8`) — `mqttserver.py:150`:

```json
{"id": "<requestid>", "ret": "ok", "resp": <parsed JSON object, or the raw string for x>}
```

**Error shapes** (all VERIFIED by probe or golden unless marked):

| Situation | `iot/devmanager.do` | `dim/devmanager.do` |
|---|---|---|
| Robot answers | 200 `{"id","ret":"ok","resp":…}` | same |
| Robot silent (or wrong `toType`/`toRes`) | after 10 s: 200 `{"id":"<4>","errno":500,"ret":"fail","debug":"wait for response timed out"}` | same shape, 6-letter id |
| Bot known, `mqtt_connection` false | **still publishes, waits 10 s**, same timeout body (`…_iot.py:39` checks only `company`) | immediately 200 `{"id":"<6>","errno":"0001","ret":"fail"}` (`…_dim.py:40`, `48-56`) — `errno` is the **string** `"0001"` here, the **int** `500` on `iot` |
| Bot known, `company != "eco-ng"` | immediately the timeout-shaped body (`…_iot.py:47-60`) | immediately `errno "0001"` body |
| `toId` not in DB | **500** `text/plain` `500: Internal Server Error` (`bot` is `None` → `TypeError` → handler returns `None`) | 500 |
| `toId` present, `toType`/`toRes`/`payloadType`/`cmdName` missing | 200 `{}` (`KeyError` caught at `mqttserver.py:206-208`) | 200 `{}` |
| Reply on a `j` topic is not JSON | **immediately** the timeout-shaped body (0.108 s; exception caught at `mqttserver.py:168-175`) | same |
| Reply is not UTF-8 | 10 s timeout (decode fails in the plugin, `mqttserver.py:499-506`) | same |
| Helperbot not connected | `send_command` returns `None` → 200 body `null` (`mqttserver.py:178`, no `else`) — INFERRED from code, not triggered | same |
| No `toId`, `td` = `PollSCResult` | 200 `{"ret":"ok"}` | 200 `{"ret":"ok"}` |
| No `toId`, `td` = `HasUnreadMsg` | 200 `{"ret":"ok","unRead":false}` | same |
| No `toId`, `td` = `PreWifiConfig` | 200 `{"ret":"ok"}` | 500 |
| No `toId`, `td` = `ReceiveShareDevice` | 500 | 200 `{"ret":"ok"}` |
| No `toId`, any other `td` (probed: `GetBrandLogo`, `Unknown`), `{}` , or `toId: ""` | 500 | 500 |
| Malformed JSON body | 500 | 500 |

On the legacy stack the 500s were dropped connections (CHANGES.md C-001).

**`POST /api/lg/log.do`** — `bumper/plugins/bumper_confserver_portal_lg.py:28-105`. Fills `cmdName` from `td`, `toId` from `did`, `toType`/`toRes` from the DB, `payloadType` `"x"`; for `td == "GetCleanLogs"` sends payload `<ctl count="30"/>` on `iot/p2p/GetCleanLogs/helperbot/bumper/helperbot/{did}/{class}/{res}/q/<6>/x`, then `ET.fromstring(retcmd["resp"])` and maps `<CleanSt s a l t>` to `{"ts","area","last","cleanType"}`. Any failure → 200 `{"id","errno":"0001","ret":"fail"}`. VERIFIED. A robot that does not answer that XML command makes every clean-log request block 10 s and then fail (INFERRED for a T9+).

**App talking to the robot directly over MQTT** (no helperbot): works, the broker simply relays. Probe published `iot/p2p/getInfo/fuid_tmpuser/ecouser/T9APP0001/{did}/lhbd50/{res}/q/AbCd/j` and received the bot's answer on `iot/p2p/getInfo/{did}/lhbd50/{res}/fuid_tmpuser/ecouser/T9APP0001/p/AbCd/j`. VERIFIED. There are no topic ACLs: any authenticated client may publish or subscribe to anything.

### 1.8 `iot/atr/...` broadcasts

- Topic shape seen in tests and goldens: `iot/atr/{name}/{did}/{class}/{resource}/{j|x}`.
- Bumper's only own action is logging: `iot/atr/errors/...` → logger `boterror` at ERROR; any other `atr` → logger `helperbot` at DEBUG — `mqttserver.py:516-529`. VERIFIED.
- Delivery to apps is plain broker fan-out to whoever subscribed. Probe (VERIFIED): a bot publish of `iot/atr/onBattery/{did}/lhbd50/{res}/j` at QoS 0 and at QoS 1 reached subscribers of `iot/atr/+/{did}/lhbd50/{res}/+`, `iot/atr/#`, and a QoS 1 subscriber of `iot/atr/+/{did}/lhbd50/{res}/j`. A 500 kB `onMinorMap` broadcast arrived intact (512,038 bytes).
- No HTTP endpoint exposes `atr` data; nothing is stored.

---

## 2. Everything model- or class-specific

### 2.1 Product IoT map — `bumper/models.py:119-1737`

Header comment: `# EcoVacs Home Product IOT Map - 2021-04-15` (`models.py:119-120`). 85 entries, no duplicate `classid`, every entry has the same nine `product` keys. VERIFIED (parsed with `ast.literal_eval`).

**T9+ entry, `bumper/models.py:1471-1489`** (VERIFIED, exact):

```python
{
    "classid": "lhbd50",
    "product": {
        "_id": "5f88195e6cf8de0008ed7c11",
        "materialNo": "110-2010-1001",
        "name": "DEEBOT T9+",
        "icon": "603f51243b03f50007b6c2ca",
        "model": "DEEBOT_OZMO_T9PLUS",
        "UILogicId": "T9_PRO_G",
        "ota": True,
        "supportType": {"share": True, "tmjl": False, "assistant": True, "alexa": True},
        "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f51243b03f50007b6c2ca"
    }
},
```

**T9 entry, `bumper/models.py:1490-1508`** (VERIFIED, exact):

```python
{
    "classid": "ucn2xe",
    "product": {
        "_id": "5f8819156cf8de0008ed7c0d",
        "materialNo": "110-2010-0301",
        "name": "DEEBOT T9",
        "icon": "603f510e3b03f50007b6c2c9",
        "model": "DEEBOT_OZMO_T9",
        "UILogicId": "T9_PRO_G",
        "ota": True,
        "supportType": {"share": True, "tmjl": False, "assistant": True, "alexa": True},
        "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f510e3b03f50007b6c2c9"
    }
},
```

`T9_PRO_G` is used by exactly these two entries. Other 950-family `UILogicId` values present: `DX_9G` (OZMO 950 `yna5xi`, OZMO T5), `DT_8G`, `DX_AIG`, `DT_8SE_G`, `T5_SE_G`, `T5_SE_G_DTOF`, `N8_PLUS`. VERIFIED.

### 2.2 Static pim data — `bumper/plugins/bumper_confserver_portal_pim.py`

| Data | Lines | Contents | T9 / T9+ |
|---|---|---|---|
| `confignetAllResponse` | `107-1563` | 35 entries; `smartType` ∈ `MQ_AP`, `SPA`, `HK_AP`; newest model is OZMO 950 (`mid` `yna5xi`, line 905) | **absent** |
| `configGroupsResponse` | `1565-2709` | 2 groups ("DEEBOT OZMO" 9 robots, "DEEBOT" 15 robots), newest is OZMO 950 (line 1778) | **absent** |
| `productConfigBatch` | `2711-2880` | 14 pids, each `{"supported": {"tmallstand": False, "video": …, "battery": True, "clean": True, "charge": True}}` | T9+ pid at **line 2845**, T9 pid at **line 2857**, both `video: False` |
| `getErrDetail` | `65-75` | always `{"code": -1, "data": [], "msg": "This errcode's detail is not exists"}` | n/a |

All VERIFIED. `confignetAll`/`configGroups` feed the app's "add a robot" flow, so a T9+ cannot be picked there. Whether pairing a T9+ through the app needs these lists is not determinable here.

**Bug pinned by a golden:** `handle_product_config_batch` uses `continue` inside the inner loop, so a known pid is returned **twice** — once with its `cfg`, once as `{"cfg": {}, "pid": …}` — `bumper_confserver_portal_pim.py:81-92`. VERIFIED for the T9+ pid (probe) and pinned by golden `http/06_portal_static_endpoints` (step name "known pid is listed twice, unknown once").

### 2.3 Icons

`* /api/pim/file/get/{id}` and `* /upload/global/{year}/{month}/{day}/{fileid}` ignore the id and always return `bumper/web/images/robotvac_image.jpg` (146,879 bytes, `image/jpeg`) — `bumper_confserver_portal_pim.py:40-44`, `bumper_confserver_upload_global.py:29-33`. VERIFIED. The `iconUrl` values are absolute `https://portal-ww.ecouser.net/...` URLs, so they reach Bumper only through the DNS override.

### 2.4 Code that branches on class, company or payload type (complete list)

| Where | Branch |
|---|---|
| `bumper/mqttserver.py:389-403` | bot vs. app client, by substring `ecouser`/`bumper` after `@`; MQTT bots get `company = "eco-ng"` |
| `bumper/xmppserver.py:540-541` | XMPP bots get `company = "eco-legacy"`, resource `"atom"` |
| `bumper/plugins/bumper_confserver_portal_iot.py:39` | forward only if `company == "eco-ng"` |
| `bumper/plugins/bumper_confserver_portal_dim.py:40` | forward only if `company == "eco-ng"` **and** `mqtt_connection == True` |
| `bumper/plugins/bumper_confserver_portal_lg.py:62` | forward only if `company == "eco-ng"` |
| `bumper/plugins/bumper_confserver_portal_appsvr.py:43` | skip bots with `class == ""` |
| `bumper/db.py:375-376` | product lookup by `classid == bot["class"]`; no match → bot omitted from `GetGlobalDeviceList` |
| `bumper/mqttserver.py:189-197` | payload encoding by `payloadType` `x` / `j` |
| `bumper/mqttserver.py:146-149` | response decoding by last topic level `j` / other |
| `bumper/web/templates/home.jinja2:157` | status page shows `company` |

VERIFIED by grep for `company`, `eco-ng`, `"class"`, `devclass`, `payloadType`, `toType` across `bumper/`. There is no per-class command table, no capability table and no class-specific response rewriting anywhere.

### 2.5 Host names Bumper hands out

`* /api/appsvr/service/list` returns fixed EU names: `account: users-base.ecouser.net`, `jmq: jmq-ngiot-eu.ecouser.net`, `lb: lbo.ecouser.net`, `magw: api-app.ecouser.net`, `msgcloud: msg-eu.ecouser.net:5223`, `ngiotLb: jmq-ngiot-eu.ecouser.net`, `rop: api-rop.ecouser.net` — `bumper_confserver_portal_appsvr.py:172-180`. The real sub-sub-domain names are commented out with the note that the certificate was not valid for them (`160-170`). VERIFIED.

`lookup.do` / `users.do FindBest` announce only XMPP (`EcoMsgNew` → `bumper_announce_ip:5223`) and a hard-coded Ecovacs OTA address (`EcoUpdate` → `47.88.66.164:8005`) — `bumper/confserver.py:452-478`, `bumper_confserver_portal_users.py:40-66`. VERIFIED. Bumper never tells an MQTT robot where the broker is; the robot finds it by DNS.

---

## 3. Latent defects and limitations

### 3.1 Defect list

| ID | Defect / limitation | Evidence | Status |
|---|---|---|---|
| D-01 | **Client certificates break the MQTT handshake.** `CERT_OPTIONAL` with an empty trust store (`cert_store_stats()` = 0 CAs: `create_default_context(CLIENT_AUTH)` loads no default CAs). A client presenting even a Bumper-CA-signed cert fails: TLS 1.2 `UNEXPECTED_EOF_WHILE_READING`, TLS 1.3 `BrokenPipeError`. The docstring at `bumper/tls.py:61-63` ("verified against the system CAs") does not match. Legacy hbmqtt did the same (`cafile=None`, `CERT_OPTIONAL`). Pinned by `tests/test_tls.py:103-104`. | `tls.py:66`, `75-76`; probe | VERIFIED. Whether a T9+ presents one: unknown |
| D-02 | **Failed TLS handshakes are invisible** (no log line at any level). | `__init__.py:188`; probe log | VERIFIED |
| D-03 | **MQTT on 443 needs the nginx SNI proxy.** Direct MQTT CONNECT to Bumper's 443 → `HTTP/1.0 400 Bad Request`. `docker run` from the README and running from source have no proxy. | `__init__.py:250`, `275`; `p443.py`; `docs/How_It_Works.md:72` | VERIFIED |
| D-04 | **MQTT 3.1.1 only.** `MQIsdp` → closed, no CONNACK, log `Incorrect protocol name: "MQIsdp"`. MQTT 5 → CONNACK `20 02 00 01`. | amqtt `broker_handler.py:190-205`; probe | VERIFIED |
| D-05 | **DHE-only and ECDSA-only TLS 1.2 clients fail** although DHE suites are listed: no DH parameters are loaded and the cert is RSA. Accepted: TLS 1.3 suites, `ECDHE-RSA-*`, static-RSA `AES*-SHA/GCM`. `3DES`/`RC4` are excluded. | `p443.py` | VERIFIED |
| D-06 | **F-02 memory leak.** The helperbot subscribes to `iot/p2p/+/+/+/+/helperbot/bumper/helperbot/+/+/+` (`mqttserver.py:111-117`) and never reads; amqtt queues each match in an unbounded `asyncio.Queue`. 50 × 100 kB replies → qsize 50, 5,001,900 bytes held. `iot/p2p/+` and `iot/atr/+` now match nothing (C-007). | `f02.py`; CHANGES.md F-02 | VERIFIED |
| D-07 | **Bot record never refreshed** (class, resource, name). A changed resource leaves `GetDeviceList` advertising the stale one, and apps copy it into `toRes`. | `db.py:350-358`; probe | VERIFIED; whether a T9+ ever changes resource: unknown |
| D-08 | **`iot/devmanager.do` ignores `mqtt_connection`**: commands to an offline robot block 10 s (10.05 s measured). `dim/` returns immediately. | `…_iot.py:39` vs `…_dim.py:40`; probe | VERIFIED |
| D-09 | **Keep-alive not enforced.** A client with keep-alive 2 s that goes silent is still connected after 30 s (`handle_read_timeout` is a no-op in amqtt's broker handler). Offline robots stay `mqtt_connection: true`, which feeds D-08. | amqtt `broker_handler.py:86-87`; `keepalive.py` | VERIFIED |
| D-10 | **`lg/log.do` is XML-only** and asks the robot itself for logs. | `…_lg.py:51-58`, `70-86` | VERIFIED (code) |
| D-11 | **Unknown `td` without `toId` → 500**, and the two devmanager endpoints accept different `td` sets (see §1.7). | `…_iot.py:62-74`, `…_dim.py:58-70`; probe | VERIFIED |
| D-12 | **Unknown `toId` → 500** instead of a JSON error. | `…_iot.py:38-39`; golden `http/09` | VERIFIED |
| D-13 | **Invalid-JSON reply is reported as a timeout**, immediately, and the bad message stays queued until pruned. | `mqttserver.py:147`, `168-175`; probe | VERIFIED |
| D-14 | **Any client can answer any pending request**: matching uses only the request id. | `mqttserver.py:144-145` | VERIFIED |
| D-15 | **`handle_helperbot_msg` raises `IndexError` for topics with fewer than 7 levels** (`split("/")[6]`). amqtt swallows it (traceback printed only at DEBUG); relay and later commands are unaffected, but response pruning is skipped for that message. | `mqttserver.py:495`; amqtt `manager.py:315-323`; probe (`a/b`, `iot/cfg/<did>`) | VERIFIED |
| D-16 | **Commands are sent with Python-style JSON whitespace.** Pinned by golden `mqtt/helperbot_round_trips`. | `mqttserver.py:196` | VERIFIED; impact on T9+ unknown |
| D-17 | **Product config batch duplicates known pids.** | §2.2 | VERIFIED |
| D-18 | **`GetGlobalDeviceList` breaks for everyone if one bot document lacks `class`** (`SetDeviceNick`/`AddOneDevice` for an unknown DID upserts such a document; not removable over HTTP). | `…_appsvr.py:42-43`, `db.py:409-412`; golden `http/13`; CHANGES.md F-08 | VERIFIED |
| D-19 | **No topic ACLs, no auth for bots or apps** (`use_auth = False`). | `__init__.py:60`; CHANGES.md F-07 | VERIFIED |
| D-20 | **Request bodies over 1 MiB are refused** (aiohttp default `client_max_size` 1,048,576; `request.text()` enforces it). Robot → app replies are not limited. | aiohttp default; `confserver.py:56` passes no limit | VERIFIED (default read); not triggered |
| D-21 | **Every JSON response is re-parsed and stringified for logging even with debug off** (`json.loads(response.body)` in the middleware). 4 MiB reply still took 0.196 s. | `confserver.py:264-267` | VERIFIED |
| D-22 | **Helperbot gives up after 20 reconnect attempts**; then every command returns `null` until "Restart Helperbot" on the status page. | `mqttserver.py:104`, `178` | VERIFIED (config), outcome INFERRED |
| D-23 | **A resource containing `ecouser` or `bumper` turns a bot into an app client.** | `mqttserver.py:391-393`; probe | VERIFIED |
| D-24 | **SAN list covers only the EU data-centre sub-domain** (§3.3). | `create_certs/Bumper_SAN.txt` | VERIFIED |
| D-25 | **nginx example sends unknown host names and SNI-less connections to MQTT** (§3.4). | `example/docker-compose/nginx/nginx.conf:10-19` | VERIFIED (regex evaluated in Python) |
| D-26 | **Timestamps off by the server's UTC offset** (F-01), **certificates valid 2 years and never renewed** (F-05), **silent bind failures** (F-06), **`shutdown()` does not stop the web servers** (F-04). | CHANGES.md `306-382` | VERIFIED (documented there) |

What did **not** turn out to be a problem (all VERIFIED by probe): large payloads (H6); replies published at QoS 1 or 2; 20 concurrent commands (all matched, 0.142 s); a DID containing hyphens; SNI present or absent on 8883; ALPN offered.

On C-007: with amqtt, `+` matches exactly one level and `#` works. CHANGES.md `231-234` says the legacy matcher did not match levels containing `-` or `.`; that only matters if a golden is recorded from the legacy code with such a level under a `+` (INFERRED from that text, not re-tested).

### 3.2 Every HTTP route Bumper serves

57 route entries, 51 distinct paths (VERIFIED by walking the frozen aiohttp router, `routes.py`). All are served on **both** 443 (TLS) and 8007 (plain). Method `*` = any method. `<P7>` = `/private/{country}/{language}/{devid}/{apptype}/{appversion}/{devtype}/{aid}`.

Prefixes are fixed at `bumper/confserver.py:74-85`: `/v1/`, `/v2/`, `/api/`, `/upload/`. A plugin joins one with `plugin_type = "sub_api"` + `sub_api` ∈ `api_v1`, `api_v2`, `portal_api`, `upload_api`; a path outside those four needs `plugin_type = "app"` with `path_prefix` and its own `web.Application` (`confserver.py:88-100`), a new entry in `apis`, or a root route at `confserver.py:62-71`.

| Method | Path | Handler | Source | Answer |
|---|---|---|---|---|
| GET, HEAD | `/` | `ConfServer.handle_base` | `bumper/confserver.py:172` | HTML status page |
| GET, HEAD | `/bot/remove/{did}` | `handle_RemoveBot` | `confserver.py:341` | `{"status": "successfully removed bot"}` |
| GET, HEAD | `/client/remove/{resource}` | `handle_RemoveClient` | `confserver.py:354` | `{"status": "successfully removed client"}` |
| GET, HEAD | `/restart_{service}` | `handle_RestartService` | `confserver.py:317` | `Helperbot` / `MQTTServer` / `XMPPServer` → `{"status": "complete"}` |
| POST | `/lookup.do` | `handle_lookup` | `confserver.py:438` | `FindBest`: `EcoMsgNew`, `EcoUpdate` |
| POST | `/newauth.do` | `handle_newauth` | `confserver.py:485` | echoes `itToken` as `authCode` |
| * | `/v1/global/auth/getAuthCode` | `ConfServer_AuthHandler.get_AuthCode` | `confserver.py:617` | auth code |
| * | `/v1<P7>/user/login` | `ConfServer_AuthHandler.login` | `confserver.py:545` | login envelope |
| * | `/v1<P7>/user/checkLogin` | `…login` | `confserver.py:545` | login envelope |
| * | `/v1<P7>/user/getAuthCode` | `…get_AuthCode` | `confserver.py:617` | auth code |
| * | `/v1<P7>/user/logout` | `…logout` | `confserver.py:872` | success envelope |
| * | `/v1<P7>/user/getUserAccountInfo` | `…getUserAccountInfo` | `confserver.py:804` | account info |
| * | `/v1<P7>/user/checkAgreement` | `v1_private_user.handle_checkAgreement` | `bumper/plugins/bumper_confserver_v1_private_user.py:43` | agreements |
| * | `/v1<P7>/user/checkAgreementBatch` | same | `…_v1_private_user.py:43` | agreements |
| * | `/v1<P7>/user/getUserMenuInfo` | `handle_getUserMenuInfo` | `…_v1_private_user.py:82` | 4 menu items |
| * | `/v1<P7>/user/changeArea` | `handle_changeArea` | `…_v1_private_user.py:151` | `isNeedReLogin: "N"` |
| * | `/v1<P7>/user/queryChangeArea` | same | `…_v1_private_user.py:151` | same |
| * | `/v1<P7>/user/acceptAgreementBatch` | `handle_acceptAgreementBatch` | `…_v1_private_user.py:168` | success envelope |
| * | `/v1<P7>/common/checkAPPVersion` | `handle_checkAPPVersion` | `…_v1_private_common.py:54` | no update |
| * | `/v1<P7>/common/checkVersion` | `handle_checkVersion` | `…_v1_private_common.py:32` | no update |
| * | `/v1<P7>/common/uploadDeviceInfo` | `handle_uploadDeviceInfo` | `…_v1_private_common.py:79` | success envelope |
| * | `/v1<P7>/common/getSystemReminder` | `handle_getSystemReminder` | `…_v1_private_common.py:94` | flags `N` |
| * | `/v1<P7>/common/getConfig` | `handle_getConfig` | `…_v1_private_common.py:116` | every requested key → `"Y"`; needs `?keys=` |
| * | `/v1<P7>/common/getAreas` | `handle_getAreas` | `…_v1_private_common.py:138` | `AREA_LIST` |
| * | `/v1<P7>/common/getAgreementURLBatch` | `handle_getAgreementURLBatch` | `…_v1_private_common.py:153` | 2 agreements |
| * | `/v1<P7>/common/getTimestamp` | `handle_getTimestamp` | `…_v1_private_common.py:185` | timestamp |
| * | `/v1<P7>/ad/getAdByPositionType` | `handle_getAdByPositionType` | `…_v1_private_ad.py:28` | `data: null` |
| * | `/v1<P7>/ad/getBootScreen` | `handle_getBootScreen` | `…_v1_private_ad.py:43` | `data: null` |
| * | `/v1<P7>/campaign/homePageAlert` | `handle_homePageAlert` | `…_v1_private_campaign.py:28` | no campaign |
| * | `/v1<P7>/message/hasUnreadMsg` | `handle_hasUnreadMessage` | `…_v1_private_message.py:29` | `data: "N"` |
| * | `/v1<P7>/message/getMsgList` | `handle_getMsgList` | `…_v1_private_message.py:44` | empty list |
| * | `/v1<P7>/shop/getCnWapShopConfig` | `handle_getCnWapShopConfig` | `…_v1_private_shop.py:28` | shop off |
| * | `/v1<P7>/userSetting/getSuggestionSetting` | `handle_getSuggestionSetting` | `…_v1_private_userSetting.py:24` | 3 settings |
| * | `/v2<P7>/user/checkLogin` | `ConfServer_AuthHandler.login` | `confserver.py:545` | login envelope |
| * | `/api/appsvr/app.do` | `handle_appsvr_app` | `…_portal_appsvr.py:25` | only `GetGlobalDeviceList`; everything else `{"result":"fail","todo":"result"}` |
| * | `/api/appsvr/service/list` | `handle_appsvr_service_list` | `…_portal_appsvr.py:158` | §2.5 |
| * | `/api/appsvr/oauth_callback` | `handle_appsvr_oauth_callback` | `…_portal_appsvr.py:194` | OAuth grant; needs `?code=` |
| * | `/api/dim/devmanager.do` | `handle_dim_devmanager` | `…_portal_dim.py:29` | §1.7 |
| * | `/api/iot/devmanager.do` | `handle_devmanager_botcommand` | `…_portal_iot.py:28` | §1.7 |
| * | `/api/lg/log.do` | `handle_lg_log` | `…_portal_lg.py:28` | §1.7 |
| * | `/api/ecms/app/ad/res` | `handle_ad_res` | `…_portal_ecms.py:23` | `{"code":0,"data":[],"message":"success","success":true}` |
| * | `/api/neng/message/hasUnreadMsg` | `handle_neng_hasUnreadMessage` | `…_portal_neng.py:29` | `{"code":0,"data":{"hasUnRead":true}}` |
| * | `/api/neng/message/getShareMsgs` | `handle_neng_getShareMsgs` | `…_portal_neng.py:38` | empty |
| * | `/api/neng/message/getlist` | `handle_neng_getlist` | `…_portal_neng.py:70` | empty |
| * | `/api/pim/product/getProductIotMap` | `handle_getProductIotMap` | `…_portal_pim.py:29` | §2.1 |
| * | `/api/pim/file/get/{id}` | `handle_pimFile` | `…_portal_pim.py:40` | generic JPEG |
| * | `/api/pim/product/getConfignetAll` | `handle_getConfignetAll` | `…_portal_pim.py:49` | §2.2 |
| * | `/api/pim/product/getConfigGroups` | `handle_getConfigGroups` | `…_portal_pim.py:57` | §2.2 |
| * | `/api/pim/dictionary/getErrDetail` | `handle_getErrDetail` | `…_portal_pim.py:65` | fixed `code: -1` |
| * | `/api/pim/product/software/config/batch` | `handle_product_config_batch` | `…_portal_pim.py:77` | §2.2 |
| * | `/api/rapp/sds/user/data/map/get` | `api_rapp.handle_map_get` | `…_portal_rapp.py:21` | `{"code":0,"data":{"data":{"name":"My Home"},"tag":null},"message":"success"}` |
| * | `/api/users/user.do` | `handle_usersapi` | `…_portal_users.py:27` | `FindBest`, `loginByItToken`, `GetDeviceList`, `SetDeviceNick`, `AddOneDevice`, `DeleteOneDevice`; GET or unknown → `{"result":"fail","todo":"result"}` |
| * | `/upload/global/{year}/{month}/{day}/{fileid}` | `handle_upload_global_file` | `…_upload_global.py:29` | generic JPEG |

Anything else: `404` `text/plain; charset=utf-8` `404: Not Found`; wrong method on the root routes: `405: Method Not Allowed` (golden `http/12`). VERIFIED.

**Probed and answered 404** (VERIFIED as Bumper's answer). These paths are a candidate list written from my memory of later Bumper forks and app traffic; none is confirmed here as something a T9+ or its app actually calls — diff them against the other agents' lists.

```
/api/appsvr/app/config            /api/appsvr/improve               /api/appsvr/improve/accept
/api/appsvr/improve/user/accept   /api/appsvr/notice/home           /api/appsvr/ota/firmware
/api/appsvr/device/blacklist/check /api/appsvr/akvs/start_watch     /api/dln/api/log/clean_result/list
/api/ecms/app/element/hint        /api/ecms/app/resources           /api/ecms/app/push/event
/api/ecms/file/get/{id}           /api/homed/home/list              /api/homed/device/move
/api/homed/member/list            /api/lg/image/{id}                /api/neng/message/read
/api/neng/v2/message/push         /api/neng/v3/message/pushStatus   /api/neng/v3/product/msg/tabs
/api/neng/v3/shareMsg/hasUnreadMsg /api/neng/message/getTopicConfig /api/pim/voice/get
/api/ota/products/wukong/class/lhbd50/firmware/latest.json          /api/pim/voice/getLanuages
/api/pim/consumable/getPurchaseUrl /api/pim/product/getShareInfo    /api/pim/api/pim/file/get/{id}
/api/rapp/sds/user/data/del       /api/sds/baidu/audio/getcred      /api/basis/dc/get-by-area
/api/microservice-recomend/userReminderResult/
/v1<P7>/common/getBottomNavigateInfoList   /v1<P7>/common/getAboutBriefItem
/v1<P7>/common/getCurrentAreaSupportServiceInfo  /v1<P7>/common/getUserConfig  /v1<P7>/common/report
/v1<P7>/user/getMyUserMenuInfo    /v1<P7>/help/getHelpIndex         /v1<P7>/osmall/index/getBannerList
/v1<P7>/osmall/proxy/v2/web/payment-icon/index
/v2<P7>/user/login                /v2<P7>/member/getExpByScene      /v2<P7>/userSetting/getMsgReceiveSetting
/v3/common/getBottomNavigateInfoList  /v3<P7>/common/getBottomNavigateInfoList
/v1/agreement/getUserAcceptInfo   /data_collect/upload/generalData  /config/Android.conf
/sa                               /list/routine/Android             /app/dln/api/log/clean_result/list
```

### 3.3 Certificate SANs

`create_certs/Bumper_SAN.txt` (10 lines, VERIFIED): `ecovacs.com`, `*.ecovacs.com`, `ecouser.net`, `*.ecouser.net`, `ecovacs.net`, `*.ecovacs.net`, `*.ww.ecouser.net`, `*.dc-eu.ww.ecouser.net`, `*.dc.ww.ecouser.net`, `*.area.ww.ecouser.net`. `create_certs` adds the machine's host name, `localhost` and every interface IP (`create_certs/src/create_certs.go:146-188`). A wildcard covers exactly one label.

| Host name | Covered by |
|---|---|
| `portal-ww.ecouser.net`, `mq-ww.ecouser.net`, `lbo.ecouser.net`, `jmq-ngiot-eu.ecouser.net`, `api-app.ecouser.net` | `*.ecouser.net` |
| `api-app.ww.ecouser.net` | `*.ww.ecouser.net` |
| `jmq-ngiot-{eu,na,as,ww}.dc.ww.ecouser.net` | `*.dc.ww.ecouser.net` |
| `jmq-ngiot-eu.area.ww.ecouser.net` | `*.area.ww.ecouser.net` |
| `api-ngiot.dc-eu.ww.ecouser.net`, `api-app.dc-eu.ww.ecouser.net`, `users-base.dc-eu.ww.ecouser.net`, `api-rop.dc-eu.ww.ecouser.net`, `portal.dc-eu.ww.ecouser.net` | `*.dc-eu.ww.ecouser.net` |
| `gl-eu-api.ecovacs.com`, `eco-eu-api.ecovacs.com`, `recommender.ecovacs.com`, `bigdata-europe.ecovacs.com` | `*.ecovacs.com` |
| `api-ngiot.dc-na.ww.ecouser.net`, `api-ngiot.dc-as.ww.ecouser.net`, `api-app.dc-na.ww.ecouser.net`, `users-base.dc-na.ww.ecouser.net`, `portal.dc-na.ww.ecouser.net` (any `dc-<region>` other than `eu`) | **NOT COVERED** |
| `*.cn.ecouser.net`, `ecovacs.cn` | **NOT COVERED** |

VERIFIED by matching against the file. Which of these names a T9+ really uses, and whether it checks the host name at all, is for the other agents.

Related facts (VERIFIED): CA and server keys are RSA 2048, signed `sha256WithRSAEncryption`, both valid 2 years, fixed serials 1653/1658 (`create_certs.go:88-98`, `167`, `192-201`). Re-running `create_certs` makes a **new CA** (`docs/Create_Certs.md:54`), so adding a SAN with that tool forces every device to re-trust. The SAN list is duplicated twice in `docs/Create_Certs.md:134-143` and `166-175`. `tests/test_certs/bumper.crt` has an older, shorter SAN set (no `*.ww…` names) and expires 2029-06-06; the harness disables host-name checks.

### 3.4 nginx SNI proxy — `example/docker-compose/nginx/nginx.conf`

```
~^.*(mq).*\.eco(vacs|user)\.(net|com)$    8883;     # line 12
~^.*eco(vacs|user)\.(net|com)$            443;      # line 15
default                                   8883;     # line 18  (also: no SNI)
```

Listens on 443 (`ssl_preread on`), 5223, 8007, 8883 (lines 21-40). VERIFIED. Evaluated in Python: `mq-*.ecouser.net` and every `jmq-ngiot-*` name → 8883; `portal-*`, `api-ngiot.*`, `api-app.*`, `*.ecovacs.com` → 443; **no SNI, an IP literal, or any other TLD (e.g. `ecovacs.cn`) → 8883**. So an HTTPS client that sends no SNI lands on the MQTT broker. The proxy does not pass the client address, so Bumper's TLS log lines show the proxy's IP (`docs/Docker.md:124-125`).

### 3.5 TLS versions and ciphers offered (default policy)

VERIFIED (`static_checks.py`, OpenSSL 3.5.9): minimum TLS 1.0, no maximum, security level 0, 30 suites — TLS 1.3: `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`, `TLS_AES_128_GCM_SHA256`; TLS 1.2: ECDHE/DHE with AES-GCM, CHACHA20, AES-CBC-SHA256/384, plus static-RSA `AES256-GCM-SHA384`, `AES128-GCM-SHA256`, `AES256-SHA256`, `AES128-SHA256`; TLS 1.0/1.1: `ECDHE-RSA-AES256-SHA`, `ECDHE-RSA-AES128-SHA`, `AES256-SHA`, `AES128-SHA` (and DHE/ECDSA variants that cannot actually be negotiated, D-05). With `BUMPER_TLS_MIN_VERSION=TLSv1_2`: 17 suites, security level 2. Harness golden `tls_matrix` (with override C-004) pins "accepted" for TLS 1.0–1.3 on https, mqtt and xmpp.

---

## 4. Testing and change conventions a T9+ change must follow

### 4.1 Unit tests (`tests/`, 98 tests)

- Config in `pyproject.toml:54-70`: `testpaths = ["tests"]`, `--ignore=tests/harness -p no:cacheprovider`, `asyncio_mode = "auto"` (plain `async def test_…`, no decorators).
- `tests/conftest.py`: sets `BUMPER_*` env to the test certs and a temp dir **before** importing `bumper` (`27-35`); autouse fixture `isolated_bumper` gives every test a fresh DB and restores 18 module globals (`39-70`); fixtures `free_port` (`73-82`) and `log_capture` (`124-137`, used as `with log_capture("helperbot") as l: … l.check_present((logger, level, message))`).
- HTTP handlers: `client = await aiohttp_client(create_app())` and, for commands, `bumper.mqtt_helperbot.send_command = mock.MagicMock(return_value=async_return({...}))` — `tests/test_confserver.py:17-30`, `888-941`.
- MQTT: a real broker on a free port, `bumper.MQTTServer(addr, password_file="tests/passwd")` (relative path — run pytest from the repo root), helperbot started, then `wait_logged(...)` — `tests/test_mqttserver.py:28-44`, `217-358`. `wait_resp_timeout_seconds` is lowered to 0.1–0.2 in tests.
- amqtt assumptions are pinned in `tests/test_mqtt_compat.py`; TLS policy in `tests/test_tls.py`.
- **`.gitignore:15-23` tracks only** `tests/test*`, `tests/test_certs`, `tests/pytest.ini`, `tests/passwd*`, `tests/conftest.py` and `tests/harness/`. A new `tests/fixtures/…` or `tests/helpers.py` would be silently untracked.

### 4.2 Warnings gate

- `pyproject.toml:67-70`: `error::DeprecationWarning:bumper` and `error::PendingDeprecationWarning:bumper` (regex at the start of the module name, so it covers `bumper.*` and the `bumper_*` plugins); checked by `tests/test_warnings_gate.py`.
- CI runs the unit suite with `-W error::DeprecationWarning -W error::PendingDeprecationWarning` for **all** modules (`.github/workflows/ci.yml:54`) and the harness with `BUMPER_HARNESS_SERVER_WARNINGS=error` (`ci.yml:56-58`, implemented in `tests/harness/launch_bumper.py:28-35`).

### 4.3 CI (`.github/workflows/ci.yml`)

| Job | What | Lines |
|---|---|---|
| `removed-apis` | `grep -rnE 'pkg_resources\|hbmqtt\|get_event_loop\|datetime\.utcnow\|loop=' bumper/` must find nothing. **The substring `loop=` anywhere under `bumper/` fails CI**, including comments, strings and static data. | `26-36` |
| `test` | matrix Python 3.12, 3.13, 3.14, 3.15; `uv sync --frozen`; unit tests; harness (modern profile) | `38-58` |
| `legacy-harness` | checks out `df36bdd…` into `legacy/`, Python 3.9 + legacy pins + `pytest>=8.3,<8.4` + `paho-mqtt`, runs the **current** harness with `BUMPER_HARNESS_SRC=legacy BUMPER_HARNESS_PROFILE=legacy` | `60-83` |
| `docker` | needs the three above; builds amd64, runs `scripts/docker-smoke.sh` (harness against the container, `BUMPER_HARNESS_TARGET=host`), builds amd64+arm64, pushes on the default branch and `v*` tags | `85-148` |

Consequences (VERIFIED by reading):

- Harness code must run on **Python 3.9** and use only stdlib + paho-mqtt.
- Harness tests must also pass in `host` mode against a container: fresh instance, `TZ=BHT-3`, `tests/passwd` as `passwd`, the container's own CA.
- CI pins uv 0.13.7 (`ci.yml:21`); this machine has uv 0.11.32, which installed from the lock fine, but re-locking here may rewrite `uv.lock` differently.
- The image copies only `bumper/` plus `create_certs` (`Dockerfile:48-53`); runtime data files must live under `bumper/`.

### 4.4 Characterisation harness (`tests/harness/`, 56 tests)

One Bumper subprocess per session (`conftest.py:24-34`), free ports, temp data dir, test certs, `TZ=BHT-3` (`harnesslib/target.py:81-125`, `harnesslib/config.py:74`). Files run alphabetically: `test_golden_changes` (16), `test_http_golden` (13), `test_mqtt` (10), `test_restart` (1), `test_route_coverage` (1), `test_tls_matrix` (12), `test_xmpp` (3).

**Goldens.**

- `golden/<name>.json`: recorded **only** from the legacy code. `golden.check()` refuses to record under the modern profile (`harnesslib/golden.py:81-88`).
- `golden_changes/<name>.json`: `{"changes": ["C-00N"], "reason": "...", "expected": {...}}`. The modern profile compares against `expected`; the legacy profile ignores it (`golden.py:59-74`). `BUMPER_HARNESS_RECORD=changes` rewrites `expected` of **existing** files only (`golden.py:90-96`).
- `test_golden_changes.py:31-55` requires, for every override: each id has a predicate in `harnesslib/changes.py` `PREDICATES` (`129-136`), the literal text `### <id>` exists in `docs/modernisation/CHANGES.md`, the override differs from the legacy golden, and **every** minimal differing node is accepted by one of the listed predicates (`predicate(name, path, old, new)`; `minimal_diffs` at `changes.py:139-155` reports leaves, e.g. `…/_digest/length` and `…/_digest/sha256` separately).
- `golden_reference/py37/`: recordings from the legacy image on Python 3.7, used only by the C-005 predicate.

**Recording a legacy golden here — VERIFIED working** (67 s for the whole suite, 56 passed):

```bash
git archive df36bdd | tar -x -C <scratch>/legacy
uv python install 3.9 && uv venv -p 3.9 <scratch>/venv-legacy
uv pip install -p <scratch>/venv-legacy/bin/python -r <scratch>/legacy/requirements.txt \
    "setuptools<70" "pytest>=8.3,<8.4" "paho-mqtt>=2.1,<3"
BUMPER_HARNESS_SRC=<scratch>/legacy BUMPER_HARNESS_PROFILE=legacy BUMPER_HARNESS_RECORD=1 \
    <scratch>/venv-legacy/bin/python -m pytest tests/harness/<file>::<test>
```

(`uv python install` also drops a `python3.9` shim in `~/.local/bin`.)

**What each kind of T9+ change costs** (VERIFIED from the mechanism above):

| Change | Harness consequence |
|---|---|
| New characterisation case of behaviour the legacy code already has | New test + legacy golden. No override, no C-id. |
| New HTTP route | `test_route_coverage.py` fails unless `http_cases.json` has a case for it (GET and HEAD count separately for `web.get`). The legacy golden records `404: Not Found`; the new behaviour goes in a `golden_changes/` override with a new C-id, predicate and `### C-00N` section. |
| Editing `EcoVacsHomeProducts`, `confignetAllResponse` or `configGroupsResponse` | Golden `http/06` stores them as digests (`getProductIotMap` length 30479). `golden_changes/http/06_portal_static_endpoints.json` already exists for C-001: add the new id to its `changes`, re-record `expected`, add a predicate for the digest leaves. |
| Adding fields to `GetGlobalDeviceList` entries | Golden `http/11` (the `ls1ok3` entry) changes → override + predicate. |
| Compact JSON for commands (D-16) | Golden `mqtt/helperbot_round_trips` (`iot_json.bot_received.payload`) → override (currently C-005). |
| Changing timeout or error shapes | Goldens `mqtt/helperbot_timeout` (`waited_at_least_9s`), `http/09`, `http/11`. |
| Fixing the config-batch duplication (D-17) | Golden `http/06`. |
| Dropping or draining helperbot subscriptions (F-02) | No golden observes them; unit tests in `tests/test_mqttserver.py` rely on plugin log lines, not on delivery. |
| Client-certificate policy (D-01) | `tests/test_tls.py:103-104`; no golden covers client certs. |

**Order dependencies** (VERIFIED):

- `test_http_golden.py` needs a pristine instance and runs scenarios in file order (`test_http_golden.py:17-33`).
- Scenario 13 leaves a DID-less bot, after which **`GetGlobalDeviceList` answers `{"result":"fail","todo":"result"}` for the rest of the session**. My dry-run case passed alone and failed on exactly that field when run after `test_http_golden.py`. So a `GetGlobalDeviceList` check for `lhbd50` must be an `http_cases.json` scenario placed **before** scenario 13, not a test in `test_mqtt.py`.
- A new HTTP scenario before 13 that connects an MQTT bot must remove it (`GET /bot/remove/{did}`), and still changes golden 13: the legacy status page lists disconnected MQTT sessions forever, so `golden/http/13` must be re-recorded from legacy and its override regenerated.
- Tests in `test_mqtt.py` use their own DIDs (`E2001`–`E2005` taken; `R3001`–`R3004` in `test_restart.py`; `E1001`, `E1002` in HTTP scenarios) and record only their own rows.

**`harnesslib/bots.py` API** (53 lines, VERIFIED):

| Name | Signature / behaviour | Lines |
|---|---|---|
| `AUTH` | `{"realm": "ecouser.net", "resource": "ECOGLOBLEac5ae987", "token": "token_1234", "userid": "testuser", "with": "users"}` | `6` |
| `post_json` | `post_json(target, path, obj, port="https")` → `Outcome` (`.status`, `.content_type`, `.raw`, `.json()`) | `9-11` |
| `normalise_topic` | replaces level 10 of a 12-level `iot/p2p` topic with `<random-alpha-N>` | `14-20` |
| `FakeBot` | `FakeBot(target, did, devclass="ls1ok3", resource="wC3g")`; client id `{did}@{devclass}/{resource}`, username `botsn_{did}`, password `botpassword` | `23-31` |
| `FakeBot.start()` | connects (asserts CONNACK `Success`), subscribes `iot/p2p/+/+/+/+/{did}/{devclass}/{resource}/q/+/+` at QoS 0, returns `self` | `33-38` |
| `FakeBot.reply` | one string (or `None` = stay silent) used for **every** command until changed | `31`, `43` |
| `FakeBot.received` | list of `{"topic": <normalised>, "payload": <utf-8 str>}` | `30`, `42` |
| `FakeBot._respond` | for a 12-level topic with level 9 `q`, replies on `iot/p2p/{cmd}/{did}/{class}/{res}/helperbot/bumper/helperbot/p/{reqid}/{type}` | `40-50` |
| `FakeBot.stop()` | disconnects | `52-53` |

Underlying `MqttConn` (`harnesslib/mqttclient.py:13-103`): paho, MQTT 3.1.1, clean session, keep-alive 60; `connect(timeout=15)` → CONNACK string; `subscribe(topic, qos=0)`; `publish(topic, payload, qos=0)`; `respond_with(fn)`; `next_message(timeout=15)` → `(topic, bytes)` or `None`; `disconnect()`; plus `wait_until(predicate, timeout=10)`.

Limits of `FakeBot` for a T9+ simulation: a single canned reply rather than a per-command map; replies always at QoS 0 and always addressed to the helperbot; payloads must be UTF-8; no helper for `atr` (use `bot.conn.publish`); no client certificate, fixed protocol version.

**What a simulated T9+ case looks like.** This case was dry-run in a scratch copy of the harness: golden recorded from the **legacy** code, then compared against the **modern** code — passed on both with no override (VERIFIED).

```python
DID, CLS, RES = "E2010", "lhbd50", "T9pr"
HEADER = {"pri": "1", "ts": 1600000000000, "tzm": 480, "ver": "0.0.50"}

def _cmd(name, payload=None):
    return {"auth": AUTH, "cmdName": name, "payload": payload or {"header": HEADER}, "payloadType": "j",
            "td": "q", "toId": DID, "toRes": RES, "toType": CLS}

def _reply(data):
    return json.dumps({"body": {"code": 0, "msg": "ok", "data": data},
                       "header": {"pri": 1, "tzm": 480, "ts": "1600000000001", "ver": "0.0.1",
                                  "fwVer": "1.3.9", "hwVer": "0.1.1"}}, separators=(",", ":"))

def test_t9plus_json_bot(target):
    bot = FakeBot(target, DID, devclass=CLS, resource=RES).start()
    watcher = MqttConn(target, "fuid_tmpuser@ecouser/T9WATCH", "fuid_tmpuser", "x")
    assert watcher.connect() == "Success"
    record = {}
    try:
        devs = post_json(target, "/api/users/user.do", {"auth": AUTH, "todo": "GetDeviceList"}).json()["devices"]
        record["users_device_list"] = [d for d in devs if d.get("did") == DID]
        bot.reply = _reply({"value": 100, "isLow": 0})
        record["iot_getBattery"] = {"response": httpclient.describe(post_json(target, "/api/iot/devmanager.do", _cmd("getBattery"))),
                                    "bot_received": bot.received[-1:]}
        record["dim_getBattery"] = {"response": httpclient.describe(post_json(target, "/api/dim/devmanager.do", _cmd("getBattery"))),
                                    "bot_received": bot.received[-1:]}
        bot.reply = _reply({"mid": "1234567890", "pieceIndex": 0, "pieceValue": "QUJD" * 50000})   # 200 kB
        body = post_json(target, "/api/iot/devmanager.do", _cmd("getMinorMap")).json()
        record["iot_large_answer"] = {"ret": body.get("ret"), "resp_digest": cases.canonical_digest(body.get("resp"))}
        watcher.subscribe("iot/atr/+/{}/{}/{}/+".format(DID, CLS, RES))
        bot.conn.publish("iot/atr/onBattery/{}/{}/{}/j".format(DID, CLS, RES), _reply({"value": 99, "isLow": 0}).encode())
        got = watcher.next_message(timeout=10)
        record["atr_onBattery"] = None if got is None else {"topic": got[0], "payload": got[1].decode()}
    finally:
        watcher.disconnect(); bot.stop()
    golden.check("mqtt/t9plus_json_bot", record)
```

The command names and payloads above are placeholders of 950-family shape; the real T9+ command set is another agent's topic. Request ids need no extra rule: `normalise.JSON_RULES` already maps top-level `id` to `<random-alpha-4|6>` (`harnesslib/normalise.py:131`).

### 4.5 How CHANGES.md entries are written

File: `docs/modernisation/CHANGES.md`. Existing ids: C-001…C-007 (`55-249`), F-01…F-09 (`306-415`). Next free: **C-008**, **F-10**.

- Behaviour change: heading `### C-00N` on its own line (the test greps for exactly that), then a bold one-sentence statement, then italic-labelled paragraphs `*Legacy:*`, `*Now:*`, `*Why:*`, optionally `*Where:*`, and `*Golden:*` / `*Goldens:*` naming the files. Example: C-002 at `82-99`.
- Follow-up: `### F-NN Short title`, then prose (what, why not now, what a fix needs). Example: F-02 at `323-333`.
- Line `29` says "apart from the changes C-001 to C-007 below" and would need its range updated.
- The section "Needs real-device testing" (`417-439`) is where a T9+ result belongs.
- Commit style in `git log`: imperative subject, bullet body grouped by area.

### 4.6 Docs that a T9+ change would touch

| File | Why |
|---|---|
| `README.md` (Compatibility table) | model list; currently only 2019–2021 reports |
| `docs/How_It_Works.md:57-72` | MQTT example models; MQTT on 443 |
| `docs/DNS_Setup.md:51-81` | domain table |
| `docs/Create_Certs.md:134-143`, `166-175` and `create_certs/Bumper_SAN.txt` | SAN lists (three copies) |
| `docs/Docker.md:127-139`, `example/docker-compose/nginx/nginx.conf` | SNI proxy |
| `docs/Use_With_App.md:5` | "written against the app versions of 2019 to 2021" |
| `docs/modernisation/CHANGES.md` | C-/F- entries |
| `docs/Develop.md`, `tests/harness/README.md` | only if test layout or conventions change |
| `mkdocs.yml` nav | a new page must be listed; `mkdocs build --strict` fails on broken links (`docs/Develop.md:44`) |

`docs/modernisation/BASELINE.md` is a record of the legacy code and should not change.

---

## 5. Baseline test runs (this machine)

| Run | Command | Result |
|---|---|---|
| Unit | `uv run --frozen pytest -q` | **98 passed in 11.88 s** |
| Unit, CI flags | `uv run --frozen pytest tests -q -W error::DeprecationWarning -W error::PendingDeprecationWarning` | **98 passed in 11.94 s** |
| Harness, modern | `BUMPER_HARNESS_SERVER_WARNINGS=error uv run --frozen pytest tests/harness -q` | **56 passed in 52.65 s** |
| Harness vs. legacy code | Python 3.9.25 + legacy pins, `BUMPER_HARNESS_SRC=<df36bdd> BUMPER_HARNESS_PROFILE=legacy` | **56 passed in 67.17 s** |

Python 3.13.18, uv 0.11.32 (CI: 0.13.7). The virtualenv was placed outside the repo with `UV_PROJECT_ENVIRONMENT`; a plain `uv run` would create `.venv/` in the repo (gitignored). Only 3.13 of the CI matrix was run. The Docker job was not run.

---

## 6. Could not determine

- Anything about a **real** T9+ or the current Ecovacs Home app: MQTT protocol level, client id / username / DID format, keep-alive, QoS, whether it presents a client certificate, TLS version and cipher list, SNI/ALPN, host names and ports it dials, whether it validates the host name or CA, which HTTP endpoints it calls, its command set, and whether it tolerates whitespace in JSON commands.
- Whether pairing a T9+ through the app requires `getConfignetAll` / `getConfigGroups` entries, or the `service` / `updateInfo` fields in the device list.
- Session takeover (second CONNECT with the same client id), `clean_session=0` behaviour, will messages and retained messages: not probed.
- Behaviour after a Bumper restart with a stale `mqtt_connection: true` in the DB: read, not exercised.
- The helperbot-down path (`null` body) and the 20-retry limit: read, not triggered.
- The nginx routing table was computed by evaluating the two regexes in Python, not by running nginx.
- Python 3.12, 3.14, 3.15 and the Docker smoke test.
