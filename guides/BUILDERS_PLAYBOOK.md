# The Builder's Playbook: Device Intelligence & Bot Defense Architecture

**A principal-researcher's opinionated, evidence-backed guide — distilled from 44 exercises across 34 repositories (as of 2026-12-03).**

This playbook is what I would hand a team that is *building* or *evaluating* a device-intelligence / bot-defense system. It is not a vendor ranking. It is the set of durable architectural lessons that survived a year of read-only, authorized red-teaming against ~23 vendors plus industry precedents. Every claim below is anchored to a named exercise in this corpus (cross-links to `../README.md` and the `../dossiers/01..05-*.md` reports). Where the corpus only proves something statically (no live server verdict), I say so.

Cross-links:
- Corpus index: [`../README.md`](../README.md)
- Dossiers: [`../dossiers/01-*.md`](../dossiers/), [`../dossiers/02-*.md`](../dossiers/), [`../dossiers/03-*.md`](../dossiers/), [`../dossiers/04-*.md`](../dossiers/), [`../dossiers/05-*.md`](../dossiers/)

A note on scope and honesty up front: most exercises did **not** observe a real merchant allow/deny decision. "We read the payload" and "we influenced a score" are different grades, and the corpus grades them differently (see the exercise index in [`../README.md`](../README.md)). A collector returning HTTP 200 for a changed report is **not** proof the change was accepted by the risk engine. Build your evaluation harness to distinguish these, because the vendors mostly don't make it easy.

---

## 1. The Core Thesis

> **Signals are commodities. The actual security boundary is the combination of (a) a server-issued proof model, (b) cross-realm consistency, (c) server-side corroboration and history, and (d) behavioral timing. Everything else is a cost-raiser.**

After reading 44 builds, one pattern is overwhelming: **almost every vendor inspects the same ~12 signal families** — `navigator.webdriver`, CDP side-effects, canvas/WebGL/audio, UA-CH, locale/timezone, storage/incognito, GPU, codecs, extension presence, input counters, timing precision. The differences that actually matter are not the *signal inventory*; they are the four structural decisions.

### 1.1 The four axes that separate "security" from "RE cost"

| Axis | What it means | Proven by |
|---|---|---|
| **Proof model** | *Who mints the thing the server trusts?* If the client mints it, the boundary is a RE problem, not a trust problem. If the server mints it, you can read the client to your heart's content and trust survives. | Fingerprint Pro server-owned `_vid_`; ThreatMetrix signed SID; hCaptcha/Turnstile/reCAPTCHA single-use server tokens; **Kasada `ct` mintable with one GET + VM never verified**; **Forter fixed AES-CTR key** |
| **Cross-realm consistency** | Run the *same* probes in main / iframe / dedicated worker / shared worker and **score the difference**. A coherent browser agrees with itself; a retooled or spoofed one doesn't. | Verisoul cross-realm (`worker_webdriver:-888`, `worker_webgl_renderer`, `bot_iframe_tampering_counts`); Fingerprint Pro, DataDome, Castle, Cloudflare worker realms |
| **Server corroboration / history** | The verdict is computed server-side from IP/ASN, TLS/JA4, velocity, and *device history* — never a client-visible oracle. | ThreatMetrix `profile_data` (device_id, EC `crypto_browser_id`, `lie_count`, `device_first_seen`, timezone offset vs computed); Adscore IP-echo binding; HUMAN launch/network gate |
| **Behavioral timing** | Timing-ratio forms that survive a slowed control, plus input integrity (`isTrusted`, stroke/key distributions). | DataDome stroke/key dynamics + `nt_*`; Cloudflare `isTrusted`-only feedback; HUMAN console-ratio; Fingerprint Pro/HUMAN timing precision |

### 1.2 The decisive case studies

**Case A — "obfuscation is not trust" (Castle).** Castle ships a self-referential 58,809-char string pool, a `tt()`/`tv()` inverse-cipher pair, and a binary-tree checksum "signature." It is the best *untrustworthy-but-expensive* build in the batch: the token is **entirely client-minted**, the "signature" is a recursive tree **sum (checksum), not a MAC**, and **13 prototype-level lies are accepted in a valid submitted token**. Heavy obfuscation priced the casual reverse-engineer; it did not create a trust boundary. Contrast this with the vendors that put the proof on the server.

