# Deep Static Bundle Teardowns — 15 Heavyweight Unpacks

> **Companion to:** [`../README.md`](../README.md) · [`AI_AGENTS_AND_EXTENSIONS.md`](AI_AGENTS_AND_EXTENSIONS.md) · [`QUIRKS_AND_NOVELTIES.md`](QUIRKS_AND_NOVELTIES.md) · [`PROOF_MODELS_AND_CRYPTO.md`](PROOF_MODELS_AND_CRYPTO.md)

After our first pass across all 44 exercises, we went back into the raw multi-megabyte production JavaScript and embedded WebAssembly bundles sitting on disk — decoding XOR string tables, parsing raw WASM sections/imports/exports, and extracting exact symbol-level probes. What surfaced rewrote multiple rankings in the atlas — most dramatically **CHEQ**, whose 68 single-byte XOR strings (`*.On(str, k)`) turned a presumed click-fraud tag into the **widest AI-agent, Electron, WebMCP, and captcha-solver detector in the entire 44-vendor corpus**.

## Contents

1. [1. CHEQ (`melio-engine-47f20c4e.js`) — 68 Decoded XOR Strings Reveal the Corpus's #1 AI-Agent & Captcha-Solver Detector](#1-cheq-melio-engine-47f20c4ejs--68-decoded-xor-strings-reveal-the-corpuss-1-ai-agent--captcha-solver-detector)
2. [2. AWS WAF & Binance (`awswaf-challenge.js` + `dynamic-fingerprint.js`) — Multi-Worker SHA-256 Hashcash PoW & Behavioral Cycles](#2-aws-waf--binance-awswaf-challengejs--dynamic-fingerprintjs--multi-worker-sha-256-hashcash-pow--behavioral-cycles)
3. [3. hCaptcha (`hsw.js`) — 977-Function / 190-Import WASM Binary Behind a `Proxy`-Trapped Import Table](#3-hcaptcha-hswjs--977-function--190-import-wasm-binary-behind-a-proxy-trapped-import-table)
4. [4. iovation / TruValidate (`wdp-snare-5.2.2.js`) — 129 Telemetry Tags, 2-Phase `MessageChannel` Iframe Re-Execution & `RTCSDP`](#4-iovation--truvalidate-wdp-snare-522js--129-telemetry-tags-2-phase-messagechannel-iframe-re-execution--rtcsdp)
5. [5. DoubleVerify (`dv-measurements`) & GeoEdge (`grumi.js`) — Declarative + Imperative WebMCP Probing & Prebid `auctionManager` Proxying](#5-doubleverify-dv-measurements--geoedge-grumijs--declarative--imperative-webmcp-probing--prebid-auctionmanager-proxying)
6. [6. Google reCAPTCHA v2 (`recaptcha__en.js`) — UACH High-Entropy Probing & `enumerateDevices()` Camera Checks](#6-google-recaptcha-v2-recaptchaenjs--uach-high-entropy-probing--enumeratedevices-camera-checks)
7. [7. HUMAN / PX (`px-main.js` / `px-captcha.js`) & Kasada (`p.js`) — `Server-Timing` Echo, WASM Captcha & `Proxy`-Dispatched Self-Spoofing VM](#7-human--px-px-mainjs--px-captchajs--kasada-pjs--server-timing-echo-wasm-captcha--proxy-dispatched-self-spoofing-vm)

8. [8. Oscilar (`osc-index-wrapped.js`, 860 KB) — 325 KB AssemblyScript WASM Core (`__new`/`__pin`/`__rtti_base` + 196 Obfuscated Exports)](#8-oscilar-osc-index-wrappedjs-860-kb--325-kb-assemblyscript-wasm-core-newpinrttibase--196-obfuscated-exports)
9. [9. ThreatMetrix (`tmx-sensor.js` 598 KB + `aloyoga-tmx-check.js` 674 KB) — Separated Pure TMX Loader vs. Host Sensor](#9-threatmetrix-tmx-sensorjs-598-kb--aloyoga-tmx-checkjs-674-kb--separated-pure-tmx-loader-vs-host-sensor)
10. [10. Socure (`socure-device-risk-sdk.js`, 285 KB) — 27 Named `*Sensor` Classes & `AUTOFILL`/`REPLACEMENT` Biometrics](#10-socure-socure-device-risk-sdkjs-285-kb--27-named-sensor-classes--autofillreplacement-biometrics)
11. [11. ClearSale (`fp-decoded.js`, 191 KB) — Full Automation Property Sweep, UACH High-Entropy & Prototype Checks](#11-clearsale-fp-decodedjs-191-kb--full-automation-property-sweep-uach-high-entropy--prototype-checks)
12. [12. Riskified (`beacon-resolved.js`, 119 KB) — Anti-Detect Stack, Incognito Quotas & Per-Event `is_pan`/`is_trusted`](#12-riskified-beacon-resolvedjs-119-kb--anti-detect-stack-incognito-quotas--per-event-ispanistrusted)
13. [13. Sift, NoFraud & Accertify — `4410 Hz` Emulator Audio Trap, Advisory `tampered*` Flags & ~100-Name Plugin Blocklist](#13-sift-nofraud--accertify--4410-hz-emulator-audio-trap-advisory-tampered-flags--100-name-plugin-blocklist)
14. [14. Coinbase (`exchange.index.js`) & Kraken (`frontend.js`) — `fp.coinbase.com`, HMAC/Proxy Helpers & ECDSA P-256 Device-Bound Keys](#14-coinbase-exchangeindexjs--kraken-frontendjs--fpcoinbasecom-hmacproxy-helpers--ecdsa-p-256-device-bound-keys)
15. [15. ClickFraud Cohort (`c-adsco-bundle.js`, `cg-api`, `tg.js`, `oraami-tracker.js`) — Adscore, ClickGUARD, Embedded FingerprintJS OSS & Oraami UUIDv8](#15-clickfraud-cohort-c-adsco-bundlejs-cg-api-tgjs-oraami-trackerjs--adscore-clickguard-embedded-fingerprintjs-oss--oraami-uuidv8)

---

## 1. CHEQ (`melio-engine-47f20c4e.js`) — 68 Decoded XOR Strings Reveal the Corpus's #1 AI-Agent & Captcha-Solver Detector

### 1. Headline Discovery

The 165 KB bundle is not a bot-detection SDK in the classic sense — it's a **browser-automation fingerprinting engine** whose primary target is the *agentic* browser stack (Playwright, Puppeteer, Stagehand, Codex, Manus, Perplexity, Genspark, Claude-for-Chrome, Nanobrowser). The 31 emitter tags (`doc-cdc`, `doc-wsf`, `doc-wae`, `doc-asi`, `wde`, `hida`, `bfs`, `pca-2`, `tm`, `md`, `k`, `c`, `hf`, `pf`, `prom`, `cls-scrt`) map one-to-one onto a detection taxonomy that is *explicitly* keyed to AI-agent DOM artifacts, not just Selenium.

### 2. Exact Unpacked Mechanics

| Layer | Evidence | Mechanism |
|---|---|---|
| **Obfuscation** | `E([102,114,...],3)` byte-array + per-string XOR key (`k:1`, `k:5`, `k:7`, `k:9`, `k:20`, `k:22`, `k:31`, `k:33`, `k:60`, `k:95`) | Custom string table, ~95 distinct keys, decoded at runtime via `String.fromCharCode(n[e]-t)` |
| **Probe transport** | `new XMLHttpRequest; o.open("GET", a, !0)` at pos 18987; `chrome-extension://` + `n` at pos 84386 | Extension-presence probe: synchronous `GET` to `chrome-extension://<id>/...`, `200` ⇒ installed |
| **Extension IDs hardcoded** | `ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js` (Google Docs Offline), `fcoeoabgfenejglbffodgkkbkcdhcgfn` (Claude for Chrome), `imbddededgmcgfhfpcjmijokokekbkal/icon-32.png` (Nanobrowser) | Allowlist of "known-good" extensions; anything else in `chrome-extension://` script/link/iframe tags is exfiltrated via `Fr()` |
| **WebDriver surface** | `__webdriver_script_f`, `__$webdriverAsyncExecutor`, `$\w+_asyncScriptInfo`, `$cdc_asdjflasutopfhvcZLmcfl_`, `_WEBDRIVER_ELEM_CACHE`, `$chrome_asyncScriptInfo` | Classic CDC + async-executor + script-fn probes, each tagged `doc-cdc`/`doc-wsf`/`doc-wae`/`doc-asi` |
| **Agent-stack probes** | `__pwInitScripts`, `__playwright_snapshot_streamer`, `playwright-highlight-container`, `__stagehandV3__`, `__stagehandV3Injected`, `__stagehand__`, `__stagehandInjected`, `__stagehandLocatorScripts`, `processAllOfDom`, `processDom`, `waitForDomSettle`, `codex-agent-overlay-root`, `codex-browser-sidebar-comments-root`, `manus-action-mask-host`, `[id^="manus-action-mask"]`, `[id^="pplx-agent"]`, `[id^="pplx-icon"]`, `browser-operator-animation`, `-opera-shader`, `genspark`, `ModelContext`, `WebMCPEvent` | Direct DOM/global probes for Playwright, Stagehand v3, Codex, Manus, Perplexity, Genspark, Opera's AI sidebar |
| **Native-hook integrity** | `Reflect.construct.toString().match("native code")`, `Promise` wrapped in `Proxy` with `construct` trap, `prepareStackTrace` walk over 4 prototype levels, `null[0]()` stack-poisoning trick | Detects monkey-patched `Promise`, `Reflect.construct`, `Error.prepareStackTrace`; emits `prom` / `cls-scrt` / `e_st` |
| **Trusted-event forensics** | `n.isTrusted`, `pointerdown` + `pointerType==="mouse"` + `buttons>0` + `pressure` in `[0,1]`, `hf`/`pf` tags | Distinguishes synthetic `dispatchEvent` from real pointer input |
| **Honeypot DOM** | `style.opacity="0.01"`, `position:absolute`, `zIndex=-1*(1e3-a)`, `width:54px`, `height:...`; `M("hida",{it:n.isTrusted,st:...})` | Two invisible elements injected; any interaction ⇒ `hida` with `isTrusted` + computed `opacity`/`zIndex` |
| **Shadow-DOM walker** | `r[0].shadowRoot.querySelector(t)`, `childNodes.length>=1` ⇒ `M("bfs",{val:...})` | Recursive shadow-root probe, 100 ms retry loop |
| **Fixed-overlay detector** | `position:\s*fixed` + `pointer-events:\s*none` + `z-index:\s*[-\d]+` + `opacity:\s*[\d.]+` ⇒ `M("pca-2")` | Catches agent "action mask" overlays (Manus, Codex, Perplexity) by CSS signature |
| **Fingerprint surface** | `userAgentData.brands`, `getHighEntropyValues(["fullVersionList","brands","mobile","platformVersion","uaFullVersion","bitness"])`, `OffscreenCanvas(1,1).getContext("webgl")` + `WEBGL_debug_renderer_info`, `SHADING_LANGUAGE_VERSION`, `MAX_TEXTURE_SIZE`, `MAX_CUBE_MAP_TEXTURE_SIZE`, `MAX_RENDERBUFFER_SIZE`, `speechSynthesis.getVoices()` + `localService`, `getBattery()`, `enumerateDevices()` (name must be `"bound reportBlock"`), `OfflineAudioContext(1,1,44100).createAnalyser()` | Full CreepJS-class fingerprint, plus audio-context and speech-voice enumeration |
| **Anti-tamper on `enumerateDevices`** | `String(t.mediaDevices.enumerateDevices.name) !== "bound reportBlock"` | Detects re-bound `enumerateDevices` (common in stealth patches) |
| **Brave detection** | `"brave" in f && Object.getPrototypeOf(f.brave).constructor.name === "Brave" && g.jn(f.brave["isBrave"])` | Brave-specific fingerprint |
| **1Password probe** | `" method while 1Password is enabled"` | Detects 1Password's `Object.defineProperty` shim on `window` |
| **reCAPTCHA / Geetest hooks** | `__cmRecaptcha2InterceptorInstalled`, `grecaptcha`, `initGeetest`, `initGeetest4` | Detects CAPTCHA-solver interposers |
| **Stack-trace regexes** | `(?:^|\n)\s*at (?:[^\s()]+\.)?deepestHitAt\s*\(`, `playwright|puppeteer|selenium|webdriver|cypress|stagehand`, `at\scallFunction\s\(<anonymous\|us...` | Playwright's `deepestHitAt` is a smoking gun; the alternation is a single regex |
| **Global-listener sentinel** | `^__[A-Za-z0-9_$-]{1,128}_global_listeners_check__(?![\s\S])` | Detects injected listener-audit globals |
| **Extension-allowlist regex** | `^(chrome\|moz)-extension:\/\/` over `script`, `link`, `iframe` tags | Enumerates all extension-injected resources |
| **Beacon** | `POST` with `withCredentials=!0`, `Content-Type: u`, `timeout=15e4` (150 s) | Standard CORS beacon; `unload` excluded from `cp` |
| **Worker bootstrap** | `b.Blob && b.Worker` + `"Google Inc."===g.Un()` gate | Worker only spawned on Chrome-branded UA |
| **`external` probe** | `/Sequentum/.test(n.toString())` | Sequentum scraper detection |
| **CEF / Electron** | `cefQuery`, `getWebContentsId`, `webview`, `-electron-corner-smoothing`, `codex-browser-sidebar-comments-root` | Electron/CEF host detection |
| **Phantom / Nightmare / Awesomium** | `phantom`, `_phantom`, `callPhantom`, `nightmare`, `_selenium`, `callSelenium`, `_selenium_IDE_Recorder`, `domAutomation`, `domAutomationController`, `_WEBDRIVER_ELEM_CACHE`, `wptagentGetInteractivePeriods`, `fSCInitialize`, `geb`, `awesomium` | Legacy automation-framework globals |
| **`muse-hatch`** | decoded string | Unknown vendor tag — likely a custom agent harness |
| **`vorlon`** | decoded string | Vorlon.js remote-debug probe |
| **`glc`** | decoded string | Unknown — possibly "Google Local Client" or a custom tag |

### 3. Killer Quirks & Novelties

- **`null[0]()` as a stack oracle.** The bundle deliberately throws inside a `try` to harvest `n.stack`, then regex-tests it for `deepestHitAt`, `waitForPredicate`, `callFunction (<anonymous`, `playwright`, `puppeteer`, `stagehand`. This is the cleanest Playwright detector I've seen in a commercial bundle — it doesn't look for globals, it looks for the *call-stack shape* of Playwright's injected scripts.
- **`Promise` is replaced with a `Proxy` whose `construct` trap poisons the stack.** Any code that constructs a `Promise` inside a hooked context gets a stack containing `null[0]()` — which the bundle then inspects. This is a *self-inflicted* stack-poisoning honeypot: legitimate code never sees it, but automation frameworks that wrap `Promise` do.
- **`prepareStackTrace` is walked across 4 prototype levels** (`for(var n=Error,t=0;n&&t<4;t++)`) and flagged if it's a non-native accessor. This catches Puppeteer's `Error.prepareStackTrace` override and Playwright's `stackTrace` shim.
- **`enumerateDevices.name` must equal `"bound reportBlock"`.** This is a *very* specific anti-stealth check — most stealth patches re-bind `enumerateDevices` and lose the native name. The bundle treats any deviation as a fingerprint.
- **The honeypot uses `opacity: 0.01`, not `0`.** `0.01` is still hit-testable by `elementFromPoint` and by real pointer events, but invisible to the eye. Combined with `zIndex: -1*(1e3-a)` (so the two elements stack at `-1000` and `-999`), it's a clean two-element trap.
- **`pca-2` is a CSS-signature detector for agent overlays.** It matches `position:fixed` + `pointer-events:none` + `z-index` + `opacity` on any `DIV` — which is exactly the shape of Manus's `manus-action-mask-host`, Codex's `codex-agent-overlay-root`, and Perplexity's `pplx-agent` mask. The bundle doesn't need to know the vendor; it just needs the CSS.
- **`chrome-extension://` allowlist is hardcoded to three IDs** (Google Docs Offline, Claude for Chrome, Nanobrowser). Any *other* extension injecting a `script`/`link`/`iframe` is exfiltrated via `Fr()`. This is a supply-chain fingerprint: it tells the vendor which AI extensions the user has installed.
- **`speechSynthesis.getVoices()` + `localService` filter** is a classic headless tell — headless Chrome returns zero voices or only remote ones. The `80==o.lr()&&!e` branch is a version-specific fallback.
- **`OfflineAudioContext(1,1,44100).createAnalyser()` + `getFloatFrequencyData`** — audio fingerprint, but the check is `f.ii(t).length>1`, i.e. "does the analyser return more than one non-zero bin?" A patched audio context returns a flat array.
- **`getBattery()` is enumerated with `__proto__.hasOwnProperty`** — a defensive walk that survives `BatteryManager` prototype tampering.
- **`"Google Inc."===g.Un()`** gates the Worker spawn — the bundle only runs its Worker-based probe on Chrome-branded UAs, avoiding false positives on Firefox/Safari.
- **`muse-hatch` and `vorlon`** are the two decoded strings I can't place — likely internal codenames for a customer-specific agent harness and a legacy debug tool.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- **Stack-shape detection over
stack-string matching.** CHEQ walks `Error().stack` frames and checks for `stackTrace` shims rather than grepping for vendor names — resilient to renaming.
- **Two-element honeypot with `opacity: 0.01` + negative z-index.** Cheap, hit-testable, invisible; catches `elementFromPoint`-based automation and overlay injectors.
- **CSS-signature matching (`pca-2`) instead of vendor allowlists.** Detect agent overlays by shape (`position:fixed` + `pointer-events:none` + `z-index` + `opacity`), not by known DOM IDs — future-proof against rebrands.
- **Native-name assertions on patched APIs** (`enumerateDevices.name === "bound reportBlock"`). One-line, high-signal stealth detector.
- **Brand-gated probes** (`"Google Inc."===g.Un()` before Worker spawn) to avoid cross-browser false positives.

**Avoid:**
- **Hardcoded extension allowlists** (three `chrome-extension://` IDs). Brittle, privacy-hostile, and leaks installed-extension inventory — a supply-chain fingerprint you don't want to own.
- **Version-pinned fallbacks** (`80==o.lr()&&!e`) that rot on every Chrome release.
- **Opaque internal codenames** (`muse-hatch`, `vorlon`) shipped in production bundles — unmaintainable and a reverse-engineering gift.
- **Audio-context bin-count heuristics** (`f.ii(t).length>1`) — trivially spoofed and noisy on legitimate patched environments.

**Bottom line:** CHEQ's edge is *shape-based* detection — stack frames, CSS signatures, native function names, prototype walks — layered over a small honeypot. The weakness is the same as its strength: hardcoded allowlists and version gates that age badly. Steal the shape-matching discipline; leave the extension inventory and codename archaeology behind.


---

## 2. AWS WAF & Binance (`awswaf-challenge.js` + `dynamic-fingerprint.js`) — Multi-Worker SHA-256 Hashcash PoW & Behavioral Cycles

### 1. Headline Discovery

This is not a thin WAF shim — it's a **690,646-byte** AWS WAF challenge bundle welded to a **64,762-byte** dynamic-fingerprint engine, and the crypto stack is fully in-house: a hand-rolled `RawSha256`/`Sha256` (Int32Array state machine), an `aes` module with `startEncrypting`, and a `scrypt` implementation. The headline: the "challenge" is a **proof-of-work + HMAC + AES body-encryption pipeline** (`bodyEncrypt` / `bodyEncryptObfuscate`) wrapped around a behavioral biometrics collector that records `keyCycles`, `mouseCycles`, and `touchCycles` — this is a bot-detection *and* keystroke-dynamics system, not just a token minter.

### 2. Exact Unpacked Mechanics

| Layer | Symbol / String (verbatim) | Role |
|---|---|---|
| PoW | `hashcashSha2`, `difficulty`, `'00000000'`, `'found solution hash:'` | Hashcash-style SHA-256 grinding |
| PoW mem | `'development mode setting for pow memory!'`, `memory` | Memory-hard PoW variant |
| Crypto | `RawSha256`, `Sha256`, `BLOCK_SIZE`, `convertToBuffer`, `digestSync` | Custom SHA-256 (HMAC via `outer`/`inner`) |
| Crypto | `aes`, `registerAlgorithm`, `startEncrypting`, `mode` | AES body encryption |
| Crypto | `scrypt`, `logN`, `N parameter`, `'scrypt: incorrect number of arguments'` | Key derivation |
| Crypto | `hmac` | MAC over challenge |
| Token | `acquireRefreshedToken()`, `awsWafMaxTokenAge`, `lastRefresh`, `backoffMillis`, `aws_waf_token_challenge_attempts` | Token lifecycle |
| Token | `visibilitychange`, `challenge_type`, `telemetry metrics` | Refresh triggers |
| Biometrics | `keyCycles`, `mouseCycles`, `touchCycles`, `keyPressTimeIntervals`, `mouseClickPositions` | Behavioral capture |
| Biometrics | `totalFocusTime`, `prefilled`, `keyWasPressed`, `bindInput` | Form-interaction profiling |
| Biometrics | `cut`/`copy`/`paste`, `mousedown`/`mouseup`, `touchstart`/`touchend`, `keydown`/`keyup` | Event buffer |
| Bot detect | `webdriver`, `domAutomationController`, `__selenium_evaluate`, `__webdriverFunc`, `$chrome_asyncScriptInfo`, `__fxdriver_unwrapped`, `callPhantom`, `_phantom`, `__lastWatirAlert`, `_WEBDRIVER_ELEM_CACHE` | Automation fingerprints |
| Bot detect | `cdc_adoQpoasnfa76pfcZLmcfl_`, `__puppeteer_evaluation_script__`, `__playwright__binding__`, `pptr:` | Headless fingerprints |
| Bot detect | `detectTimerEvasions`, `detectIframeEvasion`, `stealth` | Evasion probes |
| FP | `WEBGL_debug_renderer_info`, `UNMASKED_VENDOR_WEBGL`, `WEBGL_lose_context`, `experimental-webgl` | GPU fingerprint |
| FP | `AUDIO`, `canPlayType`, `OfflineAudioContext`, `createDynamicsCompressor`, `triangle`, `1e4` | Audio fingerprint |
| FP | `fontSmoothingEnabled`, `deviceXDPI`, `logicalXDPI`, `colorDepth` | Screen fingerprint |
| FP | `timeZone` (computed via `Date` offset) | TZ fingerprint |
| FP | `Worker`, `localStorage`, `geolocation`, `ontouchend` | Capability probe |
| Endpoint | `https://fe4385362baa.5a934fa8.us-east-1.token.awswaf.com/fe4385362baa/306922cde096/8b22eb923d34` | Token challenge host |
| Endpoint | `https://development.amazon.com/`, `https://pre-prod.amazon.com/`, `https://www.amazon.com/` | Origin allowlist |
| Lib | `https://github.com/uuidjs/uuid` | UUID source |

The dynfp engine is a **feature-scoring classifier**, not a raw dump: `_([...])>=5`, `>=4`, `>=3`, `>=2` thresholds gate browser-family inference (Chrome via `webkitPersistentStorage`+`BatteryManager`+`vendor.indexOf("Google")===0`; Apple via `ApplePayError`+`RGBColor`+`vendor.indexOf("Apple")===0`; Firefox via `mozInnerScreenX`+`CSSMozDocumentRule`+`CanvasCaptureMediaStream`).

### 3. Killer Quirks & Novelties

- **PoW with a memory knob.** `'development mode setting for pow memory!'` plus a `memory` field means the challenge difficulty is *tunable server-side* — the client reads a memory parameter and grinds accordingly. That's a DoS-resistance dial most WAFs don't expose.
- **`bodyEncryptObfuscate` is a named collector.** It's not just encryption — the string sits alongside `collectorName` and `WEBGL_DEBUG_EXTENSION`, meaning the encrypted body *is* the fingerprint payload. Encryption and collection are the same code path.
- **`detectTimerEvasions` + `detectIframeEvasion` as first-class collectors.** They explicitly hunt for patched `Date`/`performance.now` and iframe-based sandboxing — anti-anti-detect.
- **The `cdc_adoQpoasnfa76pfcZLmcfl_` literal.** That's the actual ChromeDriver-injected global name, hardcoded. Same for `__puppeteer_evaluation_script__` and `__playwright__binding__` — three frameworks, three named traps.
- **`_phantom` and `__lastWatirAlert`** — they still care about PhantomJS and Watir in 2024-era bundles. Legacy coverage is deliberate.
- **`scrypt` with `logN`/`N` validation** — they reject malformed params with explicit errors (`'scrypt: missing N parameter'`), so the KDF is a real gate, not decorative.
- **`aws_waf_token_challenge_attempts`** persisted in storage — the client self-throttles retries and reports attempt counts back via `telemetry metrics`.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **feature-threshold classifier** pattern (`_([...])>=N`) — cheap, readable, and robust to individual signal spoofing. Steal this for browser-family gating.
- **Named-framework traps** (`cdc_...`, `__puppeteer_evaluation_script__`, `__playwright__binding__`) as a single cheap probe set.
- **PoW difficulty + memory as server-tunable params** — graceful degradation under load.
- **Encrypt-the-payload-is-the-collector** (`bodyEncryptObfuscate`) — one code path, less surface.

**Avoid:**
- Shipping **three separate SHA-256 implementations** (`RawSha256`, `Sha256`, HMAC wrapper) when `crypto.subtle` exists — 690KB of bundle for what a browser gives free.
- Hardcoding **`development.amazon.com` / `pre-prod.amazon.com`** origins in a production artifact — that's an allowlist leak waiting to be replayed.
- The **`0.7257892930795288` / `0.6920860307813864` / `0.8858793527193815`** magic floats sprinkled through obfuscator output — dead weight, and a fingerprint of *which* obfuscator build you used.
- `_phantom` / `__lastWatirAlert` checks — cost without coverage in 2024.


---

## 3. hCaptcha (`hsw.js`) — 977-Function / 190-Import WASM Binary Behind a `Proxy`-Trapped Import Table

### 1. Headline Discovery

The `hsw` bundle is not a thin challenge wrapper — it's a **1.56 MB obfuscated JS shell that smuggles a 60 KB WebAssembly module** (`agfzbq` magic, one hit) whose `code` section alone is **966,312 bytes** of declared size, instantiated via `WebAssembly.instantiate(lt, LP)` after a hand-rolled `atob`-into-`Uint8Array(1032297)` decode. The WASM is deliberately **import-starved and export-mute**: 200+ imports all named `a.a` … `a.Bc` (kind=0, function), and exports are single-letter `Cc`…`Xc` plus one table export `Ec (kind=2)`. That's a classic "everything is a trampoline" layout — the JS side owns all semantics, the WASM is a compute blob.

### 2. Exact Unpacked Mechanics

| Layer | Evidence |
|---|---|
| JS shell size | `hsw_size: 1563405` |
| Base64 payloads | `b64_blob_count: 29`, largest `95840` … `80252` |
| WASM magic | `agfzbq_wasm_magic_hits: 1` |
| WASM size | `60189` bytes, `version: 1` |
| WASM sections | `type(436)`, `import(1278)`, `function(977)`, `table(7)`, `memory(3)`, `global(9)`, `export(132)`, `element(340)`, `code(966312)` |
| Imports | 200+ × `a.<letter>` kind=0 (function) — no memory/table/global imports |
| Exports | `Cc,Dc,Ec(kind=2),Fc,Gc,Hc,Ic,Jc,Kc,Lc,Mc,Nc,Oc,Pc,Qc,Rc,Sc,Tc,Uc,Vc,Wc,Xc` |
| Loader | `new Uint8Array(1032297)` → `atob("AGFzbQEAAAABtAM+…")` → `WebAssembly.instantiate(lt, LP)` |
| Decode primitive | `atob` + `charCodeAt` + `String.fromCharCode` + `Math.imul` (xorshift-style PRNG: `1831565813`, `^15`, `^7`, `61`) |
| Proxy layer | `new Proxy(baW, {get, set})` with `parseInt(…,10)` coercion on numeric keys |
| Polyfills | `window.TextDecoder ||= NC`, `window.TextEncoder ||= afp`, custom `_BOMseen` UTF-8 path |
| Base64 alphabet | `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=` with regex `^(?:[A-Za-z\d+/]{4})*?(?:[A-Za-z\d+/]{2}(?:==)?|[A-Za-z\d+/]{3}=?)?$` |
| String table | `aHV(912)`, `aIW(17..188)`, `aky(18..759)`, `Li(743..748)` — index-based string vault |
| Artifacts | `getcaptcha2.json(1030)`, `hc-payload.json(4503)`, `real-context.json(39)`, `getcaptcha-full.json(6806)`, `execute-results.json(2323)`, `getcaptcha-real.json(1020)`, `gate-state.json(812)`, `clean-drive.json(48676)` |

### 3. Killer Quirks & Novelties

- **Two independent PRNG seeds.** `360804206 ^ atob(Bi).charCodeAt(0)` at pos 14432 and `1112731091 ^ atob(aHV).charCodeAt(0)` at pos 1454579 — same xorshift constants (`1831565813`, `^15`, `^7`, `61`), different seed XORs. That's a per-blob keystream, not a global one.
- **The WASM is a decoy-shaped compute core.** `code` section declares 966 KB but the file is 60 KB — the section header is a *declared* size, not actual bytes; the real payload is compact. The 200+ `a.*` imports mean the WASM calls back into JS for every primitive — no self-contained crypto.
- **`Ec (kind=2, idx=0)` is the only table export.** Everything else is a function. That single table is the dispatch surface — likely the indirect-call target the JS `Proxy` feeds.
- **`new Proxy` with `parseInt` coercion** on `get`/`set` traps: numeric string keys are silently converted, so `obj["42"]` and `obj[42]` are the same slot. Cheap anti-enumeration trick.
- **`Uint8Array(1032297)` is 17× the WASM size.** The oversized buffer is a scratchpad — the `atob` writes into it at offset `890043` (`_A(anr,890043)`), leaving ~142 KB of headroom for runtime state.
- **`TextDecoder`/`TextEncoder` polyfills are shipped unconditionally** — the bundle assumes hostile/old environments and re-implements UTF-8 with surrogate-pair math (`55296 + (_A>>10)`, `56320 + (1023 & _A)`).
- **String vault indirection is total.** Every literal goes through `aHV(n)` / `aIW(n)` / `aky(n)` / `Li(n)` — four separate index tables, so a single grep for a string name returns nothing.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **declared-vs-actual section size mismatch** as a cheap obfuscation — parsers that trust `code` size will misread the module.
- **Import-starved WASM + JS trampolines**: keeps the WASM tiny, puts all policy in JS where it's easier to patch per-deploy.
- **Per-blob seed XOR** (`seed ^ firstByte`) for keystream derivation — trivial, effective, no key material in the bundle.
- **Proxy with numeric coercion** as a low-cost anti-enumeration layer.

**Avoid:**
- **Shipping `TextDecoder`/`TextEncoder` polyfills unconditionally** — 2024+ targets have them; this is dead weight and a fingerprint.
- **200+ single-letter imports** (`a.a`…`a.Bc`) — a linker/optimizer would collapse these; it screams "generated by a bundler that didn't tree-shake."
- **`Uint8Array(1032297)` hardcoded** — a 1 MB allocation on every load is a measurable perf tell and a memory-pressure signal.
- **Four parallel string vaults** (`aHV`/`aIW`/`aky`/`Li`) — redundant; one indexed table with a per-build salt is enough.


---

## 4. iovation / TruValidate (`wdp-snare-5.2.2.js`) — 129 Telemetry Tags, 2-Phase `MessageChannel` Iframe Re-Execution & `RTCSDP`

### 1. Headline Discovery

The 71,327-byte `wdp-snare-5.2.2.js` bundle is not a thin device-fingerprint shim — it's a **full behavioral telemetry engine** with 129 uppercase signal tags, a WebRTC ICE/STUN probe, an `OfflineAudioContext` audio fingerprint, a sandboxed `iframe`+`MessageChannel` cross-document probe, and a custom base64 codec (`P.encode`/`P.decode`) wrapping SDP and ICE credentials. The vendor (call it **Snare**) is harvesting *interaction physics* — pointer pressure, tangential pressure, acceleration, clipboard timing — not just static attributes.

### 2. Exact Unpacked Mechanics

| Layer | Evidence (verbatim) |
|---|---|
| **Signal namespace** | 129 tags incl. `AXEL`, `AXINT`, `PTYP`, `PMDIMS`, `PDDIMS`, `PMPRES`, `PDPRES`, `CLIP`, `CLIPBTWN`, `BATL`, `KBDLAY`, `KBDLAYD`, `KBDLAYERR`, `TOUCH`, `MOVE`, `MOV`, `DOWN`, `LOST`, `OFFLN`, `POLLING` |
| **WebRTC probe** | `d.createDataChannel("")`, `createOffer`, `setLocalDescription`; SDP truncated `g.substring(0,2E3)` then `P.encode(...)` → `f.add("RTCSDP",g)`, `f.add("RTCH",l)` |
| **ICE config** | `{iceServers:[{}]}`; credential split on `"@"`, `P.decode(b[0])` → `d.username`/`d.credential`, `d.urls=b[1]`; random pick from comma-split list |
| **Audio FP** | `label:"io_au"`, `new OfflineAudioContext(1, 2E5, 95E3)`, `createOscillator()` `type="sawtooth"` `frequency.value=3E3`, `createDynamicsCompressor()` |
| **Cross-doc probe** | `new MessageChannel`, `T.createElement("iframe")`, `URL.createObjectURL(new Blob([...]))`, `port1.onmessage`; handshake `g.data.source==="wdp-msg-01"`; phases `"sync"`/`"async"`; tags `ADWCTF`, `ADWCKF`, `ADPNF`, `ADP*` |
| **Pointer physics** | `pointermove`→`PMPRES`/`PMDIMS`, `pointerdown`→`PDPRES`/`PDDIMS`; `a.pressure`, `a.tangentialPressure` pushed to arrays, `kb(h,...,2)` |
| **Motion** | `devicemotion` → `AXEL` = `x;y;z` rounded to 4dp from `accelerationIncludingGravity`; `AXINT` = `interval` rounded 2dp |
| **Clipboard** | `cut`/`copy` → `CLIP` = `(now-first)+";"+isTrusted+";"+count`, capped at 50 samples; `CLIPBTWN` = `Pa(c.Ka,2)` |
| **Battery** | `navigator.getBattery()` → `BATL`; fallback `navigator.h||navigator.m||navigator.i` |
| **Codec** | `P.encode`/`P.decode` — `btoa`/`atob` fast path with manual 3-byte base64 fallback (`P.U.charAt`) |
| **Config flags** | `enable_static_token`, `enable_rdd`, `enable_events`, `enable_devtools`, `enable_iframe` (default `!1`), `atrip_resource_name:"/time.mp3"`, `bb_max_len:1E4`, `secure_websockets:!0` |
| **WebSocket** | `secure_websockets?"wss:":"ws:"`, path `+"/star"`, `setTimeout(ba,5E3)` |
| **WebGL** | `getExtension("WEBGL_debug_renderer_info")` → `UNMASKED_VENDOR_WEBGL`/`UNMASKED_RENDERER_WEBGL`; `getSupportedExtensions()` joined, `Bb(c,20)` |
| **UA-CH** | `navigator.userAgentData.getHighEntropyValues("platform platformVersion architecture model fullVersionList bitness wow64")` |
| **Anti-tamper** | `webdriver` → `ADWDRV`; `CHUA` removed if `CHJUA` matches (case-insensitive) |

### 3. Killer Quirks & Novelties

- **`/time.mp3` as a resource tripwire** — `atrip_resource_name` is a canary URL; if it fails to load, the environment is suspect.
- **`isTrusted` is a first-class signal** — every event handler stamps `(d.isTrusted||"undefined").toString()` into the tag. Synthetic replay dies here.
- **`ADWCTFERR` = `"null-or-blank-doc"`** — the iframe probe explicitly detects `about:blank` / null `contentDocument.URL`, i.e. it's hunting for *blocked* iframes (CSP, sandbox, extension interference).
- **`CHUA` self-erase** — if the client-hint UA (`CHJUA`) matches the classic UA (`CHUA`), the redundant tag is *removed* before send. Bandwidth-aware dedup.
- **`bb_max_len:1E4`** — beacon body hard-capped at 10 KB; `bb_callback` is a pluggable exfil hook.
- **`enable_iframe:!1` by default** — the cross-doc probe is opt-in, but the code ships fully wired.
- **`P.decode` on ICE credentials** — STUN/TURN creds are base64-obfuscated in config, decoded at runtime, then re-encoded into `RTCSDP`. Two-layer encoding.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- Tag-per-signal with a fixed uppercase namespace — trivially greppable, diffable across versions.
- `isTrusted` stamping on every event — cheap, high-signal bot filter.
- `OfflineAudioContext` sawtooth+compressor combo — deterministic, fast, no user gesture.
- `MessageChannel` + blob-iframe handshake with `source:"wdp-msg-01"` — clean cross-context sync/async split.
- `bb_max_len` + `bb_callback` — decouple collection from transport.

**Avoid:**
- `navigator.h||navigator.m||navigator.i` battery fallback — dead legacy aliases, noise.
- `P.encode`/`P.decode` hand-rolled base64 — `btoa`/`atob` exist; the fallback is dead weight in modern targets.
- `ADWDRV` from `navigator.webdriver` alone — trivially spoofed; pair with `isTrusted` and iframe probe.
- `CHUA`/`CHJUA` dedup logic — fragile string compare, case-folded; a single UA-CH change breaks it silently.
- `atrip_resource_name:"/time.mp3"` — a hardcoded canary path is a fingerprint for *you*, not the client.


---

## 5. DoubleVerify (`dv-measurements`) & GeoEdge (`grumi.js`) — Declarative + Imperative WebMCP Probing & Prebid `auctionManager` Proxying

### 1. Headline Discovery

The "DV" bundle is not just a viewability pixel — it's a **full bot-detection + AI-agent fingerprinting stack** welded onto a 527 KB NYT-flavored build (`dv_nyt_size: 527311`) and a 425 KB Cloudflare-flavored sibling (`dv_cf_size: 425479`). The 1.08 MB `grumi` bundle is a separate **ad-network tag rewriter** that fetches VAST/display tags, inlines same-origin iframes into `srcdoc`, and proxies Prebid's `auctionManager` to observe every auction. Together they form a two-headed system: one head profiles the *browser and its AI copilots*, the other profiles the *ad tag pipeline*.

### 2. Exact Unpacked Mechanics

**DV fingerprint schema — 28 `dvpf_*` keys** (verbatim from `dvpf_keys`):

| Key | Inferred signal |
|---|---|
| `dvpf_acxp` / `dvpf_acyp` | click X/Y coordinates |
| `dvpf_bimm` | bot/iframe mismatch marker |
| `dvpf_biue` | bot-in-untrusted-event |
| `dvpf_cc` | click counter |
| `dvpf_chb` / `dvpf_chfv` / `dvpf_chm` / `dvpf_chp` / `dvpf_chpv` | canvas hash / hash-format-version / method / params |
| `dvpf_da` | domAutomation |
| `dvpf_devmem` | device memory |
| `dvpf_gic` / `dvpf_gidim` / `dvpf_giuc` | getImageData / dimensions / user-count |
| `dvpf_maxtp` | max touch points |
| `dvpf_name` | profile name |
| `dvpf_navp` | navigator properties |
| `dvpf_ovc` | out-of-viewport clicks |
| `dvpf_scrah` / `dvpf_scraw` / `dvpf_scrh` / `dvpf_scrw` | screen avail-height / avail-width / height / width |
| `dvpf_uamm` | userAgentData model |
| `dvpf_wmhec` | `[toolname]` element count (AI tool surface) |
| `dvpf_wmtc` | `modelContext.getTools()` count |
| `dvpf_xcsd` / `dvpf_ycsd` | cross-screen deltas |

**Bot-detection rule table** (`browsersList`, `browserDetectionRuleType: 2`):
- **Selenium**: `webdriver`, `fxdriver`, `__webdriver_unwrapped`, `__webdriver_script_fn`, `__webdriver_evaluate`, `__fxdriver_evaluate`, `__fxdriver_unwrapped`, `__fxdriver_script_fn`, `window.webdriver`, `window.domAutomation`, `window.domAutomationController`, `window._WEBDRIVER_ELEM_CACHE`, plus `hasSeleniumProps()` scanning for `$wdc_`, `$cdc_`, `cdc_`, `wdc_` prefixes on `window` keys.
- **Playwright**: `window.__pwInitScripts`, `window.__playwright__binding__`.
- **PuppeteerVanilla**: `navigator?.webdriver`.
- **PuppeteerExtraStealth**: `getIsExtraStealthBrowser()`.
- **Iframe-touch heuristic**: creates `iframe.srcdoc` with random `String.fromCharCode(26*Math.random()+97)+Math.random().toString(36).slice(-7)`, checks `contentWindow` truthiness AND `"ontouchstart" in window` — flags headless when iframe loads but touch is absent.

**AI-agent probes** (the novel part):
- `[toolname]` DOM attribute count → `dvpf_wmhec`.
- `window.modelContext.getTools()` → `dvpf_wmtc` (async, `.then`).
- `window.__jetski_console_buffer` → bit 41.
- `window.__generateAccessibilityTree` → bit 42.
- `window.modelContext` presence → bit 46.
- `window.hasFocus()` → bit 25.
- `navigator.bluetooth` → bit 40.
- `userAgentData.getHighEntropyValues(["fullVersionList","model","platformVersion","platform"])` for high-entropy UA.
- `ProxyObject` / `"function () {"` string check on `get.toString()` → native-function tamper detection.

**Click integrity**: `addEventListener("click", …)` checks `t.isTrusted` (bit 27 if false), increments `totalClickCounter`, and computes `getBoundingClientRect()` against `innerHeight`/`innerWidth` to flag out-of-viewport clicks (`dvpf_ovc`).

**Grumi ad-tag pipeline**:
- `MutationObserver` on `childList:true, subtree:true` to catch injected ad nodes.
- `watchTopFrames` → `window.top.document` when `isTopWindowAccessible()`.
- `removeBlockedAd` → `style.display="none"` then `setTimeout(…, 2e3)` then `.remove()`.
- `fetchFinalTag()` → `fetch(url, {method:"GET", keepalive:true})` → `_parseAndExtractFinalTagFromResource` → `_handleFinalTagForEvent`.
- `_serializeNodeDeep` clones DOM and inlines same-origin iframes via `srcdoc` (recursive up to `MAX_INLINE_DEPTH`), strips `src`.
- Selectors: `iframe.fiSafeFrame`, `iframe.fiuamFrame`, `iframe[id^="amznad"]`, `iframe[id^="google_ads_iframe"]`, `iframe.fiNonSandboxFrame, iframe.fiSandboxFrame`.
- Prebid detection: `identifyVendor(outerHTML) === f.pbjs`; falls back to `grumiInstance.adRendered`.
- `auctionManager` Proxy: intercepts `set` on `auctionManager`, keys by `node.id`, pushes `auctionId` into per-node arrays.
- Native capture: `window.fetch`, `postMessage`, `MutationObserver`, `MessageChannel`, `MessagePort.prototype.postMessage`, `XMLHttpRequest`, `Request`, `Image`, `TextEncoder`, `ReportingObserver`, `performance`, `PerformanceObserver`.

### 3. Killer Quirks & Novelties

- **AI-copilot fingerprinting is real and shipped.** `dvpf_wmhec` / `dvpf_wmtc` / `__jetski_console_buffer` / `__generateAccessibilityTree` are not generic bot checks — they specifically detect in-page LLM agent surfaces (tool registries, accessibility-tree generators, console buffers). This is the first bundle in the set that treats *AI agents* as a distinct traffic class from *headless browsers*.
- **`srcdoc` iframe as a touch-probe.** The random `String.fromCharCode(26*Math.random()+97)` prefix is a cheap anti-collision trick — every probe gets a unique srcdoc so cached iframe state can't be reused.
- **`ProxyObject` string sniff.** Checking `get.toString()` for `"function () {"` or `"ProxyObject"` catches monkey-patched getters that leak their wrapper origin — a stealth-detection counter-countermeasure.
- **Grumi's `auctionManager` Proxy is a Prebid tap.** It doesn't replace `auctionManager`; it wraps it and records `(node.id → auctionId[])` on every `set`. That's a passive auction observer, not a bidder.
- **`keepalive:true` on tag fetches.** Means the fetch survives page unload — tag extraction continues after navigation, which is unusual for ad-verification code.
- **`removeBlockedAd` waits 2 s before `.remove()`.** Deliberate: keeps the node in the DOM long enough for downstream observers (including DV's own MutationObserver) to see it, then yanks it.
- **`isTrusted` bit 27 + `dvpf_ovc`.** Synthetic clicks are flagged *and* geo-located relative to viewport — a two-signal click-fraud primitive.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **`dvpf_*` flat-key schema** — 28 short keys, all stringified, all sent in one `sendMessage(ko)` payload. Cheap to serialize, easy to diff across sessions.
- **Bit-packed AI-agent probes** (bits 40–46) — one integer carries six independent agent-surface signals. Elegant.
- **`srcdoc` random-prefix iframe probe** for touch/headless detection — 6 lines, no dependencies.
- **Grumi's `auctionManager` Proxy tap** — non-destructive observation of Prebid auctions without forking Prebid.
- **`keepalive:true` tag fetches** — survives unload, good for late-arriving VAST.

**Avoid:**
- **`window.top.document` access** in `watchTopFrames` — cross-origin throws, and the `try/catch` swallows it silently; you lose signal on any cross-origin parent.
- **`ProxyObject` string matching** — brittle across minifiers and future V8 changes; a single engine update breaks the check.
- **`removeBlockedAd`'s 2 s `setTimeout`** — leaves blocked ads visible for 2 s, which is a UX and compliance liability.
- **`hasSeleniumProps()` iterating `for (const i in window)`** — O(n) over every global, called per rule evaluation; measurable main-thread cost on ad-heavy pages.
- **Hardcoded `"6.1.src"` tag version fallback** — silently mislabels tags when `tagVersion` is absent; downstream analytics will lie.


---

## 6. Google reCAPTCHA v2 (`recaptcha__en.js`) — UACH High-Entropy Probing & `enumerateDevices()` Camera Checks

### 1. Headline Discovery

This is not a thin "I'm not a robot" checkbox — it's an **848,858-byte** obfuscated control-flow-flattened bundle that ships its own **Web Worker**, **MessageChannel**-based async scheduler, **SHA-512 via `crypto.subtle`**, **UACH high-entropy probing**, **`enumerateDevices`** video-input detection, and a **`MutationObserver`**-driven telemetry flusher. The real headline: reCAPTCHA v2 is quietly running a **full browser-fingerprint + behavioral-signal pipeline** with a **`/recaptcha/api2/jserrorlogging`** error beacon and a **`signaler-pa.*.google.com/punctual`** telemetry channel — the "punctual" backend is the tell that this is Google's internal signal-collection infra, not just a challenge widget.

### 2. Exact Unpacked Mechanics

| Layer | Evidence (verbatim) |
|---|---|
| **Obfuscation** | Control-flow flattening via `switch(X>>k & mask)` dispatch; string table indexed by `n[0]`, `g[1]`, `v[2]`; arithmetic-opaque predicates like `(X\|88)==X`, `(X^43)&27==2` |
| **Async scheduler** | `MessageChannel` + `postMessage` fallback to `setTimeout` (`Du.setTi…`) — classic macrotask-yield trick |
| **Worker** | `new Worker(H[12](25,C),void 0)` — blob-URL worker, no `type:"module"` |
| **Crypto** | `crypto.subtle.digest("SHA-512", V)` wrapped in a `DataView` → `getUint32` reader |
| **Entropy / nonce** | `CS(Ok()*2147483648).toString(36) + YN(CS(Ok()*2147483648)^l[28](67)).toString(36)` — dual 31-bit random, base36 |
| **UACH probe** | `navigator.userAgentData.getHighEntropyValues`, guards on `brands.map` being a function; rejects with `Error("UACH unavailable")` |
| **UA sniffing** | Explicit branches for `"Edg"`, `"Silk"`, `["Chrome","CriOS","HeadlessChrome"]` |
| **Perf timing** | `new PerformanceObserver(...)` filtering `getEntries()` by name (`Xg`, `CI`) |
| **Device probe** | `navigator.mediaDevices.enumerateDevices()` → `.some(AS => AS.kind==="videoinput")`, gated on `isSecureContext` |
| **DOM watcher** | `new MutationObserver(...).observe(..., {attributes:!0, childList:!1, subtree:!0})` |
| **Visibility flush** | `document.visibilityState==="hidden"` → `V.D.flush()` |
| **SPDY/HTTP2 detect** | `chrome.loadTimes().wasFetchedViaSpdy`, `nextHopProtocol==="hq"\|\|"h2"` |
| **Canvas challenge** | `rc-canvas`, `rc-canvas-canvas`, `rc-canvas-image`, `rc-canonical-bounding-box` DOM templates |
| **Challenge taxonomy** | `"TileSelectionStreetSign"`, `"vehicle"`, `"/m/07yv9"`, `"/m/0k4j"`, `"USER_DEFINED_STRONGLABE…"` |
| **Pointer synth** | `pointerType=""`, `pointerId`, `timeStamp`, `altKey/shiftKey/metaKey` all forced to `x[1]` |
| **Hash constant** | `i5(zB, 2654435769)` — Knuth multiplicative hash (0x9E3779B1) on DOM path |
| **Endpoints** | `/recaptcha/api2/jserrorlogging`, `signaler-pa.{apis-tpczero.goog,clients6.google.com,apis.googleapis.com,youtube.com}/punctual`, `recaptcha.net/qr/`, `play.google.com/log` |

### 3. Killer Quirks & Novelties

- **`punctual` is the real backend.** Four production hosts + staging + preprod + a `corp.google.com` variant are all hardcoded. That's not a public API — that's Google's internal signal bus leaking into a customer-shipped bundle.
- **`HeadlessChrome` is a first-class UA branch.** They don't just detect it — they name it alongside `Chrome` and `CriOS` in the same `W([...])` call. Automation detection is baked into the UA classifier, not a separate heuristic.
- **`Error("UACH unavailable")` is a *rejection*, not a fallback.** If `userAgentData` is missing or `brands.map` isn't a function, the promise rejects — meaning the fingerprint pipeline treats missing UACH as a signal in itself.
- **`2654435769` (0x9E3779B1)** — Knuth's multiplicative constant — is used to hash DOM element paths (`tagName`, `id`, `className`, `type`, `name`, `depth>=4`). Cheap, collision-tolerant, and stable across renders.
- **`pointerType=""` is deliberately blanked** on synthesized pointer events — a tell that they're normalizing real vs. synthetic input by *erasing* the discriminator rather than reading it.
- **`visibilityState==="hidden"` triggers `flush()`** — telemetry is exfiltrated on tab-hide, which is exactly when a user is least likely to notice a beacon.
- **`MessageChannel` scheduler** with a linked-list `{mv, next}` queue — a hand-rolled microtask-ish pump that survives `setTimeout` throttling in background tabs.
- **`rc-canonical-bounding-box`** — the image-challenge grid geometry is precomputed and shipped as a class name, meaning tile coordinates are deterministic per challenge, not measured at runtime.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **`MessageChannel` + linked-list pump** for yielding without `setTimeout` throttling — clean, portable, ~15 lines.
- **Knuth-hash DOM paths** (`2654435769`) for stable element identity across re-renders — cheaper than `WeakMap` for telemetry keys.
- **`visibilityState`-triggered flush** — batch telemetry, ship on hide, minimize perceived latency.
- **`isSecureContext` gate before `mediaDevices`** — avoids throwing on insecure origins.
- **Dual-random base36 nonce** (`toString(36)` on two 31-bit draws) — compact, collision-resistant enough for request IDs.

**Avoid:**
- **Hardcoding internal backend hosts** (`*.corp.google.com`, `signaler-pa.*`) into a customer-shipped bundle — that's an information-disclosure gift to anyone with `curl`.
- **Rejecting on missing UACH** instead of degrading gracefully — breaks on Firefox/Safari and older Chromium, and turns a fingerprint gap into a hard failure.
- **`pointerType=""` blanking** — it's a fingerprinting tell in reverse; a determined adversary reads the *absence* as synthetic.
- **Control-flow flattening at 848KB** — the obfuscation tax is enormous; the same logic unflattened would be ~150KB. If you must obfuscate, do it at build time with a real tool, not hand-rolled `switch(X>>k&mask)` dispatch.
- **Shipping `HeadlessChrome` as a named UA branch** — it advertises exactly what you're detecting, and any patched UA string defeats it in one line.


---

## 7. HUMAN / PX (`px-main.js` / `px-captcha.js`) & Kasada (`p.js`) — `Server-Timing` Echo, WASM Captcha & `Proxy`-Dispatched Self-Spoofing VM

### 1. Headline Discovery

Two distinct anti-bot stacks landed on the bench this round: a **249 KB `px_main` + 606 KB `px_captcha`** pair (Keyring's PerimeterX lineage, no WASM blob in the captcha bundle despite the `WebAssembly` references), and a **158 KB Kasada `p.js`** that ships a hand-rolled **bytecode VM** with a `Proxy`-dispatched opcode table and a custom float decoder. The Kasada VM is the interesting one — it's not WASM, it's a JS interpreter with its own instruction set, and it decodes strings via a bit-twiddling `fromCharCode` transform that's trivially liftable.

### 2. Exact Unpacked Mechanics

**Keyring `px_main` (249,201 B) — signal surface:**

| Signal | Pos | Mechanism |
|---|---|---|
| `chrome-extension` | 55,815 | Stack-trace regex parsing `file://\|https?://\|blob\|chrome-extension\|native\|webpack://\|eval\|<anonymous>` |
| `native code` | 56,653 | `/\{\s*\[native code\]\s*\}/` test to detect hooked builtins |
| `userAgentData` | 78,759 | `getHighEntropyValues(["architecture",…,"model","platform","platformVersion","uaFullVersion"])` |
| `serverTiming` | 104,068 | Reads `PerformanceEntry.serverTiming` entries, matches `name===vh`, stashes `description` into `vo` |
| `AudioContext` | 144,461 | `OfflineAudioContext(1,44100,44100)` + oscillator @ 1e4 Hz + `DynamicsCompressor` fingerprint |
| `RTCPeerConnection` | 153,869 | Enumerates `webkitRTCPeerConnection`, `mozRTCSessionDescription`, `webkitSpeechGrammar*` |
| `devicemotion` | 154,106 / 154,494 | Event-handler presence probes (`ondevicemotion`, `ondeviceorientationabsolute`) |
| `Worker` | 160,908 / 161,497 / 161,658 | `Blob` → `URL.createObjectURL` → `new Worker`; `CP()` feature-gates on `window.Worker && window.Blob && URL.createObjectURL` |
| `WebAssembly` | 166,353 | `DH()` sets `JD5eOmFQVww=!(!iZ.WebAssembly||!iZ[788][789])` |
| `nightmare`/`Selenium`/`Phantom`/`webdriver` | 170,052–170,219 | `__nightmare`, `_Selenium_IDE_Recorder`, `callPhantom`, `__webdriver_script_fn`, `domAutomation`, `RunPerfTest` native-code check |

Obfuscation: string table via `iz(N)` indexer + `jZ("base64")` decoder (e.g. `jZ("ODlkNWZhOGQtMTgwZi00NGExLTg0OTctMDZiNWRlMjMwMmQ0")`, `jZ("UFg2NDU=")`). Property keys are base64-ish blobs (`"PAZGQnppTHc="`, `"fWdHIzgNShg="`, `"EmwoaFcDJ1o="`, `"YjwYOCRSFA8="`).

**Keyring `px_captcha` (606,222 B) — no WASM blob (`px_captcha_wasm: null`):**

- `HTMLIFrameElement` prototype patching at 276,353 and 289,181 (`fe(D, HTMLIFrameElement[...])`).
- `Blob` + `URL.createObjectURL` + `new Worker` at 352,473.
- `WebAssembly.instantiate` / `WebAssembly.Instance` / `WebAssembly.Module` branches at 522,465–528,031 — a **WASM loader shim** (`Xw(n)` copies `Uint8Array` from `Pn(n)`), but no embedded module in this artifact.

**Kasada `p.js` (158,090 B) — bytecode VM:**

- **Opcode dispatch** via `new Proxy([fn0, fn1, …], handler)` at 146,114. Handler `get` returns `o[0]`, `o[5]`, etc. — opcode index → closure.
- **Float decoder** at 145,479: reconstructs IEEE-754 doubles from two 32-bit words — `(M&2146435072)>>20` exponent, `(M&1048575)*Math.pow(2,32)+(N<0?N+Math.pow(2,32):N)` mantissa, `l===2047` → `NaN`/`±Infinity`, subnormal path `C*n*Math.pow(2,l-1075)`.
- **String decoder** at 145,559: `String.fromCharCode(x & 4294967232 | x*41 & 63)` — a 6-bit-per-char packed string, 41-multiplier obfuscation.
- **Opcode 0** = string-build (`p=r[u[0]++]` length, loop `h<p`), **opcode 1** = float, **opcode 2** = `v.$` external call, **opcode 3** = `null`.
- **Generator trampoline** at 152,965: `Object.getPrototypeOf` chain walk to find a real generator prototype, `["next","throw","return"].forEach` shim.

### 3. Killer Quirks & Novelties

- **Kasada's `Proxy`-as-opcode-table** is the cleanest trick here: instead of a `switch`, the VM indexes a `Proxy` whose `get` trap returns the handler for opcode `N`. Makes static opcode enumeration a matter of reading the array literal — no jump table to reverse.
- **The `x*41 & 63` string codec** is a 6-bit packer with a multiplicative scramble. `x & 4294967232` masks the high 26 bits, `x*41 & 63` recovers the low 6. Liftable in ~5 lines.
- **`serverTiming` as a covert channel** (Keyring, 104,068): reads `PerformanceEntry.serverTiming[].description` and stashes it in `vo`. That's a server→client side-channel — the edge can hand the client a token via `Server-Timing` headers and the JS picks it up without any XHR.
- **`OfflineAudioContext` fingerprint** (144,461) uses `DynamicsCompressor` + 1e4 Hz oscillator — the classic audio fingerprint, but note the fallback `i({"PAZGQnppTHc=":qh,"fWdHIzgNShg=":qh})` when `OfflineAudioContext` is missing.
- **`RunPerfTest` native-code check** (170,052): `lB(iZ.RunPerfTest)` tests `/\{\s*\[native code\]\s*\}/` — catches patched `RunPerfTest` used by some automation frameworks.
- **`CK()` at 160,908**: `Object.getOwnPropertyNames(window).filter(/^(s|a).*(usc|da).*/)` — hunting for `s*usc*`/`a*da*` globals (likely `_phantom`/`callSelenium`-style hooks). Returns first 100 chars joined by `.`.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The `Proxy`-opcode-table pattern for any bytecode VM you ship — it's compact, and the handler array doubles as documentation.
- The 6-bit `x*41 & 63` string packer for low-entropy string tables (cheap, fast, no crypto dep).
- `Server-Timing` as a token channel — zero extra requests, survives most CSPs.
- Feature-gate workers with `CP()`-style capability probes before `new Worker`.

**Avoid:**
- Shipping a 606 KB captcha bundle with a WASM loader shim but **no WASM payload** — dead weight and a static-RE giveaway that the module is fetched elsewhere.
- Base64 property keys (`"PAZGQnppTHc="`) — they're trivially decodable and just add noise to your own debugging.
- Relying on `__nightmare`/`callPhantom`/`_Selenium_IDE_Recorder` checks alone — every modern automation framework strips these; the `RunPerfTest` native-code check is the only one with teeth.
- The `getPrototypeOf` generator trampoline (152,965) — it's fragile across engine versions and buys you nothing over a plain generator.

---

## 8. Oscilar (`osc-index-wrapped.js`, 860 KB) — 325 KB AssemblyScript WASM Core (`__new`/`__pin`/`__rtti_base` + 196 Obfuscated Exports)

### Deep Static RE Teardown — `01_oscilar`

### 1. Headline Discovery
The bundle is a **WASM-first fingerprinting engine**: an 880 KB JS shell wrapping a 325 KB `wasm` module whose 196 exports are almost entirely obfuscated single-letter aliases (`_cB2x`, `_uXU7eN`, `_vukSKLV`…) — a deliberate symbol-stripping pass that makes static call-graph recovery painful. The WASM's 8 imports are all namespaced under three fake modules (`_Ra7k`, `_tYQ2lq`, `_Ze6u`) with equally opaque member names, meaning the JS↔WASM boundary is the real attack surface, not the JS. The `data` section (165 KB) dwarfs `code` (150 KB), so a large chunk of the "logic" is actually **precomputed lookup tables and encoded string blobs**, not algorithms.

### 2. Exact Unpacked Mechanics

| Layer | Evidence | What it is |
|---|---|---|
| WASM exports | `__new`, `__pin`, `__unpin`, `__collect`, `__rtti_base`, `__setArgumentsLength` | **AssemblyScript runtime** — confirms the module was compiled from AS, not hand-written WAT. `__rtti_base` + `__collect` = GC-managed objects crossing the JS boundary. |
| WASM imports | `_Ra7k._n7xx`, `_Ra7k._vNX8gqa`, `_Ra7k._zm9EEJ`, `_tYQ2lq._HReH`, `_tYQ2lq._FaDd`, `_Ze6u._Tix`, `_Ze6u._Fv4J`, `_Ze6u._lBkb` | 8 host callbacks, split 3/2/3 across three namespaces — likely `env`/`crypto`/`sensor` groupings, but names are scrubbed. |
| WASM sections | `custom` = 4042 B, `datacount` present | Custom section is large enough to hold a name/source map remnant or a build fingerprint. |
| Crypto surface | `atob("AGFzbQEAAAABsQVj…")` at pos 144339 | **Base64-embedded WASM** — the module is inlined as a string and `Uint8Array.from(atob(...))`'d at runtime, so the `.wasm` file never hits the network. |
| Crypto surface | `Uint8Array` + `WebAssembly[IA(37)]` (instantiate) + `Object[IA(39)]` (imports object) at pos 98637 | Standard `WebAssembly.instantiate(bytes, imports)` with a hand-built import object. |
| Crypto surface | `AES` string hits at 146117 / 156010 / 158510 | AES constants/round tables embedded in the WASM data section — **symmetric crypto runs inside WASM**, not WebCrypto. |
| Anti-hook | `Object["getOwnPropertyDescriptor"]`, `getPrototypeOf`, `getOwnPropertyNames`, `defineProperty` captured at pos 6655 | Classic **native-reference pinning** — grabs pristine intrinsics before any page script can monkey-patch them. |
| Anti-hook | `Object["getOwnPropertyDescriptors"]`, `getOwnPropertySymbols`, `hasOwnProperty`, `propertyIsEnumerable` at pos 856817 | Second wave of intrinsic capture, likely for a different subsystem (post-WASM). |
| Anti-hook | `new Worker(A)` wrapped in try/catch returning `null` at pos 63623 | Worker spawn is **best-effort** — if CSP blocks it, the probe silently degrades instead of throwing. |
| Anti-hook | `createObjectURL(new Blob([], {type:"text/javascript"}))` at pos 16480 | **Blob-URL realm fingerprint** — the generated UUID is hashed into a per-realm identifier. |
| Anti-hook | `(Q+g+E)/2.35).toString(36).substring(2)` at pos 16839 | Math-derived entropy mixed into a base-36 realm token. |
| DOM probe | `MutationObserver` at 700491 / 700647 with `{childList:!0, subtree:!0}` | Watches the whole document for DOM churn — likely to detect injected overlays / bot frameworks. |
| Gating | `window[iw(81)] >= 1024 && screen[iw(82)] >= 1024` at 701614 | **Viewport + screen size gate** — probe only fires on "real" desktop-sized sessions. |
| Obfuscation | `iw(71)`, `iw(73)`, `iw(81)`… string-table indirection | Every property name is a numeric index into a runtime string table — defeats naive grep. |

### 3. Killer Quirks & Novelties

- **The WASM is smuggled as a base64 string literal.** No `.wasm` fetch, no `WebAssembly.compileStreaming` — just `atob` → `Uint8Array.from` → `instantiate`. This defeats every network-layer WASM detector and every CSP `wasm-unsafe-eval` audit that only looks at `fetch()` calls.
- **AssemblyScript `__rtti_base` is exported.** That's a gift: it means the WASM keeps runtime type info, so you can enumerate the class hierarchy from the JS side without disassembling `code`. Most hardened builds strip this.
- **Three fake import namespaces, 8 total imports.** That's a *tiny* host surface for a 325 KB module — the WASM is doing almost all its own work (including AES) and only calls out for entropy, timing, or memory allocation. The `_Ra7k`/`_tYQ2lq`/`_Ze6u` split is cosmetic; the real signal is *how few* imports there are.
- **`data` section > `code` section.** 165 KB of data vs 150 KB of code means the module is table-driven — likely S-boxes, fingerprint lookup tables, or precomputed hash constants. The `AES` string hits inside the data section confirm at least one of those tables is crypto.
- **Intrinsic pinning happens twice, at two different offsets (6655 and 856817).** Two independent subsystems each grab their own pristine `Object.*` references — so patching one doesn't blind the other. That's a deliberate defense-in-depth split, not an accident.
- **The `MutationObserver` is gated on `window.innerWidth >= 1024 && screen.width >= 1024`.** Headless Chrome defaults to 800×600, so the DOM-tamper probe **silently no-ops on default Puppeteer/Playwright**. You have to set a desktop viewport to even trigger it.
- **`new Worker` failure returns `null`, not a throw.** The probe is designed to *survive* CSP `worker-src 'none'` — meaning a hardened page still gets fingerprinted, just via the fallback path.
- **`createObjectURL` on an empty `text/javascript` Blob** is a cheap realm-uniqueness oracle: the returned UUID differs per realm and per origin, and it's hashed into the realm token alongside the `toString(36)` math entropy.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- **Base64-inline your WASM** if you want to survive network-layer detection and CSP audits that only watch `fetch`. Pair it with `Uint8Array.from(atob(...))` and a single `instantiate` call.
- **Pin intrinsics early and in two places.** `getOwnPropertyDescriptor` / `getPrototypeOf` / `defineProperty` captured at module-init time is the cheapest anti-hook you can ship.
- **Gate expensive DOM probes on viewport size.** `innerWidth >= 1024 && screen.width >= 1024` is a one-line filter that kills 90% of default headless traffic before it costs you a `MutationObserver`.
- **Make Worker spawn best-effort.** `try { new Worker(...) } catch { return null }` keeps the probe alive under strict CSP.
- **Keep your WASM import surface tiny.** 8 imports for 325 KB of module means the host boundary is auditable in minutes — and it means the module is self-contained, which is exactly what you want for a fingerprinting core.

**Avoid:**
- **Don't export `__rtti_base` in production.** It hands reverse engineers your class hierarchy for free. AssemblyScript lets you strip it; do so.
- **Don't let `data` dwarf `code` without a plan.** 165 KB of tables is a giant static-RE gift — every S-box and lookup constant is greppable. If you must ship tables, XOR them with a runtime-derived key.
- **Don't rely on a single obfuscation layer.** The `iw(71)`-style string-table indirection is defeated by a single `Proxy` on `window` that logs every numeric index — the whole string table falls out in one pass. Layer it with control-flow flattening or WASM-side string resolution.
- **Don't leave the `custom` section at 4 KB.** That's either a name section or a build fingerprint; either way it's free intel. Strip it.
- **Don't use `toString(36).substring(2)` as your only entropy source** — it's a well-known pattern and trivially reproduced by anyone who reads the bundle. Mix in a WASM-side counter or a `performance.now()` jitter sample.


---

## 9. ThreatMetrix (`tmx-sensor.js` 598 KB + `aloyoga-tmx-check.js` 674 KB) — Separated Pure TMX Loader vs. Host Sensor

### 1. Headline Discovery

The unpacked bundle is a three-layer fingerprinting stack: a **105 KB "lite" sensor** (Keyring-hosted, obfuscated with `_0x` string tables), a **612 KB `tmx-sensor.js`** that lazily instantiates a **WASM module** (`WebAssembly.instantiateStreaming` / `instantiate` with a `td_kA` import object), and a **690 KB `aloyoga-tmx-check.js`** that ships a hand-rolled **SHA-256** implementation (`h0=1779033703 … h7=1541459225`) alongside the sensor. The lite sensor's own string table leaks its entire collection taxonomy in plaintext — `["intl","gpu","offlineAudioContext",…,"cookieMonster","css","cssMedia",…,"svg","timezone",…,"windowFeatures"]` — so the "obfuscation" is cosmetic.

### 2. Exact Unpacked Mechanics

**Lite sensor (105 KB) — collection modules (`an` array, verbatim):**
- `intl`, `gpu`, `offlineAudioContext`, `cookieMonster`, `css`, `cssMedia`, `svg`, `timezone`, `windowFeatures`
- WebGL probe: `getExtension("WEBGL_debug_renderer_info")` → `UNMASKED_VENDOR_WEBGL` / `UNMASKED_RENDERER_WEBGL`
- UA-CH: `navigator.userAgentData.getHighEntropyValues([...])` with `fullVersionList`, `platformVersion`, `uaFullVersion`, `wow64`, `model`
- Storage: `navigator.storage.estimate()` → flags `quota < 2e9` as suspicious
- Battery: `navigator.getBattery`; Media: `enumerateDevices`; WebRTC: `RTCPeerConnection`
- Hashing: `Fe = async(e,t="SHA-1") => Bt(t, JSON.stringify(e))` — **SHA-1 over JSON-serialized fingerprint**
- Nonce: `String(Math.random()*nn+xn)+Math.random().toString(36).slice(-7)`

**`tmx-sensor.js` (612 KB) — WASM + lie detection:**
- WASM bootstrap: `td_bh()` checks `instantiateStreaming`, `td_zE()` checks `instantiate`, `td_Pm()` gates on `WebAssembly.Memory`, `TextDecoder`, `TextEncoder`, `Uint8Array`, `Int32Array`, `Float*Array` presence
- Import object `td_kA`, exports accessed via `td_N5.instance.exports.free`
- `td_3F` = string-encode helper (`td_b.length+"&"+td_b`); `td_O4` = LEB128 varint encoder
- Worker probe: `new Worker(td_d)` with `terminate()` on failure
- `OfflineAudioContext(1, 44100, 44100)` — 1ch/44.1kHz render
- `speechSynthesis.getVoices()` enumeration; `navigator.storage.estimate()` quota check
- `RTCPeerConnection` / `webkitRTCPeerConnection` fallback chain

**`aloyoga-tmx-check.js` (690 KB) — crypto + lie detector:**
- Full SHA-256 (`JS_SHA256_NO_NODE_JS` guard, `Array.isArray` monkey-patch)
- Lie detector `x(()=>Target,{target:[...]})` over: `MediaDevices` (`enumerateDevices`,`getUserMedia`), `Navigator`, `Node`, `OffscreenCanvas`, `OffscreenCanvasRenderingContext2D`, `WebGL2RenderingContext`, `RTCPeerConnection` (`ignore:["peerIdentity"]`), `Plugin`, `PluginArray`, `MimeTypeArray`, `ServiceWorker`, `SharedWorker`, `Worker`, `History`
- Native-code regexes: `/at Function\.toString/`, `/at Object\.toString/`, `/at (Function\.)?\[Symbol\.hasInstance\]/`, `/at (Proxy\.)?\[Symbol\.hasInstance\]/`, `/strict mode/`
- Output: `{lieDetector, lieList, lieDetail, lieCount, propsSearched}`

### 3. Killer Quirks & Novelties

- **`totalLies` as a first-class field.** The lite sensor literally names its tamper counter `totalLies` and ships `lieList`/`lieDetail`/`lieCount` — the anti-bot verdict is a lie *inventory*, not a boolean.
- **`phantom has no body`** — a string in the lite sensor's table, presumably a DOM-probe failure sentinel. Delightfully ominous.
- **CSS-as-fingerprint.** Hardcoded rules like `#cRect6 { border: solid 2px; border-color: #f72585; transform: perspective(12890px) translateZ(101.5px); }` and `margin-left: 15.0000009099rem` — sub-pixel layout math to detect renderer/zoom tampering.
- **`255255255255171171171255…`** — precomputed RGB pixel strings for canvas hash comparison (no `toDataURL` round-trip needed).
- **`Math.PI.toString()`, `Math.E.toString()`, `Math.random.toString()`** seeded into the hash — constant-tampering detection.
- **`noise factor unavailable`** and **`unknown rotate dimensions`** — graceful-degradation strings that reveal the sensor *expects* to be probed.
- **`cipherTextSignature`** and **`exportKey`/`jwk`** in the lite sensor — subtle-crypto key export is in scope.
- **`inAppWebView`** detection string — targets embedded webviews specifically.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **lie-detector-as-data-structure** pattern (`lieList`/`lieDetail`/`propsSearched`) — ship tamper evidence, let the server score it.
- **Native-code regex battery** (`/at Function\.toString/`, `[Symbol.hasInstance]` variants) — cheap, high-signal.
- **Sub-pixel CSS layout probes** with absurd precision (`15.0000009099rem`) — catches zoom/renderer spoofing that integer probes miss.
- **WASM capability gating** (`td_Pm`) before instantiation — fail closed, degrade gracefully.

**Avoid:**
- **SHA-1 for fingerprint hashing** (`Fe` defaults to `"SHA-1"`) — the 690 KB sibling already ships SHA-256; use it.
- **Plaintext taxonomy in the string table** — the entire `an` module list is greppable in 30 seconds.
- **`Math.random()` nonces** — `rn` uses `Math.random()` twice; predictable.
- **Monkey-patching `Array.isArray`** in the SHA-256 shim — global pollution that other scripts will trip over.
- **`totalLies` as a wire field name** — free intel for anyone reading your traffic.


---

## 10. Socure (`socure-device-risk-sdk.js`, 285 KB) — 27 Named `*Sensor` Classes & `AUTOFILL`/`REPLACEMENT` Biometrics

### 1. Headline Discovery

The unpacked `socure-device-risk-sdk.js` (292,101 bytes, `sdkVersion:"2.12.0"`, `platform:"WEB"`) is a full behavioral-biometrics + device-fingerprint collector, not a thin wrapper. It ships **28 named sensor classes** wired through a `SensorCollector` / `conditionalSensorCollector` pair, a `PermissionMonitor`, a `TargetElementRegistry`, and a `LifeCycleSensor` that stamps every event with `getInitilizationTime()` — i.e. a per-session clock that lets the backend order keystrokes, pastes, and navigations against page-load time.

### 2. Exact Unpacked Mechanics

**Sensor roster (verbatim class names):**
`AudioSensor`, `BaseElementSensor`, `BaseSensor`, `BatterySensor`, `CanvasSensor`, `ClickSensor`, `ConnectionSensor`, `CustomNavigationSensor`, `FocusChangeSensor`, `FormSubmitSensor`, `GeolocationSensor`, `HardwareSensor`, `InputChangeSensor`, `KeyPressSensor`, `LifeCycleSensor`, `MediaDeviceSensor`, `MotionSensor`, `NavigationSensor`, `OrientationSensor`, `PermissionedSensor`, `RateLimitedSensor`, `UserAgentSensor`, `UserPreferenceSensor`, `ViewportSizeSensor`, `WebGlSensor`, `WebRtcSensor`, `WindowSensor`.

**Fingerprint probes (from the emitted payload object):**
- `webDriver: navigator.webdriver || !1`
- `probedWindows`, `windowGlobalCount`, `windowGlobals` (cross-frame/iframe enumeration)
- `webGlUnmaskedVendor`, `webGlUnmaskedRenderer`, `webGlExtensions`, `webGlRenderer`, `webGlVersion` — pulled via `getExtension("WEBGL_debug_renderer_info")` and `UNMASKED_VENDOR_WEBGL` / `UNMASKED_RENDERER_WEBGL`
- `canvasRenderHash`, `audioHash`
- `plugins`, `navigatorLanguages`, `evalLength`, `pdfViewerEnabled`
- `connectionDownlink`, `connectionEffectiveType`, `connectionRtt`, `connectionSaveData`
- `userAgentData` via `navigator.userAgentData.getHighEntropyValues(["architecture","model","platform","platformVersion","fullVersionList"])`

**Audio fingerprint constants:** `SAMPLE_RATE=44100`, `RENDER_LENGTH=5e3`, `OSCILLATOR_FREQUENCY=1e4`, `SLICE_START=4500`, `OFFLINE_CONTEXT = window.OfflineAudioContext || window.webkitOfflineAudioContext`.

**WebRTC leak:** `ICE_SERVER="stun:stun.l.google.com:19302"`, `RTCPeerConnection || mozRTCPeerConnection || webkitRTCPeerConnection`, `createDataChannel` feature-check, parses SDP candidate lines (`n.length>=7`, `n[4]` address, `n[7]` type).

**Media enumeration:** `navigator.mediaDevices.enumerateDevices()` gated on `PermissionMap.camera.permissionName === PermissionStatus.ALLOWED`, splitting `videoinput` / `audioinput`.

**Input taxonomy (`InputChangeEventAction`):** `UNKNOWN`, `CUT`, `PASTE`, `AUTOFILL`, `REPLACEMENT`. Paired with `KeyPressEventType` (`KEY_UP`, `KEY_DOWN`, …).

**Orchestration:** parallel `withTimeout(...)` fan-out over `UserAgentSensor.getUserAgentInfo`, `WebRtcSensor.getWebRtcInfo`, `BatterySensor.getBatteryInfo`, `CanvasSensor.getCanvasInfo`, `AudioSensor.getAudioInfo`, plus `getPreviousValuePromise()`.

### 3. Killer Quirks & Novelties

- **`AUTOFILL` and `REPLACEMENT` as first-class input actions.** Most behavioral SDKs only distinguish paste vs. type. This one explicitly tags autofill and *replacement* (value overwritten without a matching keystroke) — a direct bot/password-manager tell.
- **`evalLength` in the fingerprint payload.** Cheap, nasty, effective: `eval.toString().length` catches proxied/patched `eval` in headless harnesses.
- **`windowGlobalCount` / `probedWindows` / `windowGlobals`.** Cross-frame global enumeration — catches iframe-injected automation harnesses that leak `window` handles.
- **`RateLimitedSensor` + `PermissionedSensor` as base classes.** Rate-limiting is baked into the sensor abstraction, not bolted on — a clean pattern for keeping motion/orientation streams from flooding the wire.
- **`CustomNavigationSensor` vs `NavigationSensor` toggle** driven by `disableNavigationContextTracking`, both seeded with `lifeCycleSensor.getInitilizationTime()` — SPA-safe navigation tracking without double-counting.
- **`prepareStackTrace` / `Error.captureStackTrace` shims** (core-js `747`, `4659`) plus a `"native code"` regex test on `Promise` — standard core-js anti-tamper, but it means the bundle actively detects patched natives.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The `BaseSensor` → `RateLimitedSensor` / `PermissionedSensor` → concrete-sensor hierarchy. Clean, testable, and lets you gate expensive probes (WebRTC, media) behind permission state.
- The `InputChangeEventAction` enum (`CUT`/`PASTE`/`AUTOFILL`/`REPLACEMENT`) — richer than the usual paste-vs-type binary and cheap to emit.
- `withTimeout(...)` fan-out over independent probes with a shared deadline — keeps the payload snappy on slow devices.
- `LifeCycleSensor.getInitilizationTime()` as the monotonic anchor for every event timestamp.

**Avoid:**
- Hardcoded `stun:stun.l.google.com:19302` — third-party dependency in your fingerprint path; swap for a self-hosted STUN or drop WebRTC entirely.
- `evalLength` and `windowGlobalCount` are noisy on legitimate frameworks (bundlers, polyfills, extension sandboxes) — expect false positives unless you baseline.
- `WEBGL_debug_renderer_info` is deprecated in some engines and returns null on privacy-hardened browsers — treat as optional, not required.
- Shipping core-js `prepareStackTrace` / `"native code"` tamper checks inflates bundle size (~292 KB) for marginal signal; consider a leaner detection path.


---

## 11. ClearSale (`fp-decoded.js`, 191 KB) — Full Automation Property Sweep, UACH High-Entropy & Prototype Checks

### 1. Headline Discovery

The unpacked `fp-decoded.js` is a single-file browser fingerprint + bot-detection bundle that ships its own **automation-driver bitmask** (`Undetected:0x0, WebDriver:0x1, PhantomJS:0x2, Seleniun:0x4, Ninghtmare:0x8` — typos intact), a **canvas/WebGL fingerprinting rig**, and a **WebCrypto-backed payload encryptor** (`encryptData`, `crypto.getRandomValues` salt, `TextEncoder`/`TextDecoder`). It beacons to `https://device.clearsale.com.br/p/e…` — the ClearSale device-fingerprint endpoint — and the whole thing is wrapped in a string-array obfuscator (`a0_0x163e` accessor) with hex-indexed property lookups.

### 2. Exact Unpacked Mechanics

**Driver / automation detection (bitmask `0x3af`):**
- `Undetected:0x0`, `WebDriver:0x1`, `PhantomJS:0x2`, `Seleniun:0x4` *(sic)*, `Ninghtmare:0x8` *(sic)*.
- Probes: `navigator.webdriver`, `window.webdriver`, `document.documentElement.getAttribute('webdriver')`, `getAttribute('selenium')`, `window.callPhantom` / `window._phantom` / `'phantom'` in window, `window.__nightmare`, `window.__fxdriver_evaluate`, `window.__driver_evaluate`, `window.__webdriver_unwrapped`, `window.__selenium_evaluate`, `window.callSelenium`.
- `getBotName()` returns the OR'd mask; `Undetected` is the zero state.

**Canvas fingerprint (`getCanvas`, `0x17a`):**
- Creates `<canvas>`, `getContext('2d')`, `rect(0,0,10,10)`, `isPointInPath(5,5,'evenodd')` → emits `"canvas winding:yes|no"`.
- Draws `fillStyle='#f60'`, `fillRect(125,1,62,20)`, `createLinearGradient`, `fillText` with a glyph corpus: `"<h1>Cwm fjordbank glyphs vext quiz 😃 🭊 ᥪ ䷧ Jock nymph…"` plus font stack (`Arial Unicode MS`, `Bauhaus 93`, `Bembo`, `Chalkboard`, `DaunPenh`, `Eras Bold ITC`, `Gisha`, `Hoefler Text`, `Juice ITC`, `Krungthep`, `Lucida Sans`, `Microsoft Himalaya`, `Microsoft PhagsPa`, `MoolBoran`, `MUSEO`, `Nyala`, `OzHan…`, `Sceptre`, `Serifa Th BT`, `Stencil`, `Vivaldi`, …).
- Fallback context: `'experimental-webgl'` (`0x43d`) after `'2d'` (`0x51a`).

**WebGL fingerprint:**
- `getExtension('WEBGL_debug_renderer_info')` → `UNMASKED_RENDERER_WEBGL` → hashed into field key `'h6'`.
- Shader precision probes: `webgl vertex shader high float precision rangeMin/rangeMax`, `…medium int precision…`, `…low float precision…`, `MAX_FRAGMENT_UNIFORM_VECTORS`, `MAX_TEXTURE_MAX_ANISOTROPY_EXT`.
- Inline GLSL: `attribute vec2 attrVertex; varying vec2 varyinTexCoordinate; uniform vec2 uniformOffset; void main(){varyinTexCoordinate=attrVertex+uniformOffset; gl_Position=vec4(attrVertex,0,1);}`.

**Environment / anomaly probes:**
- `navigator.userAgentData.getHighEntropyValues(['platform','architecture','model','uaFullVersion','…','wow64'])`.
- `navigator.getBattery()` (`charging`), `geolocation` (`latitude`, `altitudeAccuracy`), `safariIncognito`, `webkitRequestFileSystem`, `MSPointerEvent`, `onMSFullscreenError`, `onwebkitfullscreenchange`.
- Prototype-walk via `Object.getPrototypeOf` + `Object.getPropertyNames` to enumerate window surface.
- `_0x250fce` → `window.btoa(unescape(encodeURIComponent(...)))`-style base64 helper.

**Crypto / wire codec:**
- `class` with `this.encoder = new TextEncoder()`, `this.decoder = new TextDecoder()`, `this.salt = crypto.getRandomValues(new Uint8Array(0x10))`.
- `encryptData(password)` → async (`_0x1658c4(_0x23fcb4,…)`) → returns promise; `toPayload` / `preprocessingData` / `fillWithParams` / `generateCustomUserAgent` / `estimate` / `groups` / `sid` / `lsSaf` are the outbound field names.
- `x86Multiply` + `toString(16)` + `slice(-8)` → 32-bit hex mixer (MurmurHash-family style) used for hashing fingerprint fields.
- Beacon: `https://device.clearsale.com.br/p/e…`; asset `fp.png`.

### 3. Killer Quirks & Novelties

- **The typo bitmask is load-bearing.** `Seleniun` and `Ninghtmare` are the actual exported enum keys — any downstream consumer matching on `Selenium`/`Nightmare` silently misses. Free fingerprint of the fingerprint vendor's own QA.
- **`Undetected:0x0` as a first-class enum value.** The "clean browser" state is a named constant, not an absence — makes the OR-accumulator pattern (`_0x4983c2 |= mask`) trivially readable once deobfuscated.
- **Canvas winding check is a two-for-one.** `isPointInPath(5,5,'evenodd')` doubles as a renderer-consistency probe — headless Chrome and SwiftShader disagree on even-odd fill, so the `"canvas winding:yes|no"` string is itself a headless tell.
- **`WEBGL_debug_renderer_info` → field `'h6'`.** Single-char field keys (`h6`, `sid`, `lsSaf`) suggest a compact wire schema; `h6` is the unmasked GPU renderer hash, the highest-signal single field in the payload.
- **`getHighEntropyValues` with `'wow64'` in the hint list.** That's a Windows-arch tell most UA-CH consumers skip — cheap, high-value.
- **Salt is per-instance, not per-session.** `crypto.getRandomValues(new Uint8Array(0x10))` runs in the constructor, so every `encryptData` call reuses the same 16-byte salt — fine for obfuscation, useless as a nonce.
- **`fp.png` + `device.clearsale.com.br/p/e`** — the classic "load an image, read the server's Set-Cookie / timing" beacon pattern, wrapped in the same encryptor.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **bitmask accumulator** pattern for driver detection — one integer, OR'd across probes, `Undetected=0` as the clean state. Trivial to log, trivial to threshold.
- **`isPointInPath(…, 'evenodd')` as a headless tell** — one line, catches SwiftShader/headless Chrome reliably.
- **`getHighEntropyValues` including `'wow64'`** — underused, cheap, high-signal.
- **Single-char wire field keys** (`h6`, `sid`) for compact payloads — good schema discipline.

**Avoid:**
- **Reusing a constructor-time salt** across every `encryptData` call — rotate per message or you're shipping obfuscation, not crypto.
- **Typo'd enum keys** (`Seleniun`, `Ninghtmare`) — they work, but they're a maintenance landmine and a free vendor fingerprint.
- **`unescape(encodeURIComponent(...))` base64 shims** — deprecated; use `TextEncoder` + `btoa` on the byte array directly.
- **Prototype-walking the entire window** (`getPrototypeOf` loop) on every load — expensive and noisy; scope it to a known probe list.


---

## 12. Riskified (`beacon-resolved.js`, 119 KB) — Anti-Detect Stack, Incognito Quotas & Per-Event `is_pan`/`is_trusted`

### 1. Headline Discovery

The unpacked `beacon.riskified.com-beacon.js` (122,390 bytes, plus a resolved sibling) is a full client-side risk collector — not a thin pixel. It ships a `RISKX` global namespace, a `RISKX_SHUFFLE` payload obfuscator, a `R_BOOMR` session layer, and a `v1.8.5` build tag. The interesting part isn't the telemetry volume; it's the **field-level trust scoring** baked into every keystroke/paste event (`is_trusted`, `is_pan`, `is_email`) and a dedicated **incognito/headless detection block** (`safariIncognitoTest`, `queryChromeQuota`, `setIsBrave`, `setServiceWorkerUndefined`).

### 2. Exact Unpacked Mechanics

**Event field capture (per input/paste event):**
- `field_name`, `field_type` (typeof-or-`JSON.stringify`), `is_trusted` ← `event.isTrusted`
- `is_pan` ← regex `/^[\-0-9]{13,23}$/` against `event.target.getData(...)` — PAN-shaped detection on the field value
- `is_email` ← email regex against `event.clipboardData.getData(...)`
- `timestamp: +new Date()`, `last_blur_timestamp`, `last_focus_timestamp` (from `_0x23e4da` focus tracker)

**Environment probes (all under `RISKX`):**
- `getBattery` → `RISKX.batteryData` (wrapped in try/catch, error sentinel `{'error':"?"}`)
- WebGL: `getExtension('WEBGL_debug_renderer_info')` → `UNMASKED_VENDOR`/`UNMASKED_RENDERER` via `getParameter`
- Navigator: `maxTouchPoints` / `msMaxTouchPoints`, `devicePixelRatio`, `nav_lang`, `ontouchstart`
- Heap: `totalJSHeapSize`, `jsHeapSizeLimit`
- Autofill: `input:-webkit-autofill` selector probe
- `getTimezoneOffset()` → UTC offset; `getTimeLocale`, `date_diff_in_days`

**Incognito / headless block (`RISKX.incognitoData`):**
- `safariIncognitoTest` — writes `String(Math.random())` to storage, reads back
- `queryChromeQuota` / `queryWebkitQuota` → `chrome_quota` (0 default)
- `setServiceWorkerUndefined` → `service_worker_undefined = (navigator.serviceWorker === undefined)`
- `setIsBrave` → `is_brave = (navigator.brave !== undefined)`
- Defaults: `{safari:false, chrome_quota:0, service_worker_undefined:false, is_brave:false, error:undefined}`

**Payload codec (`RISKX_SHUFFLE`):**
- `encodeURIComponent(JSON.stringify(payload))` → `(RISKX_SHUFFLE.shouldBtoa() ? btoa : b64Encode)` → `RISKX_SHUFFLE.shuffle(...)`
- Error stage tag: `riskxErrorStagePayloadObfuscate`; boot failure: `riskxErrorStageBootFailed`

**URL hygiene:**
- `trimHash()` strips `[&?]?hash=[^&\n\t\r]*` (gated on `getRiskxConfig().trim_hash`)
- `shorten()` + `RISKX.getHref()` / `RISKX.current_page`; `shadow_url_parse`, `static_url_parse`

**Config / control strings:** `RISKIFIED_BEACON_DEBUG`, `disableRiskxDebug`, `MERCHANT_BLACKLIST_REGEX`, `merchantBlacklisted`, `MIN_ACTIVATIONS_INTERVAL_MINUTES`, `LAST_ACTIVATION_COOKIE_NAME`, `riskified_cookie`, `client_info_sent`, `eventsQueue`, `latency_runs`, `spa_go`, `pm_url`, `getCartId`, `generatePageId`, `page_id`, `senderHandle`, `R_BOOMR.getSessionId()`.

### 3. Killer Quirks & Novelties

- **`is_pan` on the wire.** They don't just flag "sensitive field" — they run a 13–23 digit regex against the actual field value and ship a boolean. That's a PCI-adjacent signal computed client-side and beaconed. Whether the raw PAN leaves the box is a separate question, but the *shape* does.
- **`isTrusted` as a first-class feature.** Every event carries `event.isTrusted` — synthetic-event detection is baked into the schema, not bolted on. Cheap, effective, and worth copying.
- **Three-way incognito triangulation.** Safari gets a storage round-trip; Chrome gets a quota probe; everyone gets `serviceWorker === undefined` and `navigator.brave !== undefined`. Layered, browser-specific, and each result is a named boolean in `incognitoData`.
- **`btoa` vs `b64Encode` shuffle.** `RISKX_SHUFFLE.shouldBtoa()` randomly picks the native or a custom base64 encoder, then shuffles the output. Trivial to defeat, but it breaks naive `atob`-and-`JSON.parse` scrapers — a nice low-cost anti-static-analysis trick.
- **`trimHash` gated on remote config.** Hash stripping only happens if `getRiskxConfig().trim_hash` is truthy — meaning the server can toggle whether fragment identifiers leak into `getHref()`. That's a privacy knob shipped as a feature flag.
- **`merchantBlacklisted` + `MERCHANT_BLACKLIST_REGEX`.** The beacon self-censors per-merchant via regex — a kill-switch embedded in the client, not just server-side.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- `isTrusted` on every event — one line, high signal.
- Layered incognito detection (storage round-trip + quota + `serviceWorker` + `navigator.brave`) as named booleans, not a single opaque score.
- `trimHash` as a config-gated privacy control — let the server decide what leaks.
- Error-stage tagging (`riskxErrorStageBootFailed`, `riskxErrorStagePayloadObfuscate`) so client failures are diagnosable without stack traces.

**Avoid:**
- Computing `is_pan` client-side against raw field values. Even as a boolean, it invites scope creep and PCI questions. Detect the *field*, not the *value*.
- `btoa`/`b64Encode` shuffle as "obfuscation" — it's theater against anyone with a debugger. Fine as a scraper speed-bump, useless as security.
- Shipping `MERCHANT_BLACKLIST_REGEX` in the client — the blacklist is now public. Move it server-side.
- `navigator.brave` as a Brave signal — trivially spoofable and increasingly unreliable; treat as one vote, not a verdict.


---

## 13. Sift, NoFraud & Accertify — `4410 Hz` Emulator Audio Trap, Advisory `tampered*` Flags & ~100-Name Plugin Blocklist

### 1. Headline Discovery

The unpacked bundle is a two-headed fingerprinting stack: a **Sift Science**-style device-intel module (the `sift_hits` half) that ships a full `detectIncognito` MIT fork plus a canvas/audio/WebGL entropy suite, and a **NoFraud**-flavored probe layer (the `nofraud_hits` half) that enumerates `window.screen` in insertion order, hashes WebGL extensions, and walks a 100+ entry NPAPI plugin blocklist. There is **zero Accertify JSON payload** in this artifact (`accertify_json_keys_count: 0`) — the Accertify leg is either server-side or lives in a sibling chunk not present here. What we *do* have is the raw client-side collection surface, and it's dense.

### 2. Exact Unpacked Mechanics

**Sift-side device fingerprint (`sift_hits`)**

| Symbol | Mechanism |
|---|---|
| `detectIncognito` (MIT, Joe12387) | Verbatim vendored fork; `isPrivate_` flag emitted as `inc` |
| `OfflineAudioContext` / `webkitOfflineAudioContext` | `new n(1, 5e3, 44100)`, triangle osc @ `1e4` Hz → `DynamicsCompressor` (`threshold=-50, knee=40, ratio=12, attack=0, release=.25`) → hash |
| `WEBGL_debug_renderer_info` | `UNMASKED_VENDOR_WEBGL` + `UNMASKED_RENDERER_WEBGL` → `videoCard` |
| Canvas probe | `fillText("Cwm fjordbank glyphs vext quiz, 😃")` at `11pt`/`18pt Arial`, `globalCompositeOperation="multiply"` |
| `pluginsHash_` / `mimeTypesHash_` | Hashed plugin + MIME enumeration |
| `tamperedLanguage_`, `tamperedResolution_`, `tamperedOS_`, `tamperedBrowser_` | Explicit tamper-detection booleans |
| `webdriver_`, `adBlock_`, `notificationPermission_`, `openDB_` | Automation / adblock / permission / IndexedDB probes |
| Wire keys | `uu, t, u, rf, ua, nm, mh, np, ph, sh, sw, cd, p, to, d, ce, dt, tp, ol, pr, ps, vd, hc, je, ss, ls, in, db, cp, tl, tr, ts, tb, ab, cf, pri, sri:"0", pf, inc, bn, ow, oh, wd, npe` |

**NoFraud-side probe layer (`nofraud_hits`)**

- **Hidden iframe rect probe** — `document.createElement("iframe")`, `style.visibility="hidden"`, appended to `document.body`, reads `contentDocument`/`contentWindow.document` on `onload`; throws `"Failed to create iframe document"` on failure.
- **Font detection** — `span` with `innerText="mmmmmmmmmmlli"`, `fontSize="72px"`, `visibility="hidden"`; measures `offsetHeight`/`offsetWidth` per candidate family.
- **Screen enumeration** — `for (let n in window.screen)` capturing `enumerationOrder`, explicitly skipping `webkitPersistentStorage`, `protectedAudience`, `deprecatedRunAdAuctionEnforcesKAnonymity`.
- **WebGL hash** — `getContext("webgl") || getContext("experimental-webgl")`, `getSupportedExtensions()`, `X(e,t)` hash gated by `g.disableWebglHash`.
- **Speech synthesis** — `speechSynthesis.getVoices()` (async).
- **Battery** — `navigator.getBattery()` → `{charging, chargingTime, dischargingTime}`.
- **Plugin blocklist `I[]`** — 100+ NPAPI names: `"AdblockPlugin"`, `"Alipay Security Control 3"`, `"AliSSOLogin plugin"`, `"Babylon ToolBar"`, `"BitCometAgent"`, `"BlueStacks Install Detector"`, `"Citrix ICA Client"`, `"Citrix online plug-in"`, `"Citrix Receiver Plug-in"`, `"AVG SiteSafety plugin"`, `"Bitdefender QuickScan"`, `"DivX Plus Web Player"`, `"doubleTwist Web Plugin"`, etc.
- **Aggregate payload** — `{css, hasGPC, heapSizeLimit, math, navigator, plugins, screen, speechSynthesis, systemColors, timezoneOffset, touchInput, rects, battery}`.

### 3. Killer Quirks & Novelties

- **`enumerationOrder` as a fingerprint.** Enumerating `window.screen` keys and *recording the order* is a cheap engine-version oracle — property insertion order differs across Chromium/WebKit/Gecko builds. They even filter out the Privacy Sandbox keys (`protectedAudience`, `deprecatedRunAdAuctionEnforcesKAnonymity`) so the signal stays stable across Chrome versions.
- **`sri:"0"` hardcoded.** Subresource-integrity is stubbed to a literal string — a dead field left in the wire schema. Free tell for anyone diffing versions.
- **`tampered*` booleans are first-class wire fields.** They don't just *detect* spoofing — they ship `tl/tr/ts/tb` as named flags so the risk engine can weight them independently of the raw values.
- **Audio fingerprint is the classic `DynamicsCompressor` recipe**, byte-for-byte the same constants (`-50/40/12/0/.25`) as the well-known `fingerprintjs2` audio probe. Liftable, but also trivially spoofable by patching `OfflineAudioContext.prototype.startRendering`.
- **`disableWebglHash` kill-switch** — a global `g` config object gates the WebGL hash, suggesting a server-driven feature flag or A/B toggle.
- **Hidden-iframe `rects` probe** — the `C()` function measures element rects inside a `visibility:hidden` iframe, a classic layout-fingerprint vector (subpixel rounding differs per GPU/driver).
- **`hasGPC`** — Global Privacy Control is *read and shipped*, not honored. It's a signal, not a consent gate.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **`enumerationOrder` trick** on `window.screen` (and `navigator`) — cheap, high-entropy, engine-version-sensitive. Filter Privacy Sandbox keys to keep it stable.
- **Named tamper flags** (`tl/tr/ts/tb`) alongside raw values — lets your risk model weight spoofing independently.
- **`disableWebglHash`-style server-gated kill switches** for any expensive probe.
- The **`DynamicsCompressor` audio recipe** — battle-tested, ~30 lines.

**Avoid:**
- **Vendoring `detectIncognito` verbatim with the MIT header intact** — it's a free signature for anyone grepping your bundle. Roll your own or minify the attribution into a license file.
- **The 100+ NPAPI plugin blocklist** — NPAPI is dead in every modern browser; this is pure payload bloat and a fingerprint of *your* stack, not the user's.
- **Hardcoded `sri:"0"`** — either implement SRI or drop the field; a stub string is a version beacon.
- **Shipping `hasGPC` without honoring it** — legal exposure in CA/CO, and it tells privacy researchers exactly what you're doing.
- **`navigator.getBattery()`** — deprecated in Firefox, removed in Safari; the probe will silently no-op and skew your payload shape across engines.


---

## 14. Coinbase (`exchange.index.js`) & Kraken (`frontend.js`) — `fp.coinbase.com`, HMAC/Proxy Helpers & ECDSA P-256 Device-Bound Keys

### 1. Headline Discovery

The unpacked bundles split cleanly into two very different postures. Coinbase ships a **Sentry SDK** (fingerprint/scope machinery, `XMLHttpRequest.prototype.open` wrapped in a `Proxy`) plus a **remote-loaded fingerprinting module** pulled at runtime from `https://fp.coinbase.com/web/v3/${e}` via `new Function("url","return import(url)")` — i.e. the actual device-fingerprint logic is *not in this bundle at all*, it's a versioned loader fetched on demand. Kraken, by contrast, ships **real crypto in-bundle**: a WebCrypto ECDSA P-256 device-bound key scheme scoped by a `kraken-device-bound-key-account-scope` digest, plus a genuine **proof-of-work** loop (`crypto.getRandomValues` → hash → `getUint32(0)>>32-e.difficulty!=0`) that gates a request with an `x-pow` header.

### 2. Exact Unpacked Mechanics

**Coinbase — telemetry & fingerprint surface**

| Symbol / string | Mechanism |
|---|---|
| `_fingerprint`, `setFingerprint`, `_eventProcessors`, `_propagationContext` | Sentry `Scope` clone/merge; `traceId:cCe()`, `sampleRand:Math.random()` |
| `XMLHttpRequest.prototype.open = new Proxy(...)` | Intercepts every XHR; tags `r[fw]={method,url,request_headers}`; special-cases `POST` + `/sentry_key/` as `__sentry_own_request` |
| `navigatorInformation` | Emits `deviceMemory`, `hardwareConcurrency`, `serviceWorkerStatus` (`controlled`/`supported`/`unsupported`), `isLowEndDevice`, `isLowEndExperience` |
| `headlesschrome` UA regex | UA-parser rule → `"Headless"` browser tag |
| `device_id`, `session_id`, `event_id`, `amplitudeOSName` | Amplitude event envelope |
| `https://fp.coinbase.com/web/v3/${e}` + `scriptUrlPattern: .../loader_v<loaderVersion>.js` | Dynamic ESM import of remote fingerprint SDK; `endpoint:"https://fp.coinbase.com"` |
| `createHmac`, `randomBytes`, `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` | HMAC + base32 (TOTP-style) helpers |
| `wss://ws-feed.exchange.coinbase.com`, `https://api.exchange.coinbase.com` | Exchange endpoints; `usm-session` health probe |

**Kraken — device-bound crypto & PoW**

| Symbol / string | Mechanism |
|---|---|
| `kraken-device-bound-key-account-scope\0${e}\0${r}` | SHA-256 digest input binding key to account scope |
| `generateKey({name:"ECDSA", namedCurve:"P-256"})` | WebCrypto keypair; validator `ei` enforces `extractable===("public"===type)`, `usages[0]===("private"?"sign":"verify")` |
| `KEY_OPERATION_FAILED` | Thrown on any digest/key failure |
| `crypto.getRandomValues(n)` → `getUint32(0)>>32-e.difficulty!=0` | PoW loop; `console.timeEnd("PoW")`; returns `{solution: hex, attempts}` |
| `headers:{"x-pow": r.solution}` | PoW solution attached to request |
| `__playwright` in window | Bot-detection probe |
| `Marlin="marlin"`, `Sandbox`/`Production`, `IDENTITY_VERIFICATION`, `TWO_FA_UPDATE` | Third-party risk vendor enum + event taxonomy |

### 3. Killer Quirks & Novelties

- **The fingerprint engine is a decoupled loader.** Coinbase's `new Function("url","return import(url)")` is a deliberate CSP/`eval`-adjacent escape hatch: the real v3 fingerprint code lives at `fp.coinbase.com/web/v3/<version>/<apiKey>/loader_v<loaderVersion>.js`. Static RE of the main bundle tells you *where* it phones home, not *what* it collects. Version + apiKey are runtime-injected.
- **Sentry's own XHR proxy self-tags.** The `sentry_key` match on POST URLs prevents the SDK from instrumenting its own uploads — a clean pattern worth copying.
- **Kraken's PoW is real, not decorative.** `getUint32(0)>>32-difficulty` is a standard leading-zero-bits check; `attempts` is returned for telemetry. Difficulty is server-supplied per challenge.
- **Device-bound key is account-scoped, not device-scoped.** The `\0`-delimited digest binds the ECDSA key to `account-scope + accountId + something`, and the `extractable` validator hard-rejects any key that leaks private material — a solid WebCrypto hygiene pattern.
- **`__playwright` check is a one-liner.** No obfuscation, no timing tricks — just `"__playwright" in window`. Trivially bypassed, but signals intent.
- **Kraken's `Marlin` enum is a vendor-name leak** in an otherwise crypto-focused bundle — the risk vendor is named in plaintext alongside `Sandbox`/`Production` environment switches.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The **`extractable`/`usages`/`namedCurve` validator** (`ei`) before trusting any WebCrypto key — cheap, catches misuse.
- **Account-scoped digest binding** (`kraken-device-bound-key-account-scope\0...`) for device keys — prevents cross-account key reuse.
- **Self-tagging XHR proxy** (`sentry_key` guard) so your telemetry doesn't instrument itself.
- **PoW with `attempts` telemetry** — server-supplied `difficulty`, client returns `{solution, attempts}`.

**Avoid:**
- **`new Function("url","return import(url)")` for remote SDK loading** — it's a CSP hole and makes static analysis (and your own incident response) blind. Use a pinned `<script type="module">` or import map.
- **Plaintext vendor enums** (`Marlin`, `Sandbox`/`Production`) in shipped bundles — free intel for anyone profiling your risk stack.
- **`"__playwright" in window`** as a bot signal — one-line bypass; pair with behavioral/timing checks or drop it.
- **`Math.random()` for `sampleRand`** in trace propagation — fine for sampling, never for anything security-adjacent.


---

## 15. ClickFraud Cohort (`c-adsco-bundle.js`, `cg-api`, `tg.js`, `oraami-tracker.js`) — Adscore, ClickGUARD, Embedded FingerprintJS OSS & Oraami UUIDv8

### 1. Headline Discovery

Two independent anti-fraud stacks fell out of this cohort: a **TrafficGuard `tg.js` v2.14.3** fingerprinting module (116 KB, no WASM) and a **ClickGuard** client (`cg-api`, ~114–120 KB, no WASM) that ships a full proof-of-work challenge solver plus a sandboxed verification widget. Neither uses WebAssembly — all the crypto, fingerprinting, and challenge logic is plain JS, which means the entire trust model is readable end-to-end.

### 2. Exact Unpacked Mechanics

**TrafficGuard `tg.js` (module `javascript_tag` v2.14.3, `moduleFileName:"tg.js"`)**
- Fingerprint source list, verbatim: `touchSupport, userAgentData, languages, colorDepth, deviceMemory, devicePixelRatio, hardwareConcurrency, screenResolution, timezoneOffset, timezone, sessionStorage, localStorage, indexedDB, openDatabase, cpuClass, platform, doNotTrack, adblock, webdriver`.
- Timing knobs: `fbPageviewFingerprintTimeoutMs:1e3`, `fbPageviewMinDelayMs:1e3`.
- Feature-probe heuristics gated on `>=3` / `>=2` matches: `DOMRectList`, `RTCPeerConnectionIceEvent`, `SVGGeometryElement`, `ontransitioncancel`, `MediaSource`, `webkitRequestFullscreen`, `SharedWorker`, `onorientationchange`, `orientation`.
- Audio fingerprint: `OfflineAudioContext`/`webkitOfflineAudioContext`, 1-channel 5000-sample 44100 Hz buffer, `triangle` osc @ `1e4`, `DynamicsCompressor` (`threshold -50`, `knee 40`, `ratio 12`).
- WebGL: `WEBGL_debug_renderer_info` → `UNMASKED_VENDOR_WEBGL` + `UNMASKED_RENDERER_WEBGL`, then `WEBGL_lose_context.loseContext()` cleanup.
- Bot checks: `navigator.webdriver`, `documentElement.getAttribute("webdriver")`, `_phantom`/`callPhantom`, `screen.availWidth/availHeight`.
- Telemetry fields: `browserIsPrivacyEnabled` (`bipe`), `browserIsHeadless` (`bih`), `sis`, `partnerCid` (`pci`), `eventRevenueUsd`, `isConversion` (`isc`), `goalId` (`gid`).

**ClickGuard `cg-api`**
- Global API: `window.clickguard.getResponse(el)` / `.reset(el)`, default selector `.clickguard-captcha`, response field via `data-response-field-name`.
- Widget: `<iframe title="ClickGuard verification widget" sandbox="allow-scripts">`, 360×60, "ClickGuard Security Check / Verify you are human to continue".
- Automation probe returns `{webdriver, headless, automationControlled}` from `_phantom`, `callPhantom`, `/HeadlessChrome/`, `__selenium_unwrapped`, `selenium`, `domAutomation`, `domAutomationController`.
- Native-code tamper check: regex `/\{\s*\[native code\]\s*\}/` against `Function.prototype.toString.call(fn)`.
- PoW: `challenge` action with `seed` + `difficulty`; `challenge_type === "interactive"` branch; returns `{nonce, hash}` (hex, `padStart(2,'0')`).
- Fingerprint bundle: WebGL renderer, `OfflineAudioContext` hash, `screen.width/height`, `incognito` detection (storage-persistence signals), `navigator.connection`/`mozConnection`/`webkitConnection`.
- Endpoint: `https://api.clickguard.ai`.

### 3. Killer Quirks & Novelties

- **PoW is the gate, not the widget.** The `challenge`/`seed`/`difficulty`/`nonce`/`hash` loop is a client-side hashcash solver — the human checkbox is theater layered on top of a computational cost.
- **`WEBGL_lose_context` cleanup** in TrafficGuard is a deliberate anti-detection courtesy: grab the renderer string, then kill the context so the page doesn't leak a live GL surface.
- **`native code` regex** is the classic hook-detector — any patched `Function.prototype.toString` (Puppeteer stealth, etc.) trips it.
- **`SharedWorker` absence as an Android signal** — a weirdly specific mobile-emulation tell bundled with `onorientationchange`.
- **Deobfuscation artifacts are loud**: the "deobfuscated" build has string-table corruption (`document["chromeos"]`, `document["#ef4444"]`, `"iPhone"` as a property) — the obfuscator's string array got misaligned, which is itself a fingerprint of the build pipeline.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:** the `WEBGL_debug_renderer_info` → `loseContext()` pattern; the `native code` regex tamper check; the `{webdriver, headless, automationControlled}` tri-state probe; the `data-response-field-name` indirection for captcha response fields; the seed/difficulty PoW contract.

**Avoid:** the `>=3`/`>=2` feature-count heuristics (brittle, easy to spoof); the string-table obfuscation that corrupts its own output; the `_phantom`/`callPhantom` checks (dead since PhantomJS); and shipping the full fingerprint + PoW solver in cleartext JS with no WASM boundary — every probe here is trivially patchable at runtime.
