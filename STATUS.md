# SafeWord — STATUS

Status: infra
Last Updated: 2027-01-01
Last Recorded: wo-20270101-7092ea67 — SafeWord ready for the Edge store

<!-- work-orders:begin (generated from portfolio.orders by the record step; edits inside this block are overwritten) -->
## Work orders

_Generated 2027-01-01T01:35:33.243Z from the work-order store. Done means verified and recorded; the live view is GregLite._

**Project:** safeword (SafeWord, infra)

### Waiting on David

- `wo-20261223-4e3cc9be` **SafeWord native host 2b: extension background glue (connectNative, signed broker calls, status events)** (safeword) — kicked up: "duke-of-beans/safeword-private#65 clean-context review asks for changes: The PR adds content-script TOTP detection (src/content/totp-detect.ts) and shared otpa…"
- `wo-20261223-8d5f4c5d` **Approved devices can fetch passwords and codes; approval window opens on G7** (safeword) — kicked up: "deployed, not in use for 48h: no real use of organ:safeword-broker since it shipped. Is it used, or does it still need wiring?"
- `wo-20261223-b310449d` **SafeWord device key must survive Windows password trouble (machine key store)** (safeword) — kicked up: "deployed, not in use for 48h: no real use of organ:safeword-extension since it shipped. Is it used, or does it still need wiring?"
- `wo-20261223-d9ecae3a` **SafeWord family 3a: migration 014 safeword_events + decideEscalation ladder (pure, tested)** (safeword) — kicked up: "no PR to check; executor said: {"type":"step_start","timestamp":1798063624477,"sessionID":"ses_d5b0e86fbffeQrBirpicwBiDDL","part":{"id":"prt_2a4f191050011aZhwz…"
- `wo-20261223-e6392739` **SafeWord Android: app skeleton + core plumbing (no screens): keystore device key, broker client, offline cache, AutofillService, Credential Manager provider, TOTP** (safeword) — kicked up: "duke-of-beans/safeword-private#48 clean-context review asks for changes: Approval-notification plumbing is missing; the order explicitly requires it and the PR…"
- `wo-20261224-23b98efb` **SafeWord on G7: fast first open, and adding a website to a login** (safeword) — kicked up: "deployed, not in use for 48h: no real use of organ:safeword-extension, organ:safeword-broker since it shipped. Is it used, or does it still need wiring?"

### In flight

| Order | Project | State | Title | Updated |
|---|---|---|---|---|
| `wo-20261030-2fa3ed7e` | safeword | dispatched | SafeWord federation spec v0.1 + status corrections | 2026-12-14 |
| `wo-20261130-1cfa5464` | safeword | drafted | GitHub CLI login dead on G7 and in cloud sessions | 2026-11-30 |
| `wo-20261130-3ef199d7` | safeword | drafted | Rotate DataForSEO API password (pasted in chat 2026-11-29) | 2026-11-30 |
| `wo-20261130-6a8da0e5` | safeword | drafted | Rotate keys from .env backups pushed to rescue branches; review tracked .env.sentinel | 2026-11-30 |
| `wo-20261130-bda39cb7` | safeword | drafted | One of three Vercel tokens gets 403 on /v2/user | 2026-11-30 |
| `wo-20261130-f52bb2df` | safeword | drafted | Kaleido Neon URL: update stale homes after the 2026-11-30 rotation | 2026-11-30 |
| `wo-20261208-195747fa` | safeword | drafted | Deploy and live-smoke the SafeWord broker (Edge Function) | 2026-12-08 |
| `wo-20261210-1f9b975f` | safeword | drafted | Revoke fine-grained GitHub PAT seen in an April chat | 2026-12-10 |
| `wo-20261210-8ede5c71` | safeword | drafted | Make the rotation backlog run itself: playbooks for the 49 waiting keys | 2026-12-10 |
| `wo-20261212-39b1a6a9` | safeword | dispatched | Move every plaintext credential reader off credentials.value, then apply migration 009 | 2026-12-12 |
| `wo-20261213-1469bbbf` | safeword | drafted | Rotate meet-greg-database-url (read into a cloud session) | 2026-12-13 |
| `wo-20261221-b13c6cfb` | safeword | drafted | Package SafeWord for the T7 recovery suite (install + enroll, no secrets on the drive) | 2026-12-21 |
| `wo-20261222-69d8728d` | safeword | drafted | Prototype for a pitch: Reuse SafeWord's new managed-profile model for the kids' tablets | 2026-12-22 |
| `wo-20261223-282b3c87` | safeword | blocked | SafeWord side panel v2: Logins surface + login detail (built in chat) | 2026-12-23 |
| `wo-20261223-3841c480` | safeword | blocked | SafeWord side panel v2: Keys and agents surface + key detail (built in chat) | 2026-12-23 |
| `wo-20261223-5690aff6` | safeword | blocked | SafeWord extension: capture 2FA setup keys automatically + fill codes (plumbing, no UI) | 2026-12-23 |
| `wo-20261223-67e52d5e` | safeword | drafted | SafeWord family 3b: broker ops event.report, family.status, family.timeline, family.reenroll + Greg grants | 2026-12-23 |
| `wo-20261223-71f824b3` | safeword | blocked | SafeWord broker: device.pending + number-match approval (engine, tests) | 2026-12-23 |
| `wo-20261223-7aa7c46b` | safeword | blocked | SafeWord Windows native host for U2 unlock (device enrollment piece 2 of 2) | 2026-12-23 |
| `wo-20261223-7fef2d9a` | safeword | blocked | SafeWord 2FA part B: content-script detection of setup QR/keys and code fields + background glue | 2026-12-23 |
| `wo-20261230-4d16e760` | safeword | drafted | Greg did: Plant decoy keys in SafeWord that shout in your morning brief | 2026-12-30 |