**Case B — "decorative cryptography" (Kasada, Forter).** Kasada has a devirtualized 86-opcode PoW VM — and yet `ct` is **mintable with a single GET**, the VM is never verified, and garbage `cd` is accepted. Forter's "encryption" is a **hardcoded AES-256-CTR key with a fixed counter**; the same key survived a full re-minification from Oct-31 → Dec-03, so any build decrypts any blob. In both cases the client work is decorative because the server doesn't independently check it.

**Case C — "the boundary holds even when fully read" (Fingerprint Pro, ThreatMetrix, ClickGUARD).** Fingerprint Pro's identity is server-computed and signed (`_vid_`); reading all 153 client fields doesn't let you mint identity. ThreatMetrix's client is a *sensor*; the product is the server device graph. ClickGUARD's PoW is real SHA-256 hashcash with server-side re-verification (`SHA256("seed:nonce")`, `difficulty>>1` leading zero bytes). These keep the boundary after full RE.

### 1.3 What this means for you

- If your threat model is **casual bots / low-effort scraping**, signal inventory + obfuscation is enough — accept that you priced the attacker.
- If your threat model is **motivated adversaries** (residential proxies, real-browser automation, on-device AI assistants), the *only* things that hold are server-issued proof + cross-realm diffing + server history + behavioral timing.
- **Never build a client-asserted "human" as your primary gate.** The corpus has six+ vendors whose identity is a client-chosen value (see §3, Anti-Pattern 1).

---

## 2. What to Copy — Ranked by ROI

ROI here = **cheap to implement, stable across tools, hard to spoof, and covers a whole class** — *not* "most impressive vendor crypto." The ranking below reflects the corpus's own ROI queue, lifted to architectural guidance. Each entry: what it is, which exercise proved it, cost, stability, and false-positive (FP) considerations.

### 2.1 The top-12 durable techniques

