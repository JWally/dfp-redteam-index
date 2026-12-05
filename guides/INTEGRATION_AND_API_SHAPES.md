# Integration Topologies & API Shapes

> **Scope.** A comparative architectural reference for how the 14 major bot-defense, device-identity, and fraud vendors in this atlas integrate into a customer's request path, and — more importantly — what their *server APIs* expose versus what they *deliberately withhold*. Everything here is grounded in verified public API behavior (Dec 2026). Where we discuss design tradeoffs we say so explicitly; where we state a fact about a vendor's surface we cite the shape, not the (private) implementation.
>
> **Companion reading:** `guides/ATTACK_SURFACE_AND_ADVERSARY_MODEL.md`, `guides/DEVICE_IDENTITY_TAXONOMY.md`. For the *offensive* mapping of these APIs (what an adversary with each API can invert) see the atlas's per-vendor notes — this document stays on the defender-architect side.

---

## 0. The one idea that organizes everything

Every one of these products is, at its core, **a decision function invoked somewhere in a request path**. Two questions completely determine a vendor's architecture and its API shape:

1. **Where does the decision execute?** — at the customer's *edge/inline* (vendor sees the raw request), or *in the customer's backend* after a client artifact is handed off (vendor sees only what the client sent + what the backend forwards).
2. **What does the API return?** — a *verdict* (allow/block/challenge), a *score*, a *categorized signal set*, an *identity graph residual* (exact/fuzzy IDs), or some subset that is deliberately collapsed.

The first question sets the **latency, failure, and bypass** profiles. The second sets the **oracle** the API presents to both the defender and the adversary — and that oracle, not the ML, is often the real product differentiator. A chargeback-guarantee vendor and a device-fingerprinting vendor solve the *same* underlying problem (is this actor who they claim?) and expose **radically opposite** APIs, because their commercial contract differs.

---

## 1. Integration Topologies — The 4 Patterns

### Pattern A — Edge / Inline Proxy (always-on enforcement)

**Members:** Cloudflare Bot Management, Akamai Bot Manager, Kasada, DataDome (edge enforcer), HUMAN Enforcer.

The vendor sits *in* the request path (CDN edge, reverse proxy, or server module). Every request is scored and acted upon **without the customer's application code making a call**. The client runs the vendor's sensor JS; the edge correlates the sensor's out-of-band signal (headers, cookies, sensor POSTs) with the request.

| Vendor | Sensor / client artifact | Server enforcement point | Verdict delivery |
|---|---|---|---|
| Cloudflare BM | Managed JS (no per-site key in BM) | Cloudflare Edge (Workers `request.cf.botManagement`, WAF) | `cf.bot_management.score` (1–99) + `verified_bot` in Worker; WAF rule outcome |
| Akamai BM | ~104 KB same-origin randomized-path sensor `/aC7npY/...` → `sensor_data` POST or `Akamai-BM-Telemetry` header | Akamai Edge; session in `_abck` (`~-1~` unverified / `~0~` validated) + `bm_sz` | Edge Bot Score 0–100 → Response Segment (Cautious/Strict/Aggressive); optional `Akamai-Bot` origin header |
| Kasada | `ips.js` PoW VM → `x-kpsdk-ct` via `/tl`; per-request `x-kpsdk-cd` | Inline reverse-proxy / edge enforcer | Inline `429`/`403`; headers `x-kpsdk-r`, `x-kpsdk-v`, `x-kpsdk-ct` |
| DataDome | JS tag (`ddjskey`, `datadome` cookie, `jspl` POST) | Edge enforcer / server module calling Server-Side Protection API **synchronously** | `X-DataDomeResponse` (200 vs 403/401 to serve verbatim) + downstream `X-DataDome-*` headers |
| HUMAN Enforcer | `_px3` signed short-lived risk cookie `{u,v,t,a,s,x}` | Inline CDN/app Enforcer; S2S `sapi-<appId>.perimeterx.net` on miss/sensitive routes | Enforcer serves block/challenge; S2S returns `{score 0–100, action p/b/j/c, uuid, vid, block_reason, user_action}` |

**Tradeoffs**

- **Latency:** Excellent — the decision rides the edge request. No extra merchant RTT beyond what the CDN already costs. DataDome's synchronous S2S call is the one that *can* add merchant-side latency if the path isn't co-located; in practice the edge enforcer serves the cached/cookie decision and only calls S2S when state is missing/sensitive.
- **Bypass resistance:** **Highest of the four.** The vendor controls the TLS/handshake, sees the full request, and can tie the sensor to a verified session cookie (`_abck`, `bm_sz`, `_px3`, `datadome`, `x-kpsdk-ct`). The client cannot "just not run" the sensor and still get through, because a missing/unverified cookie downgrades the verdict. Kasada makes this literal: the PoW in `x-kpsdk-cd` is *single-use per request*, so replayed/captured requests fail.
- **Failure mode:** **Catastrophic and centrally dangerous.** If the edge misclassifies, it breaks real users *for every protected route at once*, and the customer cannot locally "turn it off" per their own logic — they can only tune a Response Segment or WAF rule. The 0–100 scores are edge-internal; the merchant sees a *coarsened* disposition. Humans block real bots and bots slip past; debugging is "file a support ticket for the risk team."
- **Best for:** volumetric automation, credential-stuffing at the edge, blocking scraping/crawling fleets, compliance-grade inline enforcement. **Worst for:** any workflow that needs the merchant's own policy engine to adjudicate fine-grained cases — the API hands you a disposition, not the reasoning.

