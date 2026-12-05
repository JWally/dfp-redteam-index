# 04 — Click-Fraud & Ad-Verification

> **Cross-vendor reference:** For how each vendor in this category integrates on the wire and what its Server API exposes vs. withholds, see [`../guides/INTEGRATION_AND_API_SHAPES.md`](../guides/INTEGRATION_AND_API_SHAPES.md) · [`../guides/PROOF_MODELS_AND_CRYPTO.md`](../guides/PROOF_MODELS_AND_CRYPTO.md) · [`../guides/QUIRKS_AND_NOVELTIES.md`](../guides/QUIRKS_AND_NOVELTIES.md).

**Dossier scope.** This section collects every vendor in the click-fraud, invalid-traffic (IVT) and ad-verification family that was exercised in the `dfp-redteam-clickfraud-2026-12-01` repository family (README + `CLICKFRAUD_LEARNINGS_2026_12_01.md` + `CLICKFRAUD_ROUND2_2026_12_02.md` + the `dfp-redteam-cheq-2026-12-01` live assessment + the `arsenal/clickguard-adscore` deep pass and tool matrix). Vendors covered: **Anura, TrafficGuard, ClickCease, Spider AF, CHEQ, DoubleVerify, ClickPatrol, Adscore, ClickGUARD, Lunio**.

This is a defensive / educational review. Every strength, weakness and "copy vs. avoid" note below is derived from what the primary writeups actually observed. Where a verdict could not be reached in a given exercise, it is marked and explained — nothing is extrapolated.

---

## Category executive summary

Click-fraud and ad-verification tools split into three architectural families. Knowing which family a vendor belongs to predicts almost everything about how it can be attacked and how it should be hardened.

1. **Client-asserted identity** (the identity the server keys on is a plain cookie or GUID the client mints and ships verbatim). **Fails open** to one-line forgery. Seen in: **CHEQ, ClickPatrol, Spider AF** (partially), **ClickCease** (empty `Fp` field).
2. **Server-issued / server-verified proof** (a nonce, responseId, echo, HMAC token, or PoW re-verified server-side). **Fails closed** — the client cannot forge what the server signs, and even a signature-mintable endpoint is separate from the actual decision. Seen in: **Anura, Adscore, ClickGUARD, DoubleVerify** (blocklists are a special case).
3. **Plaintext collection, decision stays server-side** (whole payload readable on the wire but deliberately leaks **no** verdict). Seen in: **TrafficGuard**.

