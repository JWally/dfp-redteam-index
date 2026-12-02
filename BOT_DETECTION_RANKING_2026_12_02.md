# Who has really good **bot detection**? — evidence-based ranking (2026-12-02)

**Question:** among all vendors red-teamed, which ones actually *detect bots*
(server-side, behaviorally), not just hard-to-crack obfuscation?

**Answer, honestly:** "resistance to breaking" ≠ "good bot detection." We can
only grade detection where the vendor showed us a **server-side signal about
us** (a verdict, a block, an anomaly, a score). Where that signal existed, it
was measurable; where it didn't, we have no evidence either way. So this list
is split into: **observed detections** (proven live) vs **architecture that
protects a detection engine we couldn't observe** (likely-good, unproven).

---

## Tier 1 — WE OBSERVED REAL DETECTION (server said "bot", correctly)

### 1. ThreatMetrix (LexisNexis) — the best *observed* detector
- Oracle read of the server-side profile: **headless browser → `lie_count: 3`,
  `anomalies.MAJOR: [UA/appVersion/userAgentData.platform scope mismatch]`**;
  the SAME flow in clean-launch Chrome → **`lie_count: 0`, anomalies: none**,
  different `device_id`.
- **It doesn't look for `webdriver`.** It cross-checks the browser's *own
  story*: `navigator.userAgent` vs `appVersion` vs `userAgentData.platform`
  disagreeing = anomaly. That's a launch-signature check, not a flag check —
  textbook behavioral detection.
- Also detects: timezone offset vs computed, `private_browsing_mode`
  false-positive on headless, proxy split (`true_ip` vs `client_ip`),
  per-IP/per-device history (`device_first_seen`, `ip_address_first_seen`).
- Wire is sealed (ECDSA-signed device id `crypto_browser_id`), replay → 400.
- **What they do:** server-side scoring graph + launch-integrity
  cross-checks + signed identity + IP reputation history. This is the
  reference "server-graph" design.

### 2. Adscore — clever network-layer detection
- `4./6.adsco.re` return the **server-observed IPv4/IPv6 + hash** to the
  client, which re-reports it → proxy/DC spoofing of the *payload* can't fake
  what the server saw. Per-visitor minted probe subdomains
  (`<randid>.n4.adsco.re`) make replay distinguishable. Verdict path key-gated.
- **What they do:** server-issued IP echo + per-visit probe endpoints +
  timing probes (`:2087`). Network-truth anchoring rather than fingerprint
  magic.

### 3. ClickGUARD — anti-bot verdict is server-anchored (with a twist)
- Live: `v1/challenge` returned **`score: 0.86, verdict: "confirmed_bot"`**
  on every request from our estate — across 5 proxy exits (AWS/Finland/Comcast/
  Starlink/T-Mobile), 4 UAs, arbitrary signal bodies, and forged sitekeys.