### Pattern B — Token-Handoff / Verify API (behind-the-widget)

**Members:** Cloudflare Turnstile, hCaptcha, Arkose Labs (Verify v4), Stytch DFP (`/v1/fingerprint/lookup`).

The client obtains a **single-use, short-lived, vendor-signed token**; the *merchant's backend* calls the vendor to **verify/exchange** it. The vendor is not in the hot path until the merchant asks. The token is the whole trust substrate.

| Vendor | Client artifact | Verify call | Response shape |
|---|---|---|---|
| Turnstile | `cf-turnstile-response` (300s TTL) | POST `challenges.cloudflare.com/turnstile/v0/siteverify` (`secret`, `response`, `remoteip`, `idempotency_key`) | `{success, challenge_ts, hostname, error-codes, action, cdata, metadata:{interactive}}` |
| hCaptcha | `h-captcha-response` | POST `api.hcaptcha.com/siteverify` (`secret`, `response`, `remoteip?`, `sitekey?`) | `{success, challenge_ts, hostname, error-codes}`; **Enterprise-only** `{credit, score 0.0–1.0, score_reason[]}` |
| Arkose | sealed BDA (`AES-256-GCM` + `RSA-OAEP` to per-site key) → session token | Verify API v4 | nested `session_details{solved,session,…}`, `session_risk{risk_band, risk_category, global:{score,telltales[]}, custom:{score,telltales[]}}`, `fingerprint{}`, `ip_intelligence{}` |
| Stytch DFP | `GetTelemetryID()` → `telemetry_id` | POST `/v1/fingerprint/lookup` | `{telemetry_id, fingerprints{visitor_fingerprint, browser_id, browser_fingerprint, hardware_fingerprint, network_fingerprint}, verdict{action ALLOW/CHALLENGE/BLOCK, detected_device_type, is_authentic_device, reasons[], rule_match_type, verdict_reason_overrides}, ip_geolocation}` |

**Tradeoffs**

- **Latency:** One extra **server-to-server round trip**, but it happens *on the merchant's terms* — you choose whether to verify before login, before signup, before a high-value transaction. That is its superpower. Turnstile hCaptcha/Arkose are *one shot at a specific moment*; they are not a continuous session guard.
- **Bypass resistance:** High *for the moment of verification*, **zero between verifications.** The token is single-use and short-lived (Turnstile 300s). But the moment it's verified, that trust is spent. It reduces "can a scripted client mint a valid token?", not "is the session that just started malicious?".
- **Failure mode:** **Fail-closed is trivially expressible and correctly instructed** — Stytch explicitly says treat `404 telemetry_id_not_found` (expired/tampered) as `BLOCK`. Turnstile returns `success:false` with `error-codes`. The failure is *local to the transaction*: a broken verify doesn't poison an entire edge; it just declines that one flow. The failure is visible and auditable in the merchant's own code.
- **Best for:** gating signup/login, sensitive forms, high-value actions where a discrete "prove you're here" is acceptable UX; and any deployment that *cannot* put a vendor in the request path (data-residency, legacy stack, multi-cloud). **Worst for:** continuous session defense — you're re-upping the token per action, and a token is a coarse pass/fail (except Stytch/Arkose's layered schemas).

> **Architectural note (the important one):** Patterns A and B answer different questions. A asks *"should this request pass, right now, at my edge?"* B asks *"is this specific user-present moment legitimate?"* **Most realistic high-assurance stacks layer them** — inline edge bouncer (A) for volume, token-verify (B) at the identity-sensitive chokepoints, and a server-lookup collector (C) whenever the merchant needs structured identity/risk telemetry to drive their own policy.

### Pattern C — Client-Collector + Server-Lookup

**Members:** Fingerprint Pro (v4 Events Server API), Verisoul, ThreatMetrix (LexisNexis DDP), Castle (partly — see Pattern D).

The client runs a **rich collector** (fingerprint/telemetry SDK) that produces a **stable, server-resolvable handle** (`requestId`, `session_id`, `session_token`). The merchant backend **looks up** the full enriched record. The collector is *not* the enforcement point — the merchant's code is.

| Vendor | Client handle | Lookup | Record shape |
|---|---|---|---|
| Fingerprint Pro | JS SDK → `requestId` (+ optionally `visitorId` — *never trust it*) | `GET /v4/events/{requestId}` with secret key, or signed Webhook | `requestId, visitorId, visitorFound, confidence.score, suspectScore 0–100, ip, url, tag, smartSignals{bot{result}, vpn, proxy, incognito, tampering, virtualMachine, developerTools,…}` |
| Verisoul | `session_id` (24h TTL) exchanged via `/collect`,`/refresh` | POST `/session/authenticate` (`session_id`+`account`) | `{decision real/suspicious/fake, account_score, bot, multiple_accounts, agent, session{true_country_code, device{category,type,os,cpu_cores,memory,gpu,browser}, network{ip_address,service_provider,connection_type,asn,subnet}, location}, account}` |
| ThreatMetrix | merchant-generated `session_id` tied to signed SID; async WASM profiling tags | Session Query API (`session_id`+txn context) | `review_status Pass/Challenge/Review/Reject`, `risk_rating`, `reason_code[]`, `exact_id`, `fuzzy_device_id`, `device_first_seen`, proxy/IP/TZ mismatch flags |

