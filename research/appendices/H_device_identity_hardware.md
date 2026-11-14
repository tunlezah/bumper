# H — DEEBOT T9+ device identity, variants, hardware, firmware, features, official docs

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Research agent H of 9. Date of research: 2026-11-14. Research only; nothing under `/home/user/bumper` was modified.

Confidence labels used throughout:

- **VERIFIED** — read directly in a primary artefact (local clone file, Ecovacs manual PDF, Ecovacs web page, device dictionary pasted by an owner in an issue).
- **REPORTED** — stated by a third party (issue comment, retailer listing, talk slide) and not independently confirmed.
- **INFERRED** — my deduction from verified facts; reasoning is given.
- **UNKNOWN** — looked for, not found. Do not fill in from memory.

---

## 0. Bottom line for the implementer

1. "T9+ support" is **not one class id**. A retail unit named "DEEBOT T9+" in the app has been observed with **two** different classes, both from real owners: `lhbd50` (model `DEEBOT_OZMO_T9PLUS`) and `um2ywg` (model `T9_PLUS_ECO_INT`). A third bundle, the Costco "DEEBOT TEO+" `626v6g` (model `T9_PLUS_COSTCO`), is the same product under another name. `/home/user/bumper/bumper/models.py` only has `lhbd50` (and the base T9 `ucn2xe`).
2. The whole WW (non-China) T9 family is six classes: `lhbd50`, `um2ywg`, `626v6g` (T9+ bundles), `ucn2xe`, `ipohi5` (T9 robot-only), `659yh8` (T9 AIVI). Five share `UILogicId` `T9_PRO_G`; the AIVI is `T9_AF_G`. Four of the six are missing from `/home/user/bumper/bumper/models.py`.
3. The class is **self-reported by the robot** in its MQTT client id (`{did}@{class}/{resource}`), and Bumper stores whatever arrives (`bumper/mqttserver.py` lines 389-401). The product map in `models.py` only matters for what Bumper *returns to apps/clients* (product list, name, icon, UILogicId). A robot with an unlisted class still connects, but app-side lookups for it will have no product entry.
4. A T9 (robot-only, `ucn2xe`/`ipohi5`) placed on a separately bought CH1918 Auto-Empty Station keeps its own class; the station is an accessory, not a different device class (INFERRED from the manual, which lists CH1918 as "Sold Separately" for model DLX13, and from the product map, which has distinct T9 and T9+ classes that differ only in bundle). So auto-empty commands must be accepted for the T9 classes too.
5. All T9-family classes are `smartType` `MQ_AP`: Wi-Fi SoftAP provisioning + MQTT/JSON ("V2" JSON command set). No Bluetooth provisioning (that starts with `BLAP2`/`MQ_APM` on later generations).
6. The robot's Wi-Fi is 2.4 GHz only (manual: 2400-2483.5 MHz, 802.11 b/g/n, WPA/WPA2 PSK, IPv4).
7. The non-AIVI T9/T9+ has no user-visible camera feature (no live video). It does have a structured-light sensor that Ecovacs itself calls a "camera ... used only to receive laser signals".

---

## 1. Device classes in the T9 family

### 1.1 Classes present in the local product maps (WW / `portal-ww.ecouser.net`)

Sources (all VERIFIED by reading the files):

- MV = `scratchpad/src/bumper-mvladislav/bumper/web/static_api/productIotMap.json` (repo HEAD 8bf91b9, 2026-11-12, 383 entries) — newest.
- EDJS = `scratchpad/src/ecovacs-deebot-js/library/productIotMap.json` (HEAD f1ae56e, 2026-07-19, 384 entries).
- EDEN = `scratchpad/src/bumper-edenhaus/bumper/web/plugins/api/pim/productIotMap.json` (HEAD 6e9f3de, 2025-09-09, 206 entries).
- HOME = `/home/user/bumper/bumper/models.py` (85 `classid` entries) and UPSTREAM = `scratchpad/src/bumper-upstream/bumper/models.py` (2021).

| class | name | model | UILogicId | materialNo (MV / EDJS+EDEN / HOME) | `_id` (= `pid`) | icon id | smartType | in MV | in EDJS | in EDEN | in HOME models.py | deebot-client hardware file | ecovacs-deebot.js `models.js` | ioBroker `deebotModel.js` |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `lhbd50` | DEEBOT T9+ | `DEEBOT_OZMO_T9PLUS` | `T9_PRO_G` | `110-2010-1401` / `110-2010-1001` / `110-2010-1001` | `5f88195e6cf8de0008ed7c11` | `603f51243b03f50007b6c2ca` | MQ_AP | yes | yes | yes | **yes** (line 1472) | `lhbd50.py` → symlink `um2ywg.py` → `x5d34r.py` | type `T9`, caps `vacuumBase, navigationBase, suctionMaxPlus, PLUS, moppingUltraHigh` | link `h18jkh` |
| `um2ywg` | DEEBOT T9+ | `T9_PLUS_ECO_INT` | `T9_PRO_G` | `110-2010-2201` / `110-2010-1102` / — | `608b9981fc527c00087fddf1` | `608b997e17c95b0008ff221f` | MQ_AP | yes | yes | yes | **MISSING** | `um2ywg.py` → symlink `x5d34r.py` | type `T9`, same caps as `lhbd50` | link `h18jkh` |
| `626v6g` | DEEBOT TEO+ | `T9_PLUS_COSTCO` | `T9_PRO_G` | `110-2010-2202` (all) / — | `636083207fe5cb0215de8577` | `6363621b7fe5cbdcc1de8582` | MQ_AP | yes | yes | yes | **MISSING** | `626v6g.py` → symlink `p95mgv.py` (T10 PLUS file, has station caps) | type **`T10`** (sic), caps `vacuumBase, navigationBase, suctionMaxPlus, PLUS, moppingUltraHigh` | not listed |
| `ucn2xe` | DEEBOT T9 | `DEEBOT_OZMO_T9` | `T9_PRO_G` | `110-2010-0501` / `110-2010-0301` / `110-2010-0301` | `5f8819156cf8de0008ed7c0d` | `603f510e3b03f50007b6c2c9` | MQ_AP | yes | yes | yes | **yes** (line 1491) | `ucn2xe.py` → symlink `x5d34r.py` | type `T9`, caps `vacuumBase, navigationBase, suctionMaxPlus, moppingUltraHigh, stationBaseOptional` | link `h18jkh` |
| `ipohi5` | DEEBOT T9 | `T9_ECO_INT` | `T9_PRO_G` | `110-2010-0902` / `110-2010-0402` / — | `608b98c9d18cbd0008e2fd72` | `608b98c51269020008a962db` | MQ_AP | yes | yes | yes | **MISSING** | `ipohi5.py` → symlink `x5d34r.py` | type `T9`, same caps as `ucn2xe` | link `h18jkh` |
| `659yh8` | DEEBOT T9 AIVI | `T9_AIVI_INT` | `T9_AF_G` | `110-2011-0101` (all) / — | `60361d6134bf63000719d2e1` | `603f5147c8115100083364bc` | MQ_AP | yes | yes | yes | **MISSING** | `659yh8.py` → symlink `x5d34r.py` | type `T9`, caps as `ucn2xe` | link `55aiho` |

Notes on the table:

- `x5d34r.py` in deebot-client is titled "DEEBOT OZMO T8 AIVI Capabilities". So deebot-client treats every WW T9 class except `626v6g` as capability-identical to the T8 AIVI (VERIFIED: `ls -la scratchpad/src/deebot-client/deebot_client/hardware/`).
- deebot-client is internally inconsistent about the station: `626v6g` (TEO+, model `T9_PLUS_COSTCO`) is linked to the T10 PLUS file, which declares `CapabilityStation` (`station_action` EMPTY_DUSTBIN, `GetAutoEmpty`/`SetAutoEmpty` with frequencies 10/15/25 min/auto, `GetStationState`), `GetMapSetV2`, OTA, voice assistant and efficiency mode. `lhbd50` and `um2ywg` link to the T8 AIVI file, which has none of those. Since `626v6g`, `lhbd50` and `um2ywg` share `UILogicId` `T9_PRO_G` (i.e. the same app UI plugin), at most one of the two mappings matches the firmware exactly. Which commands a T9+ really answers must be established from a packet capture, not from deebot-client (INFERRED).
- ecovacs-deebot.js types `626v6g` as platform `T10` while naming its model `T9_PLUS_COSTCO`; same caveat.
- The materialNo for one class changes between snapshots of the Ecovacs product map (e.g. `lhbd50`: `110-2010-1001` in 2021-2025 maps, `110-2010-1401` in the 2026-11 map). The map carries one "current" materialNo per class; the materialNo is therefore **not** a stable key. `classid`, `_id`, `model`, `UILogicId`, `icon` are stable across all three snapshots.
- Record creation times decoded from the Mongo ObjectId in `_id` (INFERRED, first 4 bytes are a Unix timestamp): `ucn2xe` and `lhbd50` 2020-10-15; `659yh8` 2021-02-24; `ipohi5` and `um2ywg` 2021-04-30 (three minutes apart); `626v6g` 2022-11-01. So `lhbd50`/`ucn2xe` are the original launch SKUs, the `_ECO_INT` pair was added two weeks after the 13 April 2021 international launch, and TEO+ is a late-2022 Costco bundle.

