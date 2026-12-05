# `guides/PROOF_MODELS_AND_CRYPTO.md`

## Proof Models & Cryptographic Boundaries in Anti-Bot and Device-Intelligence Systems

**Maintainer's note (canonical, supersedes all pre-2026-12-03 vendor writeups).**
This guide is the authoritative summary of the *proof model* — the mechanism by which a client's claimed state becomes a fact the server can act on. Where earlier documents said "opaque," "encrypted," or "bytecode VM," this guide applies the [Cross-Validation Audit] corrections. All mechanisms described are from read-only, authorized, own-stack red-team work; no live tokens, tenant keys, captured visitor identifiers, or merchant secrets are reproduced here. All vendor naming follows the public atlas conventions with tenant keys redacted.

---

## 1. Why Proof Model Is the Only Axis That Truly Separates Security from Theater

Every vendor in the anti-bot, fraud, and device-intelligence space collects roughly the same twelve categories of signal: automation globals, CDP side effects, cross-realm consistency, canvas/WebGL, audio, media/DRM, UA-CH, locale, storage/incognito, behavior, timing, and — newest — AI-agent attribution. The [vendor pattern synthesis] makes clear these signals are **commodities**. What varies — and what actually decides whether a system is a security control or a reverse-engineering puzzle — is the *proof model*: **who mints the artifact the server trusts, and can the server independently verify it?**

An adversary who controls the client can always read the client. They can hook `JSON.stringify`, `TextEncoder.prototype.encode`, `SubtleCrypto.prototype.encrypt`, `sendBeacon`, `fetch`, and `Blob`. They can rebuild any deterministic computation the client performs. They can rerun the vendor's own cipher forward. **The only thing they cannot do is produce a value that requires a secret they do not have.** That is the entire content of the proof model.

This produces a clean, unforgiving taxonomy of failure modes:

| What the client ships | What it actually proves | Security verdict |
|---|---|---|
| A client-invented identity (`__cuid`, `browser_id`, `_cc`, `BNC_FV_KEY`) | "Some client exists and chose this value." | **None.** The value is forgeable end-to-end. |
| A client-computed payload under reversible obfuscation (XOR, static key, in-band key) | "The SDK ran and shipped bytes." | **Obfuscation tax only.** Every byte is readable and rewritable. |
| A client-computed payload under *real* cryptography (RSA-OAEP, AES-GCM, ECDH) | "The SDK sealed this exact plaintext to *this* server." | **Confidentiality, not provenance.** Plaintext was still attacker-controlled pre-seal. |
| A **server-issued** proof (challenge, nonce, ticket, signed SID) that the server **verifies** | "The server observed this client answer a value the server itself minted, and re-derives the answer." | **The real boundary.** Anti-replay holds; forgery requires the server secret. |
| A **server graph** (device history, IP/TLS, velocity) computed from raw inputs server-side | "This session's observable transport matches this device's history." | **The strongest boundary.** The client's claims are one input among many. |

The most common failure in the field is a vendor that invests heavily in **anti-RE cost** (bytecode VMs, string-pool obfuscation, control-flow flattening) while the trust boundary is **client-minted**. Castle (grade 7), TikTok (grade 9), and Cloudflare's challenge all demonstrate the same principle from different angles: **obfuscation prices the reverse engineer, not the attacker.** The reverse engineer reads the code once; the attacker builds a minting harness and reuses it forever. Conversely, Fingerprint Pro (grade 4) with a **9-byte in-band XOR envelope** the size of a hash is *architecturally stronger* than TikTok's 98 KB bytecode VM — because the identity is server-owned and every "smart" decision is made by the server from server-observed inputs.

Two concrete failure modes make the point sharper.

**Decorative proof-of-work.** Kasada's `p.js` is an 86-handler bytecode VM. The devirtualization was a serious RE effort. And on the tested deployment, **`x-kpsdk-ct` was mintable with a single GET**, and the server accepted **garbage `x-kpsdk-cd`**. The PoW inputs and outputs were present, executed, and shipped — but never independently verified. The server issued a fresh `v4.local` `ct` regardless. This is the archetype of *decorative proof*: a computation whose result is discarded. A defender can copy the entire VM and get zero security if the server does not close the loop. The lesson generalizes: **a proof-of-work is only a proof if a fresh server-issued challenge, bound to a server-issued handle, is verified against a freshly computed result, with anti-replay enforced.** ClickGUARD does this correctly (server re-verifies `SHA256("seed:nonce")` against a leading-zero difficulty, gates the collect endpoint on origin, and issues an HMAC token over the result). Kasada, on this deployment, did not.

