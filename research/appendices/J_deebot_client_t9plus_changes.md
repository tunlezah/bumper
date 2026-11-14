# J — Client-side changes for the DEEBOT T9+: auto-empty station, air freshener, mopping

> **Appendix to `research.md`** (second research pass, 2026-11-14). Summary and work packages are in `research.md` section 16; this file holds the evidence. Research only: `third_party/deebot-client/` is an unmodified copy of deebot-client 18.7.0, and nothing in this repository's code was changed. The candidate definition below was built and exercised in a scratch area, not in the repository.

## 0. Scope, sources, labels

Question: what has to change **on the client side** so that a T9+ driven through Bumper from Home Assistant gets its auto-empty station, its air freshener and its full mopping controls.

Bumper itself needs no change for any of this: it relays commands and broadcasts without interpreting them (`research.md` sections 5 and 7).

| Tag | Source | Revision |
|---|---|---|
| **DC** | `third_party/deebot-client/` in this repository | release 18.7.0, commit `4ffed40` |
| **HA** | Home Assistant `core`, branch `dev`, `homeassistant/components/ecovacs/` | fetched 2026-11-14; pins `deebot-client==18.7.0` |
| **EDJS** | `mrbungle64/ecovacs-deebot.js`, `library/950type/` | clone of 2026-11-14 |

Labels: **Verified** (read at the cited location, or executed in the scratch area), **Reported** (owner or maintainer statement), **Inferred**, **Unknown** (needs a real T9+).

Upstream moved 20-odd commits past 18.7.0 by 2026-11-08; none touches station, water, life-span or T9-family files (Verified by `git diff --stat 18.7.0 HEAD -- deebot_client`).

## 1. How the client models a robot

Three layers decide what a user sees:

1. **Hardware definition** — one Python module per device class in DC `deebot_client/hardware/`. `get_static_device_info(class_)` imports `deebot_client.hardware.<class>` and calls its `get_device_info()` (DC `hardware/__init__.py:36-47`). An unknown class has no module and the device is "not supported".
2. **Capabilities** — the module returns a `Capabilities` object (DC `capabilities.py:262-298`): which events exist, which commands refresh them, which commands set them. Optional parts are `None`.
3. **Home Assistant entities** — each HA platform has a list of entity descriptions with a `capability_fn`; an entity is created only when that function returns a capability (HA `switch.py`, `select.py`, `sensor.py`, `button.py`, `binary_sensor.py`).

So a feature appears in Home Assistant when (a) the library has a command and event for it, (b) the class's hardware module declares it, and (c) HA has an entity description for that capability. A change can be needed at one, two or all three layers.

Most hardware modules are symbolic links to a shared file. In the source tree (Verified, `ls -la`):

| Class | Product | Resolves to | Title of that file |
|---|---|---|---|
| `lhbd50` | DEEBOT T9+ | `um2ywg.py` → `x5d34r.py` | "DEEBOT OZMO T8 AIVI Capabilities." |
| `um2ywg` | DEEBOT T9+ | `x5d34r.py` | same |
| `ucn2xe`, `ipohi5` | DEEBOT T9 | `x5d34r.py` | same |
| `659yh8` | DEEBOT T9 AIVI | `x5d34r.py` | same |
| `626v6g` | DEEBOT TEO+ (Costco T9+) | `p95mgv.py` | "Deebot T10 PLUS Capabilities." |

In an installed wheel the links are ordinary files (Verified in the 18.7.0 wheel from PyPI: `lhbd50.py`, `um2ywg.py` and `x5d34r.py` are three identical regular files). Replacing one file there affects one class.

## 2. What a T9+ gets today

From DC `hardware/x5d34r.py` (212 lines; Verified):

| Feature area | Declared for the T9 family today | Home Assistant result |
|---|---|---|
| Water flow level | `water.amount` with LOW, MEDIUM, HIGH, ULTRAHIGH (`getWaterInfo` / `setWaterInfo`) | "Water flow level" select |
| Mop plate | `water.mop_attached` | "Mop attached" binary sensor |
| No-mop zones | map subsets of type `mw` are fetched and drawn (DC `events/map.py:82`) | shown on the map image |
| Life spans | BRUSH, FILTER, SIDE_BRUSH, UNIT_CARE | four sensors and reset buttons |
| Station | not declared (`station` is `None`) | nothing |
| Air freshener | not declared | nothing |
| Scrubbing pattern | not declared; no capability exists for it in the library at all | nothing |