### Receipts

None.

### Open kickbacks

None.

### Recently recorded (last 30 days)

- 2027-01-01 `wo-20270101-7092ea67` **SafeWord ready for the Edge store** (safeword) — [duke-of-beans/safeword-private#86](https://github.com/duke-of-beans/safeword-private/pull/86), [duke-of-beans/safeword-private#87](https://github.com/duke-of-beans/safeword-private/pull/87), [duke-of-beans/safeword-private#88](https://github.com/duke-of-beans/safeword-private/pull/88), [duke-of-beans/ops-context#671](https://github.com/duke-of-beans/ops-context/pull/671) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-31 `wo-20261231-117bed10` **Fill sign-ins with no click** (safeword) — [duke-of-beans/safeword-private#85](https://github.com/duke-of-beans/safeword-private/pull/85) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-30 `wo-20261230-ad0d5143` **SafeWord on phones: Dad's managed phone, and David's additions** (safeword) — [duke-of-beans/safeword-private#82](https://github.com/duke-of-beans/safeword-private/pull/82), [duke-of-beans/ops-context#646](https://github.com/duke-of-beans/ops-context/pull/646), [duke-of-beans/safeword-private#83](https://github.com/duke-of-beans/safeword-private/pull/83), [duke-of-beans/safeword-private#84](https://github.com/duke-of-beans/safeword-private/pull/84) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-30 `wo-20261230-8af44b24` **SafeWord: write down which keys Greg and Claude really use** (safeword) — [duke-of-beans/safeword-private#81](https://github.com/duke-of-beans/safeword-private/pull/81), [duke-of-beans/gregore-private#1778](https://github.com/duke-of-beans/gregore-private/pull/1778) · merged, checks green, deployed; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-30 `wo-20261230-325b1d96` **SafeWord: replace a key from the panel, place by place** (safeword) — [duke-of-beans/safeword-private#79](https://github.com/duke-of-beans/safeword-private/pull/79), [duke-of-beans/ops-context#645](https://github.com/duke-of-beans/ops-context/pull/645), [duke-of-beans/safeword-private#80](https://github.com/duke-of-beans/safeword-private/pull/80) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-30 `wo-20261230-4b834db3` **SafeWord cards and addresses: fill at checkout, save after paying, list in the panel** (safeword) — [duke-of-beans/safeword-private#78](https://github.com/duke-of-beans/safeword-private/pull/78), [duke-of-beans/ops-context#641](https://github.com/duke-of-beans/ops-context/pull/641) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-30 `wo-20261230-317cbad3` **SafeWord upkeep 1: changed passwords saved, 2FA setup held until accepted, recovery codes, password check** (safeword) — [duke-of-beans/safeword-private#77](https://github.com/duke-of-beans/safeword-private/pull/77) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-30 `wo-20261230-fcb55294` **Record the Dad's PC state in ops-context** (safeword) — [duke-of-beans/ops-context#638](https://github.com/duke-of-beans/ops-context/pull/638) · merged, checks green
- 2026-12-30 `wo-20261230-2b59db57` **Dad's PC can join SafeWord: his profile, David's phone approval, installer for a standard user, Edge import** (safeword) — [duke-of-beans/safeword-private#76](https://github.com/duke-of-beans/safeword-private/pull/76) · merged, checks green
- 2026-12-30 `wo-20261230-11011111` **Record that David lives with his dad** (safeword) — [duke-of-beans/ops-context#639](https://github.com/duke-of-beans/ops-context/pull/639) · merged, checks green
- 2026-12-24 `wo-20261224-57f4a6a0` **Side panel: counts that add up, business logins, every key reachable** (safeword) — [duke-of-beans/safeword-private#75](https://github.com/duke-of-beans/safeword-private/pull/75) · merged, checks green
- 2026-12-24 `wo-20261224-fa93b7e0` **Approving a device clears its own earlier requests** (safeword) — [duke-of-beans/safeword-private#74](https://github.com/duke-of-beans/safeword-private/pull/74) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-24 `wo-20261224-465a5281` **Record this evening's SafeWord decisions in ops-context** (safeword) — [duke-of-beans/ops-context#551](https://github.com/duke-of-beans/ops-context/pull/551) · merged, checks green
- 2026-12-24 `wo-20261224-b859c3cb` **Side panel: Logins and Keys in one slim switcher, edit a login, delete with 30 days to get it back** (safeword) — [duke-of-beans/safeword-private#73](https://github.com/duke-of-beans/safeword-private/pull/73) · merged, checks green
- 2026-12-24 `wo-20261224-87da5a2e` **Keys and agents on live data (server answers, panel wiring; not mounted)** (safeword) — [duke-of-beans/safeword-private#72](https://github.com/duke-of-beans/safeword-private/pull/72) · merged, checks green
- 2026-12-24 `wo-20261224-a4d99d16` **Phone: a device asking to join must always be visible** (safeword) — [duke-of-beans/safeword-private#70](https://github.com/duke-of-beans/safeword-private/pull/70) · merged, checks green
- 2026-12-24 `wo-20261223-d749e20b` **Extension runs on the live vault: popup, Logins panel, fill, codes, save after a good sign-in** (safeword) — [duke-of-beans/safeword-private#67](https://github.com/duke-of-beans/safeword-private/pull/67), [duke-of-beans/safeword-private#68](https://github.com/duke-of-beans/safeword-private/pull/68) · merged, checks green
- 2026-12-23 `wo-20261223-d112eb8d` **SafeWord first run: phone setup screen + SW-RECOVERY approval on the PC (built in chat)** (safeword) — [duke-of-beans/safeword-private#63](https://github.com/duke-of-beans/safeword-private/pull/63) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-23 `wo-20261223-24c372d6` **SafeWord broker: device keys through WebCrypto (hosted runtime refused every device); family events store wired in** (safeword) — [duke-of-beans/safeword-private#62](https://github.com/duke-of-beans/safeword-private/pull/62) · merged, checks green
- 2026-12-23 `wo-20261223-8ec9ab29` **SafeWord app icon: Android adaptive and themed icon; extension icons match the brand mark** (safeword) — [duke-of-beans/safeword-private#60](https://github.com/duke-of-beans/safeword-private/pull/60) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-23 `wo-20261223-3d8ace81` **SafeWord 2FA part A: broker ops login.set_totp + login.totp_code (engine, tests)** (safeword) — [duke-of-beans/safeword-private#55](https://github.com/duke-of-beans/safeword-private/pull/55), [duke-of-beans/safeword-private#58](https://github.com/duke-of-beans/safeword-private/pull/58) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-23 `wo-20261223-6213ad85` **SafeWord Android home screen (built in chat)** (safeword) — [duke-of-beans/safeword-private#56](https://github.com/duke-of-beans/safeword-private/pull/56) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-23 `wo-20261223-eede1c79` **SafeWord native host 2a: Windows host process, CNG device key, request signing, installer (no extension changes)** (safeword) — [duke-of-beans/safeword-private#53](https://github.com/duke-of-beans/safeword-private/pull/53) · safeword-private#53 merged, checks green
- 2026-12-23 `wo-20261223-34c57910` **SafeWord side panel v2: Family surface (built in chat)** (safeword) — [duke-of-beans/safeword-private#51](https://github.com/duke-of-beans/safeword-private/pull/51), [duke-of-beans/safeword-private#52](https://github.com/duke-of-beans/safeword-private/pull/52) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-23 `wo-20261223-2492d859` **SafeWord toolbar popup v2 view (built in chat; wiring follows the native host)** (safeword) — [duke-of-beans/safeword-private#44](https://github.com/duke-of-beans/safeword-private/pull/44) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-23 `wo-20261223-b6079f85` **knowledge: per-screen GTIA + design audit rule; re-enroll policy a; Android design locked (2026-12-23)** (safeword) — [duke-of-beans/ops-context#545](https://github.com/duke-of-beans/ops-context/pull/545) · merged, checks green
- 2026-12-23 `wo-20261223-a47f9d39` **docs: ANDROID_UX v0.1 (Phase 2 design, locked 2026-12-23)** (safeword) — [duke-of-beans/safeword-private#43](https://github.com/duke-of-beans/safeword-private/pull/43) · merged, checks green
- 2026-12-23 `wo-20261221-d82903e5` **SafeWord device enrollment + Windows native host for never-asks unlock (U2) and first-run approval** (safeword) — [duke-of-beans/safeword-private#42](https://github.com/duke-of-beans/safeword-private/pull/42) · merged, checks green
- 2026-12-23 `wo-20261223-f1ab564e` **knowledge + roadmap: SafeWord replaces 1Password entirely, phone first (2026-12-23)** (safeword) — [duke-of-beans/ops-context#544](https://github.com/duke-of-beans/ops-context/pull/544), [duke-of-beans/safeword-private#41](https://github.com/duke-of-beans/safeword-private/pull/41) · merged, checks green
- 2026-12-21 `wo-20261221-f3ff29f9` **docs: HUMAN_LOGINS_UX v0.3 + GTIA for the extension (design session 2026-12-21)** (safeword) — [duke-of-beans/safeword-private#38](https://github.com/duke-of-beans/safeword-private/pull/38), [duke-of-beans/safeword-private#39](https://github.com/duke-of-beans/safeword-private/pull/39) · merged, checks green
- 2026-12-21 `wo-20261221-d524b4a1` **SafeWord save self-verify: login versions, signin_result, undo, attention feed (family plumbing 2 of 3)** (safeword) — [duke-of-beans/safeword-private#40](https://github.com/duke-of-beans/safeword-private/pull/40) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-21 `wo-20261221-c91becf6` **SafeWord settings model + Dad's managed profile (family plumbing 1 of 3)** (safeword) — [duke-of-beans/safeword-private#37](https://github.com/duke-of-beans/safeword-private/pull/37) · merged, checks green
- 2026-12-14 `wo-20261212-44ce116e` **SafeWord logins vault: schema for human logins + encrypted import of the 839 1Password logins** (safeword) — [duke-of-beans/safeword-private#32](https://github.com/duke-of-beans/safeword-private/pull/32), [duke-of-beans/safeword-private#36](https://github.com/duke-of-beans/safeword-private/pull/36) · merged, checks green; not watched: the order named no monitors (G8), so real use was not checked
- 2026-12-12 `wo-20261212-7d332637` **knowledge: SafeWord replaces 1Password for David and Dad; design decisions 2026-12-11** (safeword) — [duke-of-beans/ops-context#431](https://github.com/duke-of-beans/ops-context/pull/431) · merged, checks green
- 2026-12-12 `wo-20261208-d2561110` **Encrypt SafeWord values at rest (P6b), before human logins move in** (safeword) — [duke-of-beans/safeword-private#31](https://github.com/duke-of-beans/safeword-private/pull/31), [duke-of-beans/safeword-private#34](https://github.com/duke-of-beans/safeword-private/pull/34) · merged, checks green
- 2026-12-12 `wo-20261208-d3ba4d50` **Record David's pre-authorization: Greg + SafeWord run credentials automatically** (safeword) — [duke-of-beans/ops-context#405](https://github.com/duke-of-beans/ops-context/pull/405) · merged, checks green

<!-- work-orders:recorded wo-20261208-d2561110 wo-20261208-d3ba4d50 wo-20261212-44ce116e wo-20261212-7d332637 wo-20261221-c91becf6 wo-20261221-d524b4a1 wo-20261221-d82903e5 wo-20261221-f3ff29f9 wo-20261223-2492d859 wo-20261223-24c372d6 wo-20261223-34c57910 wo-20261223-3d8ace81 wo-20261223-6213ad85 wo-20261223-8ec9ab29 wo-20261223-a47f9d39 wo-20261223-b6079f85 wo-20261223-d112eb8d wo-20261223-d749e20b wo-20261223-eede1c79 wo-20261223-f1ab564e wo-20261224-465a5281 wo-20261224-57f4a6a0 wo-20261224-87da5a2e wo-20261224-a4d99d16 wo-20261224-b859c3cb wo-20261224-fa93b7e0 wo-20261230-11011111 wo-20261230-2b59db57 wo-20261230-317cbad3 wo-20261230-325b1d96 wo-20261230-4b834db3 wo-20261230-8af44b24 wo-20261230-ad0d5143 wo-20261230-fcb55294 wo-20261231-117bed10 wo-20270101-7092ea67 -->
<!-- work-orders:end -->
