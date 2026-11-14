# I — How DEEBOT T9+ (lhbd50) support can be verified

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Scope: verification without hardware (simulated robot + real client library), verification with
hardware (capture plan), and a payload corpus. Research only; nothing under `/home/user/bumper`
was modified (`git status --short` is empty). Scratch work is in
`/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/agentI/`.

Claim labels: **VERIFIED** (read in a cited file or observed in a command I ran this session),
**INFERRED** (follows from verified facts, not directly observed), **UNVERIFIED** (not checked or
not checkable here).

Abbreviations for paths:

* `REPO` = `/home/user/bumper` (HEAD `f3115b9`)
* `SRC` = `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src`
* `WORK` = `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/agentI`

## 0. Headline results

1. **VERIFIED — the unmodified repo already carries a simulated lhbd50 robot end to end with the
   real `deebot-client` 18.7.0.** Against a copy of the repo started on Python 3.14.6:
   login → device list (class `lhbd50`, named "DEEBOT T9+") → 25 different commands → map retrieval
   (15 `getMinorMap` pieces, SVG rendered) → `atr` events → 1 MiB response → 20 concurrent commands
   all worked. Details in section 4.3.
2. **VERIFIED — two real defects showed up in that run**, both reproducible without hardware:
   * `POST /api/lg/log.do` (`GetCleanLogs`) blocks 10 s and logs a `KeyError: 'resp'` traceback for
     a JSON robot (`REPO/bumper/plugins/bumper_confserver_portal_lg.py:51-58,70`). deebot-client
     issues this call every time the robot docks.
   * A robot that is offline or does not answer costs a full 10 s per command and is reported as
     `errno 500` (`REPO/bumper/mqttserver.py:91,154-159`), where the cloud reports `errno 4200`
     immediately (shape recorded in `SRC/bumper-mvladislav/tests/web/plugins/api/test_iot.py:61-68`).
3. **VERIFIED — the existing harness does not exercise any of this for a JSON robot.** Its fake bot
   is always class `ls1ok3`, answers one fixed string, and the only JSON round trip is `getWKVer`
   (section 1).
4. **VERIFIED — the premise that deebot-client "historically ran its tests against a Bumper Docker
   image" is not supported by its history.** Its MQTT tests have used an `eclipse-mosquitto:2.0.15`
   container since the fixture was introduced (section 2.1).
5. **Not covered by anything, including my run:** MQTT arriving on port 443 through the SNI proxy,
   TLS as a real robot negotiates it, a real robot's certificate validation, the Ecovacs Home app,
   class `um2ywg`. These need hardware (section 5).

## 1. Existing test infrastructure in the repo

### 1.1 The simulated bot (`tests/harness/harnesslib/bots.py`)

All VERIFIED by reading the file.

| aspect | what it does | where |
|---|---|---|
| class id | default `ls1ok3` (DEEBOT 900 series); no test passes another one | `bots.py:27`, `test_mqtt.py:97,135,149` |
| client id | `"{did}@{devclass}/{resource}"`, resource default `wC3g` | `bots.py:29` |
| credentials | username `"botsn_" + did`, password `"botpassword"` | `bots.py:29` |
| subscription | `iot/p2p/+/+/+/+/{did}/{class}/{res}/q/+/+` (any payload type) at QoS 0 | `bots.py:37`, `mqttclient.py:72-76` |
| answer | one fixed string `self.reply` for every command, on `iot/p2p/{cmd}/{did}/{class}/{res}/helperbot/bumper/helperbot/p/{reqid}/{type}`; silent if `reply is None` | `bots.py:40-50` |
| sender | hard-codes `helperbot/bumper/helperbot` as the addressee instead of mirroring topic segments 3–5 | `bots.py:47-49` |
| publish | QoS 0 only | `mqttclient.py:57,78-80` |
| transport | paho-mqtt, MQTT 3.1.1, clean session, TLS to port 8883 with the test CA, keepalive 60 | `mqttclient.py:17-25,64` |
| recording | every received `(topic, payload)`; only topic segment 10 (request id) is normalised | `bots.py:14-20,42` |

The bot has no notion of commands, state, events it emits by itself, or reconnecting.

### 1.2 Which cases cover bot → device list → command → response → atr

All VERIFIED (`REPO/tests/harness/test_mqtt.py`, goldens under `REPO/tests/harness/golden/mqtt/`).

| step of the path | case | class / payload | golden |
|---|---|---|---|
| bot connects, appears in `GetDeviceList`, disappears on disconnect | `test_bot_connect_and_disconnect` (`test_mqtt.py:31-43`) | `E2001@ls1ok3/wC3g` | `bot_connect_disconnect.json` |
| same, plus `GetGlobalDeviceList`, nicknames, removal | HTTP scenario `11_bots_via_mqtt_then_http` (`http_cases.json:210-240`) | `ls1ok3` and unknown `zz9zz9` | `http/11_bots_via_mqtt_then_http.json` |
| REST → helperbot → bot → REST, **JSON** | `test_helperbot_round_trips`, first block (`test_mqtt.py:100-112`) | `getWKVer`, header-only request, 1 small response | `helperbot_round_trips.json` `iot_json` |
| same, XML, via `iot`, `dim`, `lg` | `test_mqtt.py:114-128` | XML strings | same file |
| bot silent → timeout | `test_helperbot_timeout` (`test_mqtt.py:134-145`) | XML, checks ≥ 9 s | `helperbot_timeout.json` |
| `atr` broadcast reaches an app client | `test_atr_error_broadcast` (`test_mqtt.py:148-165`) | `iot/atr/errors/.../j`, body `{"code":102,"ts":...}` (not a real robot shape) | `atr_error_broadcast.json` |
| `+` wildcard semantics | `test_single_level_wildcard` (`test_mqtt.py:168-192`) | XML `atr` | `single_level_wildcard.json` |
| TLS versions on 8883 | `test_tls_matrix.py:47` | handshake only | `tls_matrix.json` |

