# G — Controller side: official app, Home Assistant and other clients for a DEEBOT T9+ (`lhbd50`) on Bumper

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Research date: 2026-11-14. Research only; nothing under `/home/user/bumper` was modified.

Confidence labels used throughout:

- **VERIFIED** — read directly in source code, a data file, or a primary page fetched during this research.
- **REPORTED** — stated by a third party (issue, discussion, forum post, maintainer comment); not reproduced here.
- **INFERRED** — my conclusion from verified facts; the reasoning is given.
- **UNKNOWN** — could not be established.

Nothing here was tested against a real robot, a real phone, or a running Bumper instance. All "works / does not work" statements about `/home/user/bumper` are static code-path analysis unless marked otherwise.

Abbreviations: **local** = `/home/user/bumper` (tunlezah fork, functionally the 2021 upstream). **MV** = MVladislav/bumper `main` at `8bf91b9` (2026-11-12). **dc** = deebot-client (DeebotUniverse/client.py) at `00e7b11` (2026-11-08).

---

## 0. Headline conclusions

1. **The primary acceptance target should be Home Assistant's built-in `ecovacs` integration in self-hosted mode** (deebot-client 18.7.0). Your prior is confirmed. Reasons:
   - `lhbd50` has a hardware definition in deebot-client 18.7.0, the version HA `dev` pins (VERIFIED).
   - Every REST route and MQTT feature that client uses already exists in the local fork (VERIFIED route by route; end-to-end behaviour INFERRED, not run).
   - It needs no CA on a phone, no patched APK, no port-443 SNI proxy and no CodePush bundles.
