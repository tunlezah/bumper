# F — Robot-side network & trust: can a local server stand in for the Ecovacs cloud for a DEEBOT T9+ (lhbd50)?

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Scope: the **robot side**. How a T9+ and same-generation MQTT robots (OZMO 950, T8/T8 AIVI, N8, T9/T9 AIVI, X1) reach the cloud, and whether Bumper on the LAN can take the cloud's place. Research only; no changes made under `/home/user/bumper`.

Confidence labels: **VERIFIED** (primary source), **REPORTED** (community), **INFERRED**, **UNKNOWN**.

Note on offensive detail: rooting, firmware decryption and BLE RCE are summarized at a high level and cited by reference. Exact key-derivation strings, RCE payloads and root-password formulas are in the linked talks/repos and are **not** reproduced here — they are not needed to run a local server, and the task scope is "summarize public documentation and link it; no exploit development."

---

## 0. Bottom line (make-or-break verdict)

**A local server CAN stand in for the cloud for the T9 family, and this is already proven in the field for siblings of the T9+ — but with two concrete caveats that must be designed for.**

- The T9+ (`lhbd50`) is the same generation/protocol as robots **already reported working with Bumper**: OZMO 950 (`yna5xi`), T8/T8 AIVI (`b742vd`/`x5d34r`), N8+ (`7bryc5`/`b2jqs4`), **T9 AIVI (`659yh8`, reported working)**, T10 PLUS (`rss8xk`, maintainer-confirmed), X1 OMNI (`1vxt52`, reported working). All are `smartType` `MQ_AP`, MQTT+JSON, same provisioning shape. T9+ differs from T9 AIVI only by camera/features, not transport. **INFERRED/REPORTED (high confidence)** that the T9+ behaves like these.
- **Caveat 1 — port 443 vs 8883.** This generation connects MQTT **over port 443**, not 8883. Bumper's HTTPS also uses 443, so you MUST put an SNI-splitting reverse proxy (nginx/Traefik) in front that routes `mq*`/MQTT hostnames to 8883 and everything else to the web server. This is the single most common cause of "robot won't connect" reports. **VERIFIED** (bmartin #103, MVladislav #190, #89, #205; nginx configs in both repos).
- **Caveat 2 — RSA vs EC certificate + trust.** Some robots in this family reject Bumper's default EC server key and need an **RSA** key (`CERT_KEY_TYPE=rsa`). Separately, whether the robot validates Bumper's self-signed CA at all is **firmware-dependent**: older/EOL firmware on this generation is widely reported NOT to verify TLS (so Bumper's self-signed cert just works), but Ecovacs shipped TLS-validation-hardening firmware in Dec 2024 for *newer* models, and a hardened T9+ firmware could require installing Bumper's CA on the robot (UART, one-time). **REPORTED/INFERRED.**

The critical unknown that only a packet capture on a real T9+ resolves: **does current T9+ firmware validate the server certificate, and does it still connect on 443?** See §7.

---

## 1. Boot/connect sequence of this firmware generation

### 1a. Robot identity & provisioning model
**VERIFIED** (MVladislav `docs/internals/authentication.md`, itsjfx x1_omni notes, eco-sunshine):
- The robot does **not** log in with an Ecovacs account. During Wi‑Fi provisioning it is handed: its server/broker endpoint (`lb`), a region/DC code, and it already holds its own identity+secret in flash (`SYSINFO` partition): `did`, `mid`/class, `resource`, `name`/`sn` (serial), `password` (8‑char), `mac`.
- These are stored on-device (`SYSINFO` / `rwCfg.json` / `defIot.json`), so once on Wi‑Fi the robot never needs the account cloud again — it just needs its broker reachable. This confirms Bumper's core premise for this generation. **VERIFIED** (itsjfx x1_omni.md "this is set during WiFi provisioning, and can be overridden"; Bumper How_It_Works "once ... configured ... never needs to communicate with EcoVac's servers again").

### 1b. Pre-MQTT HTTP (older XMPP-era lookup vs newer NGIoT)
- **Legacy/XMPP path (OZMO 930 era, NOT T9+)**: plain HTTP `POST http://lbo.ecouser.net:8007/lookup.do` with `{"todo":"FindBest","service":"EcoMsgNew"}` → server returns `{ip,port:5223,result:"ok"}`; also `service":"EcoUpdate"` for OTA host. Bumper implements both (`handle_lookup`). **VERIFIED** (eco-sunshine protocol.md; Bumper `single_paths.py handle_lookup`).
- **NGIoT/MQTT path (T9+ generation)**: the robot's broker endpoint is **baked in at provisioning** (`jmq-ngiot-{region}.area.ww.ecouser.net`, stored in `rwCfg.json`). The robot connects MQTT directly to that host on **443**; it does not appear to need a separate pre-MQTT load-balancer HTTP call the way the XMPP robots do — the `lb` was provided during setup. **INFERRED** (itsjfx: "main endpoint is `jmq-ngiot-au.area.ww.ecouser.net` on 443 ... set during WiFi provisioning"; also `mq-ww.ecouser.net` present in SYSINFO, "NOT SURE IF USED").
- OTA check (after boot / factory reset) is a separate HTTPS GET to `portal-ww.ecouser.net/api/ota/products/{product}/class/{class}/firmware/latest.json?sn=..&ver=..&mac=..&plat=..&module=fw0`. **VERIFIED** (itsjfx x1_omni.md; eco-sunshine firmware.md).

### 1c. Hostnames this generation resolves (robot side)
From itsjfx (X1, same gen), eco-sunshine, Bumper SAN/DNS lists, and the configGroupsResponse the app serves:
- `jmq-ngiot-{region}.area.ww.ecouser.net` — **NGIoT MQTT broker (443)** — the main one. For T9+ the app's config group names `jmq-ngiot-de.area.ww.ecouser.net`. **VERIFIED** (configGroupsResponse `lhbd50.service.jmq`).
- `mq-ww.ecouser.net` / `mq-{region}.ecouser.net` — legacy MQTT host, present in SYSINFO, may be used by older firmware on this gen. **REPORTED**.
- `portal-ww.ecouser.net` — REST + OTA. **VERIFIED**.
- `api-ngiot.dc-{region}.ww.ecouser.net`, `api-app.dc-{region}.ww.ecouser.net`, `users-base.dc-{region}.ww.ecouser.net`, `api-rop...`, `api-base...` — app-facing v2+ REST (robot uses `api-ngiot`/`portal` subset). **VERIFIED** (Bumper DNS_Setup, certs.py).
- `lbo.ecouser.net` / `lb.ecouser.net` — load-balancer (XMPP era + present on this gen). **REPORTED**.
- `*.area.ww.ecouser.net`, `ca.robotww.ecouser.net`, `jmq-ngiot-*.dc.robotww.ecouser.net` — newer firmware uses a `robotww.ecouser.net` sub-domain tree (seen on DEEBOT NEO 2.0, bmartin #160: `jmq-ngiot-na.dc.robotww.ecouser.net`, `ca.robotww.ecouser.net`). **REPORTED** — relevant if T9+ firmware was updated into this scheme.
- Aliyun (`*.iot-as-mqtt.cn-shanghai.aliyuncs.com`, `*.itls.*.aliyuncs.com`, `iot-auth-global.aliyuncs.com`) — China-region MQTT and some global polling; the HA thread reports a robot polling `iot-auth-global.aliyuncs.com` every ~2s (user blocked it with no ill effect). **REPORTED**.
- `bigdata-*.ecovacs.com`, `sa-*-datasink.ecovacs.com`, `recommender.ecovacs.com` — telemetry (optional). **VERIFIED** (Giese DC32: "bigdata", "data_upload" key collection endpoints).

### 1d. Ports
- **MQTT over 443 (TLS)** for this generation — NOT 8883. Confirmed repeatedly. 8883 is accepted by Bumper and older robots. 1883 plain is internal/helper only. **VERIFIED** (bmartin #103 edenhaus "950 connecting to mq-ww.ecouser.net on port 443"; MVladislav #190/#205; itsjfx `netstat: medusa → 18.144.160.2:443`).

### 1e. MQTT client-id / username / password / topics / QoS
**VERIFIED** (itsjfx x1_omni + cloud-reversing.md; Bumper `mqtt/server.py`, `helper_bot`):
- **Client-id**: `{did}@{class}/{resource}` (e.g. the robot's did @ mid/class / 4-char resource). Bumper splits on `@` then `/`; a class in `USER_CLASS_IDS` (`ecouser`,`bumper`,`USER`) = app, else = robot.
- **Username**: the robot's serial (`sn`/`name`). May carry base64 app headers after a backtick (app side).
- **Password**: the 8-char `password` from SYSINFO (robot) / token (app). With `USE_AUTH=False` Bumper accepts as-is.
- **Topics** (robot ↔ cloud/helper):
  - `iot/atr/<event>/<did>/<class|mid>/<resource>/j` — robot→cloud broadcast telemetry (status, pose, `onFwBuryPoint-bd_sysinfo`, `reportStats`). QoS 0.
  - `iot/p2p/<cmd>/<sender…>/<receiver…>/q|p/<reqid>/j` — request (`q`) to robot / response (`p`) from robot. The real cloud's sender id is literally `HelperMQClientId-awsna-sts-ngiot-mqsjmq-<N>/ecosys/1234`. Bumper's helper bot uses `helperbot/bumper/helperbot`. QoS 0.
  - `iot/cfg/<did>/<mid>/<resource>/j/setting2` — cloud→robot config push.
  - `iot/dtgcfg/<mid>/<did>/<resource>/j/{MQACL,setting2}` — cloud→robot config (incl. a Lua ACL script `rcpRules`/`luaScript`). `iot/dtcfg` variant also seen.
  - `iot/scsync/<key>` — robot publishes during Wi-Fi setup; Bumper matches it to the app's poll key to finish onboarding. **VERIFIED** (MVladislav onboarding branch).
- Bumper's helper bot subscribes `iot/p2p/+/+/+/+/helperbot/bumper/helperbot/+/+/+`, `iot/p2p/+`, `iot/atr/+`. **VERIFIED** (`bumper/mqttserver.py` MQTTHelperBot).
- **Keepalive**: not pinned down from sources; robot uses standard MQTT PINGREQ/PINGRESP (itsjfx wireshark filters reference Ping Request/Response). **UNKNOWN** (exact interval) — capture needed.

---

## 2. TLS and trust (the crux)

### 2a. What the research actually says about robot TLS validation
**VERIFIED — primary sources (Giese & Luedtke):**
- DEF CON 32 (2024-08-11) slide "TLS sadness in the Robot": *"MQTT & TLS connections accept self-signed certs on some devices — Allows MITM — OTA updates can be injected. Perfect tool: certmitm."* Note the qualifier **"on some devices"** (37C3 2023 said it unconditionally; DC32/HITCON added "on some devices"). File: `dontvacuum.me/talks/DEFCON32/DEFCON32_reveng_hacking_ecovacs_robots.pdf` p.56; 37C3 p.64; HITCON p.? .
- itsjfx (X1 Omni, same generation, firmware current as of mid-2024): *"the client on the robot doesn't seem to check certificates"* and the MQTT endpoint uses a self-signed TLS cert so mitmproxy needed `--ssl-insecure`. Injecting a CA to `/etc/ssl/certs` on the robot "doesn't seem to be needed." **VERIFIED** (itsjfx `x1_omni.md`, `ValetudoEV.md`).
- **CVE-2024-52330** (CISA/assigner cisa-cg, pub 2025-01-23): *"ECOVACS lawnmowers and vacuums do not properly validate TLS certificates. An unauthenticated attacker can read or modify TLS traffic, possibly modifying firmware updates."* Affected list = X1/X2/X5/T10/Mate X families with per-model **fixed** firmware versions. **VERIFIED** (cveawg.mitre.org/api/cve/CVE-2024-52330).
- Ecovacs advisory **dsa20241217001** (2024-12-17): "Missing TLS Certificate Validation in App" — App fixed in 3.0.0; firmware fixes listed per model (X2 OMNI 1.76.6, T10 PLUS-rss8xk 1.7.5, T10-jtmf04 1.7.5, X1 OMNI/TURBO/PRO 2.4.41, X1/X1 PLUS 1.7.3, etc.). **VERIFIED.**
- CVE-2024-52329: app plugins don't validate TLS (fixed app 3.0.0). CVE-2026-66404 (JPCERT, 2026): DEEBOT PRO M1/K1VAC don't validate server certs in MQTT — different (newer) models, shows the class of bug persists. **VERIFIED.**

**Interpretation for the T9+:**
- The T9 family is **older/EOL** (T8 Q2/2020, T9 2020/2021, N8 Q4/2021 per robotinfo.dev). The T9/T9+/T8/N8 are **NOT in the CVE-2024-52330 fixed-firmware table** and **NOT in dsa20241217001's patched list** — the patched list stops at X1/T10/X2/X5. This strongly suggests **T9-family firmware was never hardened for TLS validation** and continues to accept self-signed certs. **INFERRED (high confidence)** — i.e. Bumper's self-signed CA should "just work" on a T9+ at the TLS layer, no CA install on the robot required.
- Counter-evidence to watch: if a specific T9+ unit received a late firmware that joined the `robotww.ecouser.net` + `ca.robotww` scheme (as DEEBOT NEO 2.0 did, bmartin #160, which **rejected** a self-signed cert with a TLS `bad_certificate` alert before MQTT CONNECT), then that unit would need Bumper's CA installed on-device. **REPORTED** (bmartin #160 is a newer model, not T9, but demonstrates the hardened behavior exists in the field).

### 2b. Is an Ecovacs CA pinned? Client cert?
- **No client certificate** is required from the robot in the working path; Bumper's MQTT listener asks for an *optional* client cert (`CERT_OPTIONAL`) and robots don't present one. **VERIFIED** (Bumper `tls.py`, authentication.md).
- Pinning: the research found robot MQTT **not** pinning on this generation (accepts self-signed). The **app** pins only the MQTT broker (removable via Bumper's `patch-mqtt-trust.py`); the app's NGIoT channel uses a native mbedTLS stack reading only the system store. Robot-side pinning on hardened firmware (NEO 2.0) = trusts only shipped CA bundle. **VERIFIED (app) / REPORTED (robot, newer fw)**.
- Bumper serves its CA to robots that fetch a trust bundle at `GET /ca-certificates.tar.gz` (`single_paths.handle_ca_certificates`) — relevant if firmware pulls an updated CA bundle. **VERIFIED**.

### 2c. EC vs RSA server key (a trust-layer gotcha distinct from CA validation)
Even when the robot doesn't validate the CA, some robots in this family **reject an EC (ECDSA P-256) server key** in the TLS handshake and need **RSA**. Set `CERT_KEY_TYPE=rsa` / `CERT_RSA_KEY_SIZE=2048` (or `--rsa` to the cert script). Confirmed-needing-RSA: OZMO 920 (`vi829v`, fw 1.8.2, "firmware rejects EC certificates entirely"), N20/N20 Plus, N30 Plus, U2 PRO (maybe); check-needed for N10, X5 OMNI. **VERIFIED/REPORTED** (MVladislav #205; models.md). Bumper's bundled `create_certs` Go binary emits **RSA-2048** by default; the newer MVladislav python/script path defaults to **EC** — so a from-source EC default can silently break a robot that needs RSA. **VERIFIED** (create_certs.go uses `rsa.GenerateKey`; certs.py defaults EC). The local repo (`/home/user/bumper`) ships only the Go `create_certs` (RSA) — so its default is RSA, which is the safer default for this generation.

### 2d. TLS version
- Bumper default policy accepts TLS 1.0+ with `@SECLEVEL=0` legacy ciphers (local `bumper/tls.py`, `BUMPER_TLS_MIN_VERSION`). itsjfx observed the X1 negotiating against a self-signed endpoint fine; NEO 2.0 used **TLS 1.3**. T9-gen likely TLS 1.2. Exact version/cipher **UNKNOWN** — capture needed; Bumper now logs it per connection. **INFERRED**.

---

## 3. Provisioning / pairing

### 3a. How a T9+ gets Wi-Fi + endpoint
**VERIFIED/REPORTED** (ecovacs-privacy-control, eco-sunshine, ValetudoEV, Ecovacs support pages, MVladislav onboarding branch):
- Mode: **Wi‑Fi AP mode** (`MQ_AP` smartType). User presses RESET ~1s; robot beeps "ready for network setup" and raises AP `ECOVACS_xxxx`. T9 generation is **AP-based, not BLE** (BLE provisioning is newer models X2/Goat/T80/etc.; T9+ config group `smartType=MQ_AP`, `smartTypes=["MQ_AP"]`). QR-to-camera is AIVI/camera-model specific and optional. **VERIFIED** (configGroupsResponse `lhbd50`).
- Phone joins `ECOVACS_xxxx`, then POSTs to the robot's local HTTP RPC: `POST http://192.168.0.1:8888/rcp.do` with body `{"td":"SetApConfig","s":<SSID>,"p":<PASSPHRASE>,"u":<userid>,"sc":<session code>,"sck2":...,"lb":<broker host e.g. jmq-ngiot-REGION.area.ww.ecouser.net>,"i":{"a":<area>,"dc":<dc code>,"r":<domain>,"v":"ww"}}` → `{"ret":"ok"}`. The robot then joins home Wi‑Fi and connects to the `lb` broker. **VERIFIED** (ValetudoEV `EcovacsWifiConfigurationCapability.js` has the exact payload; ecovacs-privacy-control; eco-sunshine protocol.md; robot-side handler is `goahead` web server on :8888, cgi `startFct`/`reqDo`, driven by `/etc/wifi/bumbee_hook.sh` → `mdsctl bumbee '{"todo":"SetApConfig",...}'`, per itsjfx).
- The region/DC assignment (`lb`, `sc`, `dc`, area) IS stored on the robot (SYSINFO via `bumbee_hook.sh` writes `{"did","password","type","sc","lb"}`) and **determines the hostnames it uses afterward**. **VERIFIED** (itsjfx: `ubi_leb_update_str /dev/ubi2_0 -i "{\"did\"...\"lb\":\"${lb}\"}"`). Crucially this means **the broker host can be overridden at provisioning** — itsjfx overrides it in ValetudoVE, i.e. you can point the robot straight at a local IP without DNS tricks if you re-provision.

### 3b. Does an already-paired robot keep working under DNS redirect?
**VERIFIED (for this generation, via siblings).** Yes: the robot caches its broker host but resolves it by DNS at connect time, so overriding `*.ecouser.net` (and Aliyun where used) to the Bumper IP captures it. Multiple reports (T8 AIVI #108, X1 #132, OZMO 950 #103, T9 #190) show the robot reaching Bumper after DNS override + power cycle. A full power cycle (red switch, off the dock) is often needed to flush DNS. **VERIFIED/REPORTED**. Bumper docs' claim ("never needs the cloud again once on Wi‑Fi") holds for this generation at the control layer. The ONE friction: the robot must still re-resolve and reconnect, so the override + SNI-proxy must be in place.

### 3c. App-less / tool provisioning for a T9+
- **Server-side onboarding** is implemented in MVladislav's `feat/robot-wifi-onboarding` branch: Bumper answers `PreWifiConfig`→`PollSCResult` (pending shape `ret:fail, errno:600, subCode:1`) until the robot logs in over MQTT and publishes `iot/scsync/<key>`, then returns the robot identity; `GetGlobalDeviceList` with the `did` returns the device. Bumper does **NOT** do the phone→robot AP handoff — that's `SetApConfig` to 192.168.0.1:8888, which the phone (or a script) must send. **VERIFIED** (`bumper/onboarding.py`, `docs/getting_started/robot-onboarding.md`).
- **App-less scripts** that send `SetApConfig` directly exist: `kushagharahi/ecovacs-privacy-control` (tested on 900/901/930), `Dahrkael/eco-sunshine` (`rcp.do`, flagged "unvalidated alternative"), `itsjfx/ValetudoEV` (`EcovacsWifiConfigurationCapability.js`). These give a working template for provisioning a T9+ without the Ecovacs app, pointing `lb` at the local server. **VERIFIED** (repos). The exact `sc`/`sck2`/`u` semantics for the T9+ are not fully documented — capture or trial needed.

---

## 4. Rooting / local access state for the T9 family

**Public documentation summary only — no method detail reproduced.**
- **Root is publicly available** for the entire T9 family, via UART serial console, rated "easy": T8 (`b742vd`), T8 AIVI (`x5d34r`), N8 (`36xnxf`), OZMO 950 (`yna5xi`), X1 (`1vxt52`), T10 PLUS (`rss8xk`) all list "Root supported: y (≈Q3/2022), Root method public: y, easy (UART)". T9/T9+ specific pages are not published on robotinfo.dev, but DC32 explicitly lists "DEEBOT N9/T9" as covered and rooted, and the family shares the Horizon X3M / px30 platform. **VERIFIED** (robotinfo.dev device pages; DEF CON 32 "Devices covered"/"Summary: We have root for most released Ecovacs robots").
- **Is root needed for Bumper? Generally NO for the T9 generation** — because the robot doesn't validate TLS, Bumper's self-signed cert is accepted without touching the robot (itsjfx: injecting a CA "doesn't seem to be needed"). Root/UART becomes necessary **only** if a unit runs hardened firmware that rejects self-signed certs — then you install Bumper's CA on-device (MVladislav `certificate-unpinning-bot.md` documents the one-time file replacement over UART: overwrite `/data/ca.crt`, `/data/ca-certificates/ca.pem`, append to `ca-certificates.crt`; tested on T10 PLUS). **VERIFIED/REPORTED**.
- What root additionally enables that matters here: reading the robot's `did`/`mid`/`resource`/`password` from SYSINFO (`mdsctl bumbee '{"todo":"QueryIotInfo"}'`) so you can pre-register it in Bumper or drive it with deebot-client/Valetudo directly; and overriding the broker host in `rwCfg.json`/`/etc/hosts`. **VERIFIED** (itsjfx). This is a convenience, not a requirement, for the standard Bumper path.
- Caution from the research: **do not OTA-update** a T9-family robot you intend to keep locally controllable — updates can revert CA changes and (on some models) harden TLS. robotinfo.dev X1 page: "Do not update firmware via OTA if you plan to ever root your device." **VERIFIED**.

---

## 5. Things the robot expects from the server over time (that Bumper might not provide)

**VERIFIED/REPORTED** (itsjfx cloud-reversing.md message catalog; eco-sunshine; Bumper source):
- **Time sync**: the real cloud sends native p2p `SetTime` `{ts, tsInSec}` and timezone. A robot with an unset RTC (never cloud-connected, or factory reset) needs this or scheduling/logs misbehave. Bumper's `main` sent only `setTimeZone` (an app→cloud call the robot has no handler for); **MVladislav `fix/robot-clock-sync` corrects this to send native `SetTime` + `SetTZ`** p2p commands on connect. This is a real gap the project should carry. **VERIFIED** (commit 7fdb5cb; itsjfx shows `SetTime` req/res on the wire).
- **`iot/cfg` / `iot/dtgcfg` config pushes** (`setting2`, `MQACL` with a Lua ACL script): the real cloud pushes these; the robot operates without them in practice (Bumper doesn't send them and robots still work), but the `MQACL` Lua `rcpRules` governs which p2p messages the robot accepts — if a future firmware enforces a default-drop ACL absent the push, commands could be refused. **REPORTED/INFERRED** — worth watching; not observed to break Bumper on this gen.
- **`getInfo`/`GetWKVer`/`GetVersion`-style queries**: the cloud periodically polls the robot (`getInfo` with `["getMapState","getChargeState",...]`). These are robot-answered; Bumper's helper bot can issue them. Firmware version is learned by Bumper from the robot and written to the bot record. **VERIFIED**.
- **OTA check replies**: robot GETs `portal-ww.ecouser.net/api/ota/.../latest.json`. If Bumper returns "no update"/404 the robot simply doesn't update (fine). The real OTA infra for the XMPP era is now dead anyway (eco-sunshine measured `portal-ww` `/api/ota/` → "Not Found", EcoUpdate host timeout). Bumper should answer OTA checks with "no update" to avoid retries. **VERIFIED/INFERRED**. Bumper's `users.py`/`single_paths` already advertise an update server IP/port for `EcoUpdate` lookups.
- **Log / data-collection uploads**: robot POSTs telemetry — `/data_collect/upload/generalData` (maps/photos), `bigdata`, `fw-bury-point` (`iot/atr/onFwBuryPoint-bd_sysinfo`), `/lg/log.do`, `/sa`. Bumper stores or no-ops these (`handle_sa`, `/lg/log.do`, `/data_collect/upload/generalData`). If these endpoints 404/hang, some firmware retries noisily but keeps functioning. **VERIFIED** (Bumper routes; Giese "bigdata"/"data_upload").
- **Map/photo uploads**: camera models (T9 AIVI, X1) upload AI pictures/maps; Bumper stores map/job docs and camera pictures but **camera live-stream is not implemented** (uses AWS Kinesis / Aliyun, out of Bumper scope). T8 AIVI reports "works but camera doesn't." **VERIFIED/REPORTED** (#108).
- **Failure behavior when the server is wrong**: robots reconnect-loop on MQTT (observed `BadHttpMethod: Invalid method encountered: b'\x10...'` in Bumper logs = MQTT CONNECT byte 0x10 hitting the HTTP parser because 443 wasn't SNI-split to 8883). Voice prompts "can't connect to server" and the app shows "Data acquisition timed out" / device offline when MQTT auth or routing fails. **VERIFIED** (bmartin #103/#132, MVladislav #190/#205, HA thread).

---

## 6. Practical DNS + certificate-SAN guidance for this generation

### 6a. Domains/wildcards to override (robot + app)
Top-level wildcard override is simplest and covers the robot:
```
address=/ecouser.net/<BUMPER_IP>
address=/ecovacs.com/<BUMPER_IP>
address=/ecovacs.net/<BUMPER_IP>
```
If wildcards aren't possible, the robot minimally needs (this generation):
`jmq-ngiot-{region}.area.ww.ecouser.net`, `jmq-ngiot-{region}.dc.ww.ecouser.net`, `mq-ww.ecouser.net`, `mq-{region}.ecouser.net`, `portal-ww.ecouser.net`, `lbo.ecouser.net`, `lb.ecouser.net`, `api-ngiot.dc-{region}.ww.ecouser.net`, and (newer fw) `*.robotww.ecouser.net` incl. `ca.robotww.ecouser.net`, `jmq-ngiot-{region}.dc.robotww.ecouser.net`. App adds `gl-{cc}-api.ecovacs.com`, `gl-{cc}-openapi.ecovacs.com`, `api-app.*`, `users-base.*`, `portal*.ecouser.net`. China/Aliyun region adds `*.aliyuncs.com`, `*.aliyun.com`, `iot-auth-global.aliyuncs.com`. **VERIFIED/REPORTED** (Bumper DNS_Setup, MVladislav dns.md, certs.py, itsjfx, HA thread).
Reminder: a robot takes DNS from DHCP; phones/robots can bypass via DoH/DoT — ensure the robot uses the LAN resolver. **VERIFIED**.

### 6b. Local Bumper's SAN list vs what's needed — GAP ANALYSIS
`/home/user/bumper/create_certs/Bumper_SAN.txt` currently contains only:
```
ecovacs.com, *.ecovacs.com, ecouser.net, *.ecouser.net, ecovacs.net, *.ecovacs.net,
*.ww.ecouser.net, *.dc-eu.ww.ecouser.net, *.dc.ww.ecouser.net, *.area.ww.ecouser.net
```
Findings:
1. **`*.ecouser.net` is a single-label wildcard** — it does NOT match multi-label hosts like `jmq-ngiot-de.area.ww.ecouser.net` or `api-ngiot.dc-eu.ww.ecouser.net`. The deeper entries (`*.ww.ecouser.net`, `*.dc.ww.ecouser.net`, `*.dc-eu.ww.ecouser.net`, `*.area.ww.ecouser.net`) are there precisely to cover the robot's NGIoT hosts — **good**, but coverage is region-specific (`dc-eu`, not `dc-na`/`dc-as`) and the robotww scheme is **missing**. **VERIFIED**.
2. *(Corrected after review.)* This report originally claimed the last line of the file was corrupted (`…ecouser.netf3115b9`). That was wrong: the file has no trailing newline, and unrelated command output ran onto its last line in the terminal. The file is intact and its last entry is `*.area.ww.ecouser.net`.
3. **Missing vs MVladislav's working SAN set** (`scripts/certs/create-cert.sh` / `bumper/utils/certs.py`): the robotww tree (`*.robotww.ecouser.net`, `ca.robotww.ecouser.net`, `*.dc.robotww.ecouser.net`, `jmq-ngiot-eu.dc.robotww.ecouser.net`), the other regions (`*.dc-na.ww`, `*.dc-as.ww`, `*.dc-aus.ww`), the app `*.ecovacs.com` sub-hosts (gl-*), and the Aliyun hosts (`*.aliyuncs.com`, `*.aliyun.com`, `*.iot-as-mqtt.cn-shanghai.aliyuncs.com`, `*.itls.eu-central-1.aliyuncs.com`). The local Go `create_certs` reads `Bumper_SAN.txt`, so to support a T9+ (esp. updated firmware) the SAN list needs these added. **VERIFIED** (comparison of local Bumper_SAN.txt vs MVladislav certs.py RAW_DOMAINS / create-cert.sh).

Recommendation for the integration work (not applied): extend the local `Bumper_SAN.txt` with the missing names from the MVladislav SAN set, AND default the server key to **RSA** for this generation, AND ship the nginx/Traefik SNI-split (443→8883 for `mq*`/NGIoT, else web). All three are the difference between "T9+ connects" and "robot reconnect-loops."

---

## 7. Unknowns that need a packet capture on a REAL T9+ (`lhbd50`)

The following cannot be settled from public sources and are the make-or-break items. Recommended capture setup follows Bumper's own `docs/Sniffing.md` / itsjfx method: robot on an isolated VLAN; a resolver (dnsmasq/Pi-hole) that logs queries and points Ecovacs domains at the capture box; `tcpdump -i <if> -w t9.pcap` on 443/8883/5223; mitmproxy transparent with Bumper's CA (`--ssl-insecure` to tolerate the robot's self-signed side); plus, if rooted, `SSLKEYLOGFILE` from the robot for Wireshark TLS decrypt. Power-cycle the robot (red switch, off dock) to force fresh DNS+reconnect.

Capture to answer:
1. **DNS log**: exact hostnames the current T9+ firmware resolves at boot and steady-state — confirm `jmq-ngiot-{region}.area.ww.ecouser.net` vs the newer `*.robotww.ecouser.net` scheme, and whether `mq-ww` / `lbo.ecouser.net` / Aliyun are used. Decides the exact SAN + DNS override list.
2. **Port**: confirm MQTT is on **443** (expected) and whether any 8883 fallback is attempted. (tcpdump on both.)
3. **TLS validation — THE key question**: present Bumper's **self-signed** cert and watch the handshake. (a) Does the robot complete the handshake and send MQTT CONNECT (= no validation, like X1/itsjfx) or (b) does it send a TLS `bad_certificate`/`certificate_unknown` alert and drop (= hardened, like NEO 2.0 #160)? If (b), test installing Bumper's CA on the robot via UART and re-test. Record negotiated **TLS version + cipher** (Bumper logs these per-connection).
4. **EC vs RSA**: test an EC server key then an RSA key; record which the T9+ accepts in its ClientHello/handshake (decides `CERT_KEY_TYPE`).
5. **MQTT identity**: capture the exact client-id/username/password (`{did}@{class}/{resource}`, serial, 8-char pw) and the first subscriptions/publishes — confirm topic shapes (`iot/atr`, `iot/p2p`, `iot/cfg`, `iot/dtgcfg`, `iot/scsync`) and **keepalive interval**.
6. **Provisioning**: capture a fresh `SetApConfig` POST to `192.168.0.1:8888/rcp.do` from the app to get the T9+'s exact field set (`sc`/`sck2`/`u`/`lb`/`dc`/area), and the `iot/scsync` handshake, to validate MVladislav's onboarding flow end-to-end for `lhbd50`.
7. **Steady-state server expectations**: log what the robot requests over an hour — OTA `latest.json` polls, `/lg/log.do`, `/sa`, `bigdata`, `data_collect` uploads, `iot/cfg` pushes it waits for — and whether any 404/timeout triggers reconnect loops or voice errors. Confirms whether Bumper's current stubs are sufficient.

---

## Source list

Primary research (TLS/rooting):
- Dennis Giese & Braelynn Luedtke, "Reverse engineering and hacking Ecovacs robots," DEF CON 32, 2024-08-11 — https://dontvacuum.me/talks/DEFCON32/DEFCON32_reveng_hacking_ecovacs_robots.pdf (TLS slide p.56; devices covered p.6; root p.73-79; summary p.85)
- Giese & Luedtke, "Sucking dust and cutting grass," 37C3, 2023-12-27 — https://dontvacuum.me/talks/37c3-2023/37c3-vacuuming-and-mowing.pdf (TLS p.64; Bumper "confirmed to work for older models (pre-2020)" p.76)
- Giese & Luedtke, HITCON CMT 2024 — https://dontvacuum.me/talks/HITCON2024/HITCON-CMT-2024_Ecovacs.pdf ("Ecovacs damage control" / vendor-fix status p.81)
- Giese, "How Ecovacs robots got hacked," NULLcon Goa 2025 — https://dontvacuum.me/talks/NULLconGoa2025/NULLconGoa2025_How_Ecovacs_robots_got_hacked.html
- robotinfo.dev device pages: https://robotinfo.dev/ ; T8 (b742vd), T8 AIVI (x5d34r), N8 (36xnxf), OZMO 950 (yna5xi), X1 (1vxt52), T10 PLUS (rss8xk). (T9/T9+ pages not published.)
- CVE-2024-52330 (robot TLS validation) — https://cveawg.mitre.org/api/cve/CVE-2024-52330 ; CVE-2024-52329 (app TLS) ; CVE-2024-11147 (root password) ; CVE-2024-52331 (firmware decryption key) ; CVE-2026-66404 (M1/K1 MQTT TLS) — all via cveawg.mitre.org/api/cve/<id>
- Ecovacs advisory dsa20241217001 "Missing TLS Certificate Validation in App" (2024-12-17) — https://www.ecovacs.com/global/userhelp/dsa20241217001
- TechCrunch, "Ecovacs says it will fix bugs..." 2024-08-22 — https://techcrunch.com/2024/08/22/ecovacs-says-it-will-fix-bugs-that-can-be-abused-to-spy-on-robot-owners/

Protocol / provisioning / interop:
- itsjfx/ecovacs-hacking (X1 Omni, same generation) — https://github.com/itsjfx/ecovacs-hacking (`x1_omni.md` TLS/MQTT/SYSINFO/provisioning; `cloud-reversing.md` topic & message catalog)
- itsjfx/ValetudoEV — https://github.com/itsjfx/ValetudoEV (`EcovacsWifiConfigurationCapability.js` SetApConfig payload; `Ecocloud.js` aedes MQTT-over-443 broker PoC)
- kushagharahi/ecovacs-privacy-control — https://github.com/kushagharahi/ecovacs-privacy-control (app-less SetApConfig, tested 900/901/930)
- Dahrkael/eco-sunshine — https://github.com/Dahrkael/eco-sunshine (`docs/protocol.md`, `docs/firmware.md` — OTA/endpoint state measured 2026-10; rcp.do provisioning)
- ecovacs-deebot-js productIotMap / configGroups (model IDs, service.jmq) — local clones under scratchpad/src

Bumper project (the target + the active fork):
- Bumper docs: How_It_Works, DNS_Setup, Create_Certs, Sniffing — https://bumper.readthedocs.io/en/latest/
- bmartin5692/bumper issues: #103 (OZMO 950 fw1.8.2 → 443), #108 (Add T8 series; T8 AIVI working), #128 (N8+ working), #132 (X1 support, nginx needed), #160 (NEO 2.0 self-signed → bad_certificate alert)
- MVladislav/bumper: issues #190 (T9 fw2.5.5 → 443 workaround), discussions #205 (OZMO 920 RSA-not-EC), #277 (T9 AIVI + N8+ reported working), #51 (X1 working); docs reference/models.md (compat table incl. T9 AIVI 659yh8, N8+); internals/certificate-unpinning-bot.md (CA install over UART, tested T10 PLUS); getting_started/robot-onboarding.md; branches feat/robot-wifi-onboarding, fix/robot-clock-sync
- Local repo gap items: `/home/user/bumper/create_certs/Bumper_SAN.txt` (incomplete SANs), Go `create_certs` defaults RSA, nginx SNI example in `example/docker-compose/nginx/nginx.conf`
- HA community: "Ecovacs Deebot, Bumper and HA" — https://community.home-assistant.io/t/ecovacs-deebot-bumper-and-ha/444073 (N8, 901; robot cert non-validation, iot-auth-global.aliyuncs.com polling)
