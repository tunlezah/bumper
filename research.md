# Research: adding the Ecovacs DEEBOT T9+ to Bumper

Status: research only. No code in this repository was changed.
Date: 2026-11-14. Repository state researched: `tunlezah/bumper` at `f3115b9`.
Second pass, same day: section 16 (client-side changes for the auto-empty station, air freshener and mopping) and an unmodified reference copy of deebot-client 18.7.0 in `third_party/deebot-client/`.

This document is written for an implementing agent. It says what a T9+ is on the wire, what this fork already does for it, what is missing, in what order to build it, which repository conventions the change must follow, and how to prove it works. Detailed evidence (full command tables, verbatim data, route diffs, issue summaries) is in `research/appendices/`; this file is meant to be sufficient on its own, and where the two disagree this file wins (see section 14).

## Contents

1. Verdict and plan in brief
2. How to read the evidence
3. What "T9+" means: device classes and identity
4. How the robot reaches a cloud (robot side)
5. The protocol: topics, envelope, commands
6. Controllers: what will drive the robot
7. What this repository does today for a T9+
8. Gaps and defects that matter
9. Work packages, in order
10. Repository conventions the change must follow
11. Verification plan
12. Open questions and owner decisions
13. Reference implementations and licences
14. Corrections to the appendices
15. Sources
16. Client-side changes: auto-empty station, air freshener, mopping

---

## 1. Verdict and plan in brief

**It is feasible, and most of it already works.** The T9+ belongs to the Ecovacs "950-family" generation (MQTT transport, JSON payloads). Bumper's job for this generation is model-agnostic: accept the robot's MQTT connection, list it, relay opaque JSON commands, and fan out the robot's broadcasts. This fork already does all four. In a hardware-free run during this research, the real `deebot-client` 18.7.0 library (the one Home Assistant uses) discovered a simulated `lhbd50` robot through an unmodified copy of this Bumper, relayed 146 command messages, raised 16 event types and rendered a map (section 7.2).

**Nobody has publicly reported a T9+ on any Bumper fork.** Evidence for siblings is good (T9, T9 AIVI, T8 AIVI, N8+, OZMO 950), so the remaining risk sits in three things only a real robot can settle: which class id the unit reports, whether its firmware accepts Bumper's certificate, and whether its MQTT connection reaches the broker.

What "adding the T9+" actually consists of, in priority order:

| # | Work | Why | Size |
|---|---|---|---|
| 1 | Add the missing T9-family classes to the product map (`um2ywg`, `626v6g`, `ipohi5`, `659yh8`) | A retail T9+ may report `um2ywg`, not `lhbd50`. A class missing from the map is silently dropped from the device list | Small |
| 2 | Make MQTT reachable on TCP 443 a first-class, documented deployment (and consider demultiplexing in-process) | This generation dials MQTT on 443, not 8883. This is the commonest reason these robots "won't connect" | Small (docs/compose) to medium (in-process) |
| 3 | Harden the command relay for a robot that is polled heavily: fix the helperbot memory leak, answer "offline" immediately, return JSON errors instead of HTTP 500, refresh the stored robot record, make failed TLS handshakes visible | Home Assistant sends ~150 commands at start-up and polls continuously; today every response is retained forever and every command to an offline robot blocks 10 s | Medium |
| 4 | Answer clean-log requests for JSON robots without asking the robot in XML | Today each request blocks 10 s and fails | Small |
| 5 | Certificate SAN and DNS documentation updates | Non-EU regions and newer host-name schemes are not covered | Small |
| 6 | Tests: unit tests, a harness case with a simulated `lhbd50`, optional end-to-end test with `deebot-client` | Repository rule: behaviour changes are characterised | Medium |
| 7 | Docs: Home Assistant guide, compatibility table, changes log | | Small |
| 8 | Optional: clock sync on connect, OTA "no update" answers, proxy/learning mode, robot upload stubs | Robustness for a robot kept off the internet | Small each |

**Recommended acceptance target: Home Assistant's built-in Ecovacs integration in self-hosted mode.** The official Ecovacs Home app is a separate, much larger project (section 6.3) and should not be in scope for "T9+ support".

**Known limit that Bumper cannot fix:** `deebot-client` has no T9+-specific definition; it treats `lhbd50` as an OZMO T8 AIVI. Home Assistant therefore shows no auto-empty-station or air-freshener entities for a T9+. Raw commands still pass through Bumper, so the station can be driven with custom commands, but entities need a `deebot-client` change. Section 16 outlines that change; a single new hardware-definition file would cover the station switch, the "empty now" button and the air-freshener consumable.

**Before writing code, run the capture in section 11.3 if a robot is available.** It takes an hour and removes the three big unknowns.

---

## 2. How to read the evidence

Nine research agents worked in parallel on: this repository's code, the MVladislav fork, upstream and the edenhaus fork, `deebot-client`, `ecovacs-deebot.js`, robot-side networking, controllers, device identity, and verification. Their full reports are the appendices.

Confidence labels used below:

| Label | Meaning |
|---|---|
| **Verified** | Read in source code or data at the cited location, or executed in the research sandbox |
| **Probed** | Observed by running this repository's code against a simulated robot. Says what Bumper does, not what a real T9+ does |
| **Reported** | Stated by a robot owner or maintainer in an issue or discussion. GitHub pages were read through a fetch tool that returns summaries, so wording is second-hand. Re-read the linked page before quoting |
| **Inferred** | A conclusion drawn from verified facts; the reasoning is given |
| **Unknown** | Not established by anything available. Needs a real robot |

Nothing in this research touched a real robot, a phone, or the Ecovacs cloud.

Paths without a prefix are in this repository. `MV:` is `MVladislav/bumper` at `8bf91b9` (2026-11-12). `EDEN:` is `edenhaus/bumper` `dev` at `6e9f3de` (archived 2025-09-09). `DC:` is `DeebotUniverse/client.py` (deebot-client) at its head of 2026-11-08; PyPI release 18.7.0 is what Home Assistant pins. `EDJS:` is `mrbungle64/ecovacs-deebot.js`.

---

## 3. What "T9+" means: device classes and identity

### 3.1 The T9+ is not one class id

Every Ecovacs robot has a six-character device class (also called `mid` or `classid`). The robot reports it itself, in its MQTT client id. Retail units sold as "DEEBOT T9+" have been reported with two different classes, and a third bundle is the same product under another name.

Worldwide T9 family (all Verified in the product maps of MV, EDJS and EDEN; all are `smartType` `MQ_AP`, meaning Wi-Fi access-point provisioning plus MQTT):

| Class | Name | `model` | `UILogicId` | `_id` (= `pid`) | In `bumper/models.py` | deebot-client definition |
|---|---|---|---|---|---|---|
| `lhbd50` | DEEBOT T9+ | `DEEBOT_OZMO_T9PLUS` | `T9_PRO_G` | `5f88195e6cf8de0008ed7c11` | yes, line 1472 | T8 AIVI file (symlink) |
| `um2ywg` | DEEBOT T9+ | `T9_PLUS_ECO_INT` | `T9_PRO_G` | `608b9981fc527c00087fddf1` | **missing** | T8 AIVI file (symlink) |
| `626v6g` | DEEBOT TEO+ (Costco T9+ bundle) | `T9_PLUS_COSTCO` | `T9_PRO_G` | `636083207fe5cb0215de8577` | **missing** | T10 PLUS file (symlink; has station) |
| `ucn2xe` | DEEBOT T9 | `DEEBOT_OZMO_T9` | `T9_PRO_G` | `5f8819156cf8de0008ed7c0d` | yes, line 1491 | T8 AIVI file (symlink) |
| `ipohi5` | DEEBOT T9 | `T9_ECO_INT` | `T9_PRO_G` | `608b98c9d18cbd0008e2fd72` | **missing** | T8 AIVI file (symlink) |
| `659yh8` | DEEBOT T9 AIVI | `T9_AIVI_INT` | `T9_AF_G` | `60361d6134bf63000719d2e1` | **missing** | T8 AIVI file (symlink) |

Owner reports (Reported; details in appendix H section 1.4):

- `um2ywg` on a retail EU "DEEBOT T9+": deebot-client issue 620 and pull request 632 (December 2024).
- `lhbd50` on a retail EU "DEEBOT T9+", firmware 1.4.8: comment on the same pull request; also ioBroker.ecovacs-deebot issue 143 (2021).
- The class reported by US and AU units sold as "T9+" is Unknown.
- A T9 (`ucn2xe` or `ipohi5`) placed on a separately bought CH1918 station keeps its own class (Inferred), so station commands apply to the T9 classes too.

China-market variants (`8kwdb4`, `kw9ayx`, `i8ydl0`, `yyh8m3`, `dj8zpr`) are in no worldwide product map and are out of scope.

**Consequence.** `GetGlobalDeviceList` only returns robots whose class is in `EcoVacsHomeProducts` (`bumper/plugins/bumper_confserver_portal_appsvr.py:39-48`, `bumper/db.py:374-397`; Verified). A `um2ywg` T9+ would connect to today's Bumper, appear on the status page, and be missing from that list. This matches the one prior failure report for a T9 on Bumper: the robot was visible in Bumper's UI, but `GetGlobalDeviceList` returned `"devices": []` (Deebot-4-Home-Assistant issue 412, 2023; Reported, never diagnosed). `GetDeviceList` on `users/user.do` returns every robot regardless of class, which is why some clients still work.

### 3.2 Entries to add

The four missing entries, in the nine-key shape `bumper/models.py` already uses. Values are from EDEN's `productIotMap.json` (Verified), which uses the same four-key `supportType` as this repository. `smartType` and `status` exist in newer maps and are omitted here to match the existing entries.

