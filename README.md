# Device Fingerprinting & Bot Detection — Field Atlas

We took apart **44 browser-side anti-bot, device-fingerprinting, and fraud-telemetry implementations** across **34 repositories** (October–December 2026). Every exercise was authorized, read-only, or run against our own test stack — asking three blunt questions:

1. **What does the browser actually send?** (Can you read the plaintext before or after the wire encoder?)
2. **Who owns the trust boundary?** (Does the server verify a challenge, nonce, or cryptographic proof — or does the client mint its own receipt?)
3. **What actually moves a real decision?** (Which signals separate automated browsers from clean ones, and what does the vendor's Server API actually expose?)

### The punchline up front

If you skip the rest of this page, keep these five takeaways:

- **Proof model beats obfuscation by an order of magnitude.** Roughly three-quarters of client SDKs ship payloads you can read in plaintext at a single chokepoint (`JSON.stringify`, `TextEncoder`, `SubtleCrypto.prototype.encrypt`, or a reversible XOR/custom-alphabet codec) and rewrite before sealing. Heavy client crypto doesn't fix a client-minted trust model: **Keyring (Oak)** encrypts with ECDH+HKDF+AES-GCM and signs with ECDSA P-256 — using a client-generated key stored in IndexedDB, so modifying the plaintext before `encrypt` re-seals a perfectly valid signature (`totalLies = 0`). Meanwhile **ClickGUARD** and **Kraken Pro** pair tiny client bundles with server-issued, server-verified proofs of work that actually bind fresh work to server state.
- **Most "encryption" and "bytecode VMs" aren't.** Fingerprint Pro's "encrypted" POST is reversible custom encoding; Verisoul's `dd` is XOR with a prepended key; ThreatMetrix's `td_3F` is a reversible transform; Castle ships its own decoder (`tv()`) right beside its encoder; Cloudflare's `jsd` is `obfuscator.io`-style string folding + control-flow flattening (not a bytecode VM — the register/opcode language in its anti-LLM prompt injection is deliberate misdirection). True bytecode VMs exist (**TikTok `webmssdk`**, **Kasada `ips.js`**, **Arkose**, **DataDome's** three-lane xorshift stream) — and Kasada proved a VM is useless if the server accepts garbage proof headers (`x-kpsdk-cd`) after a single `GET`.
- **`navigator.webdriver` is dead; cross-realm and network-layer discrepancies are alive.** Across our live same-bots matrix (clean Chrome vs. Puppeteer vs. Playwright vs. Patchright vs. Camoufox vs. stealth forks), `webdriver` was `false` everywhere. What actually separated tools were **launch/network identity** (HUMAN/PX blocked every Chromium variant while Camoufox sailed through with zero collector POSTs), **cross-realm disagreements** (main window vs. `Worker` / `SharedWorker` / sandboxed `iframe` UA-CH, WebGL, and timezone deltas in Verisoul, Akamai, Castle, and Forter), **hardware/rendering matrices**, and **extension probes**.
- **AI-agent detection and extension enumeration are the 2026 frontier.** **Forter** leads in total named AI-agent detectors (**10** targets: 9 live-flipped + 1 static-only `perplexity_comet`); **DataDome** leads in named *agentic browsers* (**7**: Genspark, Fellou, Arc, Sequentum, Perplexity, Stagehand, Claude/Browser Use). Meanwhile **Akamai** quietly runs a **61-extension timed `HEAD` sweep inside a `SharedWorker`** (`avgLatency|mask0,mask1,mask2`), and **Adscore** probes not just extension presence but exact manifest version.
- **Server API shape reveals how vendors think about attackers.** Bot managers (**Cloudflare Turnstile**, **Arkose v4**, **HUMAN**, **DataDome**) return minimal oracles (`success`, `score`, `action`) so attackers can't hill-climb individual rules. Fraud and identity APIs (**Fingerprint Pro v4**, **Castle `/v1/filter`**, **Verisoul `/session/authenticate`**, **SEON**, **Sift**) expose rich structured `signals`, `smartSignals`, `reasons`, and `applied_rules` — powerful for merchant risk teams, catastrophic if ever proxied back to the browser.

---

## Start Here: 6 Cross-Vendor Guides

Rather than hunting through 34 repositories for patterns, start with the cross-cutting guides:

| Guide | What it covers |
|---|---|
| **[Proof Models & Crypto](guides/PROOF_MODELS_AND_CRYPTO.md)** | The four trust models (Client-Minted Plaintext → Client-Minted Reversible → Client-Sealed Crypto → Server-Issued Proof), complete cipher/hash/VM table across all vendors, and where obfuscation actually pays off vs. where it's theater. |
| **[Integration & API Shapes](guides/INTEGRATION_AND_API_SHAPES.md)** | The 4 integration topologies (Edge Gate, Token-Relay, Async Collector, Challenge Widget), a master Server API surface matrix across 15+ major vendors, and what to expose vs. intentionally withhold in a risk API. |
| **[Bot & Tool Matrix](guides/BOT_AND_TOOL_MATRIX.md)** | Live head-to-head results across clean Chrome, Puppeteer, Playwright, stealth plugins, rebrowser, Patchright, and Camoufox — explaining *why* each tool passed or failed on each vendor. (Companion to [Bot detection results](BOT_DETECTION_RANKING_2026_12_02.md).) |
| **[AI Agents & Extensions](guides/AI_AGENTS_AND_EXTENSIONS.md)** | Complete teardown of 2026 AI-agent detectors (Forter's 10-detector `opd`, DataDome's 7 agentic browsers, Castle, Arkose, SEON's on-device AI APIs) and browser-extension enumeration sweeps (Akamai's 61-ID `SharedWorker`, DataDome `obe`, Verisoul, Adscore). |
| **[Quirks & Novelties](guides/QUIRKS_AND_NOVELTIES.md)** | The complete field guide to all **82+ weird, clever, and broken tricks** across the corpus — Cloudflare's anti-LLM prompt injection, Castle's 50-selector canary DOM farm, Forter's `T1..T100` native-function battery, Fingerprint Pro's delete-globals anti-hook, Arkose's `lfasdgs` decoy, and more. |
| **[Builder's Playbook](guides/BUILDERS_PLAYBOOK.md)** | Ranked by ROI: exact techniques worth copying, proven anti-patterns to avoid, a reference architecture checklist, and honest measurement gaps. |

---

## The 5 Category Dossiers

Every vendor exercise is analyzed in depth — architecture, wire format, integration/API shape, how we took it apart, signals & tells, quirks, strengths/weaknesses, and scope caveats — grouped by what the product is actually built to do:

| Dossier | Vendors covered | Core architectural pattern |
|---|---|---|
| **[01 · Bot Managers & Challenges](dossiers/01-bot-managers-and-challenges.md)** | Akamai Bot Manager, Arkose Labs, Cloudflare Turnstile / Managed Challenge, DataDome, HUMAN / PX, Kasada, hCaptcha | Inline edge gates & challenge widgets; server-issued cookies/tokens (`_abck`, `datadome`, `_px3`, `x-kpsdk-ct`); heaviest obfuscation and network/TLS coupling. |
| **[02 · Device Identity & Integrity](dossiers/02-device-identity-and-integrity.md)** | Fingerprint Pro, Verisoul, Castle, ThreatMetrix, iovation (TruValidate), Stytch, SEON | Merchant-backend token relay; rich cross-session device graphs; highest density of cross-realm checks, lie detectors, and transparent Server APIs. |
| **[03 · Ecommerce Fraud & Risk](dossiers/03-ecommerce-fraud-and-risk.md)** | Forter, Keyring (Oak), Keyring OICU (dev), Oscilar, Accertify InAuth, Riskified, Sift, ClearSale, Kount, NoFraud, Deduce, Ravelin, Socure, Sardine *(private summary)* | Checkout/order-lifecycle async collectors; browser signal is one input to a server-side identity/payment/velocity graph; widest gap between client crypto and actual provenance. |
| **[04 · Click-Fraud & Ad Verification](dossiers/04-click-fraud-and-ad-verification.md)** | ClickGUARD, Adscore, CHEQ, DoubleVerify, TrafficGuard, ClickCease, Spider AF, ClickPatrol, Anura, Lunio | Tag/pixel collectors with two surprising standouts: ClickGUARD's properly verified PoW and Adscore's IP-echo hash + minted probe subdomains + extension version checks. |
| **[05 · In-House Platform Stacks](dossiers/05-in-house-platform-stacks.md)** | TikTok Web, Kraken Pro, EveryDollar (reCAPTCHA v2), New York Times (DataDome), Binance, Coinbase | First-party request signing and challenge integrations — spanning the corpus's hardest VM (`TikTok webmssdk`, grade 9) and cleanest client-computed PoW (`Kraken Pro`). |

---

## Exercise Index

The master table covers all **44 exercises** across **34 repositories** (updated with the December 3 deep passes and cross-validation audit). The **Reviewed** column scores the reverse-engineering effort on client encodings, cryptography, and proof code from **1–10** (`N/A` = no crypto reconstruction needed; `Unrated` = unresolved/inaccessible; `Not graded` = no numeric grade on record). Numeric grades run highest first; ties and non-numeric entries are alphabetical. See [Grading notes](#grading-notes).

- **Payload:** 🟢 Read full report from captured request or traced final plaintext to that request · 🟡 Partial decode, subset of versions, or local record without matching live request · 🔴 Capture/decode attempted, payload stayed opaque · — Not captured/in scope.
- **Decision:** 🟢 Observed protected-page access or final verdict change · 🟡 Observed score, anomaly count, or challenge-step shift · 🔴 Tested for approval and remained blocked/denied · — Verdict not observed *(exact reason tagged in parentheses)*.

> **Honesty rule:** A collector returning `HTTP 200`, setting a cookie, or returning a device ID does **not** prove the risk engine approved the session.

| Exercise | Category | Proof Model | Reviewed | Could we read the outbound payload? | Did we get approval or influence a decision? |
| --- | --- | --- | ---: | --- | --- |
| [TikTok web][tiktok] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 3 (VM req signing) | 9 | 🟡 Ran the 239-opcode `webmssdk` signing VM and wrappers locally (offsets 0..98,941). Some signed inner fields stayed opaque. | — *(local receiver only)* All API calls ended at a local receiver. |
| [Stytch][stytch] | [Device ID](dossiers/02-device-identity-and-integrity.md) | Model 4 (server JWT + DFP) | 8 | 🟢 Traced the compiled client and decrypted several outbound telemetry requests. | — *(local receiver only)* SDK sent requests to a local receiver. [Test scope][stytch-scope] |
| [Verisoul][verisoul] | [Device ID](dossiers/02-device-identity-and-integrity.md) | Model 2 payload / Model 4 token | 8 | 🟢 Independent decoder matched SDK plaintext byte for byte (XOR with prepended key); Dec 3 trace captured full 212-field reports + live cross-tool matrix. [Trace][verisoul-trace] | — *(local receiver / no scoring key)* Live same-bots matrix captured client signals; server decision unobserved. |
| [Castle][castle] | [Device ID](dossiers/02-device-identity-and-integrity.md) | Model 2 (client-minted, ships `tv()`) | 7 | 🟡 Decoded and rebuilt the outer token (`tv()` inverse sits beside encoder). Several inner fields stayed opaque. | — *(no protected page / API key)* Did not measure how `/v1/filter` scored the rebuilt token. [Scope][castle-limit] |
| [Forter][forter] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 2/3 (static AES-256-CTR) | 7 | 🟢 Decoded captured event request, re-encoded modified events locally, and mapped the `T1..T100` native-check battery + 10 named AI-agent detectors (9 live-flipped + 1 static-only). | — *(local receiver only)* Changed event tested locally; merchant `/v2/orders` verdict unobserved. |
| [Oscilar][oscilar] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 3 (WASM + server nonce) | 7 | 🟡 Read the fingerprint in SDK memory. Only the first ciphertext block matched local reconstruction. | — *(local receiver only)* Local receiver handled traffic. [Test scope][oscilar-scope] |
| [Arkose Labs (FunCaptcha)][arkose] | [Bot Mgr](dossiers/01-bot-managers-and-challenges.md) | Model 4 (challenge + site-bound crypto) | 5 | 🟢 Read full browser-data record before encryption, matched outgoing envelope, mapped fields across 47 controlled variations + `wh` MurmurHash3-128 & `lfasdgs` decoy. | 🔴 Original and altered requests both returned `DENIED ACCESS` from test origin; single-signal effect not isolated. [Responses][arkose-response] |
| [ClickGUARD][clickguard] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 4 (server-verified PoW) | 5 | 🟢 Read 31 KB challenge body and verified server-checked PoW calculation across four test cases. [Capture][clickguard-label] | 🟡 Widget returned both `allow` and `block` actions while keeping risk label `confirmed_bot` (`0.86`). Site access untested. [Widget responses][clickguard-action] |
| [Fingerprint Pro][fingerprint] | [Device ID](dossiers/02-device-identity-and-integrity.md) | Model 2 payload / Model 4 server ID | 4 | 🟢 Read all 153–208 top-level fields at final encoder (reversible wire encoding; v4.1.6 live matrix confirmed `s157` is automation, not AI). [Captured record][fingerprint-record] | 🟡 Server `suspectScore` moved 37 → 51 across modified inputs; in Dec 3 v4.1.6 live matrix Patchright & Camoufox both read `not detected` (Camoufox score 17). [Scores][fingerprint-scores] |
| [HUMAN Security (PerimeterX)][human] | [Bot Mgr](dossiers/01-bot-managers-and-challenges.md) | Model 4 (edge + launch/network gate) | 4 | 🟡 Decoded transport and identified ~75 of 189 signals; some inner values stayed opaque. | 🟢 Publisher loaded cleanly; storefront blocked. Dec 3 live matrix showed Camoufox passed (0 collector POSTs) while all Chromium variants blocked — proving launch/network gate. [Article][human-page] · [Block][human-block] |
| [SEON][seon] | [Device ID](dossiers/02-device-identity-and-integrity.md) | Model 2 (client-minted custom cipher) | 4 | 🟡 Read full 9,713 B pre-encryption JSON tree (`JSON.stringify`) + 2,857 decoded strings + DNS exfil; no live Fraud API submission matched. | — *(local receiver only)* SDK ran locally (`getSession()` needs zero network); Fraud API untested. |
| [Akamai Bot Manager][akamai] | [Bot Mgr](dossiers/01-bot-managers-and-challenges.md) | Model 4 (`_abck` / `bm_sz` edge) | 3 | 🟢 Read full sensor report before encryption and captured sealed POST; Dec 3 confirmed true 104,238 B sensor on randomized same-origin path + 61-ID `SharedWorker` extension sweep. [Capture][akamai-capture] | — *(no protected page tested)* Service issued session cookies; protected action access untested. |
| [DataDome][datadome] | [Bot Mgr](dossiers/01-bot-managers-and-challenges.md) | Model 4 (edge cookie + xorshift stream) | 3 | 🟢 Decoded v5.6.6 wire report **and** recovered **294 plaintext keys** from v5.11.2 at the client emitter (+101 new, incl. 7 named agentic browsers); only offline `jspl` second-stream decode remains partial. | — *(no protected page tested)* Collector issued `datadome` cookie; protected page tested separately under NYTimes. [Response][datadome-response] |
| [Kraken Pro][kraken] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 4 (server-issued PoW) | 3 | 🟡 Reconstructed proof format using synthetic challenges. No authenticated live proof captured. | — *(auth-gated)* Could not reach live challenge without an authenticated session. |
| [Riskified][riskified] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1/2 (beacon + order context) | 3 | 🟡 Reconstructed event survived local encode/decode round trip; no live outbound event captured. [Test scope][riskified-limit] | — *(local receiver only)* Comparison ran locally. |
| [ThreatMetrix][threatmetrix] | [Device ID](dossiers/02-device-identity-and-integrity.md) | Model 4 (server-signed `CIS3SID`) | 3 | 🟡 Verified beacon format locally (`td_3F` reversible) and decoded structure of live deployment profile; live value alphabet partially open. [Follow-up][tmx-deployment] | 🟡 Test integration reported 3 inconsistencies on headless Chrome vs. 0 on clean Chrome; live tamper returned HTTP 400. Merchant verdict unobserved. [Profiles][tmx-comparison] |
| [CHEQ][cheq] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 2/4 (opaque monitor token) | 2 | 🟡 Read device IDs and outgoing analytics event; monitoring request carried an opaque token. [Event][cheq-event] | 🔴 Classifier still reported `Invalid_User` after device identity changed. [Comparison][cheq-comparison] |
| [ClearSale][clearsale] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (client JSON + hash) | 2 | 🟢 Read outbound sandbox report and independently matched its graphics-renderer hash. | — *(no merchant verdict)* Sandbox collector returned HTTP 200 for changed reports. [Responses][clearsale-response] |
| [Keyring][keyring] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 3 envelope / Model 2 provenance | 2 | 🟢 Read full device report at `SubtleCrypto.prototype.encrypt` and captured sealed multipart POST; client-owned ECDSA key re-signs tampered plaintext with `totalLies = 0`. [Capture][keyring-send] | — *(no merchant verdict)* Collector returned HTTP 200 for a changed report. |
| [Accertify (InAuth InBrowser)][accertify] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1/2 (session-anchored SDK) | 1 | 🟢 Decoded device fields in reports captured across two deployments. | — *(no merchant verdict)* Collector returned HTTP 200 for a changed report. |
| [Adscore][adscore] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 4 (IP-echo hash + minted subdomains) | N/A | 🟡 Captured network probes returning client IP echo + server hash + minted probe subdomains + extension version check; full scoring body not recovered. | — *(API-key gated)* Reading final verdict required an API key. |
| [Anura][anura] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Unknown *(disabled)* | Unrated | 🔴 Instance returned HTTP 403 before profiling began. | — *(disabled tenant)* Instance was disabled. |
| [Binance][binance] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 2/3 (in-house DFP + signing) | N/A | 🟡 Read stored browser fingerprint and observed hash change; not matched to an outbound API request. | — *(no protected action tested)* Did not test whether hash change affected access or risk. |
| [ClickCease][clickcease] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 1 (plaintext beacon) | N/A | 🟢 Read referrer, fingerprint field, and time-spent in conversion request. | — *(no verdict returned)* Collector returned HTTP 204 with empty body. |
| [ClickPatrol][clickpatrol] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 1 (tracking IDs) | N/A | 🟢 Read visitor and session IDs in tracking request. | — *(no verdict returned)* Collector returned HTTP 200. |
| [Cloudflare Turnstile][turnstile] | [Bot Mgr](dossiers/01-bot-managers-and-challenges.md) | Model 4 (edge + `siteverify` token) | N/A | 🟡 Widget + test token captured; Dec 3 static pass decoded `jsd` (`d0`/`b0`/`a0` rotating XOR, 1,701/1,533/210 strings — CFF obfuscation, NOT a bytecode VM) and anti-LLM prompt injection; challenge wire exchange stayed opaque. [Test scope][turnstile-scope] | — *(public test keys)* Public test keys prescribed pass/fail outcomes in advance. |
| [Coinbase][coinbase] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 4 (edge + req signing) | N/A | — Traced analytics ID; did not capture a standalone device-fingerprinting report. | — *(stopped at edge challenge)* Public site presented a challenge and exercise stopped there. [Test scope][coinbase-scope] |
| [Deduce][deduce] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 / server graph | N/A | — Documentation review described collection pixel; no live request captured. | — *(docs review only)* Reviewed server-side risk API documentation. |
| [DoubleVerify][doubleverify] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 1 (ad verification tag) | N/A | 🟡 Read impression ID in outgoing request; brand-safety and viewability data returned in responses. | — *(no verdict returned)* Impression endpoint returned HTTP 204. |
| [hCaptcha][hcaptcha] | [Bot Mgr](dossiers/01-bot-managers-and-challenges.md) | Model 4 (challenge + `siteverify`) | Unrated | 🔴 Captured encrypted challenge request; fingerprint fields stayed opaque. | 🟡 One run received retry; another reached visual challenge; neither yielded a solved token. [Widget run][hcaptcha-run] |
| [iovation (TruValidate)][iovation] | [Device ID](dossiers/02-device-identity-and-integrity.md) | Model 4 (server-reissued ID + encrypted print) | Unrated | 🟡 Read `/device` control-plane JSON; separate fingerprint blackbox blob stayed encrypted. | — *(no merchant verdict)* Service issued/reissued session ID; merchant verdict unobserved. |
| [Kasada][kasada] | [Bot Mgr](dossiers/01-bot-managers-and-challenges.md) | Model 4 intended / **unverified on target** | N/A | 🟡 Read `x-kpsdk-cd` PoW header and mapped 86-opcode VM structure; initial `ips.js` sensor request stayed encrypted. [Wire capture][kasada-wire] | — *(no protected action tested; warning)* On tested deployment, 1 `GET` minted fresh `x-kpsdk-ct` and garbage `x-kpsdk-cd` was accepted. |
| [Keyring OICU (development)][oicu] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (plaintext dev mirror) | Not graded | 🟢 Development build sent a full plaintext copy of the fingerprint in a separate request. [Development build][oicu-wire] | — *(no approval tested)* Stored changed private-browsing flag with reported inconsistency count still `0`. [Profile comparison][oicu-profile] |
| [Kount][kount] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (plaintext + session ID) | N/A | 🟢 Read plaintext device fields and separate device ID in request. | — *(no merchant verdict)* Service validated ID; merchant scoring unobserved. |
| [Lunio][lunio] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Unknown *(account-gated)* | Unrated | 🔴 Account requirement blocked device-report capture. | — *(API-key / account gated)* Score endpoint returned HTTP 403. |
| [New York Times (DataDome integration)][nyt] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 4 (DataDome edge) | N/A | — Site-access study did not capture DataDome payload. | 🟢 Automated visit got HTTP 403; clean Chrome loaded the same page. Subscriber access untested. |
| [NoFraud][nofraud] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (plaintext JSON) | N/A | 🟢 Read outgoing device JSON including hashes of browser measurements. | — *(no merchant verdict)* Collector issued a new ID; merchant verdict unobserved. [Response][nofraud-response] |
| [Ravelin][ravelin] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (browser-minted ID) | N/A | — Source review identified browser-generated device ID; no live request captured. | — *(source review only)* Did not exercise a merchant integration. |
| [reCAPTCHA v2 (EveryDollar)][recaptcha] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 4 (challenge + `siteverify`) | N/A | 🔴 Capture ended before widget submitted a challenge response. | 🔴 Checkbox interaction yielded no solved token; login did not progress. |
| Sardine *(private repo)* | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 2/3 (SDK + server graph) | Not graded | 🟢 Decoded report sent by real SDK to a local receiver *(high-level architectural summary only in public atlas)*. | — *(private repo / local receiver only)* Receiver was local. |
| [Sift][sift] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (plaintext tracking pixel) | N/A | 🟢 Read device and browser fields from outgoing tracking request. | — *(no merchant verdict)* Collector returned 1×1 pixel; no `/v205/events` score observed. |
| [Socure][socure] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 4 (tenant-keyed SDK) | Unrated | — Inspected public SDK; tenant key required for live capture. | — *(API-key gated)* No tenant verdict available. |
| [Spider AF][spider] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 1 (plaintext beacon) | N/A | 🟢 Read browser and page fields in tracking request. | — *(tag gating only)* Response specified which advertising tags to fire. |
| [TrafficGuard][trafficguard] | [Click Fraud](dossiers/04-click-fraud-and-ad-verification.md) | Model 1 (plaintext JSON) | N/A | 🟢 Read submitted device report including explicit headless-browser flag. | — *(no merchant verdict)* Collector returned HTTP 200 for changed report. |

---

## Grading notes

- **1–2:** Simple encoding, single hash/calculation, or re-applying a previously verified chokepoint.
- **3–5:** Reconstructing a multi-step wire format, mapping an obfuscated client, or reproducing part of a proof.
- **6–8:** Substantial reconstruction of compiled code, a custom cipher, or a binary token format verified against captures or a local round trip.
- **9–10:** Running multiple interdependent obfuscated/VM layers together to reproduce the client's signed output.

**N/A** means the part examined required no cryptographic reconstruction. **Unrated** means a relevant component stayed opaque or inaccessible (disabled tenant, account gate, or unbroken outer cipher). **Not graded** means no numeric review score was recorded.

---

[tiktok]: https://github.com/JWally/dfp-redteam-tiktok-web/blob/42786bccc1789ea97e0fd4f39e32063601995c5a/TIKTOK_GNARLY_RUNNER_2026_10_26.md#L62-L74
[stytch]: https://github.com/JWally/dfp-redteam-stytch/blob/9418c90323f125463cdf2b4b866decc63d344a08/README.md#L15-L36
[stytch-scope]: https://github.com/JWally/dfp-redteam-stytch/blob/9418c90323f125463cdf2b4b866decc63d344a08/README.md#L99-L107
[verisoul]: https://github.com/JWally/dfp-redteam-verisoul/blob/d47cf1b82cf8c24246dbc2a38d7ab046594b5699/VERISOUL_WRITEUP_2026_10_25.md#L27-L38
[verisoul-trace]: https://github.com/JWally/dfp-redteam-verisoul/blob/d47cf1b82cf8c24246dbc2a38d7ab046594b5699/VERISOUL_DETECTION_TRACE_2026_12_03.md#L13-L30
[castle]: https://github.com/JWally/dfp-redteam-castle/blob/039514df28b9e86625b54d3da1fee3f9d832273c/CASTLE_XCOM_PRODUCTION_2026_11_02.md#L80-L102
[castle-limit]: https://github.com/JWally/dfp-redteam-castle/blob/039514df28b9e86625b54d3da1fee3f9d832273c/CASTLE_XCOM_PRODUCTION_2026_11_02.md#L96-L105
[forter]: https://github.com/JWally/dfp-redteam-forter/blob/96d1a1fbcb076ecc1a8cf189cbabe9d4f2d0dfe7/FORTER_DECRYPT_2026_11_01.md#L43-L60
[oscilar]: https://github.com/JWally/dfp-redteam-oscilar/blob/99095ab63125e5438a22518d91e7609d8391470a/OSCILAR_CRYPTO_DEEP_2026_10_25.md#L15-L31
[oscilar-scope]: https://github.com/JWally/dfp-redteam-oscilar/blob/99095ab63125e5438a22518d91e7609d8391470a/README.md#L97-L105
[arkose]: https://github.com/JWally/dfp-redteam-arkose/blob/1b6b42438cd4277e3a1e258c7c58cd0eab3377c9/README.md#L29-L43
[arkose-response]: https://github.com/JWally/dfp-redteam-arkose/blob/1b6b42438cd4277e3a1e258c7c58cd0eab3377c9/README.md#L106-L109
[clickguard]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L60-L75
[clickguard-label]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L144-L170
[clickguard-action]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L78-L90
[fingerprint]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PLAINTEXT_PAYLOAD_2026_11_01.md#L49-L70
[fingerprint-record]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/artifacts/plaintext/shipped-payload-plaintext.json
[fingerprint-scores]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PRO_LIVEKEY_2026_10_31.md#L65-L79
[human]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L80-L95
[human-block]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_ASSESSMENT_2026_10_31.md#L7-L21
[human-page]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L64-L69
[seon]: https://github.com/JWally/dfp-redteam-seon/blob/69871bb0fee0ee67977c17dde6d6105776ef5a0c/SEON_WRITEUP_2026_10_31.md#L115-L123
[akamai]: https://github.com/JWally/dfp-redteam-akamai-botmanager/blob/5e2b873f7faa89a1d2e9e2413d93d997ecea476c/README.md#L8-L28
[akamai-capture]: https://github.com/JWally/dfp-redteam-akamai-botmanager/blob/5e2b873f7faa89a1d2e9e2413d93d997ecea476c/AKAMAI_BOTMANAGER_2026_12_01.md#L67-L84
[datadome]: https://github.com/JWally/dfp-redteam-datadome/blob/e000a31f9dc3db6d140e742740af9ae59229c8f9/README.md#L71-L88
[datadome-response]: https://github.com/JWally/dfp-redteam-datadome/blob/e000a31f9dc3db6d140e742740af9ae59229c8f9/README.md#L90-L95
[kraken]: https://github.com/JWally/dfp-redteam-kraken/blob/f5f09981c817c2e1d1c3267db6ebccfa017c6c52/KRAKEN_POW_DEEP_2026_11_01.md#L80-L85
[riskified]: https://github.com/JWally/dfp-redteam-riskified/blob/3009df8913541c955653a211e48dcc7ba7ac4e97/RISKIFIED_ASSESSMENT_2026_11_01.md#L58-L68
[riskified-limit]: https://github.com/JWally/dfp-redteam-riskified/blob/3009df8913541c955653a211e48dcc7ba7ac4e97/RISKIFIED_ASSESSMENT_2026_11_01.md#L83-L91
[threatmetrix]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/README.md#L58-L68
[tmx-deployment]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/TMX_ALOYOGA_LIVE_2026_12_02.md#L96-L110
[tmx-comparison]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/THREATMETRIX_ASSESSMENT_2026_11_01.md#L107-L117
[cheq]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/README.md#L26-L33
[cheq-event]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/CHEQ_LIVE_2026_12_01.md#L76-L88
[cheq-comparison]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/CHEQ_LIVE_2026_12_01.md#L119-L127
[clearsale]: https://github.com/JWally/dfp-redteam-clearsale/blob/1ce6df38b972946477b633cf6f4c3016a1a9f275/CLEARSALE_BREAK_2026_11_02.md#L82-L108
[clearsale-response]: https://github.com/JWally/dfp-redteam-clearsale/blob/1ce6df38b972946477b633cf6f4c3016a1a9f275/CLEARSALE_BREAK_2026_11_02.md#L61-L66
[keyring]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/README.md#L5-L24
[keyring-send]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/OAK_LIVE_MITM_2026_12_01.md#L83-L88
[accertify]: https://github.com/JWally/dfp-redteam-accertify-inauth/blob/6e301ef30b2840863c1ec0fdb58d48a77fe2dc8e/README.md#L14-L29
[adscore]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L47-L57
[anura]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L13-L27
[binance]: https://github.com/JWally/dfp-redteam-binance/blob/b9d4a280924e44aab512cf99ec3cb60e46c5592b/BINANCE_ASSESSMENT_2026_10_31.md#L78-L88
[clickcease]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L55-L70
[clickpatrol]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L36-L45
[turnstile]: https://github.com/JWally/dfp-redteam-turnstile/blob/b06964e1b46794b9756938a0676a3771428bbac1/README.md#L46-L52
[turnstile-scope]: https://github.com/JWally/dfp-redteam-turnstile/blob/b06964e1b46794b9756938a0676a3771428bbac1/README.md#L56-L62
[coinbase]: https://github.com/JWally/dfp-redteam-coinbase/blob/83df2eebd2e90647e87261a2a420ae30f8da89af/COINBASE_ASSESSMENT_2026_10_31.md#L19-L36
[coinbase-scope]: https://github.com/JWally/dfp-redteam-coinbase/blob/83df2eebd2e90647e87261a2a420ae30f8da89af/COINBASE_ASSESSMENT_2026_10_31.md#L111-L118
[deduce]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L45-L55
[doubleverify]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L19-L34
[hcaptcha]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_ASSESSMENT_2026_10_31.md#L64-L85
[hcaptcha-run]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_CLEAN_LAUNCH_2026_10_31.md#L3-L12
[iovation]: https://github.com/JWally/dfp-redteam-iovation-truvalidate/blob/5792d21ebd5abc5ae4cc0bdfd6c24fa2b43e15ff/IOVATION_TRUVALIDATE_2026_12_01.md#L83-L92
[kasada]: https://github.com/JWally/dfp-redteam-kasada/blob/b1e6a96c4e2dd99b5d5c7c7b36fed2a6a64dbeaa/KASADA_DEEP_CT_MINT_2026_11_01.md#L61-L62
[kasada-wire]: https://github.com/JWally/dfp-redteam-kasada/blob/b1e6a96c4e2dd99b5d5c7c7b36fed2a6a64dbeaa/KASADA_MERCHANT_PASS_2026_10_31.md#L26-L45
[oicu]: https://github.com/JWally/dfp-redteam-keyring-oicu/blob/a0cbbaf43d95225033816ecf2525e02484aa474a/README.md#L7-L33
[oicu-wire]: https://github.com/JWally/dfp-redteam-keyring-oicu/blob/a0cbbaf43d95225033816ecf2525e02484aa474a/OICU_LIBRARY_MITM_2026_10_25.md#L22-L42
[oicu-profile]: https://github.com/JWally/dfp-redteam-keyring-oicu/blob/a0cbbaf43d95225033816ecf2525e02484aa474a/OICU_LIBRARY_MITM_2026_10_25.md#L109-L116
[kount]: https://github.com/JWally/dfp-redteam-kount/blob/d7f41009840c3d99bb661eaa047194974fed8a2c/KOUNT_BREAK_2026_11_02.md#L83-L91
[lunio]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L272-L276
[nyt]: https://github.com/JWally/dfp-redteam-nytimes/blob/c89abfed3711635e3122eb7b158577f69ecca32b/NYTIMES_ASSESSMENT_2026_10_31.md#L19-L33
[nofraud]: https://github.com/JWally/dfp-redteam-nofraud/blob/d1319cf4ee112d1a668b07f66443e61f7c174c85/NOFRAUD_BREAK_2026_11_02.md#L78-L86
[nofraud-response]: https://github.com/JWally/dfp-redteam-nofraud/blob/d1319cf4ee112d1a668b07f66443e61f7c174c85/NOFRAUD_BREAK_2026_11_02.md#L74-L86
[ravelin]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L10-L30
[recaptcha]: https://github.com/JWally/dfp-redteam-everydollar/blob/1e64839253e891996a8fbe7bd3004f5993038e8a/RECAPTCHA_DISSECTION_2026_10_31.md#L64-L73
[sift]: https://github.com/JWally/dfp-redteam-sift/blob/f73a4f7189de08d07ece8eecfa4ec7427daf990b/SIFT_LIVE_DEPLOYMENTS_2026_11_01.md#L37-L53
[socure]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L32-L43
[spider]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L72-L90
[trafficguard]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L29-L45