### 1.2 T9-family classes NOT in any local product map (China-market, `portal.ecouser.net`)

These come from owner reports and from the ioBroker model list. They are served by the CN data centre (`jmq-ngiot-cn.dc.cn.ecouser.net`), not the WW one, which is why no WW product map lists them.

| class | name (deviceName) | model | UILogicId | materialNo | pid | resource seen | source | deebot-client file | confidence |
|---|---|---|---|---|---|---|---|---|---|
| `8kwdb4` | DEEBOT T9 AIVI | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | ioBroker `lib/deebotModel.js` line 469; deebot-client `hardware/8kwdb4.py` (a real file, docstring "DEEBOT OZMO T9 AIVI Capabilities", otherwise identical to `x5d34r.py`); client.py issue #684 (owner, country CN) | yes (regular file) | VERIFIED exists / fields UNKNOWN |
| `kw9ayx` | DEEBOT T9 AIVI+ ("T9 AIVI Plus") | `T9_AIVI_PLUS` | `T9_AF` | `110-2011-0301` | `605401fea606e100085d9f77` | `1Bt8` | client.py issue #874 (owner dictionary, CN); ioBroker line 477 | no | VERIFIED (owner dict) |
| `i8ydl0` | DEEBOT T9 MAX | `T9_FEIYAN_GAI` | `T9_PRO` | `110-2010-0101` | `65d465199ce3b700088c259c` | `KELS` | client.py issue #1086 (owner dictionary, CN) | no | VERIFIED (owner dict) |
| `yyh8m3` | DEEBOT T9 MAX (second variant) | `T9_FEIYAN_ECO_GAI` | UNKNOWN | UNKNOWN | UNKNOWN | `uDys` | client.py issue #1086, comment of 2026-07-07 | no | REPORTED |
| `dj8zpr` | "T9 power" (per issue title only) | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | client.py issue #1638; body is only `ln -svfT ucn2xe.py dj8zpr.py` | no | REPORTED, weak |

Pattern (INFERRED): WW UILogicIds carry a `_G` ("global") suffix — `T9_PRO_G`, `T9_AF_G` — and the CN equivalents drop it — `T9_PRO`, `T9_AF`. The `FEIYAN` in the CN model strings is Alibaba's "Feiyan" (飞燕) IoT platform, which CN-market Ecovacs robots also integrate with.

No class named "T9 Max" or "T9 Power" exists in any WW product map (VERIFIED by scanning all three maps for `T9`). These are China-only marketing names. Bumper does not need them for a WW T9+, but an implementer who wants a complete family list should take the five above as known-incomplete.

### 1.3 Diff: T9-family classes missing from `/home/user/bumper/bumper/models.py`

| class | name | present in HOME `models.py` | present in newest maps (MV, EDJS) | action implied |
|---|---|---|---|---|
| `lhbd50` | DEEBOT T9+ | yes, materialNo `110-2010-1001` | yes, MV has `110-2010-1401` | keep; materialNo differs from newest map (cosmetic) |
| `ucn2xe` | DEEBOT T9 | yes, materialNo `110-2010-0301` | yes, MV has `110-2010-0501` | keep |
| `um2ywg` | DEEBOT T9+ | **no** | yes | **add** — confirmed in the field as a retail "T9+" |
| `626v6g` | DEEBOT TEO+ | **no** | yes | add (US Costco T9+ bundle) |
| `ipohi5` | DEEBOT T9 | **no** | yes | add (T9, may be docked on a CH1918) |
| `659yh8` | DEEBOT T9 AIVI | **no** | yes | add if the family is in scope; MVladislav's fork lists it as "Reported as compatible" |
| `8kwdb4`, `kw9ayx`, `i8ydl0`, `yyh8m3`, `dj8zpr` | CN variants | no | no | out of scope for WW; no product-map JSON available |

HOME `models.py` entries use the older shape with a four-key `supportType` (`share`, `tmjl`, `assistant`, `alexa`) and no `smartType`/`status` keys. The EDEN map uses the same four-key `supportType`, so EDEN's entries are the closest verbatim match for the HOME format (see section 1.5).

UPSTREAM (`bmartin5692/bumper`, 2021) has exactly the same two T9 classes as HOME (VERIFIED by grep).

### 1.4 Can a retail "T9+" report a class other than `lhbd50`? — Yes (VERIFIED)

Evidence from owners:

| # | Source | Owner's device name | class | model | materialNo | resource | data centre | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | client.py issue #620 "Add support for T9+" (bogorad, 2024-12-05) | DEEBOT T9+ | **`um2ywg`** | `T9_PLUS_ECO_INT` | `110-2010-1102` | `KjsJ` | EU (`jmq-ngiot-eu.dc.ww.ecouser.net`) | Full dictionary pasted. `UILogicId` `T9_PRO_G`, `pid` `608b9981fc527c00087fddf1`. |
| 2 | client.py PR #632 "Add support for T9 PLUS (um2ywg)" (marcolino7, merged 2024-12-10) | T9+ | **`um2ywg`** | — | — | — | — | Author: "Set of command are from T8 AIVI." Later: "device Id is different from mine T9+ that is um2ywg". |
| 3 | client.py PR #632 comment (Joey291, 2024-12-11/12) | DEEBOT T9+ | **`lhbd50`** | `DEEBOT_OZMO_T9PLUS` | `110-2...` (masked) | `eG7s` | EU | "DEEBOT T9+ (lhbd50) von Ecovacs Firmware: 1.4.8". SN prefix `E03N007…`. Fixed by symlinking `x5d34r.py` to `lhbd50.py`. |
| 4 | ioBroker.ecovacs-deebot issue #143 "Ecovacs DEEBOT T9+" (2021) | DEEBOT T9+ | **`lhbd50`** | — | — | `C0nN` | jmq EU / mqs AS | `"company":"eco-ng"`. SN prefix `E03M00…C09HHBM0…`. |
| 5 | ioBroker.ecovacs-deebot issue #172 "fehlende Objekte T9+" (Oct 2021) | "normaler" T9+ bought on Amazon | **not `lhbd50`** (value only in a screenshot) | — | — | — | — | Maintainer expected `lhbd50`; owner had another class; maintainer then "registered the T9+ variant in the library". Given the ObjectId date of `um2ywg` (2021-04-30) this was very probably `um2ywg` (INFERRED). |
| 6 | client.py issue #621 (marcomsousa, 2024-12) | DEEBOT T9 | `ucn2xe` | `DEEBOT_OZMO_T9` | masked | `2vPL` | EU | Base T9 for comparison. |

Conclusions:

- `lhbd50` and `um2ywg` are both live retail T9+ classes in the EU (VERIFIED). Supporting only `lhbd50` will miss a real share of T9+ owners.
- The two "resource" values seen for `lhbd50` (`C0nN`, `eG7s`) differ, so `resource` is per-unit, not per-model (VERIFIED). Do not key anything on it.
- What distinguishes `DEEBOT_OZMO_T9PLUS` from `T9_PLUS_ECO_INT` physically is UNKNOWN. "ECO" may denote a packaging/accessory variant or a later production batch. Both use the same app UI plugin (`T9_PRO_G`) and the same deebot-client capability file, so protocol behaviour is expected to be the same (INFERRED).
- T9 + separately bought station: reports `ucn2xe` or `ipohi5` (INFERRED, see section 0 point 4). No owner report found that explicitly documents this combination.
- US: the T9+ sold at Costco as "DEEBOT TEO+" is `626v6g`; its config-group entry points at the US MQTT host `jmq-ngiot-us.area.ww.ecouser.net` whereas the T9 Family entries point at `jmq-ngiot-de.area.ww.ecouser.net` (VERIFIED in MV `configGroupsResponse.json`). Whether a US "DEEBOT T9+" sold under that name reports `lhbd50` or `um2ywg` is UNKNOWN (no owner report found).
- AU/NZ: T9+ is sold as MPN `DLX13-54EH` (PB Tech listing); class reported by AU units is UNKNOWN.
- No evidence was found of a later *hardware* revision of the T9+ with a new SoC. UNKNOWN.

### 1.5 Verbatim product-map JSON

Entries for the six WW T9-family classes, copied unmodified from each map (order: T9+ classes first). Differences between snapshots are limited to `materialNo`, key order, and the `supportType` shape.

#### MVladislav (2026-11-12) — `bumper-mvladislav/bumper/web/static_api/productIotMap.json`

