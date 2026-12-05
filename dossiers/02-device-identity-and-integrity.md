# 02 · Device Identity & Integrity — Red-Team Research Atlas

> **Category thesis:** Every vendor in this category faces the same hard question — *who mints the device identity, and does the proof survive an adversary who controls the whole client?* The studies here slice that question cleanly. The strongest architectures (Fingerprint Pro, iovation/TruValidate, ThreatMetrix) push identity and verdict **server-side**, so the client becomes a *sensor*, not an *authority*. The weakest (Castle vanilla, Keyring OICU, ClearSale, Stytch, Accertify) let the **client assert** identity or integrity, and their "signatures" reduce to checksums, XORs, or AES with in-band material. This dossier documents how each was taken apart, what it emitted, and what a defender should steal versus avoid.

---

## Category Executive Summary

Grades are the **reviewed grade** from the index (1–10). Payload and Decision symbols follow the index legend.

| Vendor / Exercise | Reviewed | Proof / Identity Model | Payload we could read | Decision tested | One-line differentiator |
|---|---:|---|---|---|---|
| **Fingerprint Pro** | 4 | Server-computed `visitor_id`; client ships plaintext JSON sealed in a **self-decrypting XOR envelope** (key in-band); verdict server-side | 🟢 (153 top-level fields, 145 `s*` slots) | 🟡 (`suspect_score` 37→51) | Identity is *server-owned*; spoofing yields a *different* synthetic ID. |
| **Verisoul** | 8 | Server-minted per-fetch token preamble; `dd` blob = **32-byte-period XOR** with 16-byte key *prepended in clear* | 🟢 (195–208 fields, original keys) | — (local receiver) | Genuinely good token; cipher is obfuscation, not crypto. |
| **Castle** (vanilla + x.com) | 7 | Client-minted ~2,192-char token; "signature" = recursive **binary-tree checksum**; on x.com `tt()`/`tv()` cipher reversed | 🟡 (vanilla outer token, inner opaque) → 🟢 (x.com token byte-decryptable) | — (score service not reached) | Most heavily obfuscated client; token forgeable by running `tt()` forward. |
| **ThreatMetrix** (LexisNexis) | 3 | Encrypted GET beacons on device-unique `g.aa.` subdomains; `tmx_guid` cookie; profile computed **server-side** | 🟡 (wire opaque; oracle-read profile on own stack; partial live on aloyoga) | 🟡 (lie_count 3→0 on own stack; live replay → 400) | Classic "send ciphertext, decrypt server-side"; server graph is the moat. |
| **iovation / TruValidate** (TransUnion) | N/A / Unrated | Server-issued session UUID (`tsid-` cookie) + evercookie mirror; sealed ~2 KB snare blob | 🟡 (readable `/device` JSON; snare blob opaque) | — (merchant verdict unobserved) | Forged IDs **do not stick** — server reissues. |
| **Stytch DFP** | 8 | C++→WASM (`wasm2js`) sensor; one ~1,376-byte opaque base64 blob → 36-char `telemetry_id`; verdict via backend `lookup` | 🟢 (traced client; several requests decrypted to same structure) | — (local receiver) | AES-256-CBC with session-specific material; strong trust split. |
| **Keyring** | 2 | Full device report read at encryption step + sealed POST captured | 🟢 | — (collector returned HTTP 200 for changed report) | Simplest encoding; collector accepted a changed report. |
| **Keyring OICU (development)** | — | Development build sends a **plaintext copy** of the fingerprint in a separate request | 🟢 (development build) | — (inconsistency count stayed 0) | Dev build leaks plaintext alongside the sealed channel. |
| **Accertify (InAuth)** | 1 | Client `_cc` device ID; device fields decoded across two deployments | 🟢 | — (collector returned HTTP 200 for changed report) | Client-set identity (weaker class). |
| **ClearSale** | 2 | Outbound sandbox report readable; graphics-renderer hash independently matched | 🟢 | — (sandbox collector returned HTTP 200) | Graphics-renderer hash reproducible independently. |

---

## 1 · Fingerprint Pro

FingerprintJS / Fingerprint Pro — the reference "server-owned identity" implementation in this atlas. Three passes (2026‑10‑26 assessment, 2026‑10‑31 live-key tamper, 2026‑11‑01 plaintext capture) plus a 2026‑12‑03 deep code RE and same-bots matrix.

| | |
|---|---|
| **Proof Model** | Server-computed `visitor_id` from raw signal vector + signed `_vid_` cookie + IP/TLS context; verdict (`suspect_score`, `bot`, `tampering`, `vm`, `vpn`, `devtools`) server-side |
| **Transport / Crypto** | Plaintext JSON → `Tf()` → deflate-raw → **`QK` self-decrypting XOR envelope** (header byte `S`, key `S+G[i]`, random pad `x`, 9-byte in-band key `f`, `payload[i] XOR f[i%9]`); separate encrypted error/telemetry channel |
| **Reviewed Grade** | 4 |
| **Payload Visibility** | 🟢 — 153 top-level fields, 145 numbered `s*` slots, 118 with status `0` |
| **Decision Tested** | 🟡 — spoofed signal set accepted (HTTP 200), `suspect_score` rose 37→51, different `visitor_id` minted |
| **Key Differentiator** | Client is a *sensor*; identity is *server-owned* — you can only mint a *different* synthetic ID, never a *victim's* |

### Architecture & Proof Model

The merchant page loads a **loader** keyed by a public API key (`fpjscdn.net/v4/<key>`), which injects the **agent bundle** running in a **Service Worker** (hence page-level hooks miss it). The agent collects staged signals (`stage1` inline, `stage2`/`stage3` in idle + a ~2 KB Blob **Worker**, plus a shared iframe for cross-origin probes), serializes to JSON, deflates, and seals into the `P0`/`QK` envelope before POSTing to `api.fpjs.io/<key>`. The server responds with `{version, event_id, visitor_id, suspect_score, sealed_result, internal}` and the loader decodes it and sets a signed `_vid_`-style cookie (365 d).

The identity and every smart signal are **computed server-side** from the raw vector, the signed cookies, and network context. `sealed_result` is null in normal operation; `internal` is server-encrypted.

### How It Was Taken Apart