| # | Technique | Corpus proof | Cost | Stability | FP risk |
|---|---|---|---|---|---|
| **1** | **Server-issued proof / server-owned identity** | Fingerprint Pro `_vid_`; ThreatMetrix SID; Turnstile/reCAPTCHA/hCaptcha single-use short-TTL tokens | Med (server) | **Very high** | Low (it's just identity) |
| **2** | **Cross-realm consistency** (main vs worker vs iframe; score the *difference*) | Verisoul (`worker_webdriver:-888`, `bot_iframe_tampering_counts`); Fingerprint Pro/DataDome/Castle worker realms | Low–Med | **High** | Med (legit extensions can perturb realms) |
| **3** | **Capability matrices** (WebAuthn, MediaCapabilities, EME/DRM, WebGPU `isFallbackAdapter`, File System Access) | Fingerprint Pro (WebAuthn 19-bool, codec trinary, EME matrix, `hwid_reason`); Arkose `enhanced_fp`; Verisoul `hwid_ok:0`/`no-adapter` | Low | **High** | Low (OS/browser coherence) |
| **4** | **Automation event listeners** (`webdriver-evaluate`, `selenium-evaluate`, `driver-evaluate`, `webdriverCommand`) | DataDome | **Very low** | High | Very low |
| **5** | **Behavior + input integrity** (`isTrusted`-only, paste/change, pointer coalescing, stroke/key distributions) | Cloudflare `isTrusted`-only; DataDome stroke dynamics + `m_fmi`/`m_scw` coordinate tells; Arkose BDA | Med | Med–High | Med (accessibility, unusual input devices) |
| **6** | **Environment-shape hashing** (`wh`-style: `window` own keys + prototype chain) + per-session salting | Arkose `wh` (MurmurHash3-128 over own-keys + proto chain); Fingerprint Pro `s166` own-prop scan | Low | High | Low |
| **7** | **Canary DOM farm** (ad/consent/social selectors + attribute writes) | Castle (~50 selectors, 111 attribute writes) | **Very low** | Med–High | Low–Med (page-layout driven) |
| **8** | **Cookie/storage canaries** (domain ladder + storage blob) | Castle (`__cuid` ladder `domain=0.1/0.0.1/127.0.0.1`, 1,023-byte `__ctst`) | Low | Med | Low |
| **9** | **Native-source canaries + own-vs-prototype checks** (`Function#toString` on natives; `__playwright__binding__`) | Forter `T10`/`T51`/`T92`/`T93`; Fingerprint Pro `s166`; Arkose `wh` | Med | **High** | Med (some legit frameworks patch natives) |
| **10** | **Double-render pixel diff** (render twice, diff) | Forter `rndrtl` — Chrome/Patchright `0/90000`, **Camoufox `90000/90000`** | Med | **High** | Low |
| **11** | **Server-verified PoW + IP-echo / key-gated verdict** | ClickGUARD (real hashcash, re-verified server-side); Adscore (IP echo + server hash); Cloudflare Device Check | Med | High | Low (but tune difficulty) |
| **12** | **Named AI-agent attribution** (DOM selectors, injected globals, `postMessage`, CSS-class scans, stack-function names) | Forter `opd` **10 named detectors, live-proven 9/10**; DataDome 7; Sardine Claude `MutationObserver`; Castle `chatgpt-sidebar` | Low | Med (fast-rotating) | Low–Med (new-browser churn) |

### 2.2 Concrete examples and *why* each works

**(1) Server-issued proof.** Fingerprint Pro lets the client carry 153 signals but the *identity* is server-computed and signed. ThreatMetrix's client is a sensor and the *graph* is the product. hCaptcha/reCAPTCHA/Turnstile are clean shuttles: single-use, short-TTL, secret-gated, no client-mintable payload. **Why it works:** the attacker can read every byte of the client and still can't mint identity or replay a proof. *This is the one technique that is non-negotiable.*

**(2) Cross-realm consistency.** Verisoul runs the same probes in main, iframe, and worker, and scores the *difference* (plus `__vs_disable_*` test seams). Fingerprint Pro, DataDome, Castle, and Cloudflare all use worker realms too. **Why it works:** a real browser is internally consistent across realms; a retooled browser or injected hook usually perturbs one realm and not the others. The single cheapest client-side upgrade with real value — but a *legit* extension skinning the page can create benign mismatches, so score the delta, don't hard-fail on it.

**(3) Capability matrices.** Fingerprint Pro's WebAuthn 19-bool matrix (`uvpa:false` in headless), MediaCapabilities trinary codec matrix (HEVC absent in headless), EME/DRM matrix (OS/browser coherence), WebGPU `isFallbackAdapter` + `hwid_reason`, File System Access mtime probe, CSS trig float probe (`calc(1px*sin(...))` → `calc(0.207912px)`), modern-API vector. **Why it works:** it's hard to spoof a *coherent* set of OS/browser capabilities simultaneously. Cheap, stable, and the coherence violation is the tell.

**(4) Automation event listeners.** DataDome listens for `webdriver-evaluate`, `selenium-evaluate`, `driver-evaluate`, `webdriverCommand`, `webdriver-evaluate-response`. **Why it works:** they're cheap, specific, and fire on the actual automation handshake rather than on surface strings a tool can wipe. Pair with near-miss automation name families (see #below).

**(5) Behavior + input integrity.** Cloudflare's Turnstile auto-feedback counts *only* `isTrusted` keydown/mousemove/touchstart — synthetic `dispatchEvent` is ignored. DataDome fingerprints stroke distributions (`es_sigmdn`, `es_mumdn`, `es_distmdn`, `es_angsmdn`, `es_angemdn`) and key dynamics (`k_hA/k_hSD`, `k_pA/k_pSD`, …), plus coordinate tells (`m_fmi` = first mousemove where `pageX===screenX`; `m_scw/m_sch` = `screenX - clientX - window.screenX`). **Why it works:** `isTrusted` can't be forged from script, and stroke/key distributions are statistical, not a single brittle string. FP watch: accessibility tools and unusual input devices.

**(6) Environment-shape hashing.** Arkose's `wh` is MurmurHash3-128 over `window` own keys + the prototype chain; `f = H(fe,0)`, `ife_hash = H(fe,38)` are pre-encryption integrity checks. Fingerprint Pro's `s166` flags `onLine`/`webdriver`/`getGamepads` as injected own-properties. **Why it works:** it's a whole-namespace structural check, not a string match. **Salt per session and link server-side** — do not ship a stable device hash (see Anti-Pattern 8).

**(7) Canary DOM farm.** Castle writes ~50 ad/consent/share selectors (`.adsbox`, `#adblock_message`, `#saycookie`, `.cookie-check`, `.AvisoCookies`, `ShareThis`, `#newsLetterAsset`, …) with 111 attribute writes. **Why it works:** it fingerprints the *page environment* cheaply — catches stripped automation harnesses and some extensions. Page-layout dependent, so version your selector list.

**(8) Cookie/storage canaries.** Castle's `__cuid` cookie-domain ladder plus a 1,023-byte `__ctst` storage canary. **Why it works:** a cheap privacy-mode / extension / storage-partitioning signal. Keep the cookie's *value* server-issued so it isn't itself a forgeable identity.

**(9) Native-source canaries + own-vs-prototype checks.** Forter's `T10`/`T51`/`T93` fingerprint *your instrumentation* — `Function#toString` on native getters returns **your wrapper source** and ships it in `imm`. `T92` lists window own-properties and catches Playwright's `__playwright__binding__` (Patchright removes it); `T99` (`isPS`) is a `canPlayType({trim})` tamper trap that flips if a patch honours the `trim` callback. **Why it works:** it catches hooks without brittle strings. FP watch: some legitimate frameworks patch natives — score, don't hard-fail.

**(10) Double-render pixel diff.** Forter's `rndrtl` renders twice and pixel-diffs: Chrome/Patchright `0/90000`, **Camoufox `90000/90000`**. **Why it works:** **canvas randomization is a stronger tell than SwiftShader.** Renderer strings can be spoofed coherently; a real browser renders deterministically. This is one of the highest signal-to-noise probes in the corpus.

**(11) Server-verified PoW + IP-echo.** ClickGUARD's hashcash is actually re-verified server-side (contrast Kasada). Adscore echoes your IP + a server-issued hash from `4/6.adsco.re` and mints per-visitor probe hostnames; the echo is **anti-spoof input, not a verdict**, and the score is key-gated. **Why it works:** the server binds the answer to the IP it saw and independently checks the work. A PoW the server never checks is theater.

**(12) Named AI-agent attribution.** Forter's `opd` ships **10 named detectors** (Perplexity/Comet DOM `[id^="pplx-agent-"]`, Browserbase CSS `.bb-custom-*`, Stagehand `__stagehandInjected`, Skyvern globals, Magnitude shadow-DOM adapter, Manus `__agentAction__` postMessage, Grok `data-sand-secret-filled`, Muse native frame functions, Browser Use's stack fn `isInteractiveElement`) with `opd.{isAiAgent,isAiBrowser,aiAgentBrand}` — **live-proven 9/10** on an isolated harness. DataDome ships 7 (`gai`/`sqt`/`pcb`/`sgb`/`cld`/`fai`/`arc`); Sardine observes Claude for Chrome via `MutationObserver` on `claude-agent-*` → `postMessage("p207",{o:"cl"})`; Castle has the minimal canary (`chatgpt-sidebar`); Akamai catches Claude/ChatGPT via its extension sweep. **Why it works:** cheap, specific, and the current differentiator — but it *rotates fast*, so treat it as a category you maintain, not a fixed list. Note the corpus correction: Fingerprint Pro's `s157` is an **automation-framework vector** (`awesomium`/`cef`/`phantomjs`/`selenium`/`webdriver`/`headless_chrome`), **not** an AI-agent marker.