```json
[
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
  },
  {
    "classid": "um2ywg",
    "product": {
      "UILogicId": "T9_PRO_G",
      "_id": "608b9981fc527c00087fddf1",
      "icon": "608b997e17c95b0008ff221f",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b997e17c95b0008ff221f",
      "materialNo": "110-2010-2201",
      "model": "T9_PLUS_ECO_INT",
      "name": "DEEBOT T9+",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "share": true
      }
    }
  },
  {
    "classid": "626v6g",
    "product": {
      "UILogicId": "T9_PRO_G",
      "_id": "636083207fe5cb0215de8577",
      "icon": "6363621b7fe5cbdcc1de8582",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/6363621b7fe5cbdcc1de8582",
      "materialNo": "110-2010-2202",
      "model": "T9_PLUS_COSTCO",
      "name": "DEEBOT TEO+",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "share": true
      }
    }
  },
  {
    "classid": "ucn2xe",
    "product": {
      "UILogicId": "T9_PRO_G",
      "_id": "5f8819156cf8de0008ed7c0d",
      "icon": "603f510e3b03f50007b6c2c9",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f510e3b03f50007b6c2c9",
      "materialNo": "110-2010-0501",
      "model": "DEEBOT_OZMO_T9",
      "name": "DEEBOT T9",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "share": true
      }
    }
  },
  {
    "classid": "ipohi5",
    "product": {
      "UILogicId": "T9_PRO_G",
      "_id": "608b98c9d18cbd0008e2fd72",
      "icon": "608b98c51269020008a962db",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b98c51269020008a962db",
      "materialNo": "110-2010-0902",
      "model": "T9_ECO_INT",
      "name": "DEEBOT T9",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "share": true
      }
    }
  },
  {
    "classid": "659yh8",
    "product": {
      "UILogicId": "T9_AF_G",
      "_id": "60361d6134bf63000719d2e1",
      "icon": "603f5147c8115100083364bc",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f5147c8115100083364bc",
      "materialNo": "110-2011-0101",
      "model": "T9_AIVI_INT",
      "name": "DEEBOT T9 AIVI",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "share": true
      }
    }
  }
]
```

#### ecovacs-deebot.js (2026-07-19) — `ecovacs-deebot-js/library/productIotMap.json`

```json
[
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
      "supportType": {
        "share": true
      },
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b997e17c95b0008ff221f",
      "status": "valid"
    }
  },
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
      "supportType": {
        "share": true
      },
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/6363621b7fe5cbdcc1de8582",
      "status": "valid"
    }
  },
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
      "supportType": {
        "share": true
      },
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f510e3b03f50007b6c2c9",
      "status": "valid"
    }
  },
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
      "supportType": {
        "share": true
      },
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b98c51269020008a962db",
      "status": "valid"
    }
  },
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
      "supportType": {
        "share": true
      },
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f5147c8115100083364bc",
      "status": "valid"
    }
  }
]
```

#### edenhaus (2025-09-09) — `bumper-edenhaus/bumper/web/plugins/api/pim/productIotMap.json`

```json
[
  {
    "classid": "lhbd50",
    "product": {
      "_id": "5f88195e6cf8de0008ed7c11",
      "icon": "603f51243b03f50007b6c2ca",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f51243b03f50007b6c2ca",
      "materialNo": "110-2010-1001",
      "model": "DEEBOT_OZMO_T9PLUS",
      "name": "DEEBOT T9+",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "alexa": true,
        "assistant": true,
        "share": true,
        "tmjl": false
      },
      "UILogicId": "T9_PRO_G"
    }
  },
  {
    "classid": "um2ywg",
    "product": {
      "_id": "608b9981fc527c00087fddf1",
      "icon": "608b997e17c95b0008ff221f",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b997e17c95b0008ff221f",
      "materialNo": "110-2010-1102",
      "model": "T9_PLUS_ECO_INT",
      "name": "DEEBOT T9+",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "alexa": true,
        "assistant": true,
        "share": true,
        "tmjl": false
      },
      "UILogicId": "T9_PRO_G"
    }
  },
  {
    "classid": "626v6g",
    "product": {
      "_id": "636083207fe5cb0215de8577",
      "icon": "6363621b7fe5cbdcc1de8582",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/6363621b7fe5cbdcc1de8582",
      "materialNo": "110-2010-2202",
      "model": "T9_PLUS_COSTCO",
      "name": "DEEBOT TEO+",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "alexa": true,
        "assistant": true,
        "share": true,
        "tmjl": true
      },
      "UILogicId": "T9_PRO_G"
    }
  },
  {
    "classid": "ucn2xe",
    "product": {
      "_id": "5f8819156cf8de0008ed7c0d",
      "icon": "603f510e3b03f50007b6c2c9",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f510e3b03f50007b6c2c9",
      "materialNo": "110-2010-0301",
      "model": "DEEBOT_OZMO_T9",
      "name": "DEEBOT T9",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "alexa": true,
        "assistant": true,
        "share": true,
        "tmjl": false
      },
      "UILogicId": "T9_PRO_G"
    }
  },
  {
    "classid": "ipohi5",
    "product": {
      "_id": "608b98c9d18cbd0008e2fd72",
      "icon": "608b98c51269020008a962db",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/608b98c51269020008a962db",
      "materialNo": "110-2010-0402",
      "model": "T9_ECO_INT",
      "name": "DEEBOT T9",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "alexa": true,
        "assistant": true,
        "share": true,
        "tmjl": false
      },
      "UILogicId": "T9_PRO_G"
    }
  },
  {
    "classid": "659yh8",
    "product": {
      "_id": "60361d6134bf63000719d2e1",
      "icon": "603f5147c8115100083364bc",
      "iconUrl": "https://portal-ww.ecouser.net/api/pim/file/get/603f5147c8115100083364bc",
      "materialNo": "110-2011-0101",
      "model": "T9_AIVI_INT",
      "name": "DEEBOT T9 AIVI",
      "ota": true,
      "smartType": "MQ_AP",
      "status": "valid",
      "supportType": {
        "alexa": true,
        "assistant": true,
        "share": true,
        "tmjl": false
      },
      "UILogicId": "T9_AF_G"
    }
  }
]
```

### 1.6 Verbatim app pairing catalogue entries ("T9 Family")

From MV `bumper/web/static_api/configGroupsResponse.json` (VERIFIED). Step/guide sub-objects with empty strings are omitted here; nothing else is altered.

```json
{
  "id": "5f88158263b43d0008cdcbe7",
  "name": "T9 Family",
  "robots": [
    {"belongApp": ["ecoglobal"], "category": "DEEBOT", "checkTips": 0, "failCount": 0,
     "groupId": "5f88160063b43d0008cdcbec", "groupName": "DEEBOT T9",
     "icon": "https://portal-ww.ecouser.net/api/pim/file/get/5ff560fe10fe3800073b78a6",
     "isPopular": true, "materialNo": "", "mid": "ucn2xe", "products": [], "protocolVer": "",
     "seriesId": "5f88158263b43d0008cdcbe7",
     "service": {"jmq": "jmq-ngiot-de.area.ww.ecouser.net"},
     "smartType": "MQ_AP", "smartTypes": ["MQ_AP"], "sort": 1,
     "supportVer": {"Android": "2.0.0", "IOS": "2.0.0"}},
    {"belongApp": ["ecoglobal"], "category": "DEEBOT", "checkTips": 0, "failCount": 0,
     "groupId": "60361d0f48c6dc00075d9ce6", "groupName": "DEEBOT T9 AIVI",
     "icon": "https://portal-ww.ecouser.net/api/pim/file/get/603f518bc8115100083364bd",
     "isPopular": false, "materialNo": "", "mid": "659yh8", "products": [], "protocolVer": "",
     "seriesId": "5f88158263b43d0008cdcbe7",
     "service": {"jmq": "jmq-ngiot-de.area.ww.ecouser.net"},
     "smartType": "MQ_AP", "smartTypes": ["MQ_AP"], "sort": 1,
     "supportVer": {"Android": "1.5.0", "IOS": "1.5.0"}},
    {"belongApp": ["ecoglobal"], "category": "DEEBOT", "checkTips": 0, "failCount": 0,
     "groupId": "5f8816506cf8de0008ed7c07", "groupName": "DEEBOT T9+",
     "icon": "https://portal-ww.ecouser.net/api/pim/file/get/5ff669ccd11f490006b953dc",
     "isPopular": false, "materialNo": "", "mid": "lhbd50", "products": [], "protocolVer": "",
     "seriesId": "5f88158263b43d0008cdcbe7",
     "service": {"jmq": "jmq-ngiot-de.area.ww.ecouser.net"},
     "smartType": "MQ_AP", "smartTypes": ["MQ_AP"], "sort": 2,
     "supportVer": {"Android": "2.0.0", "IOS": "2.0.0"}}
  ]
}
```

The only non-empty pairing step text for all three T9 Family entries (VERIFIED, verbatim):

> Briefly press the RESET button for 1 second and then release. You will hear that DEEBOT is ready for network setup.

The TEO+ entry lives in a separate group "TEO Family" (`seriesId` `636082804b606f6ef7b84222`, `groupId` `636082d57fe5cbd775de8574`, `mid` `626v6g`, `service.jmq` `jmq-ngiot-us.area.ww.ecouser.net`, `smartType` `MQ_AP`). `um2ywg` and `ipohi5` have **no** pairing-catalogue entry of their own: the app pairs them through the generic "DEEBOT T9+" / "DEEBOT T9" tiles (mids `lhbd50`/`ucn2xe`) and the robot then announces its real class. This is direct evidence that the `mid` chosen in the app at pairing time does not determine the class the robot reports (INFERRED from the catalogue plus owner reports in 1.4).