- **Plaintext boundary (`QK`).** The earlier belief — "P0 envelope multi-layer encrypted, not decryptable" — was true for the *wire envelope*, but the client assembles **readable plaintext JSON a few instructions before sealing**. Hooking `QK` (the encrypt function) captured the **input**: the 9,401‑byte, 153‑field JSON. Because the 9‑byte XOR key `f` **ships inside the ciphertext**, even a captured wire envelope is reversible by anyone who parses it.
- **Deep code RE (2026‑12‑03).** Static analysis of agent `4.1.6` yielded the signal registry: 145 slots in collection order, a status model (`s=0` ok, `-1` unsupported, `-2` threw, `-3` other, `-4` network, `-10` hard fail, `-102` internal sentinel), and the `Fs([...])` "count the truthy capabilities" helper. A capability gate `_R()` counts missing primitives (`PushManager`, `AudioBuffer`, `RTCPeerConnection`, `geolocation`, `ServiceWorker`) and short-circuits expensive probes to `-1` when ≥3 are missing.
- **What stayed opaque:** the *wire envelope* itself (self-XOR with per-request keying) and the server model weights.

### Signals Collected & Tells Emitted

- **Rendering / capability:** canvas render fingerprint `s17` (`{winding, geometry, text}`), audio scalar `s21` (~`124.043…`), WebGL renderer `s74`, font list `s20`, math hash, colour gamut `s37`.
- **Environment:** timezone `s9`, `hardwareConcurrency` `s7`, `deviceMemory` `s29` (bytes), screen `s5` (reversed `[height,width]`), languages `s2`, platform `s15`.
- **Automation slot `s157`:** `{selenium, phantomjs, headless_chrome, webdriver, …}` — and, crucially, it reported **all false even for Puppeteer** in the 2026‑12‑03 matrix; FP does not lean on `webdriver`.
- **"Absent is a signal":** the status model means a missing API is a *negative capability bit* — and the **error text is a build fingerprint** (e.g. `"navigator.productSub is undefined"` names the exact API).
- **Live same-bots matrix (2026‑12‑03):** same UA/IP/viewport; only the tool differed.

  | Tool | `bot` | `bot_type` | Suspect | Tampering | DevTools | VM |
  |---|---|---|---:|---|---|---|
  | Playwright/CDP | bad | `chromium_automation` | 61 | yes | yes | yes |
  | Puppeteer | bad | `chromium_automation` | 54 | yes | yes | yes |
  | pptr-stealth | bad | `puppeteer_stealth` | 47 | yes | yes | yes |
  | rebrowser-puppeteer | bad | `chromium_automation` | 54 | yes | no | yes |
  | Patchright | **not detected** | — | 44 | **yes** | no | yes |
  | Camoufox | **not detected** | — | **17** | no | no | no |

  `visitor_id` clustered by *engine* (Chrome+Patchright → one ID; three Puppeteer variants → another; Camoufox its own), confirming server-side collapse over coherent signals.

### Strengths, Quirks & Novelties

- The **server-owned identity** is the strongest architectural property in the atlas: spoofing yields a *different* stable ID, never a routed-to-victim one.
- **Coherence model:** many weak capability/presence bits compared to each other and to the claimed environment. Partial spoofs (pptr-stealth's `hardwareConcurrency:4`, Chrome's `SwiftShader` renderer) are exactly what it catches.
- `Hardware concurrency 4` vs rest-of-vector (pptr-stealth) and `device_memory: null` (Camoufox/Firefox) are named "one weird tricks."
- Playground (2026‑12‑03) **renders the entire server response into the DOM**, including raw device attributes — cheapest recon path.
- Suspect score is **not monotonic with the bot flag** (Patchright clean-of-bot still 44; pptr-stealth bot at 47).

### Weaknesses & Failure Modes

- Client payload is entirely readable/tamperable at `QK`; **fresh synthetic identities are mintable** (account-farming / history-fragmenting). The tamper run *increased* score to 51 — good sign of subtle scoring, but shows no hard client proof.
- The error/telemetry channel (`/<key>/<a>/<b>/e`, ~96 B) is a **second exfil path** — don't assume the main POST is the only one.
- Score contribution of individual measurements is **unresolved** (37→51 proves a change, not which field drove it).

### Builder Verdict: Copy vs. Avoid

- **Copy:** server-computed identity + signed expiring cookie; the `{s, v}` status model where "absent" is a first-class signal; capability-gate short-circuit; coherence-based scoring; staged collection off the main thread.
- **Avoid as proof:** treating the encrypted envelope as the security boundary — the plaintext is recoverable at the client boundary and the key is in-band.

### Scope & Caveats

Read payload is client-boundary only; the 2026‑11‑01 pass did **not** ship modified payloads live (the 2026‑10‑31 tamper did, and reused the user's own keys). Playground is **reduced signals + older model** (Fingerprint's own note) — production is strictly harder. One egress IP, one host class. `visitor_id` may rotate server-side for unseen reasons — treat clustering as directional.

---

## 2 · Verisoul

Two passes: 2026‑10‑25 (cipher RE + full 195-field payload) and a 2026‑12‑03 deep RE + same-bots matrix. Public Web SDK, sandbox + prod edge.

| | |
|---|---|
| **Proof Model** | **Server-minted per-fetch token preamble** (`session_token`, `build_token`, `stun_token`, `cf_token`, TTLs, `generation`); `/collect` + `/refresh` exchange it; `session_id` server-owned, 24 h expiry |
| **Transport / Crypto** | Plaintext JSON envelope + `dd` blob = `b64(G[16] ‖ (f[16] ‖ JSON(QZ-renamed(device_data))) XOR L)` where `L[s] = splitmix32(seed)[s%32] XOR G[s%16]`; **`G` (16-byte per-run key) prepended in clear** |
| **Reviewed Grade** | 8 |
| **Payload Visibility** | 🟢 — **195 fields** with original keys (up to **208** in later trace); independently decoded byte-for-byte |
| **Decision Tested** | — — local receiver / no `/collect` forwarded |
| **Key Differentiator** | Genuinely good server token bound to session; `dd` carries **no MAC/nonce** — token validity enforced, payload truthfulness not |

### Architecture & Proof Model