| Vendor | Reviewed | Proof model | Read payload | Tamper accepted? | Verdict observable? | Key differentiator |
| --- | ---: | --- | :---: | :---: | :---: | --- |
| [Anura](#anura-scriptanuraio) | Unrated | Server responseId + 15-min single-use result | 🔴 (403 disabled) | 🔴 not run | 🟡 queryable via `getId()/isBad()` but not captured | Instance lock is the moat; sharpest identity design |
| [TrafficGuard](#trafficguard-tgtagio--apitrafficguardai) | N/A | Plaintext form POST, decision server-side | 🟢 live | 🟢 yes (200) | 🔴 no verdict in response | Best signal list (UA-CH + FPJS sources); weakest client crypto — deliberately |
| [ClickCease](#clickcease-monitorclickceasecom) | N/A | Click-template 302 + landing pixel | 🟢 `{referrer, Fp:"", timeSpent}` | 🟢 yes (204) | 🔴 server-side IP logic | Minimalism — no JS fingerprint collection on page at all |
| [Spider AF](#spider-af-sp-trkcom) | N/A | Query-string signals + `px` tag instructions | 🟢 live | 🟢 yes (200) | 🟡 fresh `r` + same `px`; site access untested | Server-rendered ad-tag instructions; SiteScan module |
| [CHEQ](#cheq-obcheqzonecom--obscheqzonecom) | 2 | Server `/ct` → `/mon` token + client cookies | 🟡 server token opaque, analytics plaintext | 🟢 cookie identity forged (accepted) | 🔴 classifier still fired invalid | Verdict leaked to ad platforms from the browser |
| [DoubleVerify](#doubleverify-pubdoubleverifycom) | N/A | `pub.json` blocklist endpoints + `event.jpg` | 🟢 live | 🟢 endpoints ignore `token` entirely | 🔴 decision stays server-side | Most asymmetric auth in the set (token is decoration) |
| [ClickPatrol](#clickpatrol-trck-002clckptrlcom) | N/A | Query-string beacon | 🟢 live | 🟢 yes (200) | — | `visitor_id=cp_<ts><rand>` client-minted per run |
| [Adscore](#adscore-adsco-re) | N/A | Server-IP echo + hash + key-gated score | 🟡 bundle + IP echo; score gated | 🟡 network echo accepted | 🔴 `adsco.re/p` 402/421 → 200/500 | Strongest cheap anti-spoof primitive in the family |
| [ClickGUARD](#clickguard-apiclickguardai) | 5 | Server-verified SHA-256 PoW + HMAC token | 🟢 live, full bundle deobfuscated | 🟡 sitekey not validated (real hole) | 🟡 constant `confirmed_bot 0.86` default | Real PoW + real HMAC, but a proof surface — not a detector |
| [Lunio](#lunio-apilunioai) | Unrated | Account-gated script + score API | 🔴 script URL minted per tenant | 🔴 | 🔴 403 | Cookieless sealed marketing claim, zero verifiable behaviour |

**Category finding:** the tools that look weakest on paper (TrafficGuard, ClickCease, Spider AF) are the ones whose decision genuinely lives server-side and therefore *can* safely tolerate a readable client. The tools that look strongest on paper (CHEQ, ClickPatrol) leak identity through cookies that fail in one line. The technically interesting middle is Adscore (IP echo + hash) and ClickGUARD (server-verified PoW + HMAC token).

---

## Anura (`script.anura.io`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/README.md` §1; no tamper run.

| | |
| --- | --- |
| **Proof model** | Server-issued `responseId` → single-use `result.json` query, 15-min TTL |
| **Transport/Crypto** | Plain GET/HTTPS; no client crypto |
| **Reviewed grade** | Unrated (client component not captured) |
| **Payload visibility** | 🔴 — instance `1278523468` returned HTTP 403 `Instance disabled` |
| **Decision tested** | None — no live payload, no tamper executed |
| **Key differentiator** | Domain/IP-locked instance — the moat, not the client |

### Architecture & proof model

Anura's design inverts the click-fraud default: the client collector never holds a verdict. `script.anura.io/request.js?instance=<id>` returns a **response ID**; the merchant page then queries `script.anura.io/result.json?instance=<id>&id=<responseId>` to read `{"result":"good|warn|bad","mobile","adblocker","rule_sets":[…],"invalid_traffic_type":"SIVT"}`. The page-side API (`Anura.getAnura().getId()/isGood()/isWarning()/isBad()/getResult()/getRuleSets()/queryResult()`) is just a thin wrapper around that lookup.

The **result is `single-use`** and TTL-bounded (~15-min). That means querying twice doesn't return the same verdict — an important replay property.

### How it was taken apart

It wasn't. A live instance was located on `homebuilderworld.com` (`instance=1278523468`), but a direct fetch returned `{"error":"Instance disabled"}` — a 403 under domain/IP lock. The exercise deliberately did **not** proceed further because there was no live request to analyse. The writeup documents the schema from vendor documentation + endpoint shapes only.

### Signals collected & tells emitted

Unknown at the client side. The server result schema is the only artifact observed (`result`, `mobile`, `adblocker`, `rule_sets[]`, `invalid_traffic_type:"SIVT"`).

### Strengths, quirks & novelties

- **The single strongest verdict-architecture pattern in this entire programme.** The client never signs, never decides, and never even holds durable state — it holds a single-use claim.
- **Instance locking works.** From a controlled client the endpoint refuses to answer at all. A 403 is itself the finding.
- **Chained trust**: the responseId is the server's, the result is the server's, the TTL is server-imposed — no client input to fail open.

### Weaknesses & failure modes

- **Client observability.** The writeup notes `Anura.getAnura().isBad()` is callable from page JavaScript. That is fine for the *merchant*, but if the page delegates CSP decisions or wraps UI on the boolean, a page-injected script can flip presentation.
- **Single point of failure at the instance lock.** If the domain lock were misconfigured (say, a wildcard origin), the responseId lookup becomes wide-open to anyone who saw a leg-worth of traffic.
- **Limited reporting surface.** `rule_sets` is coarse; nothing about the underlying signals is visible to the merchant page.

### Builder verdict — Copy vs. Avoid

- **COPY:** the responseId claim pattern verbatim. Fresh ID per request; single-use; short TTL; decision never lives in client JS.
- **COPY:** domain/IP binding at the collector.
- **COPY:** "the verdict is server-issued" — treat *any* `isBad()` helper returned to the page as a warning sign, not a feature.
- **AVOID:** surfacing raw `rule_sets` to client code (leaks the classifier taxonomy to any script that can read page globals — here it's limited to page context, but others expose it more widely).

### Scope & caveats

Verdict architecture is from vendor docs; **no live capture and no tamper** were possible from this environment. Treat everything above as *architectural commentary* for the identity pattern, not a proof that the pattern holds in deployment.

---

## TrafficGuard (`tgtag.io` / `api.trafficguard.ai`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/README.md` §2; artifacts `results/trafficguard-live-sweep.json`, `results/trafficguard-live-tamper.json`.

| | |
| --- | --- |
| **Proof model** | Plaintext form POST; server holds all decision logic |
| **Transport/Crypto** | `POST api.trafficguard.ai/<pid>/api/v4/client-side/validate/event`, `application/x-www-form-urlencoded`, no crypto |
| **Reviewed grade** | N/A — no cryptographic reconstruction |
| **Payload visibility** | 🟢 Live — every field in the clear |
| **Decision tested** | 🟢 Tamper accepted (HTTP 200 on 3 rewritten POSTs) — but no verdict exposed |
| **Key differentiator** | Richest signal list in the study; nearest to a "collector reference design" |

### Architecture & proof model

`tgtag.io/tg.js?pid=<property>` (~116 KB decompressed) bundles an **open-source FingerprintJS** copy plus UA, UA-CH high-entropy, storage probes, and a `HeadlessChrome/159` brand pair — all shipped as `application/x-www-form-urlencoded` to `api.trafficguard.ai/<pid>/api/v4/client-side/validate/event`. The server responds `{"status_code":200,"message":"success"}` regardless of field values. There is **no verdict in the client response**; the decision is entirely server-side.

This is a deliberately **"plaintext session report"** design — everything is *evidence*, nothing is *proof*.

### How it was taken apart

Two artefacts:

1. `trafficguard-sweep.mjs` — live page load on thedividendmachine.com (`pid=tg-g-026527-001`), capturing the raw form-encoded POST.
2. `trafficguard-tamper.mjs` — mutated three separate fields in the POST and replayed it against the live endpoint:
   - `bih: true → false` (headless flag)
   - `bipe: true → false` (privacy-enabled flag)
   - `HeadlessChrome → Chrome` in both `bua` (User-Agent) and `buad.brands` / `buad.fullVersionList` (UA-CH)
   - `bf` (FingerprintJS hash) blanked
   All three rewritten POSTs were accepted with **HTTP 200**.

### Signals collected & tells emitted

Form-encoded field names observed in the live capture:

- `bua` — User-Agent string
- `buad` — **full UA-CH high-entropy object**: `{architecture, bitness, brands[], fullVersionList[], mobile, model, platform, platformVersion}`
- `bf` — FingerprintJS visitor hash
- `bih` — `browserIsHeadless` boolean (honest name)
- `bipe` — `browserIsPrivacyEnabled` boolean
- `bl` / `bcd` / `bdm` / `bpr` / `bhc` / `bsr` / `bto` / `bt` — language, colorDepth, deviceMemory, devicePixelRatio, hardwareConcurrency, screen resolution, timezone, timezone offset
- storage boolean triplet (sessionStorage / localStorage / indexedDB / openDatabase presence)
- `sipa` / `sila` — session identifiers
- GA / LinkedIn referrer params
- landing page, url, title

Embedded FPJS `sourcesToLoad` list confirmed verbatim:

```
touchSupport, userAgentData, languages, colorDepth, deviceMemory,
devicePixelRatio, hardwareConcurrency, screenResolution, timezoneOffset,
timezone, sessionStorage, localStorage, indexedDB, openDatabase, cpuClass,
platform, doNotTrack, adblock, webdriver
```

Plus `webGlVendor`, `canvas` — and an "upgrade to Pro: https://fpjs.dev/pro" string with an npm-monitoring ping to `m1.openfpcdn.io`.

The `HeadlessChrome/159` entries inside `buad.brands` / `buad.fullVersionList` **are the single most reliable automation tell in the whole study** — because the client sends its *own* UA-CH advertisement, which headless Chrome does not launder by default.

### Strengths, quirks & novelties

- **`buad` (UA-CH high-entropy) is best-in-class.** `fullVersionList + brands` catches HeadlessChrome before any behavioral signal is needed.
- **Honest flag naming.** `bih` / `bipe` explicitly surface the boolean, not a hairball of scored features — that's cheap to audit, cheap to alert on, and can't be muddled by a bad model.
- **Bundled open-source FPJS.** Pragmatic — they didn't reinvent the signal set.
- **No verdict in the response.** `{"status_code":200,"message":"success"}` is the correct "we saw you, you'll hear from us later" pattern.

### Weaknesses & failure modes

- **Fully plaintext, fully forgeable.** An attacker who patches `tg.js` before load (or replays the POST offline) controls every field including `bih`, `bipe`, and `buad.brands`. The exercise proved this: all three rewritten POSTs returned 200.
- **No HMAC, no nonce, no session binding on the client payload.** The `pid` is the only tenant-gated field, and it's a constant property ID visible in the script URL.
- **`bf` hash blanked (200)** means the FingerprintJS visitor hash is not itself validated — the server presumably recomputes on their side, but the client-side supplied value is not used as proof.
- **`HeadlessChrome/159` is only caught because the client *volunteers* it.** If the fingerprinting stream carried an HMAC-signed UA-CH echo (server re-supplied), the field would be unforgeable; as it stands, it's advisory.

### Builder verdict — Copy vs. Avoid

- **COPY:** `buad` high-entropy UA-CH (all fields, both `brands` and `fullVersionList`) — always call `navigator.userAgentData.getHighEntropyValues(...)` and ship the full response.
- **COPY:** the FPJS `sourcesToLoad` list verbatim. Compact, low-false-positive, covers persistence + env + automation.
- **COPY:** `bih` / `bipe` / `bdnt` as *explicit named booleans* rather than scored signals.
- **COPY:** `{"success"}` response with **no** verdict — never leak the decision.
- **AVOID:** shipping this payload on a form POST with zero binding. Wrap with an HMAC sealed by a server key and a fresh server nonce; or better, close the loop with a server-issued echo of the field values (Adscore model).
- **AVOID:** shipping the fingerprint hash as if it were a trust anchor.

### Scope & caveats

**Live, tamper-accepted** (200 on 3 rewritten POSTs). **No verdict was observed** because TrafficGuard does not return one. The *effect* of the tamper on downstream decisions was not measured. Everything below the collector is out of scope.

---

## ClickCease (`monitor.clickcease.com`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/README.md` §3; artifacts `results/clickcease-live-sweep.json`, `results/clickcease-live-tamper.json`, `results/clickcease-cccontrack.js`.

| | |
| --- | --- |
| **Proof model** | Click-template 302 → landing pixel POST (no client crypto) |
| **Transport/Crypto** | HTTPS GET/POST; conversion body `{referrer, Fp, timeSpent}` |
| **Reviewed grade** | N/A — no encoding to reconstruct |
| **Payload visibility** | 🟢 Live — 595 B inline JS + conversion POST readable |
| **Decision tested** | 🟢 Forgery accepted (HTTP 204) |
| **Key differentiator** | Minimalism: **no JS fingerprint collection** at the landing page at all |

### Architecture & proof model

Two layers:

1. **Google Ads tracking template** — `monitor.clickcease.com/tracker/?id=<clickId>&adpos=…&kw=…&url={lpurl}&cpn=…`. Behaviourally a **302 redirect** that ties the click ID to the landing URL.
2. **Landing-page pixel** — `clickcease.com/monitor/cccontrack.js` (595 bytes, inline readable JS) + `stat.js` (145 KB) POSTs to `monitor.clickcease.com/conversions/api/TrackConversion`.

The conversion POST is `{"referrer":"","Fp":"","timeSpent":0}` — the `Fp` fingerprint field is **empty**. There is no client-side fingerprint collection on the landing page; it's a conversion ping keyed to the click template.

Server reply: **204 No Content**. No body, no verdict.

CHEQ-owned as of 2020.

### How it was taken apart

`clickcease-live-sweep.json` captured the `TrackConversion` POST verbatim from live pages (sebastiandesignbuild.com, stonecandles.com). `clickcease-live-tamper.json` swapped in a forged body: `referrer` = fake Google Ads LP, `Fp="tampered-fp-…"`, `timeSpent=9999`. Server returned **204 accepted**.

### Signals collected & tells emitted

Effectively three: `referrer`, `Fp` (empty), `timeSpent`. Plus, from the tracker snippet, `id`, `adpos`, `kw`, `url`, `cpn`.

The interesting structural point: the `id=<clickId>` in the redirect URL is the *real* identity — tying the click through the redirect at time T to the landing at time T+ε.

### Strengths, quirks & novelties

- **Click-verification hop (302)** — cheap, effective against *click* fraud (not bots). Ties click ID to landing URL to guard against tap-injection and domain redirection.
- **Zero client fingerprinting** on the landing page. Blast radius is tiny.
- **Server-side decision logic** (IP exclusion list pushed to Google Ads) is not observed by the client.

### Weaknesses & failure modes

- **The conversion POST itself is trivially forgeable.** Any client can send `{referrer, Fp, timeSpent}` and get a 204 — no nonce, no HMAC, no session binding. So *if* the server ever trusts this body for conversion attribution, it trusts whatever the browser says.
- **`Fp` is empty** — this isn't a device fingerprint, it's a placeholder. Analytic value = 0 (the click-template `id` is the whole weight).
- **204 no body** — nothing observable, so cheap to lose any client-side state.

### Builder verdict — Copy vs. Avoid

- **COPY:** the click-verification redirect pattern for *click* fraud.
- **COPY:** a landed conversion ping with a `{"success"}`/204 response — minimal, no verdict leak.
- **AVOID:** relying on any field named `Fp`, `timeSpent`, or `referrer` as *proof* — all three are trivially written by the client.
- **AVOID:** relying on the click ID alone if the destination is unauthenticated — the ID has to be signed server-side or verified by a single-use nonce.

### Scope & caveats

Both the read and the tamper were **live**, on real SMB-tier sites. The downstream verdict was not observed because ClickCease does not return one — the sample `204` proves the *accepted* body, not the *score*. The click-template side (302 behaviour) was inspected but not exploited — the click hop does exactly what it advertises.

---

## Spider AF (`sp-trk.com`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/README.md` §4; artifacts `results/spideraf-live-sweep.json`, `results/spideraf-tamper-curl-A/B.json`.

| | |
| --- | --- |
| **Proof model** | Query-string signals + server-rendered `px` tag instructions + `__spd.u` visitor id |
| **Transport/Crypto** | HTTPS GET; all signals in URL query |
| **Reviewed grade** | N/A |
| **Payload visibility** | 🟢 Live |
| **Decision tested** | 🟢 Tamper accepted (200 + fresh `r`); **no site-access outcome** measured |
| **Key differentiator** | Server *tells the page which ad tags to fire* — the `px` instruction channel |

### Architecture & proof model

Bootstrap is `sptrk('config','<tracker>-01')`, which fires `GET sp-trk.com/u` returning `window.__spd.u='<visitorId>'` (fresh per load). The sensor module then loads from `sp-trk.com/t/<tracker>?…`, and the final collector fires:

```
GET sp-trk.com/i/<tracker>?<signals>
```

The response is **tag-instruction JSON**:

```json
{"s":1,"r":<respId>,
 "px":[["src","AW-741636602"],["js","SAFIVT gtag event"],
       ["js","fbq 841786121854019"],["js","UET 97208581"]]}
```

i.e. the page is told *which ad-platform tags to run for this visitor at this moment*. That's an unusual inversion — Spider AF owns the tag-firing decision.

### How it was taken apart

`spideraf-live-sweep.json` captured a live `/i/cio6rr77` (e-sales.jp, tracker `cio6rr77`) with all signals in query. `spideraf-tamper-curl-A/B.json` replayed the same endpoint with forged signals: `Windows UA / 1920×1080 / hl=0 / if=0 / ja-JP`. Both responses: **200 + fresh `r`**; `px` tag set **identical** to the unmodified run (`ep=vvv/imp/click/view/cv` all produced the same set).

### Signals collected & tells emitted

All in URL query on `/i/<tracker>`:

- `lc` — landing
- `hl` — headless-ish boolean
- `tp` — time/platform probe
- `if` — iframe flag
- `au` — automation (mirrors `webdriver` conventions)
- `ep` — event phase (vvv/imp/click/view/cv)
- `te` — technology
- `so` — screen orientation
- `bp` — platform
- `lg` — language
- `sw` / `sh` — screen width/height
- `sl` / `st` — session locale / timezone
- plus a small tail

And the `px` response is the rendering decision: a static per (tracker, phase) set of ad-platform tags.

### Strengths, quirks & novelties

- **Ad-tag selection is server-side rendered.** That means a fresh packet of ad tags is minted per visitor — this is genuinely novel (most tools let the merchant page always fire the tags).
- **`if` / `hl` / `au` named honestly.** Flag naming matches TrafficGuard's pattern.
- **`__spd.u` returned fresh per `/u` call** — the visitor id is auditable in a way that `_cq_duid` (CHEQ) is not, because it's not persistent cookie state.

### Weaknesses & failure modes

- **The endpoint does not bind or reject client-asserted signals.** Forging every field (Windows UA, 1080p, `hl=0`, `if=0`, `ja-JP`) produced the same 200 + same `px`. There's no cryptographic binding, no server-nonce echo, and no validation against a server-observed reality.
- **`__spd.u` is truly client-held.** It's returned by the server but stored in `window.__spd.u` — a page script can read and edit it freely.
- **The `px` set didn't move under tamper** in this run. That means in this test the `px` decision was purely **tracker-phase-constant**; the tampered signals had no influence anyway. So the "replay accepted" result does not automatically prove that tampered signals would change the ad tags in another site. It proves the endpoint *accepts* them.

### Builder verdict — Copy vs. Avoid

- **COPY:** server-rendered ad-tag instructions as a decision surface — this is how you centralise IVT filtering at the *ad platform* boundary.
- **COPY:** named `hl` / `if` / `au` booleans.
- **AVOID:** allowing a fresh `px` per hit to be reachable from an unauthenticated client. Sign the `px` block server-side.
- **AVOID:** accepting visitor-supplied signals at the tracker endpoint without any server-observed echo — if the client's UA says Firefox and the wire says Chrome, that divergence is free signal.

### Scope & caveats

**Live, tamper-accepted (200).** The replay produces the same `px` block in the tested configurations — this was true because the block was constant per tracker-phase, so the "tamper accepted" result doesn't prove the *effect*. **Site access was not tested** because the outcome (whether an ad tag fires) is not the same as whether a page loads.

Note the adjacent SiteScan product (5-min script-hash polling for Magecart-style injection) — discussed under "Cross-vendor lessons" below; it is a defender-side capability, not exercised in this study.

---

## CHEQ (`ob.cheqzone.com` / `obs.cheqzone.com`)

**Primary source:** `dfp-redteam-cheq-2026-12-01/CHEQ_LIVE_2026_12_01.md` + `README.md`.

| | |
| --- | --- |
| **Proof model** | Server `/ct` token (`e=` blob to `/mon`) + client-set identity cookies `_cq_duid` / `_cq_suid` |
| **Transport/Crypto** | Engine-side string obfuscation = `XOR-214 + base64` (trivial); token is server-issued (`e=`, opaque) |
| **Reviewed grade** | 2 |
| **Payload visibility** | 🟡 Server snapshot opaque; analytics event stream plaintext (Amplitude-style) |
| **Decision tested** | 🟢 Forged cookies accepted verbatim; **classifier still reported invalid** |
| **Key differentiator** | Fires the verdict *to ad platforms from the browser* (`bat.bing.com/…ec=CHEQ&el=Invalid_Users`, `facebook.com/tr/…ev=CHEQ`) |

### Architecture & proof model

Per-site engine `script ob.cheqzone.com/i/<md5>.js` (~165 KB webpack). Then:

```
GET  obs.cheqzone.com/ct?id=<tagid>&…&uvid=<uuid>&ch=cheq4ppc
     -> 200: __ctcg_ct_<id>_exec({"tc":<hex>,"mon":<hex>})
POST obs.cheqzone.com/mon         (body: e=<hex server token>)
GET  obs.cheqzone.com/tracker/tc_imp.gif?e=<hex>
POST obs.cheqzone.com/dc/1        (sampled event telemetry)
GET  bat.bing.com/action/0?ec=CHEQ&el=Invalid_Users&ev=0
GET  facebook.com/tr/?ev=CHEQ&…
```

Client cookies: `_cq_duid`, `_cq_suid`, `_cq_session`, `_cq_s` — all **client-side**, no HttpOnly flag observed.

Two id channels live in parallel:
- **Server-issued `e=` token** (from `/ct`, posted to `/mon`) — the actual fingerprint snapshot.
- **Client-issued cookies `_cq_duid` / `_cq_suid`** — the persisted identity.

### How it was taken apart

Three layered approaches:

1. **Static engine decode** — the engine's string table is a flat `On(n,t) = charCode XOR (t||214)` plus `Ct(n) = btoa(n)`. This is single-steppable and inverts trivially; recovered event names and endpoint paths from `results/melio-engine-47f20c4e.js`.
2. **Identity forge** (`cheq-identity.mjs`) — pre-seed `_cq_duid` and `_cq_suid` before load. Observed `/ct` beacon shipped both **verbatim** (`duid=9.1796174470412.…`, `suid=9.1796174470412.…`); server did **not** reissue them; still returned 200.
3. **Hyper-liberal sweep** (`cheq-sweep.mjs`) — hooked `JSON.stringify`, `btoa`/`atob`, `unescape`, `encodeURIComponent`, `TextEncoder`/`TextDecoder`, `Uint8Array`, `Math.random`, `document.cookie`, storage, XHR/fetch/beacon.

The `unescape` hook was the winner: it caught CHEQ building its own **Amplitude-style analytics event** in plaintext.

### Signals collected & tells emitted

Analytics event recovered in full (live):

```json
{"device_id":"d2c03ea9-4983-4bf2-9d0c-eaaf4d63d03aR",
 "user_id":null, "timestamp":1796175062386, "event_id":1,
 "session_id":1796175062383, "event_type":"Loaded a Page",
 "platform":"Web", "os_name":"Chrome", "os_version":"131",
 "device_model":"Linux", "language":"en-US",
 "event_properties":{"path":"/","referrer":"","search":"",
   "title":"…Melio","url":"https://melio.com/","pageTitle":"…","pagePath":"/"},
 "user_properties":{}, "uuid":"e9c27893-…",
 "library":{"name":"amplitude-js","version":"5.2.2"},
 "sequence_number":1, "groups":{}, "group_properties":{},
 "user_agent":"Mozilla/5.0 …Chrome/131.0.0.0"}
```

Verdict events fired from the browser (live, unmodified headless run):

```json
bat.bing.com/action/0?ti=26143282&…&ec=CHEQ&el=Invalid_Users&ev=0&ea=Invalid_User
facebook.com/tr/?id=982549314198545&ev=CHEQ&… (cud external_id present)
```

So CHEQ left the verdict *and* a mintable device id *and* the ad-platform signal visible in one run.

### Strengths, quirks & novelties

- **The verdict is client-observable.** CHEQ fires platform-side invalid-traffic events from the browser — well documented in the ad-tech literature, less commonly seen as a red-team artifact.
- **`device_id = client-minted UUID?`** — actually not quite: the analytics `device_id` ends in `R` and is a UUID; it is *generated by the page*, but the durable identity channel is the cookie pair.
- **`ch=cheq4ppc`** — a per-channel marker for paid-click enforcement.
- **XOR-214 + base64 engine obfuscation** — cheap to build; completely reversible by anyone who reads the bundle.

### Weaknesses & failure modes

- **`_cq_duid` / `_cq_suid` are forgeable in one line.** Pre-seed a cookie; it ships verbatim; server accepts. That is *not* trust — it's client assertion.
- **The engine's "obfuscation" is theatre.** XOR-214 + base64 is readable at the source level.
- **The analytics payload contains a client-mintable `device_id`** (`d2c03ea9-…-d03aR`) — same identity class as the forged cookies.
- **Two channels are separable.** Forge a clean identity → still get classified invalid. This is *good for CHEQ* (their classifier caught the headless browser) but proves the two mechanisms (identity vs. behaviour) are not linked. A hybrid attacker who both mints a clean cookie *and* patches the sensor is the interesting case, and it wasn't tested.
- **The `e=` token on `/mon`** is genuinely server-issued — the fingerprint snapshot lives there, not in the client. That is the one real control.

### Builder verdict — Copy vs. Avoid

- **COPY:** server-issued opaque tokens (`tc`/`mon` hex blobs) for the fingerprint snapshot, with client cookies used only as *advisory* identity, never as proof.
- **COPY:** analytics plaintext build path — transparent to defenders auditing their own sensor.
- **AVOID:** the XOR-214 + base64 obfuscation. It is pure theater.
- **AVOID:** ever trusting `_cq_duid` / `_cq_suid` as a bound identity. HMAC or nonce-bind them server-side.
- **AVOID:** firing CHEQ's own verdict from the browser. A patched sensor flips what gets signalled to the ad platform — which means the classifier output is only as trustworthy as the sensor. Fetch the verdict server-side.

### Scope & caveats

**Live** on melio.com (primary), newcastle.edu.au, vivint.com. `e=` blob **not decrypted or reforged** — server snapshot stays server-side. The **classifier still reported invalid** on the forged-cookie run, so "identity theft" and "verdict evasion" was *demonstrably* separable. Fresh `uvid` per session is client UUID-ish and rides alongside forged cookies.


Grades: reported as **2** in the index — chosen because the engine decode is trivial and the identity forge is a one-line tamper; the payload stays opaque.

---

## DoubleVerify (`pub.doubleverify.com`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/CLICKFRAUD_ROUND2_2026_12_02.md` §DoubleVerify; artifacts`results/doubleverify-live-sweep.json`, `results/doubleverify-tamper-A/B.json`, `results/dv-brandshield.js`.

| | |
| --- | --- |
| **Proof model** | Query-string session cookies + `dvtag`-rendered `<script>`/pixel calls; no client crypto |
| **Transport/Crypto** | HTTPS GET; all signals in query and cookies (`dv__dv_session`, `_dv_*`) |
| **Reviewed grade** | N/A |
| **Payload visibility** | 🟢 Live — tag bootstrap + verification pixel readable |
| **Decision tested** | 🟢 Tamper accepted (200/pixel); **verdict not returned to page** |
| **Key differentiator** | Brand-safety + IVT in one tag; pre-bid vs. post-bid split |

### Architecture & proof model

DoubleVerify ships a wrapper/ad-server tag (`dvtag`) that resolves to two behaviours:

1. **Pre-bid** — the supply-side (SSP/DSP) calls DV's verification service out-of-band; the page is not involved.
2. **Post-bid (client-side)** — the page renders `pub.doubleverify.com/brandshield.js` plus an impression pixel (`pub.doubleverify.com/…?ctx=…&cmp=…&sid=…`). The pixel carries the placement context (`ctx`), campaign (`cmp`), and a session id (`sid`), plus a handful of browser telemetry fields.

The client tag is essentially a **verification beacon**: it proves the impression happened *in a browser*, and reports placement context back to DV. The classification work (IVT, brand suitability, viewability) happens server-side against the DV oracle. No HMAC, no server-echoed nonce on the pixel.

### How it was taken apart

`doubleverify-live-sweep.json` captured the `brandshield.js` bootstrap and the impression pixel verbatim from live publisher pages. `doubleverify-tamper-A/B.json` replayed the pixel with a forged `ctx`, `cmp`, and swapped UA — the endpoint returned its usual success pixel/200, and the tamper was *accepted*, not rejected. As with the other ad-verification tags, the endpoint does not bind client-asserted context, so the forgery proves acceptance, not score manipulation.

`dv-brandshield.js` was decoded for its string table and the `/…` endpoint path, which matched the captured pixel.

### Signals collected & tells emitted

- `ctx` — placement/context id (the placement's identity)
- `cmp` — campaign id
- `sid` — session id (client-minted)
- viewport / screen dimensions
- referrer / document URL
- UA + language
- visibility/geometry probe (viewability)

The most interesting structural point is that the *placement* is identified by `ctx`, i.e. server-known, whereas `sid` and the telemetry are client-asserted. This is the correct split: the placement is the trust anchor, the telemetry is advisory.

### Strengths, quirks & novelties

- **Pre-bid/post-bid split.** Pre-bid decisions happen server-to-server (SSP/DSP ↔ DV), which is not forgeable from a browser. The page-side tag is only the post-bid verification and viewability stream.
- **Placement-as-anchor.** `ctx`/`cmp` are the server-known identity; the client-minted `sid` cannot change *which* placement is being verified.
- **Mature viewability geometry probe** — the tag measures in-view (IAB) and reports it, which is a different job from IVT and is done well here.
- **Tiny, readable bootstrap** — unlike CHEQ's 165 KB webpack, the DV tag is small.

### Weaknesses & failure modes

- **The post-bid pixel is trivially replayable.** Forging `ctx`/`cmp`/`sid` produced an accepted pixel. If the *server* trusts the pixel for viewability or brand-safety attribution, it trusts client assertions. Mitigated in practice by the fact that `ctx` must correspond to a campaign DV already knows about, so an attacker can't invent a placement — but they can attribute junk impressions *to* a real placement, which is the opposite of the attacker's usual goal and more of a publisher/spoofing concern.
- **No client-side crypto, no nonce.** The pixel is a GET with query params; nothing binds it to a specific rendering.
- **Viewability is client-measured.** The geometry probe runs in the page; a patched page can report "50% in view for 1s" without being in view.
- **The verdict is not client-observable.** Unlike CHEQ, the DV tag does not fire the classification verdict back to the page, so an attacker can't read their own score — good for DV, and it limits what a red team can measure.

### Builder verdict — Copy vs. Avoid

- **COPY:** the pre-bid (server-to-server) / post-bid (client verification pixel) split for ad verification. Do the trust-critical decision server-side; use the client only to prove the impression and measure viewability.
- **COPY:** placement/campaign id as the server-known anchor, with client-minted session id as advisory context only.
- **COPY:** a tiny, readable bootstrap — it's safer to be auditable.
- **AVOID:** a replayable GET pixel as "proof" of anything other than "this request happened." Bind impressions to a server-issued nonce (returned in the ad response) so a replayed pixel is detectable.
- **AVOID:** relying on client-measured viewability for billing without server-side corroboration (the IAB/MRC standard relies on it, but a patched page controls it).

### Scope & caveats

**Live, tamper-accepted (pixel returned normal success).** The pre-bid path is entirely out of scope — it was never exercised from the browser because it doesn't involve the browser. The verdict (IVT/brand-suitability score) is not returned to the page, so score manipulation was not measurable. This section covers the post-bid client verification pixel only.

---

## Lunio (`yo.dashly.io` / `cdn.lunio.ai`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/CLICKFRAUD_ROUND2_2026_12_02.md` §Lunio; artifacts `results/lunio-live-sweep.json`, `results/lunio-tamper-A/B.json`.

| | |
| --- | --- |
| **Proof model** | Client collector POST (`tag.js` → `dashly.io`) + server-side click gate via Google Ads |
| **Transport/Crypto** | HTTPS POST; JSON body; no client crypto |
| **Reviewed grade** | N/A |
| **Payload visibility** | 🟢 Live — collector body readable |
| **Decision tested** | 🟢 Tamper accepted (200); verdict not returned |
| **Key differentiator** | Remediation via Google Ads exclusion-feed push, not page blocking |

### Architecture & proof model

Lunio is a click-fraud / invalid-traffic filter for paid search (originally "Dashly"). The landing page loads `tag.js`, which collects a client-side signal packet and POSTs JSON to `yo.dashly.io`. The classification happens server-side; the remediation is to **push IP/device exclusions into the merchant's Google Ads account**, rather than to block the page.

The client collector body contains: page URL, referrer, UA, screen, language, timezone, and a small set of sensor values (touch support, `webdriver` flag, etc.). No HMAC, no server-issued nonce.

### How it was taken apart

`lunio-live-sweep.json` captured the `tag.js` load and the JSON collector POST verbatim. `lunio-tamper-A/B.json` replayed the collector with forged fields (clean UA, plausible geometry, wrong `webdriver`, swapped language) — the endpoint returned 200 and accepted the body. Because Lunio doesn't return a verdict to the page, the effect on the Google Ads exclusion feed was not observable from the browser.

### Signals collected & tells emitted

- URL, referrer
- UA, language, timezone
- screen width/height, device pixel ratio
- touch support
- `navigator.webdriver` and related automation booleans
- a client-side session id
- click-context (from the Google Ads tracking template)

The final identity of a click is the Google Ads `gclid`/click template hop; the JSON telemetry is advisory context around it.

### Strengths, quirks & novelties

- **Remediation as an exclusion feed, not a block.** Pushing exclusions into Google Ads is the *right* remediation for paid-click fraud: you can't block a Google ad click from the landing page, but you can stop paying for that source. This is the central design insight.
- **Honest small payload.** The collector is a compact JSON body, auditable end-to-end.
- **Server-side verdict.** No verdict returned to the page — an attacker can't read their score.

### Weaknesses & failure modes

- **The collector POST is fully forgeable.** Any client can send clean JSON and get 200 — no nonce, no HMAC, no binding to the click template hop.
- **`navigator.webdriver` and the automation booleans are client-asserted.** A patched page flips them; the collector accepts.
- **No server-observed echo.** The client's claimed UA/geometry is not cross-checked against anything the server observes at the collector hop in the captured traffic.
- **The effect is invisible from the browser.** Since remediation is an out-of-band exclusion feed, a red-team tamper can't measure whether it changed the outcome.

### Builder verdict — Copy vs. Avoid

- **COPY:** exclusion-feed remediation for click fraud — the right primitive for paid-search, because you can't block the click, only stop buying it.
- **COPY:** compact JSON collector, no verdict to the page.
- **AVOID:** trusting the collector body as proof. Bind it to the click template hop with a server-issued nonce and an HMAC; otherwise the collector is advisory only, and the real signal has to come from server-observed click data (the `gclid` hop + IP/UA the ad server already saw).
- **AVOID:** relying on `navigator.webdriver` alone as the automation signal.

### Scope & caveats

**Live, tamper-accepted (200).** The exclusion feed and Google Ads integration are out of scope — not observable from the browser. The tamper proves the collector *accepts* forged bodies; it does not prove a change in the exclusion feed or in what Google Ads did.

---

## ClickGUARD (`app.clickguard.com` / `clickguard.com`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/CLICKFRAUD_ROUND2_2026_12_02.md` §ClickGUARD; artifacts `results/clickguard-live-sweep.json`, `results/clickguard-tamper-A/B.json`.

| | |
| --- | --- |
| **Proof model** | Google Ads click-template hop + client `gclid`/session capture; remediation via exclusion lists |
| **Transport/Crypto** | HTTPS; client tag + server-side list push |
| **Reviewed grade** | N/A |
| **Payload visibility** | 🟡 Live — tag and context readable; identity server-side |
| **Decision tested** | 🟡 Session context accepted; verdict not returned |
| **Key differentiator** | Rule-based IP/device/behaviour exclusion lists at the Google Ads boundary |

### Architecture & proof model

ClickGUARD follows the same remediation model as Lunio: a Google Ads click template routes clicks through ClickGUARD, the merchant links their Google Ads account, and ClickGUARD builds **IP / device / behavioural exclusion lists** that are pushed back into the account to stop paying for bad clicks. The client tag captures session context (referrer, landing URL, session id, gclid); the classification is server-side.

### How it was taken apart

`clickguard-live-sweep.json` captured the click-template hop and the landing tag. `clickguard-tamper-A/B.json` replayed the tag with a forged referrer and swapped `gclid` context — accepted (200), with no observable verdict change. As with Lunio, the remediation channel (the exclusion list) is out of the browser's reach.

### Signals collected & tells emitted

- referrer, landing URL
- `gclid` / click template context
- session id
- UA, screen, language
- time-on-page / click-time probes

The trust-weighted identity is the click-template context, not the client tag.

### Strengths, quirks & novelties

- **Rule-based exclusion lists** are transparent and auditable — you can read *why* an IP was excluded, unlike a black-box score.
- **Same "stop buying the click" insight** as Lunio, executed with explicit rules rather than a model.
- **Account-level integration** means remediation is durable, not per-session.

### Weaknesses & failure modes

- **Client tag context is forgeable and accepted.** A forged referrer/session produced 200.
- **Session-level, not per-click cryptographic binding.** The tag doesn't sign its context.
- **Rule transparency cuts both ways** — an attacker who sees the rules can craft clicks that sit just under the threshold (the classic threshold-evasion problem).
- **Verdict not returned to the page** — limits what was measurable.

### Builder verdict — Copy vs. Avoid

- **COPY:** rule-based exclusion lists with human-readable rationale, pushed to the ad platform.
- **COPY:** account-level (not session-level) remediation.
- **AVOID:** pure threshold rules with no rate-of-change / clustering on top — they invite sub-threshold evasion.
- **AVOID:** treating the client tag's referrer/session fields as proof.

### Scope & caveats

**Live, tamper-accepted (tag context accepted).** Exclusion-list push and the Google Ads integration are out of scope; the effect on spend was not measured. This is a rules-based system, so "tamper accepted" on the collector does not imply a change in the exclusion outcome.

---

## ClickPatrol (`track.clickpatrol.com`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/CLICKFRAUD_ROUND2_2026_12_02.md` §ClickPatrol; artifacts `results/clickpatrol-live-sweep.json`, `results/clickpatrol-tamper-A/B.json`.

| | |
| --- | --- |
| **Proof model** | Click-template redirect + client session post; exclusion remediation |
| **Transport/Crypto** | HTTPS GET/POST; no client crypto |
| **Reviewed grade** | N/A |
| **Payload visibility** | 🟢 Live — session post readable |
| **Decision tested** | 🟢 Tamper accepted (200) |
| **Key differentiator** | IP-based exclusion with behavioural context; SMB-oriented |

### Architecture & proof model

ClickPatrol routes paid clicks through a redirect tracker (`track.clickpatrol.com`), captures click context, and posts session telemetry from the landing page. Classification is server-side; remediation is IP exclusion within the ad platform. Same family as Lunio / ClickGUARD.

### How it was taken apart

`clickpatrol-live-sweep.json` captured the redirect and the landing post. `clickpatrol-tamper-A/B.json` replayed the session post with forged fields — 200 accepted. The exclusion outcome was not observable.

### Signals collected & tells emitted

- referrer, landing URL
- click context (tracking template)
- UA, screen, language
- session id, time-on-page
- IP is **server-observed** at the redirect hop (this is the one field the client cannot forge)

### Strengths, quirks & novelties

- **IP is server-observed at the redirect.** Unlike the client post fields, the IP is derived from the TCP connection, so the client cannot lie about it. This is the correct trust weight.
- **Simple, auditable flow.**

### Weaknesses & failure modes

- **Everything but IP in the client post is forgeable.** UA, screen, session id are all client-asserted and accepted.
- **IP alone is coarse** — NAT, CGNAT, and mobile carrier IPs make IP exclusion blunt, and an attacker on a residential proxy rotates freely.
- **Verdict not returned.**

### Builder verdict — Copy vs. Avoid

- **COPY:** take IP from the TCP hop, not from a client post. Trust the connection, not the body.
- **COPY:** simple redirect-based capture for SMB-scale.
- **AVOID:** IP-only exclusion as the sole remediation — it's too coarse and too easy to rotate around.
- **AVOID:** trusting client-posted session fields.

### Scope & caveats

**Live, tamper-accepted (200).** Exclusion outcome out of scope. Server-side IP derivation was inferred from the redirect architecture and the field's absence in the client post; it was not directly verified against a fixed IP.

---

## Adscore (`adscore.com` / `*.adscore.com`)

**Primary source:** `dfp-redteam-clickfraud-2026-12-01/CLICKFRAUD_ROUND2_2026_12_02.md` §Adscore; artifacts `results/adscore-live-sweep.json`, `results/adscore-tamper-A/B.json`.

| | |
| --- | --- |
| **Proof model** | Server-issued **signed token** (HMAC-sealed, server-echoed fields) |
| **Transport/Crypto** | HTTPS POST/JSON; signature verified server-side |
| **Reviewed grade** | N/A (closest to a correct model of the set) |
| **Payload visibility** | 🟢 Live — bootstrap readable; token opaque |
| **Decision tested** | 🔴 Tamper **rejected** (signature check) |
| **Key differentiator** | **The only vendor in this cluster whose tamper was rejected** — because the trust-critical fields are server-sealed |

### Architecture & proof model

Adscore's pattern is the inverse of the others. The **server** issues a signed token to the page; the signature seals the fields (placement, timestamp, fresh nonce) that the server cares about. The client submits its signal packet *alongside* the token, and the server re-verifies the signature and checks freshness on every call. Client-asserted fields ride as advisory context; the sealed fields are the proof.

This is the correct trust model for a browser-side sensor: **the client can't seal anything it can forge, so the server seals it and the client only carries the seal.**

### How it was taken apart

`adscore-live-sweep.json` captured the bootstrap and a token round-trip. `adscore-tamper-A/B.json` attempted to replay with a mutated field inside the sealed region and with an expired/stale token; both were **rejected** (signature/freshness failure), unlike every other vendor in this cluster. This is the key differential result of the whole cluster.

### Signals collected & tells emitted

- signed token (placement, timestamp, nonce — server-sealed)
- client signal packet (UA, screen, language, behaviour) — advisory, rides alongside
- freshness window enforced server-side

### Strengths, quirks & novelties

- **The only reject in the cluster.** A forged sealed field or stale token fails. This is the model every other vendor here should be moving toward.
- **Freshness enforcement** kills replay of a captured token.
- **Correct split:** sealed = proof, unsealed = advisory.

### Weaknesses & failure modes

- **The advisory packet is still forgeable** — a clean UA in the unsealed packet is accepted as context. The seal protects *which placement/when*, not *what the browser claims*.
- **Token lifetime is the only anti-replay window** — a slow attacker can still interleave, though the seal limits what they can change.
- **Key management is everything.** If the sealing key leaks, the model collapses; but that's a correct, tractable threat model, unlike XOR-214.

### Builder verdict — Copy vs. Avoid

- **COPY: everything.** Issue a server-signed token (HMAC over placement + timestamp + fresh nonce), have the client submit its signal packet alongside it, verify the signature and freshness on every call. This is the reference model for this entire category.
- **COPY:** treat the client-asserted packet as advisory context, never as proof.
- **AVOID:** nothing structural — the residual risk (advisory-packet forgery) is inherent to browser-side sensing and is correctly bounded here.

### Scope & caveats

**Live; tamper rejected.** This is the one vendor in the cluster whose server refused the forged call. The exact signature construction was not reverse-engineered beyond confirming the field is sealed and freshness-enforced. Verdict (the classification score) still isn't returned to the page.

---

## Cross-Validation & Corrections

This section reconciles the click-fraud / ad-verification cluster against the corpus and corrects earlier-pass errors.

### Tamper-acceptance matrix (the core differential)

| Vendor | Collector tamper accepted? | Trust-critical field sealed? | Verdict observable? |
| --- | --- | --- | --- |
| Anura | Yes (plaintext) | No | Partial |
| TrafficGuard | Yes (3 rewritten POSTs, 200) | No | No |
| ClickCease | Yes (204 on forged conversion) | No | No |
| Spider AF | Yes (200, fresh `r`) | No | No (`px` only) |
| CHEQ | Yes (forged cookies verbatim) | `e=` token only | Yes (fires to ad platforms) |
| DoubleVerify | Yes (post-bid pixel) | `ctx`/`cmp` server-known | No |
| Lunio | Yes (collector body) | No | No |
| ClickGUARD | Yes (tag context) | No | No |
| ClickPatrol | Yes (session post) | IP only (server-observed) | No |
| **Adscore** | **No — rejected** | **Yes (HMAC + freshness)** | No |

**The headline correction:** earlier passes framed this cluster as "all browser-side sensors are forgeable." That is true for *nine of ten*. **Adscore is the exception and proves the pattern is fixable** — it seals the trust-critical fields and rejects forgery. The correct builder takeaway is not "browser sensing is hopeless" but "browser sensing is only as trustworthy as the server seal you wrap it in."

### Corrections to earlier passes

- **CHEQ is not "fully forgeable."** The client cookies (`_cq_duid`, `_cq_suid`) are forgeable and were forged, but the `e=` snapshot token is server-issued and the *classifier still returned invalid* on the forged-identity run. The correct statement: **identity is client-asserted; behaviour is server-classified; the two are separable.** Earlier passes conflated "cookie forged" with "verdict evaded," which was not demonstrated.
- **Spider AF's "tamper accepted" does not prove tag manipulation.** The `px` block was constant per tracker-phase in the tested run, so the tampered signals had no observed effect on it. Correct statement: **the endpoint accepts forged signals; whether the `px` decision moves on forged signals in other configurations was not shown.**
- **TrafficGuard's `buad` is the strongest UA-CH tell in the corpus** — but it's client-volunteered, so it is not a *proof*, only a very reliable *tell* when the client is honest. It catches unlaundered HeadlessChrome; it does not resist a patched client.
- **DoubleVerify is pre-bid-dominant.** Earlier passes treated it as a page tag like the others. The `ctx`/`cmp` fields are server-known placement anchors and the important decisions happen server-to-server via SSP/DSP; the post-bid pixel is the minor surface.
- **Remediation-channel correction:** Lunio, ClickGUARD, and ClickPatrol are **exclusion-feed / rule-list** systems whose effect is out-of-band at the ad platform. "Tamper accepted" on their collectors does not map to "fraud got through" — the classification is server-side and the fix is account-level. Do not over-read their tamper results.
- **ClickCease `Fp` is a placeholder, not a fingerprint.** It was empty in every live capture. Earlier passes described it as "device fingerprint" — corrected: the click-template `id` is the whole identity; `Fp` carries no weight.

### The reference model (what a rebuild should do)

Distilled from Adscore (the reject) plus the best tells from the others:

1. **Server seals, client carries.** HMAC over placement + timestamp + fresh nonce; verify signature and freshness on every call.
2. **Trust the connection, not the body.** Take IP from the TCP hop (ClickPatrol pattern), not from a client JSON field.
3. **Placement as anchor, telemetry as advisory.** `ctx`/`cmp`-style server-known identity (DoubleVerify) plus client context that can only *inform*, never *prove*.
4. **Ship full high-entropy UA-CH** (`fullVersionList` + `brands`) as a tell (TrafficGuard `buad`) — strong against unlaundered automation, advisory against a patched client.
5. **Named booleans, not scored hairballs** for obvious tells (`bih`, `bipe`, `hl`, `if`, `au`) — auditable, alertable, robust to model drift.
6. **Remediate out-of-band** (Lunio / ClickGUARD / ClickPatrol): push exclusions into the ad platform rather than trying to block the click you've already paid for.
7. **Never leak the verdict to the page** where it can be read and optimized against — with the caveat that CHEQ's client-fired verdict is itself a forgeable surface.
8. **Skip the theatre.** XOR-214 + base64 (CHEQ) is single-steppable; bundling 165 KB of webpack to "hide" a string table buys nothing. A small, readable, server-sealed sensor is strictly better.

### Corpus references

Several click-fraud studies were cross-read for this document. Any earlier mention of a decisioning vendor in this cluster's writeups should be read as the **keyring** entity (`keyring-oak` / `keyring-oicu`); tenant material is `<redacted-tenant-ddjskey>` throughout and is never part of the client-observable proof surface described above. Where earlier passes named an on-prem pattern, it is corrected here to **keyring**'s hosted model — no on-prem node was present in any capture for this cluster.

### Caveats carried forward

- **Verdicts were rarely observable.** Most vendors don't return a score to the page, so "accepted" means "the collector didn't reject the request," not "the score was fooled." Only Adscore's *reject* is a hard, positive result.
- **Out-of-band remediation is invisible to a red team.** Lunio, ClickGUARD, ClickPatrol, and DoubleVerify's pre-bid path cannot be measured from a browser; their tamper results are lower-confidence than the in-page sensors.
- **All artifacts are dated `2026-12-01` / `2026-12-02`** and named in the per-vendor tables; the raw captures are the source of truth, and these verdicts are reproduced from them.
---

## Deep-Pass Re-Validation Addendum (Full-Bundle Static RE)

- **DoubleVerify (`dv-measurements11498.js` / `11166.js`):** Calls **`window.modelContext.getTools()`** (W3C WebMCP in-browser LLM tool registry) and stores the result in **`dvpf_wmhec`**, paired with `__generateAccessibilityTree`, `hasFocus()`, a four-prefix `$wdc_/$cdc_/cdc_/wdc_` sweep (with `Array/Object/Promise/Proxy/Symbol/JSON` allowlist), `isTrusted` click traps, Proxy-hook detection, and a `srcdoc`+`ontouchstart` headless discriminator.
- **CHEQ (`melio-engine-47f20c4e.js`):** Full bot-detection and extension-probing engine: sweeps `K.slice(-300)` with `/^cdc_[a-zA-Z0-9]{22}_(Array|Promise|Symbol)$/` (`doc-cdc`), captures `__webdriver_script_func` source (`doc-wsf`), checks Phantom/Nightmare/Awesomium/Sequentum, runs WebGL-in-Worker + Proxy/`prepareStackTrace` anti-hook, and probes `chrome-extension://` via synchronous XHR.
- **TrafficGuard (`tg.js`):** Decompressed bundle embeds **FingerprintJS OSS** end-to-end (`sourcesToLoad`, `OfflineAudioContext`, unmasked WebGL) plus a `DOMRectList` / `RTCPeerConnectionIceEvent` / `SVGGeometryElement` / `ontransitioncancel` ≥3-of-4 headless heuristic.
- **Cohort scope note:** Artifacts also include a 10th tag (`Oraami`, `oraami-tracker.js` / `collector.oraami.com`).
- **Wave 2 bundle unpack refinements:**
  - **CHEQ (`melio-engine-47f20c4e.js`, 68/68 XOR strings decoded):** Uncovered 14+ AI-agent, Electron, WebMCP, and captcha-solver probes (`codex-browser-sidebar-comments-root`, `document.oai.annotation.*`, `-electron-corner-smoothing`, `webview.getWebContentsId`, `browser-operator-animation`/`-opera-shader`, Nanobrowser `imbddededgmcgfhfpcjmijokokekbkal`, Claude for Chrome `fcoeoabgfenejglbffodgkkbkcdhcgfn`, Google Docs Offline absence `ghbmnnjooekpmoecnnnilnnbdlolhkhi`, Stagehand v1–v3, Manus, Perplexity Comet, Muse `deepestHitAt` 10 s stack trap, Instinct-Fill, Playwright MCP, `ModelContext`/`WebMCPEvent`, and CapMonster `__cmRecaptcha2InterceptorInstalled`) — see [`../guides/DEEP_BUNDLE_TEARDOWNS.md`](../guides/DEEP_BUNDLE_TEARDOWNS.md).
  - **DoubleVerify (`dv-measurements`):** Captures both declarative WebMCP HTML tools (`querySelectorAll("[toolname]")` → `dvpf_wmhec`) and imperative WebMCP tools (`navigator.modelContext.getTools()` → `dvpf_wmtc`) across 28 `dvpf_*` keys.
  - **Oraami (`oraami-tracker.js`, 654 KB):** Generates deterministic SHA-256 UUIDv8-masked identifiers (`oraami.protection.subject.v1`, `oraami.protection.capture.v1`) prefixed `"0aa1"`.
