# E — ecovacs-deebot.js / ioBroker.ecovacs-deebot / legacy Python clients as a second source for the DEEBOT T9+ (`lhbd50`) protocol and cloud contract

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Research only. Nothing under `/home/user/bumper` was modified. Cloned sources were read, never executed.

## 0. Sources, revisions, conventions

| Tag used below | What | Absolute path | Revision |
|---|---|---|---|
| **EDJS-M** | `mrbungle64/ecovacs-deebot.js`, branch `origin/master` (the 0.9.x line, `package.json` version `0.9.6-beta.14`) — read-only `git archive` extract of the clone | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/E_work/edjs-master/` | `dfc8dc1` (2026-04-26) |
| **EDJS-A** | same repo, default branch `1.0.0-alpha.0` (the MQTT/JSON-only refactor, version `1.0.0-alpha.23`) — the checked-out working tree of the clone | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/ecovacs-deebot-js/` | `f1ae56e` (2026-07-19) |
| **IOB** | `mrbungle64/ioBroker.ecovacs-deebot` v`1.4.16-alpha.7`; depends on `ecovacs-deebot` **`0.9.6-beta.12`** (`package.json`) i.e. the EDJS-M code line | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/iobroker-ecovacs/` | `9ff88d5` (2026-04-10) |
| **OZMO** | `Ligio/ozmo` | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/ozmo/` | `48330e7` |
| **SUCKS** | `wpietri/sucks` | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/sucks/` | `c8fcc2a` |
| **DHA** | `And3rsL/Deebot-for-Home-Assistant` | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/deebot-ha/` | `1dff3fd` (2021-11-18) |
| **D4HA** | `DeebotUniverse/Deebot-4-Home-Assistant` | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/deebot-4-ha/` | `2e91821` (2024-04-03) |
| **DOZ** | first commit of the `deebotozmo` library (history of `DeebotUniverse/client.py`, fetched as a blob-less bare clone), file `deebotozmo/__init__.py` extracted to `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/E_work/deebotozmo/init_fae068a.py` | (bare clone: `.../scratchpad/E_work/clientpy-bare.git`) | `fae068a` (2020-02-03) |
| **BUMPER** | project under research | `/home/user/bumper/` | `f3115b9` |

Why two EDJS branches matter: the ioBroker adapter (and everything published on npm as `latest`/`beta` today) runs the **EDJS-M** code; **EDJS-A** is the upcoming 1.0.0 refactor (same wire protocol, different internal layout — there is no `library/950type/` directory any more; `library/models.js`, `library/productIotMap.json`, `docs/SUPPORT_TIER.md`, `scratch/sixty_plus_groups.md` exist only on EDJS-A). Where the task named files that only exist on one branch, both are covered.

Claim status: **[V]** VERIFIED (read in the cited file/line), **[I]** INFERRED (logical consequence of verified code, not observed on a device or stated by the authors), **[U]** UNVERIFIED (not confirmed by any source read; flagged so nobody relies on it).

No T9+ packet capture exists in any of these repos. Everything about *what the robot answers* is what the library **expects**, not an observed T9+ transcript **[V: no fixtures found; tests use synthetic payloads]**.

---

## 1. How the T9 family is described

### 1.1 T9-family device classes known to these projects

| Class | Marketing name | PIM `model` | PIM `UILogicId` | In EDJS-M `models.js` | In EDJS-A `models.js` | In EDJS-A `productIotMap.json` | In IOB `deebotModel.js` | In BUMPER `models.py` |
|---|---|---|---|---|---|---|---|---|
| `ucn2xe` | DEEBOT T9 | `DEEBOT_OZMO_T9` | `T9_PRO_G` | yes (base entry) L373-390 | yes L792-797 | yes L5799 | yes L453 | yes L1491 |
| `ipohi5` | DEEBOT T9 | `T9_ECO_INT` | `T9_PRO_G` | yes (link→`ucn2xe`) L391-394 | yes L798-803 | yes L3675 | yes L457 | not checked |
| **`lhbd50`** | **DEEBOT T9+** | `DEEBOT_OZMO_T9PLUS` | `T9_PRO_G` | yes (link→`ucn2xe`) L395-398 | yes L810-815 | yes L4125 | yes L461 | yes L1472 |
| `um2ywg` | DEEBOT T9+ | `T9_PLUS_ECO_INT` | `T9_PRO_G` | yes (link→`ucn2xe`) L399-402 | yes L816-821 | yes L5907 | yes L465 | not checked |
| `659yh8` | DEEBOT T9 AIVI | `T9_AIVI_INT` | `T9_AF_G` | yes (link→`8kwdb4`) L420-423 | yes L804-809 | yes L1371 | yes L473 | not checked |
| `8kwdb4` | DEEBOT T9 AIVI ("Chinese version from AliExpress", commit `a02b73f`) | — | — | yes (base entry) L403-419 | **no** | **no** | yes L469 | not checked |
| `kw9ayx` | DEEBOT T9 AIVI Plus | — | — | yes (link→`8kwdb4`) L424-427 | **no** | **no** | yes L477 | not checked |
| `626v6g` | DEEBOT TEO+ (PIM model `T9_PLUS_COSTCO`) | `T9_PLUS_COSTCO` | `T9_PRO_G` | yes, but linked to **T10 PLUS** `rss8xk` L1280-1283 | yes, typed **`T10`** L828-833 | yes L1281 | not checked | not checked |

All rows **[V]**. Line numbers: EDJS-M `library/models.js`; EDJS-A `library/models.js` and `library/productIotMap.json`; IOB `lib/deebotModel.js`; BUMPER `bumper/models.py`.

Observation **[V]**: every class with `UILogicId` `T9_PRO_G` shares one app UI; the AIVI variant uses `T9_AF_G`. The TEO+ is a T9+ hardware/UI variant by PIM data (`T9_PLUS_COSTCO` / `T9_PRO_G`) but the library types it as T10 — a library classification choice, not PIM data.

### 1.2 EDJS-M (`0.9.6`) model entries — verbatim

`library/models.js:373-427` **[V]**:

```js
    "ucn2xe": {
        "name": "DEEBOT T9",
        "950type": true,
        "950type_V2": true,
        "main_brush": true,
        "side_brush": true,
        "filter": true,
        "unit_care_info": true,
        "air_freshener_info": true,
        "spot_area": true,
        "custom_area": true,
        "mopping_system": true,
        "voice_report": true,
        "auto_empty_station": true,
        "clean_speed": true,
        "map_image_supported": true,
        "type": "T9"
    },
    "ipohi5": {
        "name": "DEEBOT T9",
        "deviceClassLink": "ucn2xe"
    },
    "lhbd50": {
        "name": "DEEBOT T9+",
        "deviceClassLink": "ucn2xe"
    },
    "um2ywg": {
        "name": "DEEBOT T9+",
        "deviceClassLink": "ucn2xe"
    },
    "8kwdb4": {
        "name": "DEEBOT T9 AIVI",
        "950type": true,
        "950type_V2": true,
        "main_brush": true,
        "side_brush": true,
        "filter": true,
        "unit_care_info": true,
        "spot_area": true,
        "custom_area": true,
        "mopping_system": true,
        "voice_report": true,
        "auto_empty_station": true,
        "clean_speed": true,
        "map_image_supported": true,
        "type": "T9"
    },
    "659yh8": {
        "name": "DEEBOT T9 AIVI",
        "deviceClassLink": "8kwdb4"
    },
    "kw9ayx": {
        "name": "DEEBOT T9 AIVI Plus",
        "deviceClassLink": "8kwdb4"
    },
```

Notes **[V]**:
* `deviceClassLink` resolution: a property missing on the entry is read from the linked entry (`library/tools.js:160-172`). So `lhbd50` == `ucn2xe` in every flag; only the name differs. In 0.9.6 the T9 and T9+ are **not** distinguished (both `auto_empty_station: true`).
* There is no `round_mop_info`, no `air_drying`, no `hosted_mode`, no `yiko` on the T9 entries (compare X1 TURBO at L11-30).
* `air_freshener_info: true` is on `ucn2xe` (hence T9/T9+) but **not** on the T9 AIVI base entry `8kwdb4` (commit `572f856`, 2023-02-24 "Improve handling and info about air freshener module" split them this way). The comment in the message handler nevertheless says "Air Freshener module (T9 AIVI)" (`library/950type/ecovacsMQTT_JSON.js:311`). The two statements are inconsistent inside the library; which T9 variants physically accept the module is **[U]** here.

### 1.3 EDJS-A (`1.0.0-alpha.23`) model entries — verbatim

`library/models.js:792-821` **[V]** (inside `exports.KnownDeebotModels`, header comment L66-68: "Known DEEBOT models (bulk of T/N/X series) — Not owned by the maintainer. These are community contributed or based on datasheets."):

```js
    "ucn2xe": {
        "name": "DEEBOT T9",
        "smartType": "MQ_AP",
        "capabilities": ["vacuumBase", "navigationBase", "suctionMaxPlus", "moppingUltraHigh", "stationBaseOptional"],
        "type": "T9"
    },
    "ipohi5": {
        "name": "DEEBOT T9",
        "smartType": "MQ_AP",
        "capabilities": ["vacuumBase", "navigationBase", "suctionMaxPlus", "moppingUltraHigh", "stationBaseOptional"],
        "type": "T9"
    },
    "659yh8": {
        "name": "DEEBOT T9 AIVI",
        "smartType": "MQ_AP",
        "capabilities": ["vacuumBase", "navigationBase", "suctionMaxPlus", "moppingUltraHigh", "stationBaseOptional"],
        "type": "T9"
    },
    "lhbd50": {
        "name": "DEEBOT T9+",
        "smartType": "MQ_AP",
        "capabilities": ["vacuumBase", "navigationBase", "suctionMaxPlus", "PLUS", "moppingUltraHigh"],
        "type": "T9"
    },
    "um2ywg": {
        "name": "DEEBOT T9+",
        "smartType": "MQ_AP",
        "capabilities": ["vacuumBase", "navigationBase", "suctionMaxPlus", "PLUS", "moppingUltraHigh"],
        "type": "T9"
    },
```

and `library/models.js:828-833` **[V]**:

```js
    "626v6g": {
        "name": "DEEBOT TEO+",
        "smartType": "MQ_AP",
        "capabilities": ["vacuumBase", "navigationBase", "suctionMaxPlus", "PLUS", "moppingUltraHigh"],
        "type": "T10"
    },
```

Model type `T9` (`library/modelTypes.js`, block starting "// T9 series. Introduced the air-freshener module") **[V]**:

```js
  "T9": {
    "deviceCategory": "Vacuum Cleaner",
    "V2": true,
    "air_freshener_info": true,
    "unit_care_info": true
  },
```

Capability groups used (`library/capabilityTypes.js`) **[V]**:

```js
    "vacuumBase":      { main_brush: true, side_brush: true, filter: true, voice_report: true, clean_speed: ["QUIET", "NORMAL", "MAX"] },
    "navigationBase":  { spot_area: true, custom_area: true, map_image_supported: true },
    "suctionMaxPlus":  { clean_speed: ["QUIET", "NORMAL", "MAX", "MAX_PLUS"] },
    "moppingUltraHigh":{ water_amount: ["LOW", "MEDIUM", "HIGH", "ULTRAHIGH"] },
    "stationBaseOptional": { auto_empty_station_optional: true },
    "PLUS": { unit_care_info: true, water_amount: ["LOW", "MEDIUM", "HIGH"], round_mop_info: false, air_drying: false, auto_empty_station: true },
```

Resolution order: model-type defaults → capabilities left to right (later wins) → direct model properties (`library/capabilityTypes.js` header; implemented in `library/tools.js:230-298`) **[V]**. The comment on `PLUS` names the T9+ explicitly: "PLUS: models bundled with a pure auto-empty station (dust-bag or bagless PureCyclone). The station ONLY vacuums the dustbin – it does NOT wash or dry mop pads. … Example: N8+, T9+, T10 PLUS, …" **[V]**. The comment on `stationBaseOptional`: "Historically used for T8, N8, T9, T10, N10, N20 series (the "Robot-only + PLUS bundle" model)" **[V]**.

Effective properties derived by hand from the above (not executed) **[I]**:

| Property | `lhbd50` / `um2ywg` (T9+) | `ucn2xe` / `ipohi5` / `659yh8` (T9, T9 AIVI) |
|---|---|---|
| `type` (platform) | `T9` | `T9` |
| `V2` (uses `_V2` commands) | `true` | `true` |
| `950type` (MQTT/JSON) | `true` (`type` ≠ `legacy`; `index.js:888-890`) | `true` |
| `smartType` | `MQ_AP` | `MQ_AP` |
| `main_brush` / `side_brush` / `filter` | `true` | `true` |
| `unit_care_info` | `true` | `true` |
| `air_freshener_info` | `true` | `true` |
| `round_mop_info` | `false` (explicit, from `PLUS`) | unset → `false` |
| `air_drying` | `false` (explicit, from `PLUS`) | unset → `false` |
| `auto_empty_station` | **`true`** | falls back to `auto_empty_station_optional` = `true` (`library/tools.js:288-294`) |
| `spot_area` / `custom_area` / `map_image_supported` | `true` | `true` |
| `clean_speed` | `QUIET, NORMAL, MAX, MAX_PLUS` | same |
| `water_amount` | `LOW, MEDIUM, HIGH, ULTRAHIGH` (`moppingUltraHigh` placed after `PLUS`) | same |
| `voice_report` | `true` | `true` |
| `housekeeper_mode` / `yiko` / `hot_water_washing` | unset (T10+/T20+ only) | unset |

### 1.4 `productIotMap.json` (EDJS-A only) — T9-family entries verbatim

File header **[V]**: the JSON "was sourced from the public bumper repository by MVladislav" (`library/models.js:9-13`, `docs/MODELS.md:106`). 384 entries; entries whose `UILogicId` or `model` contain `T9` are exactly the six below (the `T90 …` SHAKESPEARE entries and `AT90_*` air-quality monitors also match the substring "T9" but are unrelated products) **[V]**.

`library/productIotMap.json:4124-4141` (**`lhbd50`**):

```json
  {
    "classid": "lhbd50",
    "product": {
      "_id": "5f88195e6cf8de0008ed7c11",
      "materialNo": "110-2010-1001",
      "smartType": "MQ_AP",
      "name": "DEEBOT T9+",
      "icon": "603f51243b03f50007b6c2ca",
      "model": "DEEBOT_OZMO_T9PLUS",
      "UILogicId": "T9_PRO_G",
      "ota": true,
      "supportType": {
        "share": true
      },
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f51243b03f50007b6c2ca",
      "status": "valid"
    }
  },