Unit tests (`REPO/tests/test_mqttserver.py`) add in-process helperbot checks, again only for
`ls1ok3`, including the one realistic JSON robot answer in the repo (`getStats`, line 339).

### 1.3 What is NOT covered

| gap | status | evidence |
|---|---|---|
| Any class other than `ls1ok3`/`zz9zz9`; `lhbd50` never appears in `REPO/tests` | VERIFIED | `grep -rn lhbd50 REPO` hits only `bumper/models.py:1472` |
| JSON payload type `j` beyond one header-only `getWKVer`; no request with `body.data`, no JSON `atr` in robot shape, no command-specific answers | VERIFIED | `test_mqtt.py:100-112` |
| Large payloads (maps) | VERIFIED absent; my probe shows 1 MiB passes (4.3) | — |
| Several commands in flight at once (helperbot keeps one shared `command_responses` list and polls it every 0.1 s, `mqttserver.py:97,140-152`) | VERIFIED absent; probe shows 20 concurrent pass | — |
| The real client flow `user/login` → `getAuthCode` → `loginByItToken` → both device lists → `getProductIotMap` as one sequence with a bot present | VERIFIED absent (the HTTP scenarios cover the endpoints one by one) | `http_cases.json` |
| A client that subscribes to the robot's own `…/q/+/j` filter, as deebot-client does (`SRC/deebot-client/deebot_client/mqtt_client.py:37-49`) | VERIFIED absent | — |
| `lg/log.do` for a JSON robot | VERIFIED absent; the golden records only the XML path (`helperbot_round_trips.json` `lg_logs`) | — |
| MQTT on 443 through the nginx SNI proxy (`REPO/example/docker-compose/nginx/nginx.conf:6-22`) | VERIFIED absent; the harness and `scripts/docker-smoke.sh` talk to 8883 directly | `harnesslib/target.py:187-198` |
| Reconnects, session takeover with the same client id, ungraceful disconnect (keepalive expiry) | VERIFIED absent (only clean DISCONNECT, `test_mqtt.py:39`) | — |
| QoS 1/2 publish or subscribe | VERIFIED absent (`mqttclient.py:57`); probe: one QoS 1 publish was acknowledged | — |
| Robot-originated requests (robot → server p2p), retained messages, will messages | VERIFIED absent | — |
| Ecovacs Home app flows for this model | VERIFIED absent; already listed in `REPO/docs/modernisation/CHANGES.md:417-439` | — |

## 2. How the other projects test this path

### 2.1 deebot-client

* **VERIFIED — no Bumper in its tests, now or historically.** The current fixture is
  `SRC/deebot-client/tests/fixtures/mqtt_server.py:6-22`: image `eclipse-mosquitto`, version
  `2.0.15`, command `mosquitto -c /mosquitto-no-auth.conf`, plain MQTT on 1883, started through
  the Docker SDK (`tests/fixtures/base.py:172-220`) as a session fixture (`tests/conftest.py:86-91`).
  History check on a full-history clone (`WORK/deebot-client-hist`, 1586 commits):
  `git log -i -G"bumper" -- .github tests/conftest.py tests/fixtures .devcontainer .devcontainer.json docker-compose.yml requirements-test.txt`
  returns nothing (exit 0); the fixture was introduced with mosquitto in commit `32014fd`
  (2023-03-21), the first `tests/conftest.py` in `7fbf512` (2023-03-02). The only "Bumper" string
  in sampled revisions is a comment about passing a CA certificate (`deebot_client/models.py`,
  2022–2024 revisions).
* **VERIFIED — what its tests do instead.** Command tests feed a canned REST answer
  (`{"id": "ALZf", "ret": "ok", "resp": {header, body}}`, `tests/helpers/__init__.py:18-48`) into
  the command class and assert the emitted events (`tests/commands/json/__init__.py:32-48`).
  Message tests feed `{header, body:{data}}` into the message class. MQTT tests publish
  `iot/atr/test/{did}/{class}/{resource}/j` with a throw-away aiomqtt client
  (`tests/mqtt_util.py:23-42`). There is no fake robot and no REST server.
* **VERIFIED — recorded map sessions exist**: `tests/data/map/test_1.py` … `test_4.py` are event
  sequences (major map, 15 minor pieces, traces, rooms) for classes `yna5xi`, `kr0277`, `ilt3k8`.
  These are the most realistic map data in any clone and are what my fake robot served.
