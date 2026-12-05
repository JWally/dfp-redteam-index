# AI Agents & Chrome Extension Fingerprinting

> **Scope.** This guide synthesizes the two newest detection frontiers found across the `dfp-redteam-index` corpus: (1) **AI-agent attribution and on-device AI probes**, and (2) **Chrome extension fingerprinting**. It is a *synthesis* — every mechanism, vendor signal, and quoted field here is drawn from the primary sources. Where a claim is static-only, unproven live, or has been corrected, that is stated explicitly.
>
> **Privacy & naming.** The **Keyring** (`dfp-redteam-keyring-oak`) / **Keyring OICU (development)** (`dfp-redteam-keyring-oicu`) naming is used throughout. The **Marlin** study is summarized at the architectural level only. No merchant secrets, tenant keys, or weaponized scripts are reproduced. See [`../README.md`](../README.md) for the corpus map and the [`../dossiers/01..05-*.md`](../dossiers/) files for per-vendor depth.
>
> **Read-only.** All live proofs cited were run on an **isolated localhost harness** against the *public* sensor bundle; no merchant, no credentials, no telemetry forwarded, no third party targeted.

---

## Why these two frontiers belong together

At first glance, "can I tell if an AI agent is driving this browser?" and "can I tell which Chrome extensions are installed?" look unrelated. In practice they share **the same trust boundary and the same primitive family**:

- Both are **client-side, self-asserted observations** — the page asking the browser a question it can answer (or lie about) cheaply.
- Both cross realms: they run from **page world**, **hidden collector iframes**, **blob `SharedWorker`s**, and **extension contexts** — and a hook placed in the wrong realm misses them entirely.
- Both degrade gracefully into a **single boolean** (a `HEAD` succeeds → extension present; a marker matches → agent named) that vendors fold into a larger fingerprint.
- Both carry the **same privacy/legal weight**, summed up by the LinkedIn "BrowserGate" precedent — a primitive that scales from 1 to 6,236 IDs with no protocol change, and whose legal risk scales with it.

Read Part 1 for *attribution of agents*, Part 2 for *enumeration of extensions*, and then the closing bridge (which is where Akamai's Claude/ChatGPT extension IDs sit).

---

# Part 1 — AI-Agent Attribution & On-Device AI Probes

## 1.1 The headline: AI-agent detection is now a distinct fingerprint category

The corpus's central finding: **named-agent attribution is a real, cheap, shipped signal.** It is no longer a hypothetical. Multiple DFP vendors now emit a field that says, in effect, *"the thing driving this browser is Perplexity / Claude / Browser Use / …"* — or, less ambitiously, *"this browser exposes on-device AI APIs."*

Two things follow from "cheap":

1. **It works** — the markers are small and specific, mapped to real tooling. Forter's 10 detectors reproduce live.
2. **It is trivially spoofable once known** — which is *the point of the design* (see §1.3): it is a signal, not a proof.

## 1.2 The cross-vendor AI-agent matrix

| Vendor | Named AI-agent detection | Brands / markers | Mechanism | Shipped field |
|---|---|---|---|---|
| **Forter** | **Yes — 10 detectors** | Perplexity, Perplexity Comet, Browserbase, Stagehand/"director", Skyvern, Magnitude, Manus, Grok/xAI, Muse, Browser Use | DOM selectors, injected globals, `postMessage` handshake, stack-frame names, native-method hooks | `opd.{isAiAgent,isAiBrowser,aiAgentBrand}` |
| **DataDome** | **Yes** (prior build; signals still in inventory) | Genspark (`gai`), Sequentum (`sqt`), Perplexity (`pcb`), Stagehand (`sgb`), Claude/Browser Use (`cld`), Fellou (`fai`), Arc (`arc`) | globals, DOM/CSS, `attachShadow`/stack, extension/resource checks | `gai`/`sqt`/`pcb`/`sgb`/`cld`/`fai`/`arc` (booleans) |
| **Marlin** | **Yes** | **Claude for Chrome** | `MutationObserver` on `claude-agent-*` DOM IDs → `postMessage("p207",{o:"cl"})` | `p207` / `cl` |
| **Castle** | **Partial** | ChatGPT sidebar (`chatgpt-sidebar`) | canary DOM farm | canary selector |
| **Arkose** | **Partial** | AI-agent extension timeout + string fragments (`AI_BRO`, `MANUS_`, `CHATGP`, `pplx-a`, `claude`) | extension probe timeout | `aiAgentExtensionTimeout` |
| **Akamai** | **Indirect** | Claude (`fcoeoabgfenejglbffodgkkbkcdhcgfn`), ChatGPT-for-Google (likely) | 61-ID extension enumeration | `ext` mask |
| **SEON** | **No named agents** | on-device AI APIs: `ModelContext`, `LanguageDetector`, `Summarizer` | capability probes | AI-capability fields |
| **Fingerprint Pro** | **No** | — | `s157` is an **automation-framework** vector, not AI | `s157` (automation) |
| **HUMAN/PX, Cloudflare** | **No** | — | — | — |

**Three distinct questions are being asked here** — do not conflate them:

1. **"Is this a *named agent*?"** → Forter (10 brands), DataDome (7), Marlin (Claude for Chrome). *Attribution.*
2. **"Is this a *named agentic browser*?"** → Forter's `isAiBrowser` (Comet-style), DataDome's `gai`/`fai`/`arc`. *The new axis: agentic browsers are detected as browsers, not just bots.*
3. **"Does this browser *have on-device AI capabilities*?"** → SEON. A different question with a different (coarser) answer.

Akamai's `ext` mask and Castle's canary are *indirect* — they see the **extension/attendant**, not the agent reasoning loop.

## 1.3 Forter — the 10-detector `opd` subsystem (live-proven)

Forter is the richest case because its detectors are enumerated in the bundle and **reproduced live** on the localhost harness. `opd` is a single action whose text is:

```json
{"isAiAgent": true, "isAiBrowser": false, "aiAgentBrand": "perplexity"}
```

- `isAiAgent` — an AI agent/automation is present.
- `isAiBrowser` — an agentic **browser** (Comet-style), not merely an agent script.
- `aiAgentBrand` — the attributed vendor.

The detectors run **in parallel with a short timeout** (`period`/`onTimeout`) and emit once. The timeout matters: an agent that stalls, or a probe that hangs, does not delay the whole sensor.

### 1.3.1 Live marker matrix (isolated localhost, Chrome)

Each row injects exactly one marker *before* the sensor runs; the verdict is read from the pre-encryption telemetry Blob.

| Marker injected | `opd` result |
|---|---|
| baseline (none) | `{"isAiAgent":false,"isAiBrowser":false}` |
| `#pplx-agent-0_0-overlay` (+`-base`,`-stop-button`) | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"perplexity"}` |
| `.bb-custom-select-container` / `#bb-customSelect-*` + stylesheet rule | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"browserbase"}` |
| `window.__stagehandInjected = true` | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"director"}` |
| `window.addHintMarkersToPage`/`buildElementTree`/`drawBoundingBoxes`/`getCaptchaSolves`/`safeScrollToTop` | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"skyvern"}` |
| `window.__magnitudeShadowDOMAdapterInjected = true` | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"magnitude"}` |
| `postMessage({type:"__agentAction__",action:"ping",actionId})` → reply `__agentActionResult__` | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"manus"}` |
| call `closest/querySelector/querySelectorAll` with `data-sand-secret-filled` | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"grokbot"}` |
| call `getClientRects`/`getComputedStyle` from `hatchHitTest`/`hatchFillOwnerState`/`deepestHitAt` | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"muse"}` |
| call hidden `ftr-tmp-input` `getAttribute` from `isInteractiveElement` | `{"isAiAgent":true,"isAiBrowser":false,"aiAgentBrand":"browserUse"}` |
| `#claude-agent-stop-container`/`-glow-border`/`-animation-styles` | **no flip** — Forter does not detect Claude |
| `.geminiLB1Ad` | **no flip** — Forter does not detect Gemini |

