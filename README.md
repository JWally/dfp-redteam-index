# Fraud Prevention, Bot Detection & Device Fingerprinting — Field Atlas

Forty-four production browser sensors. Thirty-four repositories. One quarter of live teardowns — pulling apart how modern **fraud prevention** actually works under the hood, what held when we pushed on it, and what shattered in an afternoon.

The result was lopsided in ways we didn't expect. The most expensive client code in the corpus isn't where the security is. The cheapest — a network-bound signal, a server-signed cookie, a verified hash — is. And several vendors ship genuinely clever client engineering that an attacker can walk right around because *the server never closes the loop*.

### The stack this atlas maps

**Fraud prevention is the overarching game** — stopping automated abuse, credential stuffing, card testing, multi-accounting, and click/ad fraud. Everything in this corpus sits somewhere on the same vertical stack, ordered from hardest-to-fake at the top down to supporting signals below:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  OVERARCHING GOAL: FRAUD PREVENTION (Account · Checkout · Ad · Access)  │
├─────────────────────────────────────────────────────────────────────────┤
│  1. NETWORK & EDGE TELEMETRY  (highest leverage — outside `window`)     │
│     TLS/JA4 · HTTP/2 · IP/ASN · DNS/IP-echo · launch/network identity   │
├─────────────────────────────────────────────────────────────────────────┤
│  2. BOT DETECTION  (subset of fraud prevention)                         │
│     • Automation     — CDP, Playwright/Puppeteer/Patchright, AI agents  │
│     • Spoofing       — prototype hooks, native canaries, payload tamper │
│     • Anti-Detect    — Camoufox, cross-realm deltas, pixel/GPU tells    │
├─────────────────────────────────────────────────────────────────────────┤
│  3. FINGERPRINTING & DEVICE RE-IDENTIFICATION  (supporting layer)       │
│     Canvas/WebGL/Audio/CSS matrices · device graphs · session continuity│
├─────────────────────────────────────────────────────────────────────────┤
│  4. RE PREVENTION & PAYLOAD INTEGRITY ENFORCEMENT  (the client armor)   │
│     Obfuscation/VMs/anti-hook vs. crypto sealing & server verification  │
└─────────────────────────────────────────────────────────────────────────┘
```

Every verdict below uses four blunt tags: **HELD** (the mechanism survived us), **BENT** (part of it was real, part of it wasn't), **BROKE** (we read, rewrote, or walked around it), and **UNOBSERVED / THEATER** (it computes something nobody verifies, or the collector returned `HTTP 200` without exposing the downstream decision).

---

## 1. Fraud Prevention as the Umbrella — Where Every Vendor Sits in the Stack

Every vendor in this corpus is trying to answer some slice of the same fraud-prevention question (*is this session legitimate, automated, spoofed, or linked to prior abuse?*), but they sit at different layers of the stack — and that placement explains almost every weird result we observed:

- **Inline edge & network enforcers** (Cloudflare, Akamai, DataDome, HUMAN/PX, Kasada) sit at the top of the stack in the request path. Because they own the TLS handshake and HTTP edge, they bind network telemetry + bot checks directly to a verified session cookie — `_abck` (`~-1~` → `~0~`), `datadome`, `_px3` (signed short-lived `{u,v,t,a,s,x}`), `x-kpsdk-ct`. Miss the gate and you get a challenge or `403` before HTML renders.
- **Checkout & account fraud graphs** (Forter, Keyring, Riskified, Sift, Oscilar, ClearSale, Kount, Accertify) treat the browser sensor as an **async cargo carrier** feeding a server-side identity, payment, and velocity graph. The collector is a drop box, not the enforcement point — which is why tampered payloads routinely come back **`HTTP 200` with a fresh device ID or cookie**. *Honesty rule:* `HTTP 200` means your bytes arrived, not that the fraud model approved the order.
- **Device-identity & integrity layers** (Fingerprint Pro, Verisoul, Castle, ThreatMetrix, iovation, Stytch, SEON) bridge the two: they detect automation, spoofing, and anti-detect tooling in the browser and feed both a bot verdict and a returning-device graph back to the merchant backend.

Their **Server API shapes** advertise that split loudly:
- **Edge bot gates return minimal oracles on purpose.** Turnstile `siteverify` → `{success, challenge_ts, hostname, error-codes, action, cdata}`. DataDome → `X-DataDomeResponse` served verbatim. The goal is zero hill-climbing surface.
- **Fraud & identity APIs expose structured reasoning.** Fingerprint Pro `/v4/events/{requestId}` → `suspectScore`, `smartSignals{bot, vpn, proxy, incognito, tampering, virtualMachine}`. Stytch `/v1/fingerprint/lookup` → layered `visitor/browser/hardware/network` fingerprints + `verdict{action, is_authentic_device, reasons[]}`. Verisoul → `decision`, `account_score`, `session.device`, `session.network`. ThreatMetrix → `review_status`, `reason_code[]`, `exact_id`, `fuzzy_device_id`. SEON → `fraud_score`, `state`, `device_details`, `applied_rules`. Gold for server-side fraud ops; catastrophic if anyone ever proxies that JSON back to the browser. → [Integration & API Shapes](guides/INTEGRATION_AND_API_SHAPES.md)

---

## 2. Top of the Stack: Network & Edge Telemetry — Signals You Can't Spoof in `window`

Everything inside JavaScript runs in a realm the attacker controls. The strongest controls in the entire corpus live **above** the JS runtime — at TLS, HTTP/2, DNS, ASN, and process-launch boundaries:

- **HUMAN/PX** runs an 8-host endpoint choreography (collector body XOR'd against `0x32` with base91 string tables + behavioral counters `dvp`, `ift`, `fst-ec`), reads **`Server-Timing`** descriptions (`performance.getEntriesByName(...)[0].serverTiming`) as a server→client nonce echo, backs its press-and-hold captcha with a **WASM trajectory oracle**, and on Dec 3 enforced via **launch & network identity** (TLS/JA4, HTTP/2, IP/ASN, and Chromium process/CDP signature). Every Chromium build blocked; Camoufox walked right through with zero collector POSTs. → **HELD** (the most underrated control in the industry).
- **Adscore** routinely gets mislabeled as proof-of-work — it isn't. It's an **IP-echo hash** (`4/6.adsco.re` minted per probe so authoritative DNS resolution binds the query to the requesting IP) plus **minted probe subdomains** and an **extension manifest version check**, with a key-gated server verdict. → **HELD**.
- **Cloudflare** spawns two blob workers and reads **WebRTC ICE candidate** behavior as a network-identity probe unreachable by ordinary `window` hooks, paired with edge TLS/turnstile challenge issuance. → **HELD** (network/proof layer).
- **SEON** exfiltrates network/resolver telemetry over **`*.seondnsresolve.com`** — DNS resolution as an out-of-band fingerprint channel that slips past HTTP-only inspection proxies.
- **ThreatMetrix** multi-hops through **`*.online-metrix.net`** and exfiltrates via a **1×1 PNG**, pairing server-signed `CIS3SID` session state with async WASM profiling — live payload tampering returned **HTTP 400**. → **HELD** (server state) · **BENT** (`td_3F` transport).
- **Akamai** serves its real **104,238-byte sensor on a randomized same-origin path** (no stable URL to blocklist) and gates the session until `_abck` transitions from `~-1~` to `~0~`.

You can hook `JSON.stringify` all day. You cannot hook the TLS handshake, the ASN, or which subdomain your resolver asked for. → [Integration & API Shapes](guides/INTEGRATION_AND_API_SHAPES.md)

---

## 3. Bot Detection: Automation & Anti-Detect Browsers — What Caught Bots (and What Whiffed)

Down one layer from network telemetry sits **bot detection** — specifically catching **automation frameworks** (Puppeteer, Playwright, Patchright, rebrowser, stealth plugins) and **anti-detect browsers** (Camoufox and custom browser forks). On Dec 3 we ran the exact same seven browser identities from one box and one exit across live targets: clean Chrome, Puppeteer, `puppeteer-extra-stealth`, rebrowser-puppeteer, Patchright, Camoufox, and Playwright. **Five Chromium cousins vs. one Firefox fork — and that engine split exposed everything:**

- **`navigator.webdriver` is dead.** It read `false` in every single run, including the runs blocked instantly. Any bot detector anchored there is blind.
- **HUMAN/PX (automation + launch/network identity):** All five Chromium variants — *including clean Chrome* — hit "Are you a robot?" with 16–17 `_px3` collector POSTs, while Camoufox sailed through with **0 collector POSTs**, canvas noise on or off. → **HELD** on Chromium automation; **BENT** on clean Gecko anti-detect.
- **Fingerprint Pro 4.1.6 (`botd` vs. `suspectScore`):** Patchright and Camoufox both returned **`not detected`** (`Camoufox suspectScore: 17` vs. Puppeteer `54` and raw CDP Chrome `61`). Patchright cleared `botd` by suppressing the CDP artifacts `bot_type` keys on (`Error.prepareStackTrace` mutation, `console.debug` timing), yet kept `suspectScore: 44` because VM and getter-integrity checks still fired. And `s157` (`ChromeDriverw` with the typo, `$cdc_` without trailing `l_`, `domAutomation*`) is an **automation-framework vector, not an AI-agent marker** — all `false` for modern stealth tools. *Not detected is not the same as not suspicious.*
- **Verisoul:** Caught Chromium automation via `bot_cdp_*` and caught `puppeteer-extra-stealth`'s own patches via **`spoofed_create_element`** — the stealth plugin literally announced itself.
- **Forter (anti-detect pixel tell):** `rndrtl` renders the exact same canvas twice and diffs pixels. Chrome and Patchright: **`0/90000`**. Camoufox with canvas noise: **`90000/90000`** — a surgical anti-detect tell that costs ~2 ms. → **HELD**.
- **ThreatMetrix:** Reported **3 inconsistencies on headless Chrome vs. 0 on clean Chrome**, and rejected live tampering with **HTTP 400**.
- **CHEQ:** Emitted `Invalid_User` on headless ad events and **kept emitting it even after we swapped the click ID** — session-bound, not click-ID-bound.
- **ClickGUARD:** Returned `confirmed_bot 0.86` paired with `200 allow` under an unvalidated sitekey — the bot classifier fired, while enforcement waited on server-side sitekey/origin validation. → [Bot & Tool Matrix](guides/BOT_AND_TOOL_MATRIX.md)

---

## 4. Bot Detection: Spoofing & Lie Detectors — Who Catches Hooks and Who Has Blind Spots

Once an attacker stops running stock Playwright and starts patching APIs directly, the fight shifts to **spoofing & lie detection** — catching hooked getters, modified prototypes, and fabricated telemetry before it hits the wire:

- **Forter's `T1..T100` native-function battery:** One hundred integrity probes testing `Function.prototype.toString` and native invariants across browser APIs. Catches sloppy hooks and Playwright's `__playwright__binding__`; `T10`, `T51`, `T92`, `T93` do the heavy lifting. → **HELD**.
- **Fingerprint Pro:** Pairs a **delete-globals anti-hook** (delete a native and check whether it stays gone/observable) with **`s166`**, a hashed scan of own-property names — detects shape perturbation without needing to know what you hooked. → **HELD**.
- **Arkose's `wh`:** **MurmurHash3-128 over `window`'s own keys plus the assembled prototype chain**, cross-checked with pre-encryption hashes `f = H(fe, 0)` and `ife_hash = H(fe, 38)`. Plus a decoy key literally named **`lfasdgs`**. → **HELD**.
- **Castle's dual-path checks & blind spots:** Builds a ~50-selector canary DOM farm (111 attribute writes), a 1,023-byte `__ctst` storage canary, and ladders `__cuid` across cookie domains — thorough against naïve overrides, yet prototype-level hooks satisfy both paths simultaneously. Worse, Castle's token "signature" is an **additive binary-tree checksum** (two complementary edits cancel) and ships its own inverse decoder `tv()` right beside `tt()` (`54213 · 13069 ≡ 1 mod 2^16`). We shipped **13 prototype-level lies** in a structurally valid token. → **BROKE**.
- **Keyring (Oak)'s `totalLies = 0` blind spot:** Uses genuine ECDH → HKDF → AES-GCM encryption plus ECDSA P-256 signing — except the **ECDSA key is generated client-side in IndexedDB**, and its lie detector checks a fixed prototype list that **omits `SubtleCrypto`, `fetch`, and `XMLHttpRequest`**. Rewrite the ~3.8 KB JSON plaintext at `SubtleCrypto.prototype.encrypt`, let the SDK re-seal and re-sign your lie, and it ships cleanly with `totalLies = 0`. → **BENT** (real envelope, broken provenance).

The rule: **a lie detector running inside the realm it inspects raises the bar against sloppy hooks, but it is an inventory — never a cryptographic proof.** → [Quirks & Novelties](guides/QUIRKS_AND_NOVELTIES.md)

---

## 5. LLM Traps, AI-Agent Detectors & Extension Sweeps — The 2026 Frontier

This is the newest front of bot detection — and the most entertaining corner of the entire corpus:

**Cloudflare's anti-LLM prompt injection.** Buried inside Turnstile's challenge runtime is a base64 blob politely instructing any LLM reading the bundle to stop analyzing it, paired with a fake `vm-source-locator` lure. It's also the year's best misdirection: `jsd` *looks* like a bytecode VM, and the prompt uses register/opcode vocabulary to sell the illusion. In reality `jsd` is **`obfuscator.io`-style string folding + control-flow flattening** (`d0`/`b0`/`a0` rotating XOR — 1,701 / 1,533 / 210 strings), NOT a bytecode VM. The real defense was always server challenge issuance. → obfuscation **THEATER**, proof model **HELD**.

**CHEQ (`melio-engine-47f20c4e.js`) — the sleeper #1 overall AI-agent, Electron & captcha-solver detector (14+ targets hidden behind single-byte XOR).** Decoding all **68** `*.On(str, k)` single-byte XOR strings inside CHEQ's click-fraud tag blew up our original leaderboard. Hidden inside a 161 KB ad-fraud bundle are explicit detectors for **OpenAI Codex / ChatGPT Atlas** (`codex-browser-sidebar-comments-root`, `codex-agent-overlay-root`, and `document.oai.annotation.{request, registerControls, registerSurface}`), **Electron-based AI browsers** (`-electron-corner-smoothing: 37%` vs. `definitely-not-valid` + `webview.getWebContentsId`), **Opera Browser Operator** (`browser-operator-animation` + `-opera-shader`), **Nanobrowser** (`chrome-extension://imbddededgmcgfhfpcjmijokokekbkal/icon-32.png`), **Claude for Chrome** (`chrome-extension://fcoeoabgfenejglbffodgkkbkcdhcgfn`), **Google Docs Offline absence** (`ghbmnnjooekpmoecnnnilnnbdlolhkhi`), **Stagehand v1–v3** (`__stagehandV3__`, `__stagehandLocatorScripts`, `waitForDomSettle`), **Manus** (`manus-action-mask-host`), **Perplexity Comet** (`[id^="pplx-agent"]`), **Genspark**, **Muse/Hatch** (a self-deleting 10-second `elementFromPoint` wrapper regex-matching `deepestHitAt` in `Error.stack`!), **Instinct-Fill**, **Playwright MCP** (`__playwright_snapshot_streamer`, `playwright-highlight-container`), **W3C WebMCP** (`ModelContext` + `WebMCPEvent` + `LanguageModel`), **and CapMonster / captcha-solver interceptors** (`__cmRecaptcha2InterceptorInstalled`, `grecaptcha` descriptor check, `initGeetest4`). → [Deep Bundle Teardowns](guides/DEEP_BUNDLE_TEARDOWNS.md)