**Tradeoffs**

- **Latency:** Async on the client (collector runs in the background); the *lookup* is a normal backend call on the merchant's clock. The hero latency is the client's telemetry POST, which does not block the critical render. This makes Pattern C the least latency-sensitive of the four for the *user* — at the cost of the merchant carrying a lookup RTT at the decision point.
- **Bypass resistance:** **Sensitive to collector integrity** — the collector is your trust boundary. Fingerprint's own docs warn you to *never trust client-returned `visitorId`*. The lookup-by-server-held-`requestId` protects you against client tampering *of the result*, but not against the client lying to the collector. That's why these APIs expose **both** an identity axis (`visitorId`, `exact/fuzzy id`, layered `*_fingerprint` IDs) *and* a verdict — the safe default is to use the server-resolved record, not anything the client says.
- **Failure mode:** **Graceful/local.** Missing `requestId` → you have no record → you decide (typically step-up or review). It does *not* take down your edge. But it does mean a client that suppresses the collector produces an empty lookup — which is exactly why a fail-closed default belongs in *your* code (more below).
- **Best for:** fraud, account-farming, ATO, KYC-adjacent enrichment, multi-account detection — anything where you need *structured attributes* to feed your own rules. **Worst for:** blocking high-volume scraping inline (no edge in the path), and any decision where you'd be tempted to trust the client's copy.

### Pattern D — Embedded-Body / Synchronous Decision API

**Members:** Castle (`/v1/filter`, `/v1/risk`), Forter (`/v2/orders`, `/v2/accounts/*`), SEON (Fraud API v2), Sift (Events API v205).

The client artifact is embedded **inside the merchant's own request body** (not a separate ping). The merchant backend makes a **synchronous decision call** to the vendor at the moment of consequence (login, checkout, account-create), passing business context (user, account, order, amount). The vendor returns the verdict inline to that call.

| Vendor | Client artifact | Decision call | Decision shape |
|---|---|---|---|
| Castle | SDK `createRequestToken()` — local, zero network | POST `/v1/filter` (unauth) / `/v1/risk` (auth, Basic) | `{action allow/challenge/deny, risk_score 0.0–1.0, scores{account_abuse, account_takeover, bot}, policy{id,name,action}, policies[], signals{automated_activity,anomalous_behavior,device_intelligence,ip_intelligence,email_intelligence}, device_token, active_lists[]}` |
| Forter | sensor → encrypted events + `forterToken` cookie | POST `/v2/orders` (sync) | `{status, transaction, action approve/decline/not reviewed, reasonCode, recommendations[], additionalTags}` |
| SEON | `getSession()` → `session` blob | Fraud API v2 (`return_score` etc.) | `{fraud_score, state APPROVE/REVIEW/DECLINE, device_details{}, applied_rules[{id,name,operation,score}]}` |
| Sift | `_session_id`/`_user_id` beacon | Events API v205 (`return_score=true`) | `score_response{scores{payment_abuse, promotion_abuse, account_takeover{score 0–1, reasons[{name,value,details}]}}}` |

**Tradeoffs**

- **Latency:** **On the critical path, synchronously.** This is the most latency-costly pattern: the merchant's checkout/login call now *includes* a vendor round trip. That is tolerable for checkout (you were going to take 200–800ms anyway) and unacceptable for high-QPS read paths. Note Castle is unusual: its client token is *locally minted with zero network*, so the only added cost is the `/v1/filter` call itself.
- **Bypass resistance:** **Strong when the request body is thick and signed, weaker when it's thin.** Castle's `request_token` and Forter's `forterToken` are signed client artifacts, so they resist casual replay. But because the decision rides a *merchant-composed body*, the corpus of truth depends on how much the merchant actually forwards. Forter's guarantee is the point: it accepts the full order context and returns a verdict it *backs financially* — you can't bypass a decision you can't tamper with without losing the guarantee.
- **Failure mode:** **Synchronous = availability-coupled.** If the vendor is down, your checkout is either blocked (fail-closed, revenue hit) or passed (fail-open, fraud hit). This is why the strongest Pattern-D vendors define a *guarantee* or a *fallback policy* contract, not just a response shape.
- **Best for:** payments, checkout fraud, account-origination ATO, anything where the decision is *transactional and financially consequential*, and where the vendor's explanatory ledger (SEON `applied_rules`, Sift `reasons`) must be surfaced to a fraud-ops team. **Worst for:** continuous session guarding (the call is per-event, not per-request) and any context where a synchronous dependency on the vendor in the critical path is unacceptable.

---

## 2. Master API Surface Matrix

Side-by-side, the 14 vendor surfaces. "Action" = verdict/disposition; "Score" = numeric risk or trust value; "IDs" = identity handles exposed; "Reasons" = explainability the *API* returns.