**The two negative controls are as informative as the positives:** Forter detects **neither** Claude **nor** Gemini, even though the Claude DOM IDs are exactly what Marlin watches (`claude-agent-stop-container`, etc., see §1.5). Vendors disagree on what counts as an "agent" — Forter's model is tool/automation stacks, Marlin's is Claude for Chrome specifically.

### 1.3.2 Detector internals — one row per brand

| Brand | Trigger | Code shape |
|---|---|---|
| **Perplexity** | DOM `#pplx-agent-0_0-overlay`, `#pplx-agent-0_0-overlay-base`, `#pplx-agent-0_0-overlay-stop-button`, `[id^="pplx-agent-"]` | `document.querySelector` loop |
| **Perplexity Comet** | CSS custom properties `--sidecar-content-height`, `--sidecar-url-bar-height`, `--sidecar-header-height` | `isCssVarExist()` via `getComputedStyle(documentElement).getPropertyValue()`; emits `isAiBrowser:true` with brand `perplexity_comet` (static; our CSS-var trigger did not reproduce live) |
| **Browserbase** | any `.bb-custom-select-container` / `[id^="bb-customSelect-"]`, else scans `document.styleSheets[].cssRules[].selectorText` for `.bb-*` | DOM + CSSOM |
| **Stagehand / "director"** | `window.__stagehandInjected` | global boolean |
| **Skyvern** | all of `addHintMarkersToPage`, `buildElementTree`, `drawBoundingBoxes`, `getCaptchaSolves`, `safeScrollToTop` are functions | global function-type check |
| **Magnitude** | `window.__magnitudeShadowDOMAdapterInjected` | global boolean |
| **Manus** | sends `{type:"__agentAction__", action:"ping", actionId:<uuid>}` and waits for `{type:"__agentActionResult__", actionId}` | `postMessage` handshake (`crypto.randomUUID`, add/remove listener, timeout) |
| **Grok / xAI** | wraps `Element.prototype.closest`/`querySelector`/`querySelectorAll`; flags the selector `data-sand-secret-filled` | method wrapper + argument `indexOf` |
| **Muse** | wraps `Element.prototype.getClientRects` / `window.getComputedStyle`; checks the stack for `hatchHitTest`, `hatchFillOwnerState`, `deepestHitAt` | native-method wrapper + stack regex |
| **Browser Use** | creates a hidden `<input aria-label="ftr-tmp-input">`, wraps its `getAttribute`, checks the stack for `isInteractiveElement` | instance hook + stack check |

### 1.3.3 Why these mechanisms work — the design vocabulary

Forter's 10 detectors are a **catalog of five primitive techniques**, each exploiting a different seam where automation leaks through:

1. **DOM selectors** (Perplexity, Comet-via-CSS-var, Browserbase). An agent that draws an overlay or a custom select *tells you it exists* by leaving a stable, vendor-named DOM ID in the page. The check is a `querySelector` loop — nearly free.
2. **Injected globals** (Stagehand `__stagehandInjected`, Magnitude `__magnitudeShadowDOMAdapterInjected`). Frameworks commonly write a boolean onto `window` to signal "I'm loaded." That global is **readable from page world** — so the framework self-identifies.
3. **`postMessage` handshakes** (Manus). The detector sends a ping and waits for a reply; a live agent listener answers. This is a **liveness check**, not just presence — it proves the agent is *running*, not merely that a script was loaded at some point.
4. **Native-method hooking + stack inspection** (Grok, Muse, Browser Use). When an agent wraps `Element.prototype.querySelector` or `getClientRects`, the *wrapper's own stack frame names* become visible: `hatchHitTest`, `isInteractiveElement`, `deepestHitAt`. The agent built its own signature into its call stack.
5. **Method-wrapper argument sniffing** (Grok's `data-sand-secret-filled`). If the agent passes a sentinel attribute name into a wrapped method, the wrapper sees the argument via `indexOf`.

**Why it fails (for the attacker).** Every one of these is a **marker the agent chose to emit**. The agent's own engineering — debug globals, named shadow-DOM adapters, a message protocol, a hit-test helper — becomes the fingerprint. That is why §1.11 (building hygiene) is the real answer: *stop emitting self-identifying banners in your own stack*.

**Why it's cheap (for the detector).** No crypto, no server proof, no fingerprint DB. A boolean, a selector, or a function-type check. Forter runs them in parallel with `onTimeout` so a missing detector costs only the timeout budget.

## 1.4 DataDome — the widest agentic-browser list (7 named targets)

DataDome's prior build ships explicit anti-detect/agent checks (lines 2007–2031 of the saved bundle). The current `signals-inventory-v5.6.6.json` still carries the `gai` and `sqt` booleans under the `ai-agent-detector` bucket.

| Signal | Check | Named brand |
|---|---|---|
| `pcb` | Perplexity overlay `#pplx-agent-0_0-overlay-stop-button` | **Perplexity** |
| `sgb` | `!!window.__stagehandV3__` or `Element.prototype.attachShadow` wrapped | **Stagehand** |
| `cld` | `MutationObserver` for `claude-agent-animation-styles` or any element with `data-browser-use-highlight` / `-interaction-highlight` / `-coordinate-highlight` | **Claude Code / Browser Use** |
| `gai` | `!!window.genspark` | **Genspark** |
| `fai` | `!!window.FELLOU_PARTITION \|\| !!window.__FELLOU_TAB_ID__ \|\| !!window.FELLOU_WEBVIEW_PRELOAD_PATH` | **Fellou** |
| `arc` | `--arc-palette-title` CSS var | **Arc** |
| `sqt` | `window.external.toString().indexOf("Sequentum")` | **Sequentum** |

**Reading the list.** DataDome **overlaps** Forter on Perplexity, Stagehand, Claude, and Browser Use, but its list is **broader in the browser direction** — Genspark, Fellou, and Arc are all *agentic browsers*, not script frameworks. That reinforces Part 1's "agentic browser" axis: where Forter surfaces it via `isAiBrowser`, DataDome surfaces it as a dedicated per-brand boolean.

**Two interesting mechanism shifts:**

- `sgb`/`cld` show DataDome hooks **`attachShadow`** and **`MutationObserver`** — the same reasoning as Marlin and the same reasoning as Browser Use's `data-browser-use-highlight` attributes: agents that *draw* into the page must use the same DOM APIs you can watch.
- `sqt` reaches through **`window.external`** — an odd, legacy surface — which means even the scraper's *bridge object* can be a tell.

**Caveat (important).** The **current** `v5.11.2` `tags.js` we saved does **not** contain these literals; they may be encoded or tenant-gated. The **semantics above are from the prior build**; the **signal names remain in the current inventory**. Treat DataDome's named-agent checks as "shipped earlier, possibly still live" rather than "verified in the latest bundle."

## 1.5 Marlin — Claude for Chrome (architectural summary)

> **Study note.** Marlin is treated as a private study; only the architectural takeaway is summarized below, without internal paths or tenant details.

Marlin's collector contains a **dedicated, single-brand class** for Claude for Chrome. The high-level shape:

```text
class <collector>:
  CLAUDE_SIGNATURES = { "claude-agent-stop-container",
                        "claude-agent-glow-border",
                        "claude-agent-animation-styles" }
  init():
    checkExisting(CLAUDE_SIGNATURES)                 // fast path
    MutationObserver(childList, subtree)              // catch later insertions
      on added element with id in CLAUDE_SIGNATURES → trigger("cl")
  trigger():
    once-guard → postMessage("p207", {o:"cl"})        // emit
```

Architectural takeaways worth keeping:

- **`MutationObserver` over a fixed signature set** is the correct primitive when the marker is *inserted asynchronously* — the sidebar/overlay may not exist at `DOMContentLoaded`.
- **Once-guard (`claudeTriggerSent`)** — the signal is a boolean *event*, not a counter; dedupe before `postMessage`.
- **Runs in the hidden collector iframe.** This is the critical point for detection engineers: *a main-thread hook that misses the iframe will miss this.* It also explains **why this class is separate** from whatever that realm can't see — the realm matters.

## 1.6 Castle — ChatGPT sidebar canary

Castle's canary DOM pool includes the literal string **`chatgpt-sidebar`** alongside `honey`, `deal-feedback`, `_ke_alooma_tab_id`, `klarna_amazon_modal_closed`, and the rest of its ad/consent/social farm.

**Read this correctly:** it is **not a dedicated detector** — it is **one selector in a 50+ canary farm**. Its contribution is that the presence of the ChatGPT sidebar extension *changes the page fingerprint* (because the page's DOM/selector inventory is one of the things Castle fingerprints). This is the **smallest possible AI-extension signal**: no new code path, just one more string in an existing pool.

## 1.7 Arkose — `aiAgentExtensionTimeout` + string fragments

Arkose's bundle carries:

```js
var a = Math.max(0, Math.min(
  t.aiAgentExtensionTimeout ?? 90,
  i - 10
));
// ... Gr(t.a, a) with a short timeout
```

and string-table fragments:

```text
AI_BRO   MANUS_   CHATGP   pplx-a   claude
```

**Reading it.** The **name** `aiAgentExtensionTimeout` immediately implies an **extension-probe family** (the same family as Akamai/DataDome, §Part 2). The fragments — `AI_BRO` (Browser Use), `MANUS_`, `CHATGP` (ChatGPT), `pplx-a` (Perplexity), `claude` — read like **truncated brand identifiers** that would name the agent once the probe resolves. The `?? 90` default with `Math.min(i - 10)` is a **guard: the probe cannot outlive the surrounding action by more than (budget − 10)**, which is exactly what you'd build if you were probing an extension that may or may not be there.

**Status: partial.** The timeout and fragments are recovered; the **exact brand list and extension IDs are not fully mapped**. Do not treat Arkose as a full 7-brand detector — it is **extension-class with fragments**, pending a later pass.

## 1.8 Akamai — indirect, via extension enumeration

Akamai **does not** ship a named-agent detector. Its signal arrives as a **side effect of extension enumeration** (Part 2, §2.3):

- **Claude** — `fcoeoabgfenejglbffodgkkbkcdhcgfn` (loads `assets/agent-visual-indicator.js…` in the public extension)
- **ChatGPT for Google (likely)** — `cofdbpoegempjloogbagkncekinflcnj`
- Grammarly, LanguageTool, and other writing/AI extensions round out its 7 writing/AI IDs

So Akamai's "AI-agent" signal is really **`ext` mask presence + mean latency**, not DOM/global attribution. To call it "AI detection" is to **infer** the agent from the extension — a weaker claim than Forter's or DataDome's, but still real.

## 1.9 SEON — on-device AI APIs, not named agents

SEON's string table carries `ModelContext`, `LanguageDetector`, `Summarizer`, `languageDetector`, `summarizer`, plus `duckduckgo`, `credentials`, `storage`, and `superCookie`.

These are **on-device AI API capability probes** — Chrome's built-in AI surface (language detection, summarization, model context). They answer a **fundamentally different question**:

> **"Does this browser have AI APIs?"** (SEON) *versus* **"is this a named agent?"** (Forter/DataDome/Marlin).

The distinction is semantic and practical: a *user's ordinary Chrome* may have the on-device APIs enabled, while *no AI agent* is running. The two questions deserve **separate fields and separate interpretations** — the corpus is careful not to conflate them, and so should any downstream sig.

## 1.10 Fingerprint Pro — correction: `s157` is automation, not AI

**This is a correction, not a feature.** The Fingerprint Pro payload's `s157` is:

```json
{"awesomium":false,"cef":false,"cefsharp":false,"coachjs":false,
 "fminer":false,"geb":false,"nightmarejs":false,"phantomas":false,
 "phantomjs":false,"rhino":false,"selenium":false,"webdriverio":false,
 "webdriver":false,"headless_chrome":false}
```

This is an **automation-framework vector** (Selenium / Phantom / CEF / Nightmare / headless), **not** an AI-agent detector. No `isAiAgent` / `aiAgentBrand` / brand-name strings were found in the Fingerprint Pro bundle or payload.

> **Prior error, corrected here and in the compendium:** an earlier compendium entry claimed FP `s157` is an AI-agent marker. It is not. If you read the earlier version, discard that table cell.

## 1.11 Negative controls

Equally load-bearing:

- **HUMAN / PerimeterX:** no AI-agent brands in the saved `px-main.js` / `px-captcha.js`.
- **Cloudflare:** no AI-agent brands in the folded challenge VM / `jsd`. Note: Cloudflare's **anti-LLM prompt injection** targets *analysis agents* — i.e., it is trying to fool an LLM that is reading the page, **not** a browser-driving agent. That is a different threat model.
- **Akamai:** indirect only (extension mask).
- **Fingerprint Pro:** no AI-agent detector (§1.10).
- **Castle:** one canary selector (`chatgpt-sidebar`), not a dedicated detector.
- **Arkose:** partial / extension-class.

## 1.12 What this means — for detection, for agent builders, for privacy

### For detection

- **Named-agent attribution is a real, cheap signal.** Forter's 10 detectors cover the main open-source and commercial stacks (Perplexity/Comet, Browserbase, Stagehand, Skyvern, Magnitude, Manus, Grok, Muse, Browser Use). DataDome adds **Genspark, Fellou, Arc, Sequentum** — the agentic-browser direction.
- **The mechanisms are simple:** DOM selectors, injected globals, `postMessage` handshakes, stack-frame function names, native-method hooks, and extension probing. No crypto, no server proof.
- **Attribution is not trust.** Every marker is spoofable; use it as **one vote** with **cross-realm consistency** and **server-side history**.
- **Agentic browsers are the new axis.** Comet / Fellou / Genspark are detected as *browsers* (`isAiBrowser`) or dedicated signals — not just "bots."

### For agent builders (hygiene)

- The DOM / global / **stack** surface is public. Avoid **vendor-named globals** (`__stagehandInjected`, `__magnitudeShadowDOMAdapterInjected`), **vendor-named stack functions** (`hatchHitTest`, `isInteractiveElement`), and **vendor DOM IDs** (`#pplx-agent-*`, `claude-agent-*`, `chatgpt-sidebar`).
- **Extension presence is observable** — minimize `web_accessible_resources` and adopt **`use_dynamic_url`** (Part 2, §2.9).
- The goal is **not** defeating a third party; it is **not emitting a self-identifying banner in your own stack**.

### For privacy / legal

- AI-agent detection is **less legally fraught** than LinkedIn-style extension enumeration, but it is still fingerprinting. **Scope it, document it, and avoid linking it to identity beyond the session** — exactly the discipline vendors must apply to extension probing too (Part 2, §2.8).
- The named-agent list is a **vendor-attribution claim**. **Single-marker reliance → likely false positives.**

---

# Part 2 — Chrome Extension Fingerprinting

## 2.1 Why now — LinkedIn "BrowserGate" (April 3, 2026)

On **April 3, 2026**, BleepingComputer reported that LinkedIn was serving a **randomized-filename JavaScript file** that probed **6,236 Chrome extensions** by attempting to access resources associated with extension IDs, and linked the results to identifiable user profiles. The advocacy group **Fairlinked e.V.** published the "BrowserGate" report; **two lawsuits** followed. BleepingComputer independently confirmed the randomized-filename script and the resource-probing behaviour, and noted the list grew from **~2,000 (2025) → ~3,000 (early 2026) → 6,236**.

The **primitive** is the same one in this report:

```js
// presence: does a web-accessible extension resource resolve?
fetch("chrome-extension://<id>/<resource>", { method: "HEAD" })
  .then(r => r.ok); // true => extension installed
```

The differences are **scale, purpose, and consent**:

| | LinkedIn BrowserGate | Akamai | DataDome / Verisoul / Adscore |
|---|---|---|---|
| IDs | **6,236** | **61** | **1 each** |
| Delivery | randomized-filename JS | randomized-path sensor + SharedWorker | main-thread / string-table |
| Purpose | profile/identity enrichment (alleged) | anti-fraud signal | anti-fraud signal |
| Feedback | presence (+ likely timing) | mean latency + 3×30-bit mask | boolean / version |
| Legal | **two lawsuits, backlash** | not litigated here | not litigated here |

> **The lesson is not "all extension probes are LinkedIn."** It is that **the same primitive scales from 1 to 6,000 IDs with no protocol change**, and the **privacy and legal risk scales with it**.

## 2.2 Why a page can see your extensions at all

Chrome does **not** expose an "installed extensions" API to pages. But an extension can declare resources in `web_accessible_resources`, making them fetchable from web pages.

Three consequences follow, and they are the entire design space:

1. **Presence** — `HEAD`/`GET` succeeds ⇒ installed. (Akamai, DataDome, Verisoul.)
2. **Version** — `GET` the body and regex a version string. (Adscore uses `[0-9].[0-9.]+`.)
3. **Timing** — even a **failed** fetch costs time; a loaded extension can add work. Akamai records **mean round-trip across all probes** as a continuous signal — presence *and* timing in one.

Crucially, the request is **cross-origin but not blocked** for web-accessible resources, so **no permission prompt, user gesture, or extension API** is involved. That is why the technique is attractive — and why `use_dynamic_url` (§2.9) exists.

## 2.3 The cross-vendor matrix

| Vendor | IDs | Delivery | Read | Feedback | Source |
|---|---:|---|---|---|---|
| **Akamai Bot Manager** | **61** | **SharedWorker** (`blob:`), 10-wide batches, timed `HEAD` | presence + **mean latency** | `avgLatency\|mask0,mask1,mask2` | `akamai/payloads/worker-extension-probe.js` |
| **DataDome** | **1** | main-thread XHR `HEAD`, tenant-gated | presence | `obe: true` | `datadome/artifacts/tags.js` |
| **Verisoul** | **1** | `HEAD` (string table) | presence | `has_extension` / `no_extension` | `verisoul/artifacts/verisoul-strings.json` |
| **Adscore** | **1** | `GET`, reads body | presence + **version** (`[0-9].[0-9.]+`) | probe tuple | `clickfraud/results/adscore/c-adsco-bundle.js` |
| HUMAN / PX | 0 | — | — | — | only parses `chrome-extension://` in stack traces |
| Fingerprint Pro | 0 | — | — | — | no extension scheme |
| Castle | 0 | — | — | — | stack/URL parsing only |
| Forter | 0 | — | — | — | named AI agents, not extensions |
| Cloudflare | 0 | — | — | — | no extension scheme |
| Arkose | 0 | — | — | — | no extension scheme |
| Marlin | 0 | — | — | — | no extension scheme |

**Headline:** **Google Docs Offline** (`ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js`) is the **shared "real Chrome" canary** — three vendors independently probe the **same** ID. Akamai alone does a bulk sweep.

## 2.4 Akamai — the 61-ID bulk sweep

- A **SharedWorker** ships a **hard-coded array of 61** `chrome-extension://<id>/<resource>` URLs.
- It probes each with `fetch(url, {method:"HEAD"})`, **10 at a time**, `Promise.allSettled`.
- It records every round-trip and folds hits into **3 × 30-bit words**: `mask0` (0–29), `mask1` (30–59), `mask2` (60).
- It returns **`avgLatency|mask0,mask1,mask2`** — presence **and** timing.

**Catalog categories:** 3 password managers, 3 ad blockers, **7 writing/AI**, 5 shopping, 11 productivity, 5 design/media, React DevTools, Wappalyzer, IE Tab, remote support, page suspenders, and 22 unknown/other. Notable IDs: 1Password, Bitwarden, LastPass, Vimium, Grammarly, Honey, React Developer Tools, Evernote Web Clipper, Google Translate, Google Docs Offline, **Claude** (`fcoeoabgfenejglbffodgkkbkcdhcgfn`, `agent-visual-indicator.js`), Wappalyzer, WhatFont, IE Tab, Loom, Figma.

**Why a worker?** Three reasons that also matter to defenders:

- **No DOM to hook** — page-world instrumentation that watches `fetch` in the main thread **misses it**.
- **No page-world instrumentation** reach for a SharedWorker's global.
- **Reusable across tabs** — a `SharedWorker` persists, so the fingerprint can be **stable across navigations**.

## 2.5 DataDome — one tenant-gated ID (`obe`)

```js
function u() {
  var n = new XMLHttpRequest;
  n.open("HEAD", "chrome-extension://oojibhnkahnabembdeoicblilpbfmnhg/icon.0024de64.png");
  n.onload = function () {
    try { 200 === n.status && r.t("obe", !0); } catch (n) {}
  };
  n.send();
}
// gated on a specific ddjskey:
"<redacted-tenant-ddjskey>" === window.ddjskey &&
  (w.scheduleTask(c,{id:v.REFERENCE_HEALTH_EXTENSION}),
   w.scheduleTask(f,{id:v.NEX_HEALTH_EXTENSION}),
   w.scheduleTask(u,{id:v.OVERJET…}));
```

- **One ID**, main-thread XHR `HEAD`.
- **Tenant-gated** on a specific `ddjskey` — the internal signal name is `OVERJET`, so it is a **merchant-specific** check, not a generic sweep.
- Feedback: **`obe: true`** (presence) in the sensor payload.

This is the **smallest possible version** of the primitive: one bit, one merchant. (The tenant key is redacted here and not part of the technique.)

## 2.6 Verisoul — one ID, `has_extension` / `no_extension`

`verisoul/artifacts/verisoul-strings.json` carries the probe tuple:

```json
{"i":1510,"s":"chrome-extension://ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js"},
{"i":1511,"s":"HEAD"},
{"i":1512,"s":"has_extension"},
{"i":1513,"s":"no_extension"}
```

- **One ID:** Google Docs Offline (`ghbmnnjooekpmoecnnnilnnbdlolhkhi`).
- `HEAD` probe; result reported as **`has_extension`** or **`no_extension`**.
- The **same "real Chrome" canary** as Akamai and Adscore.

## 2.7 Adscore — presence **and version**

```js
Ta("chrome-extension://ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js",
   10, null, "[0-9].[0-9.]+")
```

`Ta` is a **GET helper**: reads `responseText`, optionally matches a regex, returns `[match, start, end, headers, resourceTiming]`. So Adscore does not just detect theGoogle Docs Offline extension — it extracts a **version string** from the fetched resource body.

**Two-step mechanism:**

1. `GET` (not `HEAD`) — the body is needed.
2. Apply `[0-9].[0-9.]+` to `responseText` — a deliberately loose version matcher that catches `1.0`, `1.0.4`, `2.11`, etc.

**Why this matters.** Presence is a boolean. **Version is a fingerprint-dimension** — it reveals whether the browser is freshly installed, auto-updated, or pinned. A stale version of a common extension correlates with managed enterprise fleets, stale OS images, or automation environments that installed Chrome once and never updated. Combined with the presence bit, Adscore gets **two signals from one probe**.

**Contrast with the others.** Akamai, DataDome, and Verisoul all stop at presence (`HEAD`). Adscore reads the body — which only works because `page_embed_script.js` is a *script* whose first line contains a version comment (`// Google Docs Offline vX.Y.Z`). Most `web_accessible_resources` are not version-stamped, so this technique generalizes poorly — but for the one canary every vendor ships, it doubles the bit budget for free.

**Note on the same canary.** All four vendors (Akamai, DataDome, Verisoul, Adscore) probe `ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js`. That convergence is itself evidence: the Google Docs Offline ID is treated industry-wide as the **"this is a real Chrome install with the default extension set"** baseline. A probe against it returning *absent* is more suspicious than one returning *present*.

## 2.8 Why the same primitive, different risk profiles

The four live probes share one code path but sit at very different points on the **privacy/legal gradient**:

| Axis | 1 ID (DataDome / Verisoul / Adscore) | 61 IDs (Akamai) | 6,236 IDs (LinkedIn, alleged) |
|---|---|---|---|
| **Inference strength** | weak — "default Chrome" or one merchant's canary | medium — behavior/identity classes | strong — inferred interests, tools, employment |
| **Consent posture** | defensible as anti-fraud baseline | aggressive but bounded | arguably identity profiling |
| **Legal exposure** | low | moderate | **two lawsuits** |
| **Fixable by the extension author** | yes (`use_dynamic_url`) | partially | partially |

The **6,236-ID precedent** is the cautionary tale — not because the primitive changed, but because the **breadth** crossed from *fraud signal* into *behavioral profile*. LinkedIn's probe, per the BrowserGate report, correlated extension presence with identifiable profiles. The extrapolation — "this user has the LastPass extension, therefore they handle credentials; this user has the LinkedIn Sales Navigator extension, therefore they're a sales rep" — is where the legal risk lives.

**Practical rule for anyone building this:**

- **One canary bit** (present / absent on a default extension) is defensible as a bot signal.
- **Bulk sweeps with per-ID attribution** invite the same scrutiny LinkedIn received.
- **Version extraction** is a further escalation — it correlates with *environment age*, which is closer to device fingerprinting than to fraud detection.

## 2.9 Mitigations — `use_dynamic_url` and CORS

Both mitigations are **server-side-extension-author** changes; neither is controllable by the page being loaded.

### `use_dynamic_url`

In `manifest.json`, a `web_accessible_resource` can declare:

```json
{
  "web_accessible_resources": [{
    "resources": ["page_embed_script.js"],
    "matches": ["<all_urls>"],
    "use_dynamic_url": true
  }]
}
```

With `use_dynamic_url: true`, Chrome serves the resource under a **per-install, per-session rotating URL path** instead of the stable `chrome-extension://<id>/<resource>` form. The extension ID is still *visible* (it's in the URL), but a **hard-coded probe path** — like every vendor's `page_embed_script.js` probe above — **fails**, because the path no longer matches. The probing party would need to discover the dynamic URL first, which generally defeats the purpose.

**Effect on the matrix:** all four vendors break. Akamai's 61 hard-coded URLs, DataDome's `icon.0024de64.png`, Verisoul's and Adscore's `page_embed_script.js` — all 404.

**Limitation:** `use_dynamic_url` protects only resources declared with it. Resources that *must* be stable (content-script-injected CSS referenced by fixed name) can't use it. And the **extension ID itself is still enumerable** via `chrome-extension://<id>/` probes against *any* resource the extension declares without the flag — so a vendor can fall back to probing the manifest-declared index. `use_dynamic_url` raises the bar; it does not close the door.

### CORS and `web_accessible_resources`

The reason a page can `fetch()` an extension resource at all is that `web_accessible_resources` implicitly **relaxes the cross-origin restriction** for the listed paths. A defensive setup:

- **Minimize `web_accessible_resources`** — list only what content scripts genuinely need to load from the page.
- **Prefer `matches` scoping** — restrict to the extension's own origin where possible.
- **Add `use_dynamic_url`** on everything that remains.
- **Avoid stable version-comment headers** in shipped resources — Adscore's regex works because the file self-identifies its version.

The **server side cannot help**: the fetch originates from the extension host, and the page has no way to block it via CSP or `Permissions-Policy`. The only shield is the extension author's manifest.

## 2.10 Summary and cross-links

**What Part 2 established:**

- The Chrome extension probing primitive is **one line of code**, **unprivileged**, **cross-origin-permitted**, and **invisible to most page-world instrumentation** (especially when run from a `SharedWorker`).
- It scales from **1 ID** (DataDome's tenant-gated `obe`, Verisoul, Adscore) to **61 IDs** (Akamai's masked sweep) to **6,236 IDs** (LinkedIn, alleged) with **no protocol change**.
- The **Google Docs Offline canary** is the shared industry baseline; **Adscore** additionally extracts a **version** via `[0-9].[0-9.]+`.
- **`use_dynamic_url`** is the extension-author-side mitigation; it breaks hard-coded probes but does not eliminate the ID.
- The **BrowserGate precedent** is not about the primitive — it's about **breadth and purpose**. One canary bit ≠ 6,236-ID profile enrichment, legally or ethically.

**Cross-links back to Part 1:**

- **Akamai's 7 writing/AI extension IDs** (§2.4) — including Claude (`fcoeoabgfenejglbffodgkkbkcdhcgfn`) — are the *same* mechanism that yields its indirect AI-agent signal (§1.8): `ext` mask + mean latency, not DOM attribution.
- **Forter's 10 AI detectors** (§1.3) are the *opposite* approach — named-agent DOM/global/stack markers, no extension probing at all. The two families are **complementary**: extension presence detects *which tools are installed*; AI-agent detectors detect *which agent is driving the page right now*.
- **DataDome** appears in both parts — `obe` (extension, §2.5) and the named-agent booleans (§1.4) come from the same sensor bundle under different task IDs.
- **Agent-builder hygiene** (§1.11) should include §2.9: minimize `web_accessible_resources`, prefer `use_dynamic_url`, and don't ship version-stamped bodies in fetchable resources.

**The one-sentence takeaway for both parts:**

> *The page and the extension are two surfaces of the same browser; AI-agent attribution reads the page's DOM and globals, extension fingerprinting reads the extension's declarative resources — and a defensive stack must harden both, because a detector will use whichever is cheaper.*

---

*End of `guide_AI_AGENTS_AND_EXTENSIONS.md`. Tenant keys are redacted throughout (`<redacted-tenant-ddjskey>`); Marlin is summarized architecturally only; no third-party fingerprinting deployment details are reproduced.*


---

## 2.11 Deep-Pass Addendum — Newly Discovered AI-Agent, WebMCP & Extension Probes

Our second full-bundle static RE pass across all 33 public vendor repos uncovered five additional signals that broaden both matrices above:

| Vendor | Category | Concrete Probe / Symbol | Why It Matters |
|---|---|---|---|
| **DoubleVerify** (`dv-measurements11498.js` / `11166.js`) | **WebMCP / AI-Agent** | Calls **`window.modelContext.getTools()`** → stashes result in **`dvpf_wmhec`**, paired with `__generateAccessibilityTree` and `hasFocus()` | First ad-verification vendor observed probing the emerging W3C **WebMCP** in-browser LLM tool registry. |
| **SEON** (`decoded-strings.json`) | **WebMCP + On-Device AI + Mobile AI** | Probes **`ModelContext`** alongside `LanguageDetector` / `Summarizer`, and includes **`com.openai.chat`** in its mobile/in-app package catalog | Moves SEON from pure on-device AI capability checks into explicit WebMCP + AI-app surface detection. |
| **CHEQ** (`melio-engine-47f20c4e.js`) | **Extension Enumeration** | Synchronous XHR probing of **`chrome-extension://`** resources (paired with full `$cdc_`/`__webdriver_script_func`/Sequentum detection) | Places CHEQ alongside Akamai, DataDome, Verisoul, and Adscore as an active `chrome-extension://` prober. |
| **Verisoul** (`decode-map-uniq.json`) | **Extension Absence-as-Anti-Detect** | Hardcoded `HEAD` probe to `chrome-extension://ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js` (**Google Docs Offline**) adjacent to `not_chrome_desktop` / `antiDetectChrome` | Clever inversion: instead of hunting for *malicious* extensions, flags the **absence** of Chrome's default preinstalled extension to spot stripped/headless/anti-detect profiles. |
| **Castle** (`decoded string table` + live tap) | **AI Sidebar Canary** | Active `document.querySelector("chatgpt-sidebar")` and `getElementById("sidebarr-app")` calls on every load | Confirms Castle's AI-assistant DOM queries execute live, not just as dead strings. |


### 2.12 CHEQ (`melio-engine-47f20c4e.js`) — The Sleeper #1 AI-Agent, Electron, WebMCP & Captcha-Solver Detector

Decoding all **68** single-byte XOR calls (`*.On(str, k)`) in CHEQ's 161 KB `melio-engine-47f20c4e.js` vaulted CHEQ past Forter (10) and DataDome (7) into the **widest AI-agent + extension + captcha-solver catalog in the corpus** (full teardown in [`DEEP_BUNDLE_TEARDOWNS.md`](DEEP_BUNDLE_TEARDOWNS.md)):

- **OpenAI Codex / ChatGPT Atlas:** `#codex-browser-sidebar-comments-root`, `#codex-agent-overlay-root`, and `document.oai.annotation.{request, registerControls, registerSurface}`
- **Electron-based AI browsers:** `CSS.supports("-electron-corner-smoothing", "37%" | "system-ui" | "37px")` contrasted against `"definitely-not-valid"`, plus `<webview>` / `getWebContentsId`
- **Opera Browser Operator:** `document.documentElement.classList.contains("browser-operator-animation")` + `<style>` scan for `-opera-shader`
- **Browser extensions:** **Nanobrowser** (`chrome-extension://imbddededgmcgfhfpcjmijokokekbkal/icon-32.png`), **Claude for Chrome** (`chrome-extension://fcoeoabgfenejglbffodgkkbkcdhcgfn`), and **Google Docs Offline absence check** (`chrome-extension://ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js`)
- **Agent frameworks:** **Stagehand v1–v3** (`__stagehandV3__`, `__stagehandV3Injected`, `__stagehand__`, `__stagehandInjected`, `__stagehandLocatorScripts`, `processAllOfDom`, `processDom`, `waitForDomSettle`), **Manus** (`manus-action-mask-host`, `[id^="manus-action-mask"]`), **Perplexity Comet** (`[id^="pplx-agent"], [id^="pplx-icon"]`), **Genspark**, **Muse/Hatch** (self-deleting 10 s `document.elementFromPoint` wrapper regex-matching `deepestHitAt` in stack traces), **Instinct-Fill** (`instinct-fill`, `assertNativeEditable`, `flaggedInvalid`), and **Playwright MCP** (`__pwInitScripts`, `__playwright_snapshot_streamer`, `playwright-highlight-container`)
- **WebMCP & On-Device AI:** `LanguageModel` + `ModelContext` + `WebMCPEvent`
- **Captcha-solver extensions:** `__cmRecaptcha2InterceptorInstalled` (CapMonster), `grecaptcha` getter/setter descriptor audit, `initGeetest` / `initGeetest4`, plus `1Password` method checks
