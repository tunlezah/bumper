# C — Upstream bmartin5692/bumper, edenhaus/bumper, and their issue trackers (T9+ / `lhbd50` research)

> **Appendix to `research.md`.** This is one research agent's report, kept as supporting evidence. Where it disagrees with `research.md`, `research.md` wins (see its section 14). GitHub issue text was read through a summarising fetch tool, so re-check quotes against the linked pages. Paths under `/tmp/…/scratchpad/` refer to the research sandbox, which no longer exists.

Research agent C of 9. Date of research: 2026-11-14. Nothing under `/home/user/bumper` was modified.

## 0. How to read this file

### Evidence labels

| Label | Meaning |
|---|---|
| **VERIFIED-GIT** | Read directly in a local clone (file:line or commit hash given). Strongest evidence. |
| **VERIFIED-WEB** | The GitHub/forum page was fetched with WebFetch. WebFetch returns a *model-written paraphrase* of the page, not raw HTML. Facts (hostnames, ports, numbers, names, dates) come from that paraphrase; short quotes are as the tool returned them. **Re-check the raw page before quoting anything verbatim.** |
| **INFERRED** | My conclusion from verified facts; the reasoning is stated. |
| **UNVERIFIED** | Not found, or could not be read. |

### Access limits (what I could and could not read)

