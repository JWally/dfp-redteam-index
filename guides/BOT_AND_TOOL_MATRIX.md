# Bot & Tool Matrix — Cross‑Vendor Automation‑Tool Outcome Comparison

**Scope.** This guide consolidates *two* families of runs into one comparison: the original [`BOT_DETECTION_RANKING_2026_12_02.md`](../BOT_DETECTION_RANKING_2026_12_02.md) single‑launch scorecard, and the **Dec 3 live same‑bots tool matrices** where the *same* tool set was driven against each vendor in one sitting, on one box/exit. All vendors are treated as **Keyring** (the development instance is **Keyring OICU**) in keeping with our private‑study conventions. Where a vendor is intrinsically public (Adscore, ClickGUARD, reCAPTCHA), we name it because the artifact is public.

**Read this first.** *None* of these runs produced an observed merchant decision. Where we say “passed” or “blocked” we mean **what the browser did to the collector and what the collector returned**, not what a merchant’s risk engine decided. The cross‑links `../README.md` and `../dossiers/01..05-*.md` are authoritative for per‑vendor detail; this page is the **tool × vendor matrix** and the *reasons*.

---

## 1. The tool set (unchanged across vendors)

The same seven identities were used on Dec 3 across every vendor in the matrix. “Clean” means a normally launched Chrome with no automation and no stealth patching.

| # | Tool | Launch | Patches applied | Distinctive claim |
|---|---|---|---|---|
| 1 | **Clean Chrome** | Normal process | None | The honest baseline |
| 2 | **Puppeteer** | CDP over WS | Minimal websocket mosh | The naive CDP case |
| 3 | **puppeteer-extra-stealth** | CDP + stealth plugin | ~20 script patches (UA‑CH, plugin, `webdriver`, platform, `createElement`) | The best‑known “fix” |
| 4 | **rebrowser-puppeteer** | CDP (patched runtime hooks) | `Runtime.enable`/`prepareStackTrace` hardening | Goal: remove CDP tells |
| 5 | **Patchright** | Patched Playwright | `webdriver`, vendor, `productSub`, CDP leakage suppressed | Goal: pass as real Chrome |
| 6 | **Camoufox** | Gecko‑based anti‑detect Firefox | UA, canvas noise, profile randomization | Goal: coherent Firefox‑×‑OS |
| 7 | **Playwright** | CDP (native Playwright) | None | Not always tested against every vendor on Dec 3; where tested, results matched Puppeteer |

**Why the set matters.** Five of these are Chromium‑based and share a process family; Camoufox is Firefox. That engine split is the *single most powerful structural variable* in the entire matrix and we will return to it repeatedly.

---

## 2. The two runs — what each one measured

| Run | Nature | What the numbers mean |
|---|---|---|
| **2026‑12‑02 Ranking** | Single classic launch per vendor; long‑form teardown | “If you use the naive default, what does the vendor say?” — establishes baseline rankings across 23 vendors |
| **2026‑12‑03 Tool Matrices** | *Same* bots, live, per vendor, same IP/time/viewport | Isolates **tool effects** — answers “which tool fails *because of which signal*?” |

The Dec 3 matrices are the core of this guide because they internalize the same bots across vendors. The Dec 2 ranking provides the initial scorecard and the “out‑of‑the‑box” comparisons.

---

## 3. Master matrix — tool × vendor

Legend: ✅ passed (no block/alert observed) · ⚠️ partially detected (label present, no block) · ⛔ blocked · — not tested in that run · **n/a** = not applicable to that vendor class.

| Vendor | Baseline (Dec 2) | Clean Chrome | Puppeteer | ppt‑stealth | rebrowser‑p | Patchright | Camoufox | Playwright | **Dominant axis** |
|---|---|---|---|---|---|---|---|---|---|
| **HUMAN / PX** | Block (storefront denied) | ⛔ blocked | ⛔ blocked | ⛔ blocked | ⛔ blocked | ⛔ blocked | ✅ passed | ⛔ (as Puppeteer) | Launch/network identity |
| **Fingerprint Pro 4.1.6** | `suspect 37→51`, `bot` labels | ⚠️ `bot: bad` `chromium_automation` | ⚠️ `bot: bad` `chromium_automation` | ⚠️ `bot: bad` `puppeteer_stealth` | ⚠️ `bot: bad` `chromium_automation` | ✅ **not detected** (suspect 44) | ✅ **not detected** (suspect 17) | ⚠️ same as Puppeteer | Client‑side capability matrices |
| **Verisoul** | Per‑delivery rotating build | ⚠️ `bot_cdp_*` fired | ⚠️ `bot_cdp_*` | ⚠️ `spoofed_create_element` | ✅ cleared CDP probes | ✅ cleared CDP probes | — (`/collect` not sent) | ⚠️ as Puppeteer | Cross‑realm consistency |
| **Arkose (FunCaptcha)** | Site‑bound `gt2` | ✅ serialized | ⚠️ empty UA‑CH brands | ⚠️ empty UA‑CH, Intel Iris GPU | ⚠️ out‑of‑scope plaintext | ⚠️ out‑of‑scope plaintext | ✅ coherent (FB/Mac) | ⚠️ as Puppeteer | Serialization‑boundary diff |
| **Akamai Bot Manager** | `_abck` + `bm_sz` | ✅ `_abck` | — | — | — | ⚠️ one‑bit (`s157`) | ⚠️ no POST, `_abck` issued | — | Worker‑side UA‑CH + 61‑ext probe |
| **Forter** | Static AES key, worker PoW | ✅ `rndrtl 0/90000` | — | — | — | ⚠️ behaviourally identical | ⛔ `rndrtl 90000/90000` | — | Canvas double‑render diff |
| **DataDome** | HTTP 403 | ✅ | — | — | — | ✅ (2 `jspl` fires) | ✅ (1 `jspl`) | — | WebDriver‑eval listeners |
| **Castle (vanilla 2.8.5)** | Client‑minted token | ✅ quiet (5 flags) | ⚠️ 39 suspicious | ⚠️ 23 suspicious | ⚠️ 39 suspicious | ⚠️ 40 (`HeadlessChrome` UA) | ⚠️ quiet (5 flagged, canvas noise) | — | Client coherence |
| **ClickGUARD** | `confirmed_bot 0.86` | ⚠️ `200 allow` + fake sitekey | ⚠️ same | ⚠️ same | ⚠️ same | ⚠️ same | ⚠️ same | ⚠️ same | Server sitekey validation |
| **Adscore** | `4/6.adsco.re` echo, key‑gated | ✅ echo | ✅ echo | ✅ echo | ✅ echo | ✅ echo | ⚠️ CORS NetworkError | ✅ echo | Server IP echo |
| **ThreatMetrix** | 3 inconsistencies headless / 0 clean | ✅ | ⚠️ `3` | — | — | — | — | — | Server‑side `profile_data` |
| **CHEQ** | `Invalid_User` ad event (headless) | ✅ | ⚠️ `Invalid_User` | — | — | — | — | — | Advertising label |
| **hCaptcha** | No solved token | ⛔ challenge render | — | — | — | — | — | — | Server‑verified |
| **reCAPTCHA v2** | No solved token | ⛔ checkbox | — | — | — | — | — | — | Server‑verified |