```

`library/productIotMap.json:5799ff` (`ucn2xe`):

```json
{
 "classid": "ucn2xe",
 "product": {
  "_id": "5f8819156cf8de0008ed7c0d",
  "materialNo": "110-2010-0301",
  "smartType": "MQ_AP",
  "name": "DEEBOT T9",
  "icon": "603f510e3b03f50007b6c2c9",
  "model": "DEEBOT_OZMO_T9",
  "UILogicId": "T9_PRO_G",
  "ota": true,
  "supportType": { "share": true },
  "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f510e3b03f50007b6c2c9",
  "status": "valid"
 }
}
```

`library/productIotMap.json:3675ff` (`ipohi5`):

```json
{
 "classid": "ipohi5",
 "product": {
  "_id": "608b98c9d18cbd0008e2fd72",
  "materialNo": "110-2010-0402",
  "smartType": "MQ_AP",
  "name": "DEEBOT T9",
  "icon": "608b98c51269020008a962db",
  "model": "T9_ECO_INT",
  "UILogicId": "T9_PRO_G",
  "ota": true,
  "supportType": { "share": true },
  "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b98c51269020008a962db",
  "status": "valid"
 }
}
```

`library/productIotMap.json:5907ff` (`um2ywg`):

```json
{
 "classid": "um2ywg",
 "product": {
  "_id": "608b9981fc527c00087fddf1",
  "materialNo": "110-2010-1102",
  "smartType": "MQ_AP",
  "name": "DEEBOT T9+",
  "icon": "608b997e17c95b0008ff221f",
  "model": "T9_PLUS_ECO_INT",
  "UILogicId": "T9_PRO_G",
  "ota": true,
  "supportType": { "share": true },
  "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b997e17c95b0008ff221f",
  "status": "valid"
 }
}
```

`library/productIotMap.json:1371ff` (`659yh8`):

```json
{
 "classid": "659yh8",
 "product": {
  "_id": "60361d6134bf63000719d2e1",
  "materialNo": "110-2011-0101",
  "smartType": "MQ_AP",
  "name": "DEEBOT T9 AIVI",
  "icon": "603f5147c8115100083364bc",
  "model": "T9_AIVI_INT",
  "UILogicId": "T9_AF_G",
  "ota": true,
  "supportType": { "share": true },
  "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f5147c8115100083364bc",
  "status": "valid"
 }
}
```

`library/productIotMap.json:1281ff` (`626v6g`):

```json
{
 "classid": "626v6g",
 "product": {
  "_id": "636083207fe5cb0215de8577",
  "materialNo": "110-2010-2202",
  "smartType": "MQ_AP",
  "name": "DEEBOT TEO+",
  "icon": "6363621b7fe5cbdcc1de8582",
  "model": "T9_PLUS_COSTCO",
  "UILogicId": "T9_PRO_G",
  "ota": true,
  "supportType": { "share": true },
  "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/6363621b7fe5cbdcc1de8582",
  "status": "valid"
 }
}
```

(The `lhbd50` block is copied byte-for-byte from the file; the other five were printed through a JSON pretty-printer, so whitespace differs but keys/values/order are verbatim **[V]**.)

Cross-check with BUMPER `bumper/models.py:1471-1489` (`lhbd50`) **[V]**: same `_id`, `materialNo`, `name`, `icon`, `model`, `UILogicId`, `ota`, `iconUrl`. Differences: BUMPER has **no `smartType`** and no `status`, and its `supportType` is the older 4-key form `{"share": True, "tmjl": False, "assistant": True, "alexa": True}` instead of `{"share": true}`.

### 1.5 `scratch/sixty_plus_groups.md` on `lhbd50`

The file is generated output of `scratch/findAllSixtyPlus.js`, which builds a graph over `productIotMap.json` with an edge where `calculateModelSimilarity(a, b) >= 60` (from `library/modelResolver.js`) and prints the connected components (`scratch/findAllSixtyPlus.js:14-58`) **[V]**. `lhbd50` appears once, in `scratch/sixty_plus_groups.md:232-238` **[V]** (verbatim; the bracket text is German: "upper mid-range / performance"):

```
## Group 19: Ecovacs T9 [Obere Mittelklasse / Performance] (T9) (6 models)
- **DEEBOT T9** (Class ID: `ucn2xe` | Model: `DEEBOT_OZMO_T9` | UILogicId: `T9_PRO_G` | SmartType: `MQ_AP`)
- **DEEBOT T9** (Class ID: `ipohi5` | Model: `T9_ECO_INT` | UILogicId: `T9_PRO_G` | SmartType: `MQ_AP`)
- **DEEBOT T9 AIVI** (Class ID: `659yh8` | Model: `T9_AIVI_INT` | UILogicId: `T9_AF_G` | SmartType: `MQ_AP`)
- **DEEBOT T9+** (Class ID: `lhbd50` | Model: `DEEBOT_OZMO_T9PLUS` | UILogicId: `T9_PRO_G` | SmartType: `MQ_AP`)
- **DEEBOT T9+** (Class ID: `um2ywg` | Model: `T9_PLUS_ECO_INT` | UILogicId: `T9_PRO_G` | SmartType: `MQ_AP`)
- **DEEBOT TEO+** (Class ID: `626v6g` | Model: `T9_PLUS_COSTCO` | UILogicId: `T9_PRO_G` | SmartType: `MQ_AP`)
```

Meaning: it says nothing protocol-specific about `lhbd50`; it only states that by PIM-metadata similarity the T9+ belongs to a 6-member family (T9, T9 ECO, T9 AIVI, T9+, T9+ ECO, TEO+) that is separate from the T8 groups (17, 21) and the T10/CURIE group (20). `T9` is also a hard-coded platform keyword in `library/modelResolver.js:15` (`KNOWN_PLATFORMS`) **[V]**.

### 1.6 Support tier

`docs/SUPPORT_TIER.md:133-137` (EDJS-A) **[V]** — columns `Icon | Device Class | Name | Device Type | Type | Support Tier`:

| Device class | Name | Device type | Type | Support tier |
|---|---|---|---|---|
| `ucn2xe` | DEEBOT T9 | Vacuum Cleaner | T9 | 🟡 Community |
| `ipohi5` | DEEBOT T9 | Vacuum Cleaner | T9 | 🟡 Community |
| `659yh8` | DEEBOT T9 AIVI | Vacuum Cleaner | T9 | 🟡 Community |
| **`lhbd50`** | **DEEBOT T9+** | Vacuum Cleaner | T9 | 🟡 Community |
| `um2ywg` | DEEBOT T9+ | Vacuum Cleaner | T9 | 🟡 Community |
| `626v6g` (L59) | DEEBOT TEO+ | Vacuum Cleaner | T10 | 🟡 Community |

Tier meaning (EDJS-M `README.md` "Models & Support Tiers") **[V]**: "🟢 Active — OZMO 920/950, T8 AIVI, X1 Turbo — Owned by maintainer"; "🟡 Community — … "Best effort" via community PRs". The maintainer does not own a T9/T9+; an earlier README revision (commit `f7bf0d5`, 2026-05-03) had listed "OZMO 920/950, T8, T9, N8, X1 series" as "Fully supported (Maintainer owned)" and that was removed in `27d6847` the same day **[V: `git log -S"T9" -- README.md`]**.

### 1.7 ioBroker adapter view

`lib/deebotModel.js:453-480` (IOB) **[V]**: `ucn2xe`, `ipohi5`, `lhbd50`, `um2ywg` → `"deviceClassLink": "h18jkh"` (the DEEBOT OZMO T8 feature set); `8kwdb4`, `659yh8`, `kw9ayx` → `"deviceClassLink": "55aiho"` (labelled "DEEBOT OZMO T8 AIVI"). The T8 feature set, `lib/deebotModel.js:160-185`, verbatim:

```js
    "h18jkh": {
        "name": "DEEBOT OZMO T8",
        "cleaninglog.lastCleaningMap": true,
        "consumable.reset": true,
        "control.cleanCount": true,
        "control.cleanSpeed": true,
        "control.continuousCleaning": true,
        "control.doNotDisturb": true,
        "control.relocate": true,
        "control.volume": true,
        "info.dustbox": false,
        "info.network.ip": true,
        "info.network.mac": true,
        "info.network.wifiSSID": true,
        "info.network.wifiSignal": true,
        "info.sleepStatus": true,
        "map": true,
        "map.chargePosition": true,
        "map.deebotPosition": true,
        "map.deebotPositionCurrentSpotAreaID": true,
        "map.deebotPositionIsInvalid": true,
        "map.lastUsedAreaValues" : true,
        "map.relocationState": true,
        "map.spotAreas": true,
        "technology.trueDetect": true
    },