2. **The official app is a much harder target than "stretch goal" suggests, for a T9+ specifically.** In app versions ≥ 2.4.4 the T9 device page is very likely not native UI keyed by `UILogicId`. It is an encrypted H5 "plugin" bundle named `t93DH5`, delivered through CodePush (bundle contents VERIFIED; the T9_PRO_G → `t93DH5` mapping INFERRED). The local fork serves none of the CodePush endpoints.
3. **Current app versions (3.x) cannot log in to the local fork at all** (INFERRED from VERIFIED gaps): no `/v2/.../user/login2`, no RSA `PUBLIC.KEY.CONFIG`, no NGIoT command bridge, no CodePush, no `homed`. The same class of failure is REPORTED for app 2.4.4 against the upstream code (bmartin5692 issue #138).
4. **On Android the current app needs a patched APK**; on iOS there is no documented way to make a current app control an MQTT robot through Bumper (one open failure report, no success report found).
5. **No Bumper fork can onboard a factory-fresh robot by itself.** MV added the server half of the app's Wi-Fi setup on 2026-11-07, but it still needs the official app to do the phone-to-robot AP step, and the robot must accept Bumper's certificate. The maintainer's stated normal path is: set the robot up with the real Ecovacs cloud first, then redirect DNS.
6. **No report of a T9+ (`lhbd50`) or T9 (`ucn2xe`) running on any Bumper fork was found.** The closest is one line for the T9 AIVI (`659yh8`): "full compatibility", no details (MV discussion #277, 2026-10-12, REPORTED).
7. Valetudo does not support any Ecovacs robot, so it is not an alternative (VERIFIED on Valetudo's supported-robots page).

---

## 1. Official Ecovacs Home app (Android / iOS)

### 1.1 Current versions

| Fact | Confidence | Source |
|---|---|---|
| Android package is `com.eco.global.app`. | VERIFIED | MV `scripts/app/create-unpinned-app.sh` |
| Newest Android build seen: 3.16.1, uploaded to APKMirror 2026-09-22. Play Store may be newer. | REPORTED | APKMirror listing via search |
| MV's patch script defaults to 3.16.0 (APKPure `versionCode=141`); it lists 3.15.1, 3.11.0, 3.10.0, 3.9.1 as alternatives and `version=latest` as "≥ 3.16.1". | VERIFIED | MV `scripts/app/create-unpinned-app.sh` lines 51–56 |
| deebot-client impersonates app `global_e` version `3.14.0`, channel `google_play`. | VERIFIED | dc `deebot_client/authentication.py` `_META` |
| The Ecovacs cloud started rejecting old client versions and unverified client device IDs in July 2026 (code `1013`, "Please update to the latest version to continue"; email-code device verification). | REPORTED | HA core issues #176484 / #177484; simon42 forum thread; HA PRs #177429, #186796 |

The last row matters for Bumper only indirectly: it makes cloud-first onboarding (section 4) depend on a current app and an email round trip, and it is a new reason people move to self-hosting.

### 1.2 TLS trust and certificate pinning

**Android**

- Apps targeting API 24+ ignore user-installed CAs by default. Local docs say Android 7+ "requires root" and that on Android 14+ the system store moved into the Conscrypt APEX, so the `adb push` recipe has no effect there (VERIFIED, `/home/user/bumper/docs/Use_With_App.md`).
- MV docs: on Android 10+ the system partition is read-only, so "use the patched app instead" (VERIFIED, MV `docs/usage/mobile_app.md`).
- What the current app actually pins, per MV (VERIFIED as documented; REPORTED as fact about the app):
  - The app ships a `network_security_config.xml` with `<debug-overrides><certificates src="user"/>`. Setting `android:debuggable="true"` makes it trust a user CA for the web API, CodePush and the H5 pages. "Nothing on those paths pins a certificate."
  - **MQTT is a real pin.** The app's Paho fork builds its `SSLSocketFactory` from a certificate embedded in a `classes*.dex`, which replaces the platform trust store. Without removing it, "no command reaches an MQTT robot" in the app (telemetry and, per MV, relayed commands).
  - The **NGIoT channel uses a native mbedTLS stack** that reads the system CA store and ignores the user store, so a user-installed Bumper CA does not cover it.
- Ecovacs advisory DSA-20241217001 (2024-12-17): TLS certificate validation was ignored in the robot "plugins"; fixed in app 3.0.0 and later (VERIFIED on ecovacs.com). INFERRED consequence: plugin (H5) traffic in app < 3.0.0 accepted any certificate; ≥ 3.0.0 validates.

**iOS**

- Both forks document only "install `ca.crt` as a profile, then enable full trust" (VERIFIED, local `docs/Use_With_App.md`, MV `docs/usage/mobile_app.md`).
- No iOS equivalent of the APK patch is documented anywhere (VERIFIED by absence in MV docs). INFERRED: if the iOS app embeds the same MQTT pin, a current iOS app cannot receive robot traffic through Bumper without re-signing the IPA. Whether iOS has that pin is **UNKNOWN**.
- REPORTED failure: bmartin5692 issue #156 (2026-03-07, open, no replies): iPhone 16 Pro Max, iOS 26.3, Ecovacs Home 3.11.0; "data submission error (81006)" on launch, "network error" on login; Home Assistant and the robots connect to the same Bumper fine. Fork not stated.
- REPORTED: iOS showed Bumper's certificates as not trusted until validity was under 398 days (MV discussion #88, 2025-05-27; maintainer advised `-days` < 398). The local fork's generated certificates are valid for 2 years (VERIFIED, `docs/Create_Certs.md` line 54), so this risk applies to it.
- No success report for a current iOS app against any fork was found (UNKNOWN whether it can work).

### 1.3 App versions the forks document as working

| Source | Statement | Confidence |
|---|---|---|
| Local `README.md` / `docs/Use_With_App.md` | App support "was written against the app versions of 2019 to 2021. Current app versions have not been tested." Tested apps listed only as "Ecovacs / Ecovacs Home", no version. | VERIFIED |
| Upstream last commit `df36bdd` (2021-06-05, Robert Resch) | "add new endpoints for app v2 (#116)" — this is the app-facing level of the local fork. | VERIFIED |
| bmartin5692 issue #138 (2023-08-23) | On the upstream code: Ecovacs Home **2.0.0 works**, **2.4.4 fails** at login with `Value Y of type java.lang.String cannot be converted to JSONObject`; a commenter suggests app **≤ 2.1.3** or patching `getConfig` to return `{"publicKey": ...}`. Tested on Android 6 with an OZMO 920. | REPORTED |
| MV README at tag `v0.4.1` (2026-08-04) | Ecovacs Home 2.2.1 ✅, 2.4.1 ✅ "Works best", 2.4.3 ✅, ≥ 2.4.4 needs the pinning bypass; "Deebot 4 Home Assistant 2.1.2 ✅"; "EcovacsBumper (HA integration) 1.5.3 ✅". | VERIFIED (as documented) |
| MV README on `main` (2026-11) | "The official Ecovacs app works with Bumper once it is patched, and the patch is not tied to an app version anymore - there is no version table to keep." | VERIFIED (as documented) |
| MV `docs/internals/sniffing.md` | Still tells developers to install 2.4.1 for unpatched sniffing. | VERIFIED |
| MV discussion #205 (May 2026, OZMO 920) | With the then-current script, 3.9.1 / 3.0.0 / 3.11.0 failed (`SSLV3_ALERT_CERTIFICATE_UNKNOWN`, robot "offline", "Data acquisition timed out"); **2.3.5 worked** with the old script on a Pixel 6a (GrapheneOS) and a stock S10e. Maintainer then recommended 3.11.0, fallback 2.4.1. | REPORTED |
| MV discussion #121 (2026-10-23) | Maintainer released "a new script version to unpin the APP" — this is the one that also removes the MQTT pin. | REPORTED |

The cause of the 2.4.4 failure in row 3 is VERIFIED in the local code: `handle_getConfig` returns `"value": "Y"` for every requested key, including `PUBLIC.KEY.CONFIG` (`bumper/plugins/bumper_confserver_v1_private_common.py` lines 116–123).

### 1.4 Patched-APK and old-version approaches in the docs

All from MV `docs/internals/certificate-unpinning-app.md` (VERIFIED as documented):

| Method | Needs | MQTT works | Maintained |
|---|---|---|---|
| `scripts/app/create-unpinned-app.sh` | docker (+ adb, `certs/ca.crt`, **arm64 device**) | yes | yes |
| `create-unpinned-app-legacy.sh` (apk-mitm in a container; embeds Bumper's CA; default app 3.4.0) | docker | no | no |
| Manual apk-mitm | node, npm, java, adb | no | no |
| Manual apktool (replace `network_security_config.xml`) | java, adb | no | no |
| Manual mitmproxy `android-unpinner` | python, java, adb | no | no |

Details of the maintained script:

1. Downloads the XAPK from APKPure and unpacks the splits.
2. Sets `android:debuggable="true"` (activates the app's own debug-overrides for user CAs).
3. Corrupts the embedded MQTT certificate string in the dex so the app's factory returns `null` and Paho falls back to the platform trust store.
4. `zipalign`s and re-signs every split with a key kept in `certs/bumper-apk.jks`.
5. The user installs with `adb install-multiple` and installs `ca.crt` as a **user** CA.

Caveats stated there: re-signing changes the signature, so the first install wipes app data; the account screens are React Native + Hermes, there is no x86_64 build, so an x86_64 emulator shows a white login screen.

The local fork has no patch tooling (VERIFIED: no `scripts/app`, only the root recipe in `docs/Use_With_App.md`). The MV script is server-independent, so it can be used with the local fork to solve the *trust* problem; it does not solve the missing endpoints.

### 1.5 Login flow: what the current app does vs. what the local fork serves

Flow as documented by MV (`docs/internals/authentication.md`, VERIFIED as documented) and independently implemented by deebot-client (VERIFIED in `authentication.py`):

| # | Current app (3.x) | Local fork | Gap |
|---|---|---|---|
| 1 | `GET /v1/private/…/common/getConfig?keys=PUBLIC.KEY.CONFIG` → RSA public key (base64 DER inside a JSON string `{"publicKey": …}`) | Route exists, returns `"Y"` | **Breaks app ≥ 2.4.4** (REPORTED #138, cause VERIFIED) |
| 2 | `GET /v2/private/…/user/login2` with `encryptAccount`, `encryptPwd` | **Missing.** v2 has only `user/checkLogin` | **Blocks login** (INFERRED) |
| 3 | `GET /v1/global/auth/getAuthCode?uid&accessToken&bizType=ECOVACS_IOT&deviceId` → IT token | Present | — |
| 4 | `POST /newauth.do` `{"todo":"OLoginByITToken","itToken":…}` → auth code | Route present (`handle_newauth`); response-shape parity with the current app UNKNOWN | — |
| 5 | `GET /api/appsvr/oauth_callback?state={"cid":…}&code=…` → `userId`, JWT `access_token`, `refresh_token`, `expire_at` | Present, returns opaque UUID tokens, not JWTs | Compatibility with current app UNKNOWN |
| 6 | `GET /api/appsvr/oauth/token?grant_type=refresh_token…` | **Missing** | Session refresh fails (INFERRED) |
| 7 | `users/user.do` `loginByItToken` / `GetAuthCode` (legacy clients, deebot-client) | `loginByItToken` present; `GetAuthCode` todo **missing** | Fine for deebot-client, which only uses `loginByItToken` |
| 8 | Signing parameters `authAppkey`, `authTimespan`, `authTimeZone`, `requestId`, `authSign`; legacy `appid`/`ts`/`sign` | Ignored | None (both forks ignore them) |
| 9 | App connects MQTT to `mq*.ecouser.net:443`, host built into the app | MQTT only on 8883; 443 is HTTPS | Needs the nginx SNI proxy from `docs/Docker.md` (VERIFIED documented) |

Legacy v1 flow (app ≤ ~2.3, deebot-client, ecovacs-deebot.js): `v1/private/…/user/login` → `getAuthCode` → `loginByItToken`. All present locally (VERIFIED).

`v3` exists in MV only as `/v3/private/…/common/getBottomNavigateInfoList`. `yiko` appears as `/v2/private/…/common/YIKOBasicSetting` and `/api/sds/baidu/audio/getcred` (voice assistant; the T9+ has no YIKO hardware — robot-side detail, not checked here).

### 1.6 How the app renders a T9+ — native `UILogicId` vs. downloaded H5 bundle

Evidence, strongest first:

1. **Product catalogue (VERIFIED).** Both the local `bumper/models.py` (lines 1472–1508) and MV `productIotMap.json` describe `lhbd50` as name `DEEBOT T9+`, model `DEEBOT_OZMO_T9PLUS`, `UILogicId: T9_PRO_G`; `ucn2xe` is `DEEBOT T9`, same `UILogicId`. MV adds `smartType: MQ_AP`. The T9 AIVI (`659yh8`) has `UILogicId: T9_AF_G`.
2. **CodePush catalogue (VERIFIED).** MV `codePushConfig.json` (resource `codepush_config`, "global codepush", 79 modules, host `codepush-base.dc-eu.ww.ecouser.net`) contains modules `t93DH5` and `t9aivi3DH5`, next to `t10H5`, `t103DH5`, `t10More`, `x1proH5`, `t20unih5`, `t30h5`, `keplerh5`, `uniapph5`, `common_h5_wificonfig`, `robotDiscovery`, `netDiagno` and others.
3. **The `t93DH5` package itself (VERIFIED; downloaded from the public URL in MV `updateCheck.json`, 6.77 MB, hash listed there `63d8ac4d…`).**
   - Outer zip: `t93DH5/dist/package.json` + `t93DH5/dist/t93DH5.zip`.
   - `package.json`: `{"name":"t93DH5","ecovacshome-ios":"2.4.4","encryption":true,"loadmode":"File","version":"240227.151031.215219","ecovacshome-android":"2.4.4","furniture3d":false}`.
   - The inner zip is password-encrypted (content not readable), but its file list is visible: `index.html`, `js/app.*.js`, `js/home.*.js`, a dozen chunks, web workers `map-info`, `map-info-v2`, `map-trace`, `minor-map`, Draco/glTF decoders, `module.config.json`, `protocols.json`, 107 furniture `.glb` models including `T9集成充电座.glb` ("T9 integrated charging dock"), and Lottie animations `T9Pro_clean_sweep_lottie.json`, `T9Pro_clean_mop_lottie.json`, `auto_empty.json`, `findDevice.json`, `normal_charging.json`, `sleep.json`, `virtualDraw_1..4.json`, `update_finished.json`, `erp_disconnected.json`.
   - `updateCheck.json` entry: label `v3`, `is_mandatory: true`, published 2024-03-05, download host `ecovacs-na-codepush.s3.us-west-1.amazonaws.com`.
4. **Ecovacs' own wording (VERIFIED).** Advisory DSA-20241217001 calls the per-robot UI modules "plugins".

Conclusions:

- **INFERRED (strong):** `t93DH5` is a complete Vue single-page device UI for the "T9Pro" family (home screen, 2D/3D map, virtual boundaries, auto-empty, charging, find-device), not just a 3D map viewer. The "T9Pro" asset names match `UILogicId` `T9_PRO_G`, and the AIVI variant has its own bundle, as it has its own `UILogicId`.
- **INFERRED (moderate):** app versions **≥ 2.4.4** open a T9/T9+ through this H5 plugin; versions **< 2.4.4** use compiled-in native UI selected by `UILogicId`. Basis: the bundle's declared minimum app version, and the fact that upstream's June 2021 "app v2" work already carried T9/T9+ in the product map and in `productConfigBatch` (pid `5f88195e6cf8de0008ed7c11`, VERIFIED in `bumper_confserver_portal_pim.py`).
- **UNKNOWN:** the exact in-app table mapping `UILogicId`/class → plugin name; whether the APK ships a built-in copy of `t93DH5` or must download it on first open; the zip password scheme. Settling these needs an APK decompile, which was out of scope.

### 1.7 What Bumper must serve or proxy for a T9+ device page to open in a current app

Derived from MV's implementation (VERIFIED as code) and section 1.6:

1. **Device list** — `POST /api/appsvr/app.do` `todo: GetGlobalDeviceList` with the right `UILogicId`, `model`, `deviceName`, `status`. Local: present.
2. **CodePush configuration** — `app.do` `todo: GetCodepush` and `GET /api/appsvr/app/config?code=codepush_config` (returns `codePushConfig.json`). Local: both missing.
3. **CodePush update check** — `GET /v0.1/public/codepush/update_check` and `/api/appsvr/codepush/checkupdate`, plus `POST /v0.1/public/codepush/report_status/{deploy,download}`. Local: missing. MV answers from static `updateCheck.json`.
4. **The package download.** By default MV leaves `download_url` pointing at Ecovacs' S3 bucket (`*.amazonaws.com`, not covered by the Ecovacs DNS overrides), so the phone needs internet for that one host. With `CODEPUSH_LOCAL_PACKAGE=true` MV serves the blob itself at `/api/appsvr/codepush/download/{deployment_key}`. The packages are not in MV's repo; `scripts/data/3-update-eco-codepush-packages.sh` fetches them (no login needed). Because the inner zip is encrypted, Bumper can only relay it unmodified.
5. **Commands** — `POST /api/iot/devmanager.do` (legacy bridge; local: present) and/or `POST /api/iot/endpoint/control[/v2]` (NGIoT bridge: HTTP 200, empty or raw body, result in `x-ngiot-*` headers; local: missing). Which of the two the T9 plugin uses is **UNKNOWN**. MV serves both.
6. **Live state** — MQTT `iot/atr/…` on `mq*.ecouser.net:443` with the app's pin removed; local needs the SNI proxy.
7. **Device-page support calls** MV implements and the local fork lacks: `/api/appsvr/device/prop/list`, `/api/pim/product/setting`, `/api/pim/product/entry/group`, `/api/rapp/sds/user/data/{list,del}`, `/app/dln/api/log/clean_result/{list,data,del}`, `/api/pim/voice/*`, `/api/pim/consumable/getPurchaseUrl`, `/api/neng/v3/*`, `/api/appsvr/ota/firmware`, `/api/ota/products/wukong/class/{class}/firmware/latest.json`, `/api/photo/*`, `app.do` todos `RobotControl`, `GetAppVideoUrl` (MV special-cases key `t9_promotional_video`), `GetDeviceProtocolV2`, `DecodeQrCode`. Which of these are hard requirements for the T9 page is **UNKNOWN**.
8. **App shell** — `/api/homed/*` (homes/rooms), `/api/basis/*`, `/api/ecms/app/*`, `/api/appsvr/app/config` (several codes, including `webview_trusted_host_suffixes`), the `v2`/`v3` private routes. Local: missing.

### 1.8 Route gap list: MV (≈ what the current app calls) vs. the local fork

Method: MV's pinned route table `tests/web/routes.txt` (251 unique paths) against the routes registered in `bumper/confserver.py` + `bumper/plugins/*.py` (53 paths). 51 paths are common. VERIFIED mechanically.

**Present in both** (the 2021 surface): `/lookup.do`, `/newauth.do`, `/v1/global/auth/getAuthCode`, `/api/users/user.do`, `/api/appsvr/{app.do,oauth_callback,service/list}`, `/api/iot/devmanager.do`, `/api/dim/devmanager.do`, `/api/lg/log.do`, `/api/pim/product/{getProductIotMap,getConfignetAll,getConfigGroups,software/config/batch}`, `/api/pim/file/get/{id}`, `/api/pim/dictionary/getErrDetail`, `/api/ecms/app/ad/res`, `/api/neng/message/{hasUnreadMsg,getShareMsgs,getlist}`, `/api/rapp/sds/user/data/map/get`, `/upload/global/…`, and v1 private `user/{login,checkLogin,getAuthCode,logout,checkAgreement,checkAgreementBatch,getUserAccountInfo,getUserMenuInfo,changeArea,queryChangeArea,acceptAgreementBatch}`, `common/{checkAPPVersion,checkVersion,uploadDeviceInfo,getSystemReminder,getConfig,getAreas,getAgreementURLBatch,getTimestamp}`, `ad/*`, `campaign/homePageAlert`, `message/*`, `shop/getCnWapShopConfig`, `userSetting/getSuggestionSetting`, and v2 `user/checkLogin`.

**Missing locally — likely blocking for a current app**

- Auth: `/v2/private/…/user/login`, `/v2/private/…/user/login2`, `/api/appsvr/oauth/token`, RSA key behind `common/getConfig`, `user.do` todos `GetAuthCode`, `logout`, `GetUsersInfo`.
- Commands: `/api/iot/endpoint/control`, `/api/iot/endpoint/control/v2`.
- UI delivery: `/api/appsvr/app/config`, `/api/appsvr/codepush/checkupdate`, `/api/appsvr/codepush/download/{key}`, `/v0.1/public/codepush/update_check`, `/v0.1/public/codepush/report_status/*`, `app.do` todo `GetCodepush`.
- Homes: `/api/homed/home/{list,create,update,delete,role/list,member/role/update}`, `/api/homed/member/list`, `/api/homed/device/move`, `/api/homed/v2/matter/{fabric,paa}`.

**Missing locally — device page / features**

- `/api/appsvr/device/prop/list`, `/api/appsvr/device/{did}/nickname`, `/api/appsvr/device/blacklist/check`, `/api/appsvr/ota/firmware`, `/api/appsvr/product/getConfigGroups`, `/api/appsvr/akvs/start_watch`.
- `/api/pim/product/{setting,entry/group,image,getShareInfo}`, `/api/pim/voice/{get,getLanuages,download/{id}}`, `/api/pim/v2/voice/getLanuages`, `/api/pim/consumable/getPurchaseUrl`, `/api/pim/{eventdetail,faqproblem}.html`.
- `/api/rapp/sds/user/data/{list,del}`, `/app/dln/api/log/clean_result/{list,data,del}`, `/api/photo/{all,list,download}`, `/api/ota/products/wukong/class/{class}/firmware/latest.json`.
- `/api/neng/message/read`, `/api/neng/v2/message/push`, `/api/neng/v3/{message/latest_by_did,message/list,message/pushStatus,product/msg/tabs,shareMsg/hasUnreadMsg,shareMsg/read}`.
- Config-net H5 pages: `/app_adv/pim/{network_setup_preparation_by_series,find_qrcode,faq_problem_new,active_discovery,offline,viewWiFi}.html`, `/pim/*.html`.

**Missing locally — app shell, mostly stubs**

- `/api/basis/{dc/get-by-area,time/timezones}`, `/api/ecms/app/{ad/res/v2,ad/res/v3,element/hint,push/event,resources,user/theme,user/theme/enabled}`, `/api/ecms/file/get/{id}`, `/api/appsvr/{improve*,notice/home,notice/list}`, `/api/notice/app`, `/api/content/agreement`, `/api/new-perm/token/sst/issue`, `/api/sds/baidu/audio/getcred`, `/api/microservice-recomend/userReminderResult/`, `/api/idi/data_collect/upload/generalData` (robot upload), `/biz-app-config/api/v2/chat_bot_id/config`, `/Global_APP_BuryPoint/api[/appevent]`, `/sa`, `/web/page`, `/config/Android.conf`, `/public/{id}/{image}`.
- 82 private routes, including v1 `common/{getBottomNavigateInfoList,getUserConfig,getUserDevice,deleteUserDevice,getAllServiceInfo,getAreaSupportService,getCurrentAreaSupportServiceInfo,getAboutBriefItem}`, `user/{getMyUserMenuInfo,getMemberInfo,loginHistory,modifyPassword,sendEmailVerifyCode,checkEmailVerifyByScene,bindEmail2,addBackupEmail,getBackupEmailByAccount,changeLang,checkUserDeviceSN,cancelAcceptAgreementBatch,center/modifyUserNickname}`, `userSetting/{getMsgReceiveSetting,getUserAccountSetting,modifyUserAccountSetting,saveUserSetting}`, `device/{getCurrent,otp/generate}`, `verify/check`, `agreement/getUserAcceptInfo`, `help/*`, `member/*`, `intl/member/*`, `discover/info/*`, `service/*`, `tips/*`, the whole `osmall`/`osmall2` shop tree; v2 `common/{getBottomNavigateInfoList,getCurrentAreaSupportServiceInfo,YIKOBasicSetting}`, `message/{hasMoreUnReadMsg,moduleConfiguration,waterfallFlow}`, `member/{getBindBenefit,getExpByScene}`, `help/getHelpIndex`, `user/{checkAgreementBatch,cancelAcceptAgreementBatch,modifyPassword}`, `userSetting/getMsgReceiveSetting`; v3 `common/getBottomNavigateInfoList`.

MV's capture-derived shape file `tests/web/response_shapes.json` additionally lists paths the real app called that MV itself does not route: `/api/appsvr/device/unbind`, `/api/appsvr/video/pwd/verify`, `/api/appsvr/akvs/{end_watch,start_watch/v2}`, `/api/basis/time/now`, `/api/ecms/app/switch`, `/api/homed/device/sort/update`, `/api/neng/v3/message/del`, `/api/neng/v3/shareMsg/getShareMsgs`, `/api/pim/product/{info,software/config}`, `/api/rapp/sds/user/data/{get,set}`, `/api/vbridge/voice/intro`, `app.do#SetDeviceSettingV2` (VERIFIED as file contents). The task's `api/dln` appears as `/app/dln/…` (prefix `/app`, not `/api`).

### 1.9 Other local gaps that affect the app

- **Service list** is a 7-key 2021 version with one-label hosts (`users-base.ecouser.net` etc.); MV returns 16 keys including `ngiot`, `base`, `codepush`, `setApConfig` (VERIFIED both).
- **Certificate SANs**: local `create_certs/Bumper_SAN.txt` covers `*.ecovacs.com`, `*.ecouser.net`, `*.ecovacs.net`, `*.ww.ecouser.net`, `*.dc-eu.ww.ecouser.net`, `*.dc.ww.ecouser.net`, `*.area.ww.ecouser.net`. Hosts such as `api-app.dc-na.ww.ecouser.net` or `…dc-as…` are not covered (VERIFIED). Only relevant for hostname-based clients (app, ecovacs-deebot.js) outside the EU data centre.
- **`PollSCResult`** returns a bare `{"ret":"ok"}` (section 4).
- **Product catalogue** is dated 2021-04-15 (comment in `models.py`); T9/T9+ are in it.

---

## 2. Home Assistant — built-in `ecovacs` integration, self-hosted mode

### 2.1 History and status

| Fact | Confidence | Source |
|---|---|---|
| deebot-client-based integration is in HA core since 2024.2.0. | VERIFIED | Deebot-4-Home-Assistant README |
| Self-hosted mode added by PR #108944 "Update Ecovacs config_flow to support self-hosted instances", merged 2024-01-31 (so 2024.2). #115294 (2024-04-23) made the self-hosted client id use the HA location name. | VERIFIED (commit list) |
| #169831 (2026-05-05): options no longer hidden behind advanced mode. #177429 (2026-07-30): device verification. #186796 (2026-10-16): account credentials persisted. | VERIFIED (commit list) |
| HA `dev` pins `deebot-client==18.7.0` and `py-sucks==0.9.11`; iot_class `cloud_push`; codeowners @mib1185, @edenhaus, @Augar. | VERIFIED | `manifest.json` |
| edenhaus (Robert Resch) wrote the last upstream Bumper commit, maintained the now-archived edenhaus/bumper, and co-owns the HA integration. | VERIFIED | git logs, manifest |

### 2.2 Exact setup steps (from `config_flow.py`, `strings.json`, docs)

1. Settings → Devices & services → Add integration → **Ecovacs**.
2. Step "user": **Mode** = `Self-hosted` (default is Cloud; text: "Select Self-hosted only if you have a working self-hosted instance").
3. Step "auth": fill in
   - **Username** — any; docs: "If authentication is disabled, you can enter any valid email address".
   - **Password** — any string (it is MD5-hashed client-side and Bumper ignores it).
   - **Country** — a 2-letter country (defaults to HA's configured country).
   - **REST URL** — `http://SELF_HOSTED_INSTANCE:8007`
   - **MQTT URL** — `mqtts://SELF_HOSTED_INSTANCE:8883`
4. The first attempt fails on the MQTT URL (`cannot_connect`) because Bumper's certificate is not trusted by HA. **Only after an error** does the form show **Verify MQTT SSL certificate** (default on); turn it off and submit again. (VERIFIED: the field is added inside `if errors:`.)
5. HA then lists devices and creates entities.

The docs page says the settings are "based on the information from Bumper's documentation" and links `bumper.readthedocs.io` (VERIFIED).

### 2.3 Constraints (all VERIFIED in code unless marked)

- **URL schemes**: REST must be `http` or `https`; MQTT must be `mqtt` or `mqtts`; both are validated as URLs. `mqtt` defaults to port 1883, `mqtts` to 8883.
- **REST has no "don't verify" option.** It uses HA's shared aiohttp session with normal verification. So REST must be plain `http://…:8007`, or HTTPS with a certificate HA trusts and a matching hostname. `https://<ip>:443` with Bumper's own CA will fail.
- **The local fork's MQTT listener is TLS-only on 8883** (`docs/How_It_Works.md`), so `mqtt://` cannot be used with it. MV also exposes plain 1883.
- With `mqtts` and verification on, deebot-client uses `ssl.create_default_context()` (CA and hostname checks). With verification off HA passes its no-verify context.
- **One REST URL replaces all three cloud hosts** (`portal_url = login_url = auth_code_url = override_rest_url`). No DNS override is needed on the HA host.
- **Country**: avoid `CN`. For China deebot-client calls `user/loginCheckMobile` and uses org `ECOCN`; the local fork has no such route. `GB` is sent as `UK`. Any other country works; continent is irrelevant once URLs are overridden.
- **Client device id** in self-hosted mode is `HA-<slug of HA location name>`, stored in the entry.
- **One entry per username**: `_async_abort_entries_match({CONF_USERNAME})`. A cloud entry with the same username blocks the self-hosted one. REPORTED (MV discussion #288): with a cloud entry still present only configuration entities appeared; delete the cloud entry first.
- **Supported-model caveat**: a device is used only if its `company` is `eco-ng` and deebot-client has `deebot_client/hardware/<class>.py`. Otherwise HA logs `Device "…" not supported` and points to client.py issue #612. Since HA 2024.12 there is no generic fallback (REPORTED in #612). `eco-legacy` devices go to the old `sucks` XMPP path.
- Device verification (`1013`) only triggers if the server answers code `1013`; Bumper never does.

### 2.4 Is the T9+ supported by the HA integration?

- **Yes at the library level (VERIFIED).** `deebot_client/hardware/lhbd50.py` exists at tag `18.7.0` (HTTP 200 on raw.githubusercontent.com) and at `13.0.0` (then under `hardware/deebot/`); it is absent at `8.0.0`. In the current tree it is a symlink to `um2ywg.py` (the other T9+ class id). `ucn2xe.py` is a symlink to `x5d34r.py`.
- HA publishes no model list; support is defined by that file. The docs say only that support "heavily depends on contributions from the community".
- The definition is JSON-over-MQTT (`DataType.JSON`) with: clean / clean area, charge, fan speed (quiet, normal, max, max+), water amount, lifespans (brush, filter, side brush, unit care), map (cached info, major/minor map, rooms, trace, position, multi-map, relocation), stats, network info, volume, advanced mode, carpet boost, TrueDetect, continuous cleaning, clean count, clean preference, clean logs, play sound, custom command.
- **No station / auto-empty capability appears in `um2ywg.py`** (VERIFIED by grep for `station`/`auto_empty`). INFERRED: HA will not expose the T9+'s auto-empty station controls; that is a deebot-client limitation independent of Bumper.
- No HA or deebot-client issue mentioning `lhbd50` with Bumper was found. Related PRs for the T9 family exist (#624, #630, #651 per search; not read).

### 2.5 What the integration exercises on Bumper

REST (base = REST URL), all VERIFIED in dc source:

| Call | Purpose | Local route |
|---|---|---|
| `GET /v1/private/{country}/EN/{deviceId}/global_e/3.14.0/google_play/1/user/login?account&password&requestId&authTimespan&authTimeZone&authSign&authAppkey` → expects `code "0000"`, `data.accessToken`, `data.uid` | password login | present |
| `GET /v1/global/auth/getAuthCode?uid&accessToken&bizType=ECOVACS_IOT&deviceId&…` → `data.authCode` | IoT token | present |
| `POST /api/users/user.do` `todo: loginByItToken` → `result: ok`, `userId`, `token`, optional `last` | portal credentials | present |
| `POST /api/users/user.do` `todo: GetDeviceList` and `POST /api/appsvr/app.do` `todo: GetGlobalDeviceList` (run in parallel, merged by `did`) | device list; needs `company`, `class`, `did`, `resource`, `name`, optional `nick`, `deviceName` | present; local adds `deviceName`, `UILogicId`, `model` from the product map |
| `POST /api/iot/devmanager.do?mid&did&td=q&u&cv&t&av` body `{cmdName, payload, payloadType: "j", td: "q", toId, toRes, toType, auth}` | every command and query | present (bridged by the helper bot) |
| `POST /api/lg/log.do?td=GetCleanLogs…` | clean log | present |
| `POST /api/pim/product/getProductIotMap` | library helper, not needed by HA | present |

Not used: `login2`, `getConfig` (only in the device-verification path), `newauth.do`, `oauth_callback`, NGIoT `endpoint/control`, CodePush, `pim` config-net, `homed`.

MQTT, VERIFIED in `mqtt_client.py`:

- Client id `{user_id}@ecouser/{device_id}`, username `user_id`, password = portal token.
- Subscriptions per device: `iot/atr/+/{did}/{class}/{resource}/j`, `iot/p2p/+/+/+/+/{did}/{class}/{resource}/q/+/j`, `iot/p2p/+/{did}/{class}/{resource}/+/+/+/p/+/j`.
- It publishes nothing; commands go over REST. It needs the broker to fan out the robot's `atr` messages and to let it observe `p2p` traffic between helper bot and robot.

Static trace against the local fork (INFERRED to work, not run):

- With `use_auth = False` (default), `_auth_any` creates/reuses `tmpuser`, registers the device id and returns `uid = fuid_tmpuser`.
- `getAuthCode` on the global path reads `deviceId` from the query and finds the user by device id.
- `loginByItToken` with a `userId` checks the auth code (handles the `fuid_` prefix) and echoes the auth code back as `token`.
- The MQTT auth plugin treats `…@ecouser/…` as an app client and accepts it if the auth code matches, or unconditionally while `use_auth` is false.
- `GetGlobalDeviceList` only returns bots whose class is in `EcoVacsHomeProducts`; `lhbd50` is there. The robot's MQTT login records it with `company = "eco-ng"` (`mqttserver.py` line 400).

### 2.6 Reports about HA + Bumper

- REPORTED working: DEEBOT N8 Pro Care with HA self-hosted on MV ("both connected easily", discussion #288, 2026-10-21); N8+ ×2 (#277, 2026-10-02); OZMO 920 with plain deebot-client v18 scripts on MV with RSA certificates (#205, 2026-05); bmartin5692 #156 mentions HA and the robots working with Bumper.
- REPORTED failing: Deebot 901 — HA login timed out and Bumper logged no login attempt, unresolved (HA community thread 444073, May–June 2025); XMPP models N79/N79S return empty replies or disabled entities (MV #264, #283; bmartin5692 #159).
- REPORTED: a T8 owner on MV sees only the helper bot and asks how to add a vacuum; unanswered (MV #306, 2026-11-08). "Ozmo T8 AIVI — any attempts?" unanswered (MV #98, 2025-07).
- Maintainer statement (MV #86, 2025-05-19): "Yes, it works with client.py"; a model must be in both Bumper's `productIotMap.json` and client.py's device list.
- No report for T9 / T9+ with HA + Bumper was found.

---

## 3. Other controllers

| Controller | Can it target Bumper? How | `lhbd50` support | Confidence |
|---|---|---|---|
| **deebot-client (Python library) directly** | Yes, first class: `create_rest_config(override_rest_url=…)`, `create_mqtt_config(override_mqtt_url=…, ssl_context=…)`. Same code path as HA. | Yes (18.7.0) | VERIFIED |
| **Deebot-4-Home-Assistant (HACS)** | Had a "Bumper" mode (user/password `Bumper`, country `it`, continent `eu`, `verify_ssl False`). Retired 2024-04-03 in favour of core. | Not for T9+ at its last release (INFERRED: `lhbd50` absent in dc 8.0.0) | VERIFIED / INFERRED |
| **ecovacs-deebot.js** (1.0.0-alpha.23, 2026-07) | REST hosts are hard-coded templates (`gl-{country}-api.ecovacs.com`, `gl-{country}-openapi.ecovacs.com`, `api-app.dc-{continent}.ww.ecouser.net`, `portal-{continent}.ecouser.net`); no base-URL option. MQTT has options `{serverAddress, serverPort, protocol, rejectUnauthorized}` "mainly for local testing"; verification is off by default. So: DNS override on the Node host **plus** Node trusting Bumper's CA for HTTPS (e.g. `NODE_EXTRA_CA_CERTS`, INFERRED) **plus** a SAN matching the continent host. | Yes: `models.js` has `lhbd50` "DEEBOT T9+", `MQ_AP`, capabilities incl. `PLUS`, type `T9` | VERIFIED (code); workability INFERRED |
| **ioBroker.ecovacs-deebot** (1.4.16-alpha.7) | No server setting. Config has email, password, country, `authDomain` (a select between Ecovacs and yeedi). Only via DNS override + CA trust on the ioBroker host, as above. Pins `ecovacs-deebot` 0.9.6-beta.12. | Via the library; whether the pinned version has `lhbd50` not checked (UNKNOWN) | VERIFIED (config) |
| **node-red-contrib-ecovacs-deebot** | README mentions no custom server; same library, same DNS approach. T9 not named in its support tiers. | Via library (UNKNOWN for pinned version) | VERIFIED (README) / INFERRED |
| **openHAB Ecovacs binding** | Bridge parameters are only `email`, `password`, `continent`; no custom server. Only via DNS override + Java trust store (INFERRED). | "T9 series" listed under "likely to work", not verified | VERIFIED (docs) |
| **sucks** (wpietri 0.9.x, 2020; `py-sucks`) | XMPP only. Docs show a `server_address` override to Bumper:5223. | **No** — T9+ is MQTT/JSON | VERIFIED |
| **ozmo / deebotozmo-style libs** (Ligio/ozmo) | Has `verify_ssl` (path to CA "useful for Bumper") and `server_address` for the MQTT host, but REST hosts are hard-coded old `eco-{country}-api.ecovacs.com` and `users-{continent}.ecouser.net:8000`. DNS override needed. | No T9 definitions found by grep | VERIFIED |
| **Homey Ecovacs app** | No custom-server evidence; forum reports T8/T9 not detected | — | REPORTED |
| **"EcovacsBumper" HA integration 1.5.3** | Listed as working in MV's v0.4.1 README; not investigated | UNKNOWN | REPORTED |
| **Valetudo** | Not applicable. Supported vendors: Xiaomi, Dreame, MOVA, Roborock, Viomi, Eureka, Cecotec, Proscenic, Commodore, IKOHS. "Robots not on this list are not supported." No Ecovacs. | No | VERIFIED |

Related: robotinfo.dev lists several Ecovacs models (T8, T8 AIVI, N8, X1, T10, T20) as rootable over UART with "Valetudo support: n"; T9 / T9+ / T9 AIVI are not listed (REPORTED via page summary). Root is relevant to Bumper only as the way to replace robot-side certificates (MV `certificate-unpinning-bot.md`, tested only on a T10 PLUS).

---

## 4. First-time setup: can a factory-fresh T9+ get onto Wi-Fi and Bumper without the Ecovacs cloud?

### 4.1 What each fork's documentation says

- **Local fork**: no onboarding procedure. `docs/How_It_Works.md`: "once a robot has been configured to access your WiFi it never needs to communicate with EcoVac's servers again." `docs/Use_With_App.md`: "If your robot has already checked into Bumper, then it will be available in the list of robots." Both presuppose a robot that is already on Wi-Fi (VERIFIED).
- **Upstream / edenhaus**: same text; edenhaus is archived (2025-09-09) and points to MV (VERIFIED).
- **MV maintainer, 2025-05-16 (discussion #83, REPORTED)**: the usual method is to set the bot up with the official cloud first, then use Bumper; "the setup with bumper directly was never tested, it is a half implemented function which could or could not work"; "bots now have cert-verification and will possibly not work anymore locally".
- **MV `main` since 2026-11-07** (`1fa288d`, "finish robot Wi-Fi setup when the robot connects"; branch `feat/robot-wifi-onboarding` is two commits, both in `main`; not in tag v0.4.1): `docs/getting_started/robot-onboarding.md` (VERIFIED):
  - Bumper answers the server side of the app's setup for MQTT robots; "the phone still talks to the robot's setup access point; Bumper does not configure the robot's Wi-Fi".
  - It does **not** implement the robot's local endpoint (`http://192.168.0.1:8888/rcp.do`, `SetApConfig`).
  - It does **not** "create a DID, password, class, or resource for a factory-fresh robot. The robot must already have usable credentials."
  - It does not change the robot's certificate trust.
  - One setup at a time; slot lives 30 minutes.

### 4.2 App-side endpoints in "add device"

Sequence from MV's doc and code (VERIFIED as implemented there):

1. Catalogue and guide: `POST /api/pim/product/getConfignetAll`, `POST /api/pim/product/getConfigGroups` (also `/api/appsvr/product/getConfigGroups`), `app.do` `todo: DecodeQrCode` (QR carries `sn` and `mid`), `/api/appsvr/app/config?code=globalapp_netcfg_h5_url_list` (URLs of H5 help pages under `/app_adv/pim/…`), CodePush modules `common_h5_wificonfig`, `robotDiscovery`, `netDiagno`.
2. `POST /api/iot/devmanager.do` `td: PreWifiConfig…` with `sck` → `{"ret":"ok"}`.
3. Phone → robot AP: `SetApConfig` (SSID, password, server data). The service list's `setApConfig: {a: <area>, r: <domain>, v: "ww"}` is what the app hands on (INFERRED from the field name and MV's sequence diagram).
4. Robot joins Wi-Fi, logs in to MQTT, publishes `iot/scsync/<key>`.
5. App polls `td: PollSCResult` with `sck`: pending = `{"ret":"fail","errno":600,"subCode":1}`; success = `{"ret":"ok","did","type","resource","name"}`.
6. `app.do` `GetGlobalDeviceList` with the new `did`; then `homed/device/move`, `appsvr/device/blacklist/check`, `v2 member/getBindBenefit`, `users/user.do` `SetDeviceNick`.

Notes on names in the brief:

- `GetWKVer` is not an app REST endpoint; in the clones it only appears as an MQTT `iot/p2p/GetWKVer/…` robot command in edenhaus tests (VERIFIED).
- `users/user.do` `AddOneDevice` exists in both forks (sets the nickname). In the local fork an unknown DID inserts a broken bot record that breaks `GetGlobalDeviceList` until removed (VERIFIED, `docs/modernisation/CHANGES.md` F-08).
- No `neng` endpoint is part of MV's setup flow; `neng` is the message centre.

### 4.3 State of the local fork for this flow (VERIFIED)

- `PreWifiConfig` → `{"ret":"ok"}`; `PollSCResult` → `{"ret":"ok"}` immediately, with no robot identity and no pending state (`bumper_confserver_portal_iot.py` lines 62–74, same in `dim`). INFERRED: a current app cannot complete a setup on that answer.
- No handling of `iot/scsync/*` in the MQTT server.
- No `DecodeQrCode`, no `app/config`, no config-net H5 pages, no CodePush.
- **Config-net data has no T9 entries.** `confignetAllResponse` and `configGroupsResponse` in `bumper_confserver_portal_pim.py` contain only 2019–2020 models (500/600/700/900 series, OZMO 9xx, T8 `uv242z`, U3, N79 family, Slim, M8x, R9x). A case-insensitive grep for `T9`, `lhbd50`, `ucn2xe` matches only `bumper/models.py` (product map) — plus the T9+ product id in `productConfigBatch` (`{"supported": {tmallstand: False, video: False, battery: True, clean: True, charge: True}}`).
- MV's data does have it: group "DEEBOT T9+" (`groupId 5f8816506cf8de0008ed7c07`), `mid: lhbd50`, `smartType: MQ_AP`, `service.jmq: jmq-ngiot-de.area.ww.ecouser.net`, `supportVer` Android/iOS `2.0.0`, step text "Briefly press the RESET button for 1 second and then release. You will hear that DEEBOT is ready for network setup."

### 4.4 Answer

- **With the local fork: no** (INFERRED, high confidence). It lacks the catalogue entry, the poll semantics and everything the current app needs to even log in.
- **With MV `main`: possibly, unproven for any T9-family robot** (UNKNOWN). Preconditions: patched Android app on an arm64 phone that can reach both Bumper and the robot's AP; the robot's firmware must accept Bumper's certificate (possibly RSA instead of EC, as REPORTED for 920/N20/N30/U2); the robot must already hold a usable identity. No success report for cloud-free onboarding of any model was found.
- **Practical path today (REPORTED as the maintainer's "usual method")**: onboard once with the official app and the real cloud, then switch DNS to Bumper. In 2026 that step needs a current app version and may need the email device-verification code. The robot keeps its Wi-Fi credentials and server names; Bumper creates the bot record at its first MQTT login.
- A controller that never does onboarding (HA, deebot-client) is unaffected by all of this once the robot is on Wi-Fi.

---

## 5. Recommendation matrix

"Works today" refers to the tunlezah fork as it is, for a T9+ already on Wi-Fi and already connecting to Bumper's MQTT. Robot-side acceptance of Bumper's TLS is outside this report and is assumed.

| Controller | Works today with tunlezah/bumper? | What is missing | Effort | Risk |
|---|---|---|---|---|
| **HA `ecovacs`, self-hosted** (dc 18.7.0) | Probably yes (INFERRED from a complete static trace; not run) | Nothing server-side identified. Client-side: no auto-empty station entities for `lhbd50`. | Low: test and fix what a real run shows | Low. Unknowns are robot-side (TLS, JSON command replies through the helper bot). |
| **deebot-client scripts / test harness** | Same as HA | Same | Low; also the natural automated acceptance test | Low |
| **ecovacs-deebot.js / ioBroker / Node-RED** | Plausible (INFERRED) with DNS override + Node trusting the CA | SAN for non-EU continent hosts; exact request-shape parity not traced here (another agent covers it) | Low–medium | Medium: alpha library, hard-coded hosts |
| **openHAB binding** | UNKNOWN | DNS + Java trust store; flow not traced | Medium | Medium–high |
| **Ecovacs Home 2.0.0 – 2.1.3 (Android)** | REPORTED to log in on this codebase (2.0.0, OZMO 920, Android 6). T9+ in those versions: UNKNOWN (catalogue says `supportVer 2.0.0`). | CA trust: Android ≤ 6, or root, or re-patched APK. SNI proxy on 443 for MQTT. | Medium | High: very old app, unverified for T9+ |
| **Ecovacs Home 2.2.x – 2.4.3 (Android)** | UNKNOWN on this codebase; 2.2.1/2.4.1/2.4.3 documented working on MV | Possibly `getConfig` fix and newer stubs; T9 UI presumably native (INFERRED) | Medium–high | High |
| **Ecovacs Home ≥ 2.4.4 / 3.x (Android, patched)** | **No** (INFERRED; #138 REPORTED for 2.4.4) | `login2` + RSA account key, JWT OAuth + refresh, `homed`, `app/config`, CodePush check/download + `t93DH5` package, NGIoT bridge, device-page endpoints, ~80 private stubs, modern service list; patched APK; SNI proxy | Very high — in effect porting MV's web layer | High: moving target with every app release; encrypted bundles; native-TLS NGIoT channel |
| **Ecovacs Home (iOS, current)** | No | All of the above, plus no known way around an MQTT pin (if present) | Very high / maybe impossible | Very high |
| **sucks / XMPP clients** | No (wrong protocol) | — | — | — |
| **Valetudo** | Not applicable | No Ecovacs support | — | — |

### Recommended acceptance target

1. **Primary: HA `ecovacs` self-hosted** — "T9+ works in Bumper" = with REST `http://bumper:8007`, MQTT `mqtts://bumper:8883`, verification off: the device appears with model "DEEBOT T9+", state/battery update live from `iot/atr`, and start/pause/return, fan speed, water amount, room/area clean, map image and lifespans work.
2. **Automate it with deebot-client directly** (same library, same endpoints), so acceptance does not depend on a HA install.
3. **Official app: treat as a separate project, not a stretch goal of the same work.** If it is wanted, decide first between:
   - an old native-UI app (≤ 2.4.3) — smaller server delta, but old APKs and unverified T9+ behaviour; or
   - a current patched app — requires MV-level API coverage and CodePush hosting. Rebasing onto, or borrowing from, MV is more realistic than re-implementing ~200 routes.
4. **Onboarding: document "pair once with the Ecovacs cloud, then redirect DNS"** as the supported path; list cloud-free onboarding as unsupported.

---

## 6. Unknowns and things not checked

- Whether a real T9+ accepts Bumper's certificate and which key type it needs (robot-side agent).
- Whether the helper-bot command bridge in the local fork returns T9+ JSON replies in the shape deebot-client expects (deebot-client agent; not run here).
- The in-app mapping from `UILogicId` / class to CodePush module; whether `t93DH5` is bundled in the APK; the bundle encryption scheme.
- Whether the T9 plugin sends commands via `iot/devmanager.do` or NGIoT `endpoint/control`.
- Whether the iOS app pins the MQTT certificate; whether any current iOS version works with any fork.
- Which Ecovacs Home versions between 2.1.3 and 2.4.3 work against the local 2021 code.
- Whether ioBroker's pinned `ecovacs-deebot` 0.9.6-beta.12 already contains `lhbd50`.
- Current Play Store / App Store version numbers (only third-party listings were seen).
- GitHub pages were read through a summarising fetcher; quotes from issues and discussions are as returned by it and were not checked against raw HTML.

---

## 7. Sources

### Local files

- `/home/user/bumper/bumper/confserver.py` (routes, `ConfServer_AuthHandler`), `bumper/plugins/*.py` (all routes), `bumper/models.py` lines 1472–1508, `bumper/db.py` (`check_authcode`, `loginByItToken`, `bot_toEcoVacsHome_JSON`), `bumper/mqttserver.py` lines 380–456, `bumper/__init__.py` (ports).
- `/home/user/bumper/docs/Use_With_App.md`, `How_It_Works.md`, `Docker.md`, `Create_Certs.md`, `Use_With_Sucks.md`, `modernisation/CHANGES.md`; `README.md`; `create_certs/Bumper_SAN.txt`; `tests/harness/http_cases.json`.
- Scratch clones under `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/`:
  - `bumper-mvladislav` (`8bf91b9`): `README.md`, `docs/usage/{mobile_app,features}.md`, `docs/internals/{certificate-unpinning-app,certificate-unpinning-bot,authentication,architecture,sniffing}.md`, `docs/getting_started/{index,dns,robot-onboarding}.md`, `docs/reference/models.md`, `docs/development/{static-data-update,web-api-endpoints}.md`, `tests/web/routes.txt`, `tests/web/response_shapes.json`, `bumper/web/static_api/{productIotMap,codePushConfig,updateCheck,updateCheck_mapping,configNetAllResponse,configGroupsResponse}.json`, `bumper/web/plugins/api/{appsvr,iot,users}.py`, `bumper/web/payloads.py`, `bumper/onboarding.py`, `bumper/mqtt/server.py`, `scripts/app/*`, `configs/nginx.conf`; `git show v0.4.1:README.md`; `origin/gh-pages:v0.4.1/usage/mobile_app/index.html`; branch `origin/feat/robot-wifi-onboarding`.
  - `bumper-upstream` (`df36bdd`), `bumper-edenhaus` (`6e9f3de`, archived).
  - `deebot-client` (`00e7b11`): `authentication.py`, `api_client.py`, `mqtt_client.py`, `command.py`, `const.py`, `hardware/{lhbd50,um2ywg,ucn2xe,x5d34r}.py`, `util/{countries,continents}.py`.
  - `ecovacs-deebot-js` (1.0.0-alpha.23): `index.js`, `library/{constants,models,ecovacsDeviceSession}.js`. `iobroker-ecovacs`: `io-package.json`, `main.js`, `package.json`. `sucks`, `ozmo`, `deebot-4-ha`.
- Derived files: `…/scratchpad/local_routes.txt`, `…/scratchpad/mv_routes.txt`, `…/scratchpad/ha/` (HA sources), `…/scratchpad/dl_t93dh5/` (downloaded bundle).

### Web

- Home Assistant docs: https://www.home-assistant.io/integrations/ecovacs/ and https://raw.githubusercontent.com/home-assistant/home-assistant.io/current/source/_integrations/ecovacs.markdown
- Home Assistant code (dev): https://raw.githubusercontent.com/home-assistant/core/dev/homeassistant/components/ecovacs/ — `config_flow.py`, `controller.py`, `const.py`, `util.py`, `entity.py`, `manifest.json`, `strings.json`
- HA commit history for `config_flow.py`: https://github.com/home-assistant/core/commits/dev/homeassistant/components/ecovacs/config_flow.py
- HA core issue #177484 (duplicate of #176484): https://github.com/home-assistant/core/issues/177484
- deebot-client tags: https://raw.githubusercontent.com/DeebotUniverse/client.py/18.7.0/deebot_client/hardware/lhbd50.py (200), `…/13.0.0/deebot_client/hardware/deebot/lhbd50.py` (200), `8.0.0` (404)
- deebot-client issue #612: https://github.com/DeebotUniverse/client.py/issues/612
- MVladislav discussions: https://github.com/MVladislav/bumper/discussions — #83, #86, #88, #98, #121, #171, #205, #277, #288, #306, #55
- bmartin5692 issues: https://github.com/bmartin5692/bumper/issues — #125, #130, #138, #156
- Ecovacs advisory: https://www.ecovacs.com/global/userhelp/dsa20241217001
- CodePush package (public): https://ecovacs-na-codepush.s3.us-west-1.amazonaws.com/loMmsQjud7_hXKz6g0EAM1aD2XJO
- Valetudo supported robots: https://valetudo.cloud/pages/general/supported-robots/
- robotinfo.dev: https://robotinfo.dev/
- openHAB Ecovacs binding: https://www.openhab.org/addons/bindings/ecovacs/
- node-red-contrib-ecovacs-deebot README: https://raw.githubusercontent.com/mrbungle64/node-red-contrib-ecovacs-deebot/master/README.md
- ecovacs-deebot.js README: https://raw.githubusercontent.com/mrbungle64/ecovacs-deebot.js/master/README.md
- HA community thread "Ecovacs Deebot, Bumper and HA": https://community.home-assistant.io/t/ecovacs-deebot-bumper-and-ha/444073
- simon42 thread on error 1013: https://community.simon42.com/t/ecovacs-deebot-fehler-1013-temporaerer-workaround-als-custom-integration/89306
- APKMirror listing (app versions): https://www.apkmirror.com/apk/ecovacs-robotics/ecovacs-home