So **mopping already works at the basic level** (flow level, mop detection, no-mop zones). What is missing for mopping is the OZMO Pro scrubbing pattern. The station and the air freshener are missing entirely.

## 3. Auto-empty station

### 3.1 What the library and HA already have

| Piece | Location | Notes |
|---|---|---|
| `CapabilityStation` with three **mandatory** fields: `action`, `auto_empty`, `state` | DC `capabilities.py:235-244` | No field is optional |
| `GetAutoEmpty` (`getAutoEmpty`), `SetAutoEmpty` (`setAutoEmpty` with `enable` and/or `frequency`) | DC `commands/json/auto_empty.py` | No `act` parameter |
| `OnAutoEmpty` handler: reads `data["enable"]` (required) and optional `frequency` (`10`, `15`, `25`, `auto`, `smart`) | DC `messages/json/auto_empty.py:28-30` | A `status` field is ignored |
| `StationAction` command: `stationAction` with `{"act": 1, "type": <n>}`; types EMPTY_DUSTBIN 1, DRY_MOP 2, CLEAN_BASE 3, WASH_MOP 4 | DC `commands/json/station_action.py`, `commands/__init__.py:33-39` | |
| `GetStationState` (`getStationState`) → IDLE, EMPTYING_DUSTBIN, WASHING_MOP, DRYING_MOP | DC `commands/json/station_state.py`, `messages/json/station_state.py` | |
| HA switch "Auto-empty" | HA `switch.py:117-122` | created when `caps.station` is set; calls `auto_empty.set(enabled, None)` |
| HA select "Auto-empty frequency" | HA `select.py:65-72` | created when `caps.station` is set; options come from `auto_empty.types` |
| HA sensor "Station state" | HA `sensor.py:193-200` | created when `caps.station` is set |
| HA button "Empty dustbin" | HA `button.py:100-108`, `const.py` `SUPPORTED_STATION_ACTIONS` | created when EMPTY_DUSTBIN is in `station.action.types` |

Every station model in DC 18.7.0 (23 real files, T10 PLUS through T90 PRO OMNI) uses `stationAction` for "empty now". For state, 17 use `getStationState` and six newer ones use `getWorkState` (Verified by grep). No model sends "empty now" through `setAutoEmpty`, and none declares auto-empty without an action and a state.

### 3.2 What T8+/T9+ firmware is reported to speak

From EDJS `library/950type/command.js` and `vacBot.js` (Verified in its code; behaviour on robots Reported):

| Function | Wire command | Payload | EDJS source |
|---|---|---|---|
| Read auto-empty | `getAutoEmpty` | reply `enable`, optional `status` | `command.js:919-923`, `vacBot.js:676-685` |
| Switch auto-empty | `setAutoEmpty` | `{"enable": 0\|1}` | `command.js:930-936` |
| Empty now, all models except T20 and X2 | `setAutoEmpty` | `{"act": "start"}` | `command.js:943-949`, `vacBot.js:1805-1811` |
| Empty now, T20 and X2 | `stationAction` | `{"act": 1, "type": 1}` | `command.js:956-963` |

`status` values per an EDJS code comment: 0 disabled, 1 enabled, 2 dust bag not full, 5 dust bag needs changing. ioBroker 1.3.4 added these controls "for the auto-empty station (e.g. T8+ and T9+)" and a T8+ owner confirmed them (Reported, appendix H section 3).

**The mismatch:** the library's only "empty now" is `stationAction`; T8+/T9+ firmware is reported to want `setAutoEmpty` with `{"act": "start"}`. Whether T9+ firmware also answers `stationAction` and `getStationState` is Unknown. The Costco variant `626v6g` is already mapped to the T10 PLUS file, which assumes it does; nobody has confirmed that mapping on a robot.

### 3.3 Changes needed