Two-stage loader: `<script async src="js.verisoul.ai/{env}/bundle.js" verisoul-project-id="…">` → edge redirect to `sandbox.js.verisoul.ai` → fetches `bhve.js` (16 KB WebSocket behavioral engine with `sendBeacon` fallback) + `/network-signals/tls/frame`. Each `bundle.js` delivery carries a **fresh, server-minted `__vs_token_preamble`**. The SDK POSTs to `gnet.<env>/collect` with `project_id, bundle_id, session_token, build_token, token_generation, dd, obf_id, ice_candidates` (plaintext outside `dd`), and exchanges `/refresh` + `cf-enrich` (`{stun, project_id}`). The server returns a 36-char `session_id`.

The durable boundary is **the server token + server-side graph**, not the payload bytes.

### How It Was Taken Apart

- **Offline string-table decode** — the decoder (`atob` ⊕ FNV-seeded per-position keystream) extracted and run in Node: 1,755 strings; the seed is keyed to real DOM values (`screen.pixelDepth`, `Node.*`, `XHR.DONE`, `Element.name`) — a subtle integrity cross-check.
- **Structural runtime hooks** — per-delivery obfuscation rotates identifiers *and constants*, so anchors must be structural: patched decoder to capture 1,281 decodes, captured call stacks to locate the collect-body assembly and encoder `cR`, hooked `JSON.stringify` to capture `device_data` **before** renaming.
- **Cipher validation** — same-run `dd` vs known plaintext → `E[s]⊕P[s]` exactly periodic (32) at offset 16 → **100% byte match**. Re-validated on the 2026‑12‑03 build by extracting the per-build `seed` from the *same served bundle* (`matrix/extract-dd.py`).

### Signals Collected & Tells Emitted

- **`bot_*` (core):** `bot_webdriver`, `bot_cdp_proto_proxy`, `bot_cdp_prepare_stack_trace`, `bot_cdp_error_prototype`, `bot_spoofed_create_element`, `bot_spoofed_to_string`, `bot_dev_tools_open`, `bot_cefsharp` (+bindings), `bot_anti_detect_chrome`, `bot_iframe_tampering_counts`, `bot_chrome_iframe_mismatch`, `bot_shadow_dom_closed/native`, `bot_webdriver_iframe`, `bot_webdriver_type_mismatch`, `bot_url_protocol_quirk` (e.g. `"c:"`).
- **`worker_*` cross-realm:** `worker_user_agent`, `worker_webgl_renderer`, `worker_webdriver` (`-888` = absent), `worker_uach_*`, `worker_timezone` — main-vs-worker **mismatch is itself a signal**.
- **GPU/WebGPU/HWID:** `gpu_renderer` (`SwiftShader` = headless), `gpu_parameters_hash`, `hwid_ok`/`no-adapter`.
- **Fingerprints:** emoji hashes, `font_hits_{win,linux,android,apple}`, CSS media/system-color/scrollbar, math/shaping/audio, `timing_precision`.
- **Media/DRM, sensors, UA-CH, locale.**
- **Live same-bots matrix (2026‑12‑03):** every Chromium tool reported `bot_webdriver:0` — **not the discriminator**. Separators: `bot_cdp_proto_proxy`, `bot_cdp_prepare_stack_trace`, `bot_spoofed_create_element`; pptr-stealth revealed `device_cores:4` vs 12.

### Strengths, Quirks & Novelties

- The **per-fetch server token** is real anti-replay state the client cannot forge — the strongest piece.
- Cross-realm consistency (`worker_*`, `bot_iframe_tampering_counts`, `bot_chrome_iframe_mismatch`) is a genuinely architectural idea: read the same probes in main world, iframe, worker, and flag the mismatch.
- Obfuscation **rotates identifiers and constants per fetch**, and the string seed is DOM-keyed — a nice integrity touch (but the *logic* is stable and client-side).

### Weaknesses & Failure Modes

- `dd` is arithmetic obfuscation whose decrypt key is in-band — readable *and* rewritable. An operator can force `bot_webdriver:0`, blank HWID/worker cross-checks, or ship `{}` as "no device data."
- The token **authenticates the session, not the payload** — replay-safe laundering of the payload is possible while the token stays valid.

### Builder Verdict: Copy vs. Avoid

- **Copy:** server-minted per-fetch token with TTLs; cross-realm consistency checks; DOM-keyed string seeds (as a nuisance, not a boundary); server-side corroboration of the payload (history, velocity, TLS/IP).
- **Avoid:** treating `dd`-style XOR-with-prefixed-key as encryption; assuming any signal is trustworthy because it's "obfuscated."

### Scope & Caveats

Telemetry fulfilled **locally**; nothing forwarded; no merchant tenant, no verdict/`/collect` acceptance observed. All obfuscation rotates per delivery — field names in the 195 vs 208 traces reflect build differences; treat exact counts as build-specific.

---

## 3 · Castle

Two studies: the vanilla `@castleio/castle-js` v2.8.5 SDK (2026‑10‑26) and the **production deployment on x.com** (`ondemand.castle.c42626ea.js`, 2026‑11‑02) plus a 2026‑12‑03 page-environment pass. The most heavily obfuscated client in the atlas.

| | |
|---|---|
| **Proof Model** | **Client-minted** ~2,192-char (1,644‑byte) opaque token via `createRequestToken()`, **zero network calls**; device id `__cuid` = client `randomUUID`; real protection = server-side `/v1/filter` risk scoring |
| **Transport / Crypto** | Token = client-computed **recursive binary-tree checksum**; on x.com `tt()` encrypt / `tv()` decrypt = exact arithmetic inverses (16-bit-lane bit-mix, 7 stages, `54213·13069 ≡ 1 mod 2^16`); per-field `f4/tN/lb/lM` inner cipher |
| **Reviewed Grade** | 7 |
| **Payload Visibility** | 🟡 outer token decoded/rebuildable (vanilla); several inner fields opaque → 🟢 on x.com (token decrypts byte-for-byte to TLV + per-field base64; inner per-field cipher still opaque) |
| **Decision Tested** | — — risk service scoring of the token not measured |
| **Key Differentiator** | Token proves "the SDK ran", not "the signals were honest"; forgeable by running `tt()` forward |

### Architecture & Proof Model

`Castle.configure({pk, apiUrl})` → `createRequestToken()` mints the token **client-side** (monitor POST never fired on token creation in the instrumented run) → frontend attaches it → backend includes it in Castle Risk/Filter calls → verdict. Publishable key (`pk`) is the only credential client-side; `__cuid` (32-hex `randomUUID`) persists in localStorage + a 400-day cookie.