**Decorative cryptography.** Forter's `/events` blob is AES-256-CTR-encrypted — and the key is **static across builds and visitors**, hardcoded in the sensor as `<redacted-static-key>`, with a fixed 16-byte counter. Any captured blob decrypts to the same plaintext for any visitor. Worse, the plaintext exists as a page-world `Blob(text/plain; charset=UTF-8)` *before* the sensor compresses and encrypts it — so a defender doesn't even need the key; hooking `Blob` suffices. The key survived the Oct-31 → Dec-03 re-minification byte-for-byte, which is the definitive test: a real crypto boundary would rotate key material per session (or at minimum per build). The transport here is confidentiality theater. The actual durable signal in Forter is not the transport — it is the **`T1…T100` native-integrity battery** (which catches hooks and Playwright's `__playwright__binding__` via `Function#toString` on native getters), the **worker-side WebGL/PoW**, and the **10 named AI-agent detectors** (9 live-proven, `perplexity_comet` static-only). Those are integrity *observations*, not a proof model — they still need server-side scoring to matter, but they raise the cost of a coherent fake without pretending to be cryptography.

**The thesis, stated once and used throughout:** the proof model is *where the secret lives*. If the secret lives in the client (a hardcoded key, a client-chosen identity, a self-checking VM), the client can always deploy it. If the secret lives in the server (a challenge, a ticket-signing key, a device graph), the client can only answer questions the server asks and cannot forge answers it hasn't seen.

---

## 2. The Four Proof Models

We organize vendors into four tiers. The tiers are ordered by *cryptographic strength of the boundary*, not by engineering effort. A vendor can be in a low tier with heavy obfuscation, or a high tier with trivial client code.

### Model 1 — Client-Minted Identity & Token

**What the client proves:** nothing the server can independently trust. The client chooses the identity value; the server accepts it as "the" identity.

**Trust-boundary diagram:**

```
┌────────────────────────────────────────────────────────────────┐
│  CLIENT REALM                                        (attacker- │
│                                                       controlled)│
│  ┌─────────────┐     ┌────────────────────┐                     │
│  │ randomUUID  │────▶│ __cuid (device id)  │───── persisted      │
│  └─────────────┘     └────────────────────┘      to localStorage │
│                                                    + long cookie  │
│  ┌─────────────┐     ┌────────────────────┐                     │
│  │ SDK ran     │────▶│ opaque token       │───── POST ───────────▶ SERVER
│  │ (createReq  │     │ (client checksum)  │                       │
│  │  Token)     │     └────────────────────┘                       │
│  └─────────────┘                                                 │
└────────────────────────────────────────────────────────────────┘
                                                ┌───────────────────────┐
                                                │ SERVER                 │
                                                │ accepts token verbatim,│
                                                │ scores *what it can*   │
                                                │ (IP, TLS, behavior).   │
                                                │ The *identity* is not  │
                                                │ verified.              │
                                                └───────────────────────┘
```

**Vendors in this model:**
- **Castle (vanilla SDK).** `createRequestToken()` mints a ~2,192-character token with **zero network calls**. The "signature" is a recursive binary-tree *checksum* (`jS[Rw]` decodes to a tree sum), not a MAC. The device id `__cuid` is client `randomUUID`. The build is the most heavily obfuscated in the atlas — self-referential 58,809-char pool, distributed byte emitters (`tt`, `tv`, `f4`, `tN`, `lb`, `lM`), `tt()`/`tv()` inverse pair (with `54213 · 13069 ≡ 1 mod 2^16` as the core of the inverse). But on x.com the shipped `tv()` is *also in the bundle*, so the runtime token decrypts byte-for-byte to TLV + per-field base64. **The server accepts thirteen prototype-level lies in a valid submitted token.** The proof model is "the SDK ran and produced a structurally valid checksum"; nothing binds the signal values to reality.
- **Sift** — plaintext 1×1 GIF GET; no signature, no HMAC, no per-device check. The collector returns HTTP 200 + a 43-byte GIF for a changed report.
- **ClearSale** — plaintext image GETs (`ci.png → fp2.png → fp1.png`) + MurmurHash x64_128 *per-signal* hashes; the collector returns HTTP 200 for a changed report.
- **Kount** — hidden-iframe collector, client-issued device id via `kasupport`; plaintext device fields and a separately-issued id.
- **ClickPatrol** — client-minted identity, plaintext; below even the Castle bar.
- **Ravelin** — client device id in plaintext behavior events.
- **NoFraud (Wyllo)** — outgoing device JSON with hashes of browser measurements; client-asserted.
- **Keyring OICU (development build)** — technically Model 3 crypto (ECH → AES-GCM → ECDSA) but the dev build ships a **plaintext copy of the fingerprint** in `POST /v1/tracker`, and the server mints a new `device_id` from whatever `browserFingerPrint` the client sends. In the dev deployment, the "sealed" channel and the plaintext channel are the same truth.

The recurring shape across this tier: **the client chooses the long-lived identity and the server links history to it.** An attacker who controls the client trivially mints a "new device."

**Why this tier persists.** Its "security posture" comes from two places that are not the proof model: (a) downstream server-side risk scoring that looks at *transport* — IP reputation, ASN, velocity, account history — on top of the client-asserted identity; and (b) heavy obfuscation that makes the client expensive to *dissect* even though dissecting it does not help mint a valid identity. The problem is that (b) trains defenders to grade the vendor on RE cost, when the trust boundary is (a) — and (a) is entirely server-side and lives where the client SDK has no say.

### Model 2 — Client-Computed Payload + Reversible Obfuscation

**What the client proves:** "The SDK assembled this payload and encoded it with a cipher the server can decode." The cipher is often real (xorshift, AES, gzip+XOR), but **the key material is in-band** — either a prepended random key, a key derivable from public data, or a static key that shipped in the bundle.

**Trust-boundary diagram:**

```
┌────────────────────────────────────────────────────────────────┐
│  CLIENT REALM                                        (attacker- │
│                                                       controlled)│
│  ┌────────────────────────┐   ┌───────────────────┐             │
│  │ Signal collector       │──▶│ plaintext JSON of │              │
│  │ (fake-able)            │   │ 150–300 keys      │              │
│  └────────────────────────┘   └─────────┬─────────┘             │
│                                          │                       │
│                              ┌───────────▼───────────┐           │
│                              │ Reversible obfuscation│           │
│                              │  (XOR + key in-band;  │           │
│                              │   static AES-CTR;     │           │
│                              │   gzip+XOR; ...)      │           │
│                              └───────────┬───────────┘           │
└──────────────────────────────────────────┼───────────────────────┘
                                           ▼ POST
                              ┌───────────────────────────┐
                              │ SERVER                     │
                              │ decodes with knowable key, │
                              │ scores. Can be replayed    │
                              │ by anyone who re-encodes.  │
                              └───────────────────────────┘
```

**Vendors in this model** (with the specific mechanism and the specific opening):

- **DataDome `jspl`.** The v5.11.2 build's wire envelope is an xorshift32 keystream XOR (signed 32-bit, seed from public key + timestamp) over a custom `-_0-9A-Za-z` alphabet, with a decrementing-counter XOR and **a second keystream**. There is **no HMAC**. The plaintext is recovered **at the client field emitter** — the current build ships **294 plaintext keys across 299 emissions, 101 new vs the prior 203 inventory**, including `t_*` touch family, `inp_*`/`pst_*`/`chg_*` counters, `sc_*` scroll and `spv*` screen velocity, and the `dil` / `wwlrv` cross-realm mismatch values. The offline `jspl` decoder (`datadome/jspl-decoder.mjs`) now decrypts the **first-stream buffer to full plaintext JSON at 99.97% printable** using signed-32-bit xorshift with the same-run `seed`/`key`. What remains partially open is the **second keystream + packing counter** in the wire `jspl`; the per-fire IV is not in the public payload. DataDome's transport is best modeled as "reversible obfuscation with a partially-open second-stream packing layer" — the plaintext is fully known; only the wire packing is a partial black box. (The pre-Dec-3 statement "v5.11.2 encoder stayed opaque" is **superseded** and is precisely the kind of stale summary this guide exists to correct.)
- **Verisoul `dd`.** `dd = b64(G[16] ‖ (f[16] ‖ JSON(QZ-renamed(device_data))) XOR L)` where `L[s] = splitmix32(seed)[s % 32] XOR G[s % 16]` and **`G` (16-byte per-run key) is prepended in clear**. The full 195-key payload (up to 208 in later traces) was independently decoded byte-for-byte. The *token preamble* (`session_token`, `build_token`, `stun_token`, `cf_token`, TTLs, `generation`) is a **fresh server-minted per-fetch value** — that is genuinely good anti-replay state and the reason Verisoul is the strongest Model 2 member; the `dd` cipher is obfuscation, the token is real, but the *truthfulness of the payload* under `dd` is not bound by the token.
- **Fingerprint Pro `kl` envelope.** `Tf() → deflate-raw → QK` self-decrypting XOR envelope. 9-byte XOR key `f` **ships inside the ciphertext** as `S + G[i]`, random pad `x`, `payload[i] XOR f[i % 9]`. Every captured envelope is reversible by anyone who parses the header. The plaintext is also read at the `QK` chokepoint *before* sealing, capturing the 9,401-byte, 153-field JSON. **FP's transport is Model 2 — but the *identity* is Model 4 (server-owned visitor ID).** This is the central architectural point of the entire guide: *the envelope and the identity are separate artifacts, and the identity is what matters*. We will return to this in §4.
- **Forter `/events`.** `JSON → gzip → AES-256-CTR` with a **static key `<redacted-static-key>`** and a **static 16-byte counter**. Key verified live via `crypto.subtle.importKey` hook on the real sensor: the runtime key bytes match the static init. The key survived Oct-31 → Dec-03 re-minification. The plaintext exists as a page-world `Blob(text/plain; charset=UTF-8)` **before** the sensor makes `Blob(…charset=gzip)` and `Blob(…charset=gzip+enc)`. **Hook `Blob`; skip crypto entirely.** 19 action records per event: `language, time, browser, plugins, load, cfp, hdls, ipfi, mcon, opd, rndrtl, scr, wgp, jsm, stm, webgl, wrtc, imm, pow`. The PoW (`md5(challenge+counter)` ending in `tz` hex zeros, `tz=3` observed, solution `568`) is a **cost gate** on beacon issuance, unreferenced by the sealed blob — a `pow` field in the payload does not mean the payload is bound to the challenge.
- **SEON.** Custom cipher (`W;ver;salt;cipher`) with **zero network calls to mint**. The full pre-encryption tree is readable at `JSON.stringify`.
- **Riskified.** `b64(encodeURIComponent(JSON)) + static shuffle` shipped over XHR `POST /v2/client_infos` with an image fallback. A static shuffle is a letter-reversal, not a cipher.
- **Accertify (InAuth).** Hidden-iframe `_f` field; **fixed 4-byte XOR + base64**; form POST `/s2`. The fixed 4-byte XOR is the entire encryption scheme.
- **Keyring (Oak) — but read the correction.** On paper Keyring Oak is Model 3 (ECDH P-256 → HKDF-SHA256 → AES-GCM, then ECDSA P-256 over the ciphertext). In *practice* its integrity collapses to Model 2 because **the ECDSA signing key is client-owned** (`tdr_<32-hex-session-anchor>web:ecdsa`, key material in IndexedDB `<keyring-idb>`), and the server verifies only *self-consistency* (same client signed the ciphertext) — not that the plaintext reflects what the browser observed. The AES-GCM seal is real; the signature is not provenance. A rewrite before `encrypt` re-seals and re-signs with a fresh valid signature. The lie-detector (`anomalies.data.MAJOR`, `totalLies`) audits a **fixed prototype list** that does not include `SubtleCrypto`, `fetch`, or `XMLHttpRequest` — so patching the chokepoint leaves `totalLies = 0`. Keyring's crypto is a correct **confidentiality envelope**; the **provenance guarantee** it appears to offer is absent.
- **Sardine.** gzip+XOR wire, unkeyed `sdDt` checksum. Patchright is byte-identical to Chrome on the rendering vector; Camoufox ships 180 pairs (AMD Radeon R9 200, audio 35.75, no `deviceMemory`) — which is actually a *stronger tell* despite the camouflage.

**What "in-band key" actually means mechanically.** In every Model 2 cipher above, the server can decode any client's blob because the client is the decoder and the decoder must ship to every visitor. Whether the key is prepended (`dd`, `kl`), static (`Forter`), or derived from public data (`jspl`'s keystream seed), the security property is identical: **confidentiality against a passive network observer, zero integrity against an active client.** Model 2 vendors that call this "encryption" are technically correct (the bytes are not readable in transit) and functionally misleading (the bytes are always reconstructible by the adversary who controls the client).