---

## 2. Marketing and hardware identity

### 2.1 Names and model numbers

| Item | Value | Confidence | Source |
|---|---|---|---|
| Marketing names | "DEEBOT T9+", "DEEBOT T9 Plus", older "DEEBOT OZMO T9+" (the internal model string is still `DEEBOT_OZMO_T9PLUS`); US Costco: "DEEBOT TEO+" | VERIFIED | product maps; Ecovacs regional sites |
| Regulatory model of the robot | **DLX13** | VERIFIED | Ecovacs T9 manual, "Technical Specifications" page (EN p. 22): "Model DLX13" |
| Sales SKU, base T9 | `DLX13-44` | REPORTED | Ukrainian, Russian and Italian retailer listings (stls.store, mvideo.ru, yeppon leaflet) |
| Sales SKU, T9+ | `DLX13-54` with regional suffixes `DLX13-54EH` (PB Tech NZ/AU), `DLX13-54EC` (desertcart), `DLX13-54ED` (filterix.ru) | REPORTED | retailer listings |
| `DLX13-44` = T9+? | **No** — the listings found tie `DLX13-44` to the base T9, not the T9+ | REPORTED | as above |
| Standard charging dock shipped with T9 | **CH1822** (in 100-240 V 50-60 Hz 0.5 A; out 20 V 1 A) | VERIFIED | manual p. 22 |
| Auto-Empty Station | **CH1918** (charging input 220-240 V 50-60 Hz 0.3 A EU; out 20 V 1 A; auto-emptying power 1000 W; 2.5 L disposable dust bag; 300 x 420 x 430 mm) | VERIFIED | manual p. 22; ecovacs.com/au T9+ page |
| Second dock number on some regional pages | `D-CD01-2051` (listed next to CH1918 on e.g. the Swiss/Lithuanian pages) | REPORTED | search-result excerpt of Ecovacs regional pages; not opened |
| CH1918 compatibility | also works with DEEBOT T8 and N8 series | VERIFIED | Ecovacs regional T9+ pages |
| Manual document number | `451-2010-0731` (back cover of the EU multi-language T9 manual) | VERIFIED | rendered last page of the PDF |
| Internal project code | `2010` — appears in materialNo `110-2010-xxxx` and manual number `451-2010-xxxx`; T9 AIVI is `2011` | VERIFIED (numbers) / INFERRED (meaning) | product maps, manual |
| Probable firmware codename | `ZJ2010` | INFERRED, unconfirmed | robotinfo.dev codenames follow the materialNo project code: T8 `110-1921` ↔ `ZJ1921`, T8 AIVI `110-1913` ↔ `ZJ1913`, T10 Plus `110-2113` ↔ `ZJ2113` |
| FCC ID | **UNKNOWN** | UNKNOWN | Not found under grantee `2AZAT` (Ecovacs Robotics; six IDs, 2022-2024: DBX33, DEX11, DEX55, DBX53, DLX32, DLX34) nor `2A64B` (Ecovacs Home Service Robotics; 40 IDs, 2023-2026). The T9 predates both grantee codes. fcc.report company pages returned HTTP 403. |
| UK PSTI statement of compliance for "ECOVACS DLX13 Floor Cleaning Robot" | exists (ETSI EN 303 645 reference) | REPORTED | search-result excerpt of manuals.plus; page itself returned 403 |

### 2.2 Radio

| Item | Value | Confidence | Source |
|---|---|---|---|
| Wi-Fi band | 2400-2483.5 MHz only | VERIFIED | manual p. 22 "Frequency bands" |
| Wi-Fi standard | 802.11 b/g/n, IPv4 | VERIFIED | manual p. 10 |
| 5 GHz | not supported ("DEEBOT does not support 5 GHz Wi-Fi") | VERIFIED | manual p. 20 troubleshooting #8 |
| Security modes | "WPA and WPA2 using TKIP, PSK, AES/CCMP encryption"; "WEP EAP (Enterprise Authentication Protocol) is not supported" | VERIFIED | manual p. 10 |
| Channels | 1-11 North America, 1-13 elsewhere | VERIFIED | manual p. 10 |
| Hidden SSID / VPN / proxy | not supported | VERIFIED | manual p. 10 |
| TX power | "Output power of the Wi-Fi module is less than 100mW" | VERIFIED | manual p. 22 |
| Bluetooth | none listed in the manual's frequency table; `smartType` is `MQ_AP` (SoftAP provisioning), not a BLE type | VERIFIED (absence in manual) / INFERRED (no BLE) | manual; product map. DEF CON 32 slides: "Newer vacuum robots and all lawn mowing robots use BLE for provisioning" — the T9 is not among the "newer" ones |
| Wi-Fi module / chipset | **UNKNOWN** | UNKNOWN | no FCC filing or teardown found |

### 2.3 SoC / OS

| Item | Value | Confidence | Source |
|---|---|---|---|
| robotinfo.dev page for T9 / T9+ | **does not exist** (`detail_ecovacs.{ucn2xe,lhbd50,um2ywg,ipohi5,659yh8,626v6g}_0.html` all 404) | VERIFIED | curl |
| OS | Linux | REPORTED | DEF CON 32 slide "Devices covered in this Talk" lists "Ecovacs DEEBOT N9/T9 *" under "We will only focus on devices that run Linux" |
| SoC | **UNKNOWN**. Likely Rockchip PX30-class like the T8 | INFERRED, low-medium | robotinfo.dev: T8 firmware files are named `px30-sl_fw-*.bin`, T8 AIVI `px30-ai_fw-*.bin` (PX30 = Rockchip PX30); deebot-client/ioBroker treat T9 as T8-compatible; T10/X1 moved to Horizon X3. No T9 teardown found. |
| Root access | A UART console login with a per-device password is described for the Ecovacs Linux generation; the derivation is in the cited slides and is not reproduced here | REPORTED (generation-wide, not T9-specific) | DEF CON 32 slides p. 74-75 |
| TLS behaviour of robot | "MQTT & TLS connections accept self-signed certs on some devices" | REPORTED (which devices: not stated) | DEF CON 32 slides p. 56. Relevant because Bumper depends on the robot accepting Bumper's own CA/cert. Whether a T9+ on current firmware still accepts it is UNKNOWN from this research. |
| Firmware packaging | Ecovacs firmware of this generation is "encrypted" | REPORTED | robotinfo.dev T8/N8 pages ("Firmware format: encrypted") |

For comparison (VERIFIED on robotinfo.dev): T10 Plus `rss8xk` = codename ZJ2113, Horizon X3M quad-core, 1 GB DDR4, 512 MB SPI-NAND, MCU GD32F103VCT6, Wi-Fi FN-Link 6223a, Linux 4.14 + ROS, FCC ID 2AZAT-DBX33, base station CH2117, firmware file `zj2102-x3-n10_fw-1.7.2.bin`. The T10 is a different hardware platform from the T8/T9.

### 2.4 Sensors, mechanics, battery (official figures)

| Item | Value | Confidence | Source |
|---|---|---|---|
| Navigation | TrueMapping 2.0 — "TrueMapping Distance Sensor" turret (dToF laser; Ecovacs FAQ title refers to "DEEBOT's DTOF") | VERIFIED | manual p. 7 diagram; help.ecovacs.com FAQ list |
| Obstacle avoidance | TrueDetect 3D 2.0, 3D structured light; detects objects from mm scale, range 70-350 mm; works in darkness | VERIFIED (claims as stated by Ecovacs) | ecovacs.com/au; SG press release 2021-04-13 |
| Camera | No RGB/AIVI camera on T9/T9+. Ecovacs FAQ: "The camera in T9's TrueDetect 3D Smart Detection System is used only to receive laser signals." Live video is an AIVI-only feature | VERIFIED (FAQ) / INFERRED (no video commands) | help.ecovacs.com FAQ id 364; deebot-client T9 file has no video capability |
| Carpet detection sensor | yes (bottom view diagram) | VERIFIED | manual p. 8 |
| Anti-drop sensors | six shown in bottom view | VERIFIED | manual p. 8 |
| Suction | 3000 Pa max | VERIFIED | ecovacs.com/au |
| Mopping | OZMO Pro 2.0 oscillating system, up to 480 vibrations/min, electrically powered via contacts; 180 ml reservoir; disposable (and washable) pads | VERIFIED | manual p. 11; ecovacs.com/au; press release |
| Air freshener | pre-installed module at the rear underside, capsule lasts up to 60 days at 1 h/day; three fragrances (Wild Bluebell, Bergamot & Lavender, Cucumber & Oak); switched on/off in the app | VERIFIED | manual p. 6, 8, 12; press release |
| Dust bin | 420 ml | VERIFIED | ecovacs.com/au |
| Battery | 5200 mAh, 14.4 V working voltage, 175 min runtime, 6.5 h charge; rated input 20 V 1 A | VERIFIED | ecovacs.com/au; manual p. 22 |
| Size / noise / power | 353 x 93.6 mm; 67 dBA; robot rated power 50 W | VERIFIED | ecovacs.com/au |
| Buttons | AUTO Mode button on top; under the top cover: RESET button, Wi-Fi status indicator LED, power switch | VERIFIED | manual p. 7-8 |
| Standby power | off < 0.50 W, networked standby < 2.00 W | VERIFIED | manual p. 22 |

