# Deep Static Bundle Teardowns — 7 Heavyweight Unpacks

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
