# D — deebot-client protocol and server contract for the DEEBOT T9+ (`lhbd50`)

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Research agent D. Research only; nothing under `/home/user/bumper` was modified.

## 0. Sources, abbreviations, confidence labels

| Abbrev. | What | Where / revision |
|---|---|---|
| **DC** | deebot-client (DeebotUniverse/client.py) | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/deebot-client`, HEAD `00e7b11afa1429135cef679531d242320bd87d10` (2026-11-08, "Update dependency cachetools to v8 (#2002)"). Shallow clone, depth 1, so no file history is available. |
| **HA** | Home Assistant core, `homeassistant/components/ecovacs`, branch `dev` | fetched 2026-11-14 from `raw.githubusercontent.com/home-assistant/core/dev/...`; copies in `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/ha-ecovacs-D/`. Its `manifest.json` pins `deebot-client==18.7.0` and `py-sucks==0.9.11`. |
| **HA-old** | HA tags `2024.2.0` and `2025.1.0`, `config_flow.py` only | same folder, `cf_2024.2.0.py`, `cf_2025.1.0.py` |
| **HA-doc** | `home-assistant.io` `source/_integrations/ecovacs.markdown`, branch `current` | same folder, `ecovacs.markdown` |
| **B** | Bumper working tree | `/home/user/bumper`, HEAD `f3115b92945caf79e170f971c014e176f91ba626` |

Labels used on every claim:

- **VERIFIED** — read directly in the cited file and line, or reproduced by a script of mine (noted where so).
- **INFERRED** — follows from verified code by reasoning, but was not executed end to end.
- **UNVERIFIED** — not established from these sources (robot firmware behaviour, memory, cross-version mapping).

Nothing from the deebot-client clone was executed. Decoding checks were done with my own stdlib-only scripts in `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/work-D/` (`dec.py`, `stats.py`, `names.py`).

Caveat on versions: DC `pyproject.toml` carries `version = "0.0.0"` (set at release time), so whether HEAD equals the `18.7.0` that HA pins is **UNVERIFIED**. Everything below describes HEAD.

---

## 1. Headline findings

1. **deebot-client has no T9+-specific definition.** `DC/deebot_client/hardware/lhbd50.py` is byte-identical to `ucn2xe.py` (T9) and to 38 other class files; its docstring still reads `"""DEEBOT OZMO T8 AIVI Capabilities."""` (lhbd50.py:1). **VERIFIED** (md5 `182bf3798b8bcdbd53d48f3f82ebe76a` for all 40 files).
2. **No auto-empty station and no air freshener in the `lhbd50` capability set.** `station=` is not passed, so `Capabilities.station` is `None` (capabilities.py:283); life-span types are only brush, filter, side brush, unit care (lhbd50.py:139-158). `getAutoEmpty`/`setAutoEmpty`/`stationAction`/`getStationState` exist in the library but are wired only into other classes (97 hardware files). `LifeSpan.AIR_FRESHENER = "dModule"` exists in the enum (events/__init__.py:137) but **no** hardware file references it. **VERIFIED**.
3. **`lhbd50` uses the V1 command names**: `clean` and `getCleanInfo`, `getMapSet` + `getMapSubSet`, `getMajorMap` + `getMinorMap`. It does not use `clean_V2`, `getCleanInfo_V2`, `getMapSet_V2` or `getMapInfo_V2`. Incoming `*_V2` ATR names are still accepted because the suffix is stripped on lookup (messages/__init__.py:43). **VERIFIED**.
4. **The server contract is command-agnostic.** Every robot command is one REST call `POST {rest}/api/iot/devmanager.do` carrying `cmdName` + opaque `payload`; the server must relay it to the robot and return `{"ret":"ok","resp":<robot JSON>}`. Bumper's helperbot relay already does this generically, so T9+ commands need no per-command server code. **VERIFIED** (command.py:144-173; B `mqttserver.py:177-208`).
5. **Today's Bumper satisfies login, device discovery, command relay and MQTT for a T9+**; `lhbd50` is already in Bumper's product map (B `models.py:1471-1489`). The concrete gaps are: clean logs (`/api/lg/log.do` sends an XML command to a JSON robot and always fails after 10 s), offline signalling (`errno 500` after 10 s instead of `4200`), HTTP 500 for unknown `did`, empty `nick`, token lifetime not announced, and an unhandled `{}` body on failed `loginByItToken`. Details in §8.
6. **HA self-hosted mode**: REST `http://HOST:8007`, MQTT `mqtts://HOST:8883`, "Verify MQTT SSL certificate" off (HA-doc lines 139-143). REST TLS verification cannot be disabled, so plain HTTP on 8007 is the working choice with Bumper's private CA. In HA `dev` the mode selector is always shown; in 2024.2.0 and 2025.1.0 it required the user's "advanced mode". Details in §9.

---

## 2. Capability set for `lhbd50`

`get_device_info()` returns `StaticDeviceInfo(DataType.JSON, Capabilities(device_type=DeviceType.VACUUM, ...))` (lhbd50.py:100-105). All rows **VERIFIED** against lhbd50.py at the cited lines.

| Capability (attribute path) | lhbd50.py | Event type | Refresh ("get") commands → wire name | Set / execute command → wire name | Options |
|---|---|---|---|---|---|
| `availability` | 106-108 | `AvailabilityEvent` | `GetBattery(is_available_check=True)` → `getBattery` | — | polled every 60 s when idle (device.py:41, 162-182) |
| `battery` | 109 | `BatteryEvent` | `GetBattery` → `getBattery` | — | |
| `charge` | 110 | (emits `StateEvent`) | — | `Charge` → `charge` | |
| `clean.action.command` | 112 | — | — | `Clean` → `clean` | actions `start`, `pause`, `resume`, `stop` (models.py:67-74) |
| `clean.action.area` | 112 | — | — | `CleanArea` → `clean` | modes `spotArea`, `customArea` (models.py:77-84) |
| `clean.continuous` | 113-117 | `ContinuousCleaningEvent` | `GetContinuousCleaning` → `getBreakPoint` | `SetContinuousCleaning` → `setBreakPoint` | bool |
| `clean.count` | 118 | `CleanCountEvent` | `GetCleanCount` → `getCleanCount` | `SetCleanCount` → `setCleanCount` | int |
| `clean.log` | 119 | `CleanLogEvent` | `GetCleanLogs` → **REST `lg/log.do`**, not a robot command | — | |
| `clean.preference` | 120-122 | `CleanPreferenceEvent` | `GetCleanPreference` → `getCleanPreference` | `SetCleanPreference` → `setCleanPreference` | bool |
| `clean.work_mode` | not set | — | — | — | `None` |
| `custom` | 124-126 | `CustomCommandEvent` | — | `CustomCommand(name, args)` → any wire name | used by HA `vacuum.send_command` |
| `error` | 127 | `ErrorEvent` (+ `StateEvent(ERROR)`) | `GetError` → `getError` | — | |
| `fan_speed` | 128-138 | `FanSpeedEvent` | `GetFanSpeed` → `getSpeed` | `SetFanSpeed` → `setSpeed` | `QUIET`=1000, `NORMAL`=0, `MAX`=1, `MAX_PLUS`=2 (events/fan_speed.py:18-21) |
| `life_span` | 139-158 | `LifeSpanEvent` | `GetLifeSpan([brush, heap, sideBrush, unitCare])` → `getLifeSpan` | `ResetLifeSpan` → `resetLifeSpan` | `BRUSH`="brush", `FILTER`="heap", `SIDE_BRUSH`="sideBrush", `UNIT_CARE`="unitCare" (events/__init__.py:139, 146, 158, 162) |
| `map.cached_info` | 160 | `CachedMapInfoEvent` | `GetCachedMapInfo` → `getCachedMapInfo` | — | |
| `map.changed` | 161 | `MapChangedEvent` | none (synthetic, debounced 1 s; map.py:198-200) | — | |
| `map.major` | 162 | `MajorMapEvent` | `GetMajorMap` → `getMajorMap` | `SetMajorMap` → `setMajorMap` | |
| `map.minor` | 163 | (`MinorMapEvent`) | — | `GetMinorMap(piece_index, map_id)` → `getMinorMap` | |
| `map.multi_state` | 164-166 | `MultimapStateEvent` | `GetMultimapState` → `getMultiMapState` | `SetMultimapState` → `setMultiMapState` | bool |
| `map.position` | 167 | `PositionsEvent` | `GetPos` → `getPos` | — | |
| `map.relocation` | 168 | — | — | `SetRelocationState` → `setRelocationState` | |
| `map.rooms` | 169 | `RoomsEvent` | `GetCachedMapInfo` → `getCachedMapInfo` (chains to `getMapSet`/`getMapSubSet`) | — | |
| `map.set` | 170 | (`MapSetEvent`, `MapSubsetEvent`) | — | `GetMapSet(mid, type)` → `getMapSet` | types `ar`, `vw`, `mw` (events/map.py:80-82) |
| `map.trace` | 171 | `MapTraceEvent` | `GetMapTrace` → `getMapTrace` | — | |
| `map.clear`, `map.info` | not set | — | — | — | `None`: no `clearMap`, no `getMapInfo_V2` |
| `network` | 173 | `NetworkInfoEvent` | `GetNetInfo` → `getNetInfo` | — | |
| `play_sound` | 174 | — | — | `PlaySound` → `playSound` | |
| `settings.advanced_mode` | 176-178 | `AdvancedModeEvent` | `getAdvancedMode` | `setAdvancedMode` | bool |
| `settings.carpet_auto_fan_boost` | 179-183 | `CarpetAutoFanBoostEvent` | `getCarpertPressure` (sic) | `setCarpertPressure` | bool |
| `settings.true_detect` | 184-186 | `TrueDetectEvent` | `getTrueDetect` | `setTrueDetect` | bool |
| `settings.volume` | 187 | `VolumeEvent` | `getVolume` | `setVolume` | int; maximum comes from the robot's `total` |
| other `settings.*` | not set | — | — | — | `None`: `ota`, `efficiency_mode`, `voice_assistant`, `child_lock`, `border_switch`, `border_spin`, `sweep_mode`, `safe_protect`, `moveup_warning`, `cross_map_border_warning`, `cut_direction`, `mop_auto_wash_frequency` (capabilities.py:208-231) |
| `state` | 189 | `StateEvent` | `GetChargeState` → `getChargeState` **and** `GetCleanInfo` → `getCleanInfo` | — | states `IDLE, CLEANING, RETURNING, DOCKED, ERROR, PAUSED` (models.py:55-64) |
| `station` | **not set** | — | — | — | `None` (capabilities.py:283): no auto-empty, no station state, no station action |
| `stats.clean` | 191 | `StatsEvent` | `GetStats` → `getStats` | — | |
| `stats.report` | 192 | `ReportStatsEvent` | none (push only, `reportStats`) | — | |
| `stats.total` | 193 | `TotalStatsEvent` | `GetTotalStats` → `getTotalStats` | — | |
| `water.amount` | 196-206 | `water_info.WaterAmountEvent` | `GetWaterInfo` → `getWaterInfo` | `SetWaterInfo` → `setWaterInfo` | `LOW`=1, `MEDIUM`=2, `HIGH`=3, `ULTRAHIGH`=4 (events/water_info.py:23-26) |
| `water.mop_attached` | 207-209 | `water_info.MopAttachedEvent` | `GetWaterInfo` → `getWaterInfo` | — | bool |