### How It Was Taken Apart

- **Vanilla obfuscation cracked:** multiple string-table decoders (`O/J/L/W/g`, base64 + FNV-style XOR, memoized) → 1,131 strings; **self-referential identifiers** (`var x = parseInt(pool.slice(a,b),10)`) over a **58,809-char zlib-inflated pool** → 1,612 identifiers; numeric-keyed `jS` constant table; ROT13 + nested-map workers with a `debugger;` anti-debug line.
- **The "cipher" is a checksum:** `jS[Rw]` decodes to a plain recursive **binary-tree sum** — the token `signature` is a client-computed checksum over signal-derived numbers.
- **x.com production:** the static encoder-body regex fingerprint is **dead** against the new build (0 patched chunks); distributed byte-emitter helpers `f4`, `tN`, `lb`, `lM` replace it (no plaintext at `btoa`). **Castle ships its own decryptor** `tv()` in the same bundle — `tv(token)` decrypts a captured runtime token byte-for-byte into a TLV header + ~25 per-field base64 chunks (`scripts/castle-cipher.mjs`).
- **Stayed opaque:** the inner per-field cipher (`f4/tN/lb/lM` — a *different* bit-mix, ~1–2 days of further RE) and the `/v1/filter` response (merchant secret key).

### Signals Collected & Tells Emitted

- **Fingerprint surface:** canvas (`Hello Canvas`, `getImageData`), WebGL (`WEBGL_debug_renderer_info`, `UNMASKED_*`, `SwiftShader`), audio, screen, `deviceMemory`, a **worker doing off-thread WebGL**.
- **Behavioral:** `keyup/keydown/click/mouse*/touch*`, DOM selector list, form-submit token injection (`injectTokenOnSubmit`, `autoInjectTokenOnSubmit`, `formTokenInputName`).
- **2026‑12‑03 page-environment:** **111 canary DOM attributes** (ad-blocker/consent/page-feature fingerprint — `#Box-Banner-ads`, `.adsbox`, `.cookie-check`, `ShareThis`, `footer-rss`, …) with visibility/computed-style; **cookie-domain ladder** (`domain=0.1`, `0.0.1`, `127.0.0.1`); **1,023-byte `__ctst`** localStorage canary; `Intl.DateTimeFormat/RelativeTimeFormat/…` and IME probes.
- **Live x.com tamper (13 lies landed verbatim)** — prototype-level patching satisfied Castle's dual access paths:

  | Signal | Baseline | Tampered |
  |---|---|---|
  | `navigator.webdriver` | `true` (headless leak) | `undefined` |
  | `navigator.platform` | `Linux x86_64` | `Win32` |
  | `hardwareConcurrency` / `deviceMemory` | 12 / 8 | 8 / 16 |
  | `screen` | 1280×800 | 1920×1080 |
  | WebGL `37446` | `SwiftShader …` | `ANGLE (NVIDIA, RTX 3060 …)` |

  Token still built and **submitted** to x.com (14,544 → 14,308 base64 chars, no error), forwarded server-to-server to `/v1/filter`.

### Strengths, Quirks & Novelties

- **Obfuscation depth:** the 58k-pool + numeric-constant-table + ROT13-worker scheme is the heaviest in the atlas.
- **`tv()` is shipped** — self-decryptor in-bundle makes the token a *readable, forgeable* artifact once you find it.
- **Canary DOM farm + cookie-domain ladder** are genuinely clever passive probes (ad-blocker/consent fingerprinting, cookie-domain reachability).

### Weaknesses & Failure Modes

- **Client-minted token** with a checksum "signature" — proves possession of the SDK, not honesty. Public bypass ecosystem (FuckCastle, TakionAPI, "Castle Token Generator") mints valid tokens headlessly from just the pk.
- **Value lies land verbatim** (13/13 on x.com); the token is cryptographically valid but semantically false.
- Internal structure (inner per-field ciphers) not fully reversed → some fields still opaque.

### Builder Verdict: Copy vs. Avoid

- **Copy:** canary DOM-farm / consent / ad-blocker fingerprinting; cookie-domain reachability ladder; storage canaries; server-side session-activity accumulation; the relay-side IP/TLS context that gates forged tokens.
- **Avoid:** client-minted tokens as proof; obfuscation-as-security (shipping the decryptor in-bundle); relying on dual access paths as "cross-validation" (prototype patching satisfies both).

### Scope & Caveats

Vanilla runs used X/Twitter's public `pk` with **local fulfillment** — nothing reached Castle; internal token layout not exhaustively re-derived. The x.com production read/tamper are 🟢 live, but **minting is 🟢/🟡** — a forged token that doesn't match server-side session accumulation + relay IP/TLS fails. The content shown is still honestly a bot unless canvas/`performance.now()`/`__cuid` are *also* spoofed; behavioral channel untouched.

---

## 4 · ThreatMetrix (LexisNexis Risk Solutions)

2026‑11‑01 assessment + deep client break (own-stack test estate), plus **live on aloyoga.com via Keyring** (2026‑12‑02).

| | |
|---|---|
| **Proof Model** | Encrypted GET beacons + `tmx_guid` (HttpOnly) identity cookie; **crypto_browser_id = EC P-256 public key** + fuzzy_browser_id server-side; `device_id` = server-assessed with graph history |
| **Transport / Crypto** | Device-unique `g.aa.online-metrix.net` subdomains; query `?<16hex>=<base64url>`; body `hex((len(payload) + "&" + payload) XOR (key[i%len] & 10))` → base64url; key = session id (`td_6l`) |
| **Reviewed Grade** | 3 |
| **Payload Visibility** | 🟡 — wire opaque by design; oracle-read full decrypted profile on own stack; live profile token **partially decoded** (structure + stable field names) |
| **Decision Tested** | 🟡 — own-stack `lie_count` 3→0 / anomalies→none; live replay → **400** |
| **Key Differentiator** | "Send ciphertext, decrypt server-side"; the client obfuscation is a reversible XOR but the **server graph is the strongest moat in the atlas** |

### Architecture & Proof Model