| # | Vendor | Client artifact / handoff | Server endpoint / mechanism | Action / verdict shape | Score shape | Identity IDs exposed | Explainability / reasons exposed | **Deliberately withheld** |
|---|---|---|---|---|---|---|---|---|
| 1 | **Cloudflare Turnstile** | `cf-turnstile-response` (300s) | POST `…/turnstile/v0/siteverify` | boolean `success` | — | none | `error-codes`, `action`, `cdata`, `metadata.interactive` | **Zero client signals, zero reason codes, zero device ID.** Pure minimal oracle. |
| 2 | **Cloudflare Bot Mgmt** | Managed JS | Edge (Workers `cf.botManagement`) | WAF rule outcome | `score` 1–99 (1=bot, 2–29 likely automated, 30–99 likely human, 0 unscored) | — | `verified_bot`, `verifiedBotCategory` | Which tell lowered the score; raw client vectors; device ID. Raw score **not** auto-forwarded as plain origin header (must be explicitly Worker-injected → prevents spoofing). |
| 3 | **Akamai BM** | 104KB sensor → `sensor_data` / `Akamai-BM-Telemetry` | Edge; `_abck`/`bm_sz` | Response Segment | Bot Score 0–100 (0–29 human, 30–69 gray, 70–100 bot) | session markers in `_abck` | optional `Akamai-Bot` origin header | Individual signal attribution & exact weights (opaque at edge); `_abck` carries only coarse state. |
| 4 | **DataDome** | JS tag (`ddjskey`, `datadome`, `jspl`) | Server-Side Protection API (sync) / edge | `X-DataDomeResponse` 200 vs 403/401 | **no raw numeric score** | — | `X-DataDome-isbot` (0/1/NA), `-botname` (googlebot, curl, GPTBot…), `-botfamily` (good/bad) | **No raw float score** — ML abstracted to categorical disposition + bot identity so merchants don't overfit fragile thresholds & attackers can't gradient-descend. |
| 5 | **HUMAN (PerimeterX)** | `_px3` signed cookie `{u,v,t,a,s,x}` | Enforcer inline; S2S `sapi-<appId>.perimeterx.net` | `action` p/b/j/c; client `x-px-blocked:1`+403 | `score` 0–100 | `uuid`, `vid` | `block_reason` (coarse), `user_action` | Internal ML feature contributions; exact client triggers (`block_reason` is coarse). |
| 6 | **Arkose** | sealed BDA → session token | Verify API v4 | `session_details.solved` (generic; true in transparent mode) | `session_risk.global.score`, `.custom.score`, `risk_band` | (`fingerprint` block) | `risk_category`, `telltales[]` (named flags), `ip_intelligence` | Exact internal weights; raw challenge-VM state; telltales never raw DOM/canvas arrays. |
| 7 | **Kasada** | `ips.js` PoW → `x-kpsdk-ct` (`/tl`); `x-kpsdk-cd` per request | Inline enforcer | inline 429/403 | — | `x-kpsdk-ct` | `x-kpsdk-r` (rule/version), `x-kpsdk-v` (SDK version) | **Zero client-visible risk score / breakdown** — silent inline bouncer by design. |
| 8 | **hCaptcha** | `h-captcha-response` | POST `api.hcaptcha.com/siteverify` | `success` boolean | Enterprise-only `score` 0.0–1.0 | — | standard `error-codes`; Enterprise `score_reason[]` (high-level codes) | Standard tier: **pass/fail only.** Never raw client fingerprint fields. Enterprise adds coarse score+reason, not vectors. |
| 9 | **Fingerprint Pro v4** | SDK → `requestId` (**never trust `visitorId`**) | `GET /v4/events/{requestId}` (secret) / signed webhook | per-signal `result: not_detected/good/bad` | `confidence.score`, `suspectScore` 0–100 | `requestId`, `visitorId`, `visitorFound` | `smartSignals{bot,vpn,proxy,incognito,tampering,virtualMachine,developerTools,…}`, `ip`, `url`, `tag` | Raw 145-slot numbered browser vectors (`s1..s221`) & internal visitorId clustering/stitching weights — server-side only. |
| 10 | **Castle** | SDK `createRequestToken()` (local, zero net) | POST `/v1/filter` (unauth) / `/v1/risk` (auth) | `action allow/challenge/deny` | `risk_score` 0.0–1.0, `scores{account_abuse,account_takeover,bot}` | `device_token`, `active_lists[]` | `policy{id,name,action}`, `signals{automated_activity,anomalous_behavior,device_intelligence,ip_intelligence,email_intelligence}` (categorized strings) | Raw TLV values inside `request_token`; internal ML weights. Exposes transparent *named* signals so merchants write dashboard policies. |
| 11 | **Verisoul** | SDK `bundle.js` → `/collect`,`/refresh` → `session_id` (24h) | POST `/session/authenticate` | `decision real/suspicious/fake` | `account_score`, `bot`, `multiple_accounts` 0.0–1.0 | `agent` (named tool/AI) | `session.device{…}`, `.network{…}`, `.location`, `true_country_code`; `account` | Raw 208-field cross-realm diffs (`worker_*`, `bot_iframe_tampering_counts`, `bot_cdp_*`) abstracted into 0–1 scores + clean device/network summaries. |
| 12 | **ThreatMetrix** | async profiling tags/WASM, signed SID + `session_id` | Session Query API | `review_status Pass/Challenge/Review/Reject` | `risk_rating` | `exact_id`, `fuzzy_device_id`, `device_first_seen` | `reason_code[]`, proxy/IP/TZ mismatch flags | Proprietary consortium graph edges & global cross-merchant links (only aggregate velocity/age/reason codes returned — cross-merchant privacy). |
| 13 | **Forter** | sensor → encrypted events + `forterToken` cookie | POST `/v2/orders` (sync) / `/v2/accounts/*` | `action approve/decline/not reviewed` | — (no score) | (`transaction` ref) | `reasonCode`, `recommendations[]`, `additionalTags` | **Almost ALL raw device, AI-agent `opd`, `T1..T100` integrity, graph internals** — because it sells a **financial chargeback guarantee**, a crisp verdict + high-level policy code is the *contract*, not raw signals. |
| 14a | **SEON** | SDK `getSession()` → `session` blob | Fraud API v2 (sync) | `state APPROVE/REVIEW/DECLINE` | `fraud_score` | `device_details{os,type,browser,private,platform,user_agent,js_ip,…}` | **`applied_rules[{id,name,operation,score}]`** — full additive rule-by-rule ledger | (little withheld — rules are merchant-editable, so weights *must* be visible) |
| 14b | **Sift** | `_session_id`/`_user_id` beacon | Events API v205 (`return_score=true`) | `score_response.status` | per-type `scores{payment_abuse, promotion_abuse, account_takeover}` 0–1 | `user_id` | `reasons[{name,value,details}]` | Exact ML model weights (top feature reasons shown, not the model). |

