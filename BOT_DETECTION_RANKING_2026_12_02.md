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