**Forter's `opd` subsystem** holds the cleanest live-proven named-agent catalog (**10 detectors — 9 live-flipped, 1 static-only** `perplexity_comet`), emitting `{isAiAgent, isAiBrowser, aiAgentBrand}` via nine distinct browser primitives:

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

Negative controls held cleanly too: Forter did **not** flip on Claude's `claude-agent-stop-container` or `.geminiLB1Ad`.

**DataDome holds the widest named *agentic-browser* list (7 targets):** Genspark (`gai`), Fellou (`fai`), Arc (`arc`), Sequentum (`sqt`), Perplexity (`pcb`), Stagehand (`sgb`), and Claude/Browser Use (`cld`) — treating agentic browsers as a first-class browser category.

Around the perimeter:
- **Akamai** doesn't name agents — it quietly runs a **61-ID timed `HEAD` extension sweep inside a `SharedWorker`** (Claude's `fcoeoabgfenejglbffodgkkbkcdhcgfn` included), folding results into `avgLatency|mask0,mask1,mask2`.
- **DoubleVerify & SEON also probe WebMCP (`ModelContext`):** DoubleVerify (`dv-measurements11498.js` / `11166.js`) captures **both** declarative WebMCP HTML tools (`querySelectorAll("[toolname]").length` → **`dvpf_wmhec`**) and imperative WebMCP registered tools (`navigator.modelContext.getTools().then(t => t.length)` → **`dvpf_wmtc`**) alongside `__generateAccessibilityTree`; SEON probes **`ModelContext`** right next to `LanguageDetector`/`Summarizer` and lists `com.openai.chat` in its mobile catalog.
- **Verisoul's extension inversion:** Hardcodes a `HEAD` probe to **Google Docs Offline** (`chrome-extension://ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js`) next to `not_chrome_desktop`/`antiDetectChrome` — flagging the *absence* of Chrome's preinstalled default extension as a stripped/anti-detect tell.
- **Castle** actively queries `chatgpt-sidebar` / `sidebarr-app`; **Arkose** ships `.agto` (`aiAgentExtensionTimeout`) + fragments (`AI_BRO`, `MANUS_`, `CHATGP`, `pplx-a`, `claude`); **CHEQ** probes `chrome-extension://` via synchronous XHR; **Marlin** *(private repo, architectural summary only)* watches `claude-agent-*` DOM markers with a `MutationObserver`.
- **DataDome** probes `chrome-extension://oojibhnkahnabembdeoicblilpbfmnhg/icon.0024de64.png` (`obe`), and **Adscore** goes one step further — reading the **exact manifest version**. → [AI Agents & Extensions](guides/AI_AGENTS_AND_EXTENSIONS.md)