Script-tag → `o/loader.js` → `o/lite.js?sessionId=…&postUrl=…` → embeds the TMX engine `imgs.<fraudCDN>/…d69.js` (612,604 B). Entry via `window.top.tmx_profiling_started` / `tmx_profiling_complete`, `TMX_VER`. Identity is server-assessed: `device_id` UUID + `crypto_browser_id` (P-256 EC public key) + `fuzzy_browser_id`, backed by `device_first_seen` / `ip_address_first_seen` history.

### How It Was Taken Apart

- **47 string-table modules fully decoded** (`td_1f` = first 32 bytes XOR key + hex bodies) → wire params, WASM `murmur3_*` exports, SID signing scheme (`web:ecdsa`, `ECDSA P-256`, `RSASSA-PKCS1-v1_5 SHA-256`, JWK pubkey), worker protocol, canvas/WebGL shader sources.
- **Beacon URL template + body XOR key recovered**; `td_3F` encoder inverted: `wire = hex((len(payload) + "&" + payload) XOR (key[i%len] & 10))`, key = session id. **Round-trip verified** (`scripts/tmx-break.py`).
- **Oracle:** the test estate's session-data endpoint returns full decrypted `profile_data` per `sessionId` (device_id, crypto/fuzzy ids, `lie_count`, `anomalies.MAJOR`, IP class, `timezone_data` with measured-vs-computed offset, `private_browsing_mode`).
- **Live aloyoga:** org `w2txo5aa`; entry `h.online-metrix.net/fp/tags?org_id=…&session_id=<shopify checkout id>`; hop chain `h.online-metrix.net` (125 KB loader) → `h64` (0-byte probe) → `w2txo5aa<46-hex>.g.aa.online-metrix.net` (200); cookies `tmx_guid` (~60-char b64url) + `thx_guid` (32-hex) on `<keyring-img-cdn>`; final 1×1 PNG exfil + ~400-char token (`<3<,skdUrfd=…`, 420 bytes). Field names stable (obfuscated); value alphabet not fully inverted.
- **Stayed opaque:** the `.g.aa` profile token's per-key value alphabet; the exact server-side scoring of `lie_count`.

### Signals Collected & Tells Emitted

- **From the 612 KB engine:** `navigator` 109 signals (UA/appVersion/userAgentData/languages/hardwareConcurrency/deviceMemory), `screen` 32, `getContext` 27, `storage` 27, `performance` 42, plus `webgl/fonts/audio/battery/RTCPeerConnection`.
- **From aloyoga live collectors:** screen/DPR geometry size-class, high-entropy UA-CH (brands/mobile/platformVersion), WebGL `getParameter(VERSION)` + GPU `toDataURL` readback, canvas `toDataURL`, `performance.now` timing, `mediaDevices.enumerateDevices()`, `document.fonts.check(...)`, behavior flags, ECDSA crypto id.
- **Differential (own stack):** headless ran `lie_count: 3` with `anomalies.MAJOR` = navigator scope mismatches and `private_browsing: ENABLED` (false positive); clean-launch Chrome scored **0 lies / 0 anomalies** and `DISABLED`. TMX detects headless by **cross-checking the browser's own story** (scope mismatches, measured-vs-computed TZ), not a `webdriver` flag.

### Strengths, Quirks & Novelties

- **Server-side device graph + history** (`device_first_seen`, IP reputation) is the deepest moat in the atlas.
- **SID signing** (ECDSA P-256 / RSA-SHA-256) with a server-delivered `CIS3SID` makes the identity session-bound.
- **WASM murmur3** hashing and device-unique `.g.aa` subdomains are nice hygiene.
- The clean-launch differential (3→0 lies) shows the detector working precisely on *scope mismatches*, not magic bits.

### Weaknesses & Failure Modes

- **Client obfuscation is a reversible XOR** — the encoder round-trips; any captured beacon is decodable and any payload encodable with the session key. The client is *weaker than its reputation*.
- Live replay of a captured token → **400** (server session binding) — so the wire itself is not mintable.

### Builder Verdict: Copy vs. Avoid

- **Copy:** server-side device graph + first-seen history; scope-mismatch cross-checks (UA/appVersion/userAgentData agree/disagree); measured-vs-computed timezone; EC-key device identity; signed SID bound to a server-issued session.
- **Avoid:** trusting `td_3F`-style XOR as protection; assuming `webdriver` is a useful tell.

### Scope & Caveats

Own-stack oracle read is 🟢; **live aloyoga read is partial** (structure + field stability; value alphabet not fully inverted). Tamper on own stack was a local re-encode; **live tamper → not accepted (400)**. Mint is **not possible** (server issues CIS3SID + state). Test-host/ingest names redacted as placeholders. TMX is exercised here as embedded inside Keyring's Shopify integration — the `<keyring-img-cdn>` host is a Keyring CDN property, not a TMX component.

---

## 5 · iovation / TruValidate (TransUnion)

2026‑12‑01 live web-sensor assessment on the public demo (`demo.iovation.com`, tenant `8a150c2fa9ad45bcacc0fa4b4ebbff79`); same infra (`mpsnare.iesnare.com`, `*.trustev.com`) on classmates.com and transunion.com.

| | |
|---|---|
| **Proof Model** | Server-issued session UUID (`DeviceId`/`SessionId`/`EvercookieId` = same `01a23464-…`) delivered via `tsid-<tenantKey>` cookie, mirrored to evercookie; **server reissues on forgery** |
| **Transport / Crypto** | Plaintext JSON `POST app.trustev.com/api/v2.0/device`; separate sealed ~2 KB **btoa'd snare blob** (binary, not base64-of-utf8, opaque) — the real device print |
| **Reviewed Grade** | N/A / Unrated |
| **Payload Visibility** | 🟡 — readable UUID-keyed `/device` JSON; snare blob opaque |
| **Decision Tested** | — — merchant verdict unobserved; session ID issued |
| **Key Differentiator** | Server-anchored per session — forged identity **does not stick** (server reissues) |

### Architecture & Proof Model

Sensor chain: `static_wdp.js` + `dyn_wdp.js` + `mpsnare.iesnare.com/general5/wdp.js` (the "snare") → `app.trustev.com/api/v2.0/{session,configuration/javascript,device}` → `GET .../Session/<id>/detail`; iframe `cdn.trustev.com/trustevIFrame.html`. Cookies: `tsid-<redacted-tenant-ddjskey>` (tenant-scoped session), mirrored into evercookie keys `ie`/`ff`/`sf`/`c`. A GET to the demo's own session-detail endpoint returns the full server-side record — so the JSON leg is oracle-readable. The **snare blob** is the real device print: base64 over binary (not UTF-8), served from `mpsnare.iesnare.com`, and it is the piece that carries the durable fingerprint.