```python
{
    "classid": "um2ywg",
    "product": {
        "_id": "608b9981fc527c00087fddf1",
        "materialNo": "110-2010-1102",
        "name": "DEEBOT T9+",
        "icon": "608b997e17c95b0008ff221f",
        "model": "T9_PLUS_ECO_INT",
        "UILogicId": "T9_PRO_G",
        "ota": True,
        "supportType": {"share": True, "tmjl": False, "assistant": True, "alexa": True},
        "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b997e17c95b0008ff221f"
    }
},
{
    "classid": "626v6g",
    "product": {
        "_id": "636083207fe5cb0215de8577",
        "materialNo": "110-2010-2202",
        "name": "DEEBOT TEO+",
        "icon": "6363621b7fe5cbdcc1de8582",
        "model": "T9_PLUS_COSTCO",
        "UILogicId": "T9_PRO_G",
        "ota": True,
        "supportType": {"share": True, "tmjl": True, "assistant": True, "alexa": True},
        "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/6363621b7fe5cbdcc1de8582"
    }
},
{
    "classid": "ipohi5",
    "product": {
        "_id": "608b98c9d18cbd0008e2fd72",
        "materialNo": "110-2010-0402",
        "name": "DEEBOT T9",
        "icon": "608b98c51269020008a962db",
        "model": "T9_ECO_INT",
        "UILogicId": "T9_PRO_G",
        "ota": True,
        "supportType": {"share": True, "tmjl": False, "assistant": True, "alexa": True},
        "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b98c51269020008a962db"
    }
},
{
    "classid": "659yh8",
    "product": {
        "_id": "60361d6134bf63000719d2e1",
        "materialNo": "110-2011-0101",
        "name": "DEEBOT T9 AIVI",
        "icon": "603f5147c8115100083364bc",
        "model": "T9_AIVI_INT",
        "UILogicId": "T9_AF_G",
        "ota": True,
        "supportType": {"share": True, "tmjl": False, "assistant": True, "alexa": True},
        "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f5147c8115100083364bc"
    }
},
```

Notes:

- `materialNo` is not stable between snapshots of the Ecovacs map (`lhbd50` is `110-2010-1001` in 2021 to 2025 maps and `110-2010-1401` in the November 2026 map). Do not key anything on it. `classid`, `_id`, `model`, `UILogicId` and `icon` are stable.
- `productConfigBatch` in `bumper/plugins/bumper_confserver_portal_pim.py` (lines 2711-2880) has entries for the `lhbd50` and `ucn2xe` pids (lines 2845 and 2857). If the app is ever in scope, add the four new pids there too. Home Assistant does not read it.
- The app's pairing catalogues (`confignetAllResponse`, `configGroupsResponse`, same file) contain no T9-family entry; their newest model is the OZMO 950. This matters only for pairing through the official app (section 6.3). The verbatim "T9 Family" catalogue entry from MV is in appendix H section 1.6.

### 3.3 Identifiers the implementer will meet

| Identifier | Meaning | T9+ example (from owner reports) |
|---|---|---|
| `did` | Per-unit device id | UUID-shaped |
| `class` / `mid` | Model variant code | `lhbd50`, `um2ywg` |
| `resource` | Per-unit 4-character endpoint tag. Differs between two `lhbd50` units, so never key on it | `C0nN`, `eG7s`, `KjsJ` |
| MQTT client id | `{did}@{class}/{resource}` | |
| `name` / serial | Bumper stores the robot's MQTT username here | 20 characters, `E03…` |
| `company` | `eco-ng` for every MQTT robot | |
| `fwVer`, `hwVer` | In the `header` of every JSON message from the robot | 1.4.8 on one `lhbd50`; 2.5.5 / 0.1.1 on one "T9 series" unit |

### 3.4 Hardware facts that affect setup

From the Ecovacs T9 manual, document `451-2010-0731` (Verified): robot model DLX13; standard dock CH1822; Auto-Empty Station CH1918 (also fits T8 and N8). Wi-Fi is 2.4 GHz only, 802.11 b/g/n, WPA/WPA2-PSK, IPv4, no hidden SSID. No Bluetooth is listed. Pairing mode: press RESET (under the top cover) for one second; the Wi-Fi LED then flashes slowly. No camera features on the non-AIVI T9/T9+.

SoC, Wi-Fi chipset and FCC ID are Unknown; robotinfo.dev has no T9 page.

---

## 4. How the robot reaches a cloud (robot side)

### 4.1 Connection model

- The robot does not log in with an Ecovacs account. It holds its own identity (did, class, resource, serial, an 8-character password) and a broker host name that was written during Wi-Fi provisioning (Verified for the sibling X1 OMNI in public reverse-engineering notes; Inferred for the T9+).
- It resolves that host by DNS at connect time. Redirecting the Ecovacs domains to Bumper on the LAN resolver, then power-cycling the robot, moves it to Bumper (Reported for T8 AIVI, X1, OZMO 950 and T9).
- No HTTP call before MQTT is known for this generation. The old `lookup.do` load-balancer call is for XMPP models.
- MQTT client id `{did}@{class}/{resource}`, username = serial, password = the device password. This fork accepts any robot without checking the password (`bumper/mqttserver.py:389-403`).

### 4.2 Port 443, not 8883

**This generation opens its MQTT connection on TCP 443.** Reported repeatedly: OZMO 950 after firmware 1.8.2 (upstream issue 103), X1 OMNI (MV issue 89), OZMO 920 (MV discussion 205), N20 Plus (MV discussion 290), and a T9 on firmware 2.5.5 (MV issue 190). In several reports the TLS ClientHello carries no server name (SNI).

Bumper serves HTTPS on 443 and MQTT on 8883. When the robot's MQTT CONNECT lands on the HTTPS server, the log shows `BadHttpMethod … Invalid method encountered: b'\x10…'` (0x10 is the MQTT CONNECT packet type) and the robot reconnects forever. Probed here: a raw MQTT CONNECT to this fork's 443 is answered `HTTP/1.0 400 Bad Request`.

The existing answer is an SNI-reading reverse proxy on 443. `example/docker-compose/nginx/nginx.conf` already does it: names containing `mq` go to 8883, other Ecovacs names to 443, and **the default (including no SNI) goes to 8883**. Running the Docker image alone, or from source, has no such proxy.

### 4.3 TLS and certificate trust

| Question | Finding | Confidence |
|---|---|---|
| Does T9-generation firmware validate the server certificate? | Probably not. Public research (Giese and Luedtke, DEF CON 32, 2024) states that MQTT and TLS connections accept self-signed certificates "on some devices". Sibling reports (T9 firmware 2.5.5, T9 AIVI, N8+, N8 PRO CARE, T8 AIVI) mention no robot-side certificate work once the port is right. Ecovacs' December 2024 TLS-hardening advisory and CVE-2024-52330's fixed-firmware list name X1/X2/X5/T10 families, not T8/T9/N8 | Inferred, fairly strong |
| Could a T9+ reject Bumper's certificate? | Yes, if it received firmware that validates. Newer models do: T10 PLUS 1.7.5, T80, X9 and NEO 2.0 are reported to reject it with a TLS certificate alert. The fix reported for those is installing Bumper's CA on the robot over its serial console, once (MV `docs/internals/certificate-unpinning-bot.md`, tested only on a T10 PLUS) | Reported |
| Key type | Some robots of this era offer only RSA cipher suites and fail against an EC server key (OZMO 920, N20, N30 Plus). This fork's `create_certs` produces RSA-2048, which is the safe choice. Do not switch to EC | Reported / Verified (`create_certs/src/create_certs.go`) |
| TLS version | Unknown for the T9+. This fork accepts TLS 1.0 and later at OpenSSL security level 0 by default (`bumper/tls.py`) and logs version and cipher per connection | Verified (server side) |
| Client certificate | No report of a robot presenting one. If one did, today's listener would fail the handshake (defect D-01, section 8) | Unknown / Probed |
| MQTT protocol level | Unknown. This fork's broker accepts only MQTT 3.1.1 (defect D-04) | Unknown / Probed |

Advice repeated by every source: do not apply firmware updates to a robot that is working locally. Updates are where validation appeared on other models.

### 4.4 Host names

From the MV pairing catalogue, the T9 family's broker is `jmq-ngiot-de.area.ww.ecouser.net` (Verified in MV `configGroupsResponse.json`); owner device lists show `jmq-ngiot-eu.dc.ww.ecouser.net` and `api-ngiot.dc-eu.ww.ecouser.net` (Reported). Older firmware of this generation used `mq-ww.ecouser.net`. Which name a given T9+ dials is Unknown; a DNS query log answers it in minutes.

Simplest DNS setup is a wildcard override of `ecouser.net`, `ecovacs.com` and `ecovacs.net` to the Bumper address, which `docs/DNS_Setup.md` already describes. The robot takes its resolver from DHCP.

Certificate names: `create_certs/Bumper_SAN.txt` has ten entries (`ecovacs.com`, `*.ecovacs.com`, `ecouser.net`, `*.ecouser.net`, `ecovacs.net`, `*.ecovacs.net`, `*.ww.ecouser.net`, `*.dc-eu.ww.ecouser.net`, `*.dc.ww.ecouser.net`, `*.area.ww.ecouser.net`). A wildcard covers one label. Coverage (Verified by matching):

| Host | Covered |
|---|---|
| `mq-ww.ecouser.net`, `portal-ww.ecouser.net` | yes |
| `jmq-ngiot-{eu,na,as}.dc.ww.ecouser.net`, `jmq-ngiot-de.area.ww.ecouser.net` | yes |
| `api-ngiot.dc-eu.ww.ecouser.net` and other `dc-eu` names | yes |
| any `dc-na`, `dc-as`, `dc-aus` name (for example `api-app.dc-na.ww.ecouser.net`) | **no** |
| `*.robotww.ecouser.net` tree (`ca.robotww…`, `jmq-ngiot-*.dc.robotww…`), seen on newer models | **no** |

SAN coverage only matters to clients that check names. A robot that does not validate does not care; Node-based clients and the app do.