**The defensive upgrade path.** Model 2 → Model 3 is real cryptography. Model 2 → Model 4 is server-issued proof. The two upgrades are independent. Fingerprint Pro chose Model 4 without Model 3 (XOR envelope of plaintext + server-owned identity). Keyring chose Model 3 without Model 4 (real crypto envelope + client-owned signature + client-asserted `browserFingerPrint`). The strongest configuration is Model 3 **and** Model 4, which is exactly what Arkose attempts (see below) — though even Arkose binds only the ciphertext, not the plaintext.

### Model 3 — Client-Sealed Real Cryptography / Site-Bound AEAD

**What the client proves:** "The SDK encrypted *this exact plaintext* under a fresh symmetric key, wrapped that key to the server's public key for *this site*, and the server can decrypt it." This is a genuine cryptographic operation. What it **does not** prove: that the plaintext reflects what the browser observed, because the adversary controls the pre-encryption boundary.

**Trust-boundary diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│  CLIENT REALM                                          (attacker- │
│                                                         controlled)│
│                                                                   │
│   Signal collector ──▶ PLAINTEXT JSON  ──▶ SecretCrypto.encrypt  │
│   (fake-able)          (readable at        ┌──────────────────────┐
│                          serialize()       │ key = random()        │
│                          boundary)         │ AES-256-GCM(plaintext)│
│                                            │ RSA-OAEP(key, sitePK) │
│                                            └──────────┬───────────┘
│                                                       ▼ POST      │
└───────────────────────────────────────────────────────────────────┘
                                      ┌──────────────────────────────┐
                                      │ SERVER                       │
                                      │ decrypts with site private   │
                                      │ key. Integrity: server       │
                                      │ KNOWS the plaintext is what  │
                                      │ the client sealed. Does NOT  │
                                      │ know the client's claims are │
                                      │ truthful.                    │
                                      └──────────────────────────────┘