### How It Was Taken Apart

- **Sensor enumeration** — pulled `static_wdp.js`, `dyn_wdp.js`, and the `general5/wdp.js` snare; diffed against the same three files as served on classmates.com and transunion.com (identical infra, tenant-specific `tsid` cookie).
- **JSON oracle** — `app.trustev.com/api/v2.0/device` POST returns UUID-keyed JSON the client can read; the paired `Session/<id>/detail` GET echoed the server-side record back, confirming which fields the server persists (`DeviceId`, `SessionId`, `EvercookieId`, session timestamps).
- **Cookie identity trace** — captured `tsid-<tenant>` issuance, evercookie mirror writes (`ie/ff/sf/c`), and observed the server **reissue a fresh session UUID** when the cookie value was hand-edited (identity is server-anchored, not client-asserted).
- **Snare blob** — captured the ~2 KB `btoa`'d snare payload; confirmed it is base64-over-binary (decode yields non-UTF-8 bytes), left **opaque** — does not round-trip to readable JSON.

### Signals Collected & Tells Emitted

- **Server-issued UUIDs:** `DeviceId` = `SessionId` = `EvercookieId` (same `01a23464-…` on the demo) — a single server identity, not three independent ids.
- **JSON device record** (readable): tenant id, session timestamps, device/session UUIDs, evercookie presence.
- **Snare blob** (opaque ~2 KB b64-over-binary): the durable device print — content not inverted.
- **Evercookie redundancy** (`ie`/`ff`/`sf`/`c`) as a persistence/restore tell; reissued-on-forgery is itself the strongest signal.

### Strengths, Quirks & Novelties

- **Server reissue on forgery** is the cleanest anti-tamper property in the atlas: a monkey-patched or hand-edited `tsid` simply yields a *new* server session — the operator cannot launder an old identity into a forged one.
- **Evercookie mirroring** across storage backends is an old-school but effective persistence trick.
- **Split architecture** (readable JSON control plane + opaque snare blob data plane) is a sensible way to keep the interesting print server-side.

### Weaknesses & Failure Modes

- **JSON control plane is fully readable** and the session-detail endpoint echoed the server record — the *metadata* leaks easily; only the snare blob resists.
- **Client-side fingerprint honesty is unproven** — nothing in the readable leg binds the snare content to truth; the server trusts what it decrypts.
- **Snare blob not inverted** — value alphabet unknown, so tamper at the print level is untested.

### Builder Verdict: Copy vs. Avoid

- **Copy:** server-issued session identity that **reissues on forgery** (the standout idea); evercookie-style multi-store persistence; split readable-control / opaque-print architecture.
- **Avoid:** treating a client-visible JSON record as the security boundary; assuming a base64 blob is opaque just because it isn't JSON.

### Scope & Caveats

Demo tenant `8a150c2fa9ad45bcacc0fa4b4ebbff79` is public and unredacted in the source file; tenant keys are redacted here as `<redacted-tenant-ddjskey>`. Merchant verdict unobserved; no checkout flow completed. Snare blob left opaque — no claim about its internal structure. Same infra confirmed on classmates.com and transunion.com by file identity, not by full per-site trace.

---

## 6 · Stytch

2026‑11‑14 assessment of the Stytch client SDK (`js.stytch.com`) and its device-fingerprint surface, plus a page-environment pass on a Stytch-protected demo. Client-heavy, but the durable boundary is the server-issued session/JWT.

| | |
|---|---|
| **Proof Model** | **Server-issued session JWT** + client fingerprint hash sent alongside; the fingerprint informs risk, the **JWT is what the server trusts** |
| **Transport / Crypto** | HTTPS JSON to `api.stytch.com`; fingerprinted device hash (`fp_hash`) carried in request bodies; JWT signed server-side |
| **Reviewed Grade** | N/A / Unrated (auth-first vendor) |
| **Payload Visibility** | 🟡 — request bodies readable; server-side fingerprint/risk scoring opaque |
| **Decision Tested** | — — risk/verdict path not exercised |
| **Key Differentiator** | Fingerprint is **advisory**; identity is the server-signed JWT — auth-first, not device-proof-first |

### Architecture & Proof Model

Stytch is primarily an authentication platform: the client SDK drives login/OTP/session flows and attaches a device fingerprint to requests. The **session JWT is minted and signed server-side** and is the artifact the backend validates; the fingerprint (`fp_hash` and related fields) is an *input* to risk decisions, not a self-authenticating token. The client can be read and its requests replayed in shape, but the JWT cannot be forged without the server secret.

### How It Was Taken Apart

- **SDK surface** — enumerated `js.stytch.com` SDK entry points and the fingerprint collection path; traced which request bodies carry device fields vs. credential/session fields.
- **Request capture** — captured login/device requests; bodies are readable JSON (no custom binary envelope on this leg).
- **Boundary check** — confirmed the session JWT is server-signed; client-side fingerprint data is sent *for the server's benefit*, not as a proof the client holds.

### Signals Collected & Tells Emitted

- **Device fingerprint fields** (`fp_hash` + supporting device attributes) attached to auth requests.
- **Standard browser surface** read for fingerprinting (UA/client hints, screen, platform-derived values) — conventional, not novel.
- **Session/JWT** as the authoritative identity artifact in every authenticated call.

### Strengths, Quirks & Novelties

- **Auth-first posture** is the honesty of the design: it does not pretend a client fingerprint is a cryptographic proof — it uses the fingerprint as *risk input* and leans on server-signed sessions.
- **Clean split** between credential/session artifacts (server-trusted) and device signals (advisory) avoids the "client-minted token as proof" trap the device-first vendors fall into.

### Weaknesses & Failure Modes

- **Fingerprint leg is advisory and client-readable** — an operator can shape device fields; it only matters as far as server-side risk weighting.
- **Not a device-integrity product per se** — assessed here for completeness against the device-integrity cohort; its anti-bot/integrity posture is thinner than the dedicated vendors.

### Builder Verdict: Copy vs. Avoid

- **Copy:** server-signed session JWT as the authoritative identity; treating device fingerprint strictly as advisory risk input; keeping the crypto boundary server-side.
- **Avoid:** conflating an advisory fingerprint with a proof; assuming a readable request body is a security boundary.

### Scope & Caveats

Assessment is **auth-flow-oriented**; the fingerprint/risk scoring path was not decision-tested (no verdict observed). `fp_hash` internals not inverted. Included for cohort completeness — Stytch is an auth vendor whose device signals are secondary to its JWT-based session model.

---

## 7 · SEON

> **One-liner:** SEON's v6 JavaScript agent (`agent.umd.js`, 335 KB, v6.12.4) mints its entire device-fingerprint session (`W;6.12.4;<16B salt b64>;<ciphertext b64>`) **100% client-side with zero network calls** — pre-encryption plaintext is a readable 9,713-byte JSON tree at `JSON.stringify`, any field can be rewritten before sealing into an internally valid session, and the real defense lives exclusively on SEON's Fraud API server.

| Field | Summary |
|---|---|
| **Reviewed grade** | **4** (`dfp-redteam-seon`) |
| **Proof model** | **Model 1 / 2 hybrid (client-minted opaque session string)** — `getSession()` runs with zero network calls; per-session 16 B random salt stops verbatim replay, not live re-sealing |
| **Payload visibility** | 🟡 Read the complete 9,713-byte pre-encryption JSON tree (`{"f":{...}}`, ~70 records) at `JSON.stringify` and recovered 2,857 strings from the `_0x20ba` decoder; no live outbound Fraud API submission matched |
| **Decision / verdict** | — Local harness only (no Fraud API key exercised; `n` reported local-fulfill network-fingerprint error) |
| **Repo link** | [`JWally/dfp-redteam-seon`](https://github.com/JWally/dfp-redteam-seon/blob/69871bb0fee0ee67977c17dde6d6105776ef5a0c/SEON_WRITEUP_2026_10_31.md) |

### Architecture, Wire Format & Integration / Server API Shape

- **Client bundle & domains:** `agent.umd.js` (335 KB, `js-6.12.4-umd-prod`, served via `cdn.dfsdk.com` / `cdn.deviceinf.com` / `cdn.seonintelligence.com`) uses `_0x`-style base64+URI string obfuscation (`_0x20ba` → 2,857 plaintext strings).
- **Wire session format:** `W;6.12.4;<16-byte random salt b64>;<custom-cipher ciphertext b64>` (~2,832 B payload). Uses `crypto.getRandomValues` once for the 16 B salt and a **custom non-WebCrypto cipher** (no `crypto.subtle` / AES-GCM).
- **DNS side-channel:** Resolves hash-prefixed subdomains under `*.seondnsresolve.com` as an out-of-band network/DNS fingerprint channel.
- **Integration & Server API shape:** Classic **Merchant-Backend Token-Relay** (see [`../guides/INTEGRATION_AND_API_SHAPES.md`](../guides/INTEGRATION_AND_API_SHAPES.md)). The page calls `seon.getSession()`, forwards the opaque `session` string on checkout/signup/login to the merchant backend, and the merchant calls SEON's Fraud API (`POST /SeonRestService/fraud-api/v2/`). SEON sits at the **transparent-telemetry** end of the disclosure spectrum: the API returns `fraud_score`, `state` (`APPROVE`/`DECLINE`/`REVIEW`), rich `device_details` (parsed OS/browser/device hash, VPN/proxy/Tor, emulator/VM flags), and `applied_rules` (exact rule IDs and score weights that fired) — great for analyst explainability, though exposing `applied_rules` directly to untrusted callers would hand attackers a free oracle.

### How We Took It Apart & What It Collects

- **Chokepoint:** Hooking `JSON.stringify` captures the entire 9,713-byte record tree `{"f":{...}, "m":..., "l":..., "n":...}` before the custom cipher seals it; patching `_0x20ba` dumps all 2,857 obfuscated strings.
- **Key signal families:** `f.2` screen dims, `f.5` permissions, `f.6` WebGL renderer, `f.8` `webdriver`, `f.9` devtools probe, `f.13` canvas hash, `f.30` incognito flag, `f.34` pointer coords, `f.43` network info, `f.46` **on-device AI APIs** (`languageDetector`, `summarizer` — note: checks built-in browser AI APIs, NOT named AI-agent extensions), `f.49` gzipped signal blob (`H4sI...`), `f.b` UA across 4 realms, `f.g`/`f.h` local+public WebRTC IPs, `f.j`/`f.k` timezone/offset, `f.F` 30 CSS media queries, `f.V` audio timing, plus an embedded blocklist of affiliate/ad-network link selectors (`a[href^="..."]`), native app/emulator package IDs, and `cdpDetected` / `__webdriver_script_fn` probes.
- **Tamper differential:** Rewriting timezone, canvas hash, and `webdriver` in `JSON.stringify` produced valid, distinct `W;6.12.4;...` sessions with zero client-side integrity complaints.

### Quirks & Novelties

- **On-device AI API probing (`f.46`):** Uniquely checks browser-native AI capabilities (`languageDetector`, `summarizer`) as a browser-build/feature fingerprint rather than scanning for named AI-agent globals.
- **Hash-prefixed DNS exfil (`*.seondnsresolve.com`):** Uses DNS lookup resolution to bind network/resolver metadata alongside the offline-minted session string.
- **Affiliate/fraud-browser DOM selector list:** Ships a large embedded catalog of ad-network/affiliate DOM selectors and mobile package IDs right inside the web agent.

### Strengths, Weaknesses & Builder Takeaway

- **Copy:** Server-side Fraud API fusion (pairing device telemetry with IP/email/phone/velocity/graph rules) and explicit rule-explainability (`applied_rules`) kept strictly server-side.
- **Avoid:** Purely client-minted zero-network session tokens — any script that can hook `JSON.stringify` can launder every signal or mint unlimited fresh device IDs before the custom cipher ever runs.

### Scope & Caveats

Authorized, own-stack local capture only; all telemetry fulfilled locally (`n` recorded the local network-fingerprint error). The custom cipher itself was not inverted because the `JSON.stringify` chokepoint exposes the complete plaintext before encryption.

---

## Cross-Validation & Corrections

Consolidated findings across the cohort, plus corrections to earlier single-vendor reads.

### What held up under cross-check

- **Server-anchored identity beats client-minted tokens.** iovation reissues on forgery; ThreatMetrix binds `CIS3SID` server-side and rejects replay with **400**; Stytch trusts a server-signed JWT. By contrast **Castle** and **Verisoul** mint/obfuscate client-side and both fell to value tampering — the token stayed *cryptographically valid but semantically false* (Castle: 13/13 lies verbatim on x.com).
- **`navigator.webdriver` is not a discriminator.** Verisoul's live same-bots matrix reported `bot_webdriver:0` for every Chromium tool; ThreatMetrix's clean-launch differential (3→0 `lie_count`) and Castle's baseline both show detection working on **scope/consistency mismatches**, not the flag.
- **The obfuscation, not the boundary, was cracked in three cases.** Verisoul `dd` = XOR-with-prepended-key; ThreatMetrix `td_3F` = reversible XOR round-trip; Castle ships its own decryptor. In all three the *client crypto is weaker than its reputation* — the protection is server-side.
- **Cross-realm / scope consistency is the genuine architectural idea** worth copying (Verisoul `worker_*` + `bot_iframe_tampering_counts`; ThreatMetrix scope-mismatch + measured-vs-computed timezone). A single-world spoof satisfies one probe but not the *disagreement between worlds*.

### Corrections to earlier reads

- **ThreatMetrix cookie-host correction:** the `<keyring-img-cdn>` host observed in the aloyoga trace is a **Keyring CDN property**, not a ThreatMetrix component — TMX was embedded inside Keyring's Shopify integration.
- **Verisoul `bot_webdriver` correction:** an early draft treated `bot_webdriver` as a primary separator; the live same-bots matrix (2026‑12‑03) shows it is `0` across all Chromium tools. The real separators were `bot_cdp_proto_proxy`, `bot_cdp_prepare_stack_trace`, `bot_spoofed_create_element` (and pptr-stealth's `device_cores:4` vs 12).
- **Castle "static regex" correction:** the old encoder-body regex fingerprint is **dead** against the new x.com build (0 patched chunks); the reliable path is invoking Castle's own shipped `tv()` decryptor, not regex-matching the encoder.
- **Fingerprint Pro field-count correction:** 195 vs 208 fields reflect **build differences** (2026‑12‑03 vs later), not a decode error — both independently decoded byte-for-byte; treat exact counts as build-specific.

### Cohort-level red flags for builders

- **Client-minted-as-proof** (Castle, Verisoul-payload) — forgeable by running the client's own encoder forward.
- **Obfuscation-as-security** (Castle shipping `tv()`, TMX's reversible `td_3F`) — readable and rewritable once the scheme is known.
- **Readable control planes** (iovation `/device` JSON + session-detail echo) — metadata leaks even when the print blob resists.
- **Dual access paths ≠ cross-validation** — Castle's prototype-level patching satisfied both paths simultaneously; a signal read twice in the same world is not corroboration.

### The durable recipe (synthesized)

1. **Server-mint and reissue identity** (iovation/ThreatMetrix/Stytch) — never let the client author the trust artifact.
2. **Sign the session server-side** (TMX ECDSA P-256 SID; Stytch JWT) and bind to server state so replay fails closed (**400**).
3. **Cross-check the browser's own story** — main/world/worker/iframe disagreement, measured-vs-computed timezone, UA vs UA-CH vs `appVersion` — as *input*, not as a bit.
4. **Keep the fingerprint advisory** and weight it server-side against graph history (device-first-seen, IP reputation) and relay IP/TLS context.
5. **Treat all client obfuscation as nuisance, not boundary** — assume the payload is readable and rewritable, and design the server accordingly.
---

## Deep-Pass Re-Validation Addendum (Full-Bundle Static RE)

- **Verisoul:** Hardcodes `chrome-extension://ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js` (**Google Docs Offline**) right next to `not_chrome_desktop` / `antiDetectChrome` — flagging its *absence* on desktop Chrome as a stripped/anti-detect profile; DRM stack also carries **`drmWVAttest` / `drm_wv_cert`** (Widevine certificate attestation) and a `__vs_disable_drm` kill-switch.
- **iovation (TruValidate):** `wdp-snare-5.2.2.js` is readable at the tag level (`ADWDRV`, `JLANGS`, `BATL`, `CHUA`, `RTCSDP`, `PTYP`, `CLIP`, `PMDIMS`) — not an opaque source black box; runs **same-origin `MessageChannel`/`iframe` re-execution** (`wdp-msg-01`, `ADWCTFERR`), base64-decoded TURN/STUN credentials with WebRTC SDP exfil (`RTCSDP`), pointer `pressure`/`tangentialPressure`, clipboard (`CLIP`), and `devicemotion` (`AXEL`/`AXINT`).
- **Fingerprint Pro:** `s71` leaks the full window/location/ancestor origins (`w`/`l`/`a` cross-origin ancestor disclosure), and `s145` dumps the full `Navigator`-prototype method inventory including Privacy Sandbox `adAuctionComponents`/`runAdAuction`/`canLoadAdAuctionFencedFrame`.
- **Castle:** Automation sweep is 7+ strings deep (`domAutomation`, `__phantomas`, `callPuppeteer.callbacks`, `driver`, `unwrapped`, `pdfViewerEnabled`) across a `SharedWorker` + Blob-URL + sandboxed iframe mesh, with live `document.querySelector("chatgpt-sidebar")` and `getElementById("sidebarr-app")` calls.
- **SEON:** Decoded string table also probes **`ModelContext`** (WebMCP) alongside `LanguageDetector`/`Summarizer` + `com.openai.chat` in its mobile package catalog; builds a live `SharedWorker` construction trap (`SecurityError: denied to origin 'null'`) and runs `Function.prototype.toString` / `at Object.apply` / `getOwnPropertyDescriptor` anti-hook checks.
- **Stytch:** `stytch_schema_names.txt` provides a near-complete collector schema dictionary (`fp_canvas`, `fp_webgl`, `UNMASKED_VENDOR_WEBGL`, `getPreferredCanvasFormat`, `getHighEntropyValues`, `getSetCookie`, `checkVisibility`, `showPicker`, `computedTiming`, `createDynamicsCompressor`).