* **VERIFIED — the Home Assistant side had an explicit Bumper mode**:
  `SRC/deebot-4-ha/custom_components/deebot/const.py:40-52` (`CONF_VERIFY_SSL: False`, "Bumper has
  no auth and serves the urls for all countries/continents").

### 2.2 MVladislav/bumper

* VERIFIED — in-process pytest with real sockets: fixtures start the broker, helperbot and an
  aiohttp test client (`SRC/bumper-mvladislav/tests/conftest.py:120-160,254-279`).
* VERIFIED — helperbot tests publish the robot's answer by hand from an aiomqtt client; there is
  no reusable fake robot (`tests/mqtt/test_helper_bot.py:489-512,570-595`; "fake_bot" at
  `tests/mqtt/test_server.py:80-96` is only a connect with client id `bot_serial@class_x/res2`).
* VERIFIED — devmanager tests assert the offline shape
  `{"ret":"fail","errno":4200,"error":"endpoint offline"}` and a distinct timeout answer
  (`tests/web/plugins/api/test_iot.py:61-68,84-140`), and mock `send_command` for the success case
  ("NOTE: Fake, not useful, needs to be improved", line 70).
* VERIFIED — capture tooling that this repo lacks: `docker-compose-mitm.yaml:57-113` (mitmweb in
  SOCKS5 + regular mode with the Bumper CA), `configs/mitm-mqtt.py` (MQTT packet decoding inside
  mitmproxy), `scripts/api/1-convert-mitmproxy-flows-export.py` and `check-captured-apis.py`
  (`scripts/README.md:24-26`: transcripts "including complete decoded MQTT streams even on TLS port
  443", and a diff of captured calls against served routes), response-shape fixtures
  `tests/web/response_shapes.json`.
* VERIFIED — proxy modes: `BUMPER_PROXY_MQTT` / `BUMPER_PROXY_WEB`
  (`docs/configuration/environment.md:105-111`, `bumper/mqtt/proxy.py:25-98`,
  `bumper/mqtt/server.py:317-326,408-441`). Tests for it are mock-based (`tests/mqtt/test_proxy.py`).

### 2.3 edenhaus/bumper (archived 2025-09-09)

* VERIFIED — same style as upstream: `tests/test_mqttserver.py:146-272` sends through the
  helperbot and publishes the answer by hand; includes the `getStats` JSON sample.
* VERIFIED — it is where the proxy mode originated (`bumper/mqtt/proxy.py`,
  `bumper/web/server.py:98-101,315-377`, `bumper/__init__.py:59-60`).

### 2.4 ecovacs-deebot-js / ioBroker

* VERIFIED — unit tests with mocks only. `test/ecovacs.endpointOverride.test.js:1-10` documents
  constructor options "so a local/integration test can point a session at an in-process broker
  (e.g. aedes)", but no such integration test or fake robot is in the repository.

### 2.5 A ready-made fake Ecovacs robot

* VERIFIED for the local clones: none (`grep -ril "simulat|fake.*bot|aedes|emulat"` over all
  clones finds only the items above).
* UNVERIFIED for the wider web: two web searches ("ecovacs robot simulator mqtt", "fake deebot
  bumper test bot") returned no simulator project. That is absence of evidence only.

## 3. Payload corpus

File: `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/findings/I_payload_corpus.json`
(107 entries: 38 requests, 51 responses, 18 events; built by `WORK/feas/scripts/build_corpus.py`,
which parses the source files with `ast` and never executes them).

Each entry: `command`, `direction`, `topic_template`, `payload`, `source` (file:line),
`provenance`, `payload_bytes`, optional `note`.

| provenance | count | meaning |
|---|---|---|
| `observed` | 26 | bytes the fake robot received from Bumper's helperbot when deebot-client 18.7.0 issued the command, plus two REST answers |
| `verbatim` | 4 | literal copied unchanged from the cited source |
| `assembled` | 44 | `body.data` from a deebot-client test; common envelope from the helper that test uses (`tests/helpers/__init__.py:37-44`) |
| `reconstructed` | 10 | values from a recorded map event sequence, wire field names from the client's parser |
| `library-generated` | 12 | built by deebot-client's own command class |
| `synthetic` | 11 | constructed by me; **not protocol evidence** |

Honest limits of the corpus:

* **VERIFIED — no clone contains a payload captured from a T9+.** The deebot-client fixtures are
  mostly minimal test values; the realistic ones come from other models (OZMO 950 map session,
  `fwVer 1.6.4` `getStats`, a newer model's `onStats`).
* **VERIFIED — no source for these**, so their entries are `synthetic` and marked UNVERIFIED:
  `onEvt`, `onFwBuryPoint-*` (only a parser exists:
  `SRC/ecovacs-deebot-js/library/ecovacsMessageDispatcher.js:1083-1113`), `onCleanInfo_V2` (the
  string occurs in no clone), `getTotalStats` values, `getSleep`/`getSched_V2` answers (requests
  only, from `SRC/ecovacs-deebot-js/library/commands/info.js:171-174,685-691`), `onChargeState`,
  `onWaterInfo`, `onSpeed`, `onError` (bodies copied from the matching `get…` fixture; deebot-client
  handles `onX` with the `getX` parser, `deebot_client/messages/json/__init__.py:60-75`).
* **VERIFIED — spelling:** deebot-client's command is `getMultiMapState`
  (`deebot_client/commands/json/multimap_state.py:13`), not `getMultimapState`.
* **VERIFIED — V1 vs V2:** deebot-client's lhbd50 definition uses `clean`, `getCleanInfo`,
  `getMapSet` and has no station capability (`deebot_client/hardware/lhbd50.py:111-112,170,189`);
  ecovacs-deebot-js marks the T9 type `V2: true` and appends `_V2` when a V2 command exists
  (`library/modelTypes.js:73-78`, `library/ecovacsDevice.js:323-329`). A fixture set must carry
  both families; which one a real T9+ answers is a hardware question (section 5).
* Sizes: the largest realistic single message is the `getLifeSpan` superset / major map (~1 kB);
  recorded minor-map pieces are 100–652 base64 bytes, 3560 bytes for all 15
  (`tests/data/map/test_1.py`). Map retrieval is many small messages, not one large one.

## 4. Hardware-free acceptance test

### 4.1 Dependency facts

| fact | status | evidence |
|---|---|---|
| deebot-client HEAD requires Python ≥ 3.14.0, has a Rust extension (maturin) | VERIFIED | `SRC/deebot-client/pyproject.toml:1-3,27` |
| PyPI latest is 18.7.0 (2026-10-16), `requires_python >=3.14.0`, wheels only `cp314` (manylinux/musllinux x86_64+aarch64, macOS, win) plus sdist | VERIFIED | `https://pypi.org/pypi/deebot-client/json`, saved as `WORK/pypi_deebot.json` |
| Per Python: 3.12 → ≤ 11.0.0 (2025-01-20); 3.13 → ≤ 17.1.0 (2026-01-27, `cp313`+`cp314` wheels); 3.14 → 18.x; 3.15 → no wheel in any release | VERIFIED | same JSON |
| On 3.15 it would have to build from sdist with a Rust toolchain | INFERRED (not attempted) | no `cp315`/abi3 wheel |
| Runtime deps: `aiohttp>=3.13.3,<4`, `aiomqtt>=2.5,<3`, `cachetools`, `defusedxml`, `orjson` | VERIFIED | PyPI metadata |
| Co-installs with this repo's runtime deps and `paho-mqtt` in one Python 3.14 venv without conflict (resolved: aiohttp 3.14.5, amqtt 0.12.2, aiomqtt 2.5.1, paho-mqtt 2.2.0) | VERIFIED | install log, 4.3 |
| Whether adding it to `uv.lock` resolves for all four matrix Pythons | UNVERIFIED | needs a `requires-python`/marker restricted group |

Consequence (INFERRED): the test cannot be an unconditional member of the `dev` group, because
`uv sync --frozen` runs on 3.12–3.15 (`REPO/.github/workflows/ci.yml:44-52`). It needs its own
dependency group restricted to `python_version == "3.14"` (or a separate job), and it must not be
the only proof — see the two-layer design below.

### 4.2 Design (no implementation in the repo)

Two layers, so that the protocol proof runs on every matrix Python and the third-party client is
an additional, version-pinned check.

**Layer A — scripted client, all Pythons, golden files (fits the harness as it is).**

* New simulated robot in `harnesslib` beside `FakeBot`: client id `{did}@lhbd50/{res}`, username =
  serial, subscribes `iot/p2p/+/+/+/+/{did}/lhbd50/{res}/q/+/j`, answers on
  `iot/p2p/{cmd}/{did}/lhbd50/{res}/{sender did}/{sender class}/{sender res}/p/{reqid}/j` (mirror
  segments 3–5 of the request; equal to `helperbot/bumper/helperbot` today), publishes
  `iot/atr/{evt}/{did}/lhbd50/{res}/j`. Answers come from a fixture table keyed by command
  (seeded from the corpus), with a small state machine: idle/cleaning/returning/docked, battery,
  auto-empty setting, one map (major CRC list + pieces). Unknown commands are not answered.
* Driver: the existing stdlib HTTP client replays what a JSON client sends — the observed request
  bodies are in the corpus (`provenance: observed`).
* New module `tests/harness/test_mqtt_json_bot.py`, one golden per scenario under
  `golden/mqtt/` … but note the rule in `REPO/tests/harness/README.md:54-63`: goldens are recorded
  only from the **legacy** code. So each scenario is recorded once with
  `BUMPER_HARNESS_PROFILE=legacy`; where the legacy behaviour is a defect that T9+ support fixes
  (`lg/log.do`, offline errno), the fix goes into `golden_changes/` with a new `C-0xx` entry in
  `docs/modernisation/CHANGES.md`, exactly like the existing changes. The legacy CI job then keeps
  proving the baseline. Existing normalisation already covers the request id
  (`bots.py:14-20`, `normalise.py:95,131`); new volatile fields to normalise: header `ts`.
* Scenarios and assertions:
  1. **Discovery** — after the robot connects, `GetDeviceList` lists `class: lhbd50`,
     `company: eco-ng`, `mqtt_connection: true`; `GetGlobalDeviceList` adds `deviceName:
     "DEEBOT T9+"`, `UILogicId: "T9_PRO_G"`, `model: "DEEBOT_OZMO_T9PLUS"`; `getProductIotMap`
     contains `lhbd50`. Same for `um2ywg` once it is added (expected to fail today per the
     coordinator's note).
  2. **State** — `getBattery`, `getChargeState`, `getCleanInfo` and `getCleanInfo_V2` relayed
     unchanged: assert the exact topic the robot received and that `resp` equals the robot's JSON.
  3. **Clean start/stop** — `clean {"act":"start","type":"auto"}` then `getCleanInfo` shows
     cleaning, robot emits `onCleanInfo` + `onStats`; `clean stop`, `charge`; a watcher client
     subscribed to `iot/atr/+/{did}/lhbd50/{res}/j` receives each event byte-identical.
  4. **Map of N kB** — `getCachedMapInfo` → `getMajorMap` → 15× `getMinorMap` → `getMapTrace` →
     `getMapSet`/`getMapSubSet`; assert count, order-independence and total bytes; plus one
     64 kB and one 1 MiB response to pin the size ceiling.
  5. **Auto-empty** — `getAutoEmpty`, `setAutoEmpty {"enable":0}`, `getAutoEmpty` again, robot
     emits `onAutoEmpty`.
  6. **Concurrency** — 20 commands in flight; every response carries the request id of its own
     request.
  7. **Failure shapes** — robot silent (timeout shape and duration), robot disconnected (offline
     shape and duration), `lg/log.do GetCleanLogs` for a JSON robot (answer and duration).
  8. **Reconnect** — robot disconnects and reconnects with the same client id; next command works;
     device list flag follows.
  9. **443/SNI** — only in the container job: run the same scenarios through
     `example/docker-compose` (nginx `stream` with `ssl_preread`), robot connecting to 443 with
     and without SNI (`nginx.conf:11-18`). This is the one item that needs Docker.

**Layer B — real deebot-client, Python 3.14 only, assertions instead of goldens.**

* Same simulated robot. `deebot-client` configured with
  `create_rest_config(session, device_id=…, alpha_2_country="US", override_rest_url="https://127.0.0.1:{https}")`
  and `create_mqtt_config(…, override_mqtt_url="mqtts://127.0.0.1:{mqtt}", ssl_context=ctx)`
  (`deebot_client/authentication.py:71-97`, `mqtt_client.py:62-103`), the aiohttp session using a
  context that trusts `tests/test_certs/ca.crt` (SAN contains `127.0.0.1`; VERIFIED with
  `openssl x509`; note the test certificate expires 2029-06-06).
* Asserts: `Authenticator.authenticate()` returns credentials; `ApiClient.get_devices().mqtt`
  contains the robot with `static.data_type == "j"`, a map capability, fan-speed types
  quiet/normal/max/max+, water types low…ultrahigh; after `Device.initialize()` the client reports
  `AvailabilityEvent`, `BatteryEvent`, `StateEvent`, `fw_version`, `mac`; `Clean(START)` →
  `StateEvent(CLEANING)`, `Clean(STOP)`/`Charge()`; subscribing `MapChangedEvent` leads to
  `device.map.get_svg_map()` returning an SVG after exactly the non-empty pieces were requested;
  `CustomCommand("getAutoEmpty")`/`("setAutoEmpty", {...})` round-trip; robot-published
  `onBattery`/`onCleanInfo`/`onError`/`onStats`/`onPos`/`onMinorMap` arrive as typed events; no
  `ERROR` line and no traceback in Bumper's log.
* Why not goldens here: the client's request order and timing are its own business and change
  between releases; pin the version (`deebot-client==18.7.0`) and assert outcomes.
* CI: a separate job (or a matrix `include` for 3.14) that installs the extra group and runs
  `pytest tests/client_e2e`; keep it out of `addopts`/`testpaths` like the harness
  (`REPO/pyproject.toml:55-58`). INFERRED: it should be allowed to lag behind new deebot-client
  releases rather than float.

### 4.3 Feasibility run (done, in the scratchpad)

Everything below is VERIFIED output of this session. Scripts: `WORK/feas/scripts/`
(`run_bumper.sh`, `e2e_probe.py`, `e2e_probe2.py`, `srcast.py`); outputs: `WORK/feas/out/`
(`probe1.json`, `probe2.json`, `probe2.svg`, `bumper.log`).

Commands:

```bash
W=…/scratchpad/agentI/feas
UV_PYTHON_INSTALL_DIR=$W/pythons uv venv -p 3.14 $W/venv314          # CPython 3.14.6
(cd /home/user/bumper && tar --exclude=.git --exclude=.venv --exclude=logs --exclude=data -cf - .) | tar -xf - -C $W/bumper-copy
uv pip install -p $W/venv314/bin/python "deebot-client==18.7.0" "aiohttp>=3.10,<4" "aiohttp-jinja2>=1.6,<2" \
   "jinja2>=3.1,<4" "amqtt>=0.12,<0.13" "tinydb>=4.8,<5" "libpass>=1.9,<2" "paho-mqtt>=2.1,<3"   # 44 packages, no conflict
# server: the copy's own harness launcher, test certs, debug logging, unprivileged ports
env -i … BUMPER_CA/CERT/KEY=$W/bumper-copy/tests/test_certs/… BUMPER_DATA=$W/data BUMPER_DEBUG=true \
   BUMPER_PORT_HTTPS=18443 BUMPER_PORT_HTTP=18007 BUMPER_PORT_MQTT=18883 BUMPER_PORT_XMPP=15223 \
   $W/venv314/bin/python $W/bumper-copy/tests/harness/launch_bumper.py
$W/venv314/bin/python e2e_probe.py  18443 18883 $W/bumper-copy/tests/test_certs/ca.crt $SRC/deebot-client/tests $W/out/probe1.json
$W/venv314/bin/python e2e_probe2.py 18443 18883 $W/bumper-copy/tests/test_certs/ca.crt $SRC/deebot-client/tests $W/out/probe2.json
```

Fake robot: paho client `E0000T9PLUS000000001@lhbd50/Gy2C`, username `E0T9PLUSSN0000001`,
subscription `iot/p2p/+/+/+/+/E0000T9PLUS000000001/lhbd50/Gy2C/q/+/j`, answers from the corpus
bodies and from the recorded map session.

Results (`probe1.json`):

| step | result |
|---|---|
| versions | python 3.14.6, deebot-client 18.7.0, aiohttp 3.14.5, aiomqtt 2.5.1, paho 2.2.0, amqtt 0.12.2 |
| fake robot connect | CONNACK `Success`; log `Bumper Authentication Success - Bot - SN: E0T9PLUSSN0000001 - DID: E0000T9PLUS000000001 - Class: lhbd50` |
| `authenticate()` | ok — `user_id fuid_tmpuser`, token `us_…`, validity ≈ 600 s |
| `get_devices()` | ok — 1 MQTT device: `class lhbd50`, `company eco-ng`, `deviceName "DEEBOT T9+"`, `UILogicId T9_PRO_G`, `model DEEBOT_OZMO_T9PLUS`, `mqtt_connection true`; none unsupported |
| `get_product_iot_map()` | ok — 85 entries, `lhbd50` → "DEEBOT T9+" |
| capabilities | data type `j`, map yes, station **no**, fan speeds `1000,0,1,2`, water `1,2,3,4` |
| MQTT client connect | ok (`verify_config`), client id `fuid_tmpuser@ecouser/<device id>` |
| after `Device.initialize()` (4 s) | events: Availability, Battery, CachedMapInfo, Error, FanSpeed, LifeSpan, MajorMap, MapTrace, NetworkInfo, Positions, Rooms, State, Stats, TotalStats; `fw_version 1.8.2`, `mac` set; robot had received 47 commands |
| 24 single commands (`getBattery` … `setAutoEmpty`) | all `ret: ok`, ≈ 0.1 s each (plus my 0.3 s settle); `getMapTrace` paged 24 times |
| `GetCleanLogs` (`lg/log.do`) | **fail after 10.4 s**; server log: `KeyError: 'resp'` at `bumper_confserver_portal_lg.py:70` |
| unknown command, robot silent | fail after 10.4 s: `{'errno': 500, 'ret': 'fail', 'debug': 'wait for response timed out'}` |
| response size ladder 1 kB / 16 kB / 64 kB / 256 kB / 1 MiB | all `ret: ok`, 0.41 s each (REST body up to 1 048 778 bytes) |
| 20 concurrent `getBattery` | 20/20 ok, 0.26 s without the client's semaphore, 0.74 s with it |
| robot-published `onBattery`, `onChargeState`, `onCleanInfo`, `onError`, `onStats`, `onPos`, `onMinorMap`, `onMajorMap` | all arrived as typed events; an `onFwBuryPoint-bd_sysinfo` topic did no harm |
| QoS 1 publish from the robot | acknowledged (`rc 0`) |
| Bumper log | 12 164 lines / 15.8 MB at DEBUG for this run; exactly one `ERROR` (the `lg` one) |

Results (`probe2.json`):

| step | result |
|---|---|
| map retrieval through `device.map` | 1.5 s; 15 `getMinorMap` requests for pieces 26–28, 34–36, 42–44, 50–52, 58–60; SVG of 13 719 bytes (`probe2.svg`); 40 requests in total |
| raw `POST /api/iot/devmanager.do` `getBattery` | `200 application/json; charset=utf-8` `{"id":"ajfs","ret":"ok","resp":{"body":{"code":0,"msg":"ok","data":{"value":87,"isLow":0}},"header":{…}}}` |
| device list while connected / after clean disconnect / after reconnect | `mqtt_connection` true / false / true |
| command while robot offline | raw REST: `200` after **10.0 s**, `{"errno":500,"ret":"fail","debug":"wait for response timed out"}`; deebot-client: 10.4 s, logs "No response received…", emits no event |
| command after reconnect | ok in 0.1 s |
| second connection with the same client id | **inconclusive** — paho auto-reconnects both clients, so the result does not show which session the broker keeps |

What the run does **not** show: TLS/cipher behaviour of a robot (both ends were OpenSSL 3 /
TLS 1.3 here), port 443/SNI, the Ecovacs Home app, V2 commands answered by real firmware,
ungraceful disconnects, long-running stability.

## 5. Real-hardware verification and capture plan (for a T9+ owner)

Nothing in this section was executed. Steps are derived from the cited files; expectations about
the robot are INFERRED or UNVERIFIED unless marked.

### 5.1 Before touching Bumper: record the baseline against the real cloud

1. Note app version, robot firmware (app → robot settings), region/country of the account.
2. Capture DNS and connection metadata of the robot on the normal network (router or a mirror
   port; no decryption needed):
   `tcpdump -i <if> -w t9-cloud.pcap host <robot-ip>` and, for names only,
   `tcpdump -i <if> -n port 53 and host <robot-ip>`.
   Record: every hostname queried, destination ports (expect MQTT on 443 per the coordinator's
   note; `mq*.ecouser.net`, `jmq-ngiot-*`, `lb*`, `portal*` are the families listed in
   `REPO/docs/DNS_Setup.md:51-80`), TLS version and SNI of each ClientHello
   (`tshark -r t9-cloud.pcap -Y tls.handshake.type==1 -T fields -e ip.dst -e tcp.dstport -e tls.handshake.extensions_server_name -e tls.handshake.version`),
   reconnect interval, whether the robot uses NTP/other services.
3. App ↔ cloud (to learn endpoints Bumper does not serve): mitmproxy with a CA the phone trusts.
   `REPO/docs/Sniffing.md:12-86` describes a transparent access-point setup (2019, flagged as
   untested at line 1). The maintained recipe is MVladislav's:
   `SRC/bumper-mvladislav/docs/internals/sniffing.md` (Android emulator API ≤ 28 with a system CA,
   SOCKS5 → mitmweb, `docker-compose-mitm.yaml`), with `configs/mitm-mqtt.py` to decode MQTT and
   `scripts/api/1-convert-mitmproxy-flows-export.py` + `check-captured-apis.py` to list calls that
   have no route. Current app versions pin certificates (same doc, lines 109-114;
   `docs/internals/certificate-unpinning-app.md`) — UNVERIFIED which app version still works
   unpatched with a T9+.
   Record per flow: host, path, query, request/response body, and for MQTT: client id, username
   shape, subscribed filters, first 20 publishes in each direction.
4. Robot ↔ cloud content cannot be read this way unless the robot accepts a foreign certificate.
   Two ways the forks offer:
   * **MQTT proxy mode** (`BUMPER_PROXY_MQTT=true` in MVladislav/edenhaus): the robot connects to
     the fork's broker, which opens a second connection to the real cloud with the robot's own
     credentials and logs both directions (`SRC/bumper-mvladislav/bumper/mqtt/server.py:317-326,408-441`,
     `proxy.py:54-85`). This yields real T9+ `p2p`/`atr` payloads and the real answer set.
     It requires the robot to accept Bumper's certificate (next point) and sends the robot's
     credentials to the cloud as usual. `BUMPER_PROXY_WEB` does the same for HTTP
     (`SRC/bumper-edenhaus/bumper/web/server.py:315-377`).
   * This repo has no proxy mode (VERIFIED: no `proxy` in `REPO/bumper/*.py`).
5. Whether a T9+ validates the server certificate is the first thing to establish. UNVERIFIED for
   this model here; MVladislav documents replacing certificates over UART only for a T10 PLUS
   (`docs/internals/certificate-unpinning-bot.md:9-11`). See findings F for the trust analysis.

### 5.2 Point the robot at Bumper

1. DNS: override the three zones on the LAN resolver (`REPO/docs/DNS_Setup.md:11-15`):
   `address=/ecouser.net/<bumper-ip>`, `address=/ecovacs.com/<bumper-ip>`,
   `address=/ecovacs.net/<bumper-ip>`; MVladislav additionally lists `ecouser.com`
   (`docs/getting_started/dns.md:17-22,40-43`). Check with `nslookup portal.ecouser.net`
   (`DNS_Setup.md:28`). Keep the robot's IP from reaching the internet directly (firewall rule),
   otherwise hard-coded resolvers bypass the override — INFERRED.
2. Run Bumper so that **443 reaches both HTTPS and MQTT**: the compose example routes by SNI
   (`REPO/example/docker-compose/nginx/nginx.conf:11-18`: SNI containing `mq` → 8883, other
   `eco*` names → 443, no SNI → 8883). Add `ssl_preread` logging there to see what the robot
   sends (`log_format` with `$ssl_preread_server_name $ssl_preread_protocol`) — INFERRED useful.
3. Debug logging: `BUMPER_DEBUG=true` (or `--debug`, `REPO/bumper/__init__.py:59,405-410`) and
   `LOG_TO_STDOUT=true`. Expect ~15 MB of log per few minutes at DEBUG (VERIFIED in the probe).
4. Restart the robot (dock off/on or power switch) so it re-resolves.

### 5.3 What to look for in Bumper's log (formats VERIFIED in the probe run)

| question | log line | source |
|---|---|---|
| policy in force | `TLS policy: minimum TLSv1 (OpenSSL security level 0; …)` at start | `bumper/__init__.py:244` |
| did the robot complete TLS, with what | `TLS MQTT connection from <ip>:<port>: TLSv1.2 <cipher>` (also `TLS HTTPS …`) | `bumper/tls.py:87-97` |
| MQTT CONNECT accepted, which class | `Bumper Authentication Success - Bot - SN: <username> - DID: <did> - Class: <class>` | `bumper/mqttserver.py:402` |
| what it subscribed / published | amqtt DEBUG packet lines (`SubscribePacket`, `PublishPacket … topic=iot/…`) | amqtt `PacketLoggerPlugin` |
| command relayed | `Send Command - Topic: iot/p2p/<cmd>/helperbot/bumper/helperbot/<did>/<class>/<res>/q/<id>/j - Message: …` | `mqttserver.py:509-515` |
| robot answered | `Received Response - Topic: iot/p2p/<cmd>/<did>/<class>/<res>/helperbot/bumper/helperbot/p/<id>/j - Message: …` | `mqttserver.py:495-501` |
| unsolicited events | `Received Broadcast - Topic: iot/atr/<evt>/… - Message: …`; errors go to the `boterror` logger as `Received Error - …` | `mqttserver.py:516-529` |
| HTTP calls of app/robot | one JSON line per request with route name, headers, body and response | `bumper/confserver.py:228-267` |
| endpoints Bumper lacks | `Request path <path> not found` | `bumper/confserver.py:271-272` |

No `TLS … connection from <robot-ip>` line at all means the TCP connection or the handshake
failed before completion: check nginx's stream log and a capture
(`tcpdump -i <if> -w t9-bumper.pcap host <robot-ip> and \( port 443 or port 8883 or port 8007 or port 5223 or port 53 \)`),
look for a TLS alert from the robot right after ServerHello/Certificate (`bad_certificate`,
`unknown_ca`) — that is the signature of certificate validation — versus an alert from the server
(`protocol_version`, `handshake_failure`) — that is a TLS policy mismatch.

### 5.4 Exercise and record

Record once, in this order, keeping the raw Bumper log and the pcap:

1. Robot boot → first hostnames, ports, SNI, TLS version/cipher, MQTT client id
   (`<did>@<class>/<res>`), username/password shape (do not publish them), keepalive, subscribed
   topic filters, QoS, clean-session flag, will message, the first 20 `atr` messages.
2. HTTP requests made by the robot itself (if any) and their answers.
3. With deebot-client (Home Assistant "self-hosted" mode, REST `http://<host>:8007`, MQTT
   `mqtts://<host>:8883`, MQTT certificate verification off — coordinator's note) or with the
   probe script: device list, then every command of the corpus once. Save request topic, request
   payload, response payload, latency. Both families: `clean`/`getCleanInfo`/`getMapSet` **and**
   `clean_V2`/`getCleanInfo_V2`/`getMapSet_V2`/`getMapInfo_V2`, plus `getAutoEmpty`,
   `setAutoEmpty`, `getSleep`, `getSched_V2`, `getOta`, `getBreakPoint`.
4. A full cleaning job started from the client, including docking and the auto-empty cycle: all
   `atr` names seen (`onCleanInfo*`, `onStats`, `reportStats`, `onPos`, `onMapTrace`,
   `onMinorMap`, `onMajorMap`, `onEvt`, `onFwBuryPoint-*`, `onAutoEmpty`, `onError`), the
   largest payload, the message rate.
5. Physical button start/stop and lifting the robot (error events).
6. Robot power-cycle and Wi-Fi loss while Bumper stays up; Bumper restart while the robot stays
   up: time to reconnect, whether `mqtt_connection` in the device list follows.
7. The Ecovacs Home app against Bumper (login, robot visible, map, start/stop, station
   settings) — the list of `not found` paths is the work list.
8. 24 h soak: reconnect count, memory of the Bumper process, any `ERROR`/traceback.

Deliverable of the capture: a redacted (serial, DID, MAC, SSID, tokens, map data if private)
JSON in the corpus format with `provenance: "captured T9+ fw <ver>"`, replacing every
`synthetic`/`assembled` entry.

### 5.5 Pass / fail checklist

| # | criterion | pass | failure signature |
|---|---|---|---|
| 1 | robot resolves Ecovacs names to Bumper | DNS answers show Bumper's IP | queries to another resolver / DoT |
| 2 | TLS to the MQTT endpoint completes | `TLS MQTT connection from <robot>` logged | no line; TLS alert in pcap |
| 3 | MQTT CONNECT accepted | `Authentication Success - Bot … Class: lhbd50` (or `um2ywg`) | CONNACK ≠ 0, reconnect loop every few seconds |
| 4 | robot subscribes to its `p2p` filter | SUBSCRIBE seen, SUBACK granted | disconnect right after CONNACK |
| 5 | robot listed with product data | `GetGlobalDeviceList` has `deviceName` | missing entry (unknown class), client logs "Device class … not recognized" |
| 6 | every corpus command answered | `ret: ok` within 1 s | 10 s + `errno 500` |
| 7 | events delivered to the client | Battery/State/Stats/Position events without polling | only polled values |
| 8 | map complete | SVG rendered, all non-empty pieces fetched | missing pieces, CRC mismatch loops |
| 9 | clean start → dock → auto-empty | state sequence cleaning → returning → docked; station event seen | state stuck, robot voice reports network error |
| 10 | clean logs | `lg/log.do` answers < 1 s without error | 10 s delay, `KeyError: 'resp'` |
| 11 | reconnect | commands work again < 60 s after robot or Bumper restart | stale `mqtt_connection`, duplicate sessions |
| 12 | no server errors | no `ERROR`/traceback in 24 h | any |
| 13 | TLS floor | note the negotiated version; if ≥ TLS 1.2, `BUMPER_TLS_MIN_VERSION=TLSv1_2` can be recommended for this model (`REPO/docs/modernisation/CHANGES.md:417-425`) | — |
| 14 | app (optional) | login, robot card, map, start/stop | list of `not found` paths |

## 6. Open points

* UNVERIFIED: whether deebot-client can be locked for the 3.12–3.15 matrix behind a marker
  without disturbing `uv sync --frozen`.
* UNVERIFIED: behaviour with two sessions of the same robot client id (my check was inconclusive).
* UNVERIFIED: every statement about what real T9+ firmware sends; the corpus contains no T9+
  capture.
* Not attempted: 443/SNI path (needs nginx/Docker), ungraceful disconnects, Python 3.15 build of
  deebot-client.