---

## 3. The Disclosure Spectrum: Minimal Oracle vs. Transparent Telemetry

The central design tension. **A bot/fraud API is an oracle** — anyone who can query it learns something about the vendor's model. The vendor must decide *how much* of that model to expose. Too little, and the merchant can't debug or build policy. Too much, and the attacker can binary-search the decision boundary, and the merchant can overfit on threshold trivia that breaks on the next model update.

The spectrum has three stable equilibria, each matched to a commercial model.

### 3.1 Opaque / Minimal-Oracle APIs

**Members:** Cloudflare Turnstile (verdict-only), Cloudflare BM (score but no reasons), Forter (verdict + `reasonCode`), Kasada (silent inline), DataDome (`X-DataDome-*` categorical, no float).

**What they do:** collapse the response. Turnstile returns `success` + `error-codes` and **nothing about why**. DataDome returns `isbot`/`botname`/`botfamily` but explicitly **no raw numeric score** — it *abstracts the ML into a categorical disposition* so merchants don't overfit a float threshold that drifts, and attackers can't gradient-descend toward the boundary. Kasada exposes **nothing** — it's a bouncer.

**Why:** two motives.
- **Anti-adversarial:** a raw float is a gift to an attacker — it's a differentiable signal. Categorical/opaque outputs make the decision boundary non-invertible at query time.
- **Commercial contract fit:** Forter sells a **financial guarantee**. If they handed you `T1..T100` internals and a raw score, the merchant would `if score < X: approve` and *cherry-pick around the guarantee* — defeating the product's economics. The crisp `approve/decline` + `reasonCode` is the *contracted unit*. DataDome's categorical bot identity is the product (block the bad crawler, allow Googlebot).

**Cost:** **merchant debuggability collapses.** When a real user is blocked, the merchant cannot see which feature fired. This drives pattern-A vendors to sell "Risk teams / visibility" as a *separate* product tier — the debuggability is itself monetized.

### 3.2 Structured / Layered Telemetry APIs

**Members:** Fingerprint Pro v4, Stytch DFP, Castle, Verisoul, ThreatMetrix.

**What they do:** expose **separated axes** — multiple orthogonal dimensions, none of which is a single opaque float.
- **Identity layers:** Stytch exposes `visitor_fingerprint`, `browser_id`, `browser_fingerprint`, `hardware_fingerprint`, `network_fingerprint` as *distinct* handles. ThreatMetrix exposes `exact_id` **and** `fuzzy_device_id` (a probabilistic match surviving cookie clears/minor drift) *and* `device_first_seen`. Fingerprint exposes `visitorId` + `confidence.score` + `visitorFound`. These are *different lenses on identity*, not one number.
- **Risk axes:** Castle exposes `scores{account_abuse, account_takeover, bot}` **separately** — the merchant writes policy per abuse type. Verisoul exposes `bot`, `multiple_accounts`, `account_score` and a named `agent`. Sift exposes `payment_abuse`/`promotion_abuse`/`account_takeover` independently.
- **Categorized signals/reasons:** Castle `signals{automated_activity, anomalous_behavior, device_intelligence, ip_intelligence, email_intelligence}` as categorized **string names** the merchant policy engine can reference; Stytch `verdict.reasons[]` enums (`HEADLESS_BROWSER_AUTOMATION`, `VIRTUAL_MACHINE`); Fingerprint `smartSignals.*` per-signal `result`.

**Why:** these vendors have no financial guarantee to protect and a heavy developer/merchant-policy use-case. Their *value* is the ability to say *"feed `account_takeover` vs `bot` into different policies"* and *"the `hardware_fingerprint` matched but the `browser_fingerprint` drifted."* That requires structured, separated axes.