Re-running `create_certs` creates a new CA (`docs/Create_Certs.md`), so every device that trusted the old one must trust the new one. Plan SAN changes accordingly.

### 4.5 Provisioning (first-time Wi-Fi setup)

- The robot opens an access point (`ECOVACS_xxxx`). The phone posts `SetApConfig` to `http://192.168.0.1:8888/rcp.do` with the SSID, passphrase, a user id, a session code, the broker host (`lb`) and region fields (Verified in public third-party tools; field semantics for the T9+ not confirmed).
- The broker host is stored on the robot. In principle a robot can therefore be provisioned straight at a local server, but no Bumper fork does the phone-to-robot step. MV implements only the server half of the official app's flow (`PreWifiConfig`, `PollSCResult`, the robot's `iot/scsync/<key>` publish) and says so.
- **The path every maintainer recommends: pair the robot once with the real Ecovacs cloud using the official app, then redirect DNS and power-cycle.** Treat app-less onboarding as out of scope.

### 4.6 What the robot expects over time

| Expectation | What the real cloud does | This fork | Matters? |
|---|---|---|---|
| Clock | Sends p2p `SetTime` `{ts, tsInSec}` and `SetTZ` `{offset}` on connect (MV `fix/robot-clock-sync`, now in MV `main`; payloads are bare objects, not wrapped in header/body) | nothing | Only for a robot that never reaches the cloud or was factory reset (schedules, log timestamps). Whether T9 firmware understands these is Unknown |
| OTA check | `…/api/ota/products/wukong/class/{class}/firmware/latest.json` | 404 | A 404 means "no update". Harmless |
| Config pushes on `iot/cfg`, `iot/dtgcfg` | Sent by the cloud | nothing | Robots are reported to work without them |
| Telemetry uploads (`/data_collect/upload/generalData`, `/sa`, big-data hosts) | Accepted | 404 | Reported harmless; whether a T9+ posts them is Unknown |
| CA bundle download (`GET /ca-certificates.tar.gz` on plain HTTP, host `ca.robotww.ecouser.net`) | Served | 404 | Reported only for N20 and T80. Unknown for T9+ |
| MQTT keep-alive | Enforced | Not enforced (defect D-09) | Affects Bumper's idea of "online" |

---

## 5. The protocol: topics, envelope, commands

Bumper relays this protocol; it does not interpret it. This section exists so the implementer can build realistic test fixtures and recognise traffic in logs.

### 5.1 Topics

```
iot/atr/{event}/{did}/{class}/{resource}/j                                   robot broadcast
iot/p2p/{cmd}/{sender did}/{sender class}/{sender res}/{recv did}/{recv class}/{recv res}/q/{reqid}/j   request
iot/p2p/{cmd}/{sender…}/{recv…}/p/{reqid}/j                                  response
```

Bumper's helperbot sends requests as `iot/p2p/{cmd}/helperbot/bumper/helperbot/{did}/{class}/{res}/q/{reqid}/j`, and the robot answers on `iot/p2p/{cmd}/{did}/{class}/{res}/helperbot/bumper/helperbot/p/{reqid}/j` (`bumper/mqttserver.py:180-187`, `144-145`). Other topics the real cloud uses: `iot/cfg/…`, `iot/dtgcfg/…`, and `iot/scsync/<key>` (three levels, published by the robot during app Wi-Fi setup).

### 5.2 Envelope

Request payload (as `deebot-client` builds it; `body` is omitted when there are no arguments):

```json
{"header": {"pri": "1", "ts": 1763100000.123, "tzm": 480, "ver": "0.0.50"},
 "body": {"data": {"act": "start", "type": "auto"}}}
```

Robot response or broadcast:

```json
{"header": {"pri": 1, "tzm": 480, "ts": "1304623069888", "ver": "0.0.1", "fwVer": "1.8.2", "hwVer": "0.1.1"},
 "body": {"code": 0, "msg": "ok", "data": {"value": 100, "isLow": 0}}}
```

`body.data` is a list for `getLifeSpan` and `getPos` requests, an object otherwise. Set and execute commands succeed when `body.code == 0`.

### 5.3 REST relay contract

Clients send every robot command as `POST /api/iot/devmanager.do`:

```json
{"cmdName": "getBattery", "payload": {"header": {…}}, "payloadType": "j", "td": "q",
 "toId": "<did>", "toRes": "<resource>", "toType": "lhbd50",
 "auth": {"with": "users", "userid": "…", "realm": "ecouser.net", "token": "…", "resource": "…"}}
```

Expected answers (DC `command.py`, Verified):

| Server answer | Client behaviour |
|---|---|
| `{"ret":"ok","resp":{header, body},"id":"…"}` | Parsed as the robot's reply |
| `{"ret":"fail","errno":4200,"error":"endpoint offline",…}` | Marks the device offline at once |
| `{"ret":"fail","errno":500,"debug":"wait for response timed out"}` | "No response" warning |
| HTTP error, or a JSON `null` body | Logged as an error with traceback |

The client's own HTTP timeout is 60 s and it runs at most three commands per device at once. The official app's HTTP timeout is 15 s (MV notes), which is why relays wait 10 s.

Newer official apps use a different bridge, `POST /api/iot/endpoint/control` with query parameters and `x-ngiot-*` response headers (shape in appendix B section 1b). Home Assistant does not.

### 5.4 Commands a T9+ is sent

The two client libraries disagree about names, and Bumper must simply pass both sets through:

- `deebot-client` sends the **V1** names for `lhbd50`: `clean`, `getCleanInfo`, `getMapSet`, `getMapSubSet` (DC `hardware/lhbd50.py`, Verified).
- `ecovacs-deebot.js` marks the T9 family as "V2" and sends `clean_V2`, `getCleanInfo_V2`, `getSched_V2` and others, falling back to V1 names (EDJS, Verified).

Which the firmware prefers is Unknown; both are in production use against real T9-family robots, which suggests the firmware accepts both.

Commands `deebot-client` uses for `lhbd50` (full table with request and response fields: appendix D section 5.1):