- Interpretation: the verdict component is **IP/network/server-derived, not
  client-controllable** (either fixed for unvalidated sitekeys or IP-anchored —
  we couldn't distinguish, but the client cannot move it).
- The PoW (`/v1/pow.wasm`, SHA-256 hashcash) is **server-re-verified**
  (forged proof → `action:block`), and the *Oraami* true-scoring collector is
  origin-gated + schema-sealed.
- **What they do:** server-side verdict + HMAC tokens + server-re-verified PoW
  + origin-gated true collector. But they *also* leak a token-mint on the
  widget path (sitekey unvalidated) — the verdict is good, the edge is sloppy.

### 4. Anura — the wall (observed block)
- Instance keyed to our environment → **403 lock**. That's detection working
  as a *gate*: unknown/failed environment = no service. (We never got past it,
  so no deeper read.) Honest: it blocked us, full stop.

---

## Tier 2 — DETECTION ENGINE LIKELY GOOD, BUT WE COULD NOT OBSERVE A VERDICT

These seal the client and keep the decision server-side; we measured the
*sealing*, not the *discrimination*:

| Vendor | Why likely-good (evidence) | Why unproven |
|---|---|---|
| Arkose (FunCaptcha) | Enterprise-grade proof-of-work + browser fingerprint + constant challenge rotation; server issues proofs | never saw a score/verdict |
| Cloudflare Turnstile | n/a resistance but server-verified tokens, challenge state machine | public test keys only |
| hCaptcha | encrypted challenge envelope (unresolved), high resistance | "Unrated" — envelope opaque |
| Fingerprint Pro | server-owned identity (client can't choose device id), 153 signals | no verdict observed |
| Verisoul | 9.5-grade custom cipher, byte-perfect local round trip | no live decision |
| HUMAN/PerimeterX | 189 signals, 75 decoded, tamper detection | no verdict |
| Kasada | server-issued session token | client-side mint not demonstrated |
| Signifyd/Oraami | origin-gated collector, AES-GCM sealed payload, HMAC verdicts | decision unobservable without merchant key |
| Button | server-issued token, verdict server-side (IP/ASN/TLS/Client Hints) | no pass/fail oracle |

---

## Tier 3 — OBVIOUSLY NOT DETECTION (client controls everything)

The bottom of the resistance table also correlates with the worst detection
story — the server *accepts whatever the client asserts*:

- **Sift** — device identity = client-chosen UUID in plaintext image GET.
  Class: "client-asserted identity, silently trusted." **Worst detector.**
- **ClickPatrol / ClickCease / TrafficGuard** — client-minted ids
  (`visitor_id=cp_…`, `Fp:''`), forged in one request, server 200s.
- **DoubleVerify** — `signals?token=` never validated; blocklist data is
  publisher-scoped and client-readable. Detection value of the tag ≈ nil.
- **Kount / NoFraud / ClearSale / iovation** — plaintext beacons decoded
  wholesale; the client payload is the whole story. At best the server has
  *other* signals (session, IP logs); the browser fingerprint is theater.

---

## Automation detection — who catches Selenium/Playwright/headless (evidence-based)

Separate from generic "bot scoring": did the vendor flag *us*, meaning
our automation (headless Chromium / Playwright), and can we tell? Yes — we
were the automation, so every vendor in this project was tested against one.

### Proven automation catchers (we have direct evidence)

| Vendor | Evidence we are automation | Method (what they do) | Honest caveat |
|---|---|---|---|
| **HUMAN / PerimeterX** | **Blocked us outright**: *"Access denied because we believe you are using automation tools…"* | Inputs observed: `UA: …HeadlessChrome`, WebGL renderer = **SwiftShader** via a **GPU float-precision shader probe** (`UNMASKED_RENDERER` reports software GL headless), synthetic `effectiveType`/`rtt:0`, launch-signature + cross-session correlation | The block was real and explicit — the strongest automation-detection proof in the project. It's also the *noisiest* (UA-level tell), so a clean-launch automation may slip further. |
| **ThreatMetrix** | Oracle read-back: headless → `lie_count: 3`, `anomalies.MAJOR: [UA/appVersion/userAgentData.platform scope mismatch]`; **clean-launch real Chrome (same IP) → 0 lies, 0 anomalies** | Cross-checks the browser's *own story* (scope mismatches), measured-vs-computed timezone, private-browsing false positive; launch signature, not a flag | Best-sampled detection: the differential control proves it's the launch signature, not IP. Server-side scoring = not tamperable from our side. |
| **Signifyd (Oak)** | `navigator.webdriver: true`, `anomalies.totalLies: 2`, worker-scope scope mismatches | Collects worker + main-scope webdriver flags, lies/anomalies, renderer, UA scope | **It detects, then we defeated it**: flipped `webdriver→false`, cleared `totalLies→0`, re-sealed (AES-GCM + ECDSA re-signed by the *client* library) → server **200**. Detection is client-computed, so a coherent tampered profile passes. |
| **ClickGUARD** | Collects `webdriver`, headless/automation probe fields, UA-CH mismatch checks in its signal body | Automation flags are part of the 31 KB fingerprint; verdict server-anchored (0.86 confirmed_bot constant from our estate) | We could not observe the automation signal *changing* the verdict — the score didn't move from any UA/proxy/signal set. |
| **Anura** | `403 Instance disabled` on our instance id | Hard domain/IP-instance lock before any profiling | Blocked us, but the mechanism looks like instance binding, not an automation verdict — can't tell which. |
| **Arkose / hCaptcha / Kasada / Turnstile** | (no observed verdict) | challenge/session issuance gated server-side | unobserved; we never got a score or a lie we could attribute to automation. |

### The universal failure mode we exploited

The recurring (and exploitable) gap across the fleet: **clients that compute
automation flags but self-sign the payload** (Signifyd Oak, TMX's asset when
the oracle is absent, ClickCease/TrafficGuard/Spider AF plaintext beacons).
If the tamper-and-reseal accepts (Oak: 200 after `webdriver:false` +
`totalLies:0`), then "automation detection" is only **collection + a server
that trusts the client's truthfulness** — real detection needs server-side
verification of the story (TMX's scope cross-checks + HMAC/ECDSA ids issued
server-side, HUMAN's edge block + renderer/sharder facts the client can't
fake from SwiftShader).

### What "good automation detection" does (distilled from the winners)
1. **Server-side scope cross-checks** (TMX): flag *inconsistent* browser
   stories (UA vs appVersion vs client-hints platform), not single flags.
2. **Hardware facts the client can't fake** (HUMAN): GPU float-precision
   shader results, real network effectiveType — SwiftShader/headless GL is
   visible server-side and unspoofable from JS.
3. **Launch signature, not flags** (TMX clean-launch control): the whole
   environment's coherence, evaluated server-side.
4. **Signed/issued identity + verdict that never reaches the client** — so
   even a detected-automation payload can't be cleaned and re-sealed
   (Oak's lesson: client-reseal must be impossible).

## The reusable pattern — what "good" vendors actually do

From Tier 1 (observed) + Tier 2 (likely):
1. **Server-side verdict, never visible to the client** (TMX profile, Adscore
   gate, ClickGUARD/HMAC, Oraami, Arkose, Fingerprint Pro).
2. **Beat launch/automation signatures, not flag strings** — TMX's cross-check
   of the browser's own story (UA vs appVersion vs client-hints scope) is the
   canonical trick; a single `webdriver` boolean check is 2012-tier.
3. **The identity/token is signed or issued by the server** (ECDSA
   `crypto_browser_id`, HMAC tokens, server-issued CIS3SID/session), so
   client-side tamper/mint fails (replay → 400 everywhere tested).
4. **Network-truth anchoring** (Adscore IP-echo, TMX true/client_ip split,
   IP reputation history) — you can't spoof the server's view of your IP.
5. **Server-re-verified work** (ClickGUARD PoW, Arkose challenge) — the proof
   is re-checked server-side, so skipping work = rejected.
6. **History/reputation** (TMX device_first_seen / ip_first_seen) — "new
   device on a known-fraud IP" beats any single-session score.

Crude rule of thumb from 30+ vendors: **if we could read the payload in
plaintext, the vendor's bot detection is client-driven (weak). If we couldn't
read it AND never saw a verdict, the detection engine is probably real but
unobserved. If we saw a correct verdict on ourselves (TMX headless→3 lies),
that's the gold standard: detection we could measure, and it worked on us.**

## Caveat
Detection quality is largely **unobservable** from the outside when done
right (Fingerprint Pro/HUMAN may detect headless flawlessly — we just can't
see the answer). The claims above are bounded by what the red-team
method could actually observe: verdicts, blocks, lies/anomalies, accepted
forgeries.