---

## 6. Fingerprinting & Device Re-Identification — Supporting Signal, Not Standalone Proof

At the bottom of the fraud-prevention stack sits **fingerprinting and device re-identification** — answering *"have we seen this machine before?"* rather than *"is this a bot?"*

A single-realm fingerprint (one canvas hash, one WebGL string, one timezone in `window`) is trivial to spoof or rotate on every load. Where fingerprinting still earns its keep inside a fraud graph is when vendors turn it from a static hash into a **consistency check across realms and hardware capabilities**:

- **Verisoul** pits the main window against a sandboxed iframe and a dedicated `Worker` (`worker_webdriver: -888`, `worker_webgl_renderer`, `bot_iframe_tampering_counts` across 195–208 fields). A patched browser perturbs one realm and forgets the others; a real browser agrees with itself. → **BENT** (`dd` XOR decoded byte-for-byte; cross-realm deltas are sharp).
- **Fingerprint Pro** replaces fragile single hashes with **coherence matrices**: a 19-boolean WebAuthn vector, a trinary MediaCapabilities codec matrix, an EME/DRM OS-vs-browser matrix, `WebGPU.isFallbackAdapter`, and a CSS trig probe (`getComputedStyle` on `calc(1px*sin(1px))` → `calc(0.207912px)`). Faking one property is trivial; faking a coherent OS/GPU/codec stack is expensive.
- **DataDome** salts long device hashes per session so third parties can't correlate them across visits without DataDome's server-side salt table.