### 2.1 How `lhbd50` differs from other classes

| Compared with | Result | Evidence |
|---|---|---|
| `ucn2xe` (DEEBOT T9) | **identical file** | `diff lhbd50.py ucn2xe.py` empty — **VERIFIED** |
| T8 family: `x5d34r` (OZMO T8 AIVI), `h18jkh`/`b742vd` (OZMO T8), `fqxoiu`/`55aiho` (OZMO T8+), `0bdtzz` (T8 PURE), `wgxm70` (T8), `34vhpm`/`tpnwyu` (T8 AIVI+) | **identical file** | same md5 — **VERIFIED**. Model names come from B `models.py` and `ecovacs-deebot-js/library/models.js` (script `names.py`), not from DC. |
| Other members of the same 40-file group | identical | `36xnxf`, `n6cwdb`, `r5y7re`, `ty84oi` (N8), `r5zxjr` (N7), `snxbvc`/`yu362x` (N8 PRO), `85as7h`/`ifbw08` (N8 PRO+), `ipzjy0` (U2), `um2ywg` (also named "DEEBOT T9+" in deebot.js), `659yh8` (T9 AIVI), `ipohi5` (T9), `jtmf04` (T10), … — **VERIFIED** grouping |
| `8kwdb4` ("DEEBOT OZMO T9 AIVI"), `7bryc5` (N8+) | docstring only | `diff` shows line 1 only — **VERIFIED** |
| `yna5xi` (OZMO 920/950) | `lhbd50` adds `clean.count`, `clean.preference`, `settings.true_detect`, `LifeSpan.UNIT_CARE`; lacks `map.clear` (`clearMap`) and `settings.ota` (`getOta`) | `diff lhbd50.py yna5xi.py` — **VERIFIED** |
| `p95mgv` (T10 PLUS; a class that does have a station) | T10 PLUS adds `station` (`stationAction` type `EMPTY_DUSTBIN`; `getAutoEmpty`/`setAutoEmpty` with frequencies `10`, `15`, `25`, `auto`; `getStationState`), `efficiency_mode`, `ota` (get+set), `voice_assistant`; uses `getMapSet_V2`; has no `clean.log` | `diff lhbd50.py p95mgv.py` — **VERIFIED** |

So in deebot-client **nothing is T9+-specific**. The physical differences of the T9+ (auto-empty station) and of the T9 family (air freshener, wire type `dModule`) are not modelled for `lhbd50`.

Consequences:

- HA creates no `Auto-empty` switch/select, no `Station state` sensor, no "empty dustbin" button and no air-freshener life-span sensor for a T9+ (they are gated on `caps.station` / `life_span.types`; HA `switch.py:117`, `select.py:66`, `sensor.py:194`, `sensor.py:259`). **VERIFIED**.
- Whether T9+ firmware answers `getAutoEmpty` / `setAutoEmpty` / `stationAction` / `getLifeSpan ["dModule"]` is **UNVERIFIED** from deebot-client. A user can probe with HA's `vacuum.send_command` (free-form `CustomCommand`, HA `vacuum.py:407-410`); that goes through the same `devmanager.do` relay.
- If the robot pushes `onAutoEmpty` or `onStationState`, deebot-client still parses them (both are in the global message table, messages/json/__init__.py:36-58) and stores the event, but nothing subscribes for `lhbd50`. **VERIFIED** (lookup is not capability-gated except for map messages, messages/json/__init__.py:118-123).

### 2.2 What HA builds from this capability set (context)

**VERIFIED** from HA `dev` platform files: vacuum entity (state, fan speed, start/pause/stop/return, locate via `playSound`, rooms via `spotArea`, `customArea`, raw `send_command`); image entity (SVG map from major/minor map, trace, positions, subsets); sensors battery, error, stats area/time, total stats, network ip/rssi/ssid, life spans brush/filter/side brush/unit care; switches advanced mode, continuous cleaning, carpet auto-boost, clean preference, true detect; numbers volume and clean count; select water amount and active map; buttons relocate and life-span resets; binary sensor mop attached; event "last job" from `reportStats`.

---

## 3. Message envelope and transport

### 3.1 JSON payload ("payloadType `j`")

Request payload built by every JSON command (commands/json/common.py:43-56) — **VERIFIED**:

```json
{
  "header": {"pri": "1", "ts": 1763100000.123, "tzm": 480, "ver": "0.0.50"},
  "body": {"data": { "...args..." }}
}
```

- `ts` is `time.time()`, a float in seconds (common.py:47). `pri` is the string `"1"`.
- `body` is **omitted entirely** when the command has no args (`len(self._args) == 0`, common.py:53-54). `getBattery`, `getCleanInfo`, `getError`, … are sent with `header` only.
- `body.data` is a **list** for `getLifeSpan` and `getPos`, a dict otherwise.

Robot response / ATR message shape that the handlers walk (message.py:203-221, 249-250, 290-291) — **VERIFIED**; sample from `DC/tests/helpers/__init__.py:34-48`:

```json
{
  "header": {"pri": 1, "tzm": 480, "ts": "1304623069888", "ver": "0.0.1", "fwVer": "1.8.2", "hwVer": "0.1.1"},
  "body": {"code": 0, "msg": "ok", "data": { "..." }}
}
```

- `header.fwVer`, if present and truthy, raises `FirmwareEvent(fwVer)` on **every** message (message.py:215-217); HA writes it to the device registry as `sw_version` (HA `controller.py:185-187`).
- "Execute"/"set" commands succeed only if `body.code == 0` (common.py:74-79). A missing `code` counts as failure (`body.get("code", -1)`).
- "Get" commands read `body.data`. If `body` or `data` is missing, handling falls through to the abstract base (message.py:249-252, 290-293), which returns nothing; the wrapper then logs at `ERROR` level "Handler for message … returned no response" and reports state `ERROR` (message.py:89-96). **INFERRED** from the class chain. `getChargeState` is the exception: it inspects `body.code`/`body.msg` itself.
- The payload may arrive as `bytes`/`str` (MQTT) or as an already-parsed dict (REST `resp`); both are accepted (message.py:203-212).

### 3.2 Sending a command: REST `POST {portal}/api/iot/devmanager.do`

**VERIFIED** from command.py:144-173 and authentication.py:396-447.

URL: `urljoin(portal_url, "api/iot/devmanager.do")`.

Query string:

| Param | Value |
|---|---|
| `mid` | device `class` (`lhbd50`) |
| `did` | device `did` |
| `td` | `q` |
| `u` | portal `user_id` |
| `cv` | `1.67.3` |
| `t` | `a` |
| `av` | `1.3.1` |

Header: `User-Agent: Dalvik/2.1.0 (Linux; U; Android 5.1.1; A5010 Build/LMY48Z)` (const.py:14-16); `Content-Type: application/json` is set by aiohttp's `json=`.

JSON body:

```json
{
  "cmdName": "getBattery",
  "payload": {"header": {"pri": "1", "ts": 1763100000.123, "tzm": 480, "ver": "0.0.50"}},
  "payloadType": "j",
  "td": "q",
  "toId": "<did>",
  "toRes": "<resource>",
  "toType": "lhbd50",
  "auth": {"with": "users", "userid": "<user_id>", "realm": "ecouser.net", "token": "<portal token>", "resource": "<client device_id>"}
}
```

`auth` is appended by `post()` (authentication.py:409-420).

Response the client requires (command.py:231-266) — **VERIFIED**:

| Server response | Client behaviour |
|---|---|
| `{"ret":"ok","resp":{header, body},"id":"ALZf"}` | `data = response.get("resp", response)`, then parsed as in §3.1. `id` is not read. Sample: `DC/tests/helpers/__init__.py:20`. |
| `{"ret":"fail","errno":4200,"error":"endpoint offline",...}` | "Device is offline", `AvailabilityEvent(available=False)`, state `FAILED` (command.py:245-251). Sample: `DC/tests/commands/json/test_common.py:21-26`. |
| `{"ret":"fail","errno":500,"debug":"wait for response timed out"}` | "No response received for command" — `WARNING`, or `INFO` when it is the availability probe; state `FAILED` (command.py:252-263). Sample: test_common.py:20. |
| `ret != "ok"` and any other/missing `errno` | `WARNING 'Command "X" was not successfully.'`, state `ANALYSE` (command.py:265-266) |
| HTTP 502 | retried up to 3 times with 10 s sleeps (authentication.py:56, 462-472) |
| any other HTTP error status | `ApiError`; `Command.execute` catches it, logs a warning with traceback, returns `device_reached=False` (authentication.py:438, 474; command.py:93-100) |
| no answer within 60 s total | `ApiTimeoutError` → warning, `ERROR` (authentication.py:100, 459-461; command.py:111-117) |
| body is JSON `null` or not an object | `AttributeError` in `_handle_response`, caught → `WARNING "Could not parse response for X"`, `ERROR` (command.py:182-191) — **INFERRED** |

Timing and concurrency — **VERIFIED**: HTTP timeout `ClientTimeout(60)` total (authentication.py:100); at most 3 commands in flight per device (`asyncio.Semaphore(3)`, device.py:59); one refresh per event type at a time (event_bus.py:55, 187-192).

`device_reached` is true only when the command targets the robot **and** handling reached `SUCCESS` (command.py:79-100). The availability worker sends `getBattery` only if nothing succeeded or arrived in the last 59 s and marks the device unavailable if it fails (device.py:162-182). Any ATR message marks the device available (device.py:226).

### 3.3 MQTT

**VERIFIED** from mqtt_client.py.