T9+ box contents (ecovacs.com/au, VERIFIED): robot, Auto-Empty Station, 2 dust bags, 2 side brushes, reservoir, 10 disposable mopping pads, high-efficiency filter, OZMO Pro 2.0, cleaning tool, manual pack. The base T9 box has the plain CH1822 docking station instead (manual p. 7).

### 2.5 Release timeline

| Event | Date | Confidence | Source |
|---|---|---|---|
| Product-map records for `ucn2xe`, `lhbd50`, "T9 Family" created | 2020-10-15 | INFERRED (ObjectId timestamp) | product maps |
| China launch of the "地宝9系列" (T9, T9 AIVI, N9+) | media event 2021-03-26; shown at AWE Shanghai 2021-03-23..25; T9 Power on JD mid-March 2021 | REPORTED | tmtpost.com, zol.com.cn, smzdm.com (search excerpts) |
| International launch of DEEBOT T9 | 2021-04-13 | VERIFIED | ecovacs.com/sg newsroom press release |
| EU manual PDF created | 2021-07-02 (modified 2021-11-01); first upload on help.ecovacs.com 2021-04-28 | VERIFIED | PDF metadata; URL path |
| `ipohi5` / `um2ywg` records created | 2021-04-30 | INFERRED | ObjectId |
| TEO+ (`626v6g`) record created | 2022-11-01 | INFERRED | ObjectId |
| Per-region T9+ retail dates and prices (US/UK/AU) | UNKNOWN | UNKNOWN | TechRadar review page could not be read |

### 2.6 Relation to neighbouring models

| Relation | Finding | Confidence |
|---|---|---|
| T8 → T9 | T9 is the direct successor on the same software platform: same `MQ_AP` provisioning, same V2 JSON command family; deebot-client and ioBroker alias T9 classes to T8 classes (`x5d34r`, `h18jkh`). Hardware changes: 3000 Pa fan, OZMO Pro 2.0, air freshener module, TrueDetect 3D 2.0. | VERIFIED (software aliasing) / INFERRED (same SoC) |
| N8 Pro / N8 Pro+ | `UILogicId` `DT_8SE_G`, project `2008`, firmware file prefix `zj2008_t8SE` ("T8 SE"). Same CH1918 station. Also aliased to `x5d34r.py`. Lower tier of the same generation. | VERIFIED |
| T9 AIVI | project `2011`, `UILogicId` `T9_AF_G`; adds the AIVI camera (live video, object recognition of 15 classes). | VERIFIED / REPORTED |
| T10 / T10 PLUS / X1 | different platform (Horizon X3, YIKO voice assistant, `UILogicId` `t10_ww_n_*`), new station CH2117. Not hardware-compatible, but still `MQ_AP` + V2 JSON; ecovacs-deebot.js groups T9, T10, T20, X1, X2 as "T9-based" for command selection (`isPlatformTypeT9Based()`). | VERIFIED |

---

## 3. App features and the protocol capabilities they imply

Capability sources: deebot-client `hardware/x5d34r.py` (the file all `T9_PRO_G` classes except `626v6g` resolve to) and `p95mgv.py` (what `626v6g` resolves to); ecovacs-deebot.js `models.js`, `modelTypes.js`, `capabilityTypes.js`; Ecovacs manual and web pages; owner issues. Command names are the deebot-client class names; the wire command names are what another agent should document.