| Layer | Change | Depends on capture? |
|---|---|---|
| Hardware file | Give `lhbd50` its own module (replace the link) and link `um2ywg` to it. Declare `station=CapabilityStation(…)` | Which commands to declare: yes |
| Library, new command | An "empty dustbin" execute command that sends `setAutoEmpty` `{"act": "start"}` and takes a `StationAction` argument, so it fits `CapabilityExecuteTypes[StationAction]` unchanged. It must not be registered for p2p handling under the name `setAutoEmpty` (the existing `SetAutoEmpty` is not either) | Confirm the payload |
| Library, capability shape | `CapabilityStation.state` is mandatory. If the firmware has no `getStationState`, either declare it with an empty refresh list (works today; the HA sensor then stays "unknown" unless the robot pushes `onStationState`), or make `state` optional in the library and guard it in HA | Yes |
| Library, capability shape | `auto_empty` must be a `CapabilitySetTypes` with a `types` tuple. If the firmware has no frequency setting, an empty tuple works but HA then creates a frequency select with no options. Clean fix: let HA skip the select when `types` is empty, or allow a plain enable capability | Yes |
| Library, message | Optionally parse `status` from `getAutoEmpty` / `onAutoEmpty` into the event (new field) so "dust bag full" can be shown. `OnAutoEmpty` raises `KeyError` if `enable` is absent (Verified by running it), so check what the robot's unsolicited `onAutoEmpty` contains | Yes |
| HA | None for switch and button if the existing capability shape is reused. A small change to hide the empty select; a new binary sensor if "dust bag full" is added (description, translation, icon, snapshot tests) | |
| T9 without the "+" (`ucn2xe`, `ipohi5`) | The station is an optional accessory. Declaring the station for these classes creates entities that do nothing for owners without one. Upstream decision; EDJS marks them "station optional" | |

If the capture shows the T9+ answers `stationAction` and `getStationState` exactly like a T10 PLUS, the station block can be copied from DC `p95mgv.py:220-236` with no new command. Do **not** simply link `lhbd50` to `p95mgv.py`: that file also switches to `getMapSet_V2`, drops clean logs, and adds OTA, efficiency mode and voice assistant (Verified by diff), none of which is established for T9 firmware.

## 4. Air freshener

### 4.1 Consumable life span: a hardware-file change only

- The enum value exists: `LifeSpan.AIR_FRESHENER = "dModule"` (DC `events/__init__.py:137`), with a parsing test (DC `tests/commands/json/test_life_span.py:29, 76`).
- No hardware file in 18.7.0 uses it (Verified by grep).
- HA already supports it: `LifeSpan.AIR_FRESHENER` is in `SUPPORTED_LIFESPANS` (HA `const.py`), and the translations "Air freshener lifespan" and "Reset air freshener lifespan" exist (HA `strings.json`).

So adding `LifeSpan.AIR_FRESHENER` to the `types` tuple and to the `GetLifeSpan([...])` list in the T9 hardware file is enough for a sensor and a reset button to appear, with no library or HA change.

Wire: `getLifeSpan` with body data `["brush","heap","sideBrush","unitCare","dModule"]`; reply is a list of `{type, left, total}`; reset is `resetLifeSpan` `{"type": "dModule"}`. EDJS requests `dModule` for T9 models and ioBroker 1.4.13 added the component (Reported).

Unknown: whether a T9+ answers when `dModule` is in the list, and whether a robot with no capsule inserted returns `total: 0` (the library raises `ValueError("total not positive!")` for that, DC `commands/json/life_span.py:52-53`, which would fail the whole life-span refresh).

### 4.2 On/off switch: the command is not known

- No library knows a get or set command for the air freshener. EDJS observes the state only as `aromamode` (0 or 1) inside the firmware telemetry broadcast `onFwBuryPoint-bd_setting` (EDJS `ecovacsMQTT_JSON.js:1030-1033`); its maintainer has an open issue for the command name (ecovacs-deebot.js issue 283, Reported).
- EDJS has a handler for a message named `DModule` carrying `enabled` and `status`, commented "Air Freshener module (T9 AIVI)" (`ecovacsMQTT_JSON.js:311-316`). That suggests the firmware has `getDModule` / `onDModule`, and by Ecovacs naming convention possibly `setDModule`. This is a hypothesis, not a finding.
- DC drops every `onFwBuryPoint-*` message as unknown (no handler; DC `messages/__init__.py:55`), so today it cannot even read the state.

Changes, once the command is known from a capture:

| Layer | Change |
|---|---|
| Library | A get/set pair modelled on an existing enable command (for example DC `commands/json/sweep_mode.py`, 23 lines: `GetEnableCommand` / `SetEnableCommand` with a `_field_name`); a new event; registration in `commands/json/__init__.py` and `messages/json/__init__.py`; a new optional field on `CapabilitySettings` (DC `capabilities.py:205-231`); tests in `tests/commands/json/` |
| Hardware file | Declare the capability for the T9-family classes |
| HA | A new switch entity description, translation key and icon, plus snapshot tests. This is a Home Assistant core pull request and must follow a deebot-client release |
| Fallback if no set command exists | A read-only state from `onFwBuryPoint-bd_setting` (`aromamode`): needs a new message handler in the library and a binary sensor in HA |

## 5. Mopping

### 5.1 Scrubbing pattern (OZMO Pro)

- Wire: `getWaterInfo` replies may carry `sweepType` (1 quick scrubbing, 2 deep scrubbing) and `type` (1 regular plate, 2 OZMO Pro) next to `amount` and `enable`; `setWaterInfo` accepts `sweepType` with `amount` (EDJS `vacBot.js:429-443`, `command.js:468-482`, comment "e.g. OZMO T8 AIVI").
- The library half exists: `GetWaterInfo` raises `WaterSweepTypeEvent` when `sweepType` is present (DC `commands/json/water_info.py:48-49`), and `SetWaterInfo` takes `sweep_type` (lines 64, 87-90). Verified by running the handler on `{"amount":2,"enable":1,"type":2,"sweepType":2}`: it raised a water-amount, a mop-attached and a `WaterSweepTypeEvent(DEEP)` event.
- **No capability carries it.** `CapabilityWater` has only `amount` and `mop_attached` (DC `capabilities.py:248-259`), no hardware file references the sweep-type event, and HA has no entity for it (Verified by grep in both).
- `type` (plate kind) is not parsed by the library at all.

Changes:

| Layer | Change |
|---|---|
| Library | Add an optional `sweep_type` field to `CapabilityWater` (a `CapabilitySetTypes` over `SweepType.STANDARD`, `SweepType.DEEP`). Setting needs care: `SetWaterInfo` refuses a call without `amount` or `custom_amount` (lines 84-85), so either relax that for a sweep-type-only call, if the firmware accepts one, or have the setter resend the last known amount. Update the capability-extraction test |
| Hardware file | Declare it for classes whose firmware reports `sweepType` |
| HA | A new select entity ("Scrubbing pattern"), translations, icon, tests |
| Optional | Parse `type` into a new event and expose the plate kind as a diagnostic sensor |

Unknown: whether T9+ firmware (OZMO Pro 2.0) reports and accepts `sweepType`. One `getWaterInfo` reply with the OZMO Pro plate attached settles it.

### 5.2 Not applicable to the T9+

"Mop-only" mode (`getSweepMode`, DC `commands/json/sweep_mode.py`), work modes (vacuum, mop, vacuum then mop), mop wash interval, mop drying and round-mop life span belong to later models with washing stations. They are in the library for those models and should not be declared for the T9 family.

## 6. A candidate T9+ definition, and what it produces

To check that the outline holds together, a candidate `lhbd50.py` was generated from `x5d34r.py` in a scratch area and loaded into the PyPI build of deebot-client 18.7.0 (Python 3.14.6) through a path overlay. It is **not** in this repository as code; this is the complete difference from `x5d34r.py`:

```diff
-"""DEEBOT OZMO T8 AIVI Capabilities."""
+"""DEEBOT T9+ Capabilities (candidate, research only)."""
@@ imports from deebot_client.capabilities
     CapabilityExecute,
+    CapabilityExecuteTypes,
     CapabilitySetTypes,
+    CapabilityStation,
     CapabilityStats,
@@ further imports
+from deebot_client.commands import StationAction
+from deebot_client.commands.json.auto_empty import GetAutoEmpty, SetAutoEmpty
+from deebot_client.commands.json.common import ExecuteCommand
     StateEvent,
+    StationEvent,
     VolumeEvent,
+    auto_empty,
     water_info,
@@ before get_device_info()
+class EmptyDustbinViaAutoEmpty(ExecuteCommand):
+    """Start the Auto-Empty Station the way T8+/T9+ firmware is reported to accept it."""
+
+    NAME = "setAutoEmpty"
+
+    def __init__(self, action: StationAction) -> None:
+        if action is not StationAction.EMPTY_DUSTBIN:
+            raise ValueError(f"Unsupported station action: {action}")
+        super().__init__({"act": "start"})
@@ life_span types and GetLifeSpan list (both places)
                     LifeSpan.UNIT_CARE,
+                    LifeSpan.AIR_FRESHENER,
@@ after state=…
+            station=CapabilityStation(
+                action=CapabilityExecuteTypes(
+                    EmptyDustbinViaAutoEmpty, types=(StationAction.EMPTY_DUSTBIN,)
+                ),
+                auto_empty=CapabilitySetTypes(
+                    event=auto_empty.AutoEmptyEvent,
+                    get=[GetAutoEmpty()],
+                    set=SetAutoEmpty,
+                    types=(),
+                ),
+                state=CapabilityEvent(StationEvent, []),
+            ),
```

Results (Verified by execution in the scratch area):

| Check | Result |
|---|---|
| Module loads through `hardware.get_static_device_info("lhbd50")` | yes |
| Other classes unaffected | `um2ywg`, `ucn2xe`: still no station, four life spans. `626v6g`: T10-style station as before |
| Life-span refresh command | `getLifeSpan` with `["brush","heap","sideBrush","unitCare","dModule"]` |
| "Empty now" command | `setAutoEmpty` with `{"act": "start"}` |
| Auto-empty switch on / off | `setAutoEmpty` `{"enable": 1}` / `{"enable": 0}` |
| `getAutoEmpty` reply `{"enable":1,"status":2}` | `AutoEmptyEvent(enabled=True, frequency=None)`; `status` ignored |
| `getAutoEmpty` reply without `enable` | raises `KeyError: 'enable'` |
| `getLifeSpan` reply containing `dModule` | `LifeSpanEvent(AIR_FRESHENER, 83.33 %, 3000)` |
| Entities HA would create, evaluating HA's own `capability_fn` conditions | Auto-empty switch; "Empty dustbin" button; Station state sensor (no refresh command, so "unknown" until a push arrives); Auto-empty frequency select **with no options**; Air freshener lifespan sensor and reset button; everything a T9+ has today |

What this shows: the station switch, the "empty now" button and the air-freshener consumable can be had with **one hardware file**, no change to the library core and none to Home Assistant, provided the firmware speaks what EDJS says it does. The empty select and the idle state sensor are the visible rough edges that the library and HA changes in section 3.3 remove.

What it does not show: anything about real firmware. No command was sent to a robot.

Because the candidate keeps its one new command class inside the hardware module, it is a single self-contained file.

## 7. Finding the unknowns on a real robot

### 7.1 While the robot is still on the Ecovacs cloud (best for command discovery)

The client subscribes to `iot/p2p/+/+/+/+/{did}/{class}/{resource}/q/+/j`, so it overhears commands the official app sends to the robot (DC `mqtt_client.py:37-49`). For a command it does not model it logs, at debug level, `Command <name> does not support p2p handling (yet)` (DC `mqtt_client.py:298-300`). The name is logged; the payload is not.

1. Run Home Assistant's Ecovacs integration in normal cloud mode with debug logging for `deebot_client`.
2. In the official app, toggle the air freshener, change the scrubbing pattern, press "empty now", change the auto-empty setting.
3. Read the command names from the log.
4. For the payloads, subscribe to the same topic with any MQTT client using the credentials the library uses (DC `mqtt_client.py:180-185`: client id `{user_id}@ecouser/{device_id}`, username the user id, password the portal token), or raise the library's logging around `_handle_p2p`.

This is the only route to the air-freshener command, because the official app does not work against Bumper.

### 7.2 Once on Bumper

Bumper logs every relayed message with topic and payload at debug level (logger `helperbot`, `bumper/mqttserver.py:497-535`). With Home Assistant's `vacuum.send_command` (it sends any command name and arguments through the same relay), try and record each reply's `body.code` and `body.data`:

| Probe | Question it answers |
|---|---|
| `getWaterInfo` (OZMO Pro plate attached) | Are `sweepType` and `type` present? |
| `setWaterInfo` `{"amount": 2, "sweepType": 2}`; then `{"sweepType": 1}` alone | Is the pattern settable, and without `amount`? |
| `getAutoEmpty` | Fields: `enable`, `status`, `frequency`? |
| `setAutoEmpty` `{"enable": 1}`; `{"act": "start"}`; `{"enable": 1, "frequency": "auto"}` | Switch, empty-now, and whether frequency exists |
| `stationAction` `{"act": 1, "type": 1}`; `getStationState` | Does T9 firmware speak the T10-style station commands? |
| `getLifeSpan` `["dModule"]`; then all five; `["dustBag"]` | Air-freshener and dust-bag consumables; behaviour with no capsule |
| `resetLifeSpan` `{"type": "dModule"}` | Reset works |
| `getDModule`; `setDModule` `{"enable": 1}` | The air-freshener hypothesis of section 4.2 |
| Watch `iot/atr/onAutoEmpty`, `onStationState`, `onFwBuryPoint-bd_setting`, `onWaterInfo` in Bumper's log during a clean and an empty cycle | What the robot pushes unprompted, and the exact shape of `onAutoEmpty` |

## 8. Getting a change into use

### 8.1 Upstream (the durable route)

deebot-client is "contribution only": its maintainers review pull requests but do not take feature requests (DC `README.md`). A T9+ contribution would contain:

1. `deebot_client/hardware/lhbd50.py` as a real file, `um2ywg.py` linked to it; a decision on `ucn2xe`, `ipohi5`, `659yh8` and on correcting `626v6g`.
2. Any new command, message and event modules, registered in `commands/json/__init__.py` and `messages/json/__init__.py`.
3. Any capability-shape change in `capabilities.py`.
4. Tests: a case in `tests/hardware/test_init.py` (`test_capabilities_event_extraction`, line 252; `test_all_models_loaded`, line 265, already checks every file loads); command tests under `tests/commands/json/` in the style of `test_auto_empty.py`.
5. Evidence from a real robot. The prior T9+ pull request (632, December 2024) was merged on its author's statement that the T8 AIVI command set works (Reported).

Development needs Python 3.14 and a Rust toolchain (`maturin` build; DC `pyproject.toml`, `rust-toolchain.toml`). The copy in `third_party/` is for reading; build from a clone of upstream.

Then: a deebot-client release; a Home Assistant core pull request bumping the pinned version (the usual way new models reach HA); and, for anything that needs new entities (scrubbing pattern, air-freshener switch, dust-bag-full, hiding the empty select), a Home Assistant core pull request with entity descriptions, `strings.json`, `icons.json` and snapshot tests.

### 8.2 Interim, on one's own installation

- Replace `deebot_client/hardware/lhbd50.py` (or `um2ywg.py`) in the Python environment Home Assistant runs in with a self-contained candidate file. It is a regular file there. A Home Assistant update reinstalls the package and removes the change, so it has to be reapplied each time. Location inside the Home Assistant container is its `site-packages` directory (Inferred; not checked on a running installation).
- Features that need new Home Assistant entities cannot be had this way; they need a custom copy of the integration.
- Without any file change, `vacuum.send_command` already reaches every command above through Bumper. Scripts or automations can call `setAutoEmpty` with `{"act": "start"}` today.

## 9. What this means for Bumper

Nothing to implement. Two things to keep in mind:

- The test fake robot (`research.md` section 11.2) should answer `getAutoEmpty`, `setAutoEmpty`, `getLifeSpan` with `dModule`, and `getWaterInfo` with `sweepType`, so an end-to-end test covers these paths once a client declares them.
- Heavier use of `setAutoEmpty` and telemetry broadcasts does not change the relay requirements in `research.md` section 9.

## 10. Open questions

1. Does T9+ firmware accept `setAutoEmpty` `{"act": "start"}`, `stationAction`, or both? Does it answer `getStationState`?
2. Does it have an auto-empty frequency?
3. What does its unsolicited `onAutoEmpty` contain, and does it always include `enable`?
4. The air-freshener command names and payloads.
5. Does it report and accept `sweepType`? Can it be set without `amount`?
6. Does `getLifeSpan` with `dModule` succeed, and what comes back with no capsule?
7. Do `lhbd50` and `um2ywg` behave identically? Is `626v6g` really T10-like?
8. Would upstream accept station entities for the T9 classes where the station is optional?