| Item | Value | Lines |
|---|---|---|
| Library | `aiomqtt` (`>=2.5.0,<3.0`) | pyproject.toml:30 |
| Host:port, cloud | `mq-{continent}.ecouser.net:443` (China: `mq.ecouser.net`) | 91-92 |
| Host:port, override | parsed from `override_mqtt_url`; scheme must be `mqtt` (default port 1883) or `mqtts` (default 8883); hostname required | 73-89 |
| TLS, cloud | default context with `check_hostname=False`, `verify_mode=CERT_NONE` — **the cloud MQTT certificate is not verified** | 93-96 |
| TLS, override `mqtts`, no context passed | `ssl.create_default_context()` — **full verification** | 78-81 |
| TLS, override `mqtt` | no TLS | 76-77, 71 |
| TLS, caller passes `ssl_context` | used as is (`None` disables TLS) | 67, 71 |
| Client id | `{user_id}@ecouser/{device_id}` | 180 |
| Username / password | `credentials.user_id` / `credentials.token` (portal token from `loginByItToken`) | 184-185 |
| Other connect options | none set (aiomqtt defaults) | 181-189 |
| Reconnect | on `aiomqtt.MqttError`: log, sleep 5 s, reconnect, resubscribe all | 31, 199-243 |
| On credential change | MQTT task is cancelled and recreated | 137-140, 245-246 |
| Publishing | **never** — the client only subscribes (no `publish` call anywhere in `deebot_client/`) | grep |

Subscriptions per device (mqtt_client.py:37-49), with `device_path = {did}/{class}/{resource}` and data type `j`:

```
iot/atr/+/{did}/lhbd50/{resource}/j
iot/p2p/+/+/+/+/{did}/lhbd50/{resource}/q/+/j
iot/p2p/+/{did}/lhbd50/{resource}/+/+/+/p/+/j
```

Topic grammar (comment at mqtt_client.py:42-46):

```
iot/atr/[command]/[did]/[class]/[resource]/[data_type]
iot/p2p/[command]/[sender did]/[sender class]/[sender resource]/[receiver did]/[receiver class]/[receiver resource]/[q|p]/[request id]/[data_type]
```

**ATR handling** (mqtt_client.py:280-285; device.py:217-245): `topic_split[3]` selects the device, `topic_split[2]` is the message name, payload is handed to `Device._handle_message`, which marks the device available and resolves the name (§5.2).

**p2p overhearing** (mqtt_client.py:287-324) — how the client learns about commands sent by anyone (the app, or itself via REST):

1. Data type = `topic_split[11]`; unsupported → warning.
2. Command class = `COMMANDS_WITH_MQTT_P2P_HANDLING[j][topic_split[2]]`; only subclasses of `CommandMqttP2P` qualify (commands/__init__.py:22-29). The table is global, not per device. Of the commands `lhbd50` uses, these qualify: `setAdvancedMode`, `setCarpertPressure`, `setCleanCount`, `setCleanPreference`, `setBreakPoint`, `setSpeed`, `setMajorMap`, `setMultiMapState`, `setTrueDetect`, `setVolume`, `setWaterInfo`, `resetLifeSpan`. Anything else → debug "does not support p2p handling (yet)".
3. Request (`topic_split[9] == "q"`): `create_from_mqtt(payload)` reads `payload["body"]["data"]` (common.py:85-90) and the command object is cached under the request id `topic_split[10]` in a `TTLCache(maxsize=200, ttl=60)` (mqtt_client.py:132-134).
4. Response (`"p"`): the cached command is popped and `handle_mqtt_p2p` runs. For set commands, `body.code == 0` causes `GetX.handle_set_args(args)`, i.e. the **requested values are published as the new state** (command.py:357-363). For `resetLifeSpan`, success triggers a `getLifeSpan` refresh (life_span.py:81-85). A response without a cached request → debug "came in probably to late".

Important consequence — **VERIFIED**: the REST path of a set command only checks `body.code == 0`; it raises no state event. The state update after `setSpeed`, `setWaterInfo`, `setVolume`, … arrives **only** through the overheard p2p request/response pair, or through an `onXxx` ATR message from the robot. A self-hosted server must therefore route its relayed command and the robot's reply through a broker on which the client's wildcard subscriptions match. Bumper does: its helperbot publishes on `iot/p2p/{cmd}/helperbot/bumper/helperbot/{did}/{class}/{res}/q/{id}/j` (B `mqttserver.py:180-187`), matching the second subscription, and the robot's reply `iot/p2p/{cmd}/{did}/{class}/{res}/helperbot/bumper/helperbot/p/{id}/j` matches the third. That the T9+ replies on exactly that topic is the standard Ecovacs pattern Bumper's `wait_for_resp` relies on (B `mqttserver.py:144-145`); for this firmware it is **UNVERIFIED** here.

---

## 4. Authentication and discovery flow

All **VERIFIED** from authentication.py and api_client.py unless marked.

### 4.1 Hosts

`create_rest_config(session, device_id, alpha_2_country, override_rest_url=None)` (authentication.py:71-97):

| URL role | Cloud value | With `override_rest_url` |
|---|---|---|
| `login_url` | `https://gl-{country}-api.ecovacs.com` (`.cn` for CN) | the override |
| `auth_code_url` | `https://gl-{country}-openapi.ecovacs.com` | the override |
| `portal_url` | `https://portal-{continent}.ecouser.net` (CN: `https://portal.ecouser.net`) | the override |

- `country` is the ISO alpha-2 code with `GB → UK` (util/countries.py:5-10), lower-cased in host names.
- `continent` comes from a table (util/continents.py:24-…); unknown → `ww`. Examples: `AU → ww` (line 37), `DE → eu` (81), `GB → eu` (101), `US → na` (257).
- Example for AU: `https://gl-au-api.ecovacs.com`, `https://gl-au-openapi.ecovacs.com`, `https://portal-ww.ecouser.net`, MQTT `mq-ww.ecouser.net:443`. **INFERRED** from the templates.
- Tests confirm IT → `portal-eu`, `gl-it-api`, `gl-it-openapi`, and that an override replaces all three (`DC/tests/test_authentication.py:229-258`).

No `ngiot`, `api-ngiot`, `api/rapp`, `api/dim`, `api/neng` or `api/ecms` endpoint is used anywhere in deebot-client (grep over `deebot_client/`). The complete endpoint list is the table in §4.7.

### 4.2 Step 1 — password login

`GET {login_url}/v1/private/{country}/{lang}/{deviceId}/{appCode}/{appVersion}/{channel}/{deviceType}/user/login` (path template authentication.py:42; endpoint 238-246; China uses `user/loginCheckMobile`).

Fixed path values (authentication.py:47-53, 119-123): `lang=EN`, `appCode=global_e`, `appVersion=3.14.0`, `channel=google_play`, `deviceType=1`; `country` lower-case; `deviceId` = the client's device id. Example asserted in tests: `/v1/private/us/EN/ABC12345/global_e/3.14.0/google_play/1/user/login` (test_authentication.py:296-298).

Query parameters:

| Param | Value |
|---|---|
| `account` | username as typed |
| `password` | `md5(password)` hex (the caller hashes; HA `controller.py:73`) |
| `requestId` | `md5(str(time.time()))` |
| `authTimespan` | ms epoch |
| `authTimeZone` | `GMT-8` |
| `authSign` | `md5(key + "".join(k + "=" + v for k in sorted(all params + the 7 meta values)) + secret)` (authentication.py:326-341) |
| `authAppkey` | `1520391301804` (secret `6c319b2a5cd3e66e39159c2e28f2fce9`, lines 38-39) |

Response handling (`__do_auth_response`, authentication.py:203-229):

- HTTP status must be 2xx. The body is parsed as JSON whatever `Content-Type` says (line 210-211) and must be an object.
- `code == "0000"` → `data` is returned. For login, `data` must be an object with `accessToken` and `uid` (164-172).
- `code` `"1005"`/`"1010"` → `InvalidAuthenticationError`; `"1012"` → `InvalidVerificationCodeError`; `"1013"` → `DeviceVerificationRequiredError`; anything else → `AuthenticationError("failure code …")` plus an `ERROR` log line (220-229).

Minimum acceptable body (from `test_authentication.py:118`):

```json
{"code": "0000", "data": {"uid": "user-id", "accessToken": "access-token"}}
```

### 4.3 Step 2 — auth code

`GET {auth_code_url}/v1/global/auth/getAuthCode` (authentication.py:43, 343-362).

Query: `uid`, `accessToken`, `bizType=ECOVACS_IOT`, `deviceId`, `authTimespan`, `authSign` (signed over those plus `openId=global`), `authAppkey=1520391491841` (secret `77ef58ce3afbe337da74aa8c5ab963a9`).

Required: `{"code":"0000","data":{"authCode":"…"}}` (test_authentication.py:124).

### 4.4 Step 3 — portal login

`POST {portal_url}/api/users/user.do`, JSON (authentication.py:364-394; asserted verbatim in test_authentication.py:301-311):

```json
{"edition": "ECOGLOBLE", "userId": "user-id", "token": "auth-code", "realm": "ecouser.net",
 "resource": "ABC12345", "org": "ECOWW", "last": "", "country": "US", "todo": "loginByItToken"}
```

(`org` is `ECOCN` and `country` is `Chinese` for CN.) No `auth` object on this call.

Fields read from the response:

| Field | Use |
|---|---|
| `result` | must be `"ok"`. `"fail"` with `error == "set token error."` is retried up to 3 times; any other failure reads `resp["error"]` and `resp["errno"]` to build an `AuthenticationError` (385-392). **`result` is accessed with `[]`: a body without it raises `KeyError`.** |
| `userId` | if different from the login `uid`, replaces it ("Switching to shorter UID", 184-186) |
| `token` | becomes `Credentials.token` — REST `auth.token` and MQTT password |
| `last` | validity in ms; default `604800000` (7 days); expiry = now + 0.99 × validity (189-194); a refresh is scheduled at 99 % of that (629-645) |

Minimum acceptable body (test_authentication.py:129-134):

```json
{"result": "ok", "userId": "user-id", "token": "portal-token", "last": 604800000}
```

### 4.5 Token-only renewal, device verification

- If the caller supplied stored `AccountCredentials(access_token, user_id)`, `_login()` first tries steps 2+3 alone and falls back to the password login on `AuthenticationError` (authentication.py:525-542). HA stores these in the config entry (HA `controller.py:76-80`, 166-173).
- Device verification (only after code `1013`): `GET …/common/getConfig?keys=PUBLIC.KEY.CONFIG` must return a list containing `{"key":"PUBLIC.KEY.CONFIG","value":"{\"publicKey\":\"<base64 DER SPKI>\"}"}`; then `user/sendEmailVerifyCode` and `user/verifyDevice` with the account encrypted under that RSA or EC P-256 key (authentication.py:136-162, 275-324). A self-hosted server that answers login with `0000` never triggers this. DC has a unit test with a "public key of a self hosted server, which uses the TLS certificate key" (`DC/tests/rs/test_crypto.py:15-16`), which shows some self-hosted server implements `getConfig`; which one is **UNVERIFIED**.

### 4.6 Step 4 — device lists

`ApiClient.get_devices()` issues **two** authenticated POSTs concurrently (api_client.py:83-104):