**The subtle genius:** they keep the **raw browser vectors and ML weights server-side anyway.** Fingerprint's **145-slot numbered browser vectors (`s1..s221`) and internal visitorId clustering/stitching weights are NOT in the Server API** — only the playground demo leaked raw vectors in the DOM. Verisoul abstracts **208 raw cross-realm diffs (`worker_*`, `bot_cdp_*`, `bot_iframe_tampering_counts`)** into normalized 0–1 scores and a clean `device`/`network` summary. So the merchant gets *usable layers and named reasons*, not the raw adversary-invertible corpus. You get policy power without collapsing the oracle.

### 3.3 Rule-Ledger APIs

**Members:** SEON (`applied_rules`), Sift (`reasons`).

**What they do:** **maximum explainability for fraud-ops.** SEON returns `applied_rules: [{id, name, operation, score}]` — a *full additive rule-by-rule ledger* of exactly which merchant-editable rules added how much to `fraud_score`. Sift returns per-abuse-type `scores` plus `reasons: [{name, value, details}]` — the top features driving each score.

**Why they can be this transparent:** SEON's rules are **merchant-editable** — the merchant wrote the rules, so the weights *must* be visible to debug them. It's the merchant's own logic, not a black-box ML. Sift shows top feature *reasons* (human-readable) but withholds **exact ML model weights** — it's an ML model under the hood, so the ledger is at the *feature* level, not the *weight* level.

**Cost:** these APIs are the most invertible. But because the model is (SEON) the merchant's own rules, or (Sift) feature-reasons, the inversion risk is the vendor's accepted tradeoff for maximum fraud-ops utility.

**The lesson of the spectrum:** *The right disclosure level is set by the commercial contract, not by capability.* A guarantee vendor must be opaque (Forter). A merchant-policy vendor must be layered (Castle/Stytch/Fingerprint/Verisoul). A rule-engine vendor must be a ledger (SEON). A silent edge bouncer should be silent (Kasada), and a widget should be a two-value oracle (Turnstile). **Match disclosure to what the customer is actually buying and what the attacker gets.**

---

## 4. Concrete API Design Lessons — What to Expose vs. What to Hide

Actionable guidance for anyone designing a modern device-intelligence or bot-defense API. Each lesson is grounded in what the best vendors above actually do (or explicitly warn about).

### L1 — Never trust client-returned verdicts or visitor IDs. Always server-lookup or server-verify.
Two patterns prove the rule. Turnstile/hCaptcha/Arkose/Stytch: the client token is *only* proof of a moment; the **merchant backend** calls verify/lookup with a **secret**. Fingerprint's own docs explicitly warn: **never trust client-returned `visitorId` for auth/fraud.** Castle's `request_token` is *signed* and consumed by the *merchant backend* `/v1/filter`. Design rule: **anything the client hands you is untrusted input; the authoritative layer is always resolved server-side against a secret-authenticated lookup.** If your API allows a client to "just send a verdict," you've built a bypass.

### L2 — Separate four orthogonal concerns in your response:
1. **Verdict (`action`)** — the single decision: `allow` / `challenge` / `deny` / `BLOCK` (Castle `action`, Stytch `verdict.action`, Forter `action`, HUMAN `action p/b/j/c`).
2. **Risk axes** — automation vs tampering vs network vs abuse, as *separate* values (Castle `scores{account_abuse,account_takeover,bot}`; Verisoul `bot`/`multiple_accounts`/`account_score`; Sift per-type scores). Never collapse these into one float — the merchant's policy for "bot" differs fundamentally from "account_takeover."
3. **Identity layers** — exact vs fuzzy vs cookie (ThreatMetrix `exact_id` vs `fuzzy_device_id`; Stytch layered `*_fingerprint` IDs; Fingerprint `visitorId` + `confidence`). A single "device id" string is a trap; expose *which* match type matched.
4. **Corroboration / coverage status** — did you actually have telemetry? (`visitorFound`, `detected_device_type`, `device_first_seen`, `confidence.score`). The merchant must know whether the score is *strongly corroborated* or *thin*. This is the difference between "suspicious" and "I have no idea, review it."

### L3 — Fail-closed on missing/expired tokens.
Stytch is explicit: treat **`404 telemetry_id_not_found`** (expired/tampered) as **`BLOCK`**. Turnstile 300s TTL → `success:false` → step-up. The design lesson: **an absent/expired artifact is the highest-value adversary move** (suppress the collector!), so your default for missing must be *deny/review*, never *allow*. Make it easy for the merchant to do this: give them a distinguishable "not found / expired" status separate from "scored and clean," so they can express `if not_found → CHALLENGE` in their own code.

### L4 — Keep raw client vectors and exact detector thresholds off the client and out of unauthenticated responses. Collapse the oracle.
This is the whole game. Fingerprint **withholds the raw 145-slot browser vectors (`s1..s221`) and clustering/stitching weights from the Server API.** Verisoul **abstracts 208 raw cross-realm diffs into 0–1 scores + clean summaries.** Cloudflare BM's raw `score` is **not auto-forwarded as plain origin headers** — it stays edge-internal unless explicitly Worker-injected. DataDome **deliberately exposes no float score**, only categorical `isbot`/`botname`/`botfamily`,so the merchant cannot overfit a drifting threshold and an attacker cannot gradient-descend toward the boundary. Design consequence: **your unauthenticated surface must never leak the corpus.** A visitor-ID lookup endpoint that returns the raw signal array is an oracle that lets an attacker *locally optimize against your detector* — probe, adjust, re-probe. The correct shape is: authenticated secret-authenticated lookup → **abstracted layers + named categorical reasons + normalized scores**, with the raw vector corpus and any numeric detector threshold retained strictly server-side. Expose *the conclusion and the coarse cause*, never *the exact input features and the exact weights*.