```

**Vendors in this model:**

- **Arkose Labs (FunCaptcha).** The reference case. `api.js` (295 KB, webpack) reconstructs the **per-site RSA public key at runtime** (not a static string). It builds a BDA (browser data aggregation) JSON array, generates a random 256-bit AES key, encrypts the BDA with **AES-256-GCM**, wraps that key with **RSA-OAEP-SHA256** to the site public key, and concatenates as `b64(iv‖tag=28B) ‖ b64(RSA-OAEP=256B) ‖ b64(AES-GCM=7074B)`. The plaintext is readable at `TextEncoder.prototype.encode` (the *serialization* boundary, not the crypto boundary — `subtle.encrypt` shows only the 32-byte AES key). It carries a **custom MurmurHash3-128 integrity layer**: `f = murmur128(fe-values.join(";"), 0)`, `ife_hash = murmur128(fe.join(", "), 38)`, `wh = murmur128(window own-keys joined) ‖ murmur128(prototype-chain keys)`. The `wh` field is a *global-namespace tamper detector* — adding `window.foo123=1`, deleting `window.WebAssembly`, or **installing the capture hook** all change its first half before the envelope is opened. Cross-site binding is real: the exact captured `c` posted from a non-matching origin returns `400 DENIED ACCESS`. And yet: the client plaintext is fully readable and rewritable; a recorder can substitute a forged BDA, re-seal it, and get a valid ciphertext — the server still decrypts to the forged plaintext and scores *that*. Whether the server's decision turns on the encryption or the `wh`/`f`/`ife_hash` integrity layer is the question. On the tested deployment, `f`/`ife_hash` digests of the low-entropy `fe` array survive a forged BDA (they're not recomputed from the higher-entropy `enhanced_fp`), and `wh` is a global-namespace hash that a clean namespace passes. **The RSA-OAEP site binding is real; the plaintext provenance is not.** Arkose's grade-5 rank reflects a real crypto boundary that stops *token-forgery from a foreign origin* but does not stop *a forged token from a matching origin with an attacker-owned plaintext*.
- **Keyring (Oak) — corrected framing.** As above, Model 3 envelope with a Model 2 trust collapse. ECDSA-over-ciphertext with a client-owned key is *signature theater*: the "signature" proves the client has the private key it just generated, and the server verifies against a public key the client also shipped. This is not a proof of provenance; it is a proof of *possession of a fresh key*.
- **Oscilar.** Per-tenant loader with server-issued `tid`/`rids`; hand-rolled **ChaCha20 in WASM**; binary msgpack-like `Oc` + ChaCha20, base64 in a JSON envelope. The plaintext is readable in WASM memory. Reconstruction of the full ciphertext did not match (only the first ciphertext block matched), so a session-specific keystream state was involved. The `tid`/`rids` are server-minted; the payload is not.
- **Stytch DFP.** C++→WASM (`wasm2js`) sensor; one ~1,376-byte opaque base64 blob → 36-char `telemetry_id`; AES-256-CBC with session-specific material. Traced client; several requests decrypted to the same structure. The trust split is strong (the client ships a blob, the server computes the identity), but like all Model 3 the *plaintext content* is under client control pre-seal.

**The critical caveat, stated for the record.** **Sealing without a server-issued challenge or server-verified attestation still allows pre-encryption tampering.** The adversary hooks `TextEncoder.prototype.encode` (Arkose), `SubtleCrypto.prototype.encrypt` (Keyring), or WASM memory (Oscilar), substitutes a forged plaintext, and lets the client's own crypto seal it. The resulting ciphertext is cryptographically valid *for the forged plaintext*. The server's decryption succeeds; the server's scoring runs on the attacker's numbers. This is why "we use AES-GCM" is a statement about *how the bytes reach the server*, not about *whether the bytes are true*. To convert Model 3 into a real proof, the server must add a **server-issued nonce bound into the plaintext** (so the server can distinguish "plaintext for this session" from a replay), **and** the server must *independently verify* a portion of the plaintext against server-observed inputs (transport, TLS, IP, a session token) — which is Model 4 layered on top.

### Model 4 — Server-Issued Proof, Server-Verified Work & Server Graphs

**What the client proves:** that it answered a server-minted challenge or that the server's own observation of the transport matches the device the client claims to be. The secret lives on the server; the client is a shuttle.

**Trust-boundary diagram:**

```
┌────────────────────────────────────────────────────────────────┐
│  CLIENT REALM                                        (attacker- │
│                                                       controlled)│
│  ┌────────────────────┐      ┌───────────────────────┐         │
│  │ 1. GET challenge   │◀─────│ Server mints nonce N, │         │
│  │    (fresh)         │      │ handle H, TTL, secret │         │
│  └─────────┬──────────┘      │ binding to session S.  │         │
│            ▼                 └───────────────┬───────┘         │
│  ┌────────────────────┐                     │                  │
│  │ 2. Compute f(N, C) │   (SHA-256 hashcash, │                  │
│  │    (PoW, HMAC, sig)│    VM bytecode, etc) │                  │
│  └─────────┬──────────┘                     │                  │
│            ▼                                 │                  │
│  ┌────────────────────┐                     │                  │
│  │ 3. POST (N, f(N,C))│─────────────────────────────────────────▶
│  └────────────────────┘                     │                  │
└────────────────────────────────────────────┼────────────────────┘
                                             ▼
                              ┌────────────────────────────────────┐
                              │ SERVER                              │
                              │ 4. Verify H & N fresh; recompute    │
                              │    f(N, C); compare. Enforce TTL &  │
                              │    single use. Then score the request│
                              │    against IP/TLS/device graph.     │
                              └────────────────────────────────────┘