| Path | JSON body |
|---|---|
| `{portal}/api/users/user.do` | `{"userid": "<user_id>", "todo": "GetDeviceList", "auth": {...}}` |
| `{portal}/api/appsvr/app.do` | `{"userid": "<user_id>", "todo": "GetGlobalDeviceList", "auth": {...}}` |

For each response only `resp["devices"]` is read (api_client.py:73-81). If the key is missing: `INFO "Failed to get devices"` and that list counts as empty. Devices are keyed by `device["did"]`; the global list **overrides** the plain list for the same `did` (line 104).

Per device (api_client.py:109-129):

| `device.get("company")` | Result |
|---|---|
| `"eco-ng"` | `get_static_device_info(device["class"])` imports `deebot_client.hardware.<class>` (hardware/__init__.py:23-48). Found → `DeviceInfo(api, static)` in `devices.mqtt`. Not found → `WARNING 'Device class "…" not recognized. Please add support for it'` and the device goes to `not_supported`. |
| `"eco-legacy"` | `devices.xmpp` (HA drives these with `py-sucks`) |
| anything else / missing | `WARNING "Skipping device as it is not supported"`, `not_supported` |

Fields of a device object that are actually consumed:

| Field | Required | Consumer |
|---|---|---|
| `did` | yes (`[]`) | dict key (api_client.py:77); `toId`; MQTT topics; HA identifier (HA `entity.py:49`) |
| `class` | yes | hardware lookup (api_client.py:113); `toType`; `mid`; topics; HA `model_id` (HA `entity.py:52`) |
| `resource` | yes | `toRes` (command.py:153); topics (mqtt_client.py:39); clean-log request |
| `company` | yes in practice | routing above |
| `name` | yes for HA | HA `serial_number` (`entity.py:51`); fallback display name (HA `vacuum.py:384`) |
| `nick` | optional | HA device name, only if truthy (HA `entity.py:55-56`) |
| `deviceName` | optional for supported devices | HA model string (HA `entity.py:58-59`). **Read with `[]` for unsupported devices** (HA `controller.py:144`) |
| `UILogicId`, `model`, `product_category`, `status`, `icon`, `ota`, `pip`, `materialNo`, `homeId`, … | ignored | not referenced in DC `deebot_client/` or in the HA files read |

`ApiDeviceInfo` declares `class`, `company`, `did`, `name`, `resource` as `Required` and `deviceName`, `nick` as optional (models.py:15-27).

Unknown class: HA logs `'Device "%s" not supported. More information at https://github.com/DeebotUniverse/client.py/issues/612'` using `device_config["deviceName"]` (HA `controller.py:138-146`). If that key is absent the `KeyError` is not a `DeebotError` and escapes `initialize()`, failing the whole config entry. **INFERRED** from the code path.

`ApiClient.get_product_iot_map()` (`POST {portal}/api/pim/product/getProductIotMap`, body `{}` + `auth`; accepts `code` `0` or `"0000"`; reads `data[].classid` and `data[].product`; api_client.py:136-150) exists but is **not called** by HA `dev` (no reference in the fetched files). **VERIFIED**.

### 4.7 Complete list of HTTP requests

| # | Method, URL | When |
|---|---|---|
| 1 | `GET {login}/v1/private/{cc}/EN/{deviceId}/global_e/3.14.0/google_play/1/user/login` | password login |
| 1a | `GET …/user/loginCheckMobile` | China only |
| 1b | `GET …/common/getConfig`, `…/user/sendEmailVerifyCode`, `…/user/verifyDevice` | device verification only |
| 2 | `GET {auth}/v1/global/auth/getAuthCode` | every login/renewal |
| 3 | `POST {portal}/api/users/user.do` `todo=loginByItToken` | every login/renewal |
| 4 | `POST {portal}/api/users/user.do` `todo=GetDeviceList` | discovery |
| 5 | `POST {portal}/api/appsvr/app.do` `todo=GetGlobalDeviceList` | discovery |
| 6 | `POST {portal}/api/iot/devmanager.do?mid=&did=&td=q&u=&cv=1.67.3&t=a&av=1.3.1` | every robot command |
| 7 | `POST {portal}/api/lg/log.do?td=GetCleanLogs&u=&cv=1.67.3&t=a&av=1.3.1` | clean logs |
| 8 | `POST {portal}/api/pim/product/getProductIotMap` | library API only; unused by HA |

### 4.8 Clean logs (`/api/lg/log.do`)

**VERIFIED** from commands/json/clean_logs.py:22-89.

Request body: `{"td": "GetCleanLogs", "did": "<did>", "resource": "<resource>", "auth": {...}}`. Note: no `cmdName`, no `payload`, no `toType`.

Response contract: `response["ret"]` is read with `[]` (line 63). With `"ok"` and a `logs` list (possibly **empty**, `len(resp_logs) >= 0`), each entry must provide `ts`, `imageUrl`, `type`, `area`, `last` (all `[]`); `stopReason` is optional (default −2; valid values 1 finished, 2 manually stopped, 3 finished with warnings — events/__init__.py:80-88). A malformed entry is skipped with a `WARNING`. Anything else → `ANALYSE` (debug log only).

Sample (from `DC/tests/commands/json/test_clean_log.py:16-31`, identifiers already redacted in the fixture):

```json
{"ret": "ok", "logs": [
  {"ts": 1656265100, "last": 139, "area": 2,
   "id": "acb2e78e-8f25-454a-a0ac-***@***@iCmB",
   "imageUrl": "https://portal-eu.ecouser.net/api/lg/image/acb2e78e-8f25-454a-a0ac-***@***@iCmB",
   "type": "spotArea", "aiavoid": 0, "aitypes": [], "stopReason": 1, "aiopen": 1, "powerMopType": 1}
]}
```

This command is `_targets_bot = False` (line 25), so its success does not mark the robot reachable. It is requested on first subscription and again every time the state becomes `DOCKED` (device.py:97-100).

---

## 5. Commands and messages used by `lhbd50`

### 5.1 Command table