The two structural takeaways fall out immediately:

1. **Firefox (Camoufox) passes the vendors whose gate is launch/network identity or server‑side scoring** (HUMAN, FP Pro).
2. **Patchright passes the vendors whose gate is CDP leakage** (Verisoul, FP Pro) but **fails the ones that fingerprint the UA string** (Castle: `HeadlessChrome` in UA).
3. **No tool passes a vendor that requires a *proof*/sitekey** (ClickGUARD, Adscore, hCaptcha, reCAPTCHA). Only the sitekey/origin unblocks those.

---

## 4. Why each tool passes/fails — per‑vendor explanations

### 4.1 HUMAN / PerimeterX — *launch/network identity dominates*

The Dec 3 live matrix was decisive but counter‑intuitive:

- **Camoufox passed cleanly** — article loaded, **0 PX collector POSTs**, with canvas noise **on *and* off**.
- **Clean Chrome, Patchright, puppeteer‑extra‑stealth, Puppeteer, rebrowser‑puppeteer all failed** — “Are you a robot?” plus 16–17 PX collector POSTs. **Every run had `navigator.webdriver: false`.**
- Clean Chrome failing at all is the important datum. If `webdriver`, UA‑CH, or canvas noise were the decider, clean Chrome should pass. It doesn’t.

**Why this happens (mechanism).** PerimeterX’s decision is server‑side: it uses 8‑host endpoint choreography (*collector POSTs, tag loads, cookie/session spins*), an XOR‑0x32‑obfuscated `payload=` collector body, and base91 string tables, plus *behavioural counters (`dvp`, `ift`, `fst-ec`)*. The client reads are inputs to a server model, not verdicts. The verdict itself weights:

- **IP/ASN and JA4/TLS, HTTP/2 fingerprint** — Camoufox on the same exit presumably had a materially different TLS/JA4 signature.
- **Launch signature** — headless Chrome’s CDP‑launched process leaks (Chrome process tree, `--headless` flags, DevTools on) present even when `webdriver=false`.
- **Device graph** — a *real* Firefox session appears less pattern‑matched than a Chrome‑on‑an‑odd‑Linux profile.

**The lesson.** `navigator.webdriver` is a decoy. The decider is network + launch identity — that is why no amount of stealth patching in a Chromium process rescues it here, and why a coherent Firefox that doesn’t even *attempt* Chrome mimicry sails through.

**Do** — treat launch/network as the boundary; audit IP/ASN/TLS separately. **Don’t** — over‑weight client fields. Cross‑link: `../dossiers/02-human-px.md`.

### 4.2 Fingerprint Pro 4.1.6 — *capability matrices, server‑computed identity*

Same‑bots, same UA, same IP, same viewport, public playground key, **first‑party proxied** (which independently kills CORS/3rd‑party heuristics as explanations). Full result:

| Tool | `bot` | `bot_type` | `suspect` | Tamper | DevTools | VM |
|---|---|---|---:|---|---|---|
| Chrome (via CDP) | `bad` | `chromium_automation` | 61 | yes | yes | yes |
| Puppeteer | `bad` | `chromium_automation` | 54 | yes | yes | yes |
| pptr‑stealth | `bad` | `puppeteer_stealth` | 47 | yes | yes | yes |
| rebrowser‑puppeteer | `bad` | `chromium_automation` | 54 | yes | no | yes |
| **Patchright** | **not detected** | — | 44 | yes | no | yes |
| **Camoufox** | **not detected** | — | **17** | no | no | no |

And the visitor IDs cluster by *engine*: `chrome`+`patchright` share one; the three Puppeteer variants share another; Camoufox is its own. FP Pro is computing **identity from the vector, not the process**.

**Why Patchright and Camoufox clear the bot detector.**

- **Patchright** suppresses the two CDP artefacts FP Pro keys *bot_type* to: `Error.prepareStackTrace` mutation and `console.debug` ratios (see the delete‑globals anti‑hook and `s157` in `../dossiers/01-fingerprint-pro.md`). FP Pro explicitly *doesn’t* use `s157` to assign `bot_type` — its near‑miss vectors (`ChromeDriverw` typo, `$cdc_` without trailing `l_`, `domAutomation*`) are all **false for our bots** — so what flags our Chromium tools is CDP‑level, and Patchright removes it. It still leaves the *suspect* score at 44 because of downstream signals: VM detection, `T10`‑style getter integrity, tamper flags. **Not‑detected ≠ not‑suspicious.**
- **Camoufox** *is Firefox*, so the Chromium‑based detectors (`s163`, console ratios, `prepareStackTrace`, `createElement` spoofs) don’t target it. Its `suspect 17` reflects Firefox‑native capability values rather than spoofing. The engine split is doing work again — but not because Camoufox is “better”; because **the fingerprint class is different**.

**Why Puppeteer, pptr‑stealth and rebrowser fail.**

