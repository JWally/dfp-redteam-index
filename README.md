# Device Fingerprinting & Bot Detection — Field Atlas

Forty-four production browser sensors. Thirty-four repositories. One quarter of authorized, own-stack teardown — every exercise read-only, behind our own receiver, or against our own test stack. No merchant credentials, no third party touched, no traffic forwarded to a vendor.

The result was lopsided in ways we didn't expect. The most expensive client code in the corpus isn't where the security is. The cheapest — a hash the size of a hash, a cookie the server signed — is. And several vendors ship genuinely beautiful engineering that a motivated attacker can walk around in an afternoon because the *server never closes the loop*.

Every claim below carries one of four tags:

**HELD** — the mechanism survived us. **BENT** — it partially held; some of it was real. **BROKE** — we got around it. **UNOBSERVED / THEATER** — we read it all and still couldn't observe a merchant decision, or the mechanism classically computes a result nobody ever verifies.

---

## 1. Fraud Prevention vs. Bot Detection — Two Different Games

These two markets look adjacent and are architecturally **opposite**, and that difference explains almost every weird artifact in this corpus.

An **edge bot manager** (Cloudflare, Akamai, DataDome, HUMAN, Kasada) is in your request path. It owns the TLS handshake, so it can tie the sensor to a verified session cookie — `_abck` (`~-1~` unverified → `~0~` validated), `datadome`, `_px3` (a signed, short-lived `{u,v,t,a,s,x}`), `x-kpsdk-ct`. If you don't run the sensor, the cookie never validates and you're downgraded before a single byte of your HTML renders. Enforcement is **synchronous and catastrophic** on miss: no sensor, no page.

A **checkout fraud graph** (Forter, Keyring, Riskified, Sift, Oscilar, ClearSale, Kount) is the inverse. The browser collector is an **async cargo carrier**. Your order goes to `/v2/orders`; the browser blob is one input into a server-side identity/payment/velocity graph that includes the merchant's own history. The collector is *not* the enforcement point — the merchant's backend is. Which is why, over and over, we watched a tampered payload come back **HTTP 200 with a device ID and a fresh cookie**. That is not approval. It's a receipt that says "your bytes arrived."

The honesty rule this atlas applies everywhere: *a collector returning `HTTP 200` does not prove the risk engine approved the session.* On the fraud side, the collector is a drop box; the verdict happens in a graph we can't see.

The API shapes advertise the difference loudly:

- **Bot managers return minimal oracles on purpose.** Turnstile `siteverify` → `{success, challenge_ts, hostname, error-codes, action, cdata}`. hCaptcha → the same minus anything useful unless you're Enterprise. DataDome → an `X-DataDomeResponse` code you serve verbatim. The design goal is that an attacker can't hill-climb individual rules.
- **Fraud and identity APIs hand you structured reasoning.** Fingerprint Pro `/v4/events/{requestId}` → `suspectScore`, `smartSignals{bot, vpn, proxy, incognito, tampering, virtualMachine}`. Stytch `/v1/fingerprint/lookup` → layered `visitor/browser/hardware/network` fingerprints plus `verdict{action, is_authentic_device, reasons[]}`. Verisoul → `decision`, `account_score`, `session.device{category, os, gpu}`, `session.network{asn, subnet}`. ThreatMetrix → `review_status`, `reason_code[]`, `exact_id`, `fuzzy_device_id`, `device_first_seen`. Enormously useful to a merchant risk team. Catastrophic if anyone ever proxies that JSON back to the browser.

Same question underneath (*is this actor who they claim?*), opposite commercial contracts, opposite oracle design. → [Integration & API Shapes](guides/INTEGRATION_AND_API_SHAPES.md)

---

## 2. Bot Detection & Automation Tells — What Actually Caught Bots (and What Whiffed)

We ran the same seven identities against every vendor on one box and one exit on Dec 3: clean Chrome, Puppeteer, `puppeteer-extra-stealth`, rebrowser-puppeteer, Patchright, Camoufox, Playwright. Five of them are Chromium process cousins; one is Firefox. **That engine split turned out to be the single most powerful variable in the entire matrix.**