| App feature | Applies to T9+ | Protocol capability (library evidence) | Confidence |
|---|---|---|---|
| Start / pause / resume / stop; return to dock | yes | `Clean`, `CleanArea`, `GetCleanInfo`, `Charge`, `GetChargeState`. ecovacs-deebot.js uses the V2 variants for the T9 platform (`"V2": true`); ioBroker has an option "V2 Clean Befehl für neuere Modelle nutzen (z.B. T8 und T9 Serie)". | VERIFIED |
| Suction: Quiet / Standard / Max / Max+ | yes, four levels | `GetFanSpeed`/`SetFanSpeed` with QUIET, NORMAL, MAX, MAX_PLUS | VERIFIED |
| Water flow: Low / Medium / High / Ultra-high | yes, four levels | `GetWaterInfo`/`SetWaterInfo` with LOW, MEDIUM, HIGH, ULTRAHIGH; also reports mop-attached state | VERIFIED |
| OZMO Pro 2.0 oscillating mop | yes | no separate command found in the libraries; the plate is detected as "mop attached". Any scrubbing-pattern setting is UNKNOWN | INFERRED |
| Air freshener on/off | yes | Not a documented command. ecovacs-deebot.js only sees `aromamode` (0/1) in the `FwBuryPoint` `bd_setting` telemetry and emits `AromaMode`; maintainer: no get/set command name known (issue #283, still open). Consumable life is exposed as life-span component `dModule` (ecovacs-deebot.js `dictionary.js`: `'air_freshener': 'dModule'`). | VERIFIED (library state) / UNKNOWN (set command) |
| Auto-Empty Station: auto-empty on/off, "empty now" | yes | ioBroker 1.3.4 added `control.extended.autoEmpty` and `control.extended.emptyDustBin` "für die Automatische Absaugstation (e.g. T8+ and T9+)", confirmed working by a T8+ owner. deebot-client declares station capabilities only for `626v6g`. `bd_setting` telemetry on a T9-series robot contains `"autocollect":1`. | VERIFIED (ioBroker) / REPORTED (works on T9+) |
| Auto-empty frequency | UNKNOWN for T9 | T10 PLUS file offers 10/15/25 min/auto. N8 firmware 1.2.0 changelog: "Auto-Empty System supports five dust collection intervals". Whether T9 firmware has frequency selection is UNKNOWN. | UNKNOWN |
| Multi-floor maps | yes ("TrueMapping 2.0 with multi-floor mapping") | `GetMultimapState`/`SetMultimapState`, `GetCachedMapInfo`, `GetMajorMap`, `GetMinorMap`, `GetMapSet`, `GetMapTrace`, `SetMajorMap`. Maximum number of maps: UNKNOWN (Ecovacs 3D-map FAQ gives no number). An owner's capture shows map ids `0` and `1199817598` both present. | VERIFIED (commands) / UNKNOWN (count) |
| 3D map, furniture | yes (app-side rendering after one full auto clean) | no robot command identified; rendered by the app from map data | INFERRED |
| Virtual boundaries / no-mop zones | yes (manual: "set a Virtual Boundary in the ECOVACS HOME App") | map-set types via `GetMapSet`: rooms `ar`, virtual walls `vw`, no-mop zones `mw` (deebot-client `events/map.py`) | VERIFIED (boundary) / INFERRED (types) |
| Room (area) cleaning, custom zones | yes | `CleanArea` (spot-area by room ids, custom-area by coordinates). Room boundaries arrive **compressed** (`"compress":1`, LZMA+base64 strings starting `XQAABAD…`) on T9+ (ecovacs-deebot.js issue #78) | VERIFIED |
| Cleaning sequence, per-room suction/water/passes ("Cleaning Preference") | yes | `GetCleanPreference`/`SetCleanPreference`, `GetCleanCount`/`SetCleanCount`; "Advanced mode" toggle (`GetAdvancedMode`/`SetAdvancedMode`) | VERIFIED |
| Carpet auto-boost | yes | `GetCarpetAutoFanBoost`/`SetCarpetAutoFanBoost` (carpet pressure telemetry key `isPressurized` in `bd_setting`) | VERIFIED |
| TrueDetect 3D on/off | yes (Ecovacs FAQ "How do I disable the TrueDetect 3D Smart Detection function?") | `GetTrueDetect`/`SetTrueDetect` | VERIFIED |
| Continuous cleaning (resume after recharge) | yes | `GetContinuousCleaning`/`SetContinuousCleaning` | VERIFIED |
| Do-not-disturb | expected | not in the deebot-client T9 capability file; exists as a generic command in the libraries. T9 behaviour UNKNOWN | UNKNOWN |
| Cleaning schedule | yes (manual troubleshooting #5 "Time Scheduling") | schedule commands not in the deebot-client capability file; ioBroker issue #147 covers them generically | VERIFIED (feature) / UNKNOWN (T9 command variant) |
| Voice report, volume | yes | `GetVolume`/`SetVolume`, `PlaySound` | VERIFIED |
| Voice language download | yes on this generation | robot fetches the language pack over HTTPS itself (DEF CON 32 slide shows `down_audio_hook.sh` using `wget --no-check-certificate … ${LANGUAGE_URL}`); so a self-hosted server will see/need to serve that URL | REPORTED (generation-wide) |
| Consumables | yes | life-span types BRUSH, FILTER, SIDE_BRUSH, UNIT_CARE (= "other components": sensors, wheels, contacts) plus air freshener `dModule`; `GetLifeSpan`/`ResetLifeSpan`. Manual intervals: main brush 6-12 months, side brush 3-6 months, filter 3-6 months, capsule 2 months | VERIFIED |
| Find my robot | yes | `PlaySound` | VERIFIED |
| Relocate | yes | `SetRelocationState` | VERIFIED |
| Position of robot/charger | yes | `GetPos` | VERIFIED |
| Network info (IP, SSID, RSSI, MAC) | yes | `GetNetInfo` | VERIFIED |
| Statistics, total statistics | yes | `GetStats`, `GetTotalStats`, report-stats event | VERIFIED |
| Clean logs with map image | yes | `GetCleanLogs` (deebot-client sends this to the cloud REST path `lg/log.do` with `td: GetCleanLogs`, not to the robot over MQTT, so a self-hosted server has to answer it itself). Image URLs are signed cloud URLs: unauthenticated fetch returns `{"code":3001,"message":"sign check unpassed or userid was empty"}` (ioBroker #270). A T9+ owner initially got `"logs":[]` (ioBroker #143). | VERIFIED |
| Errors | yes | `GetError` | VERIFIED |
| OTA | yes (`"ota": true` in every map; FAQ: "Once connected to a WiFi network, DEEBOT can receive updates (OTA)") | deebot-client has `GetOta`/`SetOta` only in the T10 PLUS file | VERIFIED (feature) |
| Live video / remote view | **no** on T9/T9+ (AIVI only) | — | INFERRED |
| YIKO on-device voice assistant | no (starts with T10/X1) | `voice_assistant` capability only in the T10 PLUS file | VERIFIED |
| Alexa / Google Assistant | yes via cloud skill: older maps have `"supportType": {"alexa": true, "assistant": true, "share": true, "tmjl": false}` for `lhbd50` | cloud-to-cloud; irrelevant to a self-hosted server | VERIFIED |
| Device sharing | `"share": true` | cloud feature | VERIFIED |

Telemetry sample from a T9-series robot (ecovacs-deebot.js issue #283, VERIFIED quote, `FwBuryPoint` channel, fwVer 2.5.5 / hwVer 0.1.1):

```
{"rn":"bd_setting","d":{"header":{"pri":1,"tzm":480,"ts":"1673182887542", ... },
 "d_val":{"gid":"G1672729495988","index":"0000000294","simpleMode":0,"isPressurized":1,
          "fanspeed":0, ... "aromamode":0,"personalClean":0,"autocollect":1,
          "occurrenceTime":"1673182887521"}}}
```

(Elided parts were not quoted in the source summary. `aromamode` toggles 0/1 with the air freshener switch in the app.)

Known behavioural reports specific to the T9 family:

- T9+: `spot_area` with wrong room ids makes the robot start and then do nothing; a factory reset and re-mapping fixed one case (Deebot-4-Home-Assistant issue #243). REPORTED.
- T9: "the room list is empty in the Home Assistant entity" with the T8 AIVI capability set (client.py #621 comment). REPORTED.
- T9 AIVI: reported as docked while cleaning (client.py #1024, open); map not updating (client.py #863, closed). REPORTED.
- T9 with **Bumper**: bot connected to Bumper and visible in its UI, but the HA integration got `{'code': 0, 'devices': [], 'ret': 'ok', 'todo': 'result'}` for `GetGlobalDeviceList` (Deebot-4-Home-Assistant issue #412, Aug 2023; closed as a Bumper problem, no fix recorded). This is the single most relevant prior failure report: the robot side worked, the device-list/product side did not. REPORTED.
- T9 AIVI with MVladislav's Bumper fork: "full compatibility" (discussion #277, Oct 2026). REPORTED.

---

## 4. Firmware

| Fact | Value | Confidence | Source |
|---|---|---|---|
| T9+ (`lhbd50`) firmware seen in the field | **1.4.8** (Dec 2024, EU) | REPORTED (owner's HA device page text) | client.py PR #632 comment by Joey291: "DEEBOT T9+ (lhbd50) von Ecovacs Firmware: 1.4.8" |
| "T9 series" firmware seen in a message header | `fwVer` **2.5.5**, `hwVer` **0.1.1** (Jan 2023) | REPORTED; exact model within the series not stated | ecovacs-deebot.js issue #283 |
| Full T9/T9+ version history / changelog | UNKNOWN | UNKNOWN | robotinfo.dev has no T9 entry; Ecovacs publishes no changelog |
| Version-number scheme caveat | 1.4.8 and 2.5.5 cannot both be the same counter on the same class unless the 2.5.5 unit is an AIVI or CN model. Treat firmware numbers as per-class. | INFERRED | — |
| Sibling histories for orientation | T8 `px30-sl_fw` 1.2.5 (2020-05) … 1.7.1 (2021-07); N8 `zj2008_t8SE_fw` 1.1.3 (2021-01) … 1.2.0 (2022-06); T8 AIVI `px30-ai_fw` 1.2.9 … 1.11.8 (2021-06); T10 Plus `zj2102-x3-n10_fw` 1.7.2 (2022-08) | VERIFIED | robotinfo.dev |
| Firmware container | encrypted `.bin`, ~40-65 MB for the T8 generation | VERIFIED for T8/N8, INFERRED for T9 | robotinfo.dev |
| OTA delivery | pushed via the app when on Wi-Fi; "Smart Cleaning → Settings → About DEEBOT → Update DEEBOT"; robot must be docked with battery ≥ 50 % | VERIFIED (generic Ecovacs FAQ) | help.ecovacs.com FAQs |
| OTA security | Ecovacs robots "use a deterministic symmetric key to decrypt firmware updates" (CVSS 7.5 record); 2018 finding "Device can be rooted by MITM by using malicious OTA" (Deebot 900) | REPORTED; T9 applicability not stated | gcve.eu search excerpt; DEF CON 32 slides |
| Firmware changes that broke local/self-hosted use on T9 | none found | UNKNOWN | — |
| CPE | `cpe:2.3:o:ecovacs:deebot_t9_firmware:-:*:*:*:*:*:*:*`, no CVE attached on the page | VERIFIED | cpe.gcve.eu |

Sibling changelog entries that hint at features a T9 firmware probably also received (INFERRED only): T8 1.5.3 (2020-08) added Cleaning Preference, Cleaning Sequence and Edit Areas; N8 1.2.0 (2022-06) added five auto-empty intervals, time-zone selection after network configuration, and made auto-boost suction default off.

---

## 5. Official documentation

### 5.1 Manuals

| Document | URL | Notes | Confidence |
|---|---|---|---|
| DEEBOT T9 Instruction Manual, EN/DE/ES/FR/IT/RU/PL/NL, 170 pages, doc no. `451-2010-0731` | https://site-static.ecovacs.com/upload/file/support/2021/04/28/031400_4619.pdf | 89.6 MB, text is outlined (no text layer; pages were rendered and read). Model DLX13, docks CH1822 and CH1918. | VERIFIED |
| DEEBOT T9 manual, EN/ZH-TW/ZH-CN/MS/TH/AR (linked from the SG **T9+** support page) | https://site-static.ecovacs.com/upload/file/support/2021/04/02/092457_8999.pdf | not downloaded | VERIFIED (link) |
| DEEBOT T9 English (FR site upload, 2022) | https://site-static.ecovacs.com/upload/fr/file/support/2022/07/28/061008_4986-DEEBOTT9English.pdf | not downloaded | REPORTED |
| T9+ specific manual and "Auto-Empty Station" manual | listed on regional T9+ pages (e.g. `DEEBOT T9+_DA.pdf`, `Auto-Empty Station-Dansk-(Danish).pdf` on ecovacs.com/dk); English direct URL not located | Ecovacs ships the T9 manual plus a separate station leaflet for the T9+ | REPORTED |
| Support pages | https://help.ecovacs.com/global/support/deebot-t9 , https://help.ecovacs.com/sg/support/t9-plus , https://help.ecovacs.com/us/support/deebot-t9-plus | T9+ pages reuse the T9 FAQ set (46 FAQs) | VERIFIED |
| Air-freshener GHS sheets | `…/2021/08/06/073722_4547.pdf`, `073838_9583.pdf`, `073914_2445.pdf` under site-static.ecovacs.com/upload/file/support | irrelevant to protocol | VERIFIED |
| EU Declaration of Conformity | https://www.ecovacs.com/global/compliance | referenced by manual p. 5 | VERIFIED (reference) |

### 5.2 Wi-Fi setup, pairing mode and reset (verbatim from the manual unless noted)

Prerequisites (manual p. 10):

- "Your mobile phone is connected to a Wi-Fi network."
- "The 2.4GHz band wireless signal is enabled on your router."
- "The Wi-Fi indicator light on DEEBOT is slowly flashing."
- "DEEBOT is fully charged and the power switch of DEEBOT is turned on."
- "Turn off mobile phone's cellular data (you can turn it back on after setup)."
- "You are using a 2.4GHz or 2.4/5 GHz mixed network." / "Your router supports 802.11b/g/n and IPv4 protocol." / "Do not use a VPN (Virtual Private Network) or Proxy Server." / "Do not use a hidden network." / "WPA and WPA2 using TKIP, PSK, AES/CCMP encryption." / "WEP EAP (Enterprise Authentication Protocol) is not supported." / "Use Wi-Fi channels 1-11 in North America and channels 1-13 outside North America" / "If you are using a network extender/repeater, the network name (SSID) and password are the same as your primary network."

Entering pairing (network-setup) mode:

- App catalogue step (VERIFIED, MV `configGroupsResponse.json`): "Briefly press the RESET button for 1 second and then release. You will hear that DEEBOT is ready for network setup."
- Manual troubleshooting #8 (p. 20): "Turn ON Power Switch. Press the RESET Button. DEEBOT is ready for network setup when its Wi-Fi Indicator light flashes slowly."
- The RESET button, Wi-Fi status indicator and power switch are under the top cover (manual p. 8).
- Since `smartType` is `MQ_AP`, the robot then opens its own Wi-Fi access point and the phone joins it to hand over SSID, password and server settings (INFERRED from the smartType name and the "turn off cellular data" instruction; the AP SSID pattern and the HTTP exchange are for the provisioning agent to document — not found in official docs).

Wi-Fi indicator LED (manual p. 10, verbatim):

| LED | Meaning |
|---|---|
| Slowly flashing | Disconnected to Wi-Fi or waiting for Wi-Fi connection |
| Rapidly flashing | Connecting to Wi-Fi |
| Solid | Connected to Wi-Fi |

AUTO button LED (manual p. 17, verbatim): solid white = cleaning, or paused while cleaning; flashing white = charging / starting / relocating; solid red = low battery; flashing red = "The robot has a problem."

Disabling the Wi-Fi radio (manual p. 5, verbatim):

> To disable Wi-Fi module on DEEBOT, power the robot ON. Place the robot on the Docking Station making sure the Charging Contacts on DEEBOT and the Docking Station Pins make a connection. Press and hold the AUTO Mode Button on the robot for 20 seconds until DEEBOT emits 3 beeps. To enable Wi-Fi module on DEEBOT, power the robot OFF and then power ON. The Wi-Fi module is turned on when DEEBOT is restarted.

Connection-failure troubleshooting (manual p. 20, #8 "DEEBOT is not able to connect to the home Wi-Fi network"): incorrect Wi-Fi username or password; incorrect app installed ("Please download and install ECOVACS HOME App"); out of range; network setup started before DEEBOT was ready; "DEEBOT does not support 5 GHz Wi-Fi."

FAQ "Why can't the robot connect to the App, even after completing network setup?" (help.ecovacs.com id 334/335): check that Wi-Fi works; check signal strength; reset the unit and run network setup again.

Not found in official documents (UNKNOWN):

- A documented *factory reset* gesture distinct from the 1-second RESET press (e.g. a long press that wipes maps and Wi-Fi). The manual documents only the short press. One owner reports doing "a factory reset" on a T9+ without saying how.
- Voice-prompt wording for individual connection failures.
- After moving a robot from the Ecovacs cloud to Bumper (DNS redirect), community practice is: power the robot off with the switch under the lid, wait, power on (bmartin5692/bumper issue #108, written for T8). REPORTED.

### 5.3 Official developer documentation

| Item | Finding | Confidence |
|---|---|---|
| Ecovacs Open Platform | exists: `https://open.ecovacs.com` (outside mainland China) and `https://open.ecovacs.cn` (mainland China). An access key (AK) is created in the console (`https://open.ecovacs.com/preparationForUse`). | REPORTED (from Ecovacs's own `ecovacs-ai/ecovacs-mcp` README; console not opened) |
| What it exposes | a cloud API wrapped by Ecovacs's MCP server (`pip install ecovacs-robot-mcp`, env `ECO_API_KEY`, `ECO_API_URL`; SSE endpoint `https://open.ecovacs.com/sse?ak=…`). Four tools: device list (returns nicknames); start cleaning with `act` = `s` start / `r` resume / `p` pause / `h` stop; recharging with `act` = `go-start` / `stopGo`; working status returning `cleanSt`, `chargeSt`, `stationSt`. | REPORTED |
| Relevance to Bumper | Low. It is cloud-to-cloud, keyed to an Ecovacs account, and documents none of the robot-side MQTT/JSON protocol. The `act` letters (`s`, `r`, `p`, `h`, `go-start`, `stopGo`) do match the robot's JSON `clean`/`charge` action vocabulary, which is a useful cross-check. Which robot models the platform supports is not stated. | INFERRED |
| Official robot-protocol documentation for the T8/T9 generation | none published | VERIFIED (absence in everything searched) |
| De-facto protocol references | deebot-client (`DeebotUniverse/client.py`), ecovacs-deebot.js, `Ligio/ozmo` `developing.md` (OZMO 950 only), Dennis Giese's talks | VERIFIED |

---

## 6. Glossary of Ecovacs identifiers, with what a T9+ sends

Real values below come from owner-posted dictionaries (sections 1.4, 1.2). Serials and dids are truncated.

| Identifier | Meaning | Where it appears | T9+ example | Stable? |
|---|---|---|---|---|
| `did` | Device id: a UUID assigned to the unit (cloud "thing" id). Primary key of a robot. | MQTT client id prefix; topic segment; every API device entry | UUID v4 shape `xxxxxxxx-xxxx-4xxx-xxxx-xxxxxxxxxxxx`, e.g. `9404d140-…` (lhbd50 owner, ioBroker #143) | per unit, stable |
| `class` (a.k.a. `mid`, `classid`, "device class", `vac_bot_device_class` in Bumper's `models.py`) | 6-character model/variant code. Key into `productIotMap`. In the app pairing catalogue the field is called `mid`. | MQTT client id, topics, device list, product map | `lhbd50` or `um2ywg` (or `626v6g` for TEO+) | per product variant |
| `resource` (a.k.a. `res`) | 4-character string identifying the robot's connection endpoint; third part of the MQTT identity. | MQTT client id suffix; topics; device list | `C0nN`, `eG7s` (both lhbd50); `KjsJ` (um2ywg); `2vPL` (ucn2xe) | **per unit**, not per model. Whether it changes on re-pairing is UNKNOWN. |
| MQTT client id | `{did}@{class}/{resource}` | MQTT CONNECT | e.g. `9404d140-…@lhbd50/C0nN` (composed from one owner's values, did truncated) | Bumper parses exactly this in `bumper/mqttserver.py` lines 389-401 and registers the bot with `bot_add(username, did, class, resource, "eco-ng")`. |
| `sn` / `name` | Serial number. In cloud device lists the field is called `name`. Bumper takes the MQTT **username** as the SN. | device list `name`; label on robot; MQTT username | `E03M00…C09HHBM0…` (lhbd50, 2021), `E03N007…` (lhbd50), 20 characters. Other family members: `E03400…` (T9 ucn2xe), `E04S…C09HHV7…` (T9 MAX), `E08I…C09HK36…` (T9 AIVI+). | per unit. Used in the UART root-password derivation (REPORTED). |
| `company` | Tenant/platform tag. `eco-ng` = Ecovacs "next-gen" IoT platform (MQTT/JSON). Older XMPP robots are registered by Bumper as `eco-legacy` (`bumper/xmppserver.py` line 541). | device list | `eco-ng` (every T9-family dictionary seen) | constant. HOME `bumper/plugins/bumper_confserver_portal_iot.py` line 39 branches on `bot["company"] == "eco-ng"`. |
| `materialNo` | Ecovacs material/SKU number `110-PPPP-NNNN`; `PPPP` = project (2010 = T9, 2011 = T9 AIVI). | product map; device list | `110-2010-1001` or `110-2010-1401` (lhbd50); `110-2010-1102` or `110-2010-2201` (um2ywg); `110-2010-2202` (626v6g) | **not stable** across map snapshots; informational only |
| `model` | Internal product code string. | product map; device list | `DEEBOT_OZMO_T9PLUS` (lhbd50), `T9_PLUS_ECO_INT` (um2ywg), `T9_PLUS_COSTCO` (626v6g) | stable |
| `UILogicId` | Selects the app's UI plugin / feature set for the robot. Devices with the same value get the same app screens. | product map; device list | `T9_PRO_G` | stable; shared by all WW non-AIVI T9 classes |
| `pid` / `_id` | Product record id (Mongo ObjectId). `pid` in device lists equals `_id` in the product map. | product map; device list | `5f88195e6cf8de0008ed7c11` (lhbd50); `608b9981fc527c00087fddf1` (um2ywg) | stable |
| `icon` / `iconUrl` | Icon file id and URL on `portal-ww.ecouser.net/api/pim/file/get/{icon}`. | product map; device list | `603f51243b03f50007b6c2ca` (lhbd50) | stable. A self-hosted server must serve or stub this URL if the app is used. |
| `deviceName` | Product marketing name from the product map. | device list | `DEEBOT T9+` | per class |
| `nick` | User-chosen nickname. | device list | `bobik`, `Schrotti` (owner examples); empty until set | user data |
| `smartType` | Provisioning/transport family. | product map; pairing catalogue | `MQ_AP` (MQTT + Wi-Fi AP provisioning) | stable |
| `ota` | Whether OTA is offered. | product map; device list | `true` | — |
| `service` | Regional endpoints assigned to the device. | device list; pairing catalogue | `{"jmq": "jmq-ngiot-eu.dc.ww.ecouser.net", "mqs": "api-ngiot.dc-eu.ww.ecouser.net"}` (EU owners); pairing catalogue uses `jmq-ngiot-de.area.ww.ecouser.net` | regional. These are host names a self-hosted setup must redirect. |
| `product_category` | Product line. | device list | `DEEBOT` | constant |
| `bindTs` | Bind timestamp, ms. | device list | `16980437…` | per binding |
| `status` | Online flag in device list. | device list | `1` | dynamic |
| `homeId`, `homeSort`, `offmap`, `otaUpgrade`, `updateInfo` | App "home" grouping and update info. | device list | `homeSort: 1` or `9999`, `offmap: true`, `otaUpgrade: {}`, `updateInfo: {"needUpdate": false, "changeLog": ""}` | app data |
| `fwVer` / `hwVer` | Firmware / hardware version in the `header` of each JSON message from the robot. | MQTT message body header | T9+ lhbd50: firmware 1.4.8 reported in HA; a T9-series unit: `fwVer` 2.5.5, `hwVer` 0.1.1 | per firmware |
| `tzm`, `ts`, `pri` | Header fields: time-zone offset in minutes, timestamp ms, priority. | message header | `"pri":1,"tzm":480,"ts":"1673182887542"` | — |
| `groupId`, `seriesId`, `mid` | Pairing-catalogue ids (config groups). | `configGroupsResponse` | series `5f88158263b43d0008cdcbe7` "T9 Family"; group `5f8816506cf8de0008ed7c07` "DEEBOT T9+", `mid` `lhbd50` | stable |

A complete owner-posted device-list entry for a T9+ (client.py issue #620, VERIFIED; `did`/`name` withheld by me):

```json
{
  "did": "<redacted>",
  "name": "<redacted serial>",
  "class": "um2ywg",
  "resource": "KjsJ",
  "company": "eco-ng",
  "service": {"jmq": "jmq-ngiot-eu.dc.ww.ecouser.net", "mqs": "api-ngiot.dc-eu.ww.ecouser.net"},
  "deviceName": "DEEBOT T9+",
  "UILogicId": "T9_PRO_G",
  "materialNo": "110-2010-1102",
  "pid": "608b9981fc527c00087fddf1",
  "product_category": "DEEBOT",
  "model": "T9_PLUS_ECO_INT",
  "ota": true,
  "nick": "bobik",
  "homeSort": 1,
  "status": 1,
  "offmap": true
}
```

(Key order and the omission of `icon`, `bindTs`, `updateInfo`, `homeId`, `otaUpgrade` follow the fields that could be recovered from the issue; the `lhbd50` dictionary in PR #632 shows those additional keys.)

---

## 7. Open questions (things this research could not settle)

1. Which commands a T9+ actually answers for the station (`getAutoEmpty`/`setAutoEmpty`, `stationAction`/`emptyDustBin` naming, frequency values) — libraries disagree (section 1.1 notes). Needs a capture.
2. Whether `GetMapSet` or `GetMapSetV2`, and `clean` or `clean_V2`, are what current T9+ firmware expects. ecovacs-deebot.js says V2; deebot-client's T9 file uses the non-V2 map-set.
3. The air-freshener get/set command name.
4. SoC, Wi-Fi module, FCC ID of DLX13.
5. T9+ firmware history beyond the single data point 1.4.8, and whether current firmware still accepts a self-signed/own-CA TLS certificate.
6. The class reported by US- and AU-market units named "DEEBOT T9+".
7. The physical difference between `DEEBOT_OZMO_T9PLUS` and `T9_PLUS_ECO_INT`.
8. Maximum number of stored maps.

---

## 8. Sources

Local files (all read directly):

- `/home/user/bumper/bumper/models.py` (lines 1471-1508), `/home/user/bumper/bumper/mqttserver.py` (lines 384-432), `/home/user/bumper/bumper/plugins/bumper_confserver_portal_iot.py`
- `scratchpad/src/bumper-mvladislav/bumper/web/static_api/productIotMap.json`, `configGroupsResponse.json`, `configNetAllResponse.json`; `docs/reference/models.md`
- `scratchpad/src/bumper-edenhaus/bumper/web/plugins/api/pim/productIotMap.json`
- `scratchpad/src/ecovacs-deebot-js/library/productIotMap.json`, `models.js`, `modelTypes.js`, `capabilityTypes.js`, `dictionary.js`, `ecovacsMessageDispatcher.js`, `managers/capabilityManager.js`; `docs/SUPPORT_TIER.md`, `docs/MODELS.md`; `scratch/sixty_plus_groups.md`
- `scratchpad/src/iobroker-ecovacs/lib/deebotModel.js` (lines 440-482, 1080-1093), `main.js`
- `scratchpad/src/deebot-client/deebot_client/hardware/` (`x5d34r.py`, `p95mgv.py`, `8kwdb4.py`, symlinks `lhbd50.py`, `um2ywg.py`, `ucn2xe.py`, `ipohi5.py`, `659yh8.py`, `626v6g.py`)
- `scratchpad/src/bumper-upstream/bumper/models.py`

(`scratchpad` = `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad`.)

Ecovacs official:

- T9 manual PDF: https://site-static.ecovacs.com/upload/file/support/2021/04/28/031400_4619.pdf
- https://help.ecovacs.com/global/support/deebot-t9 ; https://help.ecovacs.com/sg/support/t9-plus ; FAQ ids 321, 327, 331, 334, 335, 364 under those pages
- https://www.ecovacs.com/au/deebot-robotic-vacuum-cleaner/t9-plus (spec table)
- https://ecovacs.com/sg/newsroom/official-news/introduces-9-in-1-deebot-t9 (press release, 13 April 2021)
- https://raw.githubusercontent.com/ecovacs-ai/ecovacs-mcp/main/README_EN.md (Open Platform)

Issue trackers:

- https://github.com/DeebotUniverse/client.py/issues/620 (T9+ `um2ywg` dictionary)
- https://github.com/DeebotUniverse/client.py/pull/632 (T9 PLUS `um2ywg`; `lhbd50` owner, fw 1.4.8)
- https://github.com/DeebotUniverse/client.py/pull/666 ("Add 24 similar models", includes `lhbd50`)
- https://github.com/DeebotUniverse/client.py/issues/621 (T9 `ucn2xe`)
- https://github.com/DeebotUniverse/client.py/issues/684 (T9 AIVI `8kwdb4`, CN)
- https://github.com/DeebotUniverse/client.py/issues/874 (T9 AIVI+ `kw9ayx`)
- https://github.com/DeebotUniverse/client.py/issues/1086 (T9 MAX `i8ydl0`, `yyh8m3`)
- https://github.com/DeebotUniverse/client.py/issues/1638 ("T9 power", `dj8zpr`)
- https://github.com/DeebotUniverse/client.py/issues/1024 , /863 (T9 AIVI behaviour)
- https://github.com/home-assistant/core/issues/132335 (T9+ unsupported in HA 2024.12)
- https://github.com/DeebotUniverse/Deebot-4-Home-Assistant/issues/412 (T9 + Bumper, empty device list), /243 (T9+ rooms)
- https://github.com/mrbungle64/ioBroker.ecovacs-deebot/issues/143 (T9+ `lhbd50`), /172 (T9+ other class), /151 (auto-empty), /270 (T9 series)
- https://github.com/mrbungle64/ecovacs-deebot.js/issues/78 (compressed room boundaries on T9+), /283 (aroma mode, fwVer 2.5.5)
- https://github.com/bmartin5692/bumper/issues/108 (T8 series with Bumper; T9+ question unanswered)
- https://github.com/MVladislav/bumper/discussions/277 (T9 AIVI reported compatible)

Third-party:

- https://robotinfo.dev (Dennis Giese): `detail_ecovacs.b742vd_0.html` (T8), `x5d34r` (T8 AIVI), `36xnxf` (N8), `rss8xk` (T10 Plus); no T9 page
- https://dontvacuum.me/talks/DEFCON32/DEFCON32_reveng_hacking_ecovacs_robots.pdf (Giese & braelynn, 2024-08-11)
- https://fccid.io/2AZAT , https://fccid.io/2A64B (no DLX13)
- https://cpe.gcve.eu/products/f02ef4d5-5013-5244-83d3-7271e3febdba (T9 firmware CPE)
- Retailer SKU listings: https://www.pbtech.com/product/HOMEVC0002/reg (DLX13-54EH), stls.store and mvideo.ru (DLX13-44 = T9), justbuy.com.ua (T9 PLUS DLX13-54), filterix.ru (DLX13-54ED) — seen as search-result excerpts
- China launch: https://www.tmtpost.com/5126460.html , jd.zol.com.cn, post.smzdm.com — search-result excerpts

Pages that could not be read (403 or truncated): manuals.plus UK compliance statement for DLX13, fcc.report company page, TechRadar T9+ review, ecovacs.com/us T9+ page (now redirects to a current-range page).