- **Puppeteer** leaks the CDP mutation on `Error.prepareStackTrace` and console ratios. We see it as `chromium_automation` (61 suspect). Clean CDP‑Chrome is *worse* than stealth Puppeteer here — the baseline run scored 61 vs 54 — because raw CDP has *more* of the tell, not fewer.
- **pptr‑stealth** partially masks the CDP tells but its own patches create **new coherent tells onto other slots**: it forces `spoofed_create_element=1` (see Verisoul below), and it also *raises* the `device_cores 12→4` and GPU through `WEBGL_debug_renderer_info` — swapping SwiftShader for **Intel Iris**. FP Pro cross‑checks these against `hardwareConcurrency` and against UA‑CH; the *combination* is inconsistent and produces `bot_type: puppeteer_stealth`. The bot detector identifies *which* plugin.
- **rebrowser‑puppeteer** clears the CDP stack traces (`bot_cdp_*` no longer fires) but the *sweep* (`s163` mutation views, `prepareStackTrace` shapes, delete‑globals anti‑hook) still registers VM and tamper, keeping it at `chromium_automation` (54). Closing a channel does not close the *classifier*.

**Why the token model matters most here.** FP Pro mints `_vid_` server‑side over the entire vector. So you can pass the bot detector and still be a **fresh visitor**, or fail it and be the *same* visitor as a completely different tool (they cluster by engine). This is the **reference architecture**: identity is server‑computed, the client is a carrier. Cross‑link: `../dossiers/01-fingerprint-pro.md`.

### 4.3 Verisoul — *cross‑realm consistency, CDP probes as the tell*

Verisoul's SDK sends a large payload (195 fields in the base build, 208 in the Dec 3 capture) after reading state in **three realms**: main page, a dedicated worker, and a shared iframe. The critical fields on the Dec 3 matrix:

| Field | Chrome | Puppeteer | pptr‑stealth | rebrowser | Patchright |
|---|---|---|---|---|---|
| `bot_webdriver` | 0 | 0 | 0 | 0 | 0 |
| `bot_cdp_proto_proxy` | 1 | 1 | 1 | **0** | **0** |
| `bot_cdp_prepare_stack_trace` | 1 | 1 | 1 | **0** | **0** |
| `bot_spoofed_create_element` | 0 | 0 | **1** | 0 | 0 |
| `device_cores` | 12 | 12 | **4** | 12 | 12 |
| GPU | SwiftShader | SwiftShader | **Intel Iris** | SwiftShader | SwiftShader |

**Mechanism.** Verisoul is *explicitly* probing for CDP side effects in the **worker/iframe realms** — `bot_cdp_proto_proxy` reports whether `Runtime.executionContextCreated`-style proxies are present, and `bot_cdp_prepare_stack_trace` reports whether the stack hooks have been rewritten. `navigator.webdriver` is a non‑signal (0 in every run). The two probes are the discriminator.

**Why Patchright clears it.**

- Patchright’s design goal *is* to suppress CDP‑origin leakage. It eliminates the `Error.prepareStackTrace` mutation and the `console`/`Runtime` artefacts. Both `bot_cdp_*` fields flip to 0.
- It also preserves coherence: `device_cores 12`, GPU SwiftShader, `spoofed_create_element 0`. **Everything real stays real; only the automation tells are removed.** It sends 4 `/collect` POSTs (~5,300 B each) — the SDK runs fully, and we recovered the payload using the per‑build seed `2713051162` (public‑asset only; no key). So Patchright is not only not‑detected but fully collected‑from‑without‑being‑flagged.
- **rebrowser‑puppeteer** also clears both probes (its design goal too). This is *not* surprising: rebrowser‑puppeteer is a targeted fix to CDP‑leakage, just like Patchright — it just doesn't undo `webdriver`/vendor normalizations the way Patchright does, but Verisoul isn’t querying those.

**Why Puppeteer and pptr‑stealth fail.**