The lesson: **treat fingerprinting as an advisory input into a server-side fraud graph — never as a client-minted trust boundary.** Score cross-realm *disagreement* as a high-signal spoofing indicator, and let network telemetry + server history carry the real enforcement weight.

---

## 7. RE Prevention & Payload Integrity Enforcement — How Hard They Were to Break (and What Held)

These two defenses get conflated constantly and behave completely differently under pressure:

- **RE Prevention** is how painful the vendor makes reverse-engineering the client bundle — bytecode VMs, control-flow flattening, string tables, anti-hook traps, delete-globals, anti-LLM misdirection. That is our **RE Difficulty (1–10)** score (`1–2` = trivial encoding/hook chokepoint; `3–5` = multi-step wire codec or obfuscated client; `6–8` = compiled/custom cipher or binary token reconstruction; `9–10` = interdependent multi-layer VM execution).
- **Payload Integrity Enforcement** is whether the server actually catches or rejects a tampered/forged payload once you get past the client armor.

Putting **RE Difficulty** right beside **Payload Integrity Enforcement** produces the single most revealing table in this atlas — sorted from hardest reverse-engineering at the top down to opaque/unbroken and plaintext targets:

| Vendor / Exercise | RE Difficulty (1–10) | RE Prevention (client armor) | Payload Integrity Enforcement (what happened when we pushed) | Verdict |
|---|---:|---|---|---|
| **TikTok `webmssdk`** | **9 / 10** | 239-opcode custom signing VM (offsets `0..98,941`) + 1,913-string table | Ran full VM locally to mint fresh `X-Gnarly` per request; some inner signed fields stayed opaque (local receiver only) | **BENT** (hardest RE in corpus) |
| **Stytch** | **8 / 10** | Compiled client + encrypted telemetry envelope | Decrypted outbound telemetry to local receiver; server JWT + `/v1/fingerprint/lookup` verdict unobserved | **BENT** (RE) · **UNOBSERVED** (verdict) |
| **Verisoul** | **8 / 10** | Custom obfuscated SDK + multi-realm probes | Independent decoder matched `dd` XOR plaintext byte-for-byte; per-fetch server session token held for anti-replay | **BENT** (`dd` **BROKE**, token **HELD**) |
| **Castle** | **7 / 10** | 58,809-char self-referential string pool + binary token packing | **Ships its own decryptor `tv()` beside `tt()`**; additive binary-tree "signature" let us submit **13 prototype lies** cleanly | **BROKE** (high RE tax, broken integrity) |
| **Forter** | **7 / 10** | Static AES-256-CTR + `T1..T100` native battery + worker PoW | Key hardcoded across Oct 31 → Dec 3 builds; decoded & re-encoded modified event locally (`T1..T100` & `rndrtl` held) | **BROKE** (crypto) · **HELD** (native/pixel tells) |
| **Oscilar** | **7 / 10** | WASM cipher + server-issued nonce | Read full plaintext in SDK memory; only first ciphertext block matched local reconstruction (local receiver only) | **BENT** |
| **Arkose Labs** | **5 / 10** | AES-256-GCM + RSA-OAEP per-site key + `wh` MurmurHash3-128 + `lfasdgs` decoy | Read full pre-encryption record across 47 variations; cross-tenant replay & tampered requests returned `DENIED ACCESS` | **HELD** (enforcement) · **BENT** (client read) |
| **ClickGUARD** | **5 / 10** | 31 KB challenge + SHA-256 hashcash (`SHA256("seed:nonce")`) | Re-verified PoW locally; server re-derived nonces + gated decision on origin/sitekey + HMAC token | **HELD** |
| **Fingerprint Pro** | **4 / 10** | Delete-globals anti-hook + `s166` property hash + 9-byte in-band XOR | Read all 153–208 fields at final encoder; server owns `_vid_` & `suspectScore` (moved `37 → 51`), though Patchright/Camoufox read `not detected` | **HELD** (identity) · **BENT** (wire & `botd`) |
| **HUMAN / PX** | **4 / 10** | `0x32` XOR body + base91 string tables + WASM captcha + `Server-Timing` echo | Identified ~75/189 signals (incl. plaintext `isAutomatedWithCDP`/`isSequentum`); enforcement sat in launch/network identity (all Chromium blocked; Camoufox 0 POSTs) | **HELD** (network/WASM) · **BENT** (wire) |
| **SEON** | **4 / 10** | `_0x` obfuscation (2,857 strings) + custom non-WebCrypto cipher | Read complete 9,713 B JSON at `JSON.stringify` + tampered fields into valid zero-network `W;6.12.4` sessions | **BROKE** (client-minted session) |
| **Akamai** | **3 / 10** | 104,238 B sensor on randomized same-origin path + `SharedWorker` 61-ID sweep | Read full sensor plaintext before seal + captured POST; edge `_abck`/`bm_sz` gating not tested on protected action | **BENT** (read) · **UNOBSERVED** (edge action) |
| **DataDome** | **3 / 10** | 3-lane xorshift + custom alphabet + sandboxed motion-sensor iframe (`accelerometer`/`gyroscope`) | Decoded v5.6.6 wire + dumped **294 plaintext keys** at v5.11.2 emitter (+101 new); tampered tags POST returned `200` + cookie (v5.11.2 second wire stream partial) | **BROKE** (emitter/v5.6.6) · **BENT** (v5.11.2/edge) |
| **Kraken Pro** | **3 / 10** | Minimal client, server-issued PoW seed | Reconstructed proof format cleanly on synthetic challenges; server verifies fresh work | **HELD** |
| **ThreatMetrix** | **3 / 10** | Multi-hop `*.online-metrix.net` + WASM + reversible `td_3F` | Decoded local beacon (`td_3F` reversible) & live profile structure; **live tamper returned HTTP 400** (server-signed `CIS3SID`) | **HELD** (server tamper reject) · **BENT** (transport) |
| **CHEQ** | **2 / 10** | Opaque monitoring token + analytics event | Read IDs & analytics event; classifier kept emitting `Invalid_User` even after device ID swap | **HELD** (session label) · **BENT** (analytics read) |
| **Keyring (Oak)** | **2 / 10** | Real ECDH + HKDF + AES-GCM + ECDSA P-256 (client-owned key in IndexedDB) | Hooked `SubtleCrypto.prototype.encrypt`, rewrote JSON, SDK re-sealed & re-signed cleanly with `totalLies = 0` → collector `200` | **BENT** (crypto real, provenance **BROKE**) |
| **Accertify · ClearSale** | **1–2 / 10** | Light encoding / renderer hash | Decoded full device reports; collector returned `HTTP 200` on tampered submissions (merchant verdict unobserved) | **BROKE** (client integrity) |
| **Kasada** | **N/A** *(VM bypassed)* | **86-opcode `Proxy`-dispatched PoW VM** (`new Proxy([fn,…])`, self-spoofing `[native code]`, XHR + `sendBeacon`) | **1 bare `GET` minted fresh `x-kpsdk-ct`, and garbage `x-kpsdk-cd` was accepted with `200`** on tested deployment | **THEATER** (high RE armor, unverified proof) |
| **Cloudflare Turnstile** | **N/A** *(opaque wire)* | Closed Shadow Root + `Reflect.get` native audit + `obfuscator.io` CFF + anti-LLM prompt injection | Unpacked `jsd` (proved NOT a bytecode VM); challenge wire exchange stayed opaque & server-issued proof held | **HELD** (proof) · **THEATER** (VM illusion) |
| **hCaptcha · iovation** | **Unrated** *(opaque wire)* | `Proxy`-trapped WASM import table (`hsw.js`) / `wdp-snare-5.2.2.js` + `MessageChannel` iframe re-exec (`iovation`) | `hCaptcha` challenge & `iovation` wire blob stayed unbroken (`iovation` snare source readable + forged session IDs reissued server-side) | **HELD** (wire envelope & server ID reissue) |
| **Binance (AWS WAF)** | **N/A** *(deep pass)* | 674 KB `awswaf-challenge.js` multi-worker SHA-256 hashcash PoW + `bodyEncryptObfuscate` + behavioral cycles | Static RE uncovered full hashcash PoW (`hashcashSha2`) + auto-refreshing token fronting Binance's client fingerprint | **HELD** (WAF PoW layer) · **UNOBSERVED** (live bypass) |
| **Adscore** | **N/A** *(network)* | Minted probe subdomains + IP-echo hash + extension version probe | Captured IP-echo & network probes; key-gated verdict & full scoring payload stayed server-side | **HELD** |
| **Kount · NoFraud · Sift · TrafficGuard · Keyring OICU** | **N/A** *(plaintext)* | Plaintext JSON / pixel beacons / dev plaintext mirror (`OICU`) | Trivial full read & tamper; collectors returned `200`/`204`/1×1 pixel (OICU stored tampered flag with `0` inconsistencies) | **BROKE** (zero client integrity) |