### L5 — Make identity resolution explicit and multi-grained, never a single boolean "match." 
A device identifier is a claim, and claims have confidence. The vendors that do this well expose **which kind of match occurred and how strong the corroboration is**, rather than a naked `isSameDevice: true`. ThreatMetrix separates `exact_id` (deterministic) from `fuzzy_device_id` (probabilistic, survives cookie clears and minor drift) from `device_first_seen` (temporal provenance). Stytch layers `visitor_fingerprint` / `browser_fingerprint` / `hardware_fingerprint` / `network_fingerprint` as distinct handles so a merchant can reason "hardware matched, network drifted." Fingerprint pairs `visitorId` with `confidence.score` and `visitorFound` so a downstream system knows whether the ID is *freshly minted* (thin) or *recurring* (thick). Design rule: **return a set of identity lenses plus a corroboration/coverage status, and let the merchant choose its own match strictness** — a login guard and a payment guard need different tolerance for fuzzy matches. A single opaque device string forces every consumer into one strictness, which will be simultaneously too lax for checkout and too strict for support.

### L6 — Give an explicit coverage/observability status distinct from the risk value.
The most common silent bug in integrating these APIs is treating "low score" and "no data" as the same thing. They are not. A `risk_score` of `0.0` backed by 40 corroborating signals is a different world from a `risk_score` of `0.0` from a session with three fields populated. The best-shaped APIs make "did you actually see anything?" a first-class output — Fingerprint's `visitorFound` + `confidence.score`, ThreatMetrix's `device_first_seen`, Stytch's `detected_device_type`, Castle's fullness of `signals{}`, Verisoul's populated `device`/`network` summaries. Design rule: **always surface a coverage/observability indicator alongside the score**, and make the *thin* case a distinguishable status so merchants can route it to `REVIEW` rather than `ALLOW`. Combine this with L3: the failure ladder is *missing artifact → block/challenge*, *artifact present but thin → review*, *artifact present and thick → score/verdict*. Three rungs, three different merchant actions.

### L7 — Version and date the model so consumers can reason about drift.
A score is only meaningful relative to the model that produced it. When the vendor retrains, thresholds that a merchant hard-coded against the old model silently break — and the merchant blames the vendor. The APIs that mature define this contract: Kasada exposes `x-kpsdk-r` (rule/version) and `x-kpsdk-v` (SDK version) on the wire; Cloudflare Turnstile returns `action` and `cdata` so the caller can bind the token to a specific workflow; Sift and SEON return stable rule/feature **identifiers** (`{id, name}`) so a ledger entry can be tracked across deploys. Design rule: **stamp every response with a model/policy version, and keep reason identifiers stable.** Consumers should be able to say "this score came from policy v42" and diff behavior across versions without re-reading a changelog.

### L8 — Sign and bind the handoff artifact; treat it as single-use proof, not a bearer token.
The token-handoff patterns live or die on whether the artifact is *bound to the specific transaction and cannot be replayed laterally*. Turnstile binds via `action` + `cdata` + a 300s TTL + single-use verification. Castle's `request_token` is signed and consumed server-side, not reusable across sessions. Akamai's `_abck` and HUMAN's `_px3` are *signed* cookies — the merchant reads the signature, the attacker can't forge a verdict into them. Design rule: **the client artifact should be (a) cryptographically signed, (b) short-lived, (c) scoped to a declared action/purpose, and (d) consumed exactly once server-side.** Don't hand the merchant a long-lived bearer string and call it a device ID; that's a replay primitive.

### L9 — Separate the synchronous decision path from the asynchronous enrichment path.
Pattern D vendors that don't distinguish these force a slow enrichment to sit on the checkout's critical path. The better-shaped ones let the merchant choose: a **synchronous, low-latency verdict** on the critical path (Castle `/v1/filter`, Forter `/v2/orders`), with **thicker enrichment available asynchronously** (Fingerprint's signed webhook, ThreatMetrix's Session Query as a post-hoc lookback). Design rule: **offer a fast path that returns a verdict-shaped response and a slower path that returns the full enriched record**, and document the latency contract for each. Merchants will happily take a 60ms categorical verdict at checkout and a 400ms enriched record on a webhook minutes later; they will not accept a 400ms enrichment call inline on every request.

### L10 — Keep cross-tenant/cross-merchant data aggregate-only, and say so.
The consortium model is powerful precisely because it sees across merchants — and dangerous precisely for the same reason. ThreatMetrix returns **aggregate velocity and device-age plus reason codes**, but withholds the raw consortium graph edges and global cross-merchant links. That is the correct boundary: **a merchant learns "this device has been seen at N of your peers in the last hour," not "here is who and what they did."** Design rule: **share derived aggregates (velocity, age, reputation bands) across tenants; never leak another tenant's raw events or identifiers.** And put it in the contract in writing — merchants integrating a consortium API need to know exactly what leaves their boundary and what metadata about *their* traffic the vendor retains.