### 2.3 Also worth borrowing (cheap, high-leverage)

- **Extension enumeration with timing** (Akamai): 61 timed `chrome-extension://<id>/<resource>` HEAD probes from a SharedWorker → presence mask + mean latency. High-entropy and consent-free — **but privacy-invasive; scope it, document it, and prefer `use_dynamic_url`-resistant designs** (see Anti-Pattern 9). The shared "real Chrome" canary across vendors is Google Docs Offline (`ghbmnnjooekpmoecnnnilnnbdlolhkhi`).
- **Launch/network gate** (HUMAN/PerimeterX): the decisive gate is **network identity + plausible launch**, not the client payload. Chrome-family automation was blocked even from a residential exit; a coherent Firefox profile passed. This is a strong argument that **TLS/JA4 + launch coherence belong in your server gate**.
- **`bmak`-style public facade** (Akamai): a small stable object (`firstLoad`, `form_submit`, `get_telemetry`, `listFunctions`, `applyFunc`, `startTs`) is a clean integration seam — *and* a replay surface. Build the facade for maintainability, not as a security claim.
- **Near-miss automation name families** (Castle): `ChromeDriverw`, `$cdc_…` without the trailing `l_`. Check *families*, not one string.
- **Delete-a-dependency probes** (Fingerprint Pro): delete `window.Function`/`Object`, then exercise the `hardwareConcurrency` getter — catches proxies that rely on removed globals.
- **Fetch/timing + error-string fingerprints** (Fingerprint Pro): error text names the exact API/version.
- **RNG entropy sampling** via fake non-v4 UUIDs (Fingerprint Pro) — clone/VM detection.