Three sharp lessons jump straight off that scoreboard:

1. **RE Difficulty does NOT equal Payload Integrity Enforcement.** Castle (`7/10`) and Kasada (86-opcode VM) burned huge engineering budgets on client armor while failing the integrity check on the server. Meanwhile ThreatMetrix (`3/10`), ClickGUARD (`5/10`), and Adscore (network probes) held because **the server enforced state and re-verified work**.
2. **Cryptography that ships the key — or lets the client own the signing key — is theater.** Forter's static AES-256-CTR key survived an Oct 31 → Dec 3 re-minification byte-for-byte. Keyring Oak used textbook ECDH+HKDF+AES-GCM+ECDSA, but let the client own the signing key and left `SubtleCrypto.prototype.encrypt` outside its lie detector (`2/10` RE effort to rewrite & re-sign with `totalLies = 0`).
3. **A proof of work only exists if the server binds it to a fresh challenge and rejects garbage.** ClickGUARD and Kraken Pro do. Kasada, on the deployment we tested, did not — the cautionary tale we'd frame and hang on a wall.

The durable shortlist, in ROI order: network/TLS/DNS telemetry; server-issued proofs and server-owned identity; cross-realm consistency *scored as a delta*; OS capability matrices; native-source canaries (`T1..T100`, `wh`, `s166`); `isTrusted`-only input integrity; and double-render pixel diffs (`rndrtl`). Everything else is an obfuscation tax. → [Proof Models & Crypto](guides/PROOF_MODELS_AND_CRYPTO.md) · [Builder's Playbook](guides/BUILDERS_PLAYBOOK.md)

---

## Start Here: 7 Cross-Vendor Guides

Rather than hunting through 34 repositories for patterns, start with the cross-cutting guides:

| Guide | What it covers |
|---|---|
| **[Proof Models & Crypto](guides/PROOF_MODELS_AND_CRYPTO.md)** | The four trust models (Client-Minted Plaintext → Client-Minted Reversible → Client-Sealed Crypto → Server-Issued Proof), complete cipher/hash/VM table across all vendors, and where obfuscation actually pays off vs. where it's theater. |
| **[Integration & API Shapes](guides/INTEGRATION_AND_API_SHAPES.md)** | The 4 integration topologies (Edge Gate, Token-Relay, Async Collector, Challenge Widget), a master Server API surface matrix across 15+ major vendors, and what to expose vs. intentionally withhold in a risk API. |
| **[Bot & Tool Matrix](guides/BOT_AND_TOOL_MATRIX.md)** | Live head-to-head results across clean Chrome, Puppeteer, Playwright, stealth plugins, rebrowser, Patchright, and Camoufox — explaining *why* each tool passed or failed on each vendor. (Companion to [Bot detection results](BOT_DETECTION_RANKING_2026_12_02.md).) |
| **[AI Agents & Extensions](guides/AI_AGENTS_AND_EXTENSIONS.md)** | Complete teardown of 2026 AI-agent detectors (CHEQ's 14+ decoded targets incl. OpenAI Codex/Atlas, Opera Operator, Electron, Nanobrowser & WebMCP; Forter's 10-detector `opd`; DataDome's 7 agentic browsers; DoubleVerify's declarative+imperative WebMCP; Castle; Arkose; SEON) and browser-extension sweeps (Akamai's 61-ID `SharedWorker`, CHEQ, DataDome `obe`, Verisoul Google Docs Offline inversion, Adscore). |
| **[Quirks & Novelties](guides/QUIRKS_AND_NOVELTIES.md)** | The complete field guide to **100+ weird, clever, and broken tricks** across the corpus — Cloudflare's anti-LLM prompt injection, CHEQ's `-electron-corner-smoothing` & self-deleting `deepestHitAt` trap, Castle's 50-selector canary DOM farm, Forter's `T1..T100`, Fingerprint Pro's delete-globals anti-hook, Arkose's `lfasdgs` decoy, and more. |
| **[Deep Bundle Teardowns](guides/DEEP_BUNDLE_TEARDOWNS.md)** | Unpacked symbol-level static RE of **15 heavyweight local JS/WASM bundles** (100 KB): CHEQ's 68 decoded XOR strings, AWS WAF's multi-worker SHA-256 PoW (`binance`), hCaptcha's 977-fn / 190-import `Proxy`-trapped WASM (`hsw.js`), Oscilar's 325 KB AssemblyScript WASM (196 exports), iovation's 129 tags + `wdp-msg-01` iframe re-exec, Socure's 27 `*Sensor` classes, DoubleVerify WebMCP + GeoEdge `grumi.js`, ClearSale's `0x3af` bitmask, Riskified `is_pan`, Sift/NoFraud, reCAPTCHA v2, ThreatMetrix, Coinbase/Kraken, ClickFraud/Oraami, and HUMAN/PX + Kasada. |
| **[Builder's Playbook](guides/BUILDERS_PLAYBOOK.md)** | Ranked by ROI: exact techniques worth copying, proven anti-patterns to avoid, a reference architecture checklist, and honest measurement gaps. |

---

## The 5 Category Dossiers

Every vendor exercise is analyzed in depth — architecture, wire format, integration/API shape, how we took it apart, signals & tells, quirks, strengths/weaknesses, and scope caveats — grouped by what the product is actually built to do:

| Dossier | Vendors covered | Core architectural pattern |
|---|---|---|
| **[01 · Bot Managers & Challenges](dossiers/01-bot-managers-and-challenges.md)** | Akamai Bot Manager, Arkose Labs, Cloudflare Turnstile / Managed Challenge, DataDome, HUMAN / PX, Kasada, hCaptcha | Inline edge gates & challenge widgets; server-issued cookies/tokens (`_abck`, `datadome`, `_px3`, `x-kpsdk-ct`); heaviest obfuscation and network/TLS coupling. |
| **[02 · Device Identity & Integrity](dossiers/02-device-identity-and-integrity.md)** | Fingerprint Pro, Verisoul, Castle, ThreatMetrix, iovation (TruValidate), Stytch, SEON | Merchant-backend token relay; rich cross-session device graphs; highest density of cross-realm checks, lie detectors, and transparent Server APIs. |
| **[03 · Ecommerce Fraud & Risk](dossiers/03-ecommerce-fraud-and-risk.md)** | Forter, Keyring (Oak), Keyring OICU (dev), Oscilar, Accertify InAuth, Riskified, Sift, ClearSale, Kount, NoFraud, Deduce, Ravelin, Socure, Marlin *(private summary)* | Checkout/order-lifecycle async collectors; browser signal is one input to a server-side identity/payment/velocity graph; widest gap between client crypto and actual provenance. |
| **[04 · Click-Fraud & Ad Verification](dossiers/04-click-fraud-and-ad-verification.md)** | ClickGUARD, Adscore, CHEQ, DoubleVerify, TrafficGuard, ClickCease, Spider AF, ClickPatrol, Anura, Lunio | Tag/pixel collectors with two surprising standouts: ClickGUARD's properly verified PoW and Adscore's IP-echo hash + minted probe subdomains + extension version checks. |
| **[05 · In-House Platform Stacks](dossiers/05-in-house-platform-stacks.md)** | TikTok Web, Kraken Pro, EveryDollar (reCAPTCHA v2), New York Times (DataDome), Binance, Coinbase | First-party request signing and challenge integrations — spanning the corpus's hardest VM (`TikTok webmssdk`, grade 9) and cleanest client-computed PoW (`Kraken Pro`). |

---

## Exercise Index

The master table covers all **44 exercises** across **34 repositories** (updated with the December 3 deep passes and cross-validation audit). The **RE Difficulty (1–10)** column scores how hard the client encodings, cryptography, obfuscation, and proof code were to reverse-engineer and break (`N/A` = plaintext/no crypto reconstruction needed; `Unrated` = stayed opaque or inaccessible; `Not graded` = no numeric grade on record). Numeric scores run hardest first; ties and non-numeric entries are alphabetical. See [Grading notes](#grading-notes).

- **Payload:** 🟢 Read full report from captured request or traced final plaintext to that request · 🟡 Partial decode, subset of versions, or local record without matching live request · 🔴 Capture/decode attempted, payload stayed opaque · — Not captured/in scope.
- **Decision:** 🟢 Observed protected-page access or final verdict change · 🟡 Observed score, anomaly count, or challenge-step shift · 🔴 Tested for approval and remained blocked/denied · — Verdict not observed *(exact reason tagged in parentheses)*.

> **Honesty rule:** A collector returning `HTTP 200`, setting a cookie, or returning a device ID does **not** prove the risk engine approved the session.

| Exercise | Category | Proof Model | RE Difficulty (1–10) | Could we read the outbound payload? | Did we get approval or influence a decision? |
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
| Marlin *(private repo)* | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 2/3 (SDK + server graph) | Not graded | 🟢 Decoded report sent by real SDK to a local receiver *(high-level architectural summary only in public atlas)*. | — *(private repo / local receiver only)* Receiver was local. |
| [New York Times (DataDome integration)][nyt] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 4 (DataDome edge) | N/A | — Site-access study did not capture DataDome payload. | 🟢 Automated visit got HTTP 403; clean Chrome loaded the same page. Subscriber access untested. |
| [NoFraud][nofraud] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (plaintext JSON) | N/A | 🟢 Read outgoing device JSON including hashes of browser measurements. | — *(no merchant verdict)* Collector issued a new ID; merchant verdict unobserved. [Response][nofraud-response] |
| [Ravelin][ravelin] | [Ecomm Fraud](dossiers/03-ecommerce-fraud-and-risk.md) | Model 1 (browser-minted ID) | N/A | — Source review identified browser-generated device ID; no live request captured. | — *(source review only)* Did not exercise a merchant integration. |
| [reCAPTCHA v2 (EveryDollar)][recaptcha] | [In-House](dossiers/05-in-house-platform-stacks.md) | Model 4 (challenge + `siteverify`) | N/A | 🔴 Capture ended before widget submitted a challenge response. | 🔴 Checkbox interaction yielded no solved token; login did not progress. |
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