| Area | Wire names |
|---|---|
| State | `getBattery`, `getChargeState`, `getCleanInfo`, `getError`, `getNetInfo`, `getStats`, `getTotalStats` |
| Actions | `clean` (`act` start/pause/resume/stop; `type` auto/spotArea/customArea), `charge` (`act` go), `playSound`, `setRelocationState` |
| Settings | `getSpeed`/`setSpeed` (1000, 0, 1, 2), `getWaterInfo`/`setWaterInfo` (1 to 4), `getVolume`/`setVolume`, `getBreakPoint`/`setBreakPoint`, `getCleanCount`/`setCleanCount`, `getCleanPreference`/`setCleanPreference`, `getAdvancedMode`/`setAdvancedMode`, `getCarpertPressure`/`setCarpertPressure` (Ecovacs' spelling), `getTrueDetect`/`setTrueDetect`, `getMultiMapState`/`setMultiMapState` |
| Consumables | `getLifeSpan` (`["brush","heap","sideBrush","unitCare"]`), `resetLifeSpan` |
| Map | `getCachedMapInfo`, `getMajorMap`, `getMinorMap`, `getMapSet`, `getMapSubSet`, `getMapTrace`, `getPos`, `setMajorMap` |
| Clean logs | **not a robot command**: `POST /api/lg/log.do` with `td: GetCleanLogs`, answered by the server |

Station and air freshener (not sent by `deebot-client` for `lhbd50`; from EDJS, Verified in its code, behaviour on a T9+ Reported for the station and Unknown for the freshener):

| Feature | Wire | Payload |
|---|---|---|
| Auto-empty state | `getAutoEmpty` | response `enable`, optional `status` |
| Auto-empty on/off | `setAutoEmpty` | `{"enable": 0\|1}` |
| Empty now (T8+/T9+ style) | `setAutoEmpty` | `{"act": "start"}` |
| Empty now (T10/T20/X2 style) | `stationAction` | `{"act": 1, "type": 1}` |
| Air-freshener consumable | `getLifeSpan` with `"dModule"` | |
| Air-freshener on/off | no command known to any library; only visible as `aromamode` in telemetry | |

Broadcast names to expect: `onBattery`, `onChargeState`, `onCleanInfo` / `onCleanInfo_V2`, `onError`, `onStats`, `reportStats`, `onPos`, `onMajorMap`, `onMinorMap`, `onMapTrace`, `onMapSet`, `onCachedMapInfo`, `onSpeed`, `onWaterInfo`, `onLifeSpan`, `onAutoEmpty`, `onEvt`, and `onFwBuryPoint-*` telemetry. Which of these a T9+ emits, and how often, is Unknown.

### 5.5 Sizes and volume

Map data is base64 of LZMA-compressed pieces. Individual messages are under about 1.5 kB (Verified from DC fixtures). The cost is the number of requests: a map refresh is one `getMajorMap`, up to 64 `getMinorMap`, trace pages of 200 points, and one `getMapSubSet` per room and wall. Payload size is not a limit in this fork: 4 MiB replies and a 500 kB broadcast pass (Probed).

---

## 6. Controllers: what will drive the robot

### 6.1 Recommendation matrix

| Controller | Can target Bumper | Knows `lhbd50` | Works with this fork today | Verdict |
|---|---|---|---|---|
| Home Assistant, built-in `ecovacs` integration, self-hosted mode | Yes, by design | Yes (as T8 AIVI) | Yes in a simulated run (section 7.2) | **Primary target** |
| `deebot-client` directly | Yes (`override_rest_url`, `override_mqtt_url`, `ssl_context`) | Yes | Yes (same run) | Use for tests |
| ioBroker / `ecovacs-deebot.js` | Only by DNS override plus trusting Bumper's CA in Node (`NODE_EXTRA_CA_CERTS`); hosts and ports are hard-coded | Yes | Partly: its T9 clean-log call (`GET /app/dln/api/log/clean_result/list`) has no route here | Secondary; needs port 443 and correct SANs |
| Official Ecovacs Home app, current 3.x | Only with a patched Android APK; login flow and many routes missing here | Renders T9 via a downloaded H5 bundle | No | Separate project |
| openHAB binding | No custom-server option | | No | Out |
| `sucks` | XMPP only | | No | Out |
| Valetudo | Supports no Ecovacs robot (Verified on its supported-robots list) | | n/a | Not an alternative |

### 6.2 Home Assistant self-hosted mode

Setup (HA `dev` `config_flow.py` and the integration docs; Verified):

1. The robot must have connected to Bumper's broker at least once, so it exists in Bumper's database.
2. Add integration, Ecovacs, mode **Self-hosted**. On older HA releases (2024.2, 2025.1) the mode selector only appears with "Advanced mode" enabled in the user profile.
3. Username and password: anything (this fork's `use_auth` is `False`). Country: any; it only shapes the login path.
4. REST URL `http://<bumper>:8007` (bare origin). MQTT URL `mqtts://<bumper>:8883`.
5. The first submit fails on the MQTT certificate. Only then does the form show **Verify MQTT SSL certificate**; untick it and submit again.

Constraints:

- HA offers no switch to skip REST certificate verification, so use plain HTTP on 8007.
- HA talks to Bumper on 8007 and 8883 directly. The port-443 question (section 4.2) concerns the robot, not HA.
- The device is unnamed in HA until it has a `nick`; this fork stores `nick: ""` for new robots.

What HA will show for a T9+: vacuum entity with start/pause/stop/return, fan speed, rooms, map image, battery, error, statistics, consumables (brush, filter, side brush, unit care), water amount, volume, and switches for advanced mode, continuous cleaning, carpet boost, clean preference and TrueDetect.

What it will not show: auto-empty switch, station state, "empty dustbin" button, air-freshener life span. `deebot-client` gates those on a `station` capability that the T8 AIVI definition lacks. Workarounds: HA's `vacuum.send_command` sends any raw command through the same relay (for example `setAutoEmpty` with `{"act":"start"}`); the durable fix is a T9+-specific hardware definition contributed to `deebot-client`, after confirming on a real robot which station commands the firmware answers. Section 16 lays that out.

### 6.3 Why the official app is out of scope

- Login: current apps use `/v2/…/user/login2` and an RSA public key fetched from `common/getConfig` (`PUBLIC.KEY.CONFIG`); this fork returns `"Y"` for every config key and has no such route (Verified). App 2.4.4 is already reported failing against upstream (upstream issue 138).
- Trust: Android apps ignore user-installed CAs, and the app pins its MQTT certificate. MV ships a script that patches the APK; an arm64 device is required. iOS has no reported success.
- Transport: the app connects MQTT to `mq*.ecouser.net:443` (host built into the app) and uses the NGIoT bridge `api/iot/endpoint/control`.
- Rendering: apps from 2.4.4 on very likely open a T9+ through a downloaded, encrypted H5 bundle (CodePush package `t93DH5`), not a native screen. Bumper would have to serve it.
- Scale: MV serves 251 paths; this fork serves 53.

If the app becomes a goal later, the practical route is to evaluate adopting MV (which is actively maintained for it) for that use, not to re-implement 198 routes here.

---

## 7. What this repository does today for a T9+

### 7.1 Code path (all Verified; line references are to this repository)

| Step | Behaviour | Where |
|---|---|---|
| TLS accept on 8883 | Bumper's own asyncio TLS server hands the stream to amqtt. One INFO log line per connection: `TLS MQTT connection from <ip>:<port>: <version> <cipher>` | `bumper/mqttserver.py:313-357`, `bumper/tls.py:87-97` |
| MQTT CONNECT | Client id split on `@` then `/`. If the part after `@` contains neither `ecouser` nor `bumper` it is a robot: always accepted, password ignored. Log: `Bumper Authentication Success - Bot - SN: <username> - DID: <did> - Class: <class>` | `bumper/mqttserver.py:380-403` |
| Robot record | TinyDB table `bots`: `class`, `company` (`eco-ng`), `did`, `name` (MQTT username), `nick` (`""`), `resource`, `mqtt_connection`, `xmpp_connection`. **Insert-only**: never updated after first sight | `bumper/db.py:342-358`, `bumper/models.py:10-33` |
| Online flag | Set on connect, cleared on disconnect. Never reset at start-up | `bumper/mqttserver.py:475-482`, `553-560` |
| Device lists | `users/user.do` `GetDeviceList`: every robot, raw. `appsvr/app.do` `GetGlobalDeviceList`: only classes in the product map, with `UILogicId`, `model`, `deviceName`, `icon`, `pip` (the cloud's key is `pid`), `status` | `bumper/plugins/bumper_confserver_portal_users.py:91-96`, `…_appsvr.py:39-57`, `bumper/db.py:374-397` |
| Command relay | `iot/devmanager.do` publishes at QoS 0 and polls a response list every 0.1 s for up to 10 s, matching only the request id | `bumper/plugins/bumper_confserver_portal_iot.py:28-46`, `bumper/mqttserver.py:133-208` |
| Broadcasts | Plain broker fan-out to subscribers. Bumper only logs them | `bumper/mqttserver.py:516-529` |
| Class-specific code | None. No per-class command table or branching exists anywhere; class only selects a product-map row | grep, appendix A section 2.4 |

### 7.2 Evidence that the generic path carries a T9+

Two independent hardware-free runs, both against unmodified copies of this repository's code with a simulated robot connecting as `<did>@lhbd50/<resource>`:

1. **Black-box probe with a paho fake robot** (appendix A): CONNECT, database record, both device lists, JSON round trips through `iot/` and `dim/devmanager.do`, broadcast relay at QoS 0 and 1, 20 concurrent commands, 4 MiB replies. All passed.
2. **Real `deebot-client` 18.7.0 on Python 3.14** pointed at Bumper with `override_rest_url` / `override_mqtt_url` (appendix I; scripts were in the research scratchpad, not in this repository): the library authenticated, discovered the device as `lhbd50` named "DEEBOT T9+", and the fake robot received 146 command messages under 26 command names (including `clean`, `charge`, `getMajorMap`, `getMinorMap`, `getMapSet`, `getMapSubSet`, `getMapTrace`, and `getAutoEmpty` / `setAutoEmpty` sent as custom commands; two names were synthetic probes). The library raised 16 event types and rendered a map to SVG from 15 minor-map pieces. A 1 MiB response, 20 concurrent commands and a QoS 1 publish also passed. The same run reproduced two defects below: a command to a disconnected robot took 10.0 s and returned `errno 500`, and `GetCleanLogs` blocked 10 s and logged `KeyError: 'resp'`. A check of what happens when a second connection uses the same client id was inconclusive.

These runs prove Bumper's side. They prove nothing about real T9+ firmware.

### 7.3 Baseline test status

Unit suite: 98 passed (about 12 s). Harness, modern profile: 56 passed (about 53 s). Harness against the legacy code on Python 3.9: 56 passed. Measured on Python 3.13 in the research sandbox.

---

## 8. Gaps and defects that matter

IDs D-nn are from appendix A, where each has its evidence. "Probed" means reproduced with a simulated robot.

### 8.1 Must fix for a T9+ to work reliably

| ID | Defect | Effect on a T9+ with Home Assistant | Evidence |
|---|---|---|---|
| G-1 | Product map lacks `um2ywg`, `626v6g`, `ipohi5`, `659yh8` | Robot missing from `GetGlobalDeviceList` | Verified, section 3 |
| D-03 | MQTT on 443 works only behind the example nginx proxy | Robot never connects on a plain install | Probed |
| D-06 (F-02) | Helperbot subscribes to its own response topic and never reads it; amqtt queues every response forever. 50 replies of 100 kB held 5.0 MB | Unbounded memory growth under HA's polling and map refreshes | Probed |
| D-08 | `iot/devmanager.do` ignores the online flag; every command to an offline robot blocks 10 s and returns `errno 500` | HA start-up with the robot offline takes minutes; no clean "offline" state | Probed |
| D-10 | `lg/log.do` turns `GetCleanLogs` into an XML command (`<ctl count="30"/>`, payload type `x`) and parses an XML reply | A JSON robot will not answer. Each request blocks 10 s then fails; HA asks at start-up and on every dock. Even the success path returns field names `deebot-client` rejects (`cleanType` instead of `type`, no `imageUrl`) | Verified |
| D-12 | Unknown `toId` raises on `bot["company"]`, handler returns `None`, aiohttp answers HTTP 500 | Error with traceback per command in HA | Verified (golden `http/09`) |

### 8.2 Should fix

| ID | Defect | Effect | Evidence |
|---|---|---|---|
| D-07 | Robot record never refreshed. Reconnecting the same did with another class, resource or username keeps the old values | A changed resource makes every command time out, because clients copy `resource` into `toRes` | Probed |
| D-09 | Broker never enforces MQTT keep-alive | A robot that drops off Wi-Fi stays "online"; feeds D-08 | Probed |
| — | Online flags are never reset at start-up | After a crash, robots show online | Verified |
| D-02 | Failed TLS handshakes are logged nowhere (the `asyncio` logger is silenced) | If a T9+ rejects the certificate, Bumper's log shows nothing at all. This is the first thing an owner would need to see | Probed |
| D-15 | `handle_helperbot_msg` indexes topic level 6 without checking depth | `IndexError` for short topics such as `iot/scsync/<key>` or `iot/cfg/<did>`; amqtt swallows it but response pruning is skipped | Probed |
| D-22 | When the helperbot is down, `send_command` returns `None` and the HTTP body is JSON `null`; the helperbot gives up after 20 reconnects | Clients fail to parse | Verified (code) |
| D-24 | SAN list covers only the `dc-eu` data-centre names | Node clients and apps in other regions fail verification | Verified |
| — | Session takeover when a robot reconnects with the same client id before its old connection is noticed dead | Not established: one probe was inconclusive. Needs a dedicated test, because with keep-alive unenforced (D-09) a ghost session could linger | Unknown |
| — | `nick` is empty for new robots | Unnamed device in HA | Verified |

### 8.3 Know about, probably leave

| ID | Item | Note |
|---|---|---|
| D-01 | A client that presents any TLS client certificate fails the handshake (optional verification against an empty trust store) | Only matters if the robot presents one. Check in the capture |
| D-04 | Broker accepts MQTT 3.1.1 only | Check the robot's protocol level in the capture |
| D-16 | Commands are published with Python's default JSON spacing (`{"header": {"pri": …`) | The same code served OZMO 950 owners upstream, so firmware of this family tolerates it (Inferred). Pinned by golden `mqtt/helperbot_round_trips` |
| D-14, D-19 | Any client can answer any request; no topic ACLs; `use_auth` is `False` | Existing security posture (CHANGES.md F-07). Not a T9+ matter |
| D-18 | One robot record without `class` breaks `GetGlobalDeviceList` for everyone | Existing quirk F-08; constrains harness ordering (section 10.3) |
| D-17 | `productConfigBatch` returns known pids twice | Pinned by golden `http/06` |

---

## 9. Work packages, in order

Each package lists the intended behaviour, the files, and the test consequences. Section 10 explains the harness terms. Where a package changes behaviour that the harness records, it needs a `C-0NN` entry; the next free id is **C-008**, the next follow-up id **F-10**.

### WP0. Capture on the real robot (no code)

Run section 11.3. Outputs that steer later packages: the class id; host names; port; whether TLS completes with Bumper's certificate; TLS version and cipher; MQTT protocol level; whether a client certificate is offered; which station commands the firmware answers. If no robot is available, proceed with WP1 to WP6 on the sibling evidence and mark the result "untested on hardware".

### WP1. Product map

- Add the four entries of section 3.2 to `EcoVacsHomeProducts` in `bumper/models.py`, next to the existing T9 entries (line 1508).
- Optionally add their pids to `productConfigBatch`.
- Consider, as a separate decision: when a robot's class is not in the map, log a warning once instead of dropping it silently. Returning a generic entry would be a larger behaviour change.
- Tests: unit test that each T9-family class yields a `GetGlobalDeviceList` entry with the right `deviceName`, `model`, `UILogicId`.
- Harness: golden `http/06_portal_static_endpoints` stores `getProductIotMap` as a digest (length 30479), so it changes. `golden_changes/http/06_portal_static_endpoints.json` already exists for C-001: add the new id to its `changes`, re-record `expected`, add a predicate that accepts the digest leaves, and write the `### C-008` section.

### WP2. MQTT on port 443

Two options; they are not exclusive.

**Option A, deployment (small).** Make the SNI proxy the documented, default way to run Bumper for MQTT robots: README quick start, `docs/Docker.md`, `docs/How_It_Works.md`, the compose example. State plainly that a robot of the 950/T8/T9/N8 generation will not connect without it. The existing `nginx.conf` logic is right: default route to 8883.

**Option B, in-process demultiplexing (medium, design to be validated by a spike).** This fork already terminates MQTT TLS itself and feeds amqtt through `Broker.external_connected` (`bumper/mqttserver.py:347-357`). One TLS listener on 443 could read the first decrypted byte of each connection: `0x10` is an MQTT CONNECT, anything else is HTTP. MQTT streams go to the broker as today; HTTP streams go to aiohttp. SNI cannot be used because robots often send none. Points the spike must settle:

- How to hand an accepted TLS transport to aiohttp. A candidate is `AppRunner.server` as a protocol factory with `transport.set_protocol()` and replaying the peeked bytes; this is Inferred and untested.
- A timeout for clients that send nothing, and the interaction with the per-connection TLS log line.
- `BUMPER_PORT_HTTPS` then describes a shared port; `start()` currently starts the 443 site as a background task without error handling (CHANGES.md F-06).

No fork does this today; all of them use a proxy. Option A is enough for acceptance. Option B removes the commonest support problem and makes `docker run` work alone.

Either way, fix D-02: log failed TLS handshakes on the MQTT listener (and on a shared 443 listener) at INFO or WARNING with the peer address and the OpenSSL reason. Without it a certificate rejection is invisible.

Tests: for A, none beyond docs. For B, unit tests with a fake MQTT client and an HTTPS client on one port, and a harness TLS-matrix extension.

### WP3. Relay hardening

In `bumper/plugins/bumper_confserver_portal_iot.py`, `…_dim.py`, `…_lg.py`, `bumper/mqttserver.py`, `bumper/db.py`, `bumper/__init__.py`:

1. **Unknown `toId`**: answer HTTP 200 `{"id", "ret": "fail", "errno": 4200, "error": "endpoint offline", …}` instead of HTTP 500 (D-12). Changes golden `http/09_devmanager_without_bot`, which already has an override file.
2. **Offline robot**: answer the same `errno 4200` body immediately (D-08). Decide "online" from the broker's live session for client id `<did>@<class>/<resource>` (MV does this, `MV: bumper/web/plugins/api/iot.py:56-63`) or from the stored flag made trustworthy by items 4 and 5. Note the two devmanager endpoints differ today: `dim/` returns `errno "0001"` (a string) at once, `iot/` waits. Changes goldens `mqtt/helperbot_timeout` and `http/11`.
3. **Helperbot leak** (D-06, F-02): drop the helperbot's subscriptions (responses are taken from the broker event, not from the client) or drain its queue. No golden observes the subscriptions. Close F-02 in CHANGES.md.
4. **Robot record refresh** (D-07): update `class`, `resource` and `name` on every connect (EDEN commit `547e6d5` does an upsert). Keep `nick`.
5. **Connection state**: reset all `mqtt_connection` / `xmpp_connection` flags at start-up; consider enforcing keep-alive or deriving status from live sessions (D-09).
6. **Topic guard** (D-15): return early for topics with fewer than seven levels; decode payloads with `errors="replace"`.
7. **Helperbot down** (D-22): return a JSON failure body, never `null`.
8. Optional: default `nick` to the product name; return `"last"` from `loginByItToken`; return `{"result":"fail",…}` instead of `{}` when it fails.

Each item that changes a recorded response needs its golden override; group them under one or two C-ids with clear `*Legacy:* / *Now:* / *Why:*` text.

### WP4. Clean logs for JSON robots

`POST /api/lg/log.do` with `td: GetCleanLogs`:

- Minimum: for robots that speak JSON, answer at once with `{"ret": "ok", "logs": []}`. An empty list is valid for `deebot-client`.
- Distinguishing JSON from XML robots: both are `company: "eco-ng"` (the Deebot 900/600 are MQTT with XML payloads). Options: remember the payload type from the last topic level of the robot's own messages (`j` or `x`); or keep the XML path only for an explicit list of XML classes. The first needs no model list.
- Better: record `reportStats` / `onStats` broadcasts per robot and serve them as logs, as MV does (`MV: bumper/mqtt/handle_atr.py`, `bumper/web/plugins/api/lg.py`). Entry fields `deebot-client` reads: `ts`, `last`, `area`, `type`, `imageUrl` (all required), `stopReason` (optional). This needs the helperbot or the broker plugin to consume `iot/atr`, and storage in TinyDB.
- `ecovacs-deebot.js` asks a different endpoint for T9-based models: `GET /app/dln/api/log/clean_result/list`. Only needed if ioBroker is in scope. Note `/app/` is outside the four route prefixes this fork registers (section 10.4).

### WP5. Certificates and DNS

- Add to `create_certs/Bumper_SAN.txt`: `*.dc-na.ww.ecouser.net`, `*.dc-as.ww.ecouser.net`, `*.dc-aus.ww.ecouser.net`; consider `*.robotww.ecouser.net`, `*.dc.robotww.ecouser.net`, `*.area.robotww.ecouser.net`. MV's full list is in `MV: scripts/certs/create-cert.sh:7`.
- The SAN list is duplicated in `docs/Create_Certs.md` (lines 134-143 and 166-175); update all three copies.
- Keep RSA-2048 and the TLS 1.0+ default policy.
- Document that regenerating certificates creates a new CA.
- `docs/DNS_Setup.md`: add the NGIoT names of section 4.4 to the table.

### WP6. Tests

See section 11.1 and 11.2.

### WP7. Documentation

- New page `docs/Use_With_Home_Assistant.md` with section 6.2; list it in `mkdocs.yml` (`mkdocs build --strict` fails on broken links).
- `README.md` compatibility table; `docs/How_It_Works.md` (lines 57-72: example models, port 443); `docs/Use_With_App.md` (line 5 says it was written against 2019 to 2021 apps; add that current apps are not supported).
- `docs/modernisation/CHANGES.md`: C- and F- entries; put hardware results under "Needs real-device testing"; line 29 names the range "C-001 to C-007" and needs updating.
- Do not edit `docs/modernisation/BASELINE.md`; it records the legacy code.

### WP8. Optional robustness

| Item | Behaviour | Reference |
|---|---|---|
| Clock sync on connect, opt-in | Publish `SetTime` `{ts, tsInSec}` and `SetTZ` `{offset}` as bare JSON, no wait | `MV: bumper/mqtt/server.py:509-549`. Unverified on T9 |
| OTA answers | `…/api/ota/products/wukong/class/{class}/firmware/latest.json` → "already latest"; `/api/appsvr/ota/firmware` → `{"code":-1,"message":"No upgrades at this time"}` | `MV: bumper/web/plugins/api/ota.py:14-38` |
| Robot uploads | `/data_collect/upload/generalData` → 200, empty | `MV: bumper/web/plugins/api/idi.py` |
| Unmatched-request logging | Log every 404 with method, host, path at INFO behind a switch. Cheapest way to learn what a T9+ asks for | `MV: bumper/web/utils/middlewares.py:193-218` |
| MQTT proxy ("learning") mode | Forward a robot's session to the real broker and log both directions | EDEN branch `proxy`, MV `bumper/mqtt/proxy.py`. Broker host is hard-coded to `mq-ww.ecouser.net:443`; it uses the robot's real credentials against the real cloud |

---

## 10. Repository conventions the change must follow

All Verified in appendix A section 4.

### 10.1 Unit tests

- `pyproject.toml`: `asyncio_mode = "auto"`; run from the repository root (tests use the relative path `tests/passwd`).
- `tests/conftest.py` sets `BUMPER_*` environment variables before importing `bumper`; the autouse fixture `isolated_bumper` gives each test a fresh database.
- HTTP handlers are tested with `aiohttp_client(create_app())` and a mocked `bumper.mqtt_helperbot.send_command`; MQTT with a real broker on a free port and `wait_resp_timeout_seconds` lowered.
- **`.gitignore` tracks only** `tests/test*`, `tests/test_certs`, `tests/passwd*`, `tests/conftest.py`, `tests/pytest.ini` and `tests/harness/`. A new `tests/fixtures/…` directory or `tests/helpers.py` would be silently untracked. Name new files `tests/test_*.py` or put them under `tests/harness/`, or change `.gitignore`.

### 10.2 Warnings gate and CI

- Deprecation warnings raised from `bumper` code are errors; CI also runs with `-W error::DeprecationWarning` for all modules.
- CI job `removed-apis` fails if `grep -rnE 'pkg_resources|hbmqtt|get_event_loop|datetime\.utcnow|loop=' bumper/` finds anything. **The substring `loop=` anywhere under `bumper/` fails CI, including in comments and static data.**
- Matrix: Python 3.12, 3.13, 3.14, 3.15 with `uv sync --frozen`. CI pins uv 0.13.7.
- Job `legacy-harness` runs the current harness against commit `df36bdd` on **Python 3.9**. Harness code must therefore run on 3.9 and use only the standard library and paho-mqtt.
- Job `docker` runs the harness against the built container.
- The Docker image copies only `bumper/` and `create_certs`; runtime data files must live under `bumper/`.

### 10.3 The characterisation harness (`tests/harness/`)

- `golden/<name>.json` files are recorded **only from the legacy code**. The recorder refuses to record under the modern profile.
- A deliberate difference from legacy goes in `golden_changes/<name>.json`: `{"changes": ["C-00N"], "reason": "…", "expected": {…}}`. `test_golden_changes.py` requires, for every override, a predicate for each id in `harnesslib/changes.py`, the literal text `### C-00N` in `docs/modernisation/CHANGES.md`, and that every differing leaf is accepted by a listed predicate.
- A new HTTP route fails `test_route_coverage.py` until `http_cases.json` has a case for it. The legacy golden will record `404: Not Found`; the new behaviour goes in an override.
- Recording a legacy golden (confirmed working in the sandbox, about 67 s for the whole suite):

```bash
git archive df36bdd | tar -x -C <scratch>/legacy
```

```bash
uv python install 3.9 && uv venv -p 3.9 <scratch>/venv-legacy
```

```bash
uv pip install -p <scratch>/venv-legacy/bin/python -r <scratch>/legacy/requirements.txt "setuptools<70" "pytest>=8.3,<8.4" "paho-mqtt>=2.1,<3"
```

```bash
BUMPER_HARNESS_SRC=<scratch>/legacy BUMPER_HARNESS_PROFILE=legacy BUMPER_HARNESS_RECORD=1 <scratch>/venv-legacy/bin/python -m pytest tests/harness/<file>::<test>
```

- **Ordering trap.** HTTP scenario 13 leaves a robot record without a did, after which `GetGlobalDeviceList` answers `{"result":"fail","todo":"result"}` for the rest of the session. A device-list check for `lhbd50` must therefore be an `http_cases.json` scenario placed **before** scenario 13, not a test in `test_mqtt.py`. A scenario that connects an MQTT robot must remove it again (`GET /bot/remove/{did}`), and it still changes golden 13, because the legacy status page lists disconnected MQTT sessions forever.
- DIDs already used by harness tests: `E1001`, `E1002`, `E2001` to `E2005`, `R3001` to `R3004`.
- `harnesslib/bots.py` `FakeBot(target, did, devclass="ls1ok3", resource="wC3g")`: client id `{did}@{devclass}/{resource}`; `.start()` subscribes `iot/p2p/+/+/+/+/{did}/{devclass}/{resource}/q/+/+`; `.reply` is one canned string for every command; `.received` lists what arrived. Limits: one reply for all commands, QoS 0, no helper for broadcasts (use `bot.conn.publish`).

### 10.4 Route registration

Route prefixes are fixed in `bumper/confserver.py:74-85`: `/v1/`, `/v2/`, `/api/`, `/upload/`. A plugin joins one with `plugin_type = "sub_api"` and `sub_api` in `api_v1`, `api_v2`, `portal_api`, `upload_api`. A path outside those (for example `/app/dln/…`, `/data_collect/…`, `/ca-certificates.tar.gz`) needs a new prefix entry or a root route at `confserver.py:62-71`. Every route is served on both 443 and 8007.

### 10.5 CHANGES.md entry format

Behaviour change: a heading `### C-00N` alone on its line, a bold one-sentence statement, then paragraphs labelled `*Legacy:*`, `*Now:*`, `*Why:*`, optionally `*Where:*`, and `*Golden:*` naming the files (example: C-002, lines 82-99). Follow-up: `### F-NN Short title` and prose (example: F-02). Commit style: imperative subject, bullet body grouped by area.

---

## 11. Verification plan

### 11.1 Harness case with a simulated T9+

A case of this shape was dry-run in a scratch copy of the harness: golden recorded from the legacy code, then compared against the modern code, passing on both with no override. It characterises behaviour the legacy code already has, so it needs no C-id.

```python
DID, CLS, RES = "E2010", "lhbd50", "T9pr"
HEADER = {"pri": "1", "ts": 1600000000000, "tzm": 480, "ver": "0.0.50"}

def _cmd(name, payload=None):
    return {"auth": AUTH, "cmdName": name, "payload": payload or {"header": HEADER},
            "payloadType": "j", "td": "q", "toId": DID, "toRes": RES, "toType": CLS}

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
        bot.reply = _reply({"mid": "1234567890", "pieceIndex": 0, "pieceValue": "QUJD" * 50000})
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

Add a second class (`um2ywg`) once WP1 lands, and put the `GetGlobalDeviceList` assertion in an HTTP scenario before scenario 13 (section 10.3).

### 11.2 End-to-end test with the real client library

Feasible, as section 7.2 shows. Shape: start Bumper on free ports with the test certificates; connect a fake robot that answers a per-command reply table built from `deebot-client`'s test fixtures (samples in appendix D section 5.4); drive `deebot-client` with `override_rest_url=http://127.0.0.1:<http>` and `override_mqtt_url=mqtts://127.0.0.1:<mqtt>` plus a non-verifying `ssl_context`; assert discovery as `lhbd50`, battery and state events, a clean start, a map fetch, and an "offline" result after the robot disconnects.

Constraints:

- **`deebot-client` 18.x requires Python 3.14 and ships only `cp314` wheels** (PyPI metadata, Verified). Older releases cap out at 11.0.0 on Python 3.12 and 17.1.0 on 3.13, and there is no wheel for 3.15. The test can therefore run on the 3.14 leg of the matrix only; make it an optional dependency group and a separate CI step.
- It is not a harness test (the harness must run on Python 3.9 against legacy code). Keep it as a separate, opt-in test file, and mind the `.gitignore` rule in section 10.1.
- It pins this project to an external library's behaviour. Pin the version and treat failures after an upgrade as information, not regressions.
- `deebot-client` itself has never tested against Bumper; its own MQTT fixture is a Mosquitto container. No ready-made fake Ecovacs robot was found in any project, so the fake robot has to be written here.

So the test design is two layers: the scripted harness case of section 11.1 with goldens on every Python, plus a pinned `deebot-client` job on 3.14.

A corpus of 107 request, response and event payloads with provenance labels (38 requests, 51 responses, 18 events) is in `research/appendices/I_payload_corpus.json`. None is a real T9+ capture; entries the agent constructed are marked `synthetic`.

### 11.3 Capture runbook for a real T9+

Goal: answer the Unknowns in one session, with the robot still paired to the Ecovacs cloud beforehand. Increasing invasiveness; stop when the questions are answered.

1. **Record the starting state.** Firmware version from the app. Do not accept any firmware update.
2. **DNS log.** Give the robot a resolver that logs queries (dnsmasq or Pi-hole). Power-cycle the robot with the switch under the lid, off the dock. Record every name it asks for.
3. **Packet capture.** With the Ecovacs names overridden to the Bumper host, capture on that host:

```bash
tcpdump -i <interface> -w t9plus.pcap host <robot-ip> and '(port 443 or port 8883 or port 80 or port 8007)'
```

   Read from it: destination ports; whether the ClientHello has an SNI; TLS versions and cipher suites offered (RSA only?); whether the handshake completes or the robot sends an alert (`bad_certificate`, `unknown_ca`).
4. **Run Bumper** with the nginx proxy from `example/docker-compose` (or an iptables redirect of the robot's 443 to 8883) and `BUMPER_DEBUG=true`. Look for:
   - `TLS MQTT connection from <ip>: <version> <cipher>` (the handshake completed);
   - `Bumper Authentication Success - Bot - SN: … - DID: … - Class: <class>` (**this is the class id**);
   - `BadHttpMethod … b'\x10` on the HTTPS side (MQTT arrived on 443 without the proxy).
   - Nothing at all means the handshake failed silently (D-02): go back to the pcap.
5. **Status page** `http://<bumper>:8007/` should list the robot as connected.
6. **Home Assistant** per section 6.2. Exercise: start, pause, resume, stop, return to dock, a room clean, fan and water levels, map display, locate.
7. **Station probes** with `vacuum.send_command`: `getAutoEmpty`; `setAutoEmpty` with `{"enable": 1}`; `setAutoEmpty` with `{"act": "start"}`; `stationAction` with `{"act": 1, "type": 1}`; `getLifeSpan` with `["dModule"]`. Record each reply (`body.code`, data). These decide what to propose to `deebot-client`. The full probe list, including mopping and air-freshener probes, is in section 16.5.
8. **Watch for an hour** with unmatched-request logging if available: OTA polls, uploads, anything answered 404, any reconnect loop or voice prompt.
9. Only if step 4 fails after TLS succeeds: use a proxy mode (WP8) or mitmproxy per `docs/Sniffing.md` to see the real cloud dialogue.

Pass criteria: robot connects and stays connected for 24 hours; listed in `GetGlobalDeviceList`; every action in step 6 works from HA; state and map update without manual refresh; Bumper's memory is flat over a day of polling; unplugging the robot's Wi-Fi shows it unavailable in HA within about a minute and it recovers on return.

---

## 12. Open questions and owner decisions

### 12.1 Unknown until a real T9+ is captured

1. Which class the owner's unit reports (`lhbd50`, `um2ywg`, other).
2. Whether its firmware completes TLS with Bumper's certificate; TLS version and cipher; RSA versus EC.
3. Port, host names, SNI presence, MQTT protocol level, keep-alive interval, whether a client certificate is offered.
4. Which station commands it answers, and the air-freshener command names.
5. Whether it prefers V1 or V2 command names (matters only to client libraries).
6. Whether it posts telemetry, polls OTA, or fetches a CA bundle, and what happens on 404.
7. Whether it understands `SetTime` / `SetTZ`.

### 12.2 Decisions for the owner

| Decision | Recommendation |
|---|---|
| Acceptance target | Home Assistant self-hosted mode. Official app out of scope |
| Family scope | Add all six worldwide T9-family classes, not only the T9+ |
| Port 443 | Ship option A (proxy as the documented default) first; schedule option B (in-process) as a follow-up after a spike |
| Onboarding | Pair with the Ecovacs cloud once, then redirect DNS. No app-less provisioning |
| Station, air freshener and scrubbing pattern in HA | Out of Bumper's scope. Contribute a T9+ definition to `deebot-client` after the capture (section 16); decide whether to run a locally replaced definition file in the meantime |
| Firmware updates | Do not update a robot that works locally |
| How much of MV to port | Ideas and small pieces under GPL-3, with attribution. MV targets Python 3.13+ with a different architecture (aiomqtt helperbot, repository layer); do not transplant modules wholesale |

---

## 13. Reference implementations and licences

| Project | Use | Licence |
|---|---|---|
| `MVladislav/bumper` (active; `main` at `8bf91b9`) | Offline `errno 4200`, tolerant topic handling, clean logs from broadcasts, clock sync, OTA answers, SAN list, nginx/Traefik configs, model compatibility table, sniffing tooling | GPL-3.0 |
| `edenhaus/bumper` (archived 2025-09-09) | Robot record upsert (`547e6d5`), live-session online status (`91ebc28`), proxy mode (`6fb5e99`, `e7f5d08`), product map in this repository's shape | GPL-3.0 |
| `bmartin5692/bumper` (upstream, unmaintained since June 2021) | Baseline; issue history | GPL-3.0 |
| `DeebotUniverse/client.py` (deebot-client) | Protocol reference; test fixtures; end-to-end test client. Release 18.7.0 is copied unmodified into `third_party/deebot-client/` (provenance in `third_party/README.md`) | GPL-3.0-or-later |
| `mrbungle64/ecovacs-deebot.js` | Second protocol reference; V2 and station commands | GPL-3.0 |

This repository is `GPL-3.0-or-later`. Code from the GPL-3.0 projects can be adapted with attribution. Product-map data in all of them is output of the Ecovacs cloud API; none of the projects states a licence for it, and this repository already ships older data of the same origin.

---

## 14. Corrections to the appendices

The appendices are the agents' reports, lightly edited. Known issues:

- Appendix F originally claimed `create_certs/Bumper_SAN.txt` ends in a corrupted line. That was wrong: the file has no trailing newline and unrelated command output ran onto its last line in the agent's terminal. The file is intact. The passage has been corrected in the appendix.
- GitHub issues and discussions were read through a tool that returns summaries. Issue numbers and quoted phrases in the appendices should be re-checked against the pages before being cited anywhere.
- Appendix D describes the head of `deebot-client`'s repository, whose shallow clone reports version `0.0.0`; that it equals release 18.7.0 line for line was not confirmed. The end-to-end run in section 7.2 used the 18.7.0 release from PyPI.
- Appendices disagree on V1 versus V2 command names because the two client libraries do (section 5.4). Neither is wrong.
- Appendix B refers to an "Appendix A" route table of the MV fork that was not written out; the counts (251 fork paths, 53 here) were computed by script.
- Four agents (A, B, E, I) were interrupted by a usage limit. A, B and E had already written complete reports; I was resumed and finished. Appendix I's duplicate-client-id probe is inconclusive, as it says.
- Paths under `/tmp/…/scratchpad/` in the appendices point at the research sandbox, which no longer exists. The probe scripts were not kept.
- Appendices H and B originally reproduced device-access details from public talks and fork documentation (a console password derivation, boot-loader steps). Those passages were replaced by references to the sources; they are not needed to run or extend Bumper.

---

## 15. Sources

Local evidence (clones made 2026-11-14): this repository; `MVladislav/bumper`; `edenhaus/bumper`; `bmartin5692/bumper`; `DeebotUniverse/client.py`; `mrbungle64/ecovacs-deebot.js`; `mrbungle64/ioBroker.ecovacs-deebot`; Home Assistant `core` `dev` (`homeassistant/components/ecovacs`).

Primary web sources:

- Ecovacs DEEBOT T9 manual, document 451-2010-0731: https://site-static.ecovacs.com/upload/file/support/2021/04/28/031400_4619.pdf
- Home Assistant Ecovacs integration (self-hosted configuration): https://www.home-assistant.io/integrations/ecovacs/
- Giese and Luedtke, "Reverse engineering and hacking Ecovacs robots", DEF CON 32 (2024): https://dontvacuum.me/talks/DEFCON32/DEFCON32_reveng_hacking_ecovacs_robots.pdf
- Ecovacs security advisory dsa20241217001: https://www.ecovacs.com/global/userhelp/dsa20241217001
- CVE-2024-52330 (robot TLS validation): https://cveawg.mitre.org/api/cve/CVE-2024-52330
- robotinfo.dev device pages (T8, N8, OZMO 950, X1, T10 PLUS; none for T9): https://robotinfo.dev/

Community reports (read as summaries; re-check before quoting):

- T9 firmware 2.5.5 dialling MQTT on 443: https://github.com/MVladislav/bumper/issues/190
- T9 AIVI and N8+ reported working: https://github.com/MVladislav/bumper/discussions/277
- OZMO 920 needs an RSA key, MQTT on 443: https://github.com/MVladislav/bumper/discussions/205
- X1 OMNI, MQTT on 443 with empty SNI: https://github.com/MVladislav/bumper/issues/89
- OZMO 950 firmware 1.8.2 moving to 443: https://github.com/bmartin5692/bumper/issues/103
- T8 series on upstream: https://github.com/bmartin5692/bumper/issues/108
- App 2.4.4 login failure on upstream: https://github.com/bmartin5692/bumper/issues/138
- Newer model rejecting a self-signed certificate: https://github.com/bmartin5692/bumper/issues/160
- T9+ reporting class `um2ywg`: https://github.com/DeebotUniverse/client.py/issues/620 and https://github.com/DeebotUniverse/client.py/pull/632
- T9 on Bumper with an empty device list: https://github.com/DeebotUniverse/Deebot-4-Home-Assistant/issues/412
- T9+ on ioBroker: https://github.com/mrbungle64/ioBroker.ecovacs-deebot/issues/143

Appendices in `research/appendices/`:

| File | Content |
|---|---|
| `A_bumper_codebase_audit.md` | This repository: robot lifecycle, every route, defect list D-01 to D-26, harness and CI conventions, baseline runs |
| `B_mvladislav_fork.md` | MV fork versus this repository: MQTT, endpoints, static T9 data, certificates, proxy, onboarding, clock sync, prioritised port list |
| `C_upstream_edenhaus_issues.md` | Upstream and edenhaus history, issue-tracker findings, route diff, sniffing methods |
| `D_deebot_client_protocol.md` | `lhbd50` capabilities, full command table, sample payloads, server contract, HA self-hosted mode |
| `E_ecovacs_deebot_js_protocol.md` | Second protocol source: V2 selection, station and consumable commands, event list, cloud contract |
| `F_robot_side_network_trust.md` | Robot connection sequence, TLS trust, provisioning, DNS and SAN guidance, capture questions |
| `G_app_and_controllers.md` | Official app requirements, HA setup, other controllers, onboarding, recommendation matrix |
| `H_device_identity_hardware.md` | T9-family classes with verbatim product-map JSON, owner reports, hardware, features, firmware, manuals, glossary |
| `I_testing_strategy.md` | Existing test coverage, how other projects test, end-to-end feasibility run, test design, capture plan with a pass/fail checklist |
| `I_payload_corpus.json` | 107 payload samples for fixtures, each with its source |
| `J_deebot_client_t9plus_changes.md` | Client-side changes for the station, air freshener and mopping: library and Home Assistant internals, wire evidence, candidate definition and its test results, probes, contribution path |

---

## 16. Client-side changes: auto-empty station, air freshener, mopping

Added in a second research pass. Evidence, line references and the full candidate definition are in `research/appendices/J_deebot_client_t9plus_changes.md`.

### 16.1 Where the work is

None of this is Bumper work. Bumper relays commands and broadcasts without reading them, and the relay already carried `getAutoEmpty` and `setAutoEmpty` in the end-to-end run of section 7.2. The work is in two other projects:

- **deebot-client**, the library Home Assistant uses. Release 18.7.0, the one Home Assistant pins, is copied unmodified into `third_party/deebot-client/` so the changes can be planned against the exact code. It is a reference copy: nothing in Bumper imports, builds or tests it (`third_party/README.md`).
- **Home Assistant's `ecovacs` integration**, which turns the library's capabilities into entities.

A feature shows up in Home Assistant when three things line up: the library has a command and event for it; the hardware definition for the robot's class declares it; and Home Assistant has an entity for that capability. Each device class has one definition module in `deebot_client/hardware/`. For the T9 family these are symbolic links to the OZMO T8 AIVI definition (`lhbd50.py` → `um2ywg.py` → `x5d34r.py`), which declares no station, no air freshener and no scrubbing pattern.

### 16.2 State today and change needed, per feature

| Feature | Today for a T9+ | Library has the pieces? | Home Assistant has the entity? | Change needed |
|---|---|---|---|---|
| Water flow level, mop attached, no-mop zones | **Works** | yes | yes | none |
| Auto-empty on/off | missing | yes (`getAutoEmpty`, `setAutoEmpty`) | yes (switch) | Declare a station in the T9+ definition |
| "Empty now" | missing | **partly**: the library only knows `stationAction`; T8+/T9+ firmware is reported to want `setAutoEmpty` with `{"act": "start"}` | yes (button) | One small new command class, plus the declaration |
| Station state | missing | yes, but the field is mandatory and T9 firmware may have no state command | yes (sensor) | Declare with no refresh command, or make the field optional in the library and Home Assistant |
| Auto-empty frequency | missing | yes | yes (select) | Only if the firmware has the setting. If it does not, Home Assistant would show a select with no options until a small Home Assistant change hides it |
| "Dust bag full" | missing | no: the `status` field of the reply is ignored | no | New event field in the library, new binary sensor in Home Assistant |
| Air-freshener consumable (life span and reset) | missing | yes (`LifeSpan.AIR_FRESHENER`, wire name `dModule`) | yes (sensor and reset button, translations included) | Add it to the definition's life-span list. Nothing else |
| Air-freshener on/off | missing | **no. The command is not known to any library** | no | Find the command on a real robot first; then a new command pair, event and capability in the library, and a new switch in Home Assistant |
| Scrubbing pattern (OZMO Pro quick / deep) | missing | half: the library parses and can send `sweepType`, but no capability exposes it | no | New capability field in the library, declaration, new select in Home Assistant |

### 16.3 The changes, by layer

**A. One hardware definition file (no library or Home Assistant change).** Give `lhbd50` a real module in place of the link and point `um2ywg` at it. Starting from `x5d34r.py`:

- add `LifeSpan.AIR_FRESHENER` to the life-span types and to the `GetLifeSpan` list;
- add a `station` block with the existing `GetAutoEmpty` / `SetAutoEmpty`, an action limited to "empty dustbin", and a state capability;
- define, in the same file, a small execute command that sends `setAutoEmpty` with `{"act": "start"}` and accepts the library's `StationAction` argument, so it fits the existing capability type.

This candidate was built in a scratch area and loaded into the published deebot-client 18.7.0 (not committed as code; the complete diff is in appendix J section 6). Verified by execution:

- it loads, and other classes are unaffected;
- the life-span request becomes `["brush","heap","sideBrush","unitCare","dModule"]`;
- "empty now" sends `setAutoEmpty` `{"act": "start"}`, and the switch sends `{"enable": 1}` or `{"enable": 0}`;
- evaluated against Home Assistant's own entity conditions, it yields an Auto-empty switch, an "Empty dustbin" button, a Station state sensor, an Air freshener lifespan sensor with its reset button, and everything a T9+ has today.

Its rough edges: the Station state sensor stays "unknown" unless the robot pushes its state, and the Auto-empty frequency select appears with no options.

**B. Library changes in deebot-client.**

1. Station capability shape: allow a station without a state command and without frequencies (`CapabilityStation`, `capabilities.py:235-244`).
2. Read `status` from the auto-empty reply (0 disabled, 1 enabled, 2 bag not full, 5 bag needs changing, per ecovacs-deebot.js). Today's handler also fails with a `KeyError` if a message lacks `enable`.
3. Scrubbing pattern: an optional `sweep_type` field on `CapabilityWater`. The setter needs care, because `SetWaterInfo` refuses a call without a flow level.
4. Air-freshener switch: a get/set command pair, an event and a settings capability, modelled on an existing 23-line enable command (`commands/json/sweep_mode.py`). Blocked on knowing the wire command.
5. Tests for each: a case in `tests/hardware/test_init.py` and command tests under `tests/commands/json/`.

**C. Home Assistant changes.** Needed only for entities that do not exist yet: a "Scrubbing pattern" select, an air-freshener switch, a "dust bag full" binary sensor, and hiding the frequency select when there are no options. Each is an entity description plus translation, icon and snapshot tests, in a Home Assistant core pull request that follows a deebot-client release.

**Not applicable to the T9 family:** mop-only mode, work modes, mop washing and drying, round-mop life span. They belong to later models with washing stations and must not be declared.

**Do not link `lhbd50` to the T10 PLUS definition** (as `626v6g` already is). That file also switches the map-set command to its V2 form, drops clean logs, and adds OTA, efficiency mode and voice assistant; none of that is established for T9 firmware.

### 16.4 What is known and what is not

| Question | Status |
|---|---|
| T8+/T9+ auto-empty uses `getAutoEmpty`, `setAutoEmpty` `{"enable"}`, and `setAutoEmpty` `{"act": "start"}` | Verified in ecovacs-deebot.js code; Reported working by a T8+ owner through ioBroker; not seen on a T9+ here |
| T9+ firmware also answers `stationAction` / `getStationState` | Unknown |
| T9+ has an auto-empty frequency setting | Unknown |
| `getLifeSpan` with `dModule` works on a T9+ | Reported (ecovacs-deebot.js and ioBroker request it); behaviour with no capsule inserted Unknown. A reply with `total: 0` would make the library fail the whole life-span refresh |
| Air-freshener on/off command | Unknown. Its state appears only as `aromamode` in the telemetry broadcast `onFwBuryPoint-bd_setting`; ecovacs-deebot.js has a handler for a `DModule` message with `enabled` and `status`, which hints at `getDModule` / `setDModule`. That is a hypothesis |
| T9+ reports and accepts `sweepType` | Unknown (documented in ecovacs-deebot.js for the OZMO T8 AIVI) |
| `lhbd50` and `um2ywg` behave the same | Inferred (same app UI id and same library definition) |

### 16.5 Finding the answers on a real robot

**While the robot is still on the Ecovacs cloud.** This is the only way to learn the air-freshener command, because the official app does not work against Bumper. deebot-client overhears commands the app sends to the robot and logs, at debug level, `Command <name> does not support p2p handling (yet)` for any it does not model. Run Home Assistant's Ecovacs integration in normal cloud mode with debug logging for `deebot_client`, then in the app toggle the air freshener, change the scrubbing pattern, press "empty now" and change the auto-empty setting. The log gives the command names. For payloads, subscribe to the same topic with an MQTT client using the library's credentials (appendix J section 7.1).

**Once on Bumper.** Send these with Home Assistant's `vacuum.send_command` and read the replies in Bumper's debug log (logger `helperbot`):

| Probe | Answers |
|---|---|
| `getWaterInfo` with the OZMO Pro plate attached | Are `sweepType` and `type` reported? |
| `setWaterInfo` `{"amount": 2, "sweepType": 2}`, then `{"sweepType": 1}` alone | Is the pattern settable, and without a flow level? |
| `getAutoEmpty` | Which fields: `enable`, `status`, `frequency`? |
| `setAutoEmpty` `{"enable": 1}`; `{"act": "start"}`; `{"enable": 1, "frequency": "auto"}` | Switch, "empty now", frequency |
| `stationAction` `{"act": 1, "type": 1}`; `getStationState` | Does T9 firmware speak the T10-style commands? |
| `getLifeSpan` `["dModule"]`, then all five types, then `["dustBag"]` | Consumables; behaviour with no capsule |
| `getDModule`; `setDModule` `{"enable": 1}` | The air-freshener hypothesis |
| Watch `onAutoEmpty`, `onStationState`, `onWaterInfo`, `onFwBuryPoint-bd_setting` during a clean and an empty cycle | What the robot pushes by itself |

### 16.6 Getting a change into use

- **Upstream.** deebot-client is contribution-only: maintainers review pull requests but take no feature requests. A T9+ contribution is the definition file, any new command and capability code, tests, and evidence from a real robot. Development needs Python 3.14 and a Rust toolchain; work from a clone of upstream, not from the copy in `third_party/`. A release follows, then a Home Assistant pull request bumping the pinned version, and separate Home Assistant pull requests for new entities.
- **Interim.** In an installed package the definition files are ordinary files, so a self-contained candidate can replace `deebot_client/hardware/lhbd50.py` in Home Assistant's Python environment. Layer A is deliberately a single file for this reason. A Home Assistant update reinstalls the package and removes it. Features that need new entities cannot be had this way.
- **Today, with no change at all.** `vacuum.send_command` reaches every command above through Bumper, so an automation can already call `setAutoEmpty` with `{"act": "start"}`.

### 16.7 Suggested order

1. Discover commands while on the cloud (16.5, first part). This is the only step that cannot be done later.
2. Move the robot to Bumper and run the probes (16.5, second part).
3. Write the definition file (layer A) from the probe results and run it locally.
4. Contribute it upstream with the probe evidence; then the library changes of layer B; then the Home Assistant entities of layer C.
5. In Bumper, extend the test fake robot (section 11.2) to answer `getAutoEmpty`, `setAutoEmpty`, `getLifeSpan` with `dModule`, and `getWaterInfo` with `sweepType`.