"Req `body.data`" is exactly what deebot-client sends; "Resp fields read" is what the handler touches (everything else in the robot's reply is ignored). `[]` marks a field read without a default (absence → parse error). All rows **VERIFIED** from the cited code; samples are in §5.4.

| Wire `cmdName` | DC class (file under `deebot_client/commands/json/`) | Req `body.data` | Resp fields read | Event(s) | Unsolicited name → handler | p2p |
|---|---|---|---|---|---|---|
| `getBattery` | `GetBattery` battery.py:10-17 | none | `data.value`[] | `BatteryEvent` | `onBattery` → `OnBattery` (direct) | no |
| `charge` | `Charge` charge.py:21-45 | `{"act":"go"}` | `body.code`: 0 → RETURNING; 30007 → DOCKED; else failed | `StateEvent` | — | no |
| `getChargeState` | `GetChargeState` charge_state.py:18-54 | none | `data.isCharging == 1` → DOCKED. If `body.code != 0` and `body.msg == "fail"`: code `"30007"` → DOCKED, `"3"`/`"5"` → ERROR | `StateEvent` | `onChargeState` → `GetChargeState` (legacy) | no |
| `clean` | `Clean` clean.py:21-55 | `{"act":"start","type":"auto"}`, `{"act":"pause"}`, `{"act":"resume"}`, `{"act":"stop"}` | `body.code == 0` | — | — | no |
| `clean` (area) | `CleanArea` clean.py:58-75 | `{"act":"start","type":"spotArea","content":"5,8","count":1}`; `{"act":"start","type":"customArea","content":"x1,y1,x2,y2","count":1}` | `body.code == 0` | — | — | no |
| `getCleanInfo` | `GetCleanInfo` clean.py:116-164 | none | `data.trigger` (`"alert"` → ERROR), `data.state` (`clean`/`washing`/`goCharging`/`idle`), `data.cleanState.motionState` (`working`/`pause`/`goCharging`), `cleanState.type`, `cleanState.content` | `StateEvent` | `onCleanInfo`, `onCleanInfo_V2` → `GetCleanInfo` (legacy) | no |
| `getBreakPoint` / `setBreakPoint` | continuous_cleaning.py:10-21 | get: none; set: `{"enable":0\|1}` | get: `data.enable`[]; set: `body.code` | `ContinuousCleaningEvent` | `onBreakPoint` (legacy) | set: yes |
| `getCleanCount` / `setCleanCount` | clean_count.py:18-43 | get: none; set: `{"count":n}` | `data.count`[] | `CleanCountEvent` | `onCleanCount` (legacy) | set: yes |
| `getCleanPreference` / `setCleanPreference` | clean_preference.py:10-21 | get: none; set: `{"enable":0\|1}` | `data.enable`[] | `CleanPreferenceEvent` | `onCleanPreference` (legacy) | set: yes |
| `GetCleanLogs` | `GetCleanLogs` clean_logs.py:22-89 | **REST `lg/log.do`**, see §4.8 | `ret`[], `logs[]` | `CleanLogEvent` | none | no |
| any name | `CustomCommand` custom.py:18-51 | caller's args | `ret == "ok"` → raw `resp` | `CustomCommandEvent`, then re-dispatched as a message of that name (device.py:109-112) | — | no |
| `getError` | `GetError` error.py:18-48 | none | `data.code` must be a list; last element is the error (empty list → 0) | `ErrorEvent(code, text)`; `StateEvent(ERROR)` if ≠ 0 | `onError` → `GetError` (legacy; asserted in tests/messages/test_get_messages.py:22) | no |
| `getSpeed` / `setSpeed` | fan_speed.py:19-46 | get: none; set: `{"speed":1000\|0\|1\|2}` | `data.speed`[] | `FanSpeedEvent` | `onSpeed` (legacy) | set: yes |
| `getLifeSpan` | `GetLifeSpan` life_span.py:23-69 | **list** `["brush","heap","sideBrush","unitCare"]` | `data` is a **list** of `{type, left, total}`; unknown `type` skipped with a one-time warning; `total <= 0` → error | `LifeSpanEvent(type, percent, left)` | `onLifeSpan` (legacy) | no |
| `resetLifeSpan` | `ResetLifeSpan` life_span.py:72-85 | `{"type":"brush"}` | `body.code == 0` | (refreshes life span when overheard on p2p) | — | yes |
| `getCachedMapInfo` | `GetCachedMapInfo` map/cached_map_info.py:18-44; `OnCachedMapInfo` messages/json/map/cached_map_info.py:19-55 | none | `data.info[]`: `mid`[] (`"0"` ignored), `using`[], `built`[], `name`, `angle` | `CachedMapInfoEvent`; then for the map in use requests `getMapSet` ×3 (`ar`,`vw`,`mw`) | `onCachedMapInfo` (direct) | no |
| `getMajorMap` | `GetMajorMap` map/major_map.py:23-46; `OnMajorMap` messages/json/map/__init__.py:47-68 | none | `data.mid`[], `data.value`[] = comma-separated decimal CRC32s | `MajorMapEvent(requested=False)` then `(requested=True)` on the REST path | `onMajorMap` (direct) | no |
| `setMajorMap` | `SetMajorMap` map/major_map.py:49-57 | `{"mid":"<map id>"}` | `body.code == 0` | (`MajorMapEvent(mid, [])` via p2p) | — | yes |
| `getMinorMap` | `GetMinorMap` map/__init__.py:367-388 | `{"mid":"<id>","type":"ol","pieceIndex":n}` | `data.type` (default `"ol"`), `data.pieceIndex`[], `data.pieceValue`[] | `MinorMapEvent` | `onMinorMap` (legacy; "sends no type") | no |
| `getMapSet` | `GetMapSet` map/__init__.py:45-126 | `{"mid":"<id>","type":"ar"\|"vw"\|"mw"}` | `data.type`[], `data.subsets[].mssid`, `data.mid`[], `data.msid` | `MapSetEvent`; then one `getMapSubSet` per subset | `onMapSet` (legacy) | no |
| `getMapSubSet` | `GetMapSubSet` map/__init__.py:129-221 (not named in lhbd50.py; issued by `GetMapSet`) | `{"mid":"…","msid":"…","type":"ar","mssid":"…"}` (all strings; `msid` is the string `"None"` when absent for non-room types) | `data.type`[], `name`, `subtype`/`subType`, `compress`, `value`[], `mssid`[] | `MapSubsetEvent` (→ `RoomsEvent` once all rooms are known, map.py:293-304) | `onMapSubSet` (legacy) | no |
| `getMapTrace` | `GetMapTrace` map/__init__.py:319-364 | `{"pointCount":200,"traceStart":0}` | `data.totalCount`[], `data.traceStart`[], `data.traceValue` (absent → analyse) | `MapTraceEvent`; requests the next page while `start + 200 < total` | `onMapTrace` (legacy) | no |
| `getMultiMapState` / `setMultiMapState` | multimap_state.py:10-21 | get: none; set: `{"enable":0\|1}` | `data.enable`[] | `MultimapStateEvent` | `onMultiMapState` (legacy) | set: yes |
| `getPos` | `GetPos` pos.py:17-58 | **list** `["chargePos","deebotPos"]` | `data.deebotPos`, `data.chargePos` (object or list of objects): `x`[], `y`[], `a`, `invalid` (≠0 → skipped) | `PositionsEvent` | `onPos` (legacy) | no |
| `setRelocationState` | `SetRelocationState` relocation.py:8-14 | `{"mode":"manu"}` | `body.code == 0` | — | — | no |
| `getNetInfo` | `GetNetInfo` network.py:21-42 | none | `data.ip`[], `ssid`[], `rssi`[] (`int(float())`), `mac`[] | `NetworkInfoEvent` | `onNetInfo` (legacy) | no |
| `playSound` | `PlaySound` play_sound.py:8-14 | `{"count":1,"sid":30}` | `body.code == 0` | — | — | no |
| `getAdvancedMode` / `setAdvancedMode` | advanced_mode.py:10-21 | get: none; set: `{"enable":0\|1}` | `data.enable`[] | `AdvancedModeEvent` | `onAdvancedMode` (legacy) | set: yes |
| `getCarpertPressure` / `setCarpertPressure` | carpet.py:10-21 | same | `data.enable`[] | `CarpetAutoFanBoostEvent` | `onCarpertPressure` (legacy) | set: yes |
| `getTrueDetect` / `setTrueDetect` | true_detect.py:10-21 | same | `data.enable`[] | `TrueDetectEvent` | `onTrueDetect` (legacy) | set: yes |
| `getVolume` / `setVolume` | volume.py:18-48 | get: none; set: `{"volume":n}` | `data.volume`[], `data.total` | `VolumeEvent(volume, maximum)` | `onVolume` (legacy) | set: yes (drops `total`) |
| `getStats` | `GetStats` stats.py:16-35 | none | `data.area`, `time`, `type` (all optional) | `StatsEvent` (also triggers a life-span refresh, device.py:104-107) | `onStats` → `OnStats` (direct; **requires** `area` and `time`, messages/json/stats.py:58-60) | no |
| `getTotalStats` | `GetTotalStats` stats.py:38-53 | none | `data.area`[], `time`[], `count`[] | `TotalStatsEvent` | `onTotalStats` (legacy) | no |
| `getWaterInfo` / `setWaterInfo` | water_info.py:26-91 | get: none; set: `{"amount":1..4}` | `data.amount`, `data.enable` (mop attached), `sweepType`, `customAmount` (all optional) | `WaterAmountEvent`, `MopAttachedEvent` | `onWaterInfo` (legacy) | set: yes (drops `enable`) |
| — (push only) | `ReportStats` messages/json/stats.py:14-42 | — | `data.cid`[], `stop`, `stopReason`, `area`, `time`, `type`, `content` | `ReportStatsEvent` | `reportStats` (direct) | — |

Automatic `start`/`resume` swap — **VERIFIED** (clean.py:29-49; tests/commands/json/test_clean.py:70-103): `resume` is rewritten to `start` unless the last known state is `PAUSED`; `start` is rewritten to `resume` when it is `PAUSED`.

Names in the task brief that `lhbd50` does **not** use:

| Name | Status in DC HEAD |
|---|---|
| `clean_V2`, `getCleanInfo_V2` | classes exist (clean.py:78-91, 167-170); not referenced by lhbd50.py |
| `getMapSet_V2`, `getMapInfo_V2` | classes exist (map/__init__.py:224-316, 391-397); not used by lhbd50 |
| `getAutoEmpty`, `setAutoEmpty` | classes exist (auto_empty.py:14-36); not used by lhbd50. Wire: get none → `data.enable`[], `data.frequency` (`"10"`,`"15"`,`"25"`,`"auto"`,`"smart"`); set `{"enable":0\|1,"frequency":"10"}` with either key optional |
| `stationAction`, `getStationState` | exist (station_action.py:13-19 sends `{"act":1,"type":1}` for "empty dustbin"; station_state.py); not used |
| `getOta`, `setOta` | exist (ota.py); not used by lhbd50 |
| `getSleep` | no class; appears only as a `CustomCommand("getSleep")` example in tests/commands/json/test_custom.py |
| `getSched_V2`, `getSched` | no class, no handler (grep: no match) |
| `onEvt`, `onFwBuryPoint-*` | no handler (grep: no match); dropped with a debug log |

### 5.2 How an incoming ATR name is resolved

**VERIFIED** (messages/__init__.py:25-56; messages/json/__init__.py:36-136):

1. Exact match in the message table: `onAutoEmpty`, `onBattery`, `onBorderSpin`, `onGpsPos`, `onCachedMapInfo`, `onMajorMap`, `onMapInfo_V2`, `onMapSet_V2`, `onOta`, `onStationState`, `onStats`, `reportStats`, `onWorkState`.
2. Otherwise strip a trailing `_V2` and try again ("T8 series and newer").
3. Otherwise the legacy route: replace a leading `on`, `off` or `report` with `get`; the result must be in this allow-list — `getAdvancedMode, getBreakPoint, getCarpertPressure, getChargeState, getCleanCount, getCleanInfo, getCleanPreference, getEfficiency, getError, getLifeSpan, getNetInfo, getPos, getSpeed, getSweepMode, getTotalStats, getTrueDetect, getVoiceAssistantState, getVolume, getWaterInfo, getWorkMode` plus the map names `getCachedMapInfo, getMapSet, getMapSubSet, getMapTrace, getMinorMap, getMultiMapState` (map names only if the device has a map capability). The matching *command* class then parses the message.
4. Otherwise `DEBUG 'Unknown message "…"'` and the message is ignored.

So for a T9+ the names that matter are: `onBattery`, `onChargeState`, `onCleanInfo[_V2]`, `onError`, `onStats`, `reportStats`, `onPos`, `onMajorMap`, `onMinorMap`, `onMapTrace`, `onMapSet`, `onCachedMapInfo`, `onSpeed`, `onWaterInfo`, `onLifeSpan`, `onVolume`, `onNetInfo`, `onTotalStats`, and the enable switches. Which of these the T9+ firmware actually emits is **UNVERIFIED** from this source.

### 5.3 What the client sends on start-up (load a server will see)

**INFERRED** from event_bus.py:105-113 (first subscriber triggers the event's refresh commands), device.py and map.py:

- Per HA entity subscription: `getBattery`, `getChargeState` + `getCleanInfo`, `getSpeed`, `getCleanCount`, `getError`, `getLifeSpan`, `getNetInfo`, `getStats`, `getTotalStats`, `getWaterInfo`, `getVolume`, `getAdvancedMode`, `getBreakPoint`, `getCarpertPressure`, `getCleanPreference`, `getTrueDetect`, `getMultiMapState`, `GetCleanLogs` (REST), `getCachedMapInfo` → `getMapSet` ×3 → `getMapSubSet` × (rooms + walls + no-mop zones).
- When the map image is subscribed (map.py:115-150): `getMajorMap` → up to 64 `getMinorMap` (only pieces whose CRC32 changed, and only for a *requested* major map; map.py:96-105), `getPos`, `getMapTrace` paged by 200 points (24 pages for the 4 739-point fixture).
- When the device goes from unavailable to available, **every** subscribed event is refreshed again (event_bus.py:139-148).
- Steady state: `getBattery` every 60 s only if nothing else arrived (device.py:162-182); `GetCleanLogs` + `getTotalStats` on every transition to `DOCKED` (device.py:97-100); `getLifeSpan` after every `StatsEvent` (device.py:104-107).

### 5.4 Sample payloads from the test suite

All samples below are **verbatim from DC tests** (file:line given). The REST wrapper is always `{"id": "ALZf", "ret": "ok", "resp": {"header": {...as in §3.1...}, "body": {"code": 0, "msg": "ok", "data": …}}}` (tests/helpers/__init__.py:18-48); only `data` is shown.

```jsonc
// getBattery / onBattery — tests/commands/json/test_battery.py:15, tests/messages/json/test_battery.py:22
{"value": 49, "isLow": 0}

// getChargeState — tests/commands/json/test_charge_state.py:22  (no event: not charging)
{"isCharging": 0, "mode": "slot"}
// getChargeState failure bodies — test_charge_state.py:38-44
{"code": "30007", "msg": "fail"}   // -> DOCKED
{"code": "3", "msg": "fail"}       // -> ERROR

// charge — tests/commands/json/test_charge.py:31-32 : body {"code":0,"msg":"ok"} -> RETURNING ; body code 30007 -> DOCKED

// getCleanInfo — tests/commands/json/test_clean.py:32
{"trigger": "none", "state": "idle"}
// getCleanInfo_V2 shape (not used by lhbd50) — test_clean.py:44-54
{"trigger": "none", "state": "washing",
 "cleanState": {"cid": "122", "router": "plan", "motionState": "pause",
                "content": {"subContent": {"type": "auto"}}, "cmode": 2}}

// clean (area) request args — test_clean.py:113-127
{"act": "start", "type": "spotArea", "content": "5,8", "count": 1}
{"act": "start", "type": "customArea", "content": "1580.0,-4087.0,3833.0,-7525.0", "count": 1}

// getError — tests/commands/json/test_error.py:23-27
{"code": [0]}     {"code": []}     {"code": [105]}

// getSpeed — tests/commands/json/test_fan_speed.py:17
{"speed": 2}

// getLifeSpan (data is a list) — tests/commands/json/test_life_span.py:44-49
[{"type": "brush", "left": 17979, "total": 18000},
 {"type": "heap", "left": 7179, "total": 7200},
 {"type": "sideBrush", "left": 8977, "total": 9000},
 {"type": "unitCare", "left": 265, "total": 1800},
 {"type": "roundMop", "left": 6820, "total": 9000},
 {"type": "dModule", "left": 17537, "total": 18000}]
// resetLifeSpan p2p request payload — test_life_span.py:242
{"body":{"data":{"type": "brush"}}}

// getNetInfo — tests/commands/json/test_network.py:15-21
{"ip": "192.168.1.100", "ssid": "WLAN", "rssi": "-61", "wkVer": "0.1.2", "mac": "AA:BB:CC:DD:EE:FF"}

// getPos — tests/commands/json/test_pos.py:19, 27-28, 34-35
{"chargePos": {"x": 5, "y": 9}, "deebotPos": {"x": 1, "y": 5, "a": 85}}
{"chargePos": [{"a": -91, "invalid": 0, "t": 3, "x": 5, "y": 649}], "deebotPos": {"a": 0, "invalid": 1, "x": 0, "y": 0}}
{"deebotPos": {"x": -379, "y": -359, "a": 43, "invalid": 0}, "chargePos": [{"x": -379, "y": -359, "a": 43, "t": 3, "invalid": 0}]}

// getVolume — tests/commands/json/test_volume.py:14
{"volume": 2, "total": 10}

// getWaterInfo — tests/commands/json/test_water_info.py:31-47
{"amount": 2}     {"amount": 1, "enable": 1}     {"amount": 4, "sweepType": 1, "enable": 0}

// getCleanCount — tests/commands/json/test_clean_count.py
{"count": 2}

// getMultiMapState and the other enable switches — tests/commands/json/test_mulitmap_state.py
{"enable": 1}

// getAutoEmpty (not used by lhbd50) — tests/commands/json/test_auto_empty.py:23-44
{"enable": 1, "frequency": "10"}     {"enable": 0, "frequency": "auto"}     {"enable": 1, "frequency": "smart"}

// getCachedMapInfo — tests/commands/json/map/test_cached_map_info.py:43-71
{"enable": 1, "info": [
  {"mid": "199390082", "index": 0, "status": 1, "using": 1, "built": 1, "name": "Erdgeschoss"},
  {"mid": "722607162", "index": 3, "status": 0, "using": 0, "built": 0, "name": ""},
  {"mid": "722607178", "index": 3, "status": 0, "using": 0, "built": 1, "name": ""}]}

// getMajorMap — tests/commands/json/map/test_major_map.py:23-31 ("value" has 64 comma-separated CRC32s; abbreviated here with …)
{"mid": "199390082", "pieceWidth": 100, "pieceHeight": 100, "cellWidth": 8, "cellHeight": 8, "pixel": 50,
 "value": "1295764014,1295764014,…,3378526980,2963288214,2739565817,729228561,2452519304,1295764014,…"}

// getMapSet (rooms) — tests/commands/json/map/test_init.py:183-197
{"type": "ar", "count": 7, "mid": "199390082", "msid": "8",
 "subsets": [{"mssid": "7"}, {"mssid": "12"}, {"mssid": "17"}, {"mssid": "14"}, {"mssid": "10"}, {"mssid": "11"}, {"mssid": "13"}]}

// getMapSubSet, plain coordinates — test_init.py:154-161
{"type": "ar", "mssid": "7", "value": "-442,2910;-442,982;1214,982;1214,2910", "subtype": "1", "connections": "12", "mid": "199390082"}
// getMapSubSet, compressed — test_init.py:35, 76-91
{"type": "ar", "connections": "7,", "seqIndex": 0, "seq": 0, "count": 0, "totalCount": 50, "index": 0,
 "cleanset": "1,0,2", "valueSize": 633, "compress": 1, "center": "-6775,-9225", "mssid": "8",
 "value": "XQAABACZAAAAABaOQmW9Bsibxz42rKUpGlV7Rr4D1S/9x9mDa60v4J1BKrEsnk34EAt6X5gKkxwYzfOu3T8GAPpmIy5o4A==",
 "mid": "98100521", "subtype": "15", "name": "Levin"}

// getMapTrace — test_init.py:579-587 (the fixture's traceValue is the literal string "REMOVED")
{"tid": "173207", "totalCount": 160, "traceStart": 0, "pointCount": 200, "traceValue": "REMOVED"}

// reportStats — tests/messages/json/test_stats.py:21-31, 42, 48
{"cid": "391593403", "type": "spotArea", "stop": 1, "mapCount": 17, "area": 24, "time": 1736,
 "start": "1662015610", "content": "0,4,2,12", "stopReason": 3}
{"cid": "1897815235", "type": "spotArea", "stop": 0}
{"cid": "1897815236", "type": "spotArea"}

// onStats — test_stats.py:76-87
{"area": 2, "time": 89, "cid": "2002066096", "start": "1744009746", "type": "auto",
 "enablePowerMop": 1, "powerMopType": 2, "aiopen": 1, "aitypes": [9], "avoidCount": 1}

// custom command (getSleep) — tests/commands/json/test_custom.py
{"enable": 1}

// setVolume overheard on p2p: request payload, tests/test_mqtt_client.py:235
{"body": {"data": {"volume": 1}}}
```

REST error bodies, verbatim (tests/commands/json/test_common.py:20-26):

```json
{"ret": "fail", "errno": 500, "debug": "wait for response timed out"}
{"ret": "fail", "errno": 4200, "error": "endpoint offline",
 "debug": "jmq.clusterNode.FetchClientInfo rsp==null; no clientinfo in redis which means no ping was received from endpoint for a long time"}
```

No fixture exists for `getTotalStats`, `getStats` (as a command), `getMinorMap` (as a command) or `onMapTrace`; their shapes in §5.1 are **VERIFIED from handler code only**. `MinorMapEvent`/`MapTraceEvent` values do exist as event fixtures in `DC/tests/data/map/test_1.py` (device class `yna5xi`) and `test_2.py` (`kr0277`).

---

## 6. Map data encoding (opaque to the server)

A server never needs to decode any of this; it only relays `resp`/ATR payloads. Sizes matter for buffers and logs.

### 6.1 Compression container

**VERIFIED** (DC `src/util.rs:11-53`) and reproduced with my own decoder (`work-D/dec.py`):

- Base64 (standard alphabet) → bytes.
- If the bytes start with the zstd magic `28 B5 2F FD` → zstd (newer models).
- Otherwise a **truncated LZMA-alone header**: 5 property bytes (`5D` + 4-byte little-endian dictionary size, `0x00040000` = 256 KiB in every sample) followed by a **4-byte** little-endian uncompressed length instead of the standard 8. The decoder inserts 4 zero bytes after offset 8 to form a normal `.lzma` stream (`util.rs:34-38`). Every such string therefore starts with `XQAABA`.
- Check: `XQAABAAQJwAAAABv/f//o7f/Rz5IFXI5YVG4kijmo4YH+e7kHoLTL8U6PAFLsX7Jhrz0KgA=` (72 chars, 53 bytes) → declared length 10 000 → 10 000 zero bytes, CRC32 = **1295764014**.

### 6.2 Major map

`data.value` is 64 comma-separated decimal CRC32 values, one per piece (messages/json/map/__init__.py:60). `1295764014` (`NOT_INUSE_CRC32`, `src/map/background_image.rs:11`) is the CRC32 of an all-zero 100×100 piece, i.e. "empty" — **VERIFIED** by computing `zlib.crc32(b"\x00"*10000)`. The client compares each CRC with its cached piece and requests only changed pieces (`background_image.rs:178-185`; map.py:96-105). The whole major-map string is about 700 characters.

### 6.3 Minor map pieces

- 8 × 8 = 64 pieces of 100 × 100 cells; canvas 800 × 800 (`background_image.rs:36-41`). Pieces are ordered column by column from bottom-left (lines 58-61).
- `pieceValue` = base64(LZMA(10 000 bytes, one palette index per cell)): 0 transparent, 1 floor, 2 wall, 3 carpet, …; values above 6 are folded to room colours (`background_image.rs:15-34, 77-84`).
- After decompression the client computes CRC32 of the raw bytes and stores it (lines 195-213); that CRC is what the major map lists.
- Fixture sizes (`work-D/stats.py` over `tests/data/map/test_1.py` and `test_2.py`): 15 non-empty pieces each; base64 length **88–668 characters** per piece; raw length always 10 000. Worst case is 64 pieces × well under 1 kB.

### 6.4 Trace

`traceValue` = base64(LZMA(n × 5 bytes)); each point is `int16 x` LE, `int16 y` LE, 1 flag byte whose bit 7 clear means "connected to previous" (`src/map/points.rs:101-114`). The client always asks for 200 points per request. Fixture: `totalCount` 4 739 → 24 pages; base64 **564–856 characters** per full page (1 000 raw bytes).

### 6.5 Map sets and subsets

- V1 (used by `lhbd50`): `getMapSet` returns ids only; each `getMapSubSet` returns `value`, either plain `x,y;x,y;…` or, when `compress == 1`, base64/LZMA of that same text (map/__init__.py:203-208). Verified: the compressed sample in §5.4 decodes to `-9125,3225;-9025,3225;…;-9125,4375` (153 bytes). Largest plain room outline in the fixtures: 1 513 characters.
- V2 (not used by `lhbd50`): `subsets` is base64/LZMA of a JSON array. Verified: the `vw` fixture decodes to `[["0","12023","1979","12135","-6720"],["1","2120","-4581","2106","-6271"]]`.
- `getMapInfo_V2` `info` (not used by `lhbd50`): base64 of a compressed JSON outline; the `test_3.py` sample (3 984 chars) is not LZMA-alone, consistent with the zstd branch. **INFERRED**.

### 6.6 Positions

Plain integers in map units: `deebotPos {x, y, a, invalid}`, `chargePos` as an object or a list of `{x, y, a, t, invalid}` (pos.py:35-52). No compression.

### 6.7 Size summary

| Payload | Encoding | Observed size |
|---|---|---|
| `getMajorMap.value` | 64 decimal CRC32s | ~700 chars |
| `getMinorMap.pieceValue` | base64(LZMA(10 000 B)) | 72 (empty) to ~670 chars |
| `getMapTrace.traceValue` | base64(LZMA(≤1 000 B)) | ≤ ~870 chars per 200 points |
| `getMapSubSet.value` | plain or base64(LZMA(text)) | up to ~1.5 kB plain |
| `getMapSet.subsets` | list of `{mssid}` | tens of bytes per room |
| `getPos` | plain JSON | < 200 B |

No single message approaches a size that needs special handling; the cost is in the **number** of requests (64 + trace pages + subsets) during a map refresh.

---

## 7. Self-hosted mode in deebot-client

**VERIFIED**. A case-insensitive search of the DC tree for `bumper`, `self.hosted`, `self_hosted` finds only: an unrelated error string (`const.py:115` "Bumper fault") and the crypto test comment mentioned in §4.5. **There is no Bumper special-casing in the library.** Self-hosting is done purely through two overrides plus the SSL context argument:

| Knob | Where | Effect |
|---|---|---|
| `override_rest_url` | `create_rest_config(...)`, authentication.py:76-82 | `portal_url = login_url = auth_code_url = override`. All eight requests of §4.7 go to this one origin. Paths are joined with `urljoin`: `/v1/...` paths are origin-absolute; portal paths are `urljoin(base, "api/…")`. Verified with stdlib `urljoin`: `http://h:8007` and `http://h:8007/` → `http://h:8007/api/users/user.do`; a base ending in `/foo/` would produce `/foo/api/…`. Use a bare origin. |
| `override_mqtt_url` | `create_mqtt_config(...)`, mqtt_client.py:66-89 | `mqtt://host[:1883]` plain, or `mqtts://host[:8883]` TLS. Other schemes → `MqttError("Invalid scheme. Expecting mqtt or mqtts")`; missing host → `MqttError("Hostname is required")`. |
| `ssl_context` | same function, lines 67-71, 78-81 | `UNDEFINED` (default): `mqtts` gets a fully verifying default context. An explicit `SSLContext` is used as is. There is no `override_mqtt_ssl`/`verify` boolean in the library; the "verify" switch lives in HA (§9). |
| country | both functions | Still required. With an override it only affects the login path segment (`/v1/private/{cc}/…`), `org`/`country` in `loginByItToken`, and nothing else. |
| credentials | `Authenticator(config, account_id, password_hash)` | Sent as `account` and `password` (md5) in the login query; what counts as valid is up to the server. |

The REST calls use the caller's `aiohttp.ClientSession`; TLS verification for REST is whatever that session does (deebot-client sets no `ssl=` argument).

### 7.1 What a Bumper server must return for a T9+ to be discovered and instantiated

Minimal responses, derived from §4 (each field's necessity is **VERIFIED** in the cited client code):

```jsonc
// 1. GET /v1/private/{cc}/EN/{deviceId}/global_e/3.14.0/google_play/1/user/login
{"code": "0000", "data": {"uid": "<uid>", "accessToken": "<token>"}}

// 2. GET /v1/global/auth/getAuthCode
{"code": "0000", "data": {"authCode": "<authcode>"}}

// 3. POST /api/users/user.do  todo=loginByItToken
{"result": "ok", "userId": "<uid>", "token": "<portal token>", "last": 604800000}   // "last" optional

// 4+5. POST /api/users/user.do todo=GetDeviceList  and  POST /api/appsvr/app.do todo=GetGlobalDeviceList
{"devices": [{
   "did": "<robot did>",            // required
   "class": "lhbd50",               // required: must equal a deebot_client/hardware/<class>.py module name
   "resource": "<robot resource>",  // required
   "company": "eco-ng",             // required: exactly this string for MQTT/JSON robots
   "name": "<serial number>",       // required by HA
   "nick": "T9+",                   // optional; HA device name
   "deviceName": "DEEBOT T9+"       // optional; HA model. Mandatory in practice for unsupported classes
}]}
```

- At least one of the two list calls must contain the device; both must return HTTP 200 with a JSON object (a non-2xx on either fails discovery with `ApiError`, api_client.py:93-101).
- `company` other than `eco-ng`/`eco-legacy`, or an `eco-ng` class without a hardware module, ends in `not_supported` — see §4.6 for the HA `deviceName` hazard.
- `UILogicId`, `model`, `product_category`, `status`, `icon`, `ota`, `materialNo`, `pip` are not read by deebot-client or HA; they matter only to the Ecovacs Home app.
- After discovery the server must accept the MQTT connection (`{uid}@ecouser/{deviceId}`, username `uid`, password = portal token), allow the three wildcard subscriptions of §3.3, relay `devmanager.do` commands, and forward the robot's `iot/atr/...` publishes.

---

## 8. Mismatches between today's Bumper and deebot-client for a T9+

Files read: B `bumper/plugins/bumper_confserver_portal_iot.py`, `…_appsvr.py`, `…_users.py`, `…_pim.py` (handlers), `…_lg.py`, `bumper/mqttserver.py`, plus the pieces they call (`bumper/confserver.py` auth handler, `bumper/db.py`, `bumper/models.py`, `bumper/__init__.py`, `bumper/tls.py`, `…_v1_private_user.py`, `…_v1_global_auth.py`, `…_v1_private_common.py`).

### 8.1 What already works (walk-through)

| Step | Bumper behaviour | Verdict |
|---|---|---|
| Login | Route `/v1/private/{country}/{language}/{devid}/{apptype}/{appversion}/{devtype}/{aid}/user/login` (B `…_v1_private_user.py:23`) has the same seven segments as the client path. With `use_auth = False` (B `__init__.py:60`) `_auth_any` accepts anything and returns `code "0000"` with `data.accessToken` and `data.uid = "fuid_<userid>"` (B `confserver.py:608-611, 726-798`). | OK — **VERIFIED** by reading both sides |
| Auth code | `/v1/global/auth/getAuthCode` (B `…_v1_global_auth.py:21`) reads `deviceId`, `accessToken`, `uid` from the query and returns `data.authCode` (B `confserver.py:617-667`). | OK |
| Portal login | `loginByItToken` with `userId` present → `check_authcode(userId, token)` → `{"resource","result":"ok","todo","token": <the authcode>,"userId": <same>}` (B `…_users.py:68-77`). No `last` → client assumes 7 days. | OK, see 8.2 #5 and #6 |
| Device lists | `GetDeviceList` returns raw bot documents `{class, company, did, name, nick, resource, mqtt_connection, xmpp_connection}` (B `…_users.py:91-96`, `models.py:23-33`). `GetGlobalDeviceList` adds `UILogicId, ota, icon, model, pip, deviceName, materialNo, product_category, status` for classes in the product map (B `…_appsvr.py:39-57`, `db.py:374-397`). `lhbd50` → name "DEEBOT T9+", model `DEEBOT_OZMO_T9PLUS`, `UILogicId` `T9_PRO_G` (B `models.py:1471-1489`); `ucn2xe` likewise (1490-1508). MQTT robots are stored with `company = "eco-ng"`, `name` = MQTT username, class/resource parsed from the client id `did@class/resource` (B `mqttserver.py:389-403`, `db.py:342-358`). | OK — the robot must have connected to Bumper's MQTT at least once to exist in the list |
| Commands | `/api/iot/devmanager.do` (B `…_iot.py:22-46`) → helperbot publishes `iot/p2p/{cmdName}/helperbot/bumper/helperbot/{toId}/{toType}/{toRes}/q/{id}/{payloadType}` with `json.dumps(payload)` and waits up to 10 s (B `mqttserver.py:91, 133-208`) → `{"id","ret":"ok","resp":<parsed JSON>}` or `{"id","errno":500,"ret":"fail","debug":"wait for response timed out"}`. Query string and `auth` are ignored. | OK — exactly the shape of §3.2 |
| MQTT | TLS on 8883 (B `__init__.py:208, 246`; `mqttserver.py:259-266, 308-322`). Client id `fuid_…@ecouser/HA-…` contains `ecouser` → treated as a client; accepted when the authcode matches or `use_auth` is off (B `mqttserver.py:405-427`). Only the auth plugin is configured (B `mqttserver.py:272-277`), so no topic filter should reject the wildcard subscriptions (**INFERRED**; depends on amqtt defaults). | OK with certificate verification off (§9) |
| p2p overhearing | Helperbot request and robot reply topics match the client's p2p subscriptions (§3.3). | OK — **INFERRED** |
| Product map | `/api/pim/product/getProductIotMap` returns `{"code":"0000","data":[{classid, product}…]}` (B `…_pim.py:29-35`), which `get_product_iot_map` accepts. | OK (unused by HA) |

### 8.2 Gaps

| # | Area | Today's Bumper | What deebot-client expects / effect | Severity for T9+ |
|---|---|---|---|---|
| 1 | **Clean logs** `/api/lg/log.do` | For any `eco-ng` robot it turns `td:"GetCleanLogs"` into an **XML** command: `payloadType = "x"`, `payload = '<ctl count="30"/>'`, relayed over MQTT (B `…_lg.py:38-58, 62-65`), then parses the reply as XML with `ET.fromstring(retcmd["resp"])` (line 70) and maps to `{ts, area, last, cleanType}` (74-82). | A JSON robot is not expected to answer an XML p2p command (**UNVERIFIED** for T9+ firmware); after the 10 s timeout `retcmd` has no `resp` → `KeyError` → generic `{"id","errno":"0001","ret":"fail"}` (B `…_lg.py:101-105`). Client result: `ANALYSE`, debug log only, **no `CleanLogEvent`**; each attempt occupies one of the three per-device command slots for 10 s, at start-up and on every dock. Even a successful XML path would fail the client: entries lack `type` (Bumper emits `cleanType`) and `imageUrl`, both read with `[]` (clean_logs.py:73-80). Fix shape: return `{"ret":"ok","logs":[…]}` immediately; an empty list is valid; entries need `ts`, `last`, `area`, `type`, `imageUrl`, optional `stopReason`. | Medium: wasted 10 s slots, missing "last clean" data |
| 2 | **Offline robot** | No online check before relaying: a known but disconnected robot costs a 10 s wait and `errno 500` (B `…_iot.py:38-46`; `mqttserver.py:136-159`). `mqtt_connection` is tracked (B `mqttserver.py:475-482, 553-560`) but not used here. | The cloud answers `errno 4200` at once and the client reacts with an explicit `AvailabilityEvent(False)` (command.py:245-251). With `500` the client logs `WARNING` per command (`INFO` for the availability probe). While the robot is offline every attempted command blocks for the full 10 s, three at a time per device, so an HA start with the robot offline takes minutes to work through the ~20 initial refreshes of §5.3. | Medium: slow and noisy, functionally tolerable |
| 3 | **Unknown `did`** | `bumper.bot_get(did)` returns `None`; `bot["company"]` raises `TypeError`; the handler logs and returns `None` (B `…_iot.py:38-39, 77-78`), which aiohttp turns into HTTP 500. The same happens in `…_lg.py:61-62`. | `raise_for_status()` → `ApiError` → warning with traceback per command (authentication.py:438, 474). Should be a JSON `{"ret":"fail","errno":4200,…}`. | Low (only after a robot was removed from Bumper's DB) |
| 4 | **Helperbot not connected** | `send_command` falls through without a return value when the helper client is down (B `mqttserver.py:177-208`) → response body `null`. | `AttributeError` inside `_handle_response`, caught → `WARNING "Could not parse response"`, state `ERROR` (command.py:182-191). **INFERRED**. | Low |
| 5 | **Token lifetime** | Tokens (and the authcode stored on them) live `token_validity_seconds = 3600` (B `__init__.py:61`, `db.py:166-181`) and are purged every 5 s by `maintenance()` (B `__init__.py:279-285`, `db.py:334-339`). `loginByItToken` returns no `last`. | The client assumes 7 days (authentication.py:189-194) and keeps using the authcode as MQTT password and REST token. With `use_auth = False` nothing checks it, so this works. With `use_auth = True` an MQTT reconnect after one hour would be refused (B `mqttserver.py:415-427`) while the client still believes its credentials valid. **INFERRED**. Returning `"last": 3600000` would align both sides. | Low today; blocker if auth is ever enabled |
| 6 | **Failed `loginByItToken`** | When `check_authcode` fails, `body` stays `{}` (B `…_users.py:29-31, 69-77`). | `resp["result"]` → `KeyError` (authentication.py:383), which is not an `AuthenticationError`; HA shows "Unexpected error". Expected: `{"result":"fail","error":"…","errno":…}`. | Low |
| 7 | **Stored account credentials after restart/expiry** | `getAuthCode` with an expired or unknown `accessToken` returns `code "0004"` (B `confserver.py:669-676`). | HA persists `AccountCredentials` and retries them first on every start and refresh (authentication.py:532-540; HA `controller.py:76-80`). The fallback to password login works, but each time the client logs `ERROR "call to … failed with …"` (authentication.py:227). **INFERRED**. | Cosmetic |
| 8 | **Empty `nick`** | New robots are stored with `nick = ""` (B `models.py:12-18`, `db.py:342-358`). | HA sets the device name only from a truthy `nick` (HA `entity.py:55-56`), so the device is unnamed until `SetDeviceNick` is called. Defaulting `nick` to the product name would help. **INFERRED**. | Cosmetic |
| 9 | **`deviceName` for unknown classes** | `bot_toEcoVacsHome_JSON` returns `None` for classes missing from Bumper's 2021 product map (B `db.py:374-397`), so such a robot appears only in `GetDeviceList`, without `deviceName`. | For a class deebot-client does not know, HA indexes `device_config["deviceName"]` (HA `controller.py:144`) → `KeyError` → the config entry fails for all robots. Not an issue for `lhbd50`/`ucn2xe` (present on both sides). **INFERRED**. | None for T9+; latent for others |
| 10 | **MQTT is TLS-only with a private CA** | Only the TLS listener is bound (B `mqttserver.py:259-266`). | `mqtt://` cannot be used; `mqtts://` needs verification disabled in HA, an option that only appears after a first failed attempt (HA `config_flow.py:278-281`). | Setup friction only |
| 11 | **HTTPS REST with a private CA** | 443 serves Bumper's own certificate; 8007 is plain HTTP (B `__init__.py:250-252, 275-276`). | HA uses its shared verifying aiohttp session and offers no REST verification switch (HA `config_flow.py:167`, `controller.py:67`); use `http://HOST:8007`. | Setup friction only |
| 12 | **`common/getConfig`** | Returns `"value": "Y"` for every requested key (B `…_v1_private_common.py:116-133`). | The client's device-verification path needs `PUBLIC.KEY.CONFIG` to be a JSON string with a base64 DER `publicKey` (authentication.py:281-318); `"Y"` would raise `AuthenticationError("Invalid Ecovacs public key")`. Unreachable while login returns `0000`. | None today |
| 13 | **Capability gaps are upstream, not in Bumper** | — | Auto-empty and air-freshener are missing from deebot-client's `lhbd50` definition (§2.1). Bumper needs nothing for them; raw commands pass through `devmanager.do`. | Informational |

Not a mismatch: Bumper's 10 s relay timeout (B `mqttserver.py:91`) is well inside the client's 60 s HTTP timeout; request ids are matched per response so the client's three parallel commands are safe; minimum TLS version defaults to TLSv1 and up (B `tls.py:40, 58-77`), which includes what a current Python client negotiates.

---

## 9. Home Assistant: self-hosted mode

### 9.1 How it is exposed

**VERIFIED** from HA `dev` unless noted.

- Config flow step `user` asks for **Mode**: `cloud` or `self_hosted` (`const.py:57-61`; `config_flow.py:225-250`). Help text: "Select **Self-hosted** only if you have a working self-hosted instance." (`strings.json`).
  - In HA `dev` this selector is always shown (no advanced-mode check in `config_flow.py`).
  - In `2024.2.0` and `2025.1.0` the step was skipped unless the user had advanced mode enabled: `if not self.show_advanced_options: return await self.async_step_auth()` (`cf_2024.2.0.py:141-142`, `cf_2025.1.0.py:143`). Which release dropped that check is **UNVERIFIED**.
- Step `auth` asks for Username, Password, Country; in self-hosted mode additionally **REST URL** (`override_rest_url`) and **MQTT URL** (`override_mqtt_url`), both required (`config_flow.py:258-277`).
- **Verify MQTT SSL certificate** (`verify_mqtt_certificate`, default true) is added to the form **only when the previous submit produced errors** (`config_flow.py:278-281`). When false and an MQTT URL is set, HA passes `get_default_no_verify_context()` as `ssl_context` (`config_flow.py:117-119`; `controller.py:89-92`).
- Validation: REST URL scheme must be `http` or `https`; MQTT URL scheme `mqtt` or `mqtts`; both must be syntactically valid URLs (`config_flow.py:51-63, 75-82`). Then HA runs `authenticator.authenticate()` (the three login requests) and `MqttClient.verify_config()` (connect and disconnect) (`config_flow.py:87-104, 131-145`). An MQTT failure is reported on the MQTT URL field as "cannot connect".
- Client device id: in self-hosted mode `HA-{slugify(location name)}` (e.g. `HA-home`), persisted in the entry (`util.py:23-34`; `config_flow.py:164, 210`). It appears as `{deviceId}` in the login path, as `resource` in `loginByItToken` and in the MQTT client id `…@ecouser/HA-home`.
- Uniqueness: a second entry with the same username is refused (`config_flow.py:304`). The entry title is the username.
- No REST certificate option exists; HA uses `aiohttp_client.async_get_clientsession(hass)` (`config_flow.py:167`; `controller.py:67`).
- Username/password: sent as typed (password md5-hashed). The form field is a plain text selector; no e-mail format check is done in `dev` (`config_flow.py:259-261`).

### 9.2 Documented settings (HA-doc lines 135-147, verbatim)

> - `Username`: Enter the email address configured in your instance. If authentication is disabled, you can enter any valid email address.
> - `Password`: Enter the password configured in your instance. If authentication is disabled, you can enter any string (series of characters).
> - `REST URL`: http://`SELF_HOSTED_INSTANCE`:8007
> - `MQTT URL`: mqtts://`SELF_HOSTED_INSTANCE`:8883
> - `Verify MQTT SSL certificate`: disabled
>
> The above configuration is based on the information from Bumper's documentation.

### 9.3 Setup steps against Bumper

1. Have the T9+ connected to Bumper's MQTT broker first, so it exists in Bumper's `bots` table with `class = lhbd50`, `company = eco-ng` (B `mqttserver.py:389-403`).
2. HA → Settings → Devices & services → Add integration → Ecovacs → Mode **Self-hosted** (on older HA releases enable "Advanced mode" in the user profile first).
3. Username: any string not already used by another Ecovacs entry; password: anything (Bumper `use_auth = False`); country: any — it only shapes the login path.
4. REST URL `http://<bumper>:8007` (bare origin, no path). MQTT URL `mqtts://<bumper>:8883`.
5. The first submit fails on the MQTT URL (certificate from Bumper's private CA). The form now shows **Verify MQTT SSL certificate**; untick it and submit again.
6. HA then calls `get_devices()`; the T9+ is instantiated from `deebot_client/hardware/lhbd50.py`, subscribed on MQTT, and the entities of §2.2 appear.

### 9.4 Constraints

- The HA host must reach Bumper on 8007 (HTTP) and 8883 (TLS).
- Alternative for REST: `https://<bumper>:443` works only if HA's Python trust store trusts Bumper's CA and the certificate matches the host name. **INFERRED**.
- Without overrides ("cloud" mode plus DNS redirection) the client would still target port 443 for MQTT and verified HTTPS for REST (§3.3, §4.1), which Bumper's layout (MQTT on 8883, private CA) does not satisfy. **INFERRED**.
- A robot whose class has no hardware module is only logged as unsupported; see §8.2 #9 for the related crash risk.
- Expect no auto-empty or air-freshener entities for the T9+ (§2.1), and no clean-log data until §8.2 #1 is addressed.

---

## 10. Open questions (not answerable from these sources)

| Question | Why it matters |
|---|---|
| Does T9+ firmware answer `getAutoEmpty` / `setAutoEmpty` / `stationAction` / `getStationState`, and `getLifeSpan` with `dustBag` or `dModule`? | Needed before proposing an upstream `lhbd50`-specific capability file; Bumper only relays. |
| Does the T9+ prefer `clean_V2` / `getCleanInfo_V2` over the V1 names deebot-client sends? | deebot-client sends V1 for the whole T8/T9 group, which suggests V1 is accepted; not proven here for this firmware. |
| Which ATR names and how often does the T9+ push (`onPos`, `onMapTrace`, `onMinorMap`, `onEvt`, `onFwBuryPoint-*`, …)? | Determines broker load and which state updates arrive without polling. |
| Does the T9+ ignore the XML `GetCleanLogs` p2p command, or reply with an error payload? | Decides whether §8.2 #1 costs a full 10 s every time. |
| Is deebot-client HEAD the same code as the `18.7.0` HA pins? | Line numbers and new features (account-credential renewal, device verification) may differ in the released version. |