### 2.4 Avoid-but-note: techniques that are fine *only* as cost-raisers

Anti-RE obfuscation (TikTok's 98,961-byte bytecode VM + 1,913-string table + per-request nonce; Castle's pool/aliases; Cloudflare's string-folding VM) is legitimate as a **cost-raiser against casual RE**. It is *not* a trust boundary. Use it in proportion to the attacker you actually have; do not convince yourself it creates the boundary.

---

## 3. What to Avoid — Proven Anti-Patterns

The corpus proves these ten failure modes repeatedly. Each has a named vendor example that demonstrated it.

| # | Anti-pattern | Proven by (exact vendor example) | Why it fails |
|---|---|---|---|
| **1** | **Client-minted identity/token as the primary identity** | Castle `__cuid`; Sift; ClickPatrol; ClearSale; Kount `ss`; Ravelin device id; Verisoul `browser_id` | The client chooses the value; forgeable end-to-end. Heavy obfuscation prices the RE, not the trust. |
| **2** | **Checksum-as-signature** | Castle binary-tree *sum* "signature"; Adscore unkeyed `sdDt` | A sum is not a MAC (no key, no unforgeability). The token is client-mintable. |
| **3** | **Shipping the inverse cipher next to the encoder** | Castle `tt()`/`tv()` in the same bundle; Fingerprint Pro XOR key prepended inside the ciphertext | Anyone with the bundle can reverse the wire. Obfuscation, not crypto. |
| **4** | **Decorative / unverified PoW or VM** | Kasada (`ct` mintable with one GET; VM never verified; garbage `cd` accepted); Forter fixed AES-CTR key | If the server doesn't independently check the work, the work is theater. |
| **5** | **Hardcoded symmetric key / fixed counter** | Forter (AES-256-CTR key + fixed counter; same key survived Oct-31→Dec-03 re-minification) | Any build decrypts any blob; the "encryption" has zero integrity. |
| **6** | **Payload-only trust** | Most "client-computed, server-verified" vendors (TikTok, Stytch, Oscilar, SEON, Riskified, Binance) | Every client field is a suggestion. Server-verified ≠ server-issued. |
| **7** | **Undetectable-token / unbreakable claims** | Castle's checksum; Sift/ClearSale/Kount/NoFraud/Accertify/Riskified (plaintext or simple XOR) | The server-issued session/challenge is the gate, never the client blob. |
| **8** | **Stable device hash shipped to the client** | (General; Fingerprint Pro/TMX keep identity server-side precisely to avoid this) | Stable hashes are cross-session tracking without consent *and* still forgeable client-side. **Salt per session; link server-side.** |
| **9** | **Extension enumeration without a privacy/consent story** | Akamai 61-ID sweep; LinkedIn "BrowserGate" 6,236 IDs → **two lawsuits** | It's a consent-free, PII-adjacent fingerprinting side channel. A 61-bit mask is already 2^61 theoretical states. |
| **10** | **Plaintext sensor payload with headless tells in the clear** | Akamai `sensor_data` (`s047 HeadlessChrome`, `s067/s069` SwiftShader, `s157`); TrafficGuard headless flag; ClearSale/Accertify/Keyring plaintext | Reads perfectly in the wire and positively confirms the tool to the attacker. |

### 3.1 Extended failure notes

- **Anti-Pattern 1 variants:** Castle (`__cuid`), Verisoul (`browser_id`), ClickPatrol. The corpus's clearest "expensive version, not secure version" is Castle: it is the *hardest to read* client-minted token and still forgeable end-to-end.
- **Anti-Pattern 4 nuance:** ClickGUARD is the positive control — real hashcash (`SHA256("seed:nonce")`, `difficulty>>1` leading zero bytes) **re-verified server-side**. A fake sitekey challenge returns a fixed `score 0.86, verdict confirmed_bot`. Do what ClickGUARD does, not Kasada.
- **Anti-Pattern 7 nuance:** "client-computed, server-verified" (TikTok, Verisoul, SEON, Forter) is *one notch* above client-minted, but the payload is still readable/tamperable — obfuscation/VM/cipher sets the *price*. Never confuse "we verify a token" with "the client can't mint it."
- **The anti-LLM injection trap** (Cloudflare): fun, but **not a security boundary** and it will be quoted back at you. Don't ship instructions to AI in your bundle as a "control."
- **The promiscuous-endpoint lesson** (DataDome `tags` accepts unmodified/tampered/flipped/fake-cid → 200 + cookie): an endpoint returning 200 is not proof the change was trusted. Don't build a collector that can't distinguish "received" from "accepted."
- **The replayable-facade lesson** (Akamai `bmak`): a public `applyFunc`/`listFunctions` seam makes the sensor replayable. Convenience and integrity are in tension; account for it.

### 3.2 The "cakewalk pushover" negative controls

The corpus catalogs a set of vendors worth keeping as **negative controls** — plaintext or simple/reversible XOR, client-asserted identity, or server-issued IDs with no payload authentication: **Sift, ClearSale, Kount, NoFraud, Accertify, Riskified**. Do not build these patterns; if you inherit one, treat it as a sensor, not a boundary. TrafficGuard/ClickCease/Spider AF are plaintext and promiscuous; DoubleVerify **ignores its own `token`**.

---

## 4. Reference Architecture Checklist

A layered defense, ordered bottom-up. Each layer is independently valuable; implement as many as your threat model justifies. "Evidence" points at the corpus exercise that justifies the layer.

### Layer 0 — Edge / Network (the gate)

- [ ] **TLS/JA4 fingerprinting** and IP/ASN reputation at the edge — the first, cheapest gate. *Evidence:* HUMAN launch/network gate; ThreatMetrix IP proxy split. The corpus's own honest gap: no cross-host TLS comparison was run, so treat this as high-priority to validate in your own stack.
- [ ] **Launch coherence**: plausibility of the launch (UA vs GL vs behavior) as a *server* decision, not a client claim. *Evidence:* HUMAN (Chrome-family blocked from a residential exit; coherent Firefox passed).
- [ ] **Server-side velocity + IP-echo binding**: bind the collected answer to the IP the server actually saw. *Evidence:* Adscore IP echo; ThreatMetrix velocity.
- [ ] **Device + account history graph**: `device_first_seen`, cross-account linkage, fuzzy/EC browser-id correlation (server-side only). *Evidence:* ThreatMetrix `profile_data`; Fingerprint Pro; HUMAN.

### Layer 1 — Proof / Anti-Replay (the boundary)

- [ ] **Server-issued, single-use, short-TTL proof** for every protected action (JWT / `cf-turnstile-response`-style). The client is a shuttle. *Evidence:* hCaptcha/reCAPTCHA v2/Turnstile; Fingerprint Pro `_vid_`; ThreatMetrix SID.
- [ ] **Server-verified PoW** when you need cost-based throttling — real hashcash (leading-zero difficulty), **re-verified server-side**, difficulty server-chosen. *Evidence:* ClickGUARD (positive) vs Kasada (negative).
- [ ] **Per-request nonce** where applicable. *Evidence:* TikTok `X-Gnarly`/`X-Bogus` (the design, not the trust) and Kasada `ct` (the design, not the verification).
- [ ] **Never mint identity client-side; salt any client-side device label per session and correlate server-side.** *Evidence:* Anti-Patterns 1, 8; Fingerprint Pro/TMX architecture.

### Layer 2 — Client Multi-Realm Integrity (the cheapest real upgrade)

- [ ] **Run the same probes in ≥2 realms** (main + dedicated/shared worker, or iframe) and **score the difference**, not the absolute values. *Evidence:* Verisoul (`worker_webdriver:-888`, `bot_iframe_tampering_counts`, `__vs_disable_*` seams).
- [ ] **Capability matrices**: WebAuthn (19 bools), MediaCapabilities trinary codecs, EME/DRM, WebGPU `isFallbackAdapter` + `hwid_reason`, File System Access mtime, CSS trig float, modern-API vector. *Evidence:* Fingerprint Pro; Arkose `enhanced_fp`; Verisoul WebGPU.
- [ ] **Environment-shape hash** (`window` own keys + prototype chain) with **per-session salting**. *Evidence:* Arkose `wh`/`f`/`ife_hash`; Fingerprint Pro `s166`.
- [ ] **Native-function integrity battery**: `Function#toString` on native accessors, window own-prop enumeration, tamper traps (`canPlayType({trim})`). *Evidence:* Forter `T10`/`T51`/`T92`/`T93`/`T99`.
- [ ] **Double-render pixel diff** to catch canvas randomization. *Evidence:* Forter `rndrtl` (Camoufox `90000/90000`).
- [ ] **Canary DOM farm + cookie/storage ladders**. *Evidence:* Castle (~50 selectors, `__cuid` ladder, `__ctst`).
- [ ] **Automation event listeners + near-miss name families**. *Evidence:* DataDome event bus; Castle near-miss names.
- [ ] **(Optional, privacy-scoped) extension presence + timing**. Only with a documented consent/retention story and `use_dynamic_url`-resistant design awareness. *Evidence:* Akamai 61-ID sweep; **LinkedIn BrowserGate → two lawsuits** (the cautionary precedent).

### Layer 3 — Behavioral / Timing (the class that survives a slowed control)

- [ ] **`isTrusted`-only input feedback**; ignore synthetic `dispatchEvent`. *Evidence:* Cloudflare Turnstile auto-feedback.
- [ ] **Stroke + key dynamics**, pointer coalescing, pressure. *Evidence:* DataDome (`es_*`, `k_*`, `p_cf`/`p_cmx`, `m_pp`).
- [ ] **Coordinate-spoofing tells**: `m_fmi` (`pageX===screenX` on first mousemove), `m_scw/m_sch`. *Evidence:* DataDome.
- [ ] **Timing-ratio forms that survive a slowed control**: `performance.now` precision, collection duration, per-frame/DOM cost, console ratio. *Evidence:* Fingerprint Pro, HUMAN (console ratio), Verisoul.
- [ ] **Watchdogs that can't be ripped out**: e.g., a 900 ms re-check that fails on "hung/crashed." *Evidence:* Cloudflare `watchCat`.
- [ ] **AI-agent attribution** as a maintained category: DOM selectors, injected globals, `postMessage` handshakes, CSS-class scans, stack-function names. *Evidence:* Forter `opd` (10, live 9/10); DataDome (7); Sardine (Claude); Castle (`chatgpt-sidebar`); Akamai (extension IDs); Arkose (partial).

### Layer 4 — Privacy / Legal Hygiene (non-negotiable)

- [ ] **No stable device hash shipped to the client.** Salt per session; link server-side. *Evidence:* Anti-Pattern 8.
- [ ] **Extension probing has a consent/retention story or doesn't ship.** A 61-bit mask is 2^61 states; LinkedIn's BrowserGate (6,236 IDs) drew **two lawsuits**. *Evidence:* Akamai vs BrowserGate.
- [ ] **Collect the minimum that scores.** A plaintext `sensor_data` with headless tells is both a privacy footgun and an attacker gift. *Evidence:* Akamai sealed server-keyed blob (positive) vs plaintext sensors (negative).
- [ ] **Document what you do.** Every "clever trick" you lift from this corpus should have an owner, a retention class, and an access review.
- [ ] **Don't ship instructions to AI in your bundle.** It's not a control, and it will be quoted back at you. *Evidence:* Cloudflare anti-LLM injection.

---

## 5. Scorecard: What a Good Build Looks Like

Use this to evaluate a prospective vendor (or your own build) in one pass. A strong build scores "yes" on rows 1, 2, 3, and 5; rows 4 and 6 are bonuses.

| Question | Good answer | Bad answer (and who does it) |
|---|---|---|
| **Who mints the identity/proof?** | Server (FP `_vid_`, TMX SID, Turnstile) | Client (Castle `__cuid`, Sift, ClickPatrol) |
| **Does the client's proof survive full RE?** | Yes — server owns the boundary (FP, TMX, ClickGUARD) | No — obfuscation is the only barrier (Castle, Kasada) |
| **Is there cross-realm consistency?** | Yes, and it scores the *difference* (Verisoul) | No, or single-realm only |
| **Is the verdict server-side (no client oracle)?** | Yes — IP/ASN, TLS/JA4, velocity, device history (TMX, HUMAN, FP) | No — client-visible score/oracle |
| **Is the PoW/envelope independently verified?** | Yes — re-checked server-side (ClickGUARD) | No — decorative/unverified (Kasada, Forter fixed key) |
| **Is there a privacy/consent story for invasive probes?** | Yes — scoped, documented, `use_dynamic_url`-aware | No — sweep with no story (BrowserGate precedent) |

The shortest summary: **if the only thing between an attacker and a "human" verdict is client-side work, you have a cost-raiser, not a boundary. Put the boundary on the server and let the client be a sensor.**

---

## 6. Honest Gaps (carry these into your own validation)

The corpus is rigorous about what it *didn't* prove; you should be too.

- **Most exercises did not observe a real merchant decision.** "Collector returned 200" ≠ "risk engine trusted the change." Build your harness to separate *received* from *accepted*.
- **No cross-host IP/TLS comparison** was run; most tests were one box/one exit. TLS/JA4 reputation is under-validated here.
- **No production tenant keys** for account-gated vendors (Anura, Lunio, Socure, etc.).
- **The AI-agent browser class** (Comet, Claude for Chrome, Gemini) is tested at **marker level** (Forter live 9/10; DataDome/Sardine/Castle/Arkose static), **not** as live browsers — no ground truth from a real Comet/Claude/Gemini session. Note the corpus correction: FP `s157` is automation, not AI.
- **Real mobile / Windows / ARM subjects are missing** across all matrices.
- **Extension probing** was swept across saved bundles; a dynamically constructed scheme in an unsaved build could be missed. LinkedIn's 6,236-ID BrowserGate suggests the public list is not exhaustive.

Design your evaluation so these gaps are *your* first experiments — they're exactly where the vendors have the least public evidence, and where an attacker will probe first.

---

*Corpus index: [`../README.md`](../README.md) · Cross-vendor guides: [`../guides/`](../guides/) · Category dossiers: [`../dossiers/`](../dossiers/).*

*Found a technique or failure mode that isn't covered here? The corpus is a living document — open a PR with the bundle, the exact probe, and the observed verdict, and it gets folded into the next revision under the same evidence standard used throughout: name the vendor, show the wire, separate received from accepted.*


*Last revised against corpus build `<redacted-tenant-ddjskey>`-era captures; verify probe families against your own target before shipping — every list in this playbook rotates.*