- `api.github.com` / `gh api` / GitHub MCP: **blocked** for every repo except `tunlezah/bumper` (session allow-list). I did not request wider access; the task said to use WebFetch.
- WebFetch on `github.com` HTML **worked** for issue lists, issues, PRs and discussions.
- `https://github.com/bmartin5692/bumper/discussions` returns **404**: upstream has no Discussions (VERIFIED-WEB).
- Upstream's Gitter room (`gitter.im/ecovacs-bumper/community`, README.md:21-23) was **not read** — UNVERIFIED content. Maintainer routinely moved log analysis there (#90, #61), so some diagnoses never reached GitHub.
- Upstream PR list pages 2–3 (PRs #1–#85, mostly the maintainer's own 2019 merges) were **not read**.
- Attachments (pcapng zips in #145, logs in #71/#72) cannot be read through WebFetch — **not read**.

### Local clones used

| Repo | Path | HEAD |
|---|---|---|
| upstream | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/bumper-upstream` | `master` = `df36bdd` (2021-06-05) |
| edenhaus | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/bumper-edenhaus` | `dev` = `6e9f3de` (2025-09-09) |
| MVladislav (cross-reference only) | `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/src/bumper-mvladislav` | `8bf91b9` (2026-11-12) |
| target | `/home/user/bumper` | `f3115b9` |

Helper script (route extraction): `/tmp/claude-0/-home-user-bumper/12ba65db-b706-50e3-9225-aad1666c35b7/scratchpad/agentC/routes.py`; outputs `eden_routes.tsv`, `tun_routes.tsv` in the same directory.

---

## 1. Answers to the key questions (short form)

| Question | Answer | Confidence |
|---|---|---|
| Has anyone reported a **T9+ (`lhbd50`)** working with any Bumper fork? | **No report found.** Only a question: MitchellHayes, 2023-02-24, upstream #108: owns a T9+, asks about status; nobody answered. | VERIFIED-WEB (absence across the four trackers I searched) |
| Has anyone reported a **T9 / T9 AIVI** working? | Yes, three data points: (a) MVladislav #190 (2026-03): T9, FW 2.5.5, connects once port 443 is routed to MQTT; (b) MVladislav discussion #277 (2026-10): "full compatibility with the T9 AIVI"; MVladislav `docs/reference/models.md:32` lists `659yh8` as "Reported as compatible"; (c) Deebot-4-HA #412 (2023-08): T9 visible in Bumper UI but `GetGlobalDeviceList` returned `[]`. | VERIFIED-WEB / VERIFIED-GIT |
| MQTT on **443 or 8883**? | **443** for this generation. OZMO 950 after FW 1.8.2 → `mq-ww.ecouser.net:443` (upstream #103); T9 FW 2.5.5 → 443 (MVladislav #190); OZMO 920 FW 1.8.2 → 443 (upstream PR #154, MVladislav #205); X1 Omni → 443 (MVladislav #89). Older Deebot 901 FW 2.1.3 → robot 8883, *app* 443 (upstream #102). Bumper serves MQTT on 8883 only, so 443 must be demultiplexed. | VERIFIED-WEB |
| Which **hostnames**? | 950: `mq-ww.ecouser.net` (#103). T8: `mq-ww.ecouser.net` (Robert-D in #108). 920: `jmq-ngiot-{region}.area.ww.ecouser.net` per PR #154. **T9/T9+: not stated in any source I read.** | VERIFIED-WEB for 950/T8/920; **UNVERIFIED for T9+** |
| Does the robot **validate the server certificate**? | For T8 AIVI (2021), T9 (FW 2.5.5), T9 AIVI, N8+, 950, 920: every success report used Bumper's own self-signed CA with **no robot modification mentioned** → these robots do not validate the chain. Robots from the T10/X-series generation onward on current firmware **do** validate (T10 Plus 1.7.5, T80, X9, T90, NEO 2.0). | INFERRED (from absence of any cert step in success reports) for T8/T9; VERIFIED-WEB for the newer generation |
| **RSA vs EC** server key? | OZMO 920 FW 1.8.2, U2 Pro, N20, N20 Plus, N30 Plus reject EC certs (`NO_SHARED_CIPHER`); need RSA. tunlezah's `create_certs` already generates RSA-2048 (`create_certs/src/create_certs.go:88,167`), so this is not a problem **as long as nobody switches to EC**. | VERIFIED-WEB + VERIFIED-GIT |
| Any **HTTP endpoint needed before MQTT**? | No evidence for the 950/T8/T9 family. Robert-D (#108) rewrote only three domains and saw the T8 query `mq-ww.ecouser.net`. XMPP robots need `POST /lookup.do` on :8007 (docs/How_It_Works.md:41). Much newer NGIOT robots fetch `https://ca.robotww.ecouser.net/ca-certificates.tar.gz` at boot — not shown for T9. | INFERRED for T9+ (no capture exists) |
| What did T9 owners have to do? | Route robot TCP 443 → Bumper MQTT 8883 (nginx `ssl_preread`, iptables REDIRECT, or VLAN port-forward), keep HTTPS on 443 for the app; DNS-override `ecouser.net`/`ecovacs.com`/`ecovacs.net`; power-cycle robot; pair with the real cloud first. | VERIFIED-WEB |

---

## 2. Section A — Upstream `bmartin5692/bumper` (local git)

### 2.1 History and branches — VERIFIED-GIT

- 292 commits across all refs; first commit 2017-12-15 (torbjornaxelsson's original; `origin/v0.1.0` tip `9564c20`, 2017-12-18, XMPP-only era).
- Branches: `master`, `v0.1.0`, `wip-proxyRequests`, plus 8 unmerged dependabot branches (2021-06 → 2022-12).
- Last five first-parent commits on `master`:

| Hash | Date | Subject |
|---|---|---|
| `df36bdd` | 2021-06-05 | add new endpoints for app v2 (#116) — author Robert Resch (edenhaus) |
| `9b1ae26` | 2021-02-21 | Merge PR #104 log-to-stdout (kushagharahi) |
| `436830c` | 2020-10-11 | add LOG_TO_STDOUT env var |
| `eece03e` | 2020-01-25 | Merge PR #93 fix-92 |
| `82d5448` | 2020-01-25 | change randomid to 4 characters |

- **Brian Martin's own last code commit to master is 2020-01-25.** Everything since is two outside PRs. The project has been unmaintained since 2021-06-05; issue #143 "Is this project still actively supported?" (2024-05) has no maintainer reply (VERIFIED-WEB).

### 2.2 The last commit, `df36bdd` "add new endpoints for app v2 (#116)" — VERIFIED-GIT

21 files, +2774/−900. What it did:

- `bumper/models.py` +2353: replaced `EcoVacsHomeProducts`; 39 → 85 `classid` entries; added the `model` attribute. **This is the commit that introduced `lhbd50` (T9+) and `ucn2xe` (T9)** — `git show 9b1ae26:bumper/models.py` has neither; `df36bdd:bumper/models.py:1471` and `:1490` have them.
- New plugins: `bumper_confserver_portal_ecms.py`, `..._rapp.py`, `..._v1_private_userSetting.py`; extended `appsvr` (service list, oauth_callback), `pim`, `lg`, `v1_private_common`, `v1_private_user`.
- OAuth: `user_add_oauth`, `revoke_expired_oauths` in `db.py`.
- `create_certs/Bumper_SAN.txt`: added `*.ecovacs.net`, `*.ww.ecouser.net`, `*.dc-eu.ww.ecouser.net`, `*.dc.ww.ecouser.net`, `*.area.ww.ecouser.net`.
- `example/docker-compose/` with an nginx stream proxy (new).
- `docs/DNS_Setup.md` +9 lines: app-v2 hostnames (lines 66–71).
- "wait for mqtt start fixes #107".

The service list deliberately returns **single-level** hostnames because the then-current cert was not valid for sub-sub-domains — upstream `bumper/plugins/bumper_confserver_portal_appsvr.py:163-179` (real names commented out at 163–169; served names at 173–179: `users-base.ecouser.net`, `jmq-ngiot-eu.ecouser.net`, `lbo.ecouser.net`, `api-app.ecouser.net`, `msg-eu.ecouser.net:5223`, `jmq-ngiot-eu.ecouser.net`, `api-rop.ecouser.net`). Identical in tunlezah (same file, same lines).

### 2.3 Upstream docs: what was tested — VERIFIED-GIT

- `README.md:9` — "The current master branch is unstable, and in active development."
- `README.md:43-52` — compatibility table: Deebot 900/901 (MQTT), Deebot 600 (MQTT), **Deebot Ozmo 950 (MQTT, master, Ecovacs Home)**, Ozmo 601 (XMPP), Ozmo 930 (XMPP), M81 Pro (XMPP, v0.1.0). **No T8/T9/N8/X1.** The 950 is the only JSON-protocol robot ever listed.
- `docs/How_It_Works.md:33` — "Bots have no authentication and once a robot has been configured to access your WiFi it never needs to communicate with EcoVac's servers again."
- `docs/How_It_Works.md:41` — XMPP robots first `POST` to `lbo.ecovacs.net:8007` to find the XMPP server.
- `docs/How_It_Works.md:55-62` — MQTT robots connect straight to the broker and subscribe to `p2p`; app commands go REST → helperbot → `p2p` topic → response back through REST. Example models given are 600/900/901 (XML payloads); the doc was never updated for JSON robots.
- `docs/Docker.md:52-54` — "nginx proxy, which redirects MQTT traffic on port `443` to port `8883` … The redirection is required as the app v2+ and robots with a newer firmware are connecting to the mqtt server on port 433." (`433` is a typo for 443; reported in #142.)
- `docs/DNS_Setup.md:29` — the app gets its domains dynamically from `api/appsvr/service/list`, "therefore ecovacs can use different domains for different models".
- Default ports: `bumper/__init__.py:189-192` — MQTT 8883, HTTPS 443, HTTP 8007, XMPP 5223.

### 2.4 `wip-proxyRequests` branch — VERIFIED-GIT

11 commits by Brian Martin, 2020-01-18 → 2020-01-20, branched from `c01223a`; **never merged**; +511/−51 over `__init__.py`, `confserver.py`, `db.py`, `mqttserver.py`. It is a man-in-the-middle learning mode:

- Enable with env `BUMPER_PROXY_MODE` or `--proxy-mode`. Logs to `logs/proxymode.log`.
- **HTTP**: `confserver_proxy_app()` replaces every route with a catch-all `web.route("*", "/{path:.*}", handle_proxy)` (keeping `/`, `/lookup.do`, and the admin routes local). Each request is forwarded to the *real* Ecovacs server by hard-coded IP with the original `Host` header and `verify_ssl=False`; request and response bodies are logged.
- Real IPs come from a TinyDB table `config_proxymode`, seeded with US defaults (`gl-us-api.ecovacs.com` 47.252.51.29, `portal-ww.ecouser.net` 47.88.66.164, `mq-ww.ecouser.net` 47.254.52.46, …). These 2020 IPs are almost certainly stale.
- **MQTT**: when a robot authenticates, Bumper opens a second MQTT client (`BumperProxyModeMQTTClient`, `verify_mode = ssl.CERT_NONE`) to the real broker **with the robot's own client-id, username and password** on **port 8883**, mirrors the robot's subscriptions upstream, and relays both ways. The sender field (topic segment 3) of cloud→robot `p2p` messages is rewritten to `proxyhelper` so replies can be intercepted.
- Helperbot subscription widened from three topics to `iot/#`.
- Unfinished: single `ecohelpername` per client (breaks with concurrent requests), no docs, `exit(1)` if no MQTT server configured, a dead `start_site_thread` experiment.

### 2.5 What upstream left unfinished — VERIFIED-GIT / VERIFIED-WEB

1. **No 443/8883 demultiplexing in Bumper itself** — only an nginx example. Cause of the single most common failure (§4.1).
2. **Proxy mode** never merged (§2.4).
3. **Authentication**: `use_auth = False` (`bumper/__init__.py`); issues #7 "Make it secure" and #8 "Authentication and Permissions" open since 2019.
4. **App v2 endpoints incomplete** — PR #116 description says endpoints remain missing and only the iOS app was tested; later app versions break (#138, #156).
5. **`GetCleanLogs` for JSON robots** — `lg/log.do` hard-codes `payloadType "x"` and `<ctl count="30"/>` (tunlezah `bumper/plugins/bumper_confserver_portal_lg.py:56-58`); edenhaus confirms in #109 that GetCleanLogs does not work on the 950.
6. **Product list frozen at 2021-04-15** (#130): 85 entries; robots whose class is absent are silently dropped from `GetGlobalDeviceList`.
7. **Camera/AIVI video** not implemented (#108).
8. **Multi-floor maps / area editing** unresolved (#71). Live status in app broken without 443 routing (#102).
9. **Pairing / Wi-Fi provisioning through Bumper** — never implemented; only stubs (`PollSCResult`, `PreWifiConfig` in `bumper_confserver_portal_iot.py:63-72`, `..._dim.py:59-60`).
10. Cert tool hard-codes serial numbers (`create_certs.go:92` `big.NewInt(1653)`, #117) — still true in tunlezah (`create_certs/src/create_certs.go:92,192`).
11. `PR #121` "Forward to correct recipient" (edenhaus, 2021-06-10, proxy-mode fixes) left open.

---

## 3. Section B — Issue trackers

### 3.1 Upstream issue inventory

92 issues total (VERIFIED-WEB, list pages 1–4). **Search `T9` → exactly one hit: #108.** Titles containing `lhbd50` or `ucn2xe`: none.

Issues I read in full are detailed below. Read-by-title-only (not opened): #157, #153, #149, #146, #144, #140, #129, #126, #112, #107, #106, #105, #101, #99, #98, #96, #95, #94, #92, #85, #83, #81, #79, #77, #73, #69, #66, #59, #58, #57, #55, #54, #51, #50, #48, #42, #41, #38, #36, #35, #31, #27, #26, #25, #23, #22, #21, #10, #8, #7, #6, #5, #3.

### 3.2 Issues about newer JSON-protocol robots

All VERIFIED-WEB.

#### #108 — "Add T8 series models" (open; brcros, 2020-12-31; 21 comments) — the only upstream thread mentioning T9/T9+
URL: https://github.com/bmartin5692/bumper/issues/108
- edenhaus 2021-04-15: PR #116 updated the model list incl. T8; cannot guarantee, he only owns an OZMO 950.
- edenhaus 2021-06-10: "The T8 uses MQTT/JSON. All new robots will probably use it."
- **mjdyson 2021-06-25: T8 AIVI works with Bumper** (Docker, router DNS forwarding, controlled via "Deebot for Home Assistant"). The Ecovacs app could not connect (Android DNS/DoH suspected).
- Robert-D 2021-09-13: AdGuard rewriting **three domains**; robot queried `mq-ww.ecouser.net`, got Bumper's address, but did not appear under Bots. mjdyson: power-cycle the robot so it re-resolves; his T8 AIVI appears under both Bots and MQTT.
- edenhaus 2021-09-14: iOS easier than Android; Android needs root + custom cert. Notes T9 AIVI launched that day.
- pcdiks 2021-10-02: T8 AIVI works; camera does not. edenhaus 2021-10-24: camera not implemented.
- **MitchellHayes 2023-02-24: owns a T9+, asks its status. No reply.**
- Not stated: whether mjdyson used the nginx proxy or which port his T8 used. UNVERIFIED.

#### #103 — "[Deebot950] No connection after update bot to 1.8.2" (open; schwatter, 2020-09-19)
URL: https://github.com/bmartin5692/bumper/issues/103
- Symptom: 950 stopped connecting after FW 1.8.2.
- Red herring: sniffing the *app* showed `puplic.itls.eu-central-1.aliyuncs.com` / `47.61.64.194:1883`, `securemode=2, signmethod=hmacsha1, ext=1` (Aliyun IoT, app side). Retracted by the author.
- **edenhaus 2021-04-02: the 950 is "connecting to the URL `mq-ww.ecouser.net` on port 443"; Bumper listens for MQTT on 8883. "As workaround I redirected the traffic from the bot to 8883".**
- schwatter 2021-04-02: fixed by editing `__init__.py` to `mqtt_listen_port = 443` (HTTPS then cannot also be on 443).
- edenhaus 2021-04-16: "you can't run two services on the same port" … "You probably will require a reverse proxy." → example in PR #116.
- TLS/cert validation, SNI: not discussed.

#### #128 — "OZMO N8 PLUS" (open; webwarrior-ws, 2021-12-22)
URL: https://github.com/bmartin5692/bumper/issues/128
- Success report: "All functions seem to be working fine" with the Ecovacs Home Android app; multi-floor maps untested. No setup detail.

#### #132 — "X1 Support" (open; haarp, 2022-05-23; 23 comments)
URL: https://github.com/bmartin5692/bumper/issues/132
- Upstream Bumper does not work with X1 Omni. willliamchan 2024-02: U2 Pro works on upstream; X1 Omni works on `ghcr.io/mvladislav/bumper` (specific tag `sha-8f8cccf`, later `:develop`) behind `nginx:alpine`.
- Technerd-SG 2024-02-19: without nginx, log repeats every 5–10 s `aiohttp.http_exceptions.BadStatusLine: 400 … Invalid method encountered` with bytes `b'\x10\\'` — **an MQTT CONNECT packet (first byte 0x10) hitting the HTTPS listener on 443.** With the nginx compose file: works; HA official Ecovacs integration works; map only refreshes after cleaning.

#### #139 — "T10+ can't connect to bumper" (open; phui123, 2023-08-23; 0 comments)
URL: https://github.com/bmartin5692/bumper/issues/139 — Docker + AdGuard; robot never connects; no logs, no answer.

#### #145 — "Deebot Neo 2.0 Plus not working with Bumper" (open; Sam01101101, 2024-06-21)
URL: https://github.com/bmartin5692/bumper/issues/145 — two pcapng captures attached (not readable here); no diagnosis.

#### #152 — "Cant connect to Ecovacs(Deebot) T50 Omni" (open; mario-to-lowercase, 2025-07-29)
URL: https://github.com/bmartin5692/bumper/issues/152
- Class `mezar1`, company `eco-ng`, services `jmq-ngiot-eu.dc.ww.ecouser.net` (MQ) and `api-ngiot.dc-eu.ww.ecouser.net` (API). Unsupported by deebot-client at the time. Pointed to the DeebotUniverse fork. Unresolved.

#### #160 — "DEEBOT NEO 2.0 / eyfj07 / firmware 10.0.6 — local server and TLS trust help" (open; 2026-11-10)
URL: https://github.com/bmartin5692/bumper/issues/160
- TLS 1.3 to `jmq-ngiot-na.dc.robotww.ecouser.net` and `ca.robotww.ecouser.net`. Against a self-signed local listener the robot sends **`bad_certificate` right after ServerHello, before MQTT CONNECT**. Firmware has a packaged CA bundle; verifier is in a UPX-packed `hydra` binary. Shows where the *current* generation is; not T9.

#### PR #154 — "docs: add OZMO 920 … document port 443 redirect for newer bots" (NHerby, 2026-03-03; closed unmerged next day)
URL: https://github.com/bmartin5692/bumper/pull/154
- OZMO 920 (`vi829v`) works on upstream master with Ecovacs Home app.
- Robot connects on **443** to `jmq-ngiot-{region}.area.ww.ecouser.net`; `tcpdump` showed 443 traffic and nothing on 8883. Fix: one iptables PREROUTING REDIRECT for the robot's IP, 443 → Bumper MQTT. Existing wildcard DNS and SAN `*.area.ww.ecouser.net` already cover the name — "purely a port interception issue". Without it the robot "silently stays on the cloud".

#### PR #155 — hbmqtt → amqtt for Python 3.12 (NHerby, 2026-03; closed unmerged)
URL: https://github.com/bmartin5692/bumper/pull/155 — tested on OZMO 920 only. Notes amqtt needs `ssl: True` (bool), a `BaseAuthPlugin` subclass, config-based plugin registration.

### 3.3 Issues on port 443 / "Invalid HTTP method"

| # | Title / URL | Robot | Symptom | Diagnosis | Resolution |
|---|---|---|---|---|---|
| #102 | No live status updates with ECOVACS Home app — https://github.com/bmartin5692/bumper/issues/102 | Deebot 901 FW 2.1.3 | App shows no live position/state | mitmproxy: **app** connects to `mq-ww.ecouser.net:443`; **robot** to the same host on 8883 | nginx `ssl_preread` SNI split (Bumper moved to 30443/38883). kushagharahi confirmed with k8s nginx ingress. Origin of the nginx example. |
| #137 | Invalid HTTP method (closed) — https://github.com/bmartin5692/bumper/issues/137 | OZMO 920 | `Invalid HTTP method` in console | Applied #103's 443→8883 redirect; partial | docker-compose (with nginx) image: robot connects, shows on :8007. App never worked; used HA Deebot integration ("Advanced mode" needed to see the Bumper option). |
| #141 | invalid HTTP method — https://github.com/bmartin5692/bumper/issues/141 | n/a | `BadStatusLine: invalid HTTP method` | Not diagnosed in thread | INFERRED: same MQTT-on-443 cause |
| #142 | Error in documentation — https://github.com/bmartin5692/bumper/issues/142 | Deebot 950 | Docs say 433 and 443 | Typo | alexreddy78: `docker run … -p 443:8883 -p 8007:8007 -p 8883:8883 -p 5223:5223` → 950 works via HA (HTTPS sacrificed; iOS app fails). |
| #136 | Port 8883 already in use — https://github.com/bmartin5692/bumper/issues/136 | n/a | HA's own broker on 8883 | — | unanswered |

### 3.4 Issues on certificates (all about the **phone app**, not the robot)

| # | URL | Finding |
|---|---|---|
| #65 Self-signed certificates not accepted by Android client (closed) | https://github.com/bmartin5692/bumper/issues/65 | OZMO 950, Android 8, app 1.3.1: errors `(nnn,-9005)`; TLS alert "Certificate Unknown". Fix: install CA into system store using `openssl x509 -subject_hash_old` (not `-subject_hash`). Maintainer mentions another 950 owner (uchagani) had it working. |
| #43 Investigate Android 9 and Certificate Pinning (closed) | https://github.com/bmartin5692/bumper/issues/43 | Never confirmed pinning. Cert changes for iOS 13 in commit `e873e22` (branch `ozmo950`). |
| #87 Trust certificate on android 9 pie | https://github.com/bmartin5692/bumper/issues/87 | APK repack with network-security-config works for some app versions; one report of crash from Alibaba SDK ("app key or app secret must be initialed"). |
| #127 / #125 Data submission error `206,-9003` | https://github.com/bmartin5692/bumper/issues/127 | Unrooted Android + user CA fails; rooted + system CA works; app ≤ 1.6.3 works. (Reporter also bound to 127.0.0.1.) |
| #115 Working Ecovacs Home / Android version (closed) | https://github.com/bmartin5692/bumper/issues/115 | App 1.1.7 and 1.6.3 on Android 11 reported working. |
| #114 Ecovacs Home App not working on iOS since 2.0.0 (closed by #116) | https://github.com/bmartin5692/bumper/issues/114 | App v2 calls new endpoints → 404; v2 uses OAuth. Hostnames observed (schwatter): `portal-ww.ecouser.net`, `mq-ww.ecouser.net`, `api-app.dc-eu.ww.ecouser.net`, `users-base.dc-eu.ww.ecouser.net`, `lbo.ecouser.net`, `jmq-ngiot-eu.dc.ww.ecouser.net`, `jmq-ngiot-eu.area.ww.ecouser.net`, `msg-eu.ecouser.net`, `api-rop.dc-eu.ww.ecouser.net`. |
| #138 Ecovacs Home 2.4.4 Java error on login | https://github.com/bmartin5692/bumper/issues/138 | `Value Y of type java.lang.String cannot be converted to JSONObject`; proposed fix in `bumper_confserver_v1_private_common.py` ~line 121 (return an escaped JSON string with `publicKey`). Unconfirmed. App ≤ 2.1.3 works. |
| #156 How to connect the app on iOS? (2026-03) | https://github.com/bmartin5692/bumper/issues/156 | Ecovacs Home 3.11.0 on iOS 26.3: error 81006; HA and robots fine. Docs path `./certs/CA/cacert.crt` does not exist. Unanswered. |
| #148 bumper usage without certificate (closed) | https://github.com/bmartin5692/bumper/issues/148 | No content. |
| #123 Question about certs | https://github.com/bmartin5692/bumper/issues/123 | Unanswered. |
| #117 Create certs (go) uses always the same serial number | https://github.com/bmartin5692/bumper/issues/117 | `create_certs.go:92` hard-codes serial 1653; regenerated certs collide in Firefox. Open. |

**No upstream issue reports a robot of the 950/T8/N8 generation rejecting Bumper's certificate.** (VERIFIED-WEB, by absence.)

### 3.5 Issues on "not connecting" / setup

| # | URL | Cause |
|---|---|---|
| #49 Ozmo 950 Not Working (closed) | https://github.com/bmartin5692/bumper/issues/49 | Bound to 127.0.1.1; needed `--listen <LAN IP> --announce <LAN IP>`; then a skipped app-cert step. First 950 success (2019-09). |
| #64, #90 MQTT connection failed | https://github.com/bmartin5692/bumper/issues/64 , /90 | Same loopback default; 443 needs root; `sudo pipenv install`. Maintainer: **fully power-cycle the robot after starting Bumper so it re-resolves DNS instead of cached server IPs**; check `http://<ip>:8007`. |
| #62 Can't use android app – DNS | https://github.com/bmartin5692/bumper/issues/62 | DD-WRT entry redirected only the bare domain, not sub-domains. |
| #124 KeyError on `bot["class"]` | https://github.com/bmartin5692/bumper/issues/124 | OZMO 950; bot row contained only `{"nick": ...}`. No fix. See §6.3 — the cause is visible in code. |
| #130 / PR #131 Update EcoVacsHomeProducts list | https://github.com/bmartin5692/bumper/issues/130 | Product list last updated 2021-04-15; a robot whose class is missing is not returned by `GetGlobalDeviceList`. PR open, unmerged. |
| #109 Question before Testing | https://github.com/bmartin5692/bumper/issues/109 | edenhaus: maps live on the robot, no remap needed; **GetCleanLogs does not work** on 950. |
| #72 Online status "Offline" | https://github.com/bmartin5692/bumper/issues/72 | 950; maintainer: app marks a robot online only if a version query gets an MQTT reply in time. Open. |
| #71 Multi-floor maps | https://github.com/bmartin5692/bumper/issues/71 | 950; map save/room edit unreliable. Open. |
| #158 M79 doesn't connect to MQTT (2026-08) | https://github.com/bmartin5692/bumper/issues/158 | XMPP robot; not relevant, but shows `lookup.do` still announces EcoUpdate at external IP `47.88.66.164:8005`. |
| #159 N79S/SE empty replies (2026-10) | https://github.com/bmartin5692/bumper/issues/159 | XMPP; reporter's **N8+ works fully** on MVladislav 0.4.1 with HA core integration. |

No upstream issue discusses pairing / Wi-Fi provisioning through Bumper. The universal advice (MVladislav #89, #84) is: **pair with the real cloud first, then switch DNS**.

### 3.6 PR #116 thread (https://github.com/bmartin5692/bumper/pull/116) — VERIFIED-WEB

- Opened 2021-04-08 by edenhaus (branch `ecovacs-home`), merged 2021-06-05 by bmartin5692. Fixes #114, #107.
- States that **app v2+ and newer robots connect to MQTT on 443**, and that **the Deebot 950 connects on 443 rather than 8883**.
- Only European domains were captured (edenhaus is in Italy). puddly (USA, Deebot 901) saw `bigdata-international.ecovacs.com`, `recommender.ecovacs.com`, `gl-us-api.ecovacs.com`, `api-app.ecouser.net`, `mq-ww.ecouser.net`.
- edenhaus 2021-04-16: "Ecovacs uses now a lot of sub sub domains and for them the current certs are not valid."
- edenhaus 2021-08-27: the 901 uses "MQTT/xml" while the 950 uses "MQTT/json", so endpoints may be missing for one or the other.
- Declared unfinished: missing endpoints, Android untested, non-EU domains untested.

### 3.7 edenhaus/bumper tracker — VERIFIED-WEB

- Issues: **0** (issues appear never to have been used). PRs: 87 (80 closed, 7 open; nearly all dependabot; #87 "Update product map" merged 2024-11-27; #63 "add S6" open).
- Banner: archived 2025-09-09; README line 1: "ARCHIVED Please use https://github.com/MVladislav/bumper instead" (VERIFIED-GIT `README.md:1`, commit `6e9f3de`).

### 3.8 MVladislav/bumper tracker (cross-check; another agent may own this in depth) — VERIFIED-WEB

#### Issue #190 — "Issue with T9 on FW version 2.5.5" (closed; kyuzumaki, 2026-03-14) — **most relevant thread found**
URL: https://github.com/MVladislav/bumper/issues/190
- Device: **Deebot T9, firmware 2.5.5**, Bumper 0.3.0 (`ghcr.io/mvladislav/bumper:develop`), Debian, Docker, no nginx.
- Symptom: on robot connect, `BadHttpMethod: 400 … Invalid method encountered` with bytes `b'\x10\\'`.
- Diagnosis (reporter): the robot opens its MQTT connection on **port 443, not 8883**.
- Workaround 1: swap ports in compose (`WEB_SERVER_HTTPS_PORT: "8883"`, `MQTT_LISTEN_PORT_TLS: "443"`) → **robot connected**, but app/other HTTPS clients broke.
- Workaround 2 (final): robot on its own VLAN, port-forward its 443 to Bumper's MQTT port.
- Maintainer (2026-05-02): intended design is nginx/traefik in front, routing by SNI; `configs/nginx.conf` map: `mq*` under `eco(vacs|user).(net|com)` → 8883; `mq*` under `aliyuncs.com` → 8883; other `eco(vacs|user)` → 443; `aliyuncs.com`/`aliyun.com` → 443; **default (no SNI) → 8883**.
- No certificate step or robot modification is mentioned anywhere in the thread → INFERRED: T9 FW 2.5.5 accepts Bumper's self-signed chain.
- Not stated: hostname the T9 resolved; class code (`ucn2xe` vs `ipohi5`); cert key type in use.

#### Discussion #277 — T9 AIVI
URL: https://github.com/MVladislav/bumper/discussions/277 — njmdietrich 2026-10-12: "I can report full compatibility with the T9 AIVI." No firmware/setup detail. Recorded in `docs/reference/models.md:32` (VERIFIED-GIT, MVladislav clone) as `659yh8` / `T9_AIVI_INT`, firmware "-".

#### Others

| Ref | URL | Relevance |
|---|---|---|
| Issue #89 Issue adding X1 Omni (closed 2025-06) | https://github.com/MVladislav/bumper/issues/89 | QR-code pairing through Bumper **not implemented** (`DecodeQrCode` unimplemented; `globalapp_netcfg_h5_url_list` lookup fails) → pair in cloud first. Then `BadHttpMethod` → bot MQTT on 443 → needed nginx. Sample nginx log: empty SNI on robot MQTT connections. |
| Issue #158 Parser Error (closed 2026-01) | https://github.com/MVladislav/bumper/issues/158 | T20 Omni; same `\x10` on 443; "must be run with docker-compose". |
| Discussion #142 Usage behind reverse proxy vs MQTT port 443 | https://github.com/MVladislav/bumper/discussions/142 | Maintainer: "Bumper/Bots also uses port 443 for MQTT communication." |
| Discussion #205 OZMO 920 via deebot-client v18 | https://github.com/MVladislav/bumper/discussions/205 | 920 FW 1.8.2, AU region: uses 443 for MQTT; **rejects EC certs → `CERT_KEY_TYPE=rsa`, `CERT_RSA_KEY_SIZE=2048`**; then works. App: only 2.3.5 patched with `create-unpinned-app-old.sh` worked. |
| Discussion #156 / #290 N20 / N20 Plus | https://github.com/MVladislav/bumper/discussions/156 , /290 | ClientHello offers RSA suites only; EC → `NO_SHARED_CIPHER`; N20 Plus (`buom7k`): robot reconnects every 5 s on 443 **with no SNI**; with RSA "no certificate unpinning on the robot was needed". |
| Discussion #90 T80 Omni (45 posts) | https://github.com/MVladislav/bumper/discussions/90 | "bots are now verifying certs"; T10 Plus FW 1.7.5 works only after replacing CA files over UART; T80: `SSLV3_ALERT_BAD_CERTIFICATE`, U-Boot `Cmd interface: disabled`. edenhaus (2025-09-12): N20/N20 Pro request `ca-certificates` only after connecting to MQTT; T80 FW 1.42.2 queries `ca.robotww.ecouser.net` at boot. |
| PR #109 → #115 ca-certificates endpoint | https://github.com/MVladislav/bumper/pull/109 | Robot fetches `https://ca.robotww.ecouser.net/ca-certificates.tar.gz` at boot and overwrites `/data/ca-certificates/ca-certificates.crt`. Implemented in MVladislav `bumper/web/single_paths.py:35` + `bumper/web/server.py:82` (VERIFIED-GIT). |
| Issue #84 → Discussion #97 X9 | https://github.com/MVladislav/bumper/issues/84 | `SSLV3_ALERT_CERTIFICATE_UNKNOWN :: possible cert pinning`. HA self-hosted settings: REST `http://ecouser.net:8007`, MQTT `mqtts://mq.ecouser.net:8883`. |
| Discussion #267 T90 Pro Omni FW 1.97.0 | https://github.com/MVladislav/bumper/discussions/267 | Uses only `*.robotww.ecouser.net` names; rejects self-signed after ServerHello; connects on 443. |
| Discussion #98 Ozmo T8 AIVI | https://github.com/MVladislav/bumper/discussions/98 | Question only, 0 replies. |

`docs/internals/certificate-unpinning-bot.md` (MVladislav clone, lines 10–12): "These instructions were tested only on a `T10 PLUS`."

### 3.9 Deebot-4-Home-Assistant (archived 2024-04-03) and HA community — VERIFIED-WEB

Search "bumper" → 9 issues. Relevant:

#### #412 — "T9 No supported devices found on setup (Bumper)" (Telecline, 2023-08-28; closed "not planned")
URL: https://github.com/DeebotUniverse/Deebot-4-Home-Assistant/issues/412
- **A T9 connected to Bumper and appeared in the Bumper interface**, but HA setup found no devices.
- deebot-client log: login OK → `portal-eu.ecouser.net/api/users/user.do` `loginByItToken` OK → `portal-eu.ecouser.net/api/appsvr/app.do` `GetGlobalDeviceList` → `{'code': 0, 'devices': [], 'ret': 'ok', 'todo': 'result'}`.
- edenhaus: empty `devices` means the fault is on the Bumper side. No fix recorded. Bumper fork/version not stated.
- Sucks could log in but the robot did not respond (expected: Sucks speaks XML/XMPP).
- INFERRED cause — see §6.3.

#### #519 — "Timeout when setting up bumper" (ulliohura, 2024-02-02; closed stale)
URL: https://github.com/DeebotUniverse/Deebot-4-Home-Assistant/issues/519
- **Deebot T9**, `bmartin5692/bumper` + nginx compose. Misconfigured (`BUMPER_LISTEN` set to the robot's IP). edenhaus: all DNS names must point to Bumper; integration also connects by MQTT to `mq-{continent}` on port "433" (443); HA 2024.2 core integration lets you override the URL → point at Bumper port 8883. Unresolved.

#### #306 — "Bumper setup fails" (closed) — https://github.com/DeebotUniverse/Deebot-4-Home-Assistant/issues/306
- Error 1301 "authorization code expired" was really HA's container not resolving Ecovacs names to Bumper. Must select the "Bumper" instance type.

Not read: #91 "T8 Max Support" (22 comments), #268 "Map not working on newer bots", #512 (migration to HA core).

HA community thread https://community.home-assistant.io/t/ecovacs-deebot-bumper-and-ha/444073 — no T8/T9 content. One useful note (ilovetaxitasse, 2025-03): robot polled `iot-auth-global.aliyuncs.com` about every 2 s, undocumented; they blocked it.

Web search for "bumper" + T9/T9+/`lhbd50`/`ucn2xe` returned nothing beyond the above (two queries; not exhaustive).

Other projects named in upstream #143 (not investigated): https://github.com/kushagharahi/ecovacs-privacy-control , https://github.com/m8schmit/ecovacs-stack . `DeebotUniverse/bumper` exists as a fork of MVladislav/bumper (GPLv3, 717 commits).

---

## 4. Synthesis for a T9+

### 4.1 The dominant failure is a port problem, not a protocol problem

Signature, seen in at least six threads (upstream #132, #137, #141; MVladislav #89, #158, #190):

```
aiohttp.http_exceptions.BadStatusLine / BadHttpMethod: 400, message: Invalid method encountered
  b'\x10\\...'
```

`0x10` is the MQTT CONNECT fixed header: the robot completed TLS on **443** and spoke MQTT to the HTTPS server. (INFERRED from the byte; MVladislav confirms the reading in #89/#190.)

Because robots commonly send **no SNI** (nginx comment in all three repos' `example/docker-compose/nginx/nginx.conf:17` "mapping default to MQTT as the bots are connecting directly to the ip without SNI"; MVladislav #89 log sample; #290), a demultiplexer must send *no-SNI* TLS on 443 to MQTT. Options people used:

1. nginx `stream` + `ssl_preread` (ships in tunlezah: `/home/user/bumper/example/docker-compose/nginx/nginx.conf`, byte-identical to upstream).
2. iptables `PREROUTING … --dport 443 -j REDIRECT --to-port 8883` scoped to the robot's source IP (upstream #103, PR #154; edenhaus `proxy` branch comment, commit `a3e9463`).
3. Per-VLAN port-forward (MVladislav #190).
4. `-p 443:8883` / `mqtt_listen_port = 443` — robot-only; kills the app's HTTPS (upstream #103, #142).

A native fix — peek at the first decrypted bytes on 443 and dispatch MQTT vs HTTP inside Bumper — does not exist in upstream, edenhaus, or (per #190/#142) MVladislav. INFERRED: this would be the highest-value change for T9+ usability, since tunlezah's default non-compose install reproduces the failure.

### 4.2 Certificate posture by generation

| Generation | Evidence | Self-signed Bumper CA works unmodified? |
|---|---|---|
| OZMO 920/950, T8/T8 AIVI, N8/N8+, U2 Pro | upstream README, #49, #108, #128, PR #154, #159; MVladislav #205 | Yes (INFERRED: no robot-side step in any report). RSA key required for at least 920/U2. |
| **T9 (FW 2.5.5), T9 AIVI** | MVladislav #190, #277 | Yes (INFERRED, same reasoning). **T9+ itself: no data.** |
| N20/N20 Plus/N30 Plus | MVladislav #156, #290 | Yes with RSA |
| T10 Plus FW 1.7.5, X9, T80, T90, NEO 2.0, X5, N10 (updated) | MVladislav #90, #84, #267; upstream #160 | **No** — robot validates; needs CA replacement over UART or is locked |

Risk note (INFERRED): Ecovacs tightened validation by firmware update on other models (N10 "went online, got a firmware update, and has not connected since" — MVladislav #156). A T9+ that is allowed to update could change behaviour. Keep the robot off the internet once it works.

### 4.3 What the T9+ will need from Bumper's HTTP side

- For Home Assistant / deebot-client control (the path every success report used): login endpoints, `api/users/user.do` (`loginByItToken`), `api/appsvr/app.do` (`GetGlobalDeviceList`), then `api/iot/devmanager.do` for commands — all present in tunlezah.
- `GetGlobalDeviceList` only returns robots whose class is in the product list (§6.3).
- Official app: effectively broken on current versions on every fork without an unpinned/old APK.

### 4.4 Gaps nobody has filled (UNVERIFIED for T9+)

- Exact hostnames a T9+ resolves on boot, and whether it sends SNI.
- TLS version / cipher list in its ClientHello.
- MQTT client-id / username format (expected `did@lhbd50/resource`, by analogy with `bumper/mqttserver.py:389-400`).
- Whether it issues any HTTPS call before MQTT.
- Firmware versions in the field for T9+.

---

## 5. Section C — edenhaus/bumper `dev` vs upstream `master`

### 5.1 Shape — VERIFIED-GIT

- `git merge-base origin/dev df36bdd` = `df36bdd`: dev is upstream master + 140 commits (2021-06-11 → 2025-09-09). 143 files, +14134/−10961. edenhaus `master` = upstream `master`.
- Final functional commit: `3fe3b00` (2024-11-27, "Update product map (#87)"). `6e9f3de` only adds the ARCHIVED banner.
- README compatibility table **unchanged** from upstream (still 900/901, 600, 950, 601, 930, M81).
- No release tags.

### 5.2 Functional changes, with commits and T9+ relevance

| Area | Change | Commit(s) | Where | Matters for T9+? |
|---|---|---|---|---|
| MQTT broker | hbmqtt → **amqtt** (pinned to git main "11.0.0") | `c999be7` 2022-01-30; `a3caf8e` 2022-04-08 | `requirements.txt`, `bumper/mqtt/server.py` | Already done differently in tunlezah. No. |
| MQTT helperbot | amqtt client replaced by **gmqtt** ("amqtt.client is not working correctly"); response wait via `asyncio.Event` + `TTLCache` instead of polling a list | `6a58d8f` 2022-03-07; `aaf3409` 2021-09-20 | `bumper/mqtt/helper_bot.py:42-164` | Design reference. |
| Helperbot timeout | **10 s → 60 s** "as my robot takes sometime 50 seconds for a response" (his 950) | `106fbdc` 2021-06-11 | `helper_bot.py:45` | **Yes.** tunlezah is still 10 s (`bumper/mqttserver.py:91`). Map/large JSON commands on 950-family may exceed 10 s. |
| Helperbot subscription | reduced to the single topic `iot/p2p/+/+/+/+/helperbot/bumper/helperbot/+/+/+` | `d0a53d5` 2021-06-17 | `helper_bot.py:91-93` | Minor. |
| Plain MQTT listener | adds `tcp-insecure` on **1883** | `b778eed` 2024-01-28 | `bumper/mqtt/server.py:65-67` | Useful behind a TLS-terminating proxy and for debugging with `mosquitto_sub`. tunlezah explicitly has none (`bumper/mqttserver.py:255-259`). Optional. |
| Bot detection on MQTT auth | bot = `"ecouser" not in client_id.split("@")[1]`; helperbot matched by exact id | `d0a53d5` | `server.py:153-189` | Equivalent to tunlezah `mqttserver.py:389-400`. |
| Bot upsert | `bot_add` now **upserts every connect** (class/resource refreshed) and rejects empty class, `@` in SN, or `tmp` in SN. Upstream's guard `not devclass == "" or "@" not in sn or "tmp" not in sn` is an `or` chain that is true for almost any input, and it only inserts when the DID is new | `547e6d5` 2024-04-13 | `bumper/db.py:339-355` | **Yes** — see §6.3. tunlezah has the old logic (`bumper/db.py:342-358`). |
| Nickname | keep existing nick on upsert | `93eb960` 2024-11-27 | `db.py:341-342`, `models.py:13-23` | Minor. |
| Online status | device list ORs DB flag with live broker sessions ("mqtt_connection is not always set correctly") | `91ebc28`, `1e58f8b` 2022-02-11 | `web/plugins/api/appsvr.py:133-141` | **Yes** — a stale `mqtt_connection=False` makes the app/HA show the robot offline (cf. upstream #72). |
| Command gating | `iot/devmanager.do` no longer requires `mqtt_connection`; `dim/devmanager.do` still does | refactor `be21b8b` | `api/iot.py:31`, `api/dim.py:33` | Minor. |
| Product map | moved out of `models.py` into **`productIotMap.json`**; 85 → **206** entries; adds `smartType`, `status` fields | `f09cacd`, `796e0fa` 2022-05-17; `3fe3b00` 2024-11-27 | `bumper/web/plugins/api/pim/productIotMap.json` | **Yes** — adds T9 variants missing from tunlezah (§5.4). |
| Other pim data as files | `configNetAllResponse.json`, `configGroupsResponse.json`, `productConfigBatch.json`, `common_area.json` | `9b85d45` 2022-05-17 | `web/plugins/api/pim/`, `v1/private/` | App pairing UI only. |
| New endpoints | 6 routes (§5.5) | `35834b4` 2022-08-15 | `api/appsvr.py`, `api/homed.py`, `v2/private/*` | App v2.2+ only. Not needed for robot or HA. |
| Proxy mode | re-implemented on dev: env `BUMPER_PROXY_MQTT`, `BUMPER_PROXY_WEB` | `6fb5e99`, `d07ba47`, `e7f5d08`, `8abf7e0` 2022-08-20 | `bumper/__init__.py:59-60`, `bumper/mqtt/proxy.py`, `bumper/web/server.py:98-103,315-379`, `bumper/dns.py` | **Yes — the tool for learning what a T9+ needs** (§7). |
| Debug `/log` | `POST /log` records query, headers, body (debug only) | `d759fc6` 2022-10-01 | `web/server.py:112-117,381-399` | Diagnostic. |
| Request logging | middleware logs every request/response incl. headers | `308a590`, `36d7c46`, `496c75b`, `3730954` | `web/middlewares.py` | Diagnostic. |
| HTTPS port env | `WEB_SERVER_HTTPS_PORT` | `23d79e8` 2022-03-06 | `__init__.py:73` | tunlezah has `BUMPER_PORT_*` already. |
| Web refactor | `confserver.py` + flat plugins → `bumper/web/server.py` + package-path plugin system | `4dce3c2` … `be21b8b`, `2f893f1` 2022-03-06 | `bumper/web/plugins/__init__.py` | Structure only. |
| Typing / tooling | type hints, mypy, pylint, black, pre-commit, GH Actions, CodeQL; Python 3.7 → 3.9 → 3.10 | `8503788`, `8afc17e`, `b3fbf79`, `1d0b0e3`, `4102210`, `bf2514c` | repo-wide | No. |
| Certs | **Go `create_certs` tool and `Bumper_SAN.txt` deleted**; docs keep only manual OpenSSL (RSA-4096, 10 SANs) | `bbb2700` 2021-06-17 | `docs/Create_Certs.md` | SAN list identical to tunlezah's `create_certs/Bumper_SAN.txt`. No `robotww` names (irrelevant to T9 unless a capture shows otherwise). |
| DNS docs | formatting only; same hostname table as upstream | — | `docs/DNS_Setup.md` | No new information. |
| Docker | `python:3.10-alpine`, buildx multi-arch, GHCR; armv7 dropped | `0321580`, `67797c0`, `e1478df` | `Dockerfile` | No. |
| nginx example | **unchanged** from upstream | — | `example/docker-compose/nginx/nginx.conf` | Same as tunlezah. |
| `lookup.do` | unchanged; still announces EcoUpdate at `47.88.66.164:8005` | — | `web/server.py:279-287` | XMPP-era; tunlezah same (`confserver.py:470-471`). |

### 5.3 Side branches — VERIFIED-GIT

| Branch | Tip | Content |
|---|---|---|
| `master` | `df36bdd` | = upstream master |
| `old` | `ec3cb41` 2021-09-20 | ancestor of dev |
| `proxy` | `9469ea7` 2021-07-12 | upstream `wip-proxyRequests` merged with master + edenhaus fixes: `7cbac37` forward non-p2p topics; **`e7d1819` connect to real broker on 443 instead of 8883**; **`2f61eef` per-request-id map of original sender ("Ecovacs uses different helperbots")**; `a3e9463` new `mq-ww.ecouser.net` IP `47.254.143.26` and the iptables hint; **`4e6bf4b` `mqtt_listen_port = 443`, `conf1_listen_port = 8443`**. This is upstream PR #121. Superseded by dev's proxy mode. |
| `s6` | `638c025` 2022-10-23 | one commit over dev: s6-overlay runs **nginx inside the Bumper image** (`root/etc/nginx.conf`) so 443 demux needs no second container. Unmerged (PR #63 open). |
| `nickname` | `e1478df` 2024-10-26 | ancestor of dev |
| `wip-proxyRequests` | `fe8e4b0` | mirror of upstream |

### 5.4 T9-family entries in `bumper/web/plugins/api/pim/productIotMap.json` — verbatim (VERIFIED-GIT, edenhaus `dev` @ `6e9f3de`)

File history: `f09cacd` (created 2022-05-17), `796e0fa` (2022-05-17), `3fe3b00` (2024-11-27). 206 entries total.

**`lhbd50` — DEEBOT T9+ (lines 2775–2794)**
```json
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
```

**`ucn2xe` — DEEBOT T9 (lines 3699–3718)**
```json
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
```

**`um2ywg` — DEEBOT T9+ (second variant; lines 3762–3781)**
```json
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
```

**`ipohi5` — DEEBOT T9 (second variant; lines 2460–2479)**
```json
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
```

**`659yh8` — DEEBOT T9 AIVI (lines 1074–1093)**
```json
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
  },
```

**`626v6g` — DEEBOT TEO+ (T9+ Costco SKU; lines 1011–1030)**
```json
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
```

Family siblings sharing protocol generation (same file): OZMO 950 `yna5xi` (`DX_9G`), OZMO 920 `vi829v` (`DX_5G`), T8 `b742vd`/`h18jkh`/`wgxm70`/`0bdtzz`/`55aiho`/`fqxoiu` (`DT_8G`), T8 AIVI `x5d34r`/`w16crm`/`5089oy`/`34vhpm`/`tpnwyu` (`DX_AIG`), N8 family (`N8_PLUS`, `T5_SE_G_DTOF`, `DT_8SE_G`).

### 5.5 What tunlezah already has vs lacks — VERIFIED-GIT

| classid | Model | upstream / tunlezah `bumper/models.py` | edenhaus |
|---|---|---|---|
| `lhbd50` | T9+ | **present** — tunlezah `bumper/models.py:1472` (upstream `:1471`) | present |
| `ucn2xe` | T9 | **present** — tunlezah `:1491` (upstream `:1490`) | present |
| `um2ywg` | T9+ (`T9_PLUS_ECO_INT`) | **absent** | present |
| `ipohi5` | T9 (`T9_ECO_INT`) | **absent** | present |
| `659yh8` | T9 AIVI | **absent** | present |
| `626v6g` | TEO+ (`T9_PLUS_COSTCO`) | **absent** | present |

tunlezah's `lhbd50` entry (models.py:1471-1489) has the same `_id`, `materialNo`, `name`, `icon`, `model`, `UILogicId`, `ota`, `supportType`, `iconUrl` as edenhaus; it lacks only `smartType` and `status`.

**So the T9+ class `lhbd50` is already registered in tunlezah.** If the user's unit reports `lhbd50`, the product list is not a blocker. If it reports `um2ywg` (the "ECO" hardware revision carries the same marketing name), it would be silently dropped from the device list.

### 5.6 Route diff: edenhaus `dev` vs tunlezah — VERIFIED-GIT

Method: regex extraction of `web.route("*", "<path>")` from `bumper/web/plugins/**` (edenhaus; prefix from package path) and `bumper/plugins/*.py` (tunlezah; prefix from `sub_api`), `agentC/routes.py`.

- edenhaus: 53 plugin routes. tunlezah: 47. **tunlezah's route list is identical to upstream master's.**
- tunlezah has **no** route that edenhaus lacks.
- Routes edenhaus has that tunlezah lacks:

| Route | File | Handler behaviour |
|---|---|---|
| `* /api/appsvr/app/config` | `api/appsvr.py:35,209-346` | static `codepush_config` blob |
| `* /api/appsvr/improve/accept` | `api/appsvr.py:40,201-202` | `{"code": 0}` |
| `* /api/appsvr/notice/home` | `api/appsvr.py:45,205-206` | empty notice list |
| `* /api/homed/home/list` | `api/homed.py:21-52` | one fake home "My Home" (`homeId` `781a0733923f2240cf304757`) |
| `* /v2/private/{country}/{language}/{devid}/{apptype}/{appversion}/{devtype}/{aid}/common/getBottomNavigateInfoList` | `v2/private/common.py:20-68` | static nav tabs |
| `* /v2/private/…/message/hasMoreUnReadMsg` | `v2/private/message.py:20-29` | no unread |
| `POST /log` (debug only) | `web/server.py:115` | request logger |
| `* /{path:.*}` (only when `BUMPER_PROXY_WEB`) | `web/server.py:101` | forward-to-cloud proxy |

Also: `appsvr/app.do` gained a `GetCodepush` todo (`api/appsvr.py:92-100`).

All six plugin routes serve the **phone app** (v2.2-era UI). None is called by a robot or by deebot-client. INFERRED: none is required to get a T9+ connected and controllable from Home Assistant.

Non-route listener difference: edenhaus exposes plain MQTT on 1883.

### 5.7 Which edenhaus changes matter for a T9+ (ranked) — INFERRED

1. **Proxy mode** (`BUMPER_PROXY_MQTT` / `BUMPER_PROXY_WEB`) — to capture what a T9+ actually does.
2. **`bot_add` upsert semantics** (`547e6d5`) and **live-session online status** (`91ebc28`) — fix classes of "robot connected but invisible/offline".
3. **Helperbot timeout 60 s** (`106fbdc`).
4. **Extra T9 class ids** from `productIotMap.json`.
5. `s6` branch idea (demux 443 inside the image) / plain-1883 listener — deployment conveniences.
6. Everything else (typing, plugin layout, six app routes) — not needed.

---

## 6. Code-level observations relevant to T9+ in tunlezah (cross-checked while diffing)

### 6.1 MQTT client-id parsing — VERIFIED-GIT
`/home/user/bumper/bumper/mqttserver.py:389-400`: a client whose id contains `@` and whose realm contains neither `ecouser` nor `bumper` is registered as a bot with `did = id.split("@")[0]`, `class = realm.split("/")[0]`, `resource = realm.split("/")[1]`, `company = "eco-ng"`, `name = MQTT username`. A T9+ presenting `<did>@lhbd50/<resource>` is handled with no code change.

### 6.2 Commands — VERIFIED-GIT
`bumper/plugins/bumper_confserver_portal_iot.py:28-45` passes any JSON body with `toId` to the helperbot, which publishes on `iot/p2p/{cmdName}/helperbot/bumper/helperbot/{toId}/{toType}/{toRes}/q/{id}/{payloadType}` (`mqttserver.py:180`). The path is payload-agnostic, so JSON (`payloadType: "j"`) commands for the 950 family pass through unchanged. Timeout 10 s (`mqttserver.py:91`).

### 6.3 Why a connected T9 can be missing from the device list — INFERRED from VERIFIED-GIT code
`bumper/plugins/bumper_confserver_portal_appsvr.py:39-48` + `bumper/db.py:374-398`: `GetGlobalDeviceList` returns a bot only if `bot["class"] != ""` **and** its class matches an entry in `EcoVacsHomeProducts`; otherwise `bot_toEcoVacsHome_JSON` returns `None` and the bot is skipped without a log line. Two ways to hit this, matching Deebot-4-HA #412:

- the robot's class is not in the 85-entry list (e.g. T9 `ipohi5`, T9+ `um2ywg`, or any image built before `df36bdd`, which had neither T9 id);
- the stored class is stale or empty: `bot_add` (`db.py:350-358`) writes the row **only the first time a DID is seen**, so a row created with a wrong/empty class (e.g. by an earlier malformed connect) is never corrected on later connects. edenhaus changed this to upsert on every connect in `547e6d5`.

A related but different failure, upstream #124: `bot_set_nick` (`db.py:409-412`, called from `SetDeviceNick`/`AddOneDevice` in `bumper_confserver_portal_users.py:98-103`) uses TinyDB `upsert`; for an unknown DID that **inserts a row containing only `{"nick": …}`** (no `did`, no `class`). `GetGlobalDeviceList` then raises `KeyError: 'class'` at `bumper_confserver_portal_appsvr.py:45` for *every* caller — the exact traceback and row (`{'nick': 'SaugBernd'}`) reported in #124. That produces an error response, not an empty list, so it is not the #412 symptom, but it is a latent bug a T9+ user can trigger from the app.

Which cause applied in #412 is UNVERIFIED (reporter gave no fork/version); class-not-in-list fits the logged response best.

### 6.4 Service list — VERIFIED-GIT
`bumper_confserver_portal_appsvr.py:173-179` returns EU-named single-level hosts (`jmq-ngiot-eu.ecouser.net`, …) regardless of the caller's region. They resolve to Bumper under a wildcard DNS override, so this is harmless for a non-EU T9+ as long as `*.ecouser.net` is overridden.

---

## 7. Section D — Documented ways to sniff / proxy an unknown robot

### 7.1 Upstream & edenhaus & tunlezah `docs/Sniffing.md` (same content in all three) — VERIFIED-GIT

Kali Linux VM (bridged) + USB Wi-Fi dongle acting as an access point `bumper_mitm`:

- `Start_Sniff.sh`: enables IP forwarding; `iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport {80,443,8883} -j REDIRECT --to-port 8080` (upstream `docs/Sniffing.md:25-27`); starts `mitmweb -m transparent -w /root/mitmout_new.txt --tcp-hosts 192.168.1.\d+ --ssl-insecure --raw` with `SSLKEYLOGFILE=/root/sslmitmkeylog.txt` (line 34); `dnsmasq` (with `log-queries`, `log-dhcp`); `hostapd`.
- HTTP(S) API traffic is read in mitmproxy; **XMPP/MQTT is read in Wireshark using the SSL key-log file** (lines 80–81).
- `dnsmasq.conf` has commented `address=/…/192.168.1.1` lines for pointing names at Bumper.
- XMPPPeek section for XMPP-only robots (not relevant to T9+).
- The doc says it "won't go into the details of reviewing the logs/traffic".

Caveats for a T9+ (INFERRED): the script predates the 443-MQTT finding but already redirects 443; `--tcp-hosts` + `--raw` is what lets mitmproxy carry non-HTTP TLS (MQTT). It only works if the robot accepts mitmproxy's certificate — expected for this generation (§4.2) but unproven for T9+. `dnsmasq … log-queries` alone answers the hostname question with zero risk.

### 7.2 Method from issue threads — VERIFIED-WEB

- puddly (upstream #102): Android + Xposed **JustTrustMe** + SOCKS5 proxy app → `mitmproxy --mode socks5 --showhost --rawtcp --ssl-insecure` (app side).
- NHerby (PR #154): `tcpdump` on the Bumper host after DNS redirect — shows which port the robot dials.
- pmquanphucthinh (upstream #145): route *all* robot traffic through a capture host, power-cycle, read the DNS queries first.
- MVladislav (discussion #90): `DEBUG_BUMPER_LEVEL=DEBUG`, `DEBUG_BUMPER_VERBOSE=2`, and nginx `error_log stderr debug;` to see SNI per connection.
- tunlezah already logs `TLS MQTT connection from <ip>:<port>: <version> <cipher>` per connection (`bumper/mqttserver.py:348`, `docs/Docker.md` "TLS" section) — VERIFIED-GIT.

### 7.3 Proxy mode — undocumented in every repo — VERIFIED-GIT

`grep -rn -i proxy docs README.md` in edenhaus returns only mitmproxy/nginx lines: **proxy mode has no documentation**; it must be read from code.

edenhaus `dev` implementation:

- Switches: env `BUMPER_PROXY_MQTT=true`, `BUMPER_PROXY_WEB=true` (`bumper/__init__.py:59-60`; logged at 120–123).
- **MQTT** (`bumper/mqtt/server.py:176-187`, `bumper/mqtt/proxy.py`): on robot auth, resolve `mq-ww.ecouser.net` via public DNS 1.1.1.1 / 8.8.8.8 (`bumper/dns.py:5-14`, bypassing the local override), open `mqtts://{robot-username}:{robot-password}@<ip>:443` with `ssl.CERT_NONE` (`proxy.py:42,53-58,168`), mirror subscriptions (`server.py:258-277`), relay cloud→robot through the helperbot with sender rewritten to `proxyhelper` and a per-request-id map of the true sender (`proxy.py:65-96`), relay robot→cloud restoring it (`server.py:316-362`). Everything is logged by logger `mqtt_proxy` (`logs/mqtt_proxy.log`).
- **HTTP** (`bumper/web/server.py:98-103,315-379`): catch-all route; `/` and `/lookup.do` stay local; all else is replayed to the real host (public resolver, `verify_ssl=False`) and both bodies logged by `web_proxy`.
- Limits (VERIFIED-GIT): the real broker hostname is **hard-coded to `mq-ww.ecouser.net`** and port 443 — a robot homed on a `jmq-ngiot-*` broker would need that changed; requires working internet from the Bumper host; **uses the robot's real credentials against Ecovacs' cloud** (the robot stays cloud-registered and could receive OTA prompts); written against amqtt-at-2022 internals (`_NoCertVerifyClient` copies `MQTTClient._connect_coro`).
- tunlezah has **no** proxy mode (no `proxy` symbol in `bumper/__init__.py`/`mqttserver.py`/`confserver.py`).

### 7.4 Lowest-risk capture plan for a T9+ (INFERRED recommendation, in increasing invasiveness)

1. DNS log only: point the robot at a resolver with query logging; power-cycle; record every name it asks for.
2. `tcpdump` on the Bumper host with the names overridden: record destination ports and the ClientHello (SNI present? TLS version? cipher list — RSA-only?).
3. Run tunlezah Bumper with nginx (or an iptables 443→8883 redirect for the robot IP) and debug logging: look for `Bumper Authentication Success - Bot - SN … DID … Class lhbd50` and the TLS line.
4. Only if step 3 fails after TLS succeeds: port edenhaus proxy mode (or use the mitmproxy AP) to see the real cloud dialogue.

---

## 8. Section E — Licences — VERIFIED-GIT

| Repo | Licence file | Text |
|---|---|---|
| bmartin5692/bumper | `LICENSE.txt` | GNU General Public License **Version 3, 29 June 2007** (README badge "License GPLv3") |
| edenhaus/bumper | `LICENSE.txt` (unchanged from upstream) | GPL v3 (GitHub sidebar shows "GPL-3.0" — VERIFIED-WEB) |
| tunlezah/bumper | `/home/user/bumper/LICENSE.txt` | present (same lineage) |
| MVladislav/bumper, DeebotUniverse/bumper | — | GPLv3 per GitHub page (VERIFIED-WEB) |

Not checked: whether source files carry "or later" headers (no per-file headers were seen in the files I read), so treat as GPL-3.0 as stated by the licence file. Porting code from edenhaus or MVladislav into tunlezah is licence-compatible (same licence, same lineage); attribution/copyright notices should be preserved.

---

## 9. Could not determine

- Hostname(s), SNI behaviour, TLS version/ciphers, client-id format and firmware versions of an actual **T9+ (`lhbd50`)** — no capture exists in any source read.
- Whether any T9+ has ever run against any Bumper fork.
- Whether mjdyson's/pcdiks's working T8 AIVI setups (2021) used the nginx proxy.
- Root cause of Deebot-4-HA #412 (T9 present in Bumper, empty device list).
- Contents of upstream's Gitter room and of the pcap/log attachments.
- Upstream PRs #1–#85 (list pages 2–3) and the title-only issues listed in §3.1.
- Deebot-4-HA #91 "T8 Max Support" and #268 (not opened).
- Exact wording of long quotes: WebFetch paraphrases; only the short quoted fragments above were returned as literal.