### L11 — Fail-open vs. fail-closed is a per-call-site policy the integrator sets, not a vendor default.
The vendor should not silently choose. The strongest integrations make the failure semantics explicit on both ends: Stytch says expired → `BLOCK`; Turnstile verify failure → step up; edge bouncers (Kasada/DataDome) deny inline; a synchronous decision API behind a guarantee (Forter) cannot fail-open or the guarantee evaporates. The lesson for an API designer: **document the recommended failure action for each error class, and don't hide the decision inside a default HTTP 200.** A response that returns HTTP 200 with a body saying "vendor unavailable, allow" is a fail-open the merchant never chose. Return an explicit status the integrator can branch on, and let *them* own the fail-open/fail-closed policy in their own code, per call site.

### L12 — Return reasons as a stable, machine-referenceable vocabulary, not free text.
Explainability that arrives as a prose string ("this looks automated") is unusable to a policy engine. The vendors that support merchant-authored policy return **enumerated, stable reason identifiers**: Castle's categorized `signals{automated_activity, …}` string names, Stytch's `reasons[]` enums (`HEADLESS_BROWSER_AUTOMATION`, `VIRTUAL_MACHINE`), Fingerprint's per-signal `detected/good/bad` results, SEON's `applied_rules[{id, name, …}]`. Design rule: **every reason you emit is a stable code with a documented meaning, addressable by ID, that a merchant's rules engine can reference and that won't silently change semantics across releases.** Human-readable text is a *rendering* of the code, not the code itself.

---

## Closing Summary — What to Expose vs. What to Hide

One table to rule the design. The left column is the *contract surface*; the right is the *corpus that must never leave the server*.

| **Expose (the contract surface)** | **Hide (the invertible corpus)** | **Why** |
|---|---|---|
| **Single verdict / action** — `allow` / `challenge` / `deny` / `BLOCK` | The exact decision-boundary threshold and the feature path that crossed it | A differentiable boundary is a gift to an attacker; the verdict is the unit of value |
| **Separated risk axes** — `bot` vs `account_takeover` vs `account_abuse` vs `tampering`, each its own value | How the axes are combined into the final verdict, and the cross-axis model weights | Merchants need per-abuse policy; combining logic is the vendor's model |
| **Identity lenses** — `exact_id`, `fuzzy_device_id`, `visitorId`, layered `*_fingerprint` handles | The clustering/stitching weights and the raw linkage graph that produced a `fuzzy` match | Linking is the moat; exposing the graph invites laundering |
| **Confidence / coverage status** — `visitorFound`, `confidence.score`, `device_first_seen`, `detected_device_type`, thin-vs-thick indicator | The raw feature count and which specific signals were present/absent | Merchant must distinguish "clean" from "blind," not see the raw corpus |
| **Normalized scores** — `0.0–1.0` per axis, or a coarse band (`low/med/high`) | The raw detector output (e.g., numbered browser slots, cross-realm diffs, integrity `T1..T100`) and the normalization transform | Normalized scores are policy-usable; raw vectors are adversary-invertible |
| **Categorical bot/agent identity** — `botname` / `botfamily` / named tool or AI agent | The detection technique and the exact tell that identified it | Merchants route Googlebot vs GPTBot vs curl; the tell is the defense |
| **Stable reason codes** — enumerated, documented, machine-referenceable IDs | Free-text rationales and internal feature contributions | A rules engine needs codes; prose and weights leak the model |
| **Rule ledger (when merchant-authored)** — `applied_rules[{id, name, operation, score}]` | Nothing extra — the rules are the merchant's own | The merchant wrote the logic; the weights *must* be visible to debug it |
| **Model/policy version stamp** — rule/SDK/model version on every response | The model artifact, training data, and retraining schedule | Consumers must reason about drift; the model itself is the product |
| **Aggregate consortium signals** — velocity, device age, reputation band | Cross-tenant raw events, other tenants' identifiers, graph edges | Share the derived aggregate, never another tenant's raw data |
| **Explicit error/coverage classes** — distinguishable `not_found` / `expired` / `thin` / `scored-clean` statuses | A silent HTTP 200 that hides fail-open vs. fail-closed | The integrator must own the failure policy per call site |
| **Signed, short-lived, single-use handoff artifact** — scoped to a declared action/purpose | A long-lived bearer string presented as a "device ID" | Replay resistance is the whole point of the handoff |

**The organizing idea, restated for the closing:** a device-intelligence API is an **oracle**, and every design choice is a choice about *how much of the oracle to collapse*. Match the disclosure level to the commercial contract — a guarantee vendor stays opaque, a merchant-policy vendor returns separated layers, a rule-engine vendor returns a full ledger, a silent edge bouncer returns nothing, a widget returns two values. Expose the **conclusion, the coarse cause, the identity lenses, the confidence, and the version**; hide the **raw vectors, the exact thresholds, the combining weights, and the cross-tenant graph**. Do that, and the merchant gets policy power and debuggability while the attacker gets a moving, non-differentiable target — which is exactly the asymmetry every one of these systems is built to create.