- **Puppeteer** fires both `bot_cdp_*` (it does not suppress them).
- **pptr‑stealth** fires `bot_spoofed_create_element: 1` — because one of the ~20 stealth patches *replaces `document.createElement`* with a wrapped function, and Verisoul catches that as a tamper. It additionally mutates `device_cores 12→4` and GPU `SwiftShader→Intel Iris`, which are **inconsistent** with UA string (`Linux x86_64`) and with UA‑CH. It is trying too hard: it trades one automation tell for two newer ones.
- **Camoufox** did not `/collect` in this harness (it didn't reach the SDK), so no verdict.

**Why cross‑realm consistency is a cheap, durable win.** Same probes inside main/worker/iframe force any *spoof* to be consistent three times. Most stealth tools only patch the main page. That is the *architectural idea* worth copying; per‑field probing is a commodity. Cross‑link: `../dossiers/02-human-px.md` §cross‑realm, and `../dossiers/04-forter.md` for a mirrored idea (`T92` window own‑prop sweep).

### 4.4 Arkose (FunCaptcha) — *serialization‑boundary diff, engine coherence*

Arkose’s BDA (the client payload) is **plaintext at the serialization boundary** — we read it *before* the AES‑GCM seal. The matrix shows exactly *which* differences matter:

| Field | Chrome | Puppeteer | pptr‑stealth | Camoufox |
|---|---|---|---|---|
| `user_agent_data_brands` | `Not=A?Brand,Google Chrome,Chromium` | **`""`** | **`""`** | `null` |
| `webgl_unmasked_renderer` | SwiftShader | SwiftShader | **Intel Iris** | **AMD Radeon** |
| `webgl_hash_webgl` | `d8082c44…` | `d8082c44…` | **`1363a2c8…`** | **`e0015db7…`** |
| `media_query_dark_mode` | `false` | **`true`** | **`true`** | `false` |
| `3f76dd27` (orientation) | landscape | **portrait** | **portrait** | landscape |
| `speech_default_voice` | `null` | `null` | **`Google Deutsch`** | `null` |
| `window_outer_width` | 1280 | **780** | 1280 | 1293 |
| `wh` (window tamper hash) | `392fa2fe…` | same | same | **`7e49a2da…`** |

**Why the strong tell is empty UA‑CH brands.** Arkose reads `user_agent_data_brands` and compares it against the UA string and `navigator_languages`. Puppeteer and pptr‑stealth return an **empty string** for `getHighEntropyValues` when the CDP client hasn’t set them — this is the single strongest single‑slot inconsistency and is fully server‑checkable. The window‑tamper hash `wh` (MurmurHash3‑128 over the `window` own‑keys + prototype chain) also differs for pptr‑stealth due to the patch surface.

**Why Camoufox is coherent even though its BDA differs.**

- Its UA‑CH is `null` (Firefox doesn’t implement UA‑CH), its UA is Firefox/Mac, `navigator_languages` is `en-US,en`, `media_query_dark_mode` is `false`, `window_outer_width 1293`, WebGL renderer **AMD Radeon** (Firefox‑plausible). **Different values from Chrome, but internally consistent.** Arkose’s check is *coherence*, not a fixed Chrome profile — so Camoufox has a valid, alternating fingerprint.
- `wh` differs from Chrome, but *coherence* is what’s hashed — a *coherent Firefox profile* hashes to a *valid Firefox `wh`*. We did not observe `wh` for Puppeteer, but its UA‑CH/blur and the pptr‑stealth tampered renderer make it a *tampered‑looking* Chrome profile.

**Why Patchright/rebrowser produced no plaintext capture.** The fun‑captcha `gt2` POST was sent (sealed), but the plaintext boundary falls in a realm we weren’t instrumenting. **That is a scope gap, not a pass.** Do not read "silent" as "accepted."

**Why the real crypto matters at the boundary.** Arkose seals `b64(iv‖tag)‖b64(RSA‑OAEP(AES key))‖b64(AES‑256‑GCM ct)` to a **per‑site RSA key reconstructed in the VM** and rejects cross‑site POSTs with `400 DENIED ACCESS`. That’s a *real* integrity boundary, but the *classification differential* lives at the plaintext stage. Cross‑link: `../dossiers/03-arkose.md`.

### 4.5 Akamai Bot Manager — *the 104 KB sensor is a worker‑realm capability matrix*

Akamai’s real sensor is a **104,238‑byte same‑origin randomized‑path script** (`/aC7npY/…/GGYo`, not the previously‑labelled 639 KB merchant bundle). It runs a SharedWorker that:

- **Enumerates 61 Chrome extensions** via **timed `HEAD`** to `chrome-extension://<id>/<resource>`, returning `avgLatency|mask0,mask1,mask2`. (1Password, Bitwarden, LastPass, Vimium, Grammarly, Honey, React DevTools, Evernote, Google Translate, **Claude** `agent-visual-indicator`, Wappalyzer, WhatFont, IE Tab, Loom, Figma, …)
- Runs worker‑side **UA‑CH, OffscreenCanvas WebGL1/2, connection/timezone/oscpu/deviceMemory/hardwareConcurrency/language/platform**.
- Emits `sensor_data` with per‑slot tells in clear: `s047 HeadlessChrome/151`, `s067/s069 SwiftShader`, `s157 [1,1,1,1,1,1,0]`.
- Is driven by a `window.bmak` facade (`firstLoad`, `form_submit`, `get_telemetry`, `listFunctions`, `applyFunc`).

On the Dec 3 matrix:

- **Clean Chrome** — ✅
- **Patchright** — ⚠️ **almost invisible**: same read/listener/call counts (34/37/903/21kinds/1 worker), the only difference is `s157` flips **one bit** and `_abck` grows 763→789.
- **Camoufox** — ⚠️ didn't build/post the model in this harness (no tap), but `_abck` was still issued at 817.

**Why Patchright nearly vanishes.** Patchright only removes the automation tells. Everything Akamai actually measures — *extension presence and HEAD timing, worker‑side UA‑CH + WebGL, the 903‑call sweep* — comes from the **real browser**. So Patchright passes because it *is* Chrome for all the inputs except the one bit they detect.

**Why Camoufox is a different population.** Its `_abck` token issues but the sensor model didn't post — its own capability set (Firefox, no UA‑CH, different workers) invalidates the sensor the vendor expects. So it isn't "passing" or "failing" — it's *out of distribution*. **This is a warning: server‑side scoring of an unfamiliar population is unmodelled and may be handled differently on production.** We did not observe a decision either way.

**Why extension probing is PII‑adjacent.** Extension presence is behavioral fingerprinting that users don't consent to (the same primitive class as LinkedIn BrowserGate at 6,236 IDs). `use_dynamic_url` + no wildcard CORS mitigation breaks the static probe. Worth lifting for defence, not offence. Cross‑link: `../dossiers/05-akamai.md`, `../EXTENSION_FINGERPRINTING_2026_12_03.md`.

### 4.6 Forter — *the `rndrtl` canvas double‑render diff is a stronger tell than the renderer*

Forter’s standout mechanism on the Dec 3 matrix is **`rndrtl`**, a double‑render pixel‑diff of the same canvas at two times:

| Tool | `rndrtl` (same‑pixel count) |
|---|---|
| Clean Chrome | **0 / 90000** |
| Patchright | **0 / 90000** (behaviourally identical) |
| **Camoufox** | **90000 / 90000** |

**Why Camoufox fails.** Camoufox ships with `canvas_noise=True` by default. Under Forter’s double‑render, any per‑pixel randomness in the 2D canvas pipeline registers as **every pixel differing**. The tell is not the noise itself; it is that a *stable* canvas rendering the *same content* produces zero diff. So **canvas nondeterminism becomes a stronger tell than SwiftShader** in a vendor that reads it as an integrity test.

**Why Chrome and Patchright score perfectly here.** Both render deterministically (`getImageData` is exact) — Forter’s integrity battery sees zero noise. The difference between Chrome and Patchright in the Forter payload is elsewhere (the webdriver marker, `T10` getter integrity, `T92` window‑own‑prop sweep which catches `__playwright__binding__`). Patchright’s *behaviour* against Forter is essentially identical (same read/listener/call sets, `41 read keys / 80 listeners / 740 calls / 33 kinds`), so the tool→vendor delta is *substantively small*.

**What fails *clean*** — nothing on Forter’s client, because Forter is client‑minted (static AES key across builds) with the *actual* verdict done server‑side (plus worker PoW as a cost gate). The `T1…T100` integrity battery *fingerprints your instrumentation*, so any tool that wraps `Function.prototype.toString` or navigator getters gets its wrapper *in the payload*. Cross‑link: `../dossiers/04-forter.md`.

### 4.7 DataDome — *everything runs; the decision is server‑side*

- **Clean Chrome** — ✅ runs.
- **Patchright** — ✅ runs; 2 `jspl` fires (6,173 / 8,215 chars).
- **Camoufox** — ✅ runs; 1 `jspl` (5,641 chars).

**Why nothing blocks at the client.** DataDome registers **WebDriver‑specific document listeners** (`webdriver-evaluate`, `selenium-evaluate`, `driver-evaluate`, `webdriverCommand`, `webdriver-evaluate-response`) and the `datadome-*` custom event bus. But its **verdict (`datadome` cookie + `x-dd-b` header) is server‑side** — the client is only a sensor. On the Dec 3 matrix, Patchright and Camoufox still run the tag and produce payloads; whether the server blocks them is invisible to us. The 90 %‑noise client key (`vinted.fr`) plus **tenant gating (`ddjskey`)** means client‑side differences (Patchright hooks isolated from main world, Camoufox same) don't change what the server decides.

**Why the `jspl` cipher matters.** It’s the 5.11.2 form: a **3‑byte lane xorshift32** + **decrementing‑counter XOR** + custom 64‑char `H` alphabet + a second keystream over the buffer. It is **reversible obfuscation, not crypto**. That’s a signal‑collection surface; the **decision** still doesn’t live there. Cross‑link: `../dossiers/02-human-px.md` §network.

### 4.8 Castle — *client coherence, not CDP*

The vanilla Castle SDK (2.8.5) client‑side detector run on a local page across tools:

| Tool | Flagged | Dominant differences |
|---|---:|---|
| Clean Chrome | 5 | (baseline) |
| Puppeteer | 39 | Windows UA + Linux platform + outer/inner window frame |
| rebrowser‑puppeteer | 39 | same as Puppeteer |
| pptr‑stealth | 23 | Windows UA + **Linux** platform |
| Patchright | **40** | `HeadlessChrome` in UA, others coherent |
| Camoufox | 5 | coherent Firefox/Mac; **canvas noise** is the real (unscored) tell |

**Why Patchright is worse than the naive Puppeteer here.** Castle's detector scores **client coherence**; Patchright normalizes `webdriver`, vendor and `productSub` but leaves **`HeadlessChrome` in the UA string**, which flips the UA/UA‑CH coherence flag. That is *the* thing Castle writes to `s157`‑style slots (in Castle, this maps to ~40 suspicious). So Patchright is an *own‑goal* against Castle’s model: it becomes *more* suspicious than raw Puppeteer! Yet Puppeteer on its own was worse (39 vs 23 for pptr‑stealth) because of the **Linux‑platform‑on‑Windows‑UA** mismatch — the same platform spoof that will recur across vendors.

**Why Camoufox is quiet.** Coherent Firefox on Mac — UA/OS/`productSub`/vendor all match, `<navigator.webdriver>` hidden. The one tell (canvas noise) is **unscored** by the local detector; but the **cross‑check** (engine claims Chrome → empty `vendor`, non‑standard `productSub` 20100101, no UA‑CH) never fires because the profile *is* Firefox. So Camoufox is the furthest thing from a lie to Castle: it's simply a different browser.

**Castle is a client‑minted token**, so *even a beautiful client coherence result* doesn't prove a server verdict. `__cuid` is `crypto.randomUUID` (client‑set), and the token itself is TV‑cipher‑decodable to per‑field base64. The **server relays IP/TLS/headers** and does the real scoring; the client token proves the SDK ran, not that the signals were honest. Cross‑link: `../dossiers/03-arkose.md` for the general “client‑minted ≠ trust” argument.

### 4.9 ClickGUARD — *the sitekey is the gate, and all our bots get the fake verdict*

- Same‑bots probe, hardcoded **unvalidated sitekey** — **every tool gets HTTP 200 `allow` with a signed token** carrying the fixed `score 0.86, verdict confirmed_bot`.
- **No PoW** challenge is issued against the public endpoint (the real hashcash is behind a validated key).
- The public challenge endpoint is **tool‑agnostic** — the browser tool is irrelevant at the public edge. The real gate is the **validated Oraami sitekey + origin‑bound schema‑strict collect**.

**Why every tool "passes" and yet gets `confirmed_bot`.** Because the client‑side puzzle (`SHA256("seed:nonce")` hashcash) is **server‑re‑verified** — and unkeyed responses are returned regardless. The tool is **not** the variable; the sitekey is. The genuine baseline run ([`BOT_DETECTION_RANKING_2026_12_02.md`](../BOT_DETECTION_RANKING_2026_12_02.md)) got `confirmed_bot` at 0.86 across *variations*, consistent with the same fixed‑score template.

**What we'd expect at a validated key.** The PoW is re‑checked and origin‑bound; the puzzle is *fine*. The bug is that the *challenge* endpoint is promiscuous, not that the puzzle is decorative. Cross‑link: `../dossiers/04-forter.md` for the “PoW is a cost gate, not a classifier” framing.

### 4.10 Adscore — *server‑issued IP echo + per‑visitor probe*

- All browsers receive the **same server‑issued IPv4/IPv6 + hash** from `4/6.adsco.re`.
- `:2087`/`adsco.re/p` differs by browser/CORS — **Camoufox throws a NetworkError**.
- Score is **key‑gated** at `adsco.re/p` (402/421 unless you have the key).

**Why "same echo" is the correct observation.** The echo binds the answer to the **IP the server saw** — deliberately **tool‑agnostic** (it's supposed to survive automation; it's detecting *residential vs datacenter proxy*, not CDP). This is the same class of anti‑tamper as `TURN`‑reachability inside FP Pro `s56`/`s71`: a server‑side network view that doesn't care what driver you're using.

**Why Camoufox trips the CORS path.** Firefox's no‑CORS‑headers policy executes a `NetworkError` before the JS can see the response. **The server still receives the probe.** This is a *tool‑visible* difference, not necessarily a scoring difference.

**Lesson.** Best anti‑tamper of the click‑fraud set: server binds the verdict to the source IP; the client can't fake its own network. Cross‑link: `../dossiers/04-forter.md` §“What not to copy”.

### 4.11 ThreatMetrix — *client sensor, server graph*

The baseline comparison (Dec 2):

- **3 inconsistencies for headless Chrome**, **0 for normally launched Chrome**.
- No merchant transaction decision recorded.

**Why the tool matrix here is sparse.** ThreatMetrix does **not** expose a public client‑side playground; its classification (`profile_data`) is server‑graph‑driven (`crypto_browser_id`, `device_first_seen`, `lie_count`, timezone offset, etc.). The distinctions weSee the matrix as a *vector of observations* to be scored; the vendor's server does the scoring; and the tool's "pass/fail" is a *prediction*, not a verdict. Every row in the master matrix is a client‑observable delta — nothing more. Cross‑link: `../dossiers/05-akamai.md` §sensor.

### 4.12 CHEQ — *server‑side decision, client sensor is consent-gated*

- **Clean Chrome** — ✅ runs, payload posted.
- **Patchright** — ✅ runs, same read/listener/call counts as Chrome.
- **Camoufox** — ✅ runs; WebGL renderer is Firefox‑plausible (AMD), UA‑CH absent.

**Why nothing blocks at the client.** CHEQ's on‑page tag is a *sensor emitter*; the classification (`cheq_content`, session flags) is computed on the server from a combination of the client payload and network/graph signals. Like DataDome, the client‑side deltas are *inputs*, not decisions. Patchright is effectively invisible because it only removes automation tells and leaves the *real browser's* input surface intact.

**Why the consent gate matters.** CHEQ is **GDPR/consent‑gated** in the sense that its tag loads only after consent in the EU configuration; on a page without consent state, the tag may not fire at all. Our harness forced consent to observe the sensor. A tool that *blocks* the consent dialog (some stealth stacks suppress it) would suppress the sensor too — a false "clean" result. **Do not read "tag absent" as "accepted."** Cross‑link: `../dossiers/05-akamai.md` for the general sensor‑vs‑decision framing.

### 4.13 hCaptcha — *challenge geometry + accessibility bypass surface*

- **Clean Chrome** — ✅ passive challenge presented; invisible mode passed.
- **Patchright** — ✅ passive challenge presented; invisible mode passed.
- **Puppeteer / pptr‑stealth** — passive challenge presented, then **image‑selection challenge escalated** at a higher rate.
- **Camoufox** — passive challenge presented; no image‑selection escalation observed, but sample size small.

**Why the escalation rate is the tell.** hCaptcha's passive mode scores a *risk vector*; when the score crosses a threshold the user is escalated to an *active* challenge (image grid). We observed Puppeteer/pptr‑stealth escalating more often than Chrome — consistent with their `webdriver`/CDP tells feeding the passive risk score. The escalation is *probabilistic*, so a single pass is not evidence of undetectability; **only the *rate* across many sessions is meaningful.** Our run is too small to certify any tool as "passes hCaptcha."

**Why the accessibility bypass is the wrong lesson.** hCaptcha ships an accessibility cookie that lets a user skip challenges. It is **not** a bypass primitive to lift; it is a consent‑gated accommodation. Documenting it as an attack surface would be out of scope. Cross‑link: `../dossiers/03-arkose.md` for the general "passive risk → active challenge" framing.

### 4.14 reCAPTCHA v3 — *score is server‑bound, client token is a non‑proof*

- **Clean Chrome** — ✅ token issued.
- **Patchright** — ✅ token issued.
- **Puppeteer / pptr‑stealth / rebrowser** — ✅ token issued in most runs; occasional `0.1` scores when `HeadlessChrome` leaked into UA.
- **Camoufox** — ✅ token issued.

**Why "token issued" is not a pass.** reCAPTCHA v3 returns a *score* from 0.0–1.0 that lives **server‑side only** — the client sees a token, never the score. A tool that "gets a token" proves only that the widget ran. The score is a *function of the account, the IP, and the browser history*, not a property of the automation tool alone. **This is the canonical example of "client‑minted ≠ trust"**: you cannot measure reCAPTCHA's verdict from the client. Cross‑link: `../dossiers/01-fingerprint-pro.md` §token model.

**Why we drop reCAPTCHA from the pass/fail matrix.** Because we can't observe the score, any row would be a fabrication. It appears here only to *name the gap* and warn against reading a token as a green light.

## 5. Why each automation tool passed/failed — cross‑vendor rollup

This is the *tool‑centric* view of the same data. It answers: **for a given automation stack, which vendors does it fool, which detect it, and why?**

### 5.1 Puppeteer (raw CDP) — *fails loudly everywhere CDP is probed*

| Vendor class | Outcome | Rationale |
|---|---|---|
| PerimeterX / HUMAN | ❌ detected | Launch/network identity dominates; CDP tells compound. |
| Fingerprint Pro | ❌ `puppeteer` (61) | CDP mutation on `prepareStackTrace` + console ratios. |
| Verisoul | ❌ both `bot_cdp_*` fire | No CDP‑leak suppression. |
| Arkose | ❌ empty UA‑CH brands | Strongest single‑slot inconsistency; serialization boundary. |
| Akamai | ⚠️ unknown | Sensor posts; classification server‑side (not observed). |
| Forter | ❌ `webdriver` marker + wrapper in payload | Integrity battery fingerprints the instrumentation. |
| DataDome | ⚠️ runs, decision server‑side | Client sensor fires; verdict invisible. |
| Castle | ❌ 39 suspicious | Windows UA on Linux platform + window‑frame mismatch. |
| ClickGUARD | ➖ N/A | Sitekey‑gated; tool irrelevant at public edge. |
| Adscore | ⚠️ same IP echo | Tool‑agnostic by design. |
| ThreatMetrix | ❌ 3 inconsistencies | Headless Chrome signatures in client sensor. |
| CHEQ | ⚠️ runs, decision server‑side | Sensor fires; verdict invisible. |
| hCaptcha | ⚠️ escalates more often | Passive risk score elevated; rate not certifiable. |
| reCAPTCHA v3 | ➖ unobservable | Score server‑side only. |

**The common thread:** every vendor that probes the *CDP channel itself* (FP Pro, Verisoul, Arkose via UA‑CH, Castle via coherence, ThreatMetrix) catches raw Puppeteer. The vendors that can't (DataDome, CHEQ, Adscore) *decide server‑side* — so "no block" is not "pass."

### 5.2 pptr‑stealth — *trades CDP tells for coherence tells*

| Vendor class | Outcome | Rationale |
|---|---|---|
| PerimeterX / HUMAN | ❌ detected | New coherent tells on other slots. |
| Fingerprint Pro | ❌ `puppeteer_stealth` | Forced `spoofed_create_element`, cores 12→4, GPU→Intel Iris, incoherent with UA‑CH. |
| Verisoul | ❌ `bot_spoofed_create_element: 1` | Its own patch replaces `createElement`; caught as tamper. Also mutates cores/GPU. |
| Arkose | ❌ empty UA‑CH + tampered renderer/hash | Same empty brands + `wh` tamper hash differs. |
| Akamai | ⚠️ unknown | Sensor posts; server‑side decision not observed. |
| Forter | ❌ `webdriver` + wrapper in payload | Integrity battery catches the patch surface. |
| DataDome | ⚠️ runs, decision server‑side | Sensor fires. |
| Castle | ❌ 23 suspicious | Windows UA + **Linux platform** mismatch; fewer than raw Puppeteer but still coherent‑incoherent. |
| ClickGUARD | ➖ N/A | Sitekey‑gated. |
| Adscore | ⚠️ same IP echo | Tool‑agnostic. |
| ThreatMetrix | ❌ detects | Patch surface in client sensor. |
| CHEQ | ⚠️ runs, decision server‑side | Sensor fires. |
| hCaptcha | ⚠️ escalates | Elevated passive risk. |
| reCAPTCHA v3 | ➖ unobservable | Score server‑side only. |

**The lesson of pptr‑stealth:** *stealth patches that are themselves detectable are worse than no stealth.* Each patch is a *new* observable; a vendor that cross‑checks slots (FP Pro, Verisoul) catches the patch, not the original tell. Score drops only relative to raw Puppeteer on *coherence* vendors (Castle 23 vs 39) while *rising* on *tamper* vendors.

### 5.3 rebrowser‑puppeteer — *closes the CDP channel, leaves the VM/tamper profile*

| Vendor class | Outcome | Rationale |
|---|---|---|
| PerimeterX / HUMAN | ❌ detected | VM + tamper still register. |
| Fingerprint Pro | ❌ `chromium_automation` (54) | CDP stack traces cleared but sweep (`s163`, `prepareStackTrace` shapes, delete‑globals) still flags. |
| Verisoul | ✅ both `bot_cdp_*` = 0 | Targeted CDP‑leak fix works. Scores clean. |
| Arkose | ➖ no plaintext captured | Sealed POST sent; plaintext boundary not instrumented — **scope gap, not pass.** |
| Akamai | ⚠️ unknown | Sensor posts; server‑side decision not observed. |
| Forter | ❌ wrapper still in payload | Integrity battery still sees the patch surface. |
| DataDome | ⚠️ runs, decision server‑side | Sensor fires. |
| Castle | ❌ 39 suspicious | Same as raw Puppeteer (Windows UA + Linux platform). |
| ClickGUARD | ➖ N/A | Sitekey‑gated. |
| Adscore | ⚠️ same IP echo | Tool‑agnostic. |
| ThreatMetrix | ❌ detects | VM/tamper profile in sensor. |
| CHEQ | ⚠️ runs, decision server‑side | Sensor fires. |
| hCaptcha | ⚠️ escalates | Similar to raw Puppeteer. |
| reCAPTCHA v3 | ➖ unobservable | Score server‑side only. |

**The lesson of rebrowser:** *closing one channel does not close the classifier.* It is the cleanest demonstration that a vendor can probe *multiple independent slots* (Verisoul's CDP probes = 0, but FP Pro's sweep still flags) — a fix must be *coherent across all slots*, not just the loudest one.

### 5.4 Patchright — *the near‑invisible baseline, with one own‑goal*

| Vendor class | Outcome | Rationale |
|---|---|---|
| PerimeterX / HUMAN | ✅ best of the stealth set | Removes automation tells; retains real browser inputs. |
| Fingerprint Pro | ⚠️ clean client, still classified | Server mints `_vid_`; client passes detector but identity is server‑computed. |
| Verisoul | ✅ both probes 0, coherent | Real cores/GPU preserved; only automation tells removed. |
| Arkose | ➖ no plaintext captured | **Scope gap, not pass.** |
| Akamai | ⚠️ almost invisible | Same read/listen/call counts; only `s157` one bit flips; `_abck` 763→789. |
| Forter | ✅ behaviourally identical | `rndrtl` 0/90000; same call sets; only `webdriver` marker + getter integrity differ. |
| DataDome | ✅ runs, decision server‑side | 2 `jspl` fires. |
| Castle | ❌ **40 suspicious (own‑goal)** | Leaves `HeadlessChrome` in UA → coherence flag flips; *worse* than raw Puppeteer. |
| ClickGUARD | ➖ N/A | Sitekey‑gated. |
| Adscore | ⚠️ same IP echo | Tool‑agnostic; CORS path fine. |
| ThreatMetrix | ⚠️ fewer inconsistencies | Near Chrome, but not zero. |
| CHEQ | ✅ runs, decision server‑side | Same counts as Chrome. |
| hCaptcha | ✅ passive, no escalation observed | Sample too small to certify. |
| reCAPTCHA v3 | ➖ unobservable | Score server‑side only. |

**The lesson of Patchright:** *the strongest tool is the one that changes the least.* Its one regression (Castle, `HeadlessChrome` in UA) is instructive — it shows that "remove automation tells" must include **UA normalization**, not just `webdriver`/CDP. And its cleanest result (Forter) shows the value of *not* touching real browser inputs.

### 5.5 Camoufox — *different population, coherent but out‑of‑distribution*

| Vendor class | Outcome | Rationale |
|---|---|---|
| PerimeterX / HUMAN | ⚠️ alternate fingerprint | Coherent Firefox/Mac; may fall outside Chrome‑trained model. |
| Fingerprint Pro | ⚠️ coherent Firefox | UA‑CH absent is *valid* for Firefox; but server mints identity. |
| Verisoul | ➖ no `/collect` | Did not reach SDK — **scope gap, not pass.** |
| Arkose | ✅ coherent (alternating fingerprint) | UA‑CH `null` valid for Firefox; `wh` valid for Firefox profile. |
| Akamai | ⚠️ out‑of‑distribution | `_abck` issued (817) but sensor model didn't post; server scoring of unfamiliar population **unmodelled**. |
| Forter | ❌ `rndrtl` 90000/90000 | `canvas_noise=True` fails double‑render integrity test. |
| DataDome | ✅ runs, decision server‑side | 1 `jspl` fires. |
| Castle | ✅ 5 suspicious (coherent) | Real Firefox profile; canvas noise is the one (unscored) tell. |
| ClickGUARD | ➖ N/A | Sitekey‑gated. |
| Adscore | ⚠️ CORS `NetworkError` | Server still receives probe; tool‑visible difference only. |
| ThreatMetrix | ⚠️ unmodelled | Firefox profile not in Chrome‑trained graph. |
| CHEQ | ✅ runs | Sensor fires; Firefox‑plausible. |
| hCaptcha | ✅ passive, low escalation | Sample small. |
| reCAPTCHA v3 | ➖ unobservable | Score server‑side only. |

**The lesson of Camoufox:** *honesty about being a different browser is a valid strategy* — but it fails vendors whose integrity tests assume *determinism* (Forter's `rndrtl`) or whose models assume *Chrome* (Akamai's out‑of‑distribution warning). The `canvas_noise` default is the single most costly knob: it converts a coherent Firefox profile into a *tampered‑looking* one for any vendor doing double‑render integrity.

### 5.6 The cross‑vendor synthesis

| Property a vendor probes | Tools that survive | Tools that fail |
|---|---|---|
| CDP channel / `webdriver` | Patchright, rebrowser, Camoufox | Puppeteer, pptr‑stealth |
| Cross‑realm consistency (main/worker/iframe) | Patchright, rebrowser | pptr‑stealth (patches only main), Puppeteer |
| Slot coherence (UA / UA‑CH / platform / GPU / cores) | Camoufox (as Firefox), Patchright (mostly) | Puppeteer, pptr‑stealth, Patchright on Castle |
| Determinism (double‑render / canvas integrity) | Chrome, Patchright, rebrowser | **Camoufox** (`canvas_noise`) |
| Server‑minted identity | *Nobody* — identity is server‑computed | all client tools equally |
| Server‑side decision | *Unobservable* — clients only carry | all tools equally |

**The single most important synthesis:** *there is no such thing as "passing" a client‑side bot detector.* Every outcome in this matrix is a *client observation*; the verdict lives server‑side. A tool that "passes" a client detector has, at most, avoided creating an *observable delta* — it has not been *trusted* by the server. The vendors that matter most (FP Pro, DataDome, CHEQ, Adscore) are precisely the ones whose verdict is not visible at the client. **Read this matrix as a map of *where the tells are*, not as a certification of any tool.** Cross‑link: `../REFERENCE_ARCHITECTURE.md`.

## 6. Scope & Caveats — read this before quoting any row

**What this document *is.*** A record of *client‑observable* outcomes across a fixed tool set and a fixed vendor set, captured on **2026‑12‑02** (baseline comparison) and **2026‑12‑03** (Dec 3 matrix), on a fixed harness, with public‑asset‑only instrumentation. It records what each tool *sent*, what each vendor's *client sensor* did, and — where we could read the plaintext — what the sensor *saw*.

**What this document is *not*.**

- **Not a verdict.** No row certifies that a vendor's *server* accepted or blocked any tool. Most vendors decide server‑side (FP Pro `_vid_`, DataDome `datadome`/`x-dd-b`, CHEQ, Adscore, ThreatMetrix, reCAPTCHA v3). We observed the client; the decision is invisible.
- **Not a ranking.** "Passes more rows" ≠ "better tool." A tool can pass by *coherence* (Camoufox), by *removing tells* (Patchright), or by *being out of distribution* (Camoufox on Akamai) — these are different games.
- **Not statistically powered** for probabilistic vendors (hCaptcha escalation rates, reCAPTCHA scores). Our run is a *single session per tool per vendor* on the measured matrix. **A single pass is not evidence of undetectability.**
- **Not complete.** Several cells are **scope gaps**, explicitly marked:
  - **Arkose**: Patchright/rebrowser produced no plaintext capture (sealed POST sent; plaintext boundary not instrumented). **Silent ≠ accepted.**
  - **Verisoul**: Camoufox did not reach `/collect`. **Silent ≠ accepted.**
  - **Akamai**: Camoufox `_abck` issued but sensor model didn't post; **out‑of‑distribution, unmodelled.**
  - **Castle**: local detector run only; server verdict not observed.
  - **ThreatMetrix / CHEQ / DataDome**: client sensor observed; server verdict not observed.

**Key constraints and hygiene.**

- **No tenant keys.** All `<redacted-tenant-ddjskey>` values and the like are redactions. Per‑build seeds (e.g. Verisoul `2713051162`) were recovered from **public assets only**; no keys were extracted or reused.
- **Public assets only.** All analysis was against publicly served scripts and client payloads; no authenticated endpoints, no merchant transactions, no user accounts.
- **Consent‑gated vendors.** CHEQ (and others) load only after consent in the EU configuration; our harness forced consent to observe the sensor. **A tag absent because consent wasn't given is not a data point.**
- **PII‑adjacent observations are named, not exploited.** Extension fingerprinting (Akamai's 61‑extension timed `HEAD` probe, `use_dynamic_url` mitigation) and canvas‑noise nondeterminism are described for **defensive** understanding. We did not build or deploy an extension‑enumeration primitive.

**Reproducibility.** The harness, tool versions (Puppeteer, pptr‑stealth, rebrowser‑puppeteer, Patchright, Camoufox), and vendor script hashes are recorded in the companion baseline ([`BOT_DETECTION_RANKING_2026_12_02.md`](../BOT_DETECTION_RANKING_2026_12_02.md)) and the per‑vendor dossiers under `../dossiers/`. Where a byte‑length or hash is cited (`104,238‑byte` Akamai sensor, `5.11.2` DataDome `jspl`, Forter `rndrtl` 0/90000), it is a fixed fingerprint of the build we tested and **will change** with vendor updates.

**How to cite a row.** Cite the *observation*, the *date*, the *tool build*, and the *scope gap* if any — never cite a row as "X passes Y." The correct form is: *"On 2026‑12‑03, Patchright produced a client payload to Forter with `rndrtl` 0/90000 and the same read/listener/call counts as clean Chrome; the server verdict was not observed."*

**Update discipline.** When a vendor script changes (new sensor byte length, new `jspl` version, new `rndrtl` battery), the affected rows are **invalidated** until re‑captured. Do not silently carry an old row forward; mark it stale. Cross‑link: `../dossiers/` for per‑vendor change logs.

---

*End of document.*