```

Features that are *config-gated* and therefore **off by default for a T9+** unless the user enables them in the adapter settings (`CONFIG_FEATURE_STATES`, `lib/deebotModel.js:15-32`, and `isSupportedFeature()`): `control.autoEmptyStation`, `control.autoBoostSuction`, `consumable.airFreshener`, `info.dustbox`, `map.mapImage`, `map.virtualBoundaries*`, `control.move`, experimental go-to-position **[V]**. V2 commands default to the library flag: `useV2commands()` returns `is950type_V2()` when the config value `feature.control.v2commands` is empty (`lib/device.js:149-155`, `io-package.json:142`) **[V]**.

### 1.8 Answers to the specific flag questions

| Question | Answer | Status |
|---|---|---|
| 950type? | Yes: `"950type": true` (EDJS-M); `type: "T9"` ≠ legacy (EDJS-A) | [V] |
| 950type_V2? | Yes: `"950type_V2": true` (EDJS-M), `"V2": true` (EDJS-A model type) | [V] |
| Auto-empty station | EDJS-M: `auto_empty_station: true` for T9 **and** T9+. EDJS-A: T9+ = `PLUS` (station bundled), T9 = `stationBaseOptional` | [V] |
| Air freshener | `air_freshener_info: true` → the life-span component `dModule` is requested and reported as `air_freshener`. Handler for a `DModule` message exists. No command class sends `getDModule`/`setDModule`. On/off state is only observed through `FwBuryPoint` key `aromamode`. | [V] |
| "AirDring" | This is **air drying** of mop pads (typo is Ecovacs'), used for yeedi mop stations only; a T9+ never gets `getAirDring` from this library (`run('GetAirDrying')` sends `getStationState` for non-yeedi; `950type/vacBot.js:1958-1963`) and the T9+ has `air_drying` false. It is unrelated to the air freshener. | [V] |
| Mopping system / OZMO Pro | `mopping_system: true`. The library has no "OZMO Pro" capability; it decodes `getWaterInfo.type` as `1 = Regular`, `2 = OZMO Pro` and `sweepType` as `1 = Quick scrubbing`, `2 = Deep scrubbing` (`950type/vacBot.js:429-443`). EDJS-A `capabilityTypes.js` states the `OZMO` capability is "NOT used for OZMO Pro (oscillating)". 4 water levels (`ULTRAHIGH`) for T9. | [V] |
| TrueDetect | For platform types `T8` and `T9` the library uses **`getRecognization` / `setRecognization {state}`** instead of `getTrueDetect` / `setTrueDetect {enable}` (`950type/vacBot.js:1499-1505`). | [V] |
| Multi-map | No per-model flag. `getCachedMapInfo` returns a list of maps; `getMultiMapState` exists; `FwBuryPoint` key `multiMap` → `SettingInfoMultiMap` event. | [V] |
| Map image | `map_image_supported: true`. Image built from `getMapInfo` pieces (requires the optional `canvas` module in EDJS-M). | [V] |
| AIVI video | No video/stream command in the library. Only `getLiveLaunchPwdState` ("Video Manager status info") and a `cleanReport = 'setLocation'` state described as "Controlled via Video Manager". | [V] |

---

## 2. The "950type" JSON protocol as implemented

### 2.1 Envelopes

**Request (HTTPS POST to the portal, relayed to the robot by the cloud)** — built by `getCommandRequestObject` + `getCommandPayload` (EDJS-M `library/ecovacsMQTT.js:257-268`, `library/950type/ecovacsMQTT_JSON.js:47-59`; identical in EDJS-A `library/command.js:60-105`) **[V]**:

```json
{
  "cmdName": "<wire command name, e.g. getBattery>",
  "payload": {
    "header": { "pri": "1", "ts": 1700000000000, "tzm": 480, "ver": "0.0.50" },
    "body":   { "data": { "...command args...": "...", "id": "12345678" } }
  },
  "payloadType": "j",
  "auth": { "realm": "ecouser.net", "resource": "<client resource>", "token": "<user access token>", "userid": "<uid>", "with": "users" },
  "td": "q",
  "toId": "<robot did>",
  "toRes": "<robot resource>",
  "toType": "<robot class, e.g. lhbd50>"
}
```

* `header.ts` = `Math.floor(Date.now())` (milliseconds, number); `tzm` hard-coded 480; `ver` hard-coded `'0.0.50'`; `pri` is the string `'1'` **[V]**.
* `body.data.id`: every command gets an 8-digit random decimal string unless the payload already has `id` (`library/950type/command.js:18-27`, `library/tools.js:55-63`). For array payloads (`getLifeSpan`, `getPos`, `getThreeModule`) the `id` is attached as a property of the JS array and therefore **not serialised** — `body.data` is a bare JSON array **[I: from `Object.assign` on an array + `JSON.stringify` semantics]**.
* `body` is always present, even for argument-less commands (then `data` is `{"id": "…"}`) **[V]**. (The 2020 deebotozmo code omitted `body` when there were no args — §5.)

**Response (HTTP body)** — what `sendCommand`/`handleCommandResponse`/`handleMessage(type="response")` consume (EDJS-M `library/ecovacsMQTT.js:191-234`, `library/950type/ecovacsMQTT_JSON.js:66-139`) **[V]**:

```json
{
  "ret": "ok",
  "resp": {
    "header": { "fwVer": "<fw>", "hwVer": "<hw>", "...": "..." },
    "body":   { "code": 0, "msg": "ok", "data": { "...": "..." } }
  }
}
```

* Success test: `response.result === 'ok' || response.ret === 'ok'`. Otherwise `errno` and `error` are read and mapped through `errorCodes.json`; `errno 500` is described as "wait for response timed out" (`library/ecovacsMQTT.js:210-230`) **[V]**. EDJS-A additionally treats `errno 4200` as "bot offline / not reachable" and emits `Availability {available:false}` (`library/ecovacsDeviceSession.js:437-440`) **[V]**.
* `resp.body.code` must be `0`; `resp.body.data` is dispatched under the **request's** `cmdName`; if `resp.header.fwVer` changes, a `HeaderInfo {fwVer, hwVer}` event is emitted **[V]**.
* A response without `resp` is only accepted for `lg/log.do` (`ret` is read) **[V]**.

**MQTT broadcast** — topic `iot/atr/<eventName>/<did>/<class>/<resource>/j`, JSON body; `eventName = topic.split('/')[2]`; payload = `message.body.data` if present else `message.body` (`library/950type/ecovacsMQTT_JSON.js:89-101`) **[V]**. EDJS-A additionally drops messages whose topic `did` (segment 3) is not its own (`library/ecovacsDeviceSession.js:273-285`) **[V]**.

**Name normalisation** (`handleMessagePayload` + `getCommandPrefix` + `handleV2commands`, `library/950type/ecovacsMQTT_JSON.js:147-171, 893-931`) **[V]**: strip leading/trailing `_`; strip one prefix out of `on`, `off` ("Incoming events for (3rd) unknown/unsaved map"), `report`, `get`/`Get`, `set`/`Set`; if the remainder ends in `_V2`, strip it — **except** `MapSet_V2` (kept) and `MapInfo_V2` (kept; renamed `MapInfo_V2_Yeedi` when the login domain is yeedi). So `onCleanInfo_V2`, `getCleanInfo_V2` and `getCleanInfo` all land in the `CleanInfo` handler; `reportStats` lands in `Stats`.

### 2.2 How V2 is chosen

* Per model, from the static table: EDJS-M `tools.getDeviceProperty(class, '950type_V2', false)` (`index.js:544-546`, `library/vacBot.js:778-780`); EDJS-A the `V2` property of the model type (`index.js:900-902`). **Not** negotiated with the robot or the cloud **[V]**.
* EDJS-M: `getVacBot()` instantiates `library/950type_v2/vacBot.js` for V2 classes (`index.js:469-486`); its whole body is **[V]**:

```js
class VacBot_950v2type extends VacBot {
    run(command, ...args) {
        // Map 950 commands to V2 variant
        let command_v2 = command + '_V2';
        // try v2 command first (if available)
        if (super.run(command_v2, ...args) === false) {
            // v2 command not found, try original command
            super.run(command, ...args);
        }
    }
}
```

  This class was added by commit `1726211` (2025-08-11, "add V2 API handling") and is contained in `0.9.6-beta.12` (commit `2f2aa5e`), the version ioBroker pins **[V: `git ls-tree 2f2aa5e`]**. Before that, callers had to request `_V2` shortcuts explicitly.
* EDJS-A: `EcovacsDevice.run()` appends `_V2` when `is950type_V2()` and a registry key with that name exists (`library/ecovacsDevice.js:322-329`) **[V]**.
* The shortcuts that have a `_V2` variant (so a T9+ gets them automatically) are, EDJS-M `library/950type/vacBot.js` switch: `GetMapInfo_V2` (L1571), `GetMapSet_V2` (L1578), `SetMapSet_V2` (L1585), `GetCleanState_V2` (L1857), `Clean_V2` (L1860), `SpotArea_V2` (L1868), `CustomArea_V2` (L1890), `MapPoint_V2` (L1914), `GetSchedule_V2` (L1938), `SinglePoint_V2` (L2282), `Area_V2` (L2287), `GetMapTrace_V2` (L2290) **[V]**. Everything else falls back to the V1 command. Consequences **[I]**:
  * A T9+ is sent `clean_V2` to start, but `clean {"act":"pause"|"resume"|"stop"}` (V1 name) to pause/resume/stop — only Airbot and X2 get `clean_V2` for those (`library/vacBot.js:558-586`).
  * Map structure is still fetched with V1 commands (`getCachedMapInfo`, `getMapSet`, `getMapSubSet`, `getMajorMap`, `getMinorMap`, `getMapInfo`); `getMapSet_V2`/`getMapInfo_V2`/`getMapTrace_V2` are only sent when a caller asks for them by name.
  * `run('GetCleanInfo')` has no `GetCleanInfo_V2` case and so sends V1 `getCleanInfo`, while its alias `run('GetCleanState')` sends `getCleanInfo_V2`.
  * `run('GetMapInfo', mapID, 'outline', false)` (used internally at `library/vacBot.js:231`) becomes `getMapInfo_V2 {mid, type:'outline'}` on the V2 class, whose response handler only logs fields (`handleMapInfoV2`, `950type/vacBot.js:889-901`). The map-image path that works is `run('GetMapImage', …)` → `getMapInfo`. Whether this breaks the automatic "map data object + image" flow on V2 models in 0.9.6 is **[U]**; the README "Known Issues" says map image generation "has limited functionality for newer series like X1 or X2".
  * The convenience wrapper `vacBot.spotArea(areas)` calls `run('SpotArea', 'start', areas)`; on the V2 class that is forwarded as `run('SpotArea_V2', 'start', areas)`, whose first argument is treated as the area list (`950type/vacBot.js:1868-1880`). ioBroker avoids this by calling `spotArea_V2`/`customArea_V2` itself with `(areaValues, cleanings)` (`lib/adapterCommands.js:811-834`) **[V for the code paths, I for the resulting bad payload]**.

### 2.3 Command table (all commands a T9/T9+ can be sent; EDJS-M line numbers)

`cmd.js` = `library/950type/command.js`, `bot.js` = `library/950type/vacBot.js`, `mq.js` = `library/950type/ecovacsMQTT_JSON.js`, `base.js` = `library/vacBot.js`. "Data" = the object placed in `payload.body.data` (plus the auto `id`). "Parsed" = fields the handler reads from `resp.body.data` / event payload. All rows **[V]** unless marked.

#### Cleaning / movement

| Shortcut (`run`) | Wire `cmdName` | Data | Parsed → emitted events | Cite |
|---|---|---|---|---|
| `Clean` (V1; not used for T9 start) | `clean` | `{"act":"start","count":1,"donotClean":0,"router":"plan","type":"auto"}` | — | cmd.js:39-62 |
| **`Clean_V2`** (T9 start) | **`clean_V2`** | `{"act":"start","content":{"count":1,"donotClean":"","type":"auto"},"mode":"","router":"plan"}` | — | cmd.js:69-88 |
| `SpotArea` (V1) | `clean` | `{"act":"start","count":<n>,"donotClean":0,"router":"plan","type":"spotArea","content":"<ids>"}` | — | cmd.js:128-136 |
| **`SpotArea_V2`** | `clean_V2` | `{"act":"start","content":{"count":<n>,"donotClean":"","type":"spotArea","value":"<ids>"},"mode":"","router":"plan"}` | — | cmd.js:144-154 |
| `CustomArea` (V1) | `clean` | as SpotArea with `"type":"customArea","content":"x1,y1,x2,y2"` | — | cmd.js:94-102 |
| **`CustomArea_V2`** | `clean_V2` | `content: {"count":<n>,"donotClean":<0/1>,"type":"customArea","total":0,"value":"x1,y1,x2,y2"}` | — | cmd.js:110-122 |
| **`MapPoint_V2`** ("go to position", "Used by newer models (e.g. T9 and X1 series)") | `clean_V2` | `content: {"count":0,"donotClean":0,"type":"mapPoint","total":0,"value":"x,y"}` | — | cmd.js:184-202 |
| `GoToPosition` | T9-based → `MapPoint_V2`; T8-based → `CustomArea_V2` with `value "x,y,x,y"`, count 1, `donotClean 1` | | | bot.js:1902-1913 |
| `FreeClean` (X2) | `clean_V2` | `content: {… "type":"freeClean","value":"<…>"}` | — | cmd.js:162-170 |
| `HostedCleanMode` (X1) | `clean_V2` | `content.type "entrust"` | — | cmd.js:179-183 |
| `Edge` / `Spot` (deprecated) | `clean` | `type:"edge"` / `type:"spot","content":"0,0"` | — | cmd.js:2038-2056 |
| `Pause` / `Resume` / `Stop` | `clean` (T9) | `{"act":"pause"}` / `{"act":"resume"}` / `{"act":"stop"}` | — | cmd.js:209-240, base.js:558-586 |
| `Charge` | `charge` | `{"act":"go"}` | — | cmd.js:246-253 |
| `Move*` | `move` | `{"act":"forward"|"backward"|"SpinLeft"|"SpinRight"|"trunAround"|"stop"}` (typos are the wire values) | — | cmd.js:260-289, dictionary.js:107-114 |
| `Relocate` | `setRelocationState` | `{"mode":"manu"}` | `RelocationState` handler | cmd.js:296-302 |
| `PlaySound` | `playSound` | `{"sid":<number>}` (ioBroker uses `sid 30` for "I am here") | — | cmd.js:522-529; IOB adapterCommands.js:742 |

Action/mode vocab (`library/950type/dictionary.js:6-56`) **[V]**: modes to robot `auto, edge, spot, spotArea, stop, customArea, mapPoint, singlePoint, area, move, drying, washing, comeClean, entrust, freeClean, qcClean`; states from robot → library `auto→auto, customArea→custom_area, spot→spot, spotArea→spot_area, stop→stop, pause→pause, goCharging→returning, idle→idle, move, singlePoint, area, drying, washing, comeClean, entrust, freeClean, qcClean`.

#### State queries

| Shortcut | Wire `cmdName` | Data | Parsed → events | Cite |
|---|---|---|---|---|
| `GetCleanState` (V1) | `getCleanInfo` | `{}` | see `CleanInfo` below | cmd.js:331-335 |
| **`GetCleanState_V2`** (T9) | **`getCleanInfo_V2`** | `{}` | `CleanInfo`: `state` (`clean`/`goCharging`/`idle`/`pause`…), `trigger` (`alert`), `cleanState.type`, `cleanState.motionState` (`working`/other), `cleanState.content` (string in V1; object `{type, value, donotClean}` in V2) → `CleanReport`, `ChargeState`, `LastUsedAreaValues`, `CurrentCustomAreaValues`, `CurrentSpotAreas`, `MoppingSystemInfo`. When `state` maps to `idle` the library immediately sends `getChargeState`. | cmd.js:344-348; bot.js:168-218; mq.js:274-288 |
| `GetChargeState` | `getChargeState` | `{}` | `isCharging` (1 → `charging`, else `idle`), `mode` (default `slot`) → `ChargeState`, `ChargeMode` | cmd.js:354-358; bot.js:540-549 |
| `GetBatteryState` | `getBattery` | `{}` | `value`, optional `isLow` (fallback: ≤15) → `BatteryInfo`, `BatteryIsLow` | cmd.js:364-368; bot.js:281-288 |
| `GetError` | `getError` | `{}` | `code` (`.toString()`; array `[0]` becomes `'0'`) → `Error`, `ErrorCode`, `LastError` | cmd.js:403-407; bot.js:1227-1246 |
| `GetSleepStatus` | `getSleep` | `{}` | `enable` → `SleepStatus` | cmd.js:870-874; bot.js:555-557 |
| `GetNetInfo` | `getNetInfo` | `{}` | `ip`, `ssid`, `rssi`, `mac` → `NetworkInfo {ip, mac, wifiSSID, wifiSignal}`. EDJS-A also accepts the abbreviated keys `wi`, `s`, `st`, `wm` and has a `GetNetInfoLegacy` class sending capitalised `GetNetInfo` | cmd.js:535-539; bot.js:417-422; EDJS-A commands/info.js:1195-1198, test/botState.test.js:221-230 |
| `GetPosition` | `getPos` | `["chargePos","deebotPos"]` (bare array) | `chargePos[0].{x,y,a}`, `deebotPos.{x,y,a,invalid}` → `Position`, `ChargePosition`, `ChargingPosition`, `DeebotPositionCurrentSpotAreaID/Name`, `RelocationState='required'` when `invalid` | cmd.js:510-514; bot.js:319-376; mq.js:389-423 |
| `GetCleanSpeed` | `getSpeed` | `{}` | `speed`: wire `1000`=Quiet(1), `0`=Normal(2), `1`=Max(3), `2`=Max+(4) → `CleanSpeed` | cmd.js:413-417; dictionary.js:65-77 |
| `SetCleanSpeed` | `setSpeed` | `{"speed":1000|0|1|2}` | — | cmd.js:423-432 |
| `GetWaterInfo` / `GetWaterLevel` / `GetWaterBoxInfo` | `getWaterInfo` | `{}` | `amount` (1-4), `enable` (water box present), optional `type` (1 Regular / 2 OZMO Pro), `sweepType` (1 quick / 2 deep) → `WaterLevel`, `WaterBoxInfo`, `WaterBoxMoppingType`, `WaterBoxScrubbingType`, `MoppingSystemInfo` | cmd.js:457-461; bot.js:429-443 |
| `SetWaterLevel` | `setWaterInfo` | `{"amount":1..4}` (+ `"sweepType":1|2`) | — | cmd.js:468-482 |
| `GetCleanSum` / `GetTotalStats` | `getTotalStats` | `{}` | `area`, `time`, `count` → `CleanSum {totalSquareMeters, totalSeconds, totalNumber}` | cmd.js:545-549, 1501-1505; bot.js:627-631 |
| `GetLifeSpan` | `getLifeSpan` | bare array, e.g. for a T9+ `["heap","sideBrush","brush","unitCare","dModule"]` (order: filter, side brush, main brush, unit care, [round mop], air freshener) or a single component `["brush"]`; `[]` = all (Airbot) | array of `{type, left, total}`; percentage = `left/total*100` → `LifeSpan_<component>` or combined `LifeSpan` | cmd.js:377-384; bot.js:295-312, 1642-1682 |
| `ResetLifeSpan` | `resetLifeSpan` | `{"type":"brush"|"sideBrush"|"heap"|"unitCare"|"roundMop"|"dModule"}` | — | cmd.js:390-396 |
| `GetVolume` / `SetVolume` | `getVolume` / `setVolume` | `{}` / `{"volume":<n>}` | `volume` → `Volume` | cmd.js:896-912 |
| `GetDoNotDisturb` / `SetDoNotDisturb` | `getBlock` / `setBlock` | `{}` / `{"enable":0|1,"start":"22:00","end":"21:59"}` | `enable`, `start`, `end` → `DoNotDisturbEnabled`, `DoNotDisturbBlockTime {from,to}` | cmd.js:991-1009; bot.js:662-670 |
| `GetContinuousCleaning` / `Enable…` / `Disable…` | `getBreakPoint` / `setBreakPoint` | `{}` / `{"enable":0|1}` | `enable` → `ContinuousCleaningEnabled` | cmd.js:969-985 |
| `GetAdvancedMode` / `SetAdvancedMode` | `getAdvancedMode` / `setAdvancedMode` | `{}` / `{"enable":0|1}` | `enable` → `AdvancedMode` | cmd.js:1015-1031 |
| **`GetTrueDetect` on T8/T9** | **`getRecognization`** | `{}` | `state` → `TrueDetect` | cmd.js:1039-1043; bot.js:703-708, 1771-1777 |
| **`SetTrueDetect` / `EnableTrueDetect` / `EnableAIVI` on T8/T9** | **`setRecognization`** | `{"state":0|1}` | — | cmd.js:1051-1057; bot.js:1778-1804 |
| `GetTrueDetect` on T10/X1… | `getTrueDetect` / `setTrueDetect` | `{}` / `{"enable":0|1}` | `enable` → `TrueDetect` | cmd.js:1065-1083 |
| `GetDusterRemind` / `SetDusterRemind` | `getDusterRemind` / `setDusterRemind` | `{}` / `{"enable":0|1,"period":30}` | `enable`, `period` → `DusterRemind {enabled, period}` | cmd.js:1089-1106 |
| `GetCarpetPressure` / `SetCarpetPressure` | **`getCarpertPressure`** / **`setCarpertPressure`** (sic) | `{}` / `{"enable":0|1}` | `enable` → `CarpetPressure` | cmd.js:1112-1128 |
| `GetCleanCount` / `SetCleanCount` | `getCleanCount` / `setCleanCount` | `{}` / `{"count":<n>}` | `count` → `CleanCount` | cmd.js:1162-1178 |
| `GetCleanPreference` / `SetCleanPreference` | `getCleanPreference` / `setCleanPreference` | `{}` / `{"enable":0|1}` | `enable` → `CleanPreference` | cmd.js:1184-1200 |
| **`GetAutoEmpty`** | **`getAutoEmpty`** | `{}` | `enable`, optional `status` → `AutoEmpty` (= `enable`), `AutoEmptyStatus {autoEmptyEnabled, stationStatus, stationActive (status==1), dustBagFull (status==5)}`. Source comment for `status`: `0 disabled`, `1 enabled`, `2 dust bag not full`, `5 dust bag need to be changed` | cmd.js:919-923; bot.js:676-685; mq.js:187-199 |
| **`SetAutoEmpty` / `EnableAutoEmpty` / `DisableAutoEmpty`** | **`setAutoEmpty`** | `{"enable":0|1}` | — | cmd.js:930-936 |
| **`EmptyDustBin` / `EmptySuctionStation`** (T9: not T20/X2) | **`setAutoEmpty`** | `{"act":"start"}` | — | cmd.js:943-949; bot.js:1805-1812 |
| `EmptyDustBinSA` (T20/X2 only) | `stationAction` | `{"act":1,"type":1}` | — | cmd.js:956-963 |
| `GetSchedule` (V1) | `getSched` | `{}` | array of `{sid, enable, repeat ("SMTWTFS" 7-char 0/1 string, index 0 = Sunday), hour, minute, mid, content.jsonStr}` → `Schedule` | cmd.js:1477-1481; bot.js:805-849 |
| **`GetSchedule_V2`** (T9) | **`getSched_V2`** | `{"type":1}` | same handler | cmd.js:1488-1494 |
| `GetRelocationState` | `getRelocationState` | `{}` | `state` → `RelocationStatus` (whole payload), `RelocationState` | cmd.js:1397-1401; bot.js:637-640 |
| `GetOta` | `getOta` | `{}` | whole payload stored (`status, result, isForce, progress, supportAuto, ver`) → `Ota` | cmd.js:1387-1391; bot.js:124-131, 768-771 |
| `SetOta` (EDJS-A only) | `setOta` | `{"autoSwitch":0|1}` | — | EDJS-A commands/settings.js:389-395 |
| `GetTimeZone` | `getTimeZone` | `{}` | `tzm` → `TimeZone` | cmd.js:1968-1972; bot.js:773-775 |
| `GetWifiList` | `getWifiList` | `{}` | `list[]`, `mac`; JSDoc warns it returns stored Wi-Fi settings "incl. Password in plain text!" → `WifiList` | cmd.js:1536-1548; bot.js:758-766 |
| `GetLiveLaunchPwdState` | `getLiveLaunchPwdState` | `{}` | `state`, `hasPwd` → `LiveLaunchPwdState` | cmd.js:1812-1816; bot.js:751-756 |
| `GetMapState` | `getMapState` | `{}` | `state` → `MapState` | cmd.js:849-853; bot.js:563-565 |
| `GetMultiMapState` | `getMultiMapState` | `{}` | `enable` → `MultiMapState` | cmd.js:859-863; bot.js:571-573 |
| `SetMultimapState` (EDJS-A only) | `setMultiMapState` | `{"enable":0|1}` | — | EDJS-A commands/settings.js:377-383 |
| `GetStats` (EDJS-A only) | `getStats` | `{}` | `area`, `time`, `type`… | EDJS-A commands/info.js:721-724 |
| `GetWorkState` (EDJS-A only) | `getWorkState` | `{}` | `state` | EDJS-A commands/info.js:654-657 |
| `SetVoice` | `setVoice` | `{"enable":…,"md5":…,"size":"<n>","type":…,"url":…,"vid":"default"}` | → `SetVoice`; download progress arrives as `onVoice` (`downloads[] {status: dl|dld, type, progress}`) | cmd.js:1511-1522; mq.js:786-808 |
| `Generic` | any string | caller-supplied object | payload re-emitted as `genericCommandPayload` | base.js:527-531; mq.js:152-159 |

#### Map

| Shortcut | Wire `cmdName` | Data | Parsed → events | Cite |
|---|---|---|---|---|
| `GetMaps` / `GetCachedMapInfo` | sends three: `getMapState`, `getMajorMap`, `getCachedMapInfo` | `{}` each | `info[]` entries `{mid, index, name, status, using, built}`, entries with `mid === '0'` skipped; `using === 1` marks the current map → `CurrentMapMID`, `CurrentMapName`, `CurrentMapIndex`, `Maps` | bot.js:1529-1546, 863-883 |
| `SetCachedMapInfo` (`BackupMap`/`RestoreMap`) | `setCachedMapInfo` | `{"act":"backup"|"restore"|"mod"|"del","mid":…,"reMid":…}` ("Tested on Airbot Z1") | — | cmd.js:650-670 |
| `GetSpotAreas` / `GetVirtualBoundaries` | `getMapSet` | `{"mid":"<mid>","type":"ar"}` / `"vw"` and `"mw"` (two requests) | `type`, `mid`, `msid`, `subsets[].mssid` → `MapSpotAreas` / `MapVirtualBoundaries` (only after both `vw` and `mw` answered) | cmd.js:676-683; bot.js:923-982, 1598-1611 |
| `GetMapSet_V2` | `getMapSet_V2` | `{"mid":"<mid>","type":"ar"}` | `subsets` either an array or a base64+LZMA string that decodes to JSON; each subset is an array `[mssid, name, subtype, areaConnections("a-b-c"), index, x, y, "cleanCount-cleanSpeed-waterLevel"]` → `MapSet_V2 {mid, subsets[]}` | cmd.js:690-697; bot.js:1054-1091 |
| `SetMapSet` / `SetMapSet_V2` | `setMapSet` / `setMapSet_V2` | `{"mid":…,"subsets":…,"act":"merge","type":"ar"}` / `{"mid":…,"subsets":[…]}` | — | cmd.js:704-713, 1568-1575 |
| `GetSpotAreaInfo` / `GetVirtualBoundaryInfo` | `getMapSubSet` | `{"mid":"<mid>","mssid":"<id>","type":"ar"|"vw"|"mw"}` | `ar`: `value` (plain `"x,y;x,y;…"` or, when `compress` is truthy, base64+LZMA), `connections`, `subtype`, `name`, `cleanset`, `index` → `MapSpotAreaInfo`; `vw`/`mw`: `value` → `MapVirtualBoundaryInfo` | cmd.js:760-768; bot.js:989-1048 |
| `AddVirtualBoundary` / `DeleteVirtualBoundary` | `setMapSubSet` | `{"act":"add","mid":…,"type":"vw"|"mw","value":"<coords>"}` / `{"act":"del","mid":…,"mssid":…,"type":…}` | — | cmd.js:775-800 |
| `GetMapImage` (`GetMapInfo` on V1) | `getMapInfo` | `{"mid":"<mid>","type":"ol"}` (`outline→ol`, `wifiHeatMap→st`, `ai→ai`, `workarea→wa`) | the **response** only carries status (logged as a warning); the pieces arrive as **`onMapInfo`** events with `mid, type, totalWidth, totalHeight, pixel, totalCount, index, startX, startY, width, height, crc, value, pieceValue` → `MapImageData` / `MapImage` (base64 PNG) | cmd.js:595-615; bot.js:1098-1135; mq.js:573-586 |
| `GetMapInfo_V2` | `getMapInfo_V2` | `{"mid":"<mid>","type":"0"}` | logs `mid, batid, serial, index, type, outlineVer, info, infoSize, using, outlineCpmplete` (sic); sets current map id only | cmd.js:621-628; bot.js:889-901 |
| `GetMajorMap` | `getMajorMap` | `{}` | `mid`, `value` (comma-separated CRC list), `type, pieceWidth, pieceHeight, cellWidth, cellHeight, pixel`; for each CRC ≠ `"1295764014"` (empty piece) the library sends `getMinorMap {mid, pieceIndex, type:"ol"}`. Live map rendering is disabled (`HANDLE_LIVE_MAP = false`) | cmd.js:556-575; bot.js:14, 1141-1179; constants.js:44 |
| `GetMapTrace` / `GetMapTrace_V2` | `getMapTrace` / `getMapTrace_V2` | `{"traceStart":0,"pointCount":400}` / `{"type":0}` | only logged (`totalCount, traceStart, traceValue, pointCount, tid` are commented out) | cmd.js:582-589, 2012-2018; bot.js:1213-1221 |
| `GetAIMap` | `getAIMap` | `{"pointCount":1,"pointStart":0}` | unhandled (TODO) | cmd.js:1349-1356 |
| `ClearMap` / `SetMajorMap` (EDJS-A only) | `clearMap` / `setMajorMap` | `{"type":"all"}` / `{"mid":…}` | — | EDJS-A commands/map.js:181-187, 356-362 |

Compression of map pieces / compressed sub-set values **[V]**: base64-decode, insert four zero bytes after byte 9 ("fix 9 byte header to 13 bytes for lzma decompression"), LZMA-decompress (`library/mapTemplate.js:420-430`).

#### Station commands that exist but are not T9+ features

`getStationState`, `getStationInfo`, `stationAction {act, type}` (type 1 = empty, 2 = drying; act 1 start / 4 stop), `getWashInterval`/`setWashInterval`, `getWashInfo`/`setWashInfo`, `washing` (via `clean_V2`), `getDryingDuration`/`setDryingDuration`, `getAirDring`/`setAirDring {act}` (yeedi), `getWorkMode`/`setWorkMode`, `getCarpetInfo`/`setCarpetInfo`, `getSweepMode`/`setSweepMode`, `getCustomAreaMode`/`setCustomAreaMode`, `getBorderSpin`/`setBorderSpin`, `getAICleanItemState`, `getQuickCommand`, `getVoiceAssistantState`/`setVoiceAssistantState` (cmd.js:1206-1535) **[V]**. ioBroker only sends `GetStationState`/`GetDryingDuration` when `hasAirDrying()` and `GetWashInterval`/`GetWorkMode`/`GetCarpetInfo` for X1/X2/T20 (`lib/adapterQueue.js:90-102, 161-165`), i.e. never to a T9+ **[V]**.

#### Complete list of wire `cmdName` strings in EDJS-M `library/950type/command.js` (139 distinct `super('…')` first arguments, includes clean-mode names)

`GetCleanLogs area backward charge clean clean_V2 customArea edge entrust forward freeClean getAICleanItemState getAIMap getAdvancedMode getAirDring getAirQuality getAirbotAutoModel getAngleFollow getAreaPoint getAtmoLight getAtmoVolume getAutoEmpty getAutonomousClean getBattery getBlock getBlueSpeaker getBorderSpin getBreakPoint getCachedMapInfo getCarpertPressure getCarpetInfo getChargeState getChildLock getCleanCount getCleanInfo getCleanInfo_V2 getCleanPreference getCustomAreaMode getDrivingWheel getDryingDuration getDusterRemind getError getHumanoidFollow getJCYAirQuality getLifeSpan getLiveLaunchPwdState getMajorMap getMapInfo getMapInfo_V2 getMapSet getMapSet_V2 getMapState getMapSubSet getMapTrace getMapTrace_V2 getMic getMinorMap getMonitorAirState getMultiMapState getNetInfo getOta getPos getQuickCommand getRecognization getRelocationState getScene getSched getSched_V2 getSleep getSpeed getStationInfo getStationState getSweepMode getThreeModule getThreeModuleStatus getTimeZone getTotalStats getTrueDetect getVoiceAssistantState getVoiceLifeRemindState getVoiceSimple getVolume getWashInfo getWashInterval getWaterInfo getWifiList getWorkMode left mapPoint move playSound resetLifeSpan right setAdvancedMode setAirDring setAirbotAutoModel setAngleFollow setAtmoLight setAtmoVolume setAutoEmpty setAutonomousClean setBlock setBlueSpeaker setBorderSpin setBreakPoint setCachedMapInfo setCarpertPressure setCarpetInfo setChildLock setCleanCount setCleanPreference setCustomAreaMode setDryingDuration setDusterRemind setMapSet setMapSet_V2 setMapSubSet setMic setMonitorAirState setRecognization setRelocationState setSpeed setSweepMode setThreeModule setTrueDetect setVoice setVoiceAssistantState setVoiceSimple setVolume setWashInfo setWashInterval setWaterInfo setWorkMode singlePoint spot spotArea stationAction turn_around washing` **[V: extracted with grep]**.

EDJS-A adds: `GetNetInfo` (capitalised legacy variant), `clearMap`, `getBorderSwitch`/`setBorderSwitch`, `getCrossMapBorderWarning`/`set…`, `getCutDirection`/`set…`, `getEfficiency`/`setEfficiency`, `getMoveupWarning`/`set…`, `getSafeProtect`/`set…`, `getStats`, `getWorkState`, `setMajorMap`, `setMultiMapState`, `setOta` **[V: set difference of the two grep extracts]** (mostly lawn-mower/GOAT commands).

There is **no** `getDModule`, `setDModule`, `getAromaMode`, `setAromaMode`, or any video command in either branch **[V: grep]**.

### 2.4 Incoming events handled (after normalisation; EDJS-M `mq.js` switch L172-885)

| Normalised name (wire examples) | Purpose per source comment | Emitted library events | Line |
|---|---|---|---|
| `AdvancedMode` | "Advanced Mode" (OZMO 920/950, T8 AIVI) | `AdvancedMode` | 173 |
| `AICleanItemState` | particle removal / pet poop avoidance (X1) | `AICleanItemState` | 179 |
| **`AutoEmpty`** (`onAutoEmpty`, `getAutoEmpty`) | "Auto empty" status (Auto-Empty Station) | `AutoEmpty`, `AutoEmptyStatus` | 187 |
| `Battery` (`onBattery`) | battery | `BatteryInfo`, `BatteryIsLow` | 200 |
| `Block` | Do Not Disturb | `DoNotDisturbEnabled`, `DoNotDisturbBlockTime` | 209 |
| `BorderSpin` | Edge Deep Cleaning (X1) | `BorderSpin` | 219 |
| `BreakPoint` | Continuous Cleaning | `ContinuousCleaningEnabled` | 225 |
| `CleanLogs` | cleaning log (lg/log.do response) | `CleanLog`, `LastCleanLogs` | 231 |
| `CarpertPressure` | Auto-Boost Suction | `CarpetPressure` | 250 |
| `CarpetInfo` | carpet strategy | `CarpetInfo` | 256 |
| `CleanPreference` | Cleaning Preference | `CleanPreference` | 262 |
| `CleanCount` | Cleaning Times | `CleanCount` | 268 |
| `CleanInfo` (`onCleanInfo`, `onCleanInfo_V2`, `reportCleanInfo`) | clean state | `CleanReport`, `ChargeState`, `LastUsedAreaValues`, `CurrentCustomAreaValues`, `CurrentSpotAreas`, `MoppingSystemInfo` | 274 |
| `ChargeState` | charge state | `ChargeState`, `ChargeMode` | 289 |
| `CustomAreaMode` | mopping mode / efficiency | `SweepMode` | 300 |
| `DryingDuration` | — | `DryingDuration` | 306 |
| **`DModule`** | "Air Freshener module (T9 AIVI)" | `DModuleEnabled`, `DModuleStatus` (only if `payload.enabled` truthy; reads `payload.enabled` and `payload.status`) | 311 |
| `DusterRemind` | Cleaning Cloth Reminder | `DusterRemind` | 319 |
| **`Evt`** (`onEvt`) | "Rare event, little is known about it yet" | `Evt {code, event}` using `eventCodes.json` | 325 |
| `Error` (`onError`) | error codes | `Error`, `ErrorCode`, `LastError` | 333 |
| `LifeSpan` | consumables | `LifeSpan_*` / `LifeSpan` | 344 |
| `LiveLaunchPwdState` | Video Manager status | `LiveLaunchPwdState` | 367 |
| `NetInfo` | network | `NetworkInfo` | 373 |
| `Ota` | OTA | `Ota` | 384 |
| `Pos` (`onPos`) | positions | `Position`, `ChargePosition`, `ChargingPosition`, `DeebotPositionCurrentSpotAreaID/Name`, `RelocationState` | 389 |
| `QuickCommand` | scenario cleaning | `CustomizedScenarioCleaning` | 424 |
| `Recognization` | True Detect / AIVI | `TrueDetect` | 430 |
| `RelocationState` | relocation | `RelocationStatus`, `RelocationState` | 437 |
| `Sched` | schedules | `Schedule` | 444 |
| `Sleep` | sleep | `SleepStatus` | 452 |
| `Speed` | suction | `CleanSpeed` | 458 |
| `StationInfo` / `StationState` | cleaning station (X1) | `StationInfo`; `StationState`, `AirDryingState` | 464/470 |
| **`Stats`** (`onStats`, `reportStats`) | running clean stats: `area`, `time`, `type`, optional `avoidCount`, `aiopen`, `aitypes` | `CurrentStats {cleanedArea, cleanedSeconds, cleanType}` | 480; bot.js:781-799 |
| `SweepMode` | mop-only | `MopOnlyMode` | 488 |
| `TimeZone` | — | `TimeZone` | 494 |
| `TotalStats` | totals | `CleanSum` | 500 |
| `TrueDetect` | — | `TrueDetect` | 509 |
| `Volume` | — | `Volume` | 514 |
| `WashInfo` / `WashInterval` | — | same names | 520/525 |
| `WaterInfo` | water | `WaterLevel`, `WaterBoxInfo`, `WaterBoxMoppingType`, `WaterBoxScrubbingType`, `MoppingSystemInfo` | 532 |
| `WifiList` | stored Wi-Fi | `WifiList` | 546 |
| `WorkMode` | — | `WorkMode` | 552 |
| `CachedMapInfo` | maps | `CurrentMapMID/Name/Index`, `Maps` | 561 |
| `MapInfo` (`onMapInfo`) | map image pieces | `MapImageData`, `MapImage` | 573 |
| `MapInfo_V2` | — | none (log only) | 587 |
| `MapSet` (`onMapSet`) | areas / walls | `MapSpotAreas` / `MapVirtualBoundaries` | 595 |
| `MapState`, `MultiMapState` | — | same names | 603/608 |
| `MapSet_V2` | — | `MapSet_V2` | 614 |
| `MapSubSet` (`onMapSubSet`, `reportMapSubSet`) | area / wall detail | `MapSpotAreaInfo` / `MapVirtualBoundaryInfo` | 619 |
| `AirDring` | yeedi air drying | `AirDryingState` | 631 |
| `AIMap`, `AIMapAndMapSet`, `MajorMap`, `MapTrace`, `MinorMap` | accepted, unimplemented / TODO | none | 812-835 |
| `Voice`, `setVoice` | voice pack | `VoiceDownloadProgress`, `VoiceDownloadComplete`, `SetVoice` | 786-808 |
| Airbot/Z1 family (`AirQuality`, `JCYAirQuality`, `ThreeModule`, …) | not T9 | — | 656-785 |
| anything else | `got payload for unknown command '<name>': <json>` warning | none | 877-884 |

### 2.5 `onFwBuryPoint` (firmware telemetry; "e.g. T8/T9 series")

Source comments (`mq.js:933-938`) **[V]**: "Handle onFwBuryPoint message (e.g. T8/T9 series). This is presumably some kind of debug or internal message. The main advantage of this message is that it's fired immediately." Added by commit `eaa09f0` (2022-05-06).

Shape handled (`mq.js:939-969`) **[V]**:
* either `payload.new` (object used directly), or
* `payload.content` = a **JSON string** which parses to `{ "rn": "<event name, e.g. bd_setting>", "d": { "header": {…}, "body": { "data": { "d_id": …, "d_sum": …, "d_seq": …, "d_val": <object or JSON string> } } } }`. `d_val` may be a string of malformed JSON; the library tries to repair it by prefixing `[` when a closing bracket/brace precedes the opening one.

Real T9-series sample, from the library's issue #283 "AirFreshening / aromamode not working" (label "Deebot T9 Series"; retrieved via WebFetch of `https://github.com/mrbungle64/ecovacs-deebot.js/issues/283`; the fetch tool returned the fields as a table, so this is a **reconstruction, not a byte-exact quote** — **[V for keys/values as reported by the tool, U for exact formatting/order]**):

```
payload.content (string) ->
  rn                       = "bd_setting"
  d.header.pri             = 1
  d.header.tzm             = 480
  d.header.ts              = "1673182887542"
  d.header.ver             = "0.0.1"
  d.header.fwVer           = "2.5.5"
  d.header.hwVer           = "0.1.1"
  d.body.data.d_id         = "465781"
  d.body.data.d_sum        = 1
  d.body.data.d_seq        = 0
  d.body.data.d_val.gid            = "G1672729495988"
  d.body.data.d_val.index          = "0000000294"
  d.body.data.d_val.simpleMode     = 0
  d.body.data.d_val.isPressurized  = 1
  d.body.data.d_val.fanspeed       = 0
  d.body.data.d_val.continue       = 0
  d.body.data.d_val.waterAmount    = 1
  d.body.data.d_val.DND            = 1
  d.body.data.d_val.mopremind      = 0
  d.body.data.d_val.mopmode        = 3
  d.body.data.d_val.aromamode      = 0
  d.body.data.d_val.personalClean  = 0
  d.body.data.d_val.autocollect    = 1
  d.body.data.d_val.occurrenceTime = "1673182887521"
```

So a T9-series robot on firmware `2.5.5` / hardware `0.1.1` reports its whole settings block (`bd_setting`) on change, including `autocollect` (auto-empty enabled, **[I]** from the name) and `aromamode` (air freshener; reporter: 0 when turned off in the app, 1 when on).

What the library does with the decoded `d_val`/`new` object (`mq.js:1005-1063`) **[V]** — first match wins, then returns:

| Key present | Action |
|---|---|
| `dirtboxState` | emit `DustCaseInfo` = value |
| `code === 110` ("NoDustBox: Dust Bin Not installed") | emit `DustCaseInfo` = `Number(!state)` |
| `multiMap` | emit `SettingInfoMultiMap` |
| `AI` | emit `SettingInfoAIVI` |
| `aromamode` | emit `AromaMode` (0 disabled / 1 enabled) — commit `efebc93`, 2023-01-08 |
| `waterAmount` or `waterbox` | send `getWaterInfo` |
| `mopremind` | send `getDusterRemind` |
| `isPressurized` | send `getCarpertPressure` |
| `DND` | send `getBlock` |
| `continue` | send `getBreakPoint` |

(For the sample above the first matching key is `aromamode`, so only `AromaMode` is emitted and the function returns — the later "trigger" keys are not reached in the same message **[I]**.)

`rn` values named in the code with their comments (`mq.js:971-1003`) **[V]**: `bd_wifi_24g`; `bd_onoffline` ("after reconnection"); `bd_PowerOnOff` ("after powered on"); `bd_fbi08` ("unknown"); `bd_returnchargeinfo` ("charging informations"); `bd_returndock` ("returning to dock"); `bd_trigger` ("when pyhsical- or app button is pressed"); `bd_task` ("when a tasks starts"); `bd_sensortriggerinfo` ("when a sensor gets triggered"); `bd_cri01` ("unknown"); `bd_cc10` ("Charging Case"); `bd_vslaminfo` ("unknown"); `bd_planinfo` ("unknown"); `bd_extramap` ("seems to get raised, when the robot found extra space that is not on the map"); `bd_light`; `bd_cache`. None of these branches does anything.

A second family arrives with the event name itself carrying the suffix, `onFwBuryPoint-bd_*` (`mq.js:839-876`) **[V]**: `bd_sysinfo` (array; element 0 has `uptime` (a Linux `uptime` string), `signal`, `meminfo`, `pos` → `Sysinfo` event; `bot.js:1464-1477`); `bd_air-quality` (triggers `getAirQuality`); `bd_task-return-normal-start|stop`, `bd_task-clean-move-start|stop`, `bd_task-clean-current-spot-start|stop`, `bd_task-clean-specified-spot-start|stop` (payload keys read: `triggerType`, `go_fail`, `stopReason` → `TaskStarted`); accepted and ignored: `bd_dtofstart` ("DToF-Laser-Sensor"), `bd_errorcode`, `bd_relocation`, `bd_setting`, `bd_setting-evt` ("Event -> Config stored..."), `bd_gyrostart`, `bd_returnchargeinfo`, `bd_basicinfo-evt`, `bd_cri04`. Sample in a comment (`mq.js:873`): `{"gid":"G1716202154868","index":"0000002865","ts":"1702804165007","cr":26,"rr":692}` with the note "Assumption: these are signal values (strength) from/to the external sensor". Which models send the suffixed form is not stated **[U]**; the `bd_air-quality` and `bd_sysinfo` entries came with the Airbot Z1 work.

### 2.6 Error and event code tables

`library/errorCodes.json` (EDJS-M) **[V]**, complete:

| Code | Text | | Code | Text |
|---|---|---|---|---|
| -3 | Error parsing response data | | 129 | Mopping Pad Plate is tangled |
| -2 | Internal error | | 201 | AirFilterUninstall: |
| -1 | Host not reachable or communication malfunction | | 202 | UltrasonicComponentAbnormal |
| 0 | NoError: Robot is operational | | 203 | SmallWheelError |
| 1 | Request error | | 204 | WheelHang |
| 3 | RequestOAuthError: Authentication error | | 205 | IonSterilizeExhausted |
| 5 | Access denied | | 206 | IonSterilizeAbnormal |
| 7 | log data is not found | | 207 | IonSterilizeFault |
| 100 | NoError: Robot is operational | | 209 | D-ToF Sensor malfunction |
| 101 | BatteryLow: Low battery | | 301 | FreshWaterBox empty |
| 102 | HostHang: Robot is off the floor | | 302 | WasteWaterBox full |
| 103 | WheelAbnormal: Driving Wheel malfunction | | 303 | FreshWaterBox missing |
| 104 | DownSensorAbnormal: Excess dust on the Anti-Drop Sensors | | 304 | WasteWaterBox missing |
| 105 | Stuck: Robot is stuck | | 305 | Dirty Water Tank is full |
| 106 | SideBrushExhausted: Side Brushes have expired | | 306 | Cleaning Sink Filter is not installed |
| 107 | DustCaseHeapExhausted: Dust case filter expired | | 307 | Auto-Clean Station malfunction |
| 108 | SideAbnormal: Side Brushes are tangled | | 308 | Communication Malfunction |
| 109 | RollAbnormal: Main Brush is tangled | | 310 | Lid open |
| 110 | NoDustBox: Dust Bin Not installed | | **311** | **Replace the Dust Bag** |
| 111 | BumpAbnormal: Bump sensor stuck | | **312** | **Dust Bag Full** |
| 112 | LDS: LDS "Laser Distance Sensor" malfunction | | 313 | (empty string) |
| 113 | MainBrushExhausted: Main brush has expired | | 314 | Water Supply Module or Silver Ion Sterilization module is not installed |
| 114 | DustCaseFilled: Dust bin full | | 315 | Water Supply Module is not installed |
| 115 | BatteryError: | | 316 | Clean silk is full |
| 116 | ForwardLookingError: | | 317 | Clean Water Tank refill malfunction |
| 117 | GyroscopeError: | | 318 | Dirty Water Tank is full |
| 118 | StrainerBlock: | | 319 | Cleaning solution is running low |
| 119 | FanError: | | 404 | Recipient unavailable |
| 120 | WaterBoxError: | | 500 | Request Timeout |
| 121 | PlateJammed: | | 601 | ERROR_ClosedAIVISideAbnormal |
| 125 | Reservoir malfunction | | 602 | ClosedAIVIRollAbnormal |
| 126 | Reservoir is not installed | | 1007 | Mop plugged |
| 128 | Mopping Pad Plates are not both installed | | 1021 | Cleaning complete |
| 1024 | Low battery, returning to charge | | 1027 | Unable de find the charging dock, returning to starting position |
| 1052 | Time to change the mop | | 1053 | Task interrupted, returning to charge |
| 1061 | Resuming cleaning after position retrieved | | 1062 | Unable de locate, starting new map |
| 1068 | Failed to find position, returning to charge | | 1071 | Position updated |
| 1088 | Failed to find position | | 1094 | AirDrying mop |
| 2036 | Obstacle detected | | 2079 | TODO: unknown |
| 4200 | Robot not reachable | | 20003 | Task type not supported |
| 20011 | Handle deal message fail | | 20012 | Get point count out of range |

(-1/-2/-3 are library-internal; 1/3/5/7/404/500/4200 are portal `errno` values; the rest are robot codes.) Code `3` makes the library disconnect (`library/ecovacs.js:409-413`).

`library/eventCodes.json` (for `onEvt.code`) **[V]**, complete: `1001` Mop only mode enabled · `1007` Mop installed · `1026` Charging dock not found · `1052` Change mop reminder · `1053` Obstacle · `1061` Resuming cleaning after position retrieved · `1062` Unable to locate starting new map · `1068` Relocate failed return to charge · `1071` Relocate success · `1088` Relocate failed · `1140` Mop only mode disabled. Unknown codes produce `Unhandled Evt code: '<code>'`.

Stop reasons in clean logs: only passed through (`stopReason`); issue #265 contains a contributor-supplied map (0 CLEAN_SUCCESSFUL, 1 BATTERY_LOW, 2 STOPPED_BY_APP, …) that the maintainer said "doesn't fit every case" **[V via WebFetch of issue #265; mapping itself U]**.

### 2.7 What ioBroker actually sends to a T9+ (default config, lib 0.9.6-beta.12)

From `lib/adapterQueue.js` (commands 250 ms apart; standard set repeated every `pollingInterval`, default 120 000 ms, minimum 60 000 — `main.js:89, 161-163`) combined with §2.2 **[V for the queue, I for the resolved wire names]**:

* On `ready` (`addInitialGetCommands` + `addStandardGetCommands`): `getNetInfo`; `getCleanInfo_V2`; `getBattery`; `getChargeState`; `getPos`; `getSched_V2`; `getCleanPreference`; `getMapState` + `getMajorMap` + `getCachedMapInfo` (then per map `getMapSet ar`, `getMapSubSet ar` per area, `getMapSet vw`/`mw`, `getMapSubSet` per wall, optionally `getMapInfo`); `getLifeSpan ["brush"]`, `["sideBrush"]`, `["heap"]`, `["unitCare"]` (+ `["dModule"]` only if `consumable.airFreshener` is enabled in config); `getTotalStats`; **HTTP GET clean-result log API** (§3.4); `getVolume`; `getSleep`; `getWaterInfo` (twice-queued aliases de-duplicated by name only, so `GetWaterBoxInfo` and `GetWaterLevel` both go out); `getCleanCount`; `getRecognization`; `getSpeed`; `getAdvancedMode`; (+ `getCarpertPressure` / `getAutoEmpty` only if enabled in config).
* Not polled for V2 models: `getBlock`, `getBreakPoint`, `getDusterRemind` (`lib/adapterQueue.js:122-136`) — the adapter relies on `onFwBuryPoint` `bd_setting` (keys `DND`, `continue`, `mopremind`) to trigger them **[V]**. If a server/broker does not deliver `onFwBuryPoint` to the client, those ioBroker states never fill **[I]**.
* Events the adapter subscribes to (`main.js`, `vacbot.on('…')`): `ready ChargeState CleanReport WaterLevel WaterBoxInfo CarpetPressure CleanPreference VoiceAssistantState BorderSpin MopOnlyMode SweepMode AirDryingState WashInterval WorkMode CarpetInfo StationState DryingDuration AICleanItemState StationInfo DusterRemind WaterBoxMoppingType WaterBoxScrubbingType DustCaseInfo SleepStatus CleanSpeed DoNotDisturbEnabled ContinuousCleaningEnabled AdvancedMode TrueDetect AutoEmptyStatus ChargeMode Volume CleanCount BatteryInfo LifeSpan_filter LifeSpan_main_brush LifeSpan_side_brush LifeSpan_unit_care LifeSpan_round_mop LifeSpan_air_freshener LifeSpan Evt LastError Debug Schedule NetworkInfo RelocationState Position ChargingPosition CurrentMapName CurrentMapIndex CurrentMapMID Maps MapSpotAreas MapSpotAreaInfo MapVirtualBoundaries MapVirtualBoundaryInfo MapImage CurrentCustomAreaValues CurrentSpotAreas LastUsedAreaValues CleanSum CleanLog LastCleanLogs CurrentStats HeaderInfo … messageReceived genericCommandPayload disconnect` **[V]**. `AutoEmptyStatus.stationActive` (status 1) is used to reset the "dustbox removed" history (`main.js:617-628`).

### 2.8 Sample payloads present in the repos

There are very few; all are synthetic unit-test inputs or code comments, none is labelled as a T9+ capture **[V]**:

| Where | Sample |
|---|---|
| EDJS-A `test/ecovacs.listenerLifecycle.test.js:66` | topic `iot/atr/onBattery/did1/yna5xi/devres/j` |
| EDJS-A `test/ecovacs.messageRouting.test.js:201` | `reportStats` → `{ area: 10, time: 300, type: 'auto' }` |
| same :278 / :291 / :332 | `onSpeed_V2` → `{ speed: 2 }`; `onMapSet_V2` → `{}`; `onMapSet` → `{ mid: '123', type: 'sa' }` |
| same :418-420 | `onBattery` envelope → payload `{ value: 123 }` |
| same :456 | header `{ fwVer: '2.0.0', hwVer: '1.0.1' }` |
| EDJS-A `test/botState.test.js` (default test device class is `ucn2xe`, L12) | `handleBattery({ value: 80, isLow: 0 })`; `handleChargeState({ isCharging: 0, mode: 'wireless' })`; `handleWaterInfo({ amount: 2, enable: 1, type: 2 })`, `({ amount: 2, enable: 1, sweepType: 1 })`; `handleNetInfo({ ip: '192.168.1.1', ssid: 'Home', rssi: -55, mac: 'AA:BB:CC:DD:EE:FF' })`; `handleBlock({ enable: 1, start: '22:00', end: '07:00' })`; `handleAutoEmpty({ enable: 1, status: 2 })`; `handleTotalStats({ area: '120', time: '3600', count: '5' })`; `handleDusterRemind({ enable: 1, period: 30 })`; `handleRecognization({ state: 1 })`; `handleLiveLaunchPwdState({ state: 'active', hasPwd: true })`; `handleStationState({ content: { type: 2 }, state: 1 })`; `handleTimeZone({ tzm: 60 })` |
| EDJS-M `mq.js:818` (comment) | `{"onAIMap":{"mid":"1839835603","totalCount":4},"onMapSet":{"mid":"1839835603","type":"svm","hasUnRead":0}}` |
| EDJS-M `mq.js:873` (comment) | `{"gid":"G1716202154868","index":"0000002865","ts":"1702804165007","cr":26,"rr":692}` |
| EDJS-A `docs/EVENTS.md:530-538` | emitted `TaskStarted` object `{"type":"bd_task-clean-move-start","triggerType":"none","failed":false,"stopReason":"none"}` |

---

## 3. Transport / cloud contract from this library's perspective

### 3.1 Login flow (both branches; EDJS-M `index.js`, `library/constants.js`)

Constants (`library/constants.js:3-42`) **[V]**:

```js
exports.AUTH_GL_API = 'https://gl-{country}-api.{domain}/v1/private/{country}/{lang}/{deviceId}/{appCode}/{appVersion}/{channel}/{deviceType}';
exports.AUTH_GL_OPENAPI = 'https://gl-{country}-openapi.{domain}/v1/global/auth/getAuthCode';
exports.REALM = 'ecouser.net';
exports.PORTAL_ECOUSER_API = 'https://api-app.dc-{continent}.ww.ecouser.net/api';
exports.PORTAL_ECOUSER_API_LEGACY = 'https://portal-{continent}.ecouser.net/api';
exports.PORTAL_ECOUSER_API_CN = 'https://portal.ecouser.net/api';
exports.APP_ECOUSER_API = 'https://portal-{continent}.ecouser.net/app';
exports.USER_API_PATH = 'users/user.do';
exports.USER_LOGIN_PATH = 'user/login';
exports.USER_GETAUTHCODE_PATH = 'user/getAuthCode';
exports.IOT_DEVMANAGER_PATH = 'iot/devmanager.do';
exports.CLEANLOGS_PATH = 'lg/log.do';
exports.CLEAN_RESULT_API = 'dln/api/log/clean_result/list';
```

| Step | Request | Key params | Expected response | Cite |
|---|---|---|---|---|
| 1 login | `GET https://gl-{country}-api.ecovacs.com/v1/private/{COUNTRY}/EN/{deviceId}/global_e/2.2.3/google_play/1/user/login` (CN: path `user/loginCheckMobile`, `.com`→`.cn`; yeedi: domain `yeedi.com`, `yd_global_e`, `1.3.0`) | query: `account`, `password` (MD5 hex of the password), `requestId` (md5 of a uniqid), `authTimespan` (ms), `authTimeZone=GMT-8`, `authAppkey=1520391301804`, `authSign` = md5(`appkey` + sorted `k=v` of meta+params + secret `6c319b2a5cd3e66e39159c2e28f2fce9`) | `{code:'0000', data:{uid, accessToken, …}}`; `'1005'` → "Incorrect account id or password" (EDJS-A also `'1010'`; `'1012'` invalid verification code; `'1013'` device verification required) | `index.js:47-82, 89-109, 140-159, 165-182, 189-235`; EDJS-A `index.js:555-582` |
| 2 auth code | `GET https://gl-{country}-openapi.ecovacs.com/v1/global/auth/getAuthCode` | `uid`, `accessToken`, `bizType=''`, `deviceId`, `authTimespan`, `openId=global`, `authAppkey=1520391491841`, `authSign` (secret `77ef58ce3afbe337da74aa8c5ab963a9`) | `{code:'0000', data:{authCode}}` | `index.js:71-75, 116-130, 199-204` |
| 3 loginByItToken | `POST {portal}/users/user.do` JSON | `{"todo":"loginByItToken","edition":"ECOGLOBLE","userId":<uid>,"token":<authCode>,"realm":"ecouser.net","resource":<deviceId[0:8]>,"org":"ECOWW","last":"","country":<COUNTRY>}` (yeedi `ECOYDWW`; CN `ECOCN`/`ECOYDCN`, country `"Chinese"`) | must contain `result:'ok'` (or `ret:'ok'` or `msg:'success'`); reads `token` (the "user access token") and `userId`; EDJS-A also `last` (token validity in ms, default 7 days) and retries on `{"result":"fail","error":"set token error."}` and HTTP 502 | `index.js:260-325`; EDJS-A `index.js:100-124, 604-640` |
| 4 device list | `POST {portal}/users/user.do` | `{"todo":"GetDeviceList","userid":<uid>,"auth":{"with":"users","userid":<uid>,"realm":"ecouser.net","token":<token>,"resource":<resource>}}` | `devices[]` | `index.js:366-392` |
| 5 global device list | `POST {portal}/appsvr/app.do` | same body with `"todo":"GetGlobalDeviceList"` | `devices[]`; merged into list 4 by `did` (global entry replaces the plain one, `deviceNumber` = index in list 4) | `index.js:388-413` |
| (optional) | `POST {portal}/pim/product/getConfigProducts` `{"todo":"GetConfigProducts", userid, auth}` | | `data` | `index.js:342-359` — not called by ioBroker |

`{portal}` = `https://api-app.dc-{continent}.ww.ecouser.net/api`, except country `CN` → `https://portal.ecouser.net/api`, and country/continent `WW` → `https://portal-ww.ecouser.net/api` (`index.js:272-278`) **[V]**. Continent comes from `countries.json` (EU 54 countries, AS 51, NA 41, WW 106 — e.g. `DE→EU`, `US→NA`, `JP→AS`, `AU→WW`, `CN→WW`) **[V]**. Headers: `Content-Type: application/json`, explicit `Content-Length` **[V]**.

Device-list fields the library reads: `did`, `class`, `resource`, `company` (`'eco-ng'` ⇒ MQTT; EDJS-M `index.js:525-527`), `nick`, `deviceName`, `icon`, plus `name` in the typedef (EDJS-A `index.js:14-24`; `library/vacBot.js:1064-1098`) **[V]**. Nothing else (`UILogicId`, `model`, `materialNo`, `status`, `service.jmq/mqs`, `otaUpgrade` …) is used.

EDJS-A only — device verification (new 2026 cloud behaviour, changelog commit `f1ae56e`): on login code `1013` the client must call `common/getConfig` (key `PUBLIC.KEY.CONFIG`), `user/sendEmailVerifyCode`, `user/verifyDevice` on the same `gl-…-api` host with `appVersion 3.14.0` (`library/constants.js:18-24`, `index.js:130-180, 425-500`) **[V]**. Irrelevant to a server that never answers `1013`.

### 3.2 Sending a command (REST → cloud → robot)

`POST {portal}/iot/devmanager.do?cv=1.94.78&t=a&av=2.2.4&mid=<toType>&did=<toId>&td=<td>&u=<userid>` (yeedi: `cv=1.94.76&t=a&av=1.3.0`) with header `User-Agent: Dalvik/2.1.0 (Linux; U; Android 5.1.1; A5010 Build/LMY48Z)` and the JSON body of §2.1 (`library/ecovacsMQTT.js:114-147`) **[V]**.

* The query string is exactly `cv`, `t`, `av`, `mid`, `did`, `td`, `u`. There is **no** `apn`, `fmt`, `res` or `ct` parameter anywhere in either branch **[V: grep]** (those belong to the newer app/deebot-client style).
* The only `td` values this library ever sends are `q` (device commands) and, on `lg/log.do`, the command name `GetCleanLogs`. It never sends `PollSCResult`, `HasUnreadMsg`, `GetLastCleanLog`, and never calls `/api/dim/devmanager.do`, `jmq-ngiot-*`, or `appsvr/service/list` **[V: grep over both branches and IOB]**.
* axios default timeout (none) applies; the library waits for the HTTP response **[V: no `timeout` option]**. EDJS-A retries HTTP 502 (`tools.withRetry`).

### 3.3 Cleaning logs

* **Not T9-based** (950, T8, N8): `POST {portal}/lg/log.do?cv=…&t=a&av=…` body `{"did":<did>,"country":<COUNTRY>,"td":"GetCleanLogs","auth":{…},"resource":<robot resource>}`; expects `{"ret":"ok","logs":[{id, ts, area, last, imageUrl, type, stopReason}]}` (also accepts `log` or `data` as the list key) (`library/950type/ecovacsMQTT_JSON.js:32-40`, `library/950type/vacBot.js:579-621`) **[V]**.
* **T9-based (T9, T10, T20, X1, X2 — so `lhbd50`)**: `run('GetCleanLogs')` does **not** use `lg/log.do`; it calls `callCleanResultsLogsApi()` (`library/950type/vacBot.js:1714-1741`, `library/vacBot.js:1142-1202`) **[V]**:

```
GET https://portal-{continent}.ecouser.net/app/dln/api/log/clean_result/list?auth=<JSON string of {realm,with,userid,token,resource}>&channel=google_play&did=<did>&et1=<ms>&defaultLang=EN&logType=clean&reqid=%23%23REQID%23%23&res=<robot resource>&size=20&version=v2
headers: Authorization: Bearer <token>; token: <token>; appid: ecovacs; plat: android; userid: <uid>;
         user-agent: EcovacsHome/2.3.7 (Linux; U; Android 5.1.1; A5010 Build/LMY48Z); v: 2.3.7; country: <COUNTRY>;
         sign: sha256("ecovacs" + "2ea31cf06e6711eaa0aff7b9558a534e" + <ms>); signType: sha256
```

  The response is fed to the same `handleCleanLogs` (list under `logs`/`log`/`data`). Note the base is `/app`, not `/api`, and the host is always `portal-{continent}.ecouser.net` (for CN the code replaces `.com`→`.cn`, which is a no-op on `ecouser.net`). Introduced in 0.9.1-alpha.4 ("(bhuebschen) Implemented cleaning log call for T9 based models"; branch `origin/test/T9/callCleanResultsLogsApi`, commits `4906679`, `36f4670`, `a759ce0`, 2022-12-09) **[V]**.
  In EDJS-M the promise has `.then(...)` but **no `.catch`** (`950type/vacBot.js:1716-1737`); a non-2xx answer rejects (`library/vacBot.js:1198-1200` re-throws) and becomes an unhandled promise rejection in the host process **[V for the code; I for the runtime effect]**. EDJS-A has the same shape (`library/managers/commandDispatcher.js:326-336`, `library/managers/historyManager.js:78-84`).
* Clean-log images for T9-based models are downloaded with the same signed headers (`downloadSecuredContent`, `library/vacBot.js:1209-1241`; IOB `main.js:1745-1790`) **[V]**.

### 3.4 MQTT

EDJS-M `library/ecovacs.js:47-54`, `library/ecovacsMQTT.js:21-108` **[V]**:

| Item | Value |
|---|---|
| Host | `mq-{continent}.ecouser.net` (CN: `mq.ecouser.net`); `msg-…` is only for XMPP models |
| Port / scheme | `8883`, `mqtts://` (EDJS-M: fixed; EDJS-A: overridable, §3.7) |
| Client id | `<uid>@ecouser/<resource>` where `resource = deviceId.substring(0, 8)` and `ecouser` = realm `ecouser.net` without TLD |
| Username | `<uid>@ecouser` |
| Password | the user access token from `loginByItToken` |
| Options | `protocolVersion: 4` (MQTT 3.1.1), `keepalive: 120`, **`rejectUnauthorized: false`** |
| Subscription | exactly one filter per robot: `iot/atr/+/<did>/<class>/<resource>/j` (QoS default 0) |
| Publishes | none — the library never publishes to MQTT |
| `ready` | emitted when the subscribe callback returns without error |

* The library does **not** use `jmq-ngiot-{continent}.dc.ww.ecouser.net` nor port 443; those hostnames do not occur in either branch **[V: grep]**.
* No `iot/p2p/...` subscription. An experimental branch `origin/mqtt-p2p-channel` (2021-10, commit `71c1f99` "Subscribe to p2p channel for MQTT/JSON models") subscribed to `iot/p2p/+/+/+/+/<did>/<class>/<resource>/q/+/j` to observe other clients' `set*` commands for `CarpertPressure, DusterRemind, Sleep, Speed, TotalStats, Volume, WaterInfo`; it was never merged **[V: `git diff 59b7896 origin/mqtt-p2p-channel`]**. Its comment documents the p2p topic layout: `iot/p2p/[command]/[did_sender]/[sender_class]/[sender_resource]/[receiver_did]/[receiver_class]/[receiver_resource]/[qp]/[request_id]/[payload_type]`.
* EDJS-A comment on TLS (`library/ecovacsDeviceSession.js:59-66`): the cloud broker "presents a leaf certificate signed by a private "ECOVACS CA" and does not send that CA", hence no verification by default **[V]**.
* EDJS-A can share one MQTT connection between several robots of one account (`connectShared`) and reconnects with a new password after token refresh (`updateToken`) **[V]**.

### 3.5 How responses are matched

* EDJS-M: not matched over MQTT at all. The device's answer is the **synchronous HTTP response** to the `devmanager.do` POST (`resp`), dispatched under the request's own command name. The `id` in `body.data` is never compared with anything (`library/ecovacsMQTT.js:191-214`, `mq.js:66-76`) **[V]**. For non-950 models a `commandsSent[id]` table exists but is skipped for 950type (`library/vacBot.js:1104-1110`).
* EDJS-A: adds a `PendingCommandRegistry` for `runAsync()`: a pending promise keyed by the command's `id` and an *expected event name* is resolved when that event is emitted while the response of that same command is being dispatched (`library/ecovacsDeviceSession.js:351-452, 481-490, 719-734`) — still driven by the HTTP response, not by MQTT correlation **[V]**.
* Unsolicited state changes come only through `iot/atr/...` broadcasts.

### 3.6 Which calls hit BUMPER endpoints

| # | Library call | BUMPER route | Result |
|---|---|---|---|
| 1 | `GET /v1/private/{country}/{lang}/{deviceId}/{appCode}/{appVersion}/{channel}/{deviceType}/user/login` | `bumper/plugins/bumper_confserver_v1_private_user.py:23` (`/private/{country}/{language}/{devid}/{apptype}/{appversion}/{devtype}/{aid}/user/login`) → `ConfServer_AuthHandler.login` (`bumper/confserver.py:545`) → `_auth_any` when `use_auth` is `False` (default, `bumper/__init__.py:60`) | matches (7 path params each). Returns `{"code":"0000","data":{accessToken, uid:"fuid_<user>", …}}`; account/password/signature ignored **[V]** |
| 2 | `GET /v1/global/auth/getAuthCode` | `bumper/plugins/bumper_confserver_v1_global_auth.py:21` → `get_AuthCode` (`bumper/confserver.py:617-676`) reads `deviceId`, `accessToken`, `uid` from the query | matches; `data.authCode` = `"<country>_<uuid hex>"` **[V]** |
| 3 | `POST /api/users/user.do` `loginByItToken` | `bumper/plugins/bumper_confserver_portal_users.py:68-77` | matches: `userId` present → `check_authcode(userId, token)` → `{"resource", "result":"ok", "todo":"result", "token": <the auth code itself>, "userId"}`. No `last` (EDJS-A falls back to 7 days) **[V]** |
| 4 | `POST /api/users/user.do` `GetDeviceList` | same file L91-96 | matches; returns every bot row: `class, company, did, name, nick, resource, mqtt_connection, xmpp_connection` (`bumper/models.py:23-33`) **[V]** |
| 5 | `POST /api/appsvr/app.do` `GetGlobalDeviceList` | `bumper/plugins/bumper_confserver_portal_appsvr.py:39-57` → `bot_toEcoVacsHome_JSON` (`bumper/db.py:374-397`) adds `UILogicId, ota, icon, model, pip, deviceName, materialNo, product_category, status` | matches; `lhbd50` is in `EcoVacsHomeProducts` so the bot is listed with `deviceName "DEEBOT T9+"` and its icon URL **[V]** |
| 6 | `POST /api/iot/devmanager.do?…` (`td:"q"`) | `bumper/plugins/bumper_confserver_portal_iot.py:22, 28-60` → `MQTTHelperBot.send_command` (`bumper/mqttserver.py:177-208`) | matches: published to `iot/p2p/<cmdName>/helperbot/bumper/helperbot/<toId>/<toType>/<toRes>/q/<reqid>/j` with `json.dumps(payload)`; answer `{"id":<reqid>,"ret":"ok","resp":<robot JSON>}` or after 10 s `{"id","errno":500,"ret":"fail","debug":"wait for response timed out"}` — both shapes are what the library expects **[V]** |
| 7 | `POST /api/lg/log.do` (`td:"GetCleanLogs"`, non-T9-based JSON models only) | `bumper/plugins/bumper_confserver_portal_lg.py` | route exists but is XML-only (see §6 M-5). Not used for a T9+ **[V]** |
| 8 | `GET /app/dln/api/log/clean_result/list` (T9-based clean logs) | **none** — BUMPER has no `/app/` sub-application; sub-apps are `/v1/`, `/v2/`, `/api/`, `/upload/` (`bumper/confserver.py:74-77`) | HTTP 404 **[V: no route; I: 404]** |
| 9 | `POST /api/pim/product/getConfigProducts` (optional library method) | none (pim routes: `getProductIotMap`, `file/get/{id}`, `getConfignetAll`, `getConfigGroups`, `dictionary/getErrDetail`, `software/config/batch`) | HTTP 404; only matters to callers of `getConfigProducts()` **[V]** |
| 10 | MQTT connect to `mq-{continent}.ecouser.net:8883` | `MQTTServer` on port 8883 TLS (`bumper/__init__.py:208`, `bumper/mqttserver.py:234-284`); auth plugin L380-456: client id contains `@` and `ecouser` → client branch; password checked with `check_authcode(uid, password)` or accepted when `use_auth` is `False` | matches (the token *is* the auth code, see row 3) **[V]** |
| 11 | MQTT subscribe `iot/atr/+/<did>/<class>/<res>/j` | broker has no topic ACL plugin (only the auth plugin is configured, `bumper/mqttserver.py:272-277`) | allowed; robot publishes are fanned out by the broker **[V for config; I for delivery]** |

### 3.7 Explicit Bumper support, and how to point these clients at a Bumper server

* **ecovacs-deebot.js and ioBroker.ecovacs-deebot contain no Bumper support.** A case-insensitive search for "bumper" finds only two attribution lines in EDJS-A (`library/models.js:12`, `docs/MODELS.md:106`: `productIotMap.json` "sourced from the public bumper repository by MVladislav") and nothing in EDJS-M or IOB **[V: grep]**. There is no "custom server", "verify SSL" or CA option in the adapter (`io-package.json` native options; `main.js:148-198`) **[V]**.
* All REST hostnames are compile-time constants (`library/constants.js`); there is no override parameter or environment variable **[V]**.
* MQTT host override:
  * EDJS-M: the bot constructors take `serverAddress` (`library/950type/vacBot.js:32`, `library/ecovacs.js:34-39`) but `EcovacsAPI.getVacBot()` always passes `''` (`index.js:486`), and the port cannot be passed through the bot constructor (`library/vacBot.js:148` omits it → 8883). Reachable only by instantiating `library/950type_v2/vacBot` directly **[V]**.
  * EDJS-A: `api.getDeviceObj(vacuum, {serverAddress, serverPort, protocol: 'mqtt'|'mqtts', rejectUnauthorized})` (`index.js:779-817`, `library/ecovacsDeviceSession.js:36-66`, tests in `test/ecovacs.endpointOverride.test.js`). The doc comment says these are "mainly for local testing" against an in-process broker **[V]**.
* HTTPS certificate verification is Node's default (no `httpsAgent`/`rejectUnauthorized` for axios anywhere) **[V: grep]**; only the MQTT socket skips verification.

Therefore, to use either client with Bumper **[I — derived from the above; not described by the projects and not tested here]**:

1. **DNS**: on the machine running Node/ioBroker, resolve to the Bumper host at least: `gl-<cc>-api.ecovacs.com`, `gl-<cc>-openapi.ecovacs.com`, `api-app.dc-<continent>.ww.ecouser.net` (or `portal-ww.ecouser.net` for WW countries, `portal.ecouser.net` for CN), `portal-<continent>.ecouser.net` (T9 clean logs), `mq-<continent>.ecouser.net`. The wildcard overrides in `/home/user/bumper/docs/DNS_Setup.md` (`address=/ecouser.net/…`, `address=/ecovacs.com/…`) cover all of them.
2. **Trust**: start Node with `NODE_EXTRA_CA_CERTS=<bumper ca.crt>` so the three HTTPS hosts verify; the server certificate must carry SANs for those names (see §6 M-2 for the `dc-<continent>` gap).
3. **Ports**: Bumper must listen on 443 (HTTPS) and 8883 (MQTT) because the clients cannot change them (EDJS-A can change only the MQTT port).
4. **Credentials**: any e-mail/password works while `bumper.use_auth` is `False`; the country code decides the hostnames.
5. EDJS-A only: alternatively pass `{serverAddress: '<bumper ip>', serverPort: 8883}` to `getDeviceObj()` for MQTT and keep DNS for REST.

For comparison, the Home-Assistant custom components had a first-class "Bumper" mode (§5).

---

## 4. T9 / T9+ notes, quirks, issues, changelog entries

| # | Finding | Source | Status |
|---|---|---|---|
| Q-1 | T9 support history in the library: "Add config for T9/T9+" (`30e611e`, 2021-04-10); "Correct deviceClassLink for T9+" (`cb4de31`, 2021-05-24); "Add DEEBOT T9 AIVI Plus" (`b9da2b1`, 2021-06-08); "Add T9 AIVI (Chinese version from AliExpress)" (`a02b73f`, 2021-08-12); "Add another T9+ variant" (`2af012f`, 2021-10-05); "Start implement V2 commands for newer models (e.g. T8/T9 series)" (`0a8f2ef`, 2021-11-27); "Add '950type_V2' to model dictionary (e.g. N8/T8/T9/X1 series)" (`fb01e5c`, 2022-05-16) | `git log --grep=T9` on the clone | [V] |
| Q-2 | **Compressed room outlines**: on a T9+ `getMapSubSet` returned `value` as an encoded string with `"compress":1`, `"totalCount":102`, `"valueSize":1107` (another sample `186` / `1967`), starting `XQAABADVAAAAAByMgwBkPYS7zQalrYrx1hSCG6giOMQs…`; decoded it is `-4775,-575;-4775,125;-4725,125;-4675,75;…`. Fixed by reusing the map-piece decoder (base64 + LZMA). Changelog: "Handle compressed spot area boundary data (e.g. T9 series)" | issue #78 "GetSpotAreaInfo reports cryptical string instead of coordinates (T9+)" (WebFetch); `950type/vacBot.js:1000-1003`; `mapTemplate.js:420-430`; README history `80d36a5` | [V] code, [V via WebFetch] issue text |
| Q-3 | **Custom room names**: "Handle custom names for spot areas (e.g. T9 Series)" — `getMapSubSet` carries `name` | commit `c4c5ddb` (2021-05-11); `950type/vacBot.js:1004-1007`; issue #87 "currentSpotAreaID returns "void" for T9" (title only) | [V] |
| Q-4 | **TrueDetect on T9**: README known issue "TrueDetect commands not working yet (tested on T9)" until 0.8.1-beta.0 (2022-05-15); the code now routes T8/T9 to `getRecognization`/`setRecognization` (`7fd8d44` 2023-04-09 "Improve commands for obstacle detection", `389541e` 2024-02-07) | `git show e8f65fc -- README.md`; `950type/vacBot.js:1499-1505` | [V]; that `getTrueDetect` fails on a T9 is the implied reason [I] |
| Q-5 | README known issue "The combined map data object does not work with T9 series" — removed 2022-05-15 | `git show e8f65fc -- README.md` | [V] |
| Q-6 | **Cleaning log**: README known issue "The cleaning log has an empty result on T9 series" (until 0.9.2, 2023-02-03); ioBroker README known issue "Some "cleaninglog" states are empty on T9 series ("last20Logs", "lastCleaningDate" and "lastCleaningMapImageURL")" (removed 2022-12-27). Fix = the `clean_result/list` API of §3.3. Maintainer in issue #265: `run('GetCleanLogs')` "should work since version 0.9.1-alpha.4 for the T9 series"; he was "unsure" `GetCleanSum` works on T9-based models | `git show ead3de3 -- README.md`; IOB `git show b88249b -- README.md`; issue #265 (WebFetch) | [V] / [V via WebFetch] |
| Q-7 | **Go to position**: "Use new command to fix native goToPosition function for T9 based models"; "Added MapPoint_V2 shortcut command for T9 based models" (`clean_V2` type `mapPoint`) | IOB README history `f3258c9`/`d563b11`; library README history `0001fd2`; `950type/vacBot.js:1902-1920` | [V] |
| Q-8 | **Air freshener**: issue #283 (open): toggling "Air Freshening" in the app on a T9-series robot produced no regular event, only `onFwBuryPoint` `bd_setting` with `aromamode` 0/1 (firmware `2.5.5`, hw `0.1.1`). The maintainer added the `AromaMode` event (0.9.2-alpha.4) and stated he does not own such a device and does not know the get/set command names; `setAromaMode`/`getAromaMode` were his *guesses* only | issue #283 (WebFetch); `mq.js:1030-1035` | [V via WebFetch]; real command names [U] |
| Q-9 | Life-span `dModule`: "Add unitCare and dModule to dictionary" (`62fa37f`, 2022-04-01), removed (`542da10`), re-added as `air_freshener` (`d061362`, `572f856`, 2023-02); ioBroker 1.4.13 "Added Air Freshener life span component" (config-gated) | git log; IOB changelog archive (WebFetch) | [V] |
| Q-10 | **Auto-empty**: ioBroker 1.3.4 "Implemented some experimental functions for auto empty stations"; 1.4.11 "Added channel for the auto empty station (incl. dust bag full)" and "Automatically set the last time dustbox removed when the dust bag has been emptied by the auto empty station"; library 0.9.2 "Some improvements for auto empty station…" | IOB changelog archive (WebFetch); library README history `ead3de3` | [V via WebFetch] / [V] |
| Q-11 | T8/T9 feature notes from ioBroker changelog: 1.4.0 `cleanCount`, `trueDetect`, `unitCare` "(T8/T9/X1 series)"; 1.4.2 cleaning-cloth reminder and auto-boost suction "(OZMO 920/950, T8/T9 series)"; 1.4.3 Clean Preference "(e.g. T8/T9 series)"; 1.4.9 "Several improvements for T9 based models (e.g. N8/T9/T10/X1)" | IOB changelog archive (WebFetch); IOB `git log -S"T9" -- README.md` | [V] |
| Q-12 | Library changelog: "Handle FwBuryPoint messages (e.g. T8/T9 series, experimental)", "Handle some additional events (e.g. T8/T9 series)", "Added commands to enable/disable Clean Preference (e.g. T8/T9 series)" (0.8.1); "(bhuebschen) Added some commands for T9 series and yeedi mop station" (0.9.1-alpha.4, commit `0de3b24` "again more commands (yedi, t9, airbot)" which also added error codes) | library README history `0c9b005`, `4bffc1b`, `0001fd2` | [V] |
| Q-13 | Firmware versions: the only T9-series firmware string in any source read is `fwVer 2.5.5` / `hwVer 0.1.1` (issue #283). The library does not gate behaviour on firmware; it only re-emits `HeaderInfo` | issue #283; `mq.js:106-115` | [V via WebFetch] |
| Q-14 | `onEvt`: "Rare event, little is known about it yet" / "TODO: Find out the value of the 'Evt' message"; ioBroker only logs it | `mq.js:325-332`; `950type/vacBot.js:378-398`; IOB `main.js:708-710` | [V] |
| Q-15 | `onStats`/`reportStats` extra keys `avoidCount`, `aiopen`, `aitypes` (obstacle avoidance counters) are parsed for AIVI-capable models; the library logs "whoops ... there might be something in the way" | `950type/vacBot.js:781-799` | [V]; whether a non-AIVI T9+ sends them [U] |
| Q-16 | 0.9.6 README known issue: "Map image generation is unstable on 32-bit systems and has limited functionality for newer series like X1 or X2" (T9 not named) | EDJS-M `README.md` | [V] |
| Q-17 | A 2022 experiment (`origin/test/GetMapInfo_V2`, commit `144e81a`) synthesised a `getCachedMapInfo` answer from a `getMapInfo_V2` response for yeedi; kept today only as the `p5nx9u`/`vthpeg` yeedi workaround | `git diff f3520ae origin/test/GetMapInfo_V2`; `950type/vacBot.js:1539-1545` | [V] |

Third-party forum/search hits (not primary sources, **[U]**): an ioBroker forum thread where a user with a T9+ and T8+ reported that "some data on the T9+ wasn't being written" and was pointed to the adapter's known-issues section (consistent with Q-6); a Homey user wanting to disable auto-empty at night on a T9+.

---

## 5. Legacy projects: origin of the JSON protocol, relay semantics, Bumper compatibility

### 5.1 Lineage

| Project | Protocol scope | Evidence |
|---|---|---|
| **SUCKS** (`wpietri/sucks`) | XMPP/XML only. Login at `https://eco-{country}-api.ecovacs.com/v1/private/…`, user API `https://users-{continent}.ecouser.net:8000/user.do`, XMPP `msg-{continent}.ecouser.net:5223`. No MQTT, no JSON commands, no Bumper mention. `VacBot(…, server_address=None)` allows a custom XMPP server | `sucks/__init__.py:100-101, 244, 273, 423-434` **[V]** |
| **OZMO** (`Ligio/ozmo`) | Despite its name, the clone is a renamed copy of Brian Martin's (`bmartin5692`, the Bumper author) fork of sucks (commits by "Brian Martin" up to 2019-07, then "Marco Lijoi" 2019-08 "renamings"). It adds the **REST → MQTT relay for "IOT MQ" devices with XML payloads** (`"payloadType": "x"`), i.e. the MQTT/XML generation (Deebot 900/600 etc.). **It contains no JSON (`"j"`) payload code and nothing specific to the OZMO 950** | `git log`; `ozmo/__init__.py:690-862` (`payloadType` only `"x"`, L814); `protocol.md:76-140` **[V]** |
| **DOZ** (`deebotozmo`, And3rsL, first commit 2020-02-03) | **This is where the OZMO 950 JSON protocol first appears** among the sources read. README: "BASED ON wpietri/sucks original LIBRARY" / "DeebotOzmo 950 … Currently known to work with the Ecovacs Deebot 950". Same class skeleton as OZMO (`EcoVacsIOTMQ`), with the payload switched to JSON | `fae068a:README.md`, `fae068a:deebotozmo/__init__.py` **[V]** |
| **DHA** (And3rsL/Deebot-for-Home-Assistant, 2021-11) | HA front end; `requirements: ["deebotozmo==3.0.1"]`; protocol code not in this repo | `custom_components/deebot/manifest.json` **[V]** |
| **D4HA** (DeebotUniverse, archived 2024-04 "Time to say goodbye as custom component") | HA front end; `requirements: ["deebot-client==5.1.0", …]` | `custom_components/deebot/manifest.json` **[V]** |
| ecovacs-deebot.js | README credits: "Special thanks to @edenhaus for the ongoing exchange and to @wpietri for the foundational reverse engineering of the protocol" | EDJS-M `README.md` **[V]** |

So the statement "Ligio/ozmo is the original OZMO 950 JSON reverse engineering" is **not supported by the clone**: OZMO documents and implements the transport (portal REST relay + `iot/atr` subscription) in XML form; the JSON envelope first shows up in DOZ **[V]**.

### 5.2 Envelope and relay semantics confirmed by the older code

OZMO `protocol.md:104-140` **[V]** (verbatim excerpts):

> "It then subscribes to a topic where various status and result messages are published by the device. The topic looks like this: `iot/atr/+/{deviceID}/{deviceClass}/{deviceResource}/+`"
>
> "For IOT MQ devices the app sends commands to the device over a Rest API utilizing the secret that comes from the earlier HTTPS calls. … `https://portal-{continent}.ecouser.net/api/iot/devmanager.do`"

```json
{
    "auth": {
    "realm": "ecouser.net",
    "resource": "resource",
    "token": "token",
    "userid": "userid",
    "with": "users",
},
"cmdName": "cmd.name",
"payload": "cmd.args",            
"payloadType": "x",
"td": "q",
"toId": "vacuum.serial",
"toRes": "vacuum.resource",
"toType": "vacuum.class"
}   
```

OZMO code **[V]**: MQTT host `mq-{continent}.ecouser.net:8883` (`ozmo/__init__.py:709-710`); client id `user@domain/resource`, username `user@domain` (domain = `ecouser`), password = secret (L701, L720); TLS with `CERT_NONE` and `tls_insecure_set(True)` (L731-735, with the comment "This is pretty insecure and accepts any cert"); REST call returns `{}` on `{"ret":"fail","debug":"wait for response timed out"}` (L851-856); "td commands" such as `GetCleanLogs` use the flatter body `{"auth", "td": <name>, "did", "resource"}` (L821-834) — the same shape ecovacs-deebot.js still sends to `lg/log.do`.

DOZ `deebotozmo/__init__.py` at `fae068a`, L721-770 **[V]** — the first JSON envelope:

```python
        payloadRequest['header'] = OrderedDict()
        payloadRequest['header']['pri'] = '2'
        payloadRequest['header']['ts'] = datetime.datetime.now().timestamp()
        payloadRequest['header']['tmz'] = 480
        payloadRequest['header']['ver'] = '0.0.22'
        
        if len(cmd.args) > 0:
            payloadRequest['body'] = OrderedDict()
            payloadRequest['body']['data'] = cmd.args
			
        payload = payloadRequest
        payloadType = "j"
        ...
            "cmdName": cmd.name,            
            "payload": payload,  
            "payloadType": payloadType,
            "td": "q",
            "toId": recipient,
            "toRes": self.vacuum['resource'],
            "toType": self.vacuum['class']
        ...
        url = (EcoVacsAPI.PORTAL_URL_FORMAT + "/iot/devmanager.do?mid=" + params['toType'] + "&did=" + params['toId'] + "&td=" + params['td'] + "&u=" + params['auth']['userid'] + "&cv=1.67.3&t=a&av=1.3.1").format(continent=self.continent)
        ...
                        'User-Agent': 'Dalvik/2.1.0 (Linux; U; Android 5.1.1; A5010 Build/LMY48Z)',
```

with the author's comment "All requests need to have this header -- not sure about timezone and ver". Differences to today's ecovacs-deebot.js envelope: `pri` `'2'` vs `'1'`; key **`tmz`** (2020) vs **`tzm`** (now); `ts` in seconds (float) vs milliseconds; `ver` `0.0.22` vs `0.0.50`; `body` omitted when no args vs always present; `cv=1.67.3&av=1.3.1` vs `cv=1.94.78&av=2.2.4`. Identical: `td:"q"`, `payloadType:"j"`, query `mid/did/td/u/cv/t/av`, the Dalvik user agent, response read from `message['resp']` with `body.msg == 'ok'`, events read as `event['body']['data']` (L427-487). Subscription in DOZ: `iot/atr/+/<did>/<class>/<resource>/+` (L702) **[V]**.

### 5.3 Bumper compatibility statements

* OZMO `ozmo/__init__.py:142-155` and DOZ L117-130 **[V]**: `str_to_bool_or_cert(s)` with the comment "User could provide a path to a CA Cert as well, which is useful for Bumper"; `verify_ssl` is threaded through every REST call, and `VacBot(..., server_address=None, ..., verify_ssl=True)` accepts `host:port` for MQTT (L712-718). These are the hooks written by the Bumper author for his own server.
* BUMPER `docs/Use_With_Sucks.md` tells users to use "the bmartin5692 fork of sucks. Especially if you have a newer bot like an Ozmo" **[V]**.
* DHA `custom_components/deebot/const.py:35-47` and D4HA `custom_components/deebot/const.py:40-52` **[V]**:

```python
CONF_BUMPER = "Bumper"
CONF_MODE_BUMPER = CONF_BUMPER
CONF_MODE_CLOUD = "Cloud (recommended)"
# Bumper has no auth and serves the urls for all countries/continents
BUMPER_CONFIGURATION = {
    CONF_CONTINENT: "eu",
    CONF_COUNTRY: "it",
    CONF_PASSWORD: CONF_BUMPER,
    CONF_USERNAME: CONF_BUMPER,
    CONF_VERIFY_SSL: False,  # required as bumper is using self signed certificates
}
```

  plus `get_bumper_device_id()` → `"Deebot-4-HA_<location>_<4 hex>"` (DHA `helpers.py:34-40`, D4HA `util.py:11-…`), UI text "Please select "Bumper" ONLY if you have a working bumper instance already" (`translations/en.json`), and a bug-report template asking "Cloud" vs "Bumper". In D4HA `verify_ssl=False` is applied to both the aiohttp session and the MQTT TLS context (`controller.py:48-76`). Hostnames are still the Ecovacs ones (country `it`, continent `eu`), so DNS redirection is required there too **[V for code, I for the DNS conclusion]**.
* DHA README "Know working models": Deebot ozmo T8+, T8, T8 AIVI, T5, 960, 950, 920, "Possibly all models after 2019" — no T9 listed **[V]**.

---

## 6. Cross-check against `/home/user/bumper`: concrete mismatches for these clients with a T9+

Severity: **B** = breaks the client or a visible feature; **D** = degraded/incorrect but tolerated; **N** = note, no effect on these clients.

| ID | Sev | Mismatch | Client side | Bumper side | Status |
|---|---|---|---|---|---|
| M-1 | **B** | **T9-based clean-log endpoint missing.** `GET https://portal-{continent}.ecouser.net/app/dln/api/log/clean_result/list?...` has no route. In EDJS-M the rejected promise has no `.catch`, so each poll of `GetCleanLogs` (ioBroker: at start and on every interval while the log is "not acknowledged", plus after cleaning) raises an unhandled promise rejection in the adapter process; the cleaning-log states stay empty | EDJS-M `library/950type/vacBot.js:1714-1741`, `library/vacBot.js:1142-1202`; IOB `lib/adapterQueue.js:103-105, 180-190` | no `/app/` sub-app (`bumper/confserver.py:74-103`); no `dln`/`clean_result` string in `bumper/` | [V] code/absence; [I] runtime effect |
| M-2 | **B** (non-EU) | **Certificate SANs do not cover the portal host for NA/AS accounts.** The clients call `api-app.dc-{continent}.ww.ecouser.net` with normal certificate verification; `create_certs/Bumper_SAN.txt` lists `*.dc-eu.ww.ecouser.net` only (plus `*.ww.ecouser.net`, `*.dc.ww.ecouser.net`, `*.area.ww.ecouser.net`, `*.ecouser.net`, `*.ecovacs.com`, `*.ecovacs.net`). `api-app.dc-na.ww.ecouser.net` / `…dc-as…` match none of them. EU and WW (→ `portal-ww.ecouser.net`) are fine | `library/constants.js:7-9`; `index.js:272-278` | `/home/user/bumper/create_certs/Bumper_SAN.txt:1-10`; `docs/Create_Certs.md:134-143` | [V] lists; [I] TLS failure |
| M-3 | **B** | **No way to disable HTTPS verification or change hosts in these clients**, so Bumper's self-signed chain must be trusted via `NODE_EXTRA_CA_CERTS` and DNS must be redirected; neither project documents this, and Bumper's docs do not mention Node clients | no `httpsAgent`/`rejectUnauthorized` for axios; constants hard-coded | `docs/DNS_Setup.md`, `docs/Create_Certs.md` (no Node/ioBroker section) | [V] |
| M-4 | **B** | **Unknown `did` → HTTP 500 instead of a JSON error.** `bumper.bot_get(did)` returns `None` for a robot not (yet) in the DB; `bot["company"]` raises `TypeError`, is logged, and the handler returns `None`. The client then reports a network error (`-1`) for every command rather than `errno` | `library/ecovacsMQTT.js:199-208` | `bumper/plugins/bumper_confserver_portal_iot.py:37-39, 77-78` | [V] code; [I] 500 |
| M-5 | **B** (other JSON models; **N** for T9+) | **`lg/log.do` is XML-only.** It forces `payloadType "x"`, sends `<ctl count="30"/>` and parses the reply with `ET.fromstring(retcmd["resp"])`. A JSON robot will not answer an XML `GetCleanLogs` request → after 10 s the reply has no `resp` → `KeyError` → `{"id","errno":"0001","ret":"fail"}`. Affects OZMO 920/950, T8, N8 with these clients; the T9+ never calls it | `library/950type/command.js:882-890`; `library/950type/ecovacsMQTT_JSON.js:32-40` | `bumper/plugins/bumper_confserver_portal_lg.py:51-58, 70, 104` | [V] code; [I] behaviour |
| M-6 | D | **Offline robot is reported as timeout, not as offline.** `iot/devmanager.do` does not check `mqtt_connection` (the `dim` handler does): each command to an offline T9+ blocks 10 s and returns `errno 500`. The Ecovacs cloud returns `errno 4200` ("Robot not reachable" in `errorCodes.json`; EDJS-A turns it into `Availability {available:false}`). With ioBroker's ~25 start-up commands 250 ms apart this means ~25 parallel 10-s waits and 25 "Request Timeout" errors | EDJS-A `library/ecovacsDeviceSession.js:437-440`; `errorCodes.json` | `bumper/plugins/bumper_confserver_portal_iot.py:39-46` vs `bumper_confserver_portal_dim.py:40`; `bumper/mqttserver.py:91, 133-159` | [V] code; cloud's 4200 behaviour [V in library, U against the live cloud] |
| M-7 | D | **Helper bot not connected → HTTP body `null`.** `send_command` returns `None` when `client_is_connected` is false and `{}` on an exception; `web.json_response(None)` yields `null`. EDJS-M then throws on `response['result']` inside its own try/catch (logged only); no error event reaches the user | `library/ecovacsMQTT.js:210, 231-233` | `bumper/mqttserver.py:177-208` | [V] code; [I] effect |
| M-8 | D | **`GetGlobalDeviceList` omits bots whose class is not in `EcoVacsHomeProducts`** (the plain `GetDeviceList` still lists them, so these clients still work, without `deviceName`/`icon`). `lhbd50` and `ucn2xe` are present; whether `ipohi5`, `um2ywg`, `659yh8`, `626v6g`, `8kwdb4`, `kw9ayx` are present was not checked here | `index.js:401-413` | `bumper/plugins/bumper_confserver_portal_appsvr.py:39-48`; `bumper/db.py:374-397`; `bumper/models.py:1471-1508` | [V] |
| M-9 | D | **Product record differs from the PIM data these clients embed**: Bumper's `lhbd50` entry has no `smartType` (`"MQ_AP"`) and no `status`, and `supportType` is `{share, tmjl, assistant, alexa}` vs `{share}`. Not read by ecovacs-deebot.js; relevant only to fidelity of `getProductIotMap`/device list for other clients | EDJS-A `library/productIotMap.json:4124-4141` | `bumper/models.py:1471-1489` | [V] |
| M-10 | D | **Token = auth code; no expiry (`last`).** `loginByItToken` echoes the submitted auth code as the token. Works (MQTT password check uses `check_authcode`), but EDJS-A will assume 7-day validity and re-login on that schedule | EDJS-A `index.js:100-124` | `bumper/plugins/bumper_confserver_portal_users.py:68-77`; `bumper/db.py:286-299` | [V] |
| M-11 | D | **`loginByItToken` failure body is `{}`** when the auth code is unknown (the `if` has no `else` when `userId` is present): the client reports "Failure code undefined (undefined) for call loginByItToken" instead of an auth error | `index.js:288-292` | `bumper/plugins/bumper_confserver_portal_users.py:69-77` | [V] |
| M-12 | D | **Helper-bot `iot/atr/+` and `iot/p2p/+` subscriptions are 3-level filters** and cannot match 7-level `iot/atr/<evt>/<did>/<class>/<res>/j` topics. Not a problem for these clients (they subscribe themselves and the broker fans out; the broker-side plugin logs every publish via `on_broker_message_received`), but Bumper itself keeps no robot state from `atr`/`onFwBuryPoint`/`onAutoEmpty`/`onStats` | client: `library/ecovacsMQTT.js:37-49` | `bumper/mqttserver.py:111-117, 490-536` | [V] |
| M-13 | D | **`handle_helperbot_msg` indexes `topic.split("/")[6]` unconditionally** — any publish on a topic with fewer than 7 segments raises `IndexError` inside the broker plugin callback. Robot `atr`/`p2p` topics have ≥7 segments, so normal T9+ traffic is safe | — | `bumper/mqttserver.py:493-495` | [V] code; [I] risk |
| M-14 | N | These clients **never use** `apn/fmt/res/ct` query parameters, `dim/devmanager.do`, `appsvr/service/list`, `jmq-ngiot-*`, `PollSCResult`, `HasUnreadMsg`, `GetLastCleanLog`; Bumper's handling of those is not exercised by them | grep over EDJS-M/EDJS-A/IOB | — | [V] |
| M-15 | N | Robot-side behaviour assumed by the clients but outside Bumper's control and not verified here: that a T9+ answers `getCleanInfo_V2`, `getSched_V2`, `getRecognization`, `getAutoEmpty`, `getLifeSpan` with `dModule`, and that it publishes `onFwBuryPoint` on `iot/atr` when connected to a non-Ecovacs broker | §2 | relay only | [U] |

What does line up (no change needed for these clients) **[V]**: login path shape and `code "0000"` strings; `getAuthCode` on `/v1/global/auth/`; `users/user.do` `loginByItToken` + `GetDeviceList`; `appsvr/app.do` `GetGlobalDeviceList` (with `ret:"ok"`); `iot/devmanager.do` request fields (`cmdName`, `payload`, `payloadType:"j"`, `toId`, `toType`, `toRes`) and response `{"ret":"ok","resp":{…}}` / `errno 500`; MQTT on 8883 with client id `<uid>@ecouser/<resource>`; `company:"eco-ng"` set for robots registered through MQTT (`bumper/mqttserver.py:395-401`); `lhbd50` present in `EcoVacsHomeProducts`.

---

## 7. Open items / what could not be verified

1. No real T9+ (`lhbd50`) request/response capture exists in any source read; payload shapes in §2 are the library's parser expectations **[U for the robot side]**.
2. Real get/set command names for the air-freshener ("aroma") mode are unknown to the library maintainer (issue #283 is open); `DModule` payload keys `enabled`/`status` are read by the library but never shown in a sample **[U]**.
3. Whether a T9+ sends `onAutoEmpty` spontaneously when the station runs, and the exact `status` sequence (comment lists 0, 1, 2, 5), is only described in a code comment **[U]**.
4. Whether `getTotalStats` works on T9 firmware: maintainer "unsure" (issue #265) **[U]**.
5. GitHub issues were reachable only through the WebFetch summariser (API access to `mrbungle64/*` is not configured for this session; `github.com` HTML via curl returns 403). Issue contents in §2.5 and §4 are therefore paraphrased/re-tabulated by that tool, not byte-exact quotes.
6. The ioBroker forum statements in §4 come from a search-result summary, not a page that was read **[U]**.
7. An attempt to compute the EDJS-A effective properties by running the library's `tools.js` under Node was (correctly) blocked because the clones are untrusted and read-only; the table in §1.3 was derived by hand from the three source files and is marked **[I]**.
