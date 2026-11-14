# B — MVladislav/bumper fork vs. /home/user/bumper (research for DEEBOT T9+ `lhbd50` support)

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Research only; nothing under `/home/user/bumper` was modified.

## 0. Scope, sources, conventions

| Item | Value |
|---|---|
| Fork clone | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/bumper-mvladislav` |
| Fork commit examined | `main` = `8bf91b955cd56ab6e0c878fcd93e136cb4a24ba2` (2026-11-12), `git describe` = `v0.4.1-125-g8bf91b9` |
| Local project | `/home/user/bumper` @ `f3115b9` (2026-11-10) |
| Fork licence | GPL-3.0 (`LICENSE`, `pyproject.toml:27` `license = { text = "GPL-3.0" }`) |
| Local licence | `GPL-3.0-or-later` (`/home/user/bumper/pyproject.toml:6`, `LICENSE.txt`) |

Claim markers used below:

- **VERIFIED** — read in source at the cited file:line / commit.
- **VERIFIED-WEB** — read through the WebFetch tool on a github.com discussion/issue/PR page. WebFetch returns a *model-written summary* of the page (short quotes only), so wording is second-hand; the facts were not cross-checked against raw HTML.
- **INFERRED** — my conclusion from verified facts; reasoning given.
- **UNVERIFIED** — plausible but not established by anything I could read.

Fork paths are relative to the fork clone; local paths are absolute or prefixed `local:`.

### 0.1 Branch status (all the named branches are already in `main`)

VERIFIED with `git cherry main origin/<branch>` (0 patch-unique commits for every branch below):

| Branch | Tip | State |
|---|---|---|
| `origin/feat/robot-wifi-onboarding` | `56f7eb2` (2026-11-07) | Rebased into `main` as `1fa288d` + `e8c1828`. Only later difference: the doc moved from `docs/development/robot-onboarding.md` to `docs/getting_started/robot-onboarding.md`. |
| `origin/fix/robot-clock-sync` | `fe22323` | In `main` as `072d564` + `3add483`. |
| `origin/chore/web-response-shapes` | `611b3b4` | In `main` as `3367ba5` + `acd755b`. |
| `origin/feature/api-refactor` | `4bc2875` (2026-11-01) | Fully in `main` (the `[api-refactor]` commits of 2026-10-25). |
| `origin/dev` | `2d42c79` (2025-09-12) | Stale, 292 commits behind `main`, nothing unique. |

So "the fork" below means `main`; there is no extra unmerged robot-related work on any branch.

### 0.2 Headline findings

1. The fork contains **no T9+ (`lhbd50`) specific code and no T9+ test report**. T9-family evidence is: static data entries (section 1d), one user report "full compatibility" for **T9 AIVI `659yh8`** (discussion #277), and **issue #190 "Issue with T9 on FW version 2.5.5"**, whose whole content is that *the robot opens its MQTT connection on TCP 443, not 8883* and needs an SNI/default-route proxy in front of Bumper.
2. `/home/user/bumper` **already has** the two things the fork's device list needs for a T9+: `lhbd50` and `ucn2xe` in the product map (`/home/user/bumper/bumper/models.py:1471-1508`) and a JSON (`payloadType: "j"`) command path through `/api/iot/devmanager.do` (`/home/user/bumper/bumper/mqttserver.py:177-208`). It also already ships the same nginx SNI example (`/home/user/bumper/example/docker-compose/nginx/nginx.conf`).
3. What the fork adds that plausibly matters for a T9+: first-class 443→MQTT routing (docs + compose), the NGIoT bridge `/api/iot/endpoint/control` used by current official apps, richer device-list entries, tolerant MQTT topic/auth handling, robot clock sync over MQTT, a server-side Wi-Fi onboarding handshake, a CA-bundle endpoint for robots, OTA "no update" answers, and ~200 extra app endpoints.
4. The fork does **not** implement onboarding without the Ecovacs app. It only answers the *server* side of the app's flow and says so explicitly (section 1g).

---

## 1. What the fork does that /home/user/bumper does not

### 1a. MQTT broker / helper bot

| Topic | Fork (MVladislav) | Local (/home/user/bumper) | Status |
|---|---|---|---|
| Listeners | Two amqtt TCP listeners: TLS `MQTT_LISTEN_PORT_TLS` (default 8883) and **plain** `MQTT_LISTEN_PORT` (default 1883). `bumper/mqtt/server.py:74-90`, `bumper/__init__.py:64-69`, `bumper/utils/settings.py:92-93`. | One TLS listener on 8883, declared as an amqtt *external* listener and served by Bumper's own `asyncio.start_server` with Bumper's SSLContext. `bumper/mqttserver.py:253-278`, `290-357`. No plain listener (`"default": {"bind": None}`). | VERIFIED |
| WebSocket listener | None. Only `ListenerType.TCP` is configured (`bumper/mqtt/server.py:75,83`). `websockets` appears only as an amqtt dependency (commit `09dc5ab`). | None. | VERIFIED |
| MQTT on TCP 443 | **Not done in Python.** A reverse proxy does TLS *pass-through* with SNI pre-read: `configs/nginx.conf:28-41` — SNI matching `.*(mq).*\.eco(vacs|user)\.(net|com)` or `.*(mq).*\.aliyuncs\.com` → `bumper:8883`; other `eco(vacs|user)`/`aliyuncs`/`aliyun` → `bumper:443`; **`default` (incl. no SNI) → 8883**. Traefik equivalent in `docker-compose-traefik.yaml:8-30`. Documented as the normal deployment (`docs/internals/architecture.md` "The app connects to `mq*.ecouser.net` on port `443` … the shipped nginx/Traefik listener reads the SNI"). | Same idea exists only as an example: `example/docker-compose/nginx/nginx.conf` (same three-line map, default → 8883, comment "the bots are connecting directly to the ip without SNI"). Bare `python -m bumper` / the Docker image alone do not demux. | VERIFIED |
| Helper bot client | `aiomqtt` client, connects to the **plain** listener (`bumper/__init__.py:71-76`), client id `helperbot@bumper/helperbot` (`bumper/mqtt/helper_bot.py:33`), auto-reconnect loop every 5 s (`helper_bot.py:58`, `243-279`). | amqtt `MQTTClient` over TLS to 8883 with `cafile=ca_cert`, `check_hostname False`, `reconnect_retries 20` (`bumper/mqttserver.py:99-110`). | VERIFIED |
| Helper bot subscriptions | `iot/p2p/+/+/+/+/helperbot/bumper/helperbot/+/+/+` and `iot/atr/+/+/+/+/+` (`helper_bot.py:494-500`). The helper bot really consumes them. | `iot/p2p/+/+/+/+/helperbot/bumper/helperbot/+/+/+`, `iot/p2p/+`, `iot/atr/+` (`mqttserver.py:111-117`); the last two match nothing under amqtt (documented locally as C-007/F-02 in `docs/modernisation/CHANGES.md`) and the client never calls `deliver_message()`. | VERIFIED |
| Response matching | Per-request `CommandDto` with an `asyncio.Event`, kept in a `TTLCache` keyed by request id; the helper bot's own subscription delivers the reply and `topic_split[10]` (request id) selects the waiter (`helper_bot.py:201`, `426-451`, `502-513`, `552-579`). Wait bounded by `HELPER_BOT_TIMEOUT` (default 10 s; `settings.py:124`) because "the app's HTTP timeout is 15 s" (`AGENTS.md`, section "The app's HTTP timeout"). | Broker plugin `on_broker_message_received` appends every message whose topic level 6 is `helperbot` to a list; `wait_for_resp` polls the list every 0.1 s for 10 s and matches `topic[6]=="helperbot" and topic[10]==requestid` (`mqttserver.py:133-175`, `493-508`); entries pruned after 10 s (`538-550`). | VERIFIED. Functionally equivalent for a JSON robot. |
| Command topic | `iot/p2p/{cmd}/helperbot/bumper/helperbot/{did}/{class}/{res}/q/{request_id}/{payload_type}` (`helper_bot.py:167-172`). | Identical (`mqttserver.py:180-187`). | VERIFIED |
| Request id | 4 random ASCII letters, or the app's `si` if it matches `[A-Za-z0-9_-]{1,64}` (`helper_bot.py:66-76`, `99`, `132`). | 4 random letters (iot plugin `:32`), 6 for dim/lg. | VERIFIED |
| Command dialects | Three (`helper_bot.py:79-172`): **"1"** legacy `devmanager.do` body (`cmdName,toId,toType,toRes,payloadType,payload,td`); **"2"** NGIoT `endpoint/control` (query `apn,eid,et,er,ct,fmt,si` + body as payload); **"p2p"** `app.do` `RobotControl` (`cmd,did,mid,res,data`; lower-cases `Get*`, maps `getBatteryInfo→getBattery`, maps clean `act` `s/p/r/t→start/pause/resume/stop`, wraps payload as `{"body":{"data":…}}`). | Only the legacy `devmanager.do` body. | VERIFIED |
| Fire-and-forget | `ct=m` or `apn=appping` → publish, do not wait, answer an ack (`helper_bot.py:60-64`, `354-364`). | n/a | VERIFIED |
| Success / failure bodies | Legacy success `{"id","ret":"ok","resp":<robot json or str>,"payloadType"}` (`helper_bot.py:337-344`). Wait failure `{"id","errno":500,"ret":"fail","debug":…}` (`42-55`). Robot not on broker → `{"ret":"fail","errno":4200,"error":"endpoint offline","debug":"jmq.clusterNode.FetchClientInfo rsp==null; no clientinfo in redis…"}` (`bumper/web/envelope/bridge.py:13-27`), decided by looking for a broker session whose client id is `<did>@<class>/<resource>` (`bumper/web/plugins/api/iot.py:56-63`, `100-105`). | Success `{"id","ret":"ok","resp"}` (no `payloadType`), timeout `{"id","errno":500,"ret":"fail","debug":"wait for response timed out"}` (`mqttserver.py:150-159`). Unknown `toId`: `bumper.bot_get()` returns `None`, `bot["company"]` raises, the `except` logs and the handler returns `None` (`plugins/bumper_confserver_portal_iot.py:37-39,77-78`). | Code VERIFIED; the local "returns None → HTTP 500" consequence is INFERRED. |
| `iot/atr/...` handling | Helper bot stores clean logs from `onStats`, `reportStats`, `onLastTimeStats` (`helper_bot.py:514-520`, `bumper/mqtt/handle_atr.py:13-43`; skips `cid == "111"`, needs `start`). Broker plugin parses device-error broadcasts into a live error view (`server.py:393-404`, `bumper/utils/device_error_reports.py`, commit `9e184a6`). | Logged only; `iot/atr/errors/...` goes to the `boterror` log (`mqttserver.py:516-529`). | VERIFIED |
| Firmware version | Learned from `header.fwVer` of any p2p reply and stored on the bot (`helper_bot.py:175-187`, `453-472`; commit `c1d325c`). | Not tracked. | VERIFIED |
| Short / odd topics | Guarded: 3-level `iot/scsync/<key>` handled first, then `len(topic_split) < 7` → warning and return (`server.py:364-381`). Payloads decoded with `errors="replace"` (`server.py:358-362`, `helper_bot.py:505`). | `str(message.topic).split("/")[6]` unguarded and `message.data.decode("utf-8")` strict (`mqttserver.py:495-507`). A robot publishing `iot/scsync/<key>` (3 levels) or a non-UTF-8 payload raises inside the plugin callback. | Code VERIFIED; effect on the connection (amqtt logs and continues vs. drops) UNVERIFIED. |
| Auth / classification | `bumper/mqtt/server.py:216-301`: helper bot accepted by client id; `username` truncated at `@` (`234-235`, commit `c125492` "remove @ecovacs from username"); password-file auth only when the client id has no `@` (`238-251`); client id must be `<did>@<class>/<resource>` (`497-507`); class in `USER_CLASS_IDS = {"ecouser","bumper","USER"}` ⇒ app, **anything else ⇒ robot** (`settings.py:147`); username may be `` name`<b64 json>`<b64 json> `` (examples in comments: `{"fv":"1.0.0","wv":"v2.1.0"}`, `{"app":"user","st":10}`) and only the first part is kept (`264-271`); `USE_AUTH = False` is a code constant (`settings.py:110`); robot stored with `bot_repo.add(username, did, class_id, resource, "eco-ng")` and attached to every local account (`303-315`) — only if `username` is truthy (`285-287`); anonymous refused. | `mqttserver.py:380-456`: client id split on `@`; realm containing `ecouser` or `bumper` ⇒ app, else robot → `bumper.bot_add(username, did, class, resource, "eco-ng")` (`389-403`); no `USER` realm, no username clean-up; file auth afterwards; anonymous refused by default. | VERIFIED. INFERRED: a current app that logs in to MQTT with realm `USER` would be stored locally as a *bot* of class `USER`. |
| Connection state | Flags set on connect/disconnect (`server.py:456-495`); all bot/client flags reset at start-up (`bumper/__init__.py:55-57`). | Flags set on connect/disconnect (`mqttserver.py:475-488`, `553-566`); **never reset at start-up** (no such call in `bumper/__init__.py`/`db.py`), so a crash leaves `mqtt_connection: true` and `status: 1`. | VERIFIED |
| QoS | Helper bot publishes with aiomqtt's default QoS (no `qos=` argument, `helper_bot.py:474-479`); proxy forwards with the original QoS (`server.py:433`). | Explicit `QOS_0` (`mqttserver.py:190-197`). | VERIFIED |
| Large messages | No size limit, chunking or special handling anywhere in `bumper/mqtt/` (grep for `max_packet|chunk|size` finds nothing). | Same. | VERIFIED (absence) |
| Clock/timezone push | On robot connect, optional (`SYNC_TIMEZONE`, default `false`) — see 1h. | None. | VERIFIED |
| Proxy mode | `BUMPER_PROXY_MQTT` — see 1f. | None. | VERIFIED |
| Broker restart robustness | Bounded shutdown (8 s), state-machine recovery (`server.py:35`, `118-195`; commit `62791b1`). | amqtt-0.12 stale-session workaround `release_sessions_of_connection` (`mqttserver.py:68-86`). | VERIFIED |

TLS policy difference worth noting: the fork hands cert/key paths to amqtt and lets it build the context (`server.py:87-90`); the web server uses `ssl.create_default_context(Purpose.CLIENT_AUTH)` (`bumper/web/server.py:112-116`). On Python ≥ 3.10 that means TLS ≥ 1.2 (INFERRED from Python defaults; amqtt's context builder was not read — UNVERIFIED). Local deliberately allows TLS 1.0+ at OpenSSL `SECLEVEL=0` (`/home/user/bumper/bumper/tls.py:34-77`). Fork certificates default to **EC P-256** with an RSA switch (1e); local `create_certs` generates **RSA-2048** (`/home/user/bumper/create_certs/src/create_certs.go:88,167`).

### 1b. HTTP endpoints

Counts (VERIFIED by script: fork routes parsed from `bumper/web/server.py`, `bumper/web/web_paths.py` and every `bumper/web/plugins/**` module, and cross-checked against the pinned snapshot `tests/web/routes.txt` — 251 unique paths, exact match; local routes parsed from `bumper/confserver.py:62-70` and `bumper/plugins/*.py`):

- Fork: **251** paths. Local: **53** paths. **198 fork paths are missing locally.** Local has no path the fork lacks (two are renamed: `/client/remove/{resource}` → `/client/remove/{userid}`, `/upload/global/{year}/{month}/{day}/{fileid}` → `…/{id}`).
- The full table (method / path / handler / file:line / present locally) is **Appendix A**.

Dispatcher operations (same URL, different `todo`/`td`):

| URL | Fork operations | Local operations |
|---|---|---|
| `POST /api/appsvr/app.do` (`todo`) | `GetGlobalDeviceList`, `GetCodepush`, `RobotControl`, `GetAppVideoUrl`, `GetDeviceProtocolV2`, `DecodeQrCode` (`plugins/api/appsvr.py:651-660`) | `GetGlobalDeviceList` only (`plugins/bumper_confserver_portal_appsvr.py:39-55`) |
| `POST /api/users/user.do` (`todo`) | `FindBest`, `loginByItToken`, `GetAuthCode`, `GetDeviceList`, `SetDeviceNick`, `AddOneDevice`, `DeleteOneDevice`, `logout`, `GetUsersInfo` (`plugins/api/users.py:199-207`) | `FindBest`, `loginByItToken`, `GetDeviceList`, `SetDeviceNick`, `AddOneDevice`, `DeleteOneDevice` (`plugins/bumper_confserver_portal_users.py:40-106`) |
| `POST /api/iot/devmanager.do` (`td` when no `toId`) | `PollSCResult` (stateful, 1g), `HasUnreadMsg`, `PreWifiConfig*` (prefix match, e.g. `PreWifiConfig0306`) (`plugins/api/iot.py:110-124`) | `PollSCResult` → `{"ret":"ok"}`, `HasUnreadMsg`, `PreWifiConfig` (exact) (`plugins/bumper_confserver_portal_iot.py:63-74`) |
| `POST /api/dim/devmanager.do` | Same handler as iot, plus "must be MQTT-connected" check (`plugins/api/dim.py:15-18`) | Own handler; also `ReceiveShareDevice` (`plugins/bumper_confserver_portal_dim.py:28-71`) |
| `POST /api/lg/log.do` (`td`) | `GetCleanLogs` answered **from Bumper's DB** (filled from `iot/atr` stats), `GetCleanedMap` from stored uploads (`plugins/api/lg.py:26-70`) | `GetCleanLogs` forwarded to the robot as **XML** `payloadType "x"`, payload `<ctl count="30"/>`, reply parsed with ElementTree (`plugins/bumper_confserver_portal_lg.py:28-104`) — this cannot work for a JSON-protocol robot (INFERRED). |
| `POST /newauth.do` | `OLoginByITToken` | (present; not compared in detail) |
| `POST /lookup.do` | `FindBest` → `EcoMsgNew` / `EcoUpdate` | Same (`confserver.py:440-480`) |

Endpoint groups that exist only in the fork (all VERIFIED in Appendix A):

- **Robot control bridge**: `POST /api/iot/endpoint/control`, `POST /api/iot/endpoint/control/v2` (NGIoT, see below), `GET /api/appsvr/device/prop/list`.
- **Device/home**: `/api/appsvr/device/{did}/nickname`, `/api/appsvr/device/blacklist/check`, `/api/homed/*` (home list/create/delete/update, member list, role list, `device/move`, matter `fabric`/`paa`).
- **Region / time**: `/api/basis/dc/get-by-area`, `/api/basis/time/timezones`.
- **OTA**: `/api/ota/products/wukong/class/{class}/firmware/latest.json`, `/api/appsvr/ota/firmware`.
- **Uploads / logs / maps**: `/data_collect/upload/generalData`, `/api/idi/data_collect/upload/generalData`, `/api/photo/*`, `/app/dln/api/log/clean_result/{list,data,del}`, `/api/rapp/sds/user/data/{del,list}`.
- **Onboarding data**: `/api/appsvr/product/getConfigGroups`, `/api/pim/product/entry/group`, `/api/pim/product/setting`, `/api/pim/product/getShareInfo`, the `/app_adv/pim/*.html`, `/pim/*.html`, `/web/page` pages.
- **Auth / account**: `/api/appsvr/oauth/token`, `/api/new-perm/token/sst/issue`, v1/v2/v3 `user/*`, `agreement/*`, `device/otp/generate`, `verify/check`, etc.
- **Robot CA bundle**: `GET /ca-certificates.tar.gz`.
- **App chrome**: `ecms`, `neng` v2/v3, `notice`, `osmall*`, `help`, `tips`, `discover`, `intl/member`, CodePush (`/v0.1/public/codepush/*`, `/api/appsvr/codepush/*`), `/sa`, `/Global_APP_BuryPoint/*`, `/biz-app-config/*`, `/config/Android.conf`, `/content/agreement`.
- **Web UI**: `/bots`, `/clients`, `/users`, `/clean_logs`, `/server-status`, nickname/remove actions.

Unknown routes: the fork answers a JSON envelope with HTTP 404 instead of aiohttp's HTML (`bumper/web/utils/middlewares.py:45-66`) and can log every unmatched request with `DEBUG_LOGGING_API_REQUEST_MISSING=true` (`middlewares.py:193-218`) — this is the fork's main "what does the client call that we do not serve" tool. VERIFIED.

#### The NGIoT bridge (exact shape) — VERIFIED

`POST /api/iot/endpoint/control` and `/api/iot/endpoint/control/v2` (`plugins/api/iot.py:37-41`, `66-126`; `bumper/web/envelope/ngiot.py`; `helper_bot.py:124-135`, `346-370`; tests `tests/web/plugins/api/test_iot.py:520-593`).

Request (from the app): query string `si=<request id>&ct=q|m&eid=<did>&et=<class id>&er=<resource>&apn=<command name>&fmt=j`; body = the JSON payload the robot should receive. Bumper publishes the body to `iot/p2p/<apn>/helperbot/bumper/helperbot/<eid>/<et>/<er>/q/<si>/<fmt>`.

Answers:

```
# robot answered (ct=q)
HTTP/1.1 200
Content-Type: application/octet-stream; charset=utf-8
x-ngiot-ret: ok
x-ngiot-fmt: b
X-ECO-REQUEST-ID: <si>

<robot's JSON answer, compact separators>

# robot not reachable / no answer
HTTP/1.1 200
Content-Type: application/octet-stream; charset=utf-8
x-ngiot-ret: error
x-ngiot-errno: 4200
x-ngiot-error: {"error":"endpoint offline","debug":"jmq.clusterNode.FetchClientInfo rsp==null; no clientinfo in redis which means no ping was received from endpoint for a long time"}
X-ECO-REQUEST-ID: <si>

(empty body)

# ct=m, or apn=appping: no wait, success headers and body
{"header":{"pri":1,"ts":<ms>,"ver":"0.0.1"},"body":{"code":0,"msg":"ok"}}
```

The fork itself flags the `ct=m` ack shape as "inferred, not confirmed" (`envelope/ngiot.py:62-70`). The fork's `GetGlobalDeviceList` advertises where the app should send this: `"service": {"jmq": "jmq-ngiot-eu.<domain>", "mqs": "api-ngiot.<domain>"}` (`bumper/web/payloads.py:222-225`).

#### Device list entry (what the app gets for a robot)

Fork `device_info()` (`bumper/web/payloads.py:146-228`). For a T9+ the entry would be (INFERRED by reading the code and the `lhbd50` map entry; not executed):

```json
{
  "class": "lhbd50", "company": "eco-ng", "did": "<did>", "fw_ver": "<header.fwVer or ''>",
  "name": "<mqtt username>", "nick": "", "resource": "<resource>",
  "pid": "5f88195e6cf8de0008ed7c11", "materialNo": "110-2010-1401",
  "deviceName": "DEEBOT T9+", "model": "DEEBOT_OZMO_T9PLUS", "UILogicId": "T9_PRO_G", "ota": true,
  "icon": "https://portal-ww.ecouser.net/api/pim/file/get/603f51243b03f50007b6c2ca",
  "product_category": "DEEBOT",
  "scode": {"battery": true, "tmallstand": true, "video": true, "clean": true, "charge": true, "chargestate": true},
  "status": 1, "otaUpgrade": {}, "updateInfo": {"changeLog": "", "needUpdate": false},
  "shareable": true, "sharedDevice": false,
  "homeId": "781a0733923f2240cf304757", "homeSort": 1, "bindTs": <now ms>, "offmap": true,
  "service": {"jmq": "jmq-ngiot-eu.ecouser.net", "mqs": "api-ngiot.ecouser.net"}
}
```

Envelope: `{"code":0,"todo":"result","ret":"ok","devices":[…]}`; a `did` in the request filters the list to that device (`plugins/api/appsvr.py:518-524`, `653`). A robot whose class is not in the product map is silently left out (`payloads.py:150-152`, `228`).

Local `bot_toEcoVacsHome_JSON` (`/home/user/bumper/bumper/db.py:374-397`) returns the stored bot plus `UILogicId, ota, icon, model, pip (sic — the key is "pip", the cloud's key is "pid"), deviceName, materialNo, product_category, status`. It has **no** `service`, `scode`, `pid`, `homeId`, `bindTs`, `updateInfo`, `otaUpgrade`, `shareable`. VERIFIED.

#### Service list

Fork `GET|POST /api/appsvr/service/list?area=<cc>` (`plugins/api/appsvr.py:290-301`, `payloads.py:588-613`), envelope `{"code":0,"message":"success","ret":"ok","data":{…}}`, data with the default (empty) region infixes:

```json
{
  "account": "users-base.ecouser.net", "adv": "adv-app.ecouser.net", "dc": "<na|eu|ap>",
  "jmq": "jmq-ngiot-eu.ecouser.net", "lb": "lbo.ecouser.net", "magw": "api-app.ecouser.net",
  "msgcloud": "msg-eu.ecouser.net:5223", "ngiot": "api-ngiot.ecouser.net",
  "ngiotLb": "jmq-ngiot-de.ecouser.net", "nlp": "iot-api-nlp.ecouser.net", "rop": "api-rop.ecouser.net",
  "bigdata": "bigdata-europe.ecovacs.com", "base": "api-base.ecouser.net", "eis": "eis-nlp.ecouser.net",
  "codepush": "codepush-base.ecouser.net",
  "setApConfig": {"a": "<area code>", "r": "ecouser.net", "v": "ww"}
}
```

Local (`plugins/bumper_confserver_portal_appsvr.py:151-183`): `account, jmq, lb, magw, msgcloud, ngiotLb, rop` only, envelope `{"code":0,"data":…,"ret":"ok","todo":"result"}`. No `dc`, `ngiot`, `base`, `setApConfig`. VERIFIED. (`setApConfig` is, by its name, what the app hands to the robot's access point during Wi-Fi setup — INFERRED; the fork never explains its fields.)

### 1c. Robot-facing endpoints (called by the ROBOT, not the app)

Everything the fork has that is, or is claimed to be, robot-originated:

| Call | Fork answer | Local | Evidence / status |
|---|---|---|---|
| MQTT CONNECT, client id `<did>@<class>/<resource>`, on 8883 or on **443 without SNI** | Accepted without password check (`USE_AUTH=False`), bot record created, flag set, optional clock sync. | Accepted, bot record created. | Code VERIFIED. "443, no SNI" VERIFIED-WEB (issue #190 T9 fw 2.5.5; discussion #290 N20 Plus "connected on port 443 with no SNI, routed to 8883"; issue #89 X1 Omni; discussion #205 OZMO 920 "uses port 443 for MQTT, not 8883"). |
| MQTT PUBLISH `iot/scsync/<key>` (during app Wi-Fi setup) | Completes the pending setup slot (`mqtt/server.py:364-377`, `bumper/onboarding.py`). | Not handled (and raises IndexError in the plugin, see 1a). | VERIFIED (code); robot behaviour described in `docs/getting_started/robot-onboarding.md`, tests use payload `b"{}"` at QoS 1. Which models send it: the fork says only "MQTT robots", tests name T10 and GOAT keys. T9 not mentioned. |
| MQTT `iot/atr/<event>/<did>/<class>/<res>/<fmt>` broadcasts | Routed to app subscribers by the broker; clean logs/errors recorded. | Routed by the broker; logged. | VERIFIED |
| MQTT `iot/p2p/<cmd>/<did>/<class>/<res>/helperbot/bumper/helperbot/p/<id>/<fmt>` replies | Matched by request id. | Matched by request id. | VERIFIED |
| `POST /lookup.do` `{"todo":"FindBest","service":"EcoMsgNew"}` (old XMPP robots) | `{"ip":"<BUMPER_ANNOUNCE_IP>","port":5223,"result":"ok"}` with no spaces (`single_paths.py:122-151`); `EcoUpdate` → `{"result":"ok","ip":"3.68.172.231","port":8005}` (a real Ecovacs update server; `settings.py:139-140`, comment "ww: 52.53.84.66 | eu: 3.68.172.231"). | Same, with update IP `47.88.66.164` (`confserver.py:452-477`). | VERIFIED. Not an MQTT-robot call. |
| `* /data_collect/upload/generalData` and `* /api/idi/data_collect/upload/generalData` | Reads query `auth.did, auth.name, auth.mid, auth.res, auth.ts, auth.sign, meta=<url-encoded JSON with bindEvt (cruise|findPet), bindID, ts>`; body = raw JPEG or a JSON map document; stores it; answers HTTP 200, empty body, `text/plain` (`plugins/api/idi.py:41-117`, `bumper/web/server.py:86`). | Missing. | VERIFIED (code). Who calls it is stated inconsistently by the fork itself: `docs/internals/architecture.md` "the robot-originated HTTP path observed in Bumper", `idi.py:43-45` "The device POSTs the raw payload", but `idi.py:33-37` "The app posts the clean log". Which hostname the robot uses is not recorded anywhere in the fork — UNVERIFIED. |
| `GET /ca-certificates.tar.gz` | gzip tar with `ca-certificates/ca-certificates.crt` (Bumper CA first, then — unless `CA_CERT_API_ONLY_BUMPER_CERT=true` — the 138-certificate bundle `bumper/web/static_web/certs/ca-certificates-original.crt`) and `ca-certificates/MD5SUMS` containing `<md5 of the crt>\n` (`single_paths.py:35-87`). Header `Content-Disposition: attachment; filename="ca-certificates.tar.gz"`, type `application/gzip`. | Missing. | Code VERIFIED. Purpose per commit `b4b0756` message: "API for bots to fetch updated CA bundle including self-signed CA". The same commit added a plain-HTTP publish `80 → 8007` on the nginx service (`docker-compose.yaml:127-131`) — so the robot's request is INFERRED to be plain HTTP on port 80. Hostname INFERRED to be `ca.robotww.ecouser.net` (in the SAN list, `bumper/utils/certs.py:30`; and VERIFIED-WEB in discussion #90: edenhaus — "N20 and N20 Pro request CA certificates only after connecting to MQTT", suggests redirecting only `ca.robotww.ecouser.net`; stevester-codes — T80 Omni fw 1.42.2 "sends a DNS query for `ca.robotww.ecouser.net` on boot"). PR #115 itself says bot integration was "not tested yet" (VERIFIED-WEB). Whether a T9/T9+ ever asks for it: UNVERIFIED. |
| `* /api/ota/products/wukong/class/{class}/firmware/latest.json?ver=&module=` | Always "you already run the latest": `{"version":"<ver>","name":"wukong","force":false,"<module|fw0>":{"force":false,"version":"<ver>","size":0,"checkSum":null,"changeLog":"<base64 of 'You are running on bumper, here will no update be provided!'>","extra":{},"url":null,"urls":[]}}` (`plugins/api/ota.py:14-38`). | Missing. | VERIFIED (code). `scripts/api/check-eco-firmware.sh:5-14` documents this endpoint as observed from the **app** (params `did, sn, ver, module, ts, lang, version=v2`; real cloud answers 404 "Not Found" when there is no update). Whether the robot calls it itself: UNVERIFIED. |
| `* /api/appsvr/ota/firmware` | `{"code":-1,"message":"No upgrades at this time"}` (`plugins/api/appsvr.py:362-365`). | Missing. | VERIFIED; app call. |
| Area / DC lookup | `* /api/basis/dc/get-by-area?area=<cc>` → `{"code":0,"data":{"dc":"<na|eu|ap>"}}`; unknown area → `{"code":4000,"msg":"area: area must be one of the following: \"…\""}` (`plugins/api/basis.py:26-41`; map `bumper/utils/utils_area_code_mapping.json`, 230 entries: 205 → `na`, 18 → `ap`, 6 → `eu`, 1 → `dc`; e.g. `us→na`, `de→eu`, `uk→eu`, `au→na`, `jp→ap`). | Missing. | VERIFIED (code). This is the app's `api-base` call. **There is no robot-side area endpoint**: `area.robotww.ecouser.net`, `area.robotcn.ecouser.net`, `dc.robotcn.ecouser.net` appear only as certificate SANs (`certs.py:30-35`); no handler, doc or test mentions what a robot sends there. UNVERIFIED what (if anything) a robot expects. |
| `lg/log.do` | App-facing (clean logs / cleaned map). | App-facing. | VERIFIED. Not a robot call in either code base. |
| `neng` | All `/api/neng/*` handlers are app message-centre stubs (comments "# EcoVacs Home", read `userid` header) (`plugins/api/neng.py`). | 3 of them. | VERIFIED. No robot-originated "neng" handler exists in the fork. |
| `ngiot` / `api-ngiot` | Only as hostnames in the service list / device `service.mqs`, and as the app→server bridge above. | — | VERIFIED. No robot-side HTTP "ngiot" endpoint. |
| Time sync over HTTP | None. `common/getTimestamp` is an app call. Robot clock is set over MQTT (1h). | None. | VERIFIED |

Bottom line for (c): the fork knows of exactly three robot-originated HTTP requests (`lookup.do` for XMPP models, `data_collect` uploads, the CA bundle download) and none of them is documented for the T8/T9/N8 generation.

### 1d. Static data — T9 family

Files: `bumper/web/static_api/{productIotMap,productIotMapUnofficial,configGroupsResponse,configGroupsResponseUnofficial,configNetAllResponse,configNetAllResponseUnofficial,productConfigBatch,productEntryGroup,codePushConfig,updateCheck,updateCheck_mapping,errDetail,commonArea,timezones,voices}.json`, loaded by `bumper/web/static_api/__init__.py:24-93`. They are refreshed from the real Ecovacs API with a real account by `scripts/data/update-eco-data.sh` (`docs/development/static-data-update.md`); last refresh commits `9bb106d` (2026-10-21), `2a6f8f6` (2026-08-15).

T9-family classes in the fork's `productIotMap.json` (383 entries; VERIFIED by script — selection rule: `UILogicId` starts with `T9_` or `model` contains `T9`):

| classid | name | model | UILogicId | materialNo | In local `models.py`? |
|---|---|---|---|---|---|
| `lhbd50` | DEEBOT T9+ | `DEEBOT_OZMO_T9PLUS` | `T9_PRO_G` | 110-2010-1401 | **yes** (`models.py:1471-1489`, materialNo 110-2010-1001) |
| `ucn2xe` | DEEBOT T9 | `DEEBOT_OZMO_T9` | `T9_PRO_G` | 110-2010-0501 | **yes** (`models.py:1490-1508`, materialNo 110-2010-0301) |
| `ipohi5` | DEEBOT T9 | `T9_ECO_INT` | `T9_PRO_G` | 110-2010-0902 | no |
| `um2ywg` | DEEBOT T9+ | `T9_PLUS_ECO_INT` | `T9_PRO_G` | 110-2010-2201 | no |
| `626v6g` | DEEBOT TEO+ | `T9_PLUS_COSTCO` | `T9_PRO_G` | 110-2010-2202 | no |
| `659yh8` | DEEBOT T9 AIVI | `T9_AIVI_INT` | `T9_AF_G` | 110-2011-0101 | no |

(The other names containing "T9" in the map are `T90*`/`AT90*` products — unrelated, `BLAP2`/air monitors.)

Fork `lhbd50` entry verbatim (`productIotMap.json:4070-4087`):

```json
{
  "classid": "lhbd50",
  "product": {
    "UILogicId": "T9_PRO_G",
    "_id": "5f88195e6cf8de0008ed7c11",
    "icon": "603f51243b03f50007b6c2ca",
    "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f51243b03f50007b6c2ca",
    "materialNo": "110-2010-1401",
    "model": "DEEBOT_OZMO_T9PLUS",
    "name": "DEEBOT T9+",
    "ota": true,
    "smartType": "MQ_AP",
    "status": "valid",
    "supportType": {
      "share": true
    }
  }
}
```

Local `lhbd50` entry verbatim (`/home/user/bumper/bumper/models.py:1471-1489`; identical in `bumper-upstream`, so it predates this fork):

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
}
```

Differences that matter to fork code: the fork's entries carry `"smartType": "MQ_AP"` and `"status": "valid"`; `device_info()` uses `smartType` to choose the `scode` block (`payloads.py:175-205`). Local entries have neither key. VERIFIED.

Other T9-family data in the fork (all VERIFIED; complete verbatim JSON in **Appendix B**):

- `configGroupsResponse.json` (53 groups): group `{"id":"5f88158263b43d0008cdcbe7","name":"T9 Family","sort":19}` with robots `ucn2xe`, `659yh8`, `lhbd50`; group `{"id":"636082804b606f6ef7b84222","name":"TEO Family","sort":18}` with robot `626v6g`. `ipohi5` and `um2ywg` have no config-group entry. For all three T9 robots: `"smartType":"MQ_AP"`, `"smartTypes":["MQ_AP"]`, `"service":{"jmq":"jmq-ngiot-de.area.ww.ecouser.net"}` (TEO+: `jmq-ngiot-us.area.ww.ecouser.net`), `"category":"DEEBOT"`, `"protocolVer":""`, one real setup step: "Briefly press the RESET button for 1 second and then release. You will hear that DEEBOT is ready for network setup." / confirm "I've heard the sound". Across all 204 robots in the file the only `service` values are `jmq-ngiot-de.area.ww…` (189), `…-us.area.ww…` (9), `…-jp.area.ww…` (6).
- `configNetAllResponse.json` (244 entries, all with `"mid": ""`): entries with `groupName` `DEEBOT T9+` (`groupId 5f8816506cf8de0008ed7c07`), `DEEBOT T9`, `DEEBOT T9 AIVI`, `DEEBOT TEO+`; `smartType MQ_AP`, `ota false`, same reset-button step.
- `productConfigBatch.json`: `{"cfg":{"supported":{"battery":true,"charge":true,"clean":true,"tmallstand":false,"video":false}},"pid":"5f88195e6cf8de0008ed7c11"}` (T9+) and the same for `"pid":"5f8819156cf8de0008ed7c0d"` (T9). **Local already has both pids** (`plugins/bumper_confserver_portal_pim.py:2845,2857`).
- `productEntryGroup.json`: names only, no class ids; no T9 pid.
- `codePushConfig.json` (`/0/content`): `"t93DH5": {"deploymentKey":{"production":"SfL1sY_6V3jXpve1cm0P1NbWqdDBoGlhCAfs0j","staging":"IVlc9Cp2zblCoF06DpPONjEud0I1I1WgKVF9L","current":"production"},"backupurl":"codepush-base.dc-eu.ww.ecouser.net","version":"1.0.0"}` and `"t9aivi3DH5": {"deploymentKey":{"production":"xfpg077WmAycqI0avmPp2CEneEbPudBW-cIdOO","staging":"WSXU46W-20J2FJYW9cp46zglU7ou9-vGOQpP1","current":"production"},"backupurl":"codepush-base.dc-eu.ww.ecouser.net","version":"1.0.0"}`; matching `updateCheck.json` entries (label `v3`, `package_size` 6771861 / 6772587, `download_url` on `ecovacs-na-codepush.s3.us-west-1.amazonaws.com`) and `updateCheck_mapping.json` `"t93DH5"`, `"t9aivi3DH5"`. These are the app's CodePush bundles for the T9 3-D map screen (INFERRED from the names).
- `plugins/api/appsvr.py:577-578`: `GetAppVideoUrl` key `t9_promotional_video` → `https://globalapp-eu.oss-eu-central-1.aliyuncs.com/public/t9_promotional_video.mp4`.
- No test, doc or script in the fork mentions `lhbd50` or `ucn2xe` (grep over `tests docs scripts AGENTS.md`: only `docs/reference/models.md:32` for T9 AIVI).

Local config-net/config-group data (`plugins/bumper_confserver_portal_pim.py`, 2019-2021 vintage) has **no T9-family entry** (the `mid` values present are `02uwxm, 159, 125, 115, ls1ok3, 141, vi829v, gd4uut, y79a7u, vsc5ia, 123, yna5xi, 0xyhhr, dl8fht, 129, xb83mv, 142, 126, uv242z`). VERIFIED.

### 1e. DNS names, SAN list, certificate generation

Fork — VERIFIED:

- Generation in-process at start-up (`bumper/utils/certs.py:348-419`, called from `bumper/__init__.py:49`) or with `scripts/certs/create-cert.sh`. Skipped when `ca.crt`, `bumper.crt`, `bumper.key` all exist. Introduced by `6c5057c` (2026-02-05, PR #162).
- Key type `CERT_KEY_TYPE` = `ec` (ECDSA P-256, **default**) or `rsa` (`CERT_RSA_KEY_SIZE` 2048-4096) (`certs.py:219-233`, `settings.py:81-82`); script flag `--rsa` (commit `e466799`, PR #291, 2026-10-31).
- CA: subject `O=ecovacs, CN=ECOVACS CA`, `BasicConstraints CA:TRUE` critical, KeyUsage `keyCertSign,cRLSign` critical, SKI, SHA-256, validity `BUMPER_CA_VALID_DAYS` = 6669 days (`certs.py:246-287`).
- Server cert: subject `O=ecovacs, CN=*.ecouser.net`, KeyUsage `digitalSignature` critical, EKU `serverAuth`, SAN list, validity `BUMPER_VALID_DAYS` = 666 days (`certs.py:290-331`). The 666/825-day concern comes from `538f19d` (2025-06-08): "iOS enforces that leaf-certificates are at most valid for 825 days. certifi checks for correct key usage properties."
- `ca.pem` = server key + server cert + CA cert, for mitmproxy.
- SAN list: `IP:127.0.0.1`, `DNS:localhost`, plus for every name in `RAW_DOMAINS` (`certs.py:21-137`) the root domain and a wildcard at **every** label depth (`certs.py:140-216`). Full generated list is in `scripts/certs/create-cert.sh:7`. Names in it that matter for robots:
  - `*.ecouser.net`, `*.ww.ecouser.net`, `*.dc.ww.ecouser.net`, `*.area.ww.ecouser.net`, `*.dc-eu.ww.ecouser.net`, `*.dc-na.ww.ecouser.net`, `*.dc-as.ww.ecouser.net`, `*.dc-aus.ww.ecouser.net`, `*.eu.dc.ww.ecouser.net`, `*.na.dc.ww.ecouser.net`, `*.as.dc.ww.ecouser.net`, `*.ngiot.ww.ecouser.net`, `*.dc-{as,eu,na}.ngiot.ww.ecouser.net`
  - **robot-only zones**: `*.robotww.ecouser.net`, `*.ca.robotww.ecouser.net`, `*.area.robotww.ecouser.net`, `*.dc.robotww.ecouser.net`, `*.jmq-ngiot-eu.dc.robotww.ecouser.net`, `*.robotcn.ecouser.net`, `*.ca.robotcn.ecouser.net`, `*.area.robotcn.ecouser.net`, `*.dc.robotcn.ecouser.net`
  - Aliyun: `*.aliyuncs.com`, `*.iot-as-mqtt.cn-shanghai.aliyuncs.com`, `*.a1zYhiMF5J3.iot-as-mqtt.cn-shanghai.aliyuncs.com`, `*.itls.eu-central-1.aliyuncs.com`, `*.aliyun.com`
  - `*.ecovacs.com` and many shop hosts.
  - Not covered by a wildcard: nothing obvious for `ecovacs.net` (the fork's UI host `https://ecovacs.net/` relies on DNS only; `ecovacs.net` is **not** in the SAN list — VERIFIED by reading `create-cert.sh:7`).
- DNS guidance (`docs/getting_started/dns.md`): wildcard-override `ecouser.com`, `ecouser.net`, `ecovacs.com`, `ecovacs.net`; known patterns table: `lb*.ecouser.net` (load-balancer discovery), `portal*.ecouser.net`, `gl-{country}-api.ecovacs.com`, `api-app*.ecouser.net`, `api-rop.dc-{region}.ww.ecouser.net`, `users-base.dc-{region}.ww.ecouser.net`, `msg*.ecouser.net` (XMPP), **`mq*.ecouser.net`, `jmq-ngiot-*.ecouser.net` (MQTT / NGIoT)**, `*.iot-as-mqtt.*.aliyuncs.com`, `*.itls.*.aliyuncs.com`, plus telemetry hosts. Pi-hole v6 note: `/etc/dnsmasq.d` needs `FTLCONF_misc.dnsmasq_d=true`.
- The fork's old README (`git show 5fdefd3:README.md`, 2024-02-11) names the robot broker host explicitly: "Possible not work for url's `jmq-ngiot-eu.dc.robotww.ecouser.net` and `a2JaaxoKXLq.iot-as-mqtt.cn-shanghai.aliyuncs.com` as it seams they are certificate-pinned".

Local — VERIFIED: SAN file `/home/user/bumper/create_certs/Bumper_SAN.txt` = `ecovacs.com, *.ecovacs.com, ecouser.net, *.ecouser.net, ecovacs.net, *.ecovacs.net, *.ww.ecouser.net, *.dc-eu.ww.ecouser.net, *.dc.ww.ecouser.net, *.area.ww.ecouser.net` (10 names). Go generator: RSA-2048 CA `CN=Bumper CA` and server `CN=Bumper Server`, both 2 years, EKU clientAuth+serverAuth, KeyUsage digitalSignature+keyEncipherment (`create_certs/src/create_certs.go:88-207`).

Gap: local has no `*.robotww.ecouser.net`-family names, no `*.dc-na.ww` / `*.dc-as.ww` / `*.dc-aus.ww`, no ngiot shards, no Aliyun names. Local has `ecovacs.net` names the fork lacks. Whether a T9+ uses a `robotww` hostname is UNVERIFIED (the T9 config-group entry says `jmq-ngiot-de.area.ww.ecouser.net`, which local's `*.area.ww.ecouser.net` covers).

### 1f. Proxy mode

Origin: edenhaus (Robert Resch) commits `6fb5e99` "add proxy mode" and `e7f5d08` "fix proxy" (2022-08-20); reworked by `65fff5b` (2026-09-01). Settings `settings.py:119-123`: `BUMPER_PROXY_MQTT`, `BUMPER_PROXY_WEB` (env, default false), `PROXY_NAMESERVERS = ["1.1.1.1","8.8.8.8"]`, `PROXY_MQTT_DOMAIN = "mq-ww.ecouser.net"`, `PROXY_PUBLISH_TIMEOUT` 10 s. Documentation is three table rows in `docs/configuration/environment.md` ("Forward MQTT/web traffic to the Ecovacs cloud") — no how-to. All VERIFIED.

MQTT proxy (`bumper/mqtt/server.py:317-326`, `408-464`; `bumper/mqtt/proxy.py`):

1. When a **robot** authenticates and supplied a password, Bumper resolves `mq-ww.ecouser.net` through the public resolvers (`utils.resolve`, `bumper/utils/utils.py:138-147`) and opens `mqtts://<robot username>:<robot password>@<ip>:443` with the **robot's own client id**, certificate checks off (`ClientConfig(check_hostname=False, verify_cert=False)`). The port default is `WEB_SERVER_TLS_LISTEN_PORT` (443) (`proxy.py:32`).
2. Every subscription the robot makes locally is repeated on the cloud connection (`server.py:445-454`).
3. Every message the robot publishes is logged and re-published to the cloud with the same QoS, under a `PROXY_PUBLISH_TIMEOUT` guard (`server.py:408-441`).
4. Every message arriving from the cloud is logged; for `iot/p2p` the sender field (topic level 3) is remembered in `request_mapper[request id]` and replaced by `proxyhelper`, then the message is published locally **through the helper bot** (`proxy.py:54-85`). When the robot answers to `proxyhelper` (topic level 6), the original sender is restored before forwarding to the cloud (`server.py:413-424`).
5. On robot disconnect the cloud connection is closed (`server.py:460-464`).

Effect: the real cloud (and therefore the real app) keeps working while Bumper logs every topic and payload in both directions at INFO (`_LOGGER_PROXY`). This is how unknown robot↔cloud MQTT traffic can be learned. Caveats (VERIFIED in code): only robots are proxied (apps are not); nothing is proxied when the robot sends no password; the mapper entry expires after 198 s (`TTLCache(ttl=timeout*1.1)`, `timeout=180`).

Web proxy (`bumper/web/server.py:77-78`, `167-234`): with `BUMPER_PROXY_WEB` the plugin routes are **not registered**; a catch-all `* /{path:.*}` forwards the request (same method, headers, form or JSON body) to the same URL resolved through public DNS, logs request and response at INFO, and returns the body. Exceptions: `/` (web UI) and `/lookup.do` stay local "so bot gets Bumper IP and not Ecovacs". Two defects visible in the code (VERIFIED by reading, not executed): `_validate_and_sanitize_url` only accepts `url.host` **exactly** equal to `ecouser.net` or `ecovacs.com` (`server.py:225-230`), so any real sub-domain raises and the request ends in HTTP 500; and it strips the query string (`server.py:234`). Response status and headers are not propagated (`server.py:205-211`). So in current `main` the web proxy is INFERRED to be effectively non-functional; the MQTT proxy looks intact.

Other "learn unknown traffic" tooling in the fork (VERIFIED): `docker-compose-mitm.yaml` + `configs/mitm-{cmd,mqtt,dns}.py` (mitmproxy with HTTP command de-duplication, MQTT packet decoding, host rewriting), `scripts/api/1-convert-mitmproxy-flows-export.py` ("complete decoded MQTT streams even on TLS port 443"), `scripts/api/check-captured-apis.py` (captured calls vs. route table), `docs/internals/sniffing.md`, and the `DEBUG_LOGGING_API_REQUEST*` switches.

Local has no proxy mode at all (VERIFIED: no `proxy` in `/home/user/bumper/bumper/*.py`).

### 1g. Wi-Fi onboarding (the `feat/robot-wifi-onboarding` work, commits `1fa288d`, `e8c1828`)

What it is — VERIFIED (`docs/getting_started/robot-onboarding.md`, `bumper/onboarding.py`, `bumper/web/plugins/api/iot.py:110-124`, `bumper/mqtt/server.py:364-377`, `bumper/web/plugins/api/appsvr.py:518-524`, `606-647`):

**It is not onboarding without the Ecovacs app.** It is the *server* half of the official app's setup flow. The doc states under "What Bumper does not do": "It does not implement the robot's local setup endpoint (`http://192.168.0.1:8888/rcp.do`, `SetApConfig`). The phone must reach the robot's access point and send the Wi-Fi credentials itself."; "It does not create a DID, password, class, or resource for a factory-fresh robot. The robot must already have usable credentials."; "It does not change the robot's certificate trust."; "It supports one setup at a time."

Flow as implemented:

1. App → `POST /api/appsvr/app.do` `{"todo":"DecodeQrCode","qrcode":"<url with ?sn=…&mid=<classid>>"}` → `{"code":0,"todo":"result","ret":"ok","data":{"supportApp":"global","belongApp":["ecoglobal","yeedi"],"supportRegion":"International","qrType":"config","productCategory":"DEEBOT","code_sn":"<sn>","configGuide":{…config-group robot with mid, name, customSteps…},"configFAQ":{…}}}`. The robot is looked up by class id in the product map, then by product **name** in the config groups (`appsvr.py:606-647`). For `lhbd50` this resolves to the "DEEBOT T9+" config-group robot (INFERRED from the data in 1d).
2. App → `POST /api/iot/devmanager.do` `{"td":"PreWifiConfig…","sck":"<key>","auth":{"userid":"…"}}` → `{"ret":"ok"}`; opens one in-memory slot for that user, TTL 1800 s (`onboarding.py:7`, `31-37`).
3. App → robot AP: `SetApConfig` at `http://192.168.0.1:8888/rcp.do` with "SSID, password, broker data" (doc diagram only; **the fork contains no code, payload field list, AP SSID pattern, or "lb" field description**).
4. App polls `POST /api/iot/devmanager.do` `{"td":"PollSCResult","sck":"<key2>","auth":{"userid":"…"}}`. While pending: `{"ret":"fail","errno":600,"subCode":1,"debug":"Wi-Fi setup is waiting for the robot to connect"}` (`onboarding.py:47-52`; the commit message calls `errno 600 / subCode 1` "the observed pending shape"). The poll key may differ from the `PreWifiConfig` key; the user id links them.
5. Robot joins Wi-Fi, logs in to MQTT, publishes `iot/scsync/<poll key>`. Bumper records `{did, name, type=<class>, resource}` if the sender is a bot with a known name and the key equals the poll key (`onboarding.py:54-93`).
6. Next poll → `{"ret":"ok","did":"…","name":"…","type":"<class>","resource":"…"}`.
7. App → `GetGlobalDeviceList` with `did` → one device. Afterwards the app may call `homed/device/move` (no-op), `device/blacklist/check`, `member/getBindBenefit`, `users/user.do` `SetDeviceNick` — all answered.

Models claimed: none by name. The doc says "for MQTT robots"; requirement 3 is "The robot's class must exist in Bumper's product map". Tests use class `p95mgv` (T10 PLUS) and keys named `t10-…`/`goat-…` ("The setup protocol is class-agnostic for MQTT bots that send scsync", `tests/web/plugins/api/test_iot.py:406`). Real-device confirmation is not stated; a later user report (discussion #290, N20 Plus, VERIFIED-WEB) says "first pairing on 0.4.1 went through" but re-adding on `main` failed with app error `(,-9002)` and an empty discovery list. Earlier maintainer position (issue #89, 2025-05-27, VERIFIED-WEB): "QR-code registration isn't implemented yet … add the bot over the cloud service", i.e. onboard on the real cloud first, then redirect DNS.

Local: `PreWifiConfig`/`PollSCResult` both answer a bare `{"ret":"ok"}` (`plugins/bumper_confserver_portal_iot.py:63-74`), no `DecodeQrCode`, no `scsync`, no `setApConfig` in the service list, no T9 config-group data. VERIFIED.

### 1h. Robot clock sync (the `fix/robot-clock-sync` work, commits `072d564`, `3add483`)

- **Problem** (commit message, VERIFIED): "The robot's time module has no handler for `setTimeZone`; that is an app-to-cloud call, so the connect-time sync never reached the robot and a bot that was never cloud-connected kept its unset RTC default."
- **Before** (`14a8b16`, 2026-01-19): on connect Bumper sent p2p `setTimeZone` with payload `{"header":{"pri":2,"ts":"<ms>","tzm":<min>,"ver":"0.0.22"},"body":{"data":{"tzm":<min>,"bdTaskID":"<µs>"}}}` and waited for a reply.
- **Fix** (`bumper/mqtt/server.py:509-549`): on every robot connect, if `SYNC_TIMEZONE=true` (default **false**, `settings.py:55`), publish without waiting, as legacy JSON commands from the helper bot:
  - topic `iot/p2p/SetTime/helperbot/bumper/helperbot/<did>/<class>/<res>/q/<4 letters>/j`, payload `{"ts": <unix ms>, "tsInSec": <unix s>}`
  - topic `iot/p2p/SetTZ/helperbot/bumper/helperbot/<did>/<class>/<res>/q/<4 letters>/j`, payload `{"offset": <minutes east of UTC>}`
  - Note the payloads are bare objects, **not** wrapped in `{"header":…,"body":{"data":…}}`.
  - Offset comes from `TZ`; `utils.get_tzm_and_ts()` raises when the offset is 0/UTC (`bumper/utils/utils.py:107-117`), so with `TZ=UTC` nothing is sent and an exception is logged (INFERRED from the code).
- Which robot it was verified on is not stated (the maintainer's own robots per `docs/reference/models.md` are a T10 PLUS and a GOAT O500). Whether T9 firmware understands `SetTime`/`SetTZ`: UNVERIFIED.

---

## 2. What the fork says about robots, apps, certificates, known problems

### 2.1 Supported / tested robots (`docs/reference/models.md`, VERIFIED)

"Reported working" MQTT list: DEEBOT 900 (`ls1ok3`), 600 (`dl8fht`), **OZMO 950 (`yna5xi`)** — all three "Reported as working by the previous fork"; **T10 PLUS (`p95mgv`,`rss8xk`) fw 1.7.2 "Confirmed by the maintainer"**; **T9 AIVI (`659yh8`) "Reported as compatible" (#277)**; **N8+ (`7bryc5`,`b2jqs4`) (#277, #283)**; **N8 PRO CARE (`s1f8g7`) (#288)**; T20e OMNI (#114); OZMO 920 (`vi829v`) fw 1.8.2 — "require RSA rather than EC certificates" (#205); N20 (`edoodo`,`kr0277`) — RSA (#156); N20 Plus (`buom7k`) — RSA (#290); **X1 OMNI (`1vxt52`,`1b23du`) fw 1.15.7/2.3.9 "Reported as possibly compatible" (#51)**; U2 PRO (`7j1tu6`) fw 1.4.9 "may require RSA"; N30 Plus (`va8ygm`,`xw7zp9`) fw 1.27.0 — RSA (PR #291).

"Model-specific certificate changes": T10 PLUS fw **1.7.5** and GOAT O500 need the robot's CA files replaced over UART.

"Connection or certificate blockers": T20 OMNI fw 1.22.0 "Reported not to run"; a "Bluetooth" block (X9 PRO OMNI, T80 OMNI, T30S COMBO, T90 PRO OMNI, X11, X8 PRO OMNI, T50 MAX PRO OMNI) "Reported not to run", several with `Cmd interface: disabled`.

Not listed anywhere: **T9+ `lhbd50`, T9 `ucn2xe`, any T8**. The page says "A missing model has not been reported here; that does not mean it is unsupported."

Troubleshooting order given by the page: 1 certificate pinning, 2 key type ("Some robots only offer RSA in their client hello while Bumper generates an EC key. Set `CERT_KEY_TYPE=rsa` and `CERT_RSA_KEY_SIZE=2048`"), 3 transport, 4 DNS.

### 2.2 T8 / T9 / N8 / X1 specifics from issues and discussions (VERIFIED-WEB)

| Source | Content |
|---|---|
| **Issue #190 "Issue with T9 on FW version 2.5.5"** (kyuzumaki, 2026-03-14, Bumper 0.3.0, closed 2026-07-30) | Log: `BadHttpMethod: 400, message: … Invalid method encountered:` + raw bytes. Reporter: "the robot tries to connect to the mqtt server on port 443 instead of 8883." Swapping the ports made the robot connect but broke the app; a VLAN + port-forward of the robot's 443 worked. Maintainer: HTTPS and MQTTS share 443, "The routing is done based on the requested domain (SNI)", use the shipped nginx/traefik. Model is "Deebot T9" (class id not given). **No certificate problem is reported once the port is right** → INFERRED: T9 fw 2.5.5 accepted Bumper's self-signed certificate without robot modification (key type in use not stated). |
| Discussion #277 (2026-10) | njmdietrich: "full compatibility" with **T9 AIVI**; dustinzinnj: two **N8+** "work well". No firmware, cert or client details. |
| Discussion #283 (2026-10-18) | Bumper 0.4.1 + nginx on 443; Home Assistant core Ecovacs integration in self-hosted mode (REST `:8007`, MQTT `mqtts :8883`); **N8+ "works fully"**; N79S (XMPP) returns empty replies. |
| Discussion #288 (2026-10-21) | **N8 PRO CARE** + Home Assistant "connected easily". |
| Discussion #98 (2025-07-16) | Question about OZMO T8 AIVI, no replies. |
| Discussion #306 (2026-11-08) | User with a **T8**: Bumper UI shows only helperbot, "no idea how to add a vacuum"; unanswered. |
| Issue #89 (X1 Omni, 2025-05/06) | Same `BadHttpMethod … b'\x10\\'` symptom; maintainer: "bots can send `MQTT` request on port `443` instead `8883`"; nginx log shows the bot's MQTT traffic arriving with **empty SNI**; solved by putting nginx in front. Also: QR registration then not implemented — "add the bot over the cloud service". |
| Discussion #51 | X1 Omni works; U2 Pro did not in early 2024 (no root cause). |
| Discussion #290 (N20 Plus) | EC cert → "no shared cipher" every 5 s; RSA fixes it; "No certificate unpinning on the robot was needed"; robot "connected on port 443 with no SNI, routed to 8883"; IPv6 on the Docker bridge broke nginx→Bumper. |
| Discussion #205 (OZMO 920 fw 1.8.2) | "the 920 firmware rejects EC certificates entirely"; "uses port 443 for MQTT, not 8883"; controlled with deebot-client v18; official app only worked as patched 2.3.5 via the legacy script. |
| Discussion #156 (N20) | Wireshark: N20 ClientHello "only supporting RSA"; N10 "never connect again" after a firmware update; maintainer cannot confirm whether N20 enforces certificate checks. |
| Discussion #90 (T80 Omni) | Robot → `ssl.SSLError: [SSL: SSLV3_ALERT_BAD_CERTIFICATE]` (visible only at DEBUG); UART shows `Cmd interface: disabled`; `ca.robotww.ecouser.net` DNS query at boot (fw 1.42.2); edenhaus: N20/N20 Pro fetch CA certs after MQTT connect, changing the cert over USB worked on his bots. Maintainer: "recent `bot-firmware` uses certificate pinning". |
| Issue #84 → Discussion #97 (X9) | `SSLV3_ALERT_CERTIFICATE_UNKNOWN :: possible cert pinning`; "To register the robot, you must use the official Ecovacs cloud." Advice: "if the robot is working fine, I would not do the update." |

INFERRED summary for the T8/T9/N8 generation: reported working with no robot-side certificate change (N8+, N8 Pro Care, T9 AIVI, and T9 fw 2.5.5 once 443 is routed). None of those reports states EC vs RSA. Nothing in the fork says whether a T9+ validates the server certificate.

### 2.3 Ecovacs Home app versions

- Current README: "The official Ecovacs app works with Bumper once it is patched, and the patch is not tied to an app version anymore - there is no version table to keep." (VERIFIED)
- Older README table (`git show 95fa763^:README.md`, VERIFIED): Ecovacs Home 2.2.1 ✅, **2.4.1 ✅ "Works best"**, 2.4.3 ✅, **≥ 2.4.4 needs certificate-pinning bypass**; "Deebot 4 Home Assistant 2.1.2 ✅", "EcovacsBumper (HA integration) 1.5.3 ✅".
- `docs/internals/sniffing.md`: capture with Ecovacs Home 2.4.1 on an API-28 emulator. Maintainer in #205 (VERIFIED-WEB): recommends 3.11.0 with the new script, 2.3.5 with the legacy script; `AGENTS.md` mentions 3.11.0, 3.12+ and 3.15.1.
- `docs/internals/certificate-unpinning-app.md` + `AGENTS.md` (VERIFIED): the app pins **only MQTT** (a certificate embedded in a `classes*.dex` loaded into Paho's `SSLSocketFactory`); everything else is fixed by `android:debuggable="true"` activating the app's own `<debug-overrides>` for user CAs; the NGIoT channel (`jmq-ngiot-*.ecouser.net`, Aliyun) uses a native mbedTLS stack that reads only the system CA store; an **arm64** device is required (React Native/Hermes); the app's HTTP timeout is 15 s. Tooling: `scripts/app/create-unpinned-app.sh`, `scripts/app/apk-patch/patch-mqtt-trust.py` (commit `3d1b908`, 2026-10-18).
- iOS: install and fully trust the CA (`docs/usage/mobile_app.md`); no pin bypass described for iOS. Maintainer in #205: "Mowers still have a cert problem. One domain ignores unpinning, so map editing fails."
- "the app connects to `mq*.ecouser.net` on port `443` … The host is built into the app, not read from the REST service list" (`docs/internals/architecture.md`).

### 2.4 Robot-side certificate verification

- `docs/internals/certificate-unpinning-bot.md` (VERIFIED): "tested only on a `T10 PLUS`". It describes replacing the robot's CA files with Bumper's CA over the serial console (helper `scripts/device/install-bot-certs-serial.py`); the steps are in that document and are not reproduced here. "Certificate changes made in this step may be reverted by a factory reset or firmware update. It is recommended to first connect your bot to the official Ecovacs cloud and complete the initial setup before replacing the certificates."
- `docs/internals/authentication.md` "The robot on the wire": "TLS is verified against the CA the robot trusts. That CA is the one Bumper serves at `/ca-certificates.tar.gz`." Also: the robot "is provisioned with the server address and a local identity"; newer robots use MQTT "with the serial number or device id as the client id, the model as the class id, and a resource name".
- `docs/getting_started/robot-onboarding.md`: "Some firmware trusts an embedded Ecovacs CA and will not accept Bumper's generated certificate without a device-side change."

### 2.5 Known problems stated by the fork

- README: "Branches `main`/`dev` are under active development and may be unstable."
- `docs/internals/architecture.md` opens with a "work in progress and may contain inaccuracies" disclaimer.
- `docs/internals/authentication.md` "Known gaps": signatures not verified, any password logs in, `USE_AUTH` is a code constant, fixed e-mail code, etc.
- XMPP "has the fewest current reports … more likely to need debugging".
- Video/camera not implemented (issue #89 comment 13).
- Docker + IPv6 bridge breaks nginx→Bumper (#290).

---

## 3. Git history relevant to the keywords

`git log --all --oneline -i --grep=<kw>` over 908 commits. **No commit message mentions** `T9`, `T8`, `N8`, `lhbd50`, `ucn2xe`, `jmq`, `ntp`, `ota`, `443`, `qos` or `dc` (VERIFIED: empty results; `950` only matches the 2019 `ozmo950` merges `da9d2bb`/`ef79236` inherited from bmartin5692, and a mypy bump). Model knowledge lives in docs and static data, not in commit messages.

| Hash | Date | Subject | Relevance |
|---|---|---|---|
| `da9d2bb`, `ef79236` | 2019-10-06 | Merge … `ozmo950` | Original 950 (JSON) support from upstream; shared ancestry with local. |
| `106fbdc` | 2021-06-11 | increase wait_resp_timeout_seconds to 60 as my robot takes sometime 50 seconds for a response | edenhaus; later reverted to 10 s by `c1d325c`. |
| `c999be7` | 2022-01-30 | migrate from hbmqtt to amqtt | |
| `6a58d8f` | 2022-03-07 | amqtt.client is not working correctly. Using gmqtt instead | Helper bot client swap (later aiomqtt, `b125800` 2025-04-03). |
| `6fb5e99`, `e7f5d08` | 2022-08-20 | add proxy mode / fix proxy | 1f. |
| `d07ba47` | 2022-08-20 | allow self signed certs | Proxy client. |
| `92d7372`, `2212f7e` | 2023-10/11 | large refactors | Introduced `basis/dc/get-by-area`, `data_collect/upload/generalData`, `ota/products/wukong`, `RobotControl`, `setApConfig`, update-server setting. |
| `edaa9a5` | 2023-11-06 | feat: add clean log support | `iot/atr/+/+/+/+/+` subscription, lg/log.do from DB. |
| `1eea8a0`, `43f03d1` | 2025-04-27/30 | bigger refactor … fixes for newer app version | Introduced `iot/endpoint/control`, `x-ngiot-*`, p2p dialect, `new-perm/token/sst/issue`. |
| `538f19d` | 2025-06-08 | Adjust certificates so they are trusted by modern clients | 825-day leaf, key usage. |
| `f844fe5`, `fd156ad`, `2d42c79` | 2025-06…12 | bot certificate unpinning docs | T10 PLUS UART guide. |
| `b4b0756` | 2025-10-01 | feat: Add ca-certificates download endpoint (#115) | `/ca-certificates.tar.gz`, port 80 publish, `CA_CERT_API_ONLY_BUMPER_CERT`. |
| `58778cd` | 2025-12-20 | docs: add certificate unpinning guide for Ecovacs Goat | |
| `14a8b16` | 2026-01-19 | refactor: multiple enhancements and updates | First (wrong) `setTimeZone` sync. |
| `c125492` | 2026-02-01 | possible fix/enhance by remove @ecovacs from username on mqtt auth | Username clean-up. |
| `6c5057c`, `21f1bd7`, `201ad2c` | 2026-02-05/07 | Generate certificates if they don't exist (#162) | In-process certs, `CERT_KEY_TYPE`. |
| `6b0bafc`, `3d1b908` | 2026-02-03, 2026-10-18 | app cert-unpinning; containerize app patching and unpin MQTT | App tooling. |
| `cc4be30` | 2026-04-21 | chore: update cert domain list | SAN list. |
| `089b60b` | 2026-08-04 | fix(#253): remove 'clean_V2' to 'clean' rewrite in mqtt helper | The helper used to rewrite `clean_V2`→`clean`; removed so `clean_V2` (the command T9-generation robots use — UNVERIFIED for T9, per other sources) passes through unchanged. |
| `2a6f8f6`, `8cfee7d`, `9bb106d` | 2026-04…10 | refresh Ecovacs product configs / static sources | Current T9-family data. |
| `65fff5b` | 2026-09-01 | use amqtt verify_cert, drop proxy subclass | Proxy on amqtt 0.12. |
| `48e8352` | 2026-10-20 | feat(core): answer the NGIoT bridge like the app expects | `x-ngiot-*`, errno 4200. |
| `389fcf4`, `8433696` | 2026-10-20/25 | store the maps and the pictures the robot uploads | data_collect storage, `GetCleanedMap`. |
| `bfbbf03`, `9e184a6` | 2026-10-20/31 | name the errors of the robot; live robot error reporting | |
| `62791b1` | 2026-10-21 | NGIoT and let the MQTT server restart when a client stays connected | |
| `12b476c` | 2026-10-21 | implement api gaps the app runs into | incl. "the firmware the robot runs" (OTA answer). |
| `d2c669f` | 2026-10-25 | check the mqtt client against the account | `USER_CLASS_IDS`, robots shared with every account. |
| `b227e3f` | 2026-10-25 | answer a device call from the robot or say it is offline | 4200 offline for legacy bridge. |
| `c1d325c` | 2026-10-25 | keep the helper bot inside the app timeout and save firmware version | 10 s wait. |
| `95fa763`, `0e5f407`, `ea735dd` | 2026-10-25…31 | model compatibility docs | 2.1. |
| `e466799` | 2026-10-31 | add option to generate rsa keys | PR #291 (N30 Plus). |
| `424c9c9` | 2026-10-31 | retrieve exceptions from the bot timezone task | |
| `072d564`, `3add483` | 2026-11-07 | sync robot clock with native SetTime and SetTZ | 1h. |
| `1fa288d`, `e8c1828` | 2026-11-07 | finish robot Wi-Fi setup when the robot connects | 1g. |

A removed `CHANGELOG.md` (`git show bf6890c^:CHANGELOG.md`) lists the endpoints added in the fork's `v0.1.1` and "Unreleased" (matches Appendix A).

---

## 4. Prioritised list — what /home/user/bumper most likely needs for a T9+ to connect, be listed, be controlled, stay connected

Assumption: the robot keeps its factory identity and is steered to Bumper by DNS (the only method the fork documents as working). Client is either Home Assistant/deebot-client (legacy `devmanager.do`) or the official app.

| # | Item | Mark | Local state | Evidence | Confidence |
|---|---|---|---|---|---|
| 1 | **MQTT must be reachable on TCP 443** for the robot (TLS, often without SNI). Either ship/require the SNI proxy (default route → MQTT) or demultiplex in-process. | **REQUIRED** | Only an nginx example (`example/docker-compose/nginx/nginx.conf`); the image alone serves HTTPS on 443. | Issue #190 (T9 fw 2.5.5) is exactly this; same for X1 (#89), N20 Plus (#290), OZMO 920 (#205); fork `configs/nginx.conf:28-41`. | High that 443 is needed for T9; the T9+ specifically is INFERRED from T9. |
| | Design note (INFERRED): because robots send no SNI, an in-process solution cannot rely on SNI. Local already terminates MQTT TLS itself and feeds amqtt through `Broker.external_connected` (`mqttserver.py:347-357`), so one TLS listener on 443 could peek the first decrypted byte (`0x10` = MQTT CONNECT, which is exactly the byte in the `BadHttpMethod … b'\x10\\'` error) and hand the stream to the broker or to aiohttp. The fork does not do this. | | | | |
| 2 | Product-map entry for `lhbd50` so the robot appears in device lists. | **REQUIRED** | **Already present** (`models.py:1471-1489`). Optional sync of `materialNo`, `smartType`, `status`. | 1d. | High |
| 3 | JSON command relay `POST /api/iot/devmanager.do` (`payloadType "j"`) with reply matching on `iot/p2p/…/helperbot/bumper/helperbot/p/<id>/j`. | **REQUIRED** | **Already present** (`mqttserver.py:177-208`, `133-175`). Harden: unknown `toId` currently raises (None subscript). | 1a. | High |
| 4 | DNS + SAN coverage for the hostnames the robot dials. T9 config data points at `jmq-ngiot-de.area.ww.ecouser.net`; fork docs say `mq*.ecouser.net`, `jmq-ngiot-*.ecouser.net`. | **REQUIRED** (DNS) / **LIKELY** (SAN, only if the robot checks names) | SAN has `*.ecouser.net`, `*.ww…`, `*.dc.ww…`, `*.area.ww…`, `*.dc-eu.ww…`. Missing: `*.dc-na.ww`, `*.dc-as.ww`, `*.dc-aus.ww`, ngiot shards, all `robotww`/`robotcn` names. | 1e. Which exact host a T9+ uses: UNVERIFIED in the fork. | Medium |
| 5 | Server key type the robot can negotiate. Fork users needed **RSA** for 920/N20/N30/U2. | **LIKELY** (already satisfied) | Local generator is RSA-2048 and TLS 1.0+ is allowed — the safer side. Do not copy the fork's EC default. | 2.1, 2.2. No report for T9/N8 either way. | Medium |
| 6 | Tolerant broker plugin: guard topic depth, handle `iot/scsync/<key>`, decode with `errors="replace"`, strip `@…` from usernames, treat realm `USER` as app. | **LIKELY** (stability; "stay connected") | Unguarded `[6]` index and strict decode (`mqttserver.py:495-507`); no `USER` realm. | Fork `mqtt/server.py:234-235`, `358-381`, `497-507`; commits `c125492`, `d2c669f`. | Medium (effect of the local exceptions on amqtt not tested) |
| 7 | Honest online/offline state: reset connection flags at start-up; answer "endpoint offline" (`errno 4200`) quickly when the robot has no broker session instead of a 10 s timeout. | **LIKELY** | Flags never reset; always waits 10 s. | Fork `__init__.py:55-57`, `iot.py:56-63,100-105`, `envelope/bridge.py`. | Medium |
| 8 | NGIoT bridge `POST /api/iot/endpoint/control[/v2]` with `x-ngiot-*` headers. | **REQUIRED for the current official app; not needed for `devmanager.do` clients** → **LIKELY** overall | Missing. | Fork added it "for newer app version" (`1eea8a0`/`43f03d1`), `AGENTS.md` NGIoT section, device `service.mqs`. Whether the app uses it for a `T9_PRO_G` UI: UNVERIFIED. | Medium |
| 9 | Richer `GetGlobalDeviceList` entries: `pid` (local emits `pip`), `service{jmq,mqs}`, `scode`, `homeId`, `bindTs`, `updateInfo`, `otaUpgrade`, `status`; `did` filter. | **LIKELY** (official app) / NICE (HA) | Minimal entry. | 1b. | Medium |
| 10 | OTA "no update" answers (`/api/ota/products/wukong/class/{class}/firmware/latest.json`, `/api/appsvr/ota/firmware`). Keeps the app from offering updates; newer firmware is where pinning appeared on other models. | **NICE-TO-HAVE** | Missing. | 1c; T10 PLUS 1.7.2 vs 1.7.5 in 2.1; "I would not do the update" (#84). No evidence that T9 firmware ever gained pinning. | Low-medium |
| 11 | Robot clock push on connect (`SetTime {ts,tsInSec}`, `SetTZ {offset}`), opt-in. Relevant for a robot kept off the internet (schedules, DND, log timestamps). | **NICE-TO-HAVE** (LIKELY if the robot is fully isolated) | Missing. | 1h. Not verified on T9. | Low-medium |
| 12 | Clean logs from `iot/atr/{onStats,reportStats,onLastTimeStats}` and `lg/log.do` answered from storage (local forwards an XML query that a JSON robot cannot answer). | **NICE-TO-HAVE** | XML-only. | 1a/1b. | Medium |
| 13 | CA bundle endpoint `GET /ca-certificates.tar.gz` on plain HTTP :80 for `ca.robotww.ecouser.net`. | **NICE-TO-HAVE** (contingency) | Missing. | Only N20/N20 Pro/T80 are reported to ask for it; untested by the fork's author (PR #115). | Low for T9+ |
| 14 | Server side of app Wi-Fi setup: `DecodeQrCode`, `PreWifiConfig*`/`PollSCResult` state machine, `iot/scsync`, T9 config-group/config-net data, `setApConfig` in the service list, `homed/device/move`, `device/blacklist/check`. | **NICE-TO-HAVE** (needed only to re-pair through Bumper with the app) | Stubs only; no T9 config data. | 1g. Still needs the phone to reach the robot AP and a certificate the robot accepts. | Medium |
| 15 | Robot uploads `/data_collect/upload/generalData` (+ `/api/idi/…`) answered 200-empty. | **NICE-TO-HAVE** | Missing (404 today). | 1c. Whether a T9+ posts there: UNVERIFIED. | Low |
| 16 | MQTT proxy mode + unmatched-request logging, to learn what a T9+ really does before cutting it off from the cloud. | **NICE-TO-HAVE** (high value as a research tool) | Missing. | 1f. | — |
| 17 | The remaining ~190 app endpoints, CodePush data (`t93DH5`), app patch tooling. | **NICE-TO-HAVE** (official app only) | Missing. | Appendix A; 2.3. | — |

Not needed from the fork: XMPP changes, GOAT pages, shop/`osmall` stubs, the envelope/`bind` framework (a design choice, not behaviour).

### Licence — can code/data be ported?

- Both projects are GPL-3 (fork `GPL-3.0`; local `GPL-3.0-or-later`). Fork code may be copied or adapted into the local tree under GPL-3; keep copyright/attribution notices and note the origin. Mixing in GPL-3.0-only code makes the combined work effectively GPL-3.0 for those parts (INFERRED; not legal advice).
- Static JSON (`productIotMap.json`, config groups, …) is output of the Ecovacs cloud API fetched with a user account; the fork applies no separate licence to it. The local repo already ships older data of the same origin. Copyright status of that data is not addressed by either project — UNVERIFIED.
- `bumper/web/static_web/certs/ca-certificates-original.crt` (138 public CA certificates, described as a "copy of original CA certificates") has no stated provenance or licence in the fork — UNVERIFIED.
- Fork runtime differences to budget for when porting code rather than ideas: Python ≥ 3.13, `aiomqtt` helper bot, `cachetools`, `cryptography`, `pwdlib`, a repository/`identity` DB layer, and the envelope/`bind` decorators — none of which exist locally.

---

## 5. What I could not determine

1. Whether a T9+ (`lhbd50`) has ever been run against this fork — no report found.
2. Which hostnames, ports and HTTP requests a T9+ itself makes at boot (the fork records only "443, no SNI" for a T9 and the generic host patterns). No robot-side capture for the T8/T9/N8 generation exists in the repository.
3. Whether a T9/T9+ validates the server certificate chain or hostname, and whether EC keys work for it. Reports show no certificate complaints for T9 fw 2.5.5, T9 AIVI, N8+, N8 Pro Care, but none states the key type.
4. The robot AP SSID pattern, the `SetApConfig` payload fields (server/"lb" address etc.) and any way to provision a robot without the Ecovacs app — the fork explicitly does not implement this and documents only the URL `http://192.168.0.1:8888/rcp.do` and the name `SetApConfig`.
5. What `area.robotww.ecouser.net` / `dc.robotcn.ecouser.net` serve — present only as SANs.
6. Whether `SetTime`/`SetTZ` are understood by T9 firmware; on which model the fix was validated.
7. Whether the official app drives a `T9_PRO_G` robot through `endpoint/control` or `devmanager.do`.
8. amqtt 0.12's TLS context defaults (not read; the fork does not vendor amqtt).
9. GitHub pages were read only through WebFetch summaries; `api.github.com` and the GitHub MCP tools were not available for this repository, so issue/discussion text is second-hand and the discussion list may be incomplete (search pages showed load errors). Discussions #56, #81, #97, #99, #109, #121, #135, #186, #253, #255, #264, #267, #289 were not opened.
10. The fork's test-suite was not executed (dependencies not installed); all behaviour statements come from reading code.