```

**The defining criteria** (all must hold, or the model collapses to decoration):

1. **The challenge is server-minted.** A client cannot invent its own "challenge" (else it's Model 2 in disguise).
2. **The challenge is bound to a server-issued handle** (a session, a cookie, a signed token) with **short TTL and single-use** semantics — else replay is trivial.
3. **The server independently re-derives the answer** or verifies a cryptographic signature the server alone could not have produced accidentally.
4. **The verification result influences the decision.** If it is discarded, the model is decorative.

**Vendors in this model:**

- **Fingerprint Pro (`visitor_id`).** The client's 153 top-level fields are a *sensor*. The server computes `visitor_id` from raw signal vector + signed `_vid_` cookie + IP/TLS context; the verdict (`suspect_score`, `bot`, `tampering`, `vm`, `vpn`, `devtools`, `bot_type`) is server-side. **This is the atlas's reference server-owned-identity implementation.** Live same-bots matrix: `visitor_id` *clusters by engine* (Chrome+Patchright → one ID; three Puppeteer variants → another; Camoufox its own) — confirming the server collapses coherent signals server-side. Coherence model ("absent is a signal" via the `{s, v}` status model: `s=0` ok, `-1` unsupported, `-2` threw, `-3` other, `-4` network, `-10` hard fail, `-102` sentinel; capability gate `_R()` short-circuits to `-1` when ≥3 primitives missing) catches partial spoofs (pptr-stealth's `hardwareConcurrency:4` vs 12; Chrome's `SwiftShader` renderer; Camoufox's `device_memory: null`). The 9-byte XOR envelope is Model 2; the identity is Model 4. **This is the strongest configuration observed: trivially open transport in front of a server-owned boundary.**
- **hCaptcha, reCAPTCHA v2, Cloudflare Turnstile.** Server-issued single-use token (JWT ticket / `cf-turnstile-response`), short TTL, secret-gated `siteverify`. The client is a shuttle: there is essentially no client payload to read or tamper. Cloudflare additionally gates on `isTrusted` keydown/mousemove/touchstart (synthetic `dispatchEvent` ignored) and runs a `watchCat` watchdog (900 ms re-check that fails on hung/crashed widget — removing the widget does not get past it). The 300 s TTL + single-use `cf_clearance`/`__cf_bm` model is the cleanest proof model in the atlas. Public test keys prescribe pass/fail, so we did not obtain a live verdict on those; the architectural shape is textbook Model 4.
- **ThreatMetrix (LexisNexis).** Encrypted GET beacons on device-unique `g.aa.` subdomains; `tmx_guid` cookie; profile computed server-side. **`profile_data` is a server-returned oracle** surfacing `device_id`, EC `crypto_browser_id`, `fuzzy_browser_id`, `lie_count`, MAJOR anomalies, IP proxy split, timezone offset vs computed, `device_first_seen`. The 47 string-table modules and reversible XOR are client-side obfuscation; the *product* is the **server-side device graph and history/velocity**. On own-stack replay, `lie_count 3 → 0` for a clean launch; on live replay the server returned 400.
- **HUMAN / PerimeterX.** The decisive gate is **launch signature + network identity**, not the client payload. Chrome-family automation was **blocked even from a residential exit**; a coherent Firefox profile passed (Camoufox passed vs Chrome-family blocked in the tool matrix). The client is `base91 + XOR 0x32` transport, ~75/189 hashed field names recovered — Model 2 transport. But the boundary is server-side launch/network signature verification. Console-ratio timing (`performance.now` precision and error-string timing) is a real signal that survives a slowed control.
- **ClickGUARD.** **Real, server-re-verified SHA-256 hashcash PoW**: `SHA256("seed:nonce")` with `difficulty >> 1` leading zero bytes, fresh server-issued seed, **HMAC token**, **origin-gated Oraami collect**. On an unvalidated/fake sitekey, the challenge endpoint returns a fixed `score 0.86, verdict confirmed_bot` (a fake-sitekey default, which is a design quirk — it means the widget's *action* on a bad sitekey is to block, not to challenge). This is the **correct PoW model** and the direct contrast to Kasada.
- **Adscore.** **IP-echo hash + key-gated verdict + minted probe subdomains.** The server echoes the client's IP + a server-issued hash from `4/6.adsco.re`; the echo is *anti-spoof input*, not work. **Adscore is NOT a PoW.** The earlier classification in the compendium matrix ("Server-verified PoW | ClickGUARD, Cloudflare (Device Check), Adscore (key gate)") is a taxonomy error; Adscore's value is network-identity binding (server binds the answer to the IP it *saw*, so client-side IP spoofing is useless) plus a key-gated verdict. This is a different and legitimate Model 4 pattern — the server uses its own observation of the transport as the trust anchor.
- **Kasada `ct` — the cautionary tale.** Kasada ships a genuine 86-handler bytecode VM (`p.js`) with a genuine PoW (`x-kpsdk-cd`), which puts it *on paper* in Model 4 (server-issued `ct`). But on the tested deployment: **one HTTP GET mints a fresh cleared `x-kpsdk-ct`**, and the server accepts **garbage/empty/wrong `x-kpsdk-cd`**. The VM computes; the compute is discarded. The `ct` is issued by header, not bound to a verified difficulty or a verified handle. **This violates criterion 4 (verification influences decision) and effectively criterion 3 (server re-derives).** Model 4 requires all four criteria; Kasada on this deployment meets only the first two. The lesson: **a PoW whose server-issued difficulty/handle is never independently verified isa PoW nobody checks — decoration that costs the client compute and buys the server nothing.** This is the single most important failure mode in the entire atlas: the hardest client-side artifact (86 handlers, real VM, real PoW) is *neutered by the server ignoring the result*. Sophistication is not proof.

**Model 4's hidden dependency: the server graph is the oracle.** In every legitimate Model 4 above, the thing the server trusts is not the client's arithmetic — it is the server's *own* view of the request (IP, TLS fingerprint, JA3/JA4, HTTP/2 settings, header ordering, timing, session history, velocity, device graph). The PoW/challenge is a *liveness + rate gate*, not a provenance proof. Adscore binds to the server-observed IP; ThreatMetrix scores against the server's stored device history; Fingerprint clusters on the server side; HUMAN gates on server-side launch signature. **The client is always a shuttle; the oracle is always the server's transport observation.**

---

## 3. Complete Cipher, Obfuscation, Hash & VM Reference Table

This table is the atlas's cross-vendor mechanical reference. It records *what the wire bytes actually are*, independent of the proof model. A vendor can appear with strong crypto and a weak model (Keyring: AES-256-GCM + ECDSA, Model 2 provenance) or weak crypto and a strong model (Fingerprint: 9-byte XOR, Model 4 identity). Read the proof model (§2) for the guarantee and this table for the mechanism.

Legend: **Model** = proof model from §2. **Wire** = on-the-wire encoding. **Cipher** = cryptographic primitive (or none). **Key custody** = where the key lives / who derives it. **Integrity** = hash/checksum/MAC layer. **Obfuscation** = code/string protection. **VM** = bytecode/virtual-machine layer. **Reversibility** = whether the atlas recovered the plaintext offline.

| Vendor | Model | Wire encoding | Cipher / primitive | Key custody | Integrity layer | Obfuscation | VM / bytecode | Reversibility | Notable tell |
|---|---|---|---|---|---|---|---|---|---|
| **Fingerprint Pro** | 4 (identity) + 2 (envelope) | 9-byte XOR envelope → base64/POST JSON; `visitor_id` is server-computed | XOR (single 9-byte-repeating key) | None — obfuscation only, not encryption | Server-side coherence `{s,v}` status model (`-1` unsupported, `-2` threw, `-102` sentinel, `-10` hard) | Minified SDK, `{s,v}` capability gate `_R()` | None | Yes — trivially; plaintext is the 153-field sensor vector | Server-*owned* identity in front of a *trivially open* transport |
| **Arkose Labs** | 3 (+4-ish binding) | `b64(iv‖tag=28B) ‖ b64(RSA-OAEP=256B) ‖ b64(AES-GCM=7074B)`, three concatenated base64 blobs | AES-256-GCM (payload) + RSA-OAEP-SHA256 (key wrap to runtime-reconstructed per-site public key) | AES key random per request (client); RSA site public key reconstructed at runtime from `api.js` | Custom MurmurHash3-128: `f = murmur128(fe.join(";"),0)`, `ife_hash = murmur128(fe.join(", "),38)`, `wh = murmur128(window own-keys) ‖ murmur128(prototype-chain keys)` | 295 KB webpack `api.js`; runtime key reconstruction | None (no VM); WASM-free | Yes at `TextEncoder.prototype.encode` (serialization boundary); `subtle.encrypt` shows only the 32B AES key | `wh` global-namespace tamper detector changes when capture hook is installed; cross-site `c` replay → `400 DENIED ACCESS` |
| **Keyring (Oak)** | 3 envelope / 2 provenance | POST JSON with `tdr_…` fields | AES-256-GCM (payload) + **ECDSA signing over ciphertext** | **Client-owned ECDSA key** (`tdr_<32-hex-session-anchor>web:ecdsa`, IndexedDB `<keyring-idb>`) | ECDSA signature (client verifies against client-shipped public key → signature theater) + `anomalies.data.MAJOR`/`totalLies` lie-detector over a **fixed prototype list** | Minified; IndexedDB key store | None | Yes at `SubtleCrypto.prototype.encrypt`; plaintext at serialize boundary | `totalLies = 0` after patching chokepoints (`SubtleCrypto`, `fetch`, `XMLHttpRequest` not in prototype list) |
| **Oscilar** | 3 | Binary msgpack-like `Oc` → **ChaCha20 in WASM** → base64 in JSON envelope; server-issued `tid`/`rids` | ChaCha20 (hand-rolled, WASM) | Session-specific keystream state (derived from server `tid`/`rids`) | msgpack structure framing; no MAC recovered | Per-tenant loader; WASM | None (WASM, not bytecode VM) | Partial — plaintext readable in WASM memory; full-ciphertext reconstruction mismatched (only first ciphertext block matched → session keystream state) | Per-tenant loader + hand-rolled ChaCha20 |
| **Stytch DFP** | 3 | ~1,376-byte opaque base64 blob → 36-char `telemetry_id` | AES-256-CBC (session-specific material) | Session-specific key material (server + client) | CBC padding only; structure recovered across requests | C++→WASM (`wasm2js`) sensor | None (WASM) | Yes — several requests decrypted to same structure | Traced C++→WASM pipeline; strong client-ships-blob / server-computes split |
| **ThreatMetrix** | 4 (graph) + 2 (transport) | Encrypted GET beacons on device-unique `g.aa.` subdomains; `tmx_guid` cookie | XOR (reversible) | None — reversible XOR obfuscation | `profile_data` server-returned oracle: `device_id`, EC `crypto_browser_id`, `fuzzy_browser_id`, `lie_count`, MAJOR anomalies, proxy split, tz offset, `device_first_seen` | **String-table** (47 modules) + XOR | None | Yes — reversible XOR | `lie_count 3 → 0` on clean own-stack replay; live replay → 400 |
| **HUMAN / PerimeterX** | 4 (launch+network) + 2 (transport) | `base91 + XOR 0x32` | XOR 0x32 (reversible) | None — obfuscation | ~75/189 field names hashed (one-way); console-ratio timing (perf.now precision + error-string timing) | base91 encoding, XOR 0x32, hashed field names | None | Partial — 75/189 field names recovered; payload reversible | **Launch signature + network identity is the gate**, not payload: Chrome-family blocked even from residential exit; coherent Firefox passed |
| **ClickGUARD** | **4 (correct PoW)** | JSON challenge → POST | None (PoW hashcash) | Server-issued fresh seed + HMAC token; origin-gated Oraami collect | **SHA-256 hashcash: `SHA256("seed:nonce")` with `difficulty >> 1` leading zero bytes**; server re-verifies | Minified widget | None | N/A (work is public by design) | Correct model; fake sitekey → fixed `score 0.86, confirmed_bot` (design quirk: bad sitekey blocks rather than challenges) |
| **Adscore** | 4 (IP-echo binding) | Minted probe subdomains `4/6.adsco.re`; IP-echo + server hash | None (no PoW) | Server-issued hash; key-gated verdict | **Server echoes client IP + server hash** (anti-spoof input, not work) | Minified | None | N/A | **NOT a PoW** (compendium matrix taxonomy error) — value is server-bound IP observation + key-gated verdict |
| **Kasada** | 2/4 atrophied | `x-kpsdk-ct` header (GET-minted) + `x-kpsdk-cd` (PoW) | None on payload; PoW is real (SHA-256-based `cd`) | `ct` server-issued by header on plain GET | Genuine PoW `x-kpsdk-cd` — **but server accepts garbage/empty/wrong `cd`** | 86-handler bytecode VM (`p.js`) | **Yes — 86-handler bytecode VM** | Payload readable; VM disassembled | **PoW compute discarded** — violates Model 4 criterion 4 (and effectively 3) |
| **Sardine** | 2 | gzip + XOR | XOR (reversible) | None | Unkeyed `sdDt` checksum | gzip + XOR | None | Yes — reversible | Patchright byte-identical to Chrome on render vector; Camoufox 180 pairs (AMD Radeon R9 200, audio 35.75, no `deviceMemory`) = stronger tell than no camouflage |
| **Forter** | 2 | JSON with static-key cipher | Static-key cipher (in-band) | **Static key** (same for all clients) | None recovered | Minified | None | Yes — static key | In-band key means server decodes any client's blob |
| **Cloudflare Turnstile** | 4 | `cf-turnstile-response` JWT ticket | None client-side (server-issued token) | Server secret (`siteverify`) | Server-issued single-use token, short TTL (300 s); `cf_clearance`/`__cf_bm` | Minified widget | None | N/A (no client payload) | `isTrusted` keydown/mousemove/touchstart gate; `watchCat` 900 ms watchdog (removing widget fails) |
| **hCaptcha** | 4 | Server-issued JWT ticket | None client-side | Server secret | Server-issued single-use token, short TTL | Minified widget | None | N/A | Client is a pure shuttle |
| **reCAPTCHA v2** | 4 | Server-issued token | None client-side | Server secret (`siteverify`) | Server-issued single-use token | Minified + obfuscated | None recovered | N/A | Client is a pure shuttle |
| **dd / `kl`-style prepend-key blobs** | 2 | Cipher prepends its own key (`dd`, `kl`) | In-band key cipher | Key prepended to ciphertext | None | Minified | None | Yes — key is in the blob | Confidentiality against passive observer only |
| **`jspl` keystream** | 2 | Keystream-XOR | Keystream seeded from public data | Derived from **public data** (seed reconstructible) | None | Minified | None | Yes — seed is public | In-band derived key |

**Notes on the table's cryptography column.** "XOR" entries are *not* cryptography; they are obfuscation with a key that ships to every client and is therefore public. They are listed to document the wire, not to credit the vendor. Only Arkose (AES-256-GCM + RSA-OAEP), Keyring (AES-256-GCM + ECDSA), Oscilar (ChaCha20), Stytch (AES-256-CBC), ClickGUARD (SHA-256 PoW), and Kasada (real SHA-256 PoW + 86-handler VM) perform genuine cryptographic or VM work. The gap between "performs real crypto/VM work" and "achieves a real proof model" is the atlas's central finding — see §4.

**Cross-cutting obfuscation observations.** Three obfuscation families recur: (1) **string tables** (ThreatMetrix's 47 modules) — recovered by dumping the table at the deobfuscation boundary; (2) **reversible wire ciphers** (XOR, gzip+XOR, base91+XOR, in-band-key) — recovered by locating the single decode function; (3) **bytecode VMs** (Kasada's 86 handlers) — the only obfuscation that raises the *analysis* cost meaningfully, and it is precisely the one whose output the server discards. **Obfuscation cost and security value are uncorrelated in this corpus**; the most expensive client artifact protects nothing because the server ignores it, and the cheapest transport (Fingerprint's 9-byte XOR) fronts the strongest boundary because the server owns the identity.

---

## 4. The Obfuscation Tax vs. Trust Boundary Lesson

The atlas's central empirical result is a **dissociation**: the amount of client-side cryptographic and obfuscation machinery a vendor ships has **no correlation** with the security it actually buys. The variable that predicts security is instead **where the trust boundary sits** — specifically, whether the *decision* is computed from server-observed inputs or from client-asserted plaintext.

**The Obfuscation Tax.** Every kilobyte of client crypto, every VM handler, every string-table module imposes a *tax*: it increases the analysis cost for the defender (and the reverse-engineer), increases the payload size, increases the client CPU cost, and increases the chance of a coherence failure (a VM that runs slow, a cipher that throws on an exotic engine, a capability gate that reports `-1` where the server expected a value). The *benefit* of the tax is bounded strictly by **whether the server can use the output to make a decision the client cannot forge**. When the server discards the output (Kasada's unverified `cd`), or when the output is a client-signed statement about client-generated data (Keyring's ECDSA over client-created plaintext), the tax is paid and the benefit is zero. **Obfuscation that is not consumed by a server-side verification is pure cost.**

**The three ways the tax is wasted:**

1. **The compute is discarded (Kasada).** An 86-handler VM + real PoW, and one GET mints a cleared `ct` regardless of `cd` correctness. The client pays the full tax; the server collects none of the benefit. This is the *worst* configuration because it actively misleads: the artifact looks like the strongest in the corpus and is functionally the weakest gate.

2. **The signature is theater (Keyring).** AES-GCM is real; ECDSA is real; but the signing key is client-minted and the verifying key is client-shipped, so the "signature" proves only that the client possesses a key it just generated. The server verifies self-consistency, not provenance. The tax (crypto + IndexedDB key management + lie-detector) buys a confidentiality envelope and a self-signed assertion — no integrity against an active client.

3. **The plaintext is pre-encryption-controlled (Arkose, Oscilar, Stytch, all Model 3).** The seal is cryptographically valid, but the adversary hooks the pre-encryption boundary (`TextEncoder.prototype.encode`, WASM memory, `subtle.encrypt` on the key) and substitutes a forged plaintext that the client's own crypto then correctly seals. The ciphertext is valid *for the attacker's plaintext*. The server decrypts a lie. Model 3 buys a real transport-confidentiality boundary and (in Arkose's case) a real cross-site token-forgery boundary — but **not** plaintext provenance.

**The Trust Boundary Lesson.** Security in this corpus is achieved by moving the *decision* server-side, not by hardening the *client*:

- **Fingerprint** ships a 9-byte XOR envelope — the cheapest transport in the atlas — and is the strongest configuration because `visitor_id`, `suspect_score`, `bot`, `tampering` are all computed from server-side clustering of raw signals + IP/TLS. The client is a dumb sensor; the server owns the identity. The XOR is *irrelevant* to the security; the boundary is everything.
- **ClickGUARD** and **Adscore** are strong for the same structural reason: the server re-verifies the PoW (ClickGUARD) or binds the answer to the IP the server itself observed (Adscore). Neither has heavy client obfuscation; both have a consumed, server-anchored verification.
- **HUMAN** gates on server-side launch signature + network identity, not the base91+XOR payload. Chrome-family automation was blocked *even from a residential exit* — the server's launch signature is the oracle; the payload is transport.
- **ThreatMetrix** ships reversible XOR + a string table (minimal tax) and buys a server-side device graph + history + velocity. The `profile_data` oracle is the product; the XOR is the wire.

**The correct construction, stated once.** A system escapes the Obfuscation Tax when *all four* hold:

1. The decision input is **server-observed** (transport, TLS, IP, session, server graph) or **server-minted** (challenge nonce bound to a server handle).
2. The client's work is **verified by the server** (PoW recomputed, token single-use, signature checked against a server-held key), not merely computed and discarded.
3. The verifier is bound to a **short-TTL, single-use handle** so replay is useless.
4. The verification result **actually influences the decision** (Kasada's failure: it does not).

When these hold, the client's obfuscation becomes irrelevant — the server's own oracle does the work. When any one fails, the client's obfuscation is *decorative tax*: expensive, impressive, and worthless. **This is the atlas's operational rule: audit the trust boundary and the server's consumption of the proof, never the client's crypto aesthetics.**

**The two independent upgrade axes, restated for the record.** Model 2 → Model 3 is a *confidentiality* upgrade (real AEAD + key wrap). Model 2 → Model 4 is a *provenance* upgrade (server-issued proof, server graph). They are orthogonal. Keyring took Model 3 without Model 4 (real crypto, no provenance). Fingerprint took Model 4 without Model 3 (server identity, open transport). Arkose took Model 3 + partial Model 4 (real AEAD + cross-site binding, but client-controlled plaintext). **The strongest configuration observed is Model 3 *and* Model 4** — a server-minted, single-use challenge bound into a real AEAD envelope whose plaintext the server independently corroborates against its own transport observation — and no vendor in this corpus fully implements it. That gap is the atlas's open recommendation: seal *and* bound, or don't bother sealing at all.