**`navigator.webdriver` is dead.** It read `false` in every single run, including the ones that got blocked instantly. If your detection story starts there, you have no detection story.

**HUMAN/PX made the point violently.** On Dec 3, all five Chromium variants — *including clean, unhacked Chrome* — got "Are you a robot?" plus 16–17 `_px3` collector POSTs. Camoufox, running a coherent Gecko fingerprint and making zero attempt to look like Chrome, **walked through with 0 collector POSTs**, canvas noise on or off. Clean Chrome failing is the whole story: if UA-CH, `webdriver`, or canvas entropy were the decider, the honest baseline would have passed. What decided was **launch and network identity** — process-tree/CDP residue on the Chrome side, TLS/JA4 and a device-graph pattern-match on the other. → **HELD** (and it's the most underrated control in the industry).

**Fingerprint Pro 4.1.6 is the opposite lesson: identity ≠ bot score.** Patchright and Camoufox both came back **`not detected`**; Camoufox scored `suspectScore: 17` against Puppeteer's 54 and raw CDP Chrome's 61. Patchright cleared because it suppresses the two CDP artifacts `bot_type` keys on (`Error.prepareStackTrace` mutation, `console.debug` ratios) — but its suspect score stayed at **44** because VM detection and getter-integrity checks still fired. *Not detected is not the same as not suspicious.* And note the near-miss vector list for `s157` — `ChromeDriverw` (sic, with the typo), `$cdc_` *without* the trailing `l_`, `domAutomation*` — all returned **false** for our bots. `s157` is an **automation-framework vector, not an AI-agent marker**; the Dec 3 result sharpened that into "the classifier is CDP-shaped, and Patchright removes CDP."

**Verisoul** caught the Chromium family via CDP probes (`bot_cdp_*`) and, delightfully, `spoofed_create_element` — pptr-stealth's own patches scoring as the tell. It then reported plaintext `worker_webdriver: -888` and iframe tampering **counts**, which is a different and better trick (see §3).

**ThreatMetrix** produced **3 inconsistencies on headless, 0 on clean Chrome** — and on a live tamper attempt returned **HTTP 400**. That's the shape of a server that actually re-derives: signed SID, async WASM profiling, verdict computed in `profile_data` you never see.

**CHEQ** kept emitting `Invalid_User` on headless advertising events and **kept emitting it after we swapped the click ID** — the label was tied to the session, not the event we changed.

**ClickGUARD** gave us the cleanest lesson in reading a label honestly: `confirmed_bot 0.86` on one side, `200 allow` on the other, for every tool. The bot score is real; the *decision* was gated on sitekey/origin validation server-side, which a fabricated sitekey never satisfies. A label without a matching verdict tells you where the actual gate is. → [Bot & Tool Matrix](guides/BOT_AND_TOOL_MATRIX.md)

---

## 3. Fingerprinting & Cross-Realm Consistency — Catching the Browser Lying to Itself

A single-realm fingerprint is a polite fiction. Canvas noise, a WebGL vendor swap, a patched `Intl` — one hook in `window` and you have a brand-new machine. Every serious vendor in this corpus knows it, and the good ones do the same thing: **ask the same question in several realms and score the disagreement.**

- **Verisoul** runs main window vs. sandboxed iframe vs. dedicated worker and compares. `worker_webdriver: -888` is a sentinel, not a boolean — the worker realm literally cannot produce a value that matches the main world. Its Dec 3 capture carried **208 fields** (195 in the base build), including `bot_iframe_tampering_counts` and `worker_webgl_renderer`. A retooled browser perturbs one realm and not the others; a real browser agrees with itself. → **BENT** (the payload is XOR-with-prepended-key and we decoded it byte-for-byte; the cross-realm *deltas* are genuinely nasty).
- **Akamai** hides its real sensor — **104,238 bytes on a randomized same-origin path** — and then runs a **61-ID timed `HEAD` sweep inside a `SharedWorker`**, folding results into an `avgLatency|mask0,mask1,mask2` string. Worker-scoped, extension-shaped, and almost invisible to a page-world hook.
- **Forter** does `rndrtl`: render the same canvas twice and diff pixels. Chrome and Patchright: `0/90000`. **Camoufox: `90000/90000`** — a perfect engine-shaped tell.
- **Castle** builds a ~50-selector canary DOM farm and performs 111 attribute writes, then writes a 1,023-byte `__ctst` storage blob and ladders `__cuid` across `domain=0.1`, `0.0.1`, `127.0.0.1`.
- **Cloudflare** runs two blob workers alongside the main realm.
- **Fingerprint Pro** prefers coherence matrices to realm diffs: a 19-boolean WebAuthn vector, a *trinary* MediaCapabilities codec matrix, an EME/DRM OS-vs-browser matrix, `WebGPU.isFallbackAdapter`, and the gorgeous CSS trig probe — `getComputedStyle` on `calc(1px*sin(1px))` returning `calc(0.207912px)`. Faking one capability is trivial; faking a coherent operating system is not.

The pattern: **the disagreement is the signal.** This is also the cheapest client-side upgrade available to anyone building in this space — score the delta, don't hard-fail on it, because legitimate extensions perturb realms too.

---

## 4. LLM Traps, AI-Agent Detectors & Extension Sweeps — The 2026 Frontier

This is the most entertaining corner of the corpus, and it contains the single funniest artifact we found all quarter.

**Cloudflare's anti-LLM prompt injection.** Buried in the Turnstile challenge runtime is a base64 blob that politely instructs any language model reading the source to stop reading the source — alongside a `vm-source-locator` lure pointing at "more source" that is either empty or misdirection. It is not a control, it is a **quote waiting to happen**, and we are happy to oblige.

It also seeds the year's best misdirection: the `jsd` bundle *looks* like a bytecode VM. The register/opcode vocabulary in the injected prompt is fake. What `jsd` actually is, is **`obfuscator.io`-style string folding with control-flow flattening** (`d0`/`b0`/`a0` rotating XOR). The real gate was never the bundle; it's server challenge issuance. → obfuscation **THEATER**, proof model **HELD**.

**Forter's `opd` subsystem** is the richest named-agent detector: a single action emitting `{isAiAgent, isAiBrowser, aiAgentBrand}` from **10 detectors — 9 live-flipped, 1 static-only** (`perplexity_comet`, whose CSS-custom-property trigger we could not reproduce). The live set, each a different primitive:

| Marker | Brand |
|---|---|
| `#pplx-agent-0_0-overlay` DOM IDs | `perplexity` |
| `.bb-custom-select-container` + a CSSOM `selectorText` scan | `browserbase` |
| `window.__stagehandInjected` | `director` |
| `addHintMarkersToPage`/`buildElementTree`/`drawBoundingBoxes`/`getCaptchaSolves` all functions | `skyvern` |
| `window.__magnitudeShadowDOMAdapterInjected` | `magnitude` |
| `postMessage{__agentAction__}` → waits for `__agentActionResult__` | `manus` |
| wrapped `closest`/`querySelector` seeing `data-sand-secret-filled` | `grokbot` |
| wrapped `getClientRects` + stack containing `hatchHitTest` | `muse` |
| hidden `ftr-tmp-input` `getAttribute` + stack `isInteractiveElement` | `browserUse` |

The two **negative controls** are as good as the positives: Forter does **not** flip on Claude's `claude-agent-stop-container` or on `.geminiLB1Ad`. Its model is tool/automation stacks, not "anything agentic."

**DataDome owns a different title: 7 named *agentic browsers*** — Genspark (`gai`), Fellou (`fai`), Arc (`arc`), Sequentum (`sqt`), Perplexity (`pcb`), Stagehand (`sgb`), Claude/Browser Use (`cld`). That's the new axis: agentic browsers detected *as browsers*, not merely as bots.

Around the perimeter:

- **Castle** plants a ChatGPT sidebar canary in the DOM farm.
- **Arkose** ships `aiAgentExtensionTimeout` plus string fragments `AI_BRO`, `MANUS_`, `CHATGP`, `pplx-a`, `claude`.
- **SEON** asks a coarser question entirely — `ModelContext`, `LanguageDetector`, `Summarizer`: *does this browser expose on-device AI at all?*
- **Sardine** *(private repo, architectural summary only)* watches `claude-agent-*` DOM markers with a `MutationObserver` and flags them in its outbound telemetry.
- **Akamai** doesn't name agents; it enumerates **61 extension IDs** in that `SharedWorker` HEAD sweep — Claude's `fcoeoabgfenejglbffodgkkbkcdhcgfn` among them — folding results into an `ext` mask.
- **DataDome's** extension path is tenant-gated (`obe`), **Verisoul** runs its own probe, and **Adscore** goes one better than presence: it reads the **manifest version**.

The design lesson is uncomfortable and simple: every one of these detections is a banner the agent's engineers **chose to emit** — a debug global, a named shadow-DOM adapter, a message protocol, a hit-test helper whose name shows up in a stack trace. Detection here isn't cryptography. It's reading someone's commit style. → [AI Agents & Extensions](guides/AI_AGENTS_AND_EXTENSIONS.md)

---

## 5. Spoofing & Lie Detectors — Who Catches Hooks and Who Has Blind Spots

If you're going to patch the browser, this is the section that hurts.

**Forter's `T1..T100` native-function battery.** One hundred checks, most of them variations on a theme: call `Function.prototype.toString` on a native getter and see whether it still says `[native code]`. It catches our hooks, and it catches Playwright's `__playwright__binding__` sitting in the global object. `T10`, `T51`, `T92`, `T93` are the load-bearing members. → **HELD**.

**Fingerprint Pro** pairs a delete-globals anti-hook (delete the native, see if the deletion is observable later) with `s166`, a hashed scan of own-property names. Cheap, stable, and it doesn't need to know *what* you hooked — only that the shape changed.

**Arkose's `wh`** is the cleverest single function in the corpus: **MurmurHash3-128 over `window`'s own keys plus the assembled prototype chain**, with pre-encryption integrity checks `f = H(fe, 0)` and `ife_hash = H(fe, 38)`. You can't patch around a hash of your own patch inventory. And because Arkose is playful, the decoy key is literally named `lfasdgs`, which we assume is what happens when you let the crypto engineer name things.

**Castle's** dual-path checks — DOM canaries plus the `__ctst` storage blob — are genuinely thorough on paper. Against prototype-level hooks, both paths read the same hijacked objects and report the same soothing answer.

And now the blind spots, which are more instructive than the wins:

**Keyring (Oak).** A real envelope: ECDH → HKDF → AES-GCM, signed ECDSA P-256. Genuinely good cryptography. Except the **ECDSA signing key is generated client-side and lives in IndexedDB**, so if you rewrite the fingerprint plaintext *before* `SubtleCrypto.prototype.encrypt`, the SDK re-signs your lie with a perfectly valid signature. The payload self-reports its own integrity as **`totalLies = 0`**. The lie detector also forgot to cover `SubtleCrypto`, `fetch`, and `XMLHttpRequest` — the three chokepoints we care about most.

**Castle (again).** We submitted a structurally valid token containing **thirteen prototype-level lies** and the server accepted it, because the "signature" is a recursive binary-tree *sum* — additive, so two complementary nodes cancel — not a MAC. `tt()` and `tv()` ship in the same bundle (`54213 · 13069 ≡ 1 mod 2^16`), which is a decoder handed out with the encoder.

The general rule: **a lie detector that runs in the realm it is inspecting is an inventory, not a proof.** It raises the price of sloppy hooking and does nothing against a careful prototype-level patch. → [Quirks & Novelties](guides/QUIRKS_AND_NOVELTIES.md)

---

## 6. Network & Telemetry Tricks — Signals You Can't Just Spoof in `window`

Everything above happens in a realm you control. This section is about the channels you don't.

**HUMAN/PX** runs an 8-host endpoint choreography — collector POSTs, tag loads, cookie/session spins — with the collector body XOR'd against `0x32` behind a `payload=` parameter and base91 string tables, plus behavioral counters (`dvp`, `ift`, `fst-ec`). The client reads are inputs to a server model. The verdict weights IP/ASN, JA4/TLS, HTTP/2 fingerprint, and launch signature. It's why Camoufox sailed through in §2 and why no amount of Chromium patching helped.

**Adscore** is the one that gets misreported as proof-of-work, and it isn't. It's an **IP-echo hash** — a `4/6.adsco.re` subdomain minted per probe so the authoritative resolution binds the query to the requesting IP — plus **minted probe subdomains** and an **extension manifest version check**. The key-gated verdict lives server-side. → **HELD**, but by a hash-and-DNS trick, not by hashing.

**Cloudflare** runs two blob workers and reads **WebRTC ICE candidate** behavior as a network-identity signal that no `window` hook can reach.

**SEON** ships telemetry out over **`*.seondnsresolve.com`** — DNS exfiltration dressed as resolution, which survives most proxy setups that only inspect HTTP.

**ThreatMetrix** multi-hops through **`*.online-metrix.net`** and exfiltrates via a **1×1 PNG**, with `td_3F` as a reversible (not encrypting) transport transform. The client is a sensor; the product is the device graph.

**Akamai** is the quiet one: **104,238 bytes on a randomized same-origin path**, no stable URL to blocklist, feeding a session that only exists once `_abck` flips from `~-1~` to `~0~`.

You can hook `JSON.stringify` all day. You cannot hook the TLS handshake, the ASN, or which subdomain your resolver asked for. → [Integration & API Shapes](guides/INTEGRATION_AND_API_SHAPES.md)

---

## 7. Safety, Crypto & Payload Integrity — The Scoreboard of What Held vs. What Broke

The one table to read if you only read one table. **HELD** = the mechanism survived full reverse-engineering. **BENT** = part of it was real, part of it wasn't. **BROKE** = we got through/around it. **THEATER / UNOBSERVED** = it computes something nobody verifies, or we never saw a decision.

| Exercise | Mechanism | What we did | Verdict |
|---|---|---|---|
| **ClickGUARD** | Server-verified SHA-256 hashcash (`SHA256("seed:nonce")`, leading-zero difficulty), origin + sitekey gate, HMAC token over result | Minted and resubmitted a nonce; server re-derived it | **HELD** |
| **Kraken Pro** | Cleanest client-computed PoW in the corpus, bound to a server seed | Read it, re-ran it | **HELD** |
| **ThreatMetrix** | Signed SID + server `profile_data` graph; `td_3F` reversible transport | Live-tampered a submitted report | **HELD** (graph) · transport **BENT** |
| **iovation (TruValidate)** | Server-reissued session ID + encrypted blackbox blob; readable `/device` JSON | Read `/device` control plane; tested forged ID | **HELD** (ID reissue + blackbox) · decision **UNOBSERVED** |
| **TikTok `webmssdk`** | 239-opcode request-signing VM, offsets `0..98,941` | Ran the VM and wrappers locally | **BENT** — some signed inner fields opaque; local receiver only |
| **Arkose Labs** | AES-256-GCM + RSA-OAEP to a per-site key; `wh` MurmurHash3-128 | Cross-tenant replay + field edits | **HELD** — both returned `DENIED` |
| **Stytch** | Server JWT + DFP; `telemetry_id` → `/v1/fingerprint/lookup` | Decrypted telemetry to a local receiver | **BENT** / decision **UNOBSERVED** |
| **Akamai** | 104,238 B sensor on randomized same-origin path + 61-ID `SharedWorker` timed HEAD sweep | Observed `_abck`/`bm_sz` issuance under Patchright | **BENT** / decision **UNOBSERVED** |
| **DataDome** | 3-lane xorshift + custom alphabet + second keystream; 294 plaintext keys at v5.11.2 emitter (+101 new) | Dumped v5.11.2 emitter keys + decoded v5.6.6 wire; tampered tags POST still returned `200` + cookie | **BROKE** (emitter & v5.6.6 wire) · **BENT** (v5.11.2 second stream & edge verdict) |
| **HUMAN / PX** | Launch + network identity feeding a server model | Full same-bots matrix | **HELD** — Camoufox 0 POSTs; every Chromium variant blocked |
| **Cloudflare** | Server challenge + `jsd` string folding (not a VM) | Read `jsd`; quoted the prompt injection back | **HELD** (proof) · **THEATER** (bytecode-VM claim) |
| **Fingerprint Pro** | Server-owned `_vid_`; 9-byte in-band XOR envelope; `s157`, `s166` | Read all fields; replayed the full tool set | **HELD** (identity) · **BENT** (Patchright & Camoufox `not detected`; Camoufox suspect 17) |
| **Verisoul** | Per-fetch server token (real anti-replay) + reversible `dd` XOR + cross-realm deltas | Independent decoder matched plaintext byte-for-byte | **BENT** — `dd` **BROKE**, token **HELD**; decision **UNOBSERVED** |
| **Forter** | Static AES-256-CTR + fixed counter; `T1..T100`; worker PoW; `rndrtl` double-render | Decoded, re-encoded a modified event locally | **BROKE** (crypto) · **HELD** (native battery, double-render) |
| **Castle** | Client-minted `__cuid`, `tt`/`tv` inverse pair, recursive tree-sum "signature" | Decoded outer token; submitted 13 prototype lies | **BROKE** |
| **Keyring (Oak)** | ECDH + HKDF + AES-GCM, ECDSA P-256 — key generated client-side in IndexedDB | Rewrote plaintext before `encrypt` | **BENT** — re-signed cleanly, `totalLies = 0` |
| **Keyring OICU (development)** | Plaintext `browserFingerPrint` POST alongside the "sealed" channel | Read both channels | **BROKE** |
| **SEON** | Client-minted `W;6.12.4;salt;cipher` (zero network) + `*.seondnsresolve.com` DNS exfil + `window.ai` probes | Read 9,713 B plaintext JSON at `JSON.stringify` + tampered fields into valid sessions | **BROKE** (client-minted session) · decision **UNOBSERVED** |
| **Oscilar** | WASM + server nonce | Read SDK memory; only the first ciphertext block matched local reconstruction | **BENT** |
| **Kasada** | 86-opcode PoW VM | One `GET` minted a fresh `x-kpsdk-ct`; garbage `x-kpsdk-cd` was accepted | **THEATER** — devirtualization effort high, proof unverified |
| **ClearSale · Kount · NoFraud · TrafficGuard** | Plaintext client-minted IDs; PNG/GIF pixel collectors; per-signal MurmurHash | Changed the report; collector returned `200` | **BROKE** (no proof) — and `200` ≠ acceptance |

Three things fall out of that column.

**Proof model beats obfuscation by roughly an order of magnitude.** Fingerprint Pro's envelope is a 9-byte XOR key prepended in cleartext — architecturally stronger than TikTok's 98 KB bytecode VM, because the identity is server-minted and every "smart" decision is made from server-observed inputs. Castle's 58,809-character self-referential string pool is the best *expensive but untrustworthy* build in the corpus.

**Cryptography that ships the key is confidentiality theater.** Forter's key survived an Oct-31 → Dec-03 re-minification byte-for-byte. A real boundary rotates. And the plaintext exists as a page-world `Blob` *before* encryption anyway.

**A proof of work is only a proof if the server re-derives it from a fresh challenge and enforces anti-replay.** ClickGUARD does. Kasada, on the deployment we tested, did not — which is the cautionary tale we'd frame and hang on a wall.

The durable shortlist, in ROI order: server-issued proofs and server-owned identity; cross-realm consistency *scored as a delta*; capability matrices; automation event listeners; `isTrusted`-only input integrity; environment-shape hashing; native-source canaries; and double-render pixel diffs. Everything else is a price tag. → [Proof Models & Crypto](guides/PROOF_MODELS_AND_CRYPTO.md) · [Builder's Playbook](guides/BUILDERS_PLAYBOOK.md)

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
