# E-Commerce Fraud & Risk — Vendor Dossier

> **Cross-vendor reference:** For how each vendor in this category integrates on the wire and what its Server API exposes vs. withholds, see [`../guides/INTEGRATION_AND_API_SHAPES.md`](../guides/INTEGRATION_AND_API_SHAPES.md) · [`../guides/PROOF_MODELS_AND_CRYPTO.md`](../guides/PROOF_MODELS_AND_CRYPTO.md) · [`../guides/QUIRKS_AND_NOVELTIES.md`](../guides/QUIRKS_AND_NOVELTIES.md).

Scope: device-fingerprint and risk-decision sensors embedded in merchant pages. Companion studies for captcha/proof-of-work vendors (Kasada, Akamai, DataDome, hCaptcha, Turnstile) live in `02-bot-management-and-edge.md`; analytics-only and lead-study cases (Deduce, Ravelin, Socure, iovation, Lunio, CHEQ, Anura, Adscore) are summarized at the tail of this file.

This dossier synthesizes the primary writeups in this category. Metrics, field counts, keys, and response codes are quoted exactly as recorded in source. Where a later pass supersedes an earlier one, the newer number is used and is flagged in the **Cross-Validation & Corrections** section at the bottom.

---

## Category executive summary

| Vendor | Proof model | Transport / crypto | Reviewed grade | Payload visibility | Decision tested |
|---|---|---|---|---|---|
| Forter | Client-assembled, AES-256-CTR + gzip, **static key** in sensor; server-issued PoW challenge as cost gate | Binary blob (`Be` magic is ciphertext, not a header) | 7 | 🟢 Full 19-action plaintext via recovered key | — Local tamper round-trip proven; live acceptance untested |
| Keyring (Oak) | ECDH P-256 → HKDF → AES-GCM; ECDSA over **ciphertext** with a **client-owned** session key | Multipart `POST /fp-web`; per-session ECDSA via `web:ecdsa` | 2 | 🟢 Full cleartext at `SubtleCrypto.encrypt` | — `/fp-web` → 200 for changed report |
| Keyring OICU (development) | Same family as Oak (dev-build); extra plaintext `/v1/tracker` copy | Multipart `/fp-web` + plaintext `/v1/tracker` | — | 🟢 Full cleartext; plaintext mirror in dev | 🟡 Dev server stored flipped `private_browsing_mode`; `lie_count` stayed 0 |
| Oscilar | Per-tenant loader with server-issued `tid`/`rids`; hand-rolled **ChaCha20** in WASM | Binary msgpack-like `Oc` + ChaCha20, base64 in JSON envelope | 7 | 🟡 Read in WASM memory; only first ciphertext block matched reconstruction | — Local receiver; small sandbox differential showed `d` unchanged |
| Accertify (InAuth) | Hidden-iframe `_f` field; **fixed 4-byte XOR** + base64 | Form POST `/s2` | 1 | 🟢 Decoded device fields from two deployments | — `/s2` → 200 for changed report |
| SEON | Custom cipher (`W;ver;salt;cipher`), **zero network calls to mint** | Client-minted session | 4 | 🟡 Full pre-encryption tree at `JSON.stringify`; no outbound submission matched | — SDK run locally; risk API not called |
| Riskified | Client-sent behavioral events; `b64(encodeURIComponent(JSON)) + static shuffle` | XHR POST `/v2/client_infos`, image fallback | 3 | 🟡 Reconstructed event survived local encode/decode | — Local comparison only |
| Sift | Plaintext 1×1 GIF GET; no signature, no HMAC, no per-device check | Query-string-in-image-pixel | N/A | 🟢 Device + browser fields in live pixel | — Collector returned HTTP 200 + 43-byte GIF |
| ClearSale | Plaintext image GETs + MurmurHash x64_128 per-signal hashes | `ci.png → fp2.png → fp1.png` | 2 | 🟢 Outbound sandbox report + independently-matched renderer hash | — Sandbox collector returned HTTP 200 for changed report |
| ThreatMetrix | Encrypted profile messages; one beacon format verified locally | Beacon + profile message | 3 | 🟡 Partial decode of one deployment's profile | 🟡 3 inconsistencies on one launch, 0 on another; merchant verdict unobserved |
| Kount | Hidden-iframe collector; device ID server-issued via `kasupport` | URL-encoded `/md` POSTs | N/A | 🟢 Plaintext device fields + separate device ID | — Service validated ID; merchant scoring unobserved |
| NoFraud (Wyllo) | Outgoing device JSON with hashes of browser measurements | JSON POST | N/A | 🟢 Device JSON | — Collector issued new ID; merchant verdict unobserved |
| Accertify / Kount / ClearSale / NoFraud / Ravelin / Deduce / Socure / iovation | See per-vendor sections below | | | | |

---

## Forter — client-assembled sensor, static AES-256-CTR key

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Client assembles the fingerprint; sensor seals with a static AES-256-CTR key baked into the bundle; server-issued PoW challenge (`num=4096`) as a cost gate on beacon issuance |
| **Transport / crypto** | `telemetry JSON → gzip → AES-256-CTR → wire blob`; 16-byte static counter |
| **Reviewed grade** | 7 |
| **Payload visibility** | 🟢 Full plaintext recoverable from any captured blob |
| **Decision tested** | — Only a local tamper round-trip; live acceptance untested (read-only pass) |
| **Key differentiator** | The strongest client-side *visible surface* in this category but the weakest transport — a static, per-build key that ships to every visitor |

### Architecture & proof model

Observed on **wish.com** (ContextLogic) — the classic fraud-sensor shape: `<acct>.cdn4.forter.com/sn/<acct>/script.js` (593 KB) → config probe → `prop.json` → `POST cdn3.forter.com/events` (the fingerprint via `sendBeacon` Blob) → `wpt.json` (timing, plaintext) → `forterToken` cookie. The device fingerprint rides in the `/events` blob, not in the `forterToken` cookie (which carries a `<site_id>_<ts>__<b64:16B>_-<chk>-v2` envelope with a high-entropy 16-byte payload).

The proof model, from the server's point of view:

1. Issue a **PoW challenge** `{"challenge":"...","num":4096,"v":"2"}` — a client-side computational gate on beacon emission.
2. Accept a beacon whose wire envelope is a gzip+AES-CTR blob.
3. Score the decrypted JSON.

Steps 1 and 2 are client-side. Step 3 (the verdict) is server-side and was not measured.

### How it was taken apart

- Captured the `/events` blob at the `sendBeacon` boundary (only place the body is visible).
- The 2026-10-31 pass read the `Be` prefix as a header — later revealed to be simply the **first ciphertext bytes** (out length == in length).
- The 2026-11-01 pass recovered the **static 32-byte AES-256 key from the sensor's static init** and confirmed it live by hooking `crypto.subtle.importKey` on the real sensor (runtime key bytes match static init exactly).
- Counter (16 bytes) is also static: `aa 3b a7 1f f1 57 dc b6 ea 1b fe 78 8d 1e 70 0b`.

What stayed opaque: nothing material about the payload — the round-trip is proven locally; live scoring acceptance was not tested.

### Signals collected & tells emitted

19 action records per event, in this exact list ordering:

```
language, time, browser, plugins, load, cfp, hdls, ipfi, mcon, opd,
rndrtl, scr, wgp, jsm, stm, webgl, wrtc, imm, pow
```

Envelope fields: `bcn` (beacon id), `si`, `powt`, `userId`, `userAgent`, `url`, `refer`. Signal surface per source: navigator, localStorage, userAgent, webgl (+ `UNMASKED_*`), canvas/toDataURL, screen, hardwareConcurrency, deviceMemory, plugins, mouse/touch/keyboard, performance, `btoa`/`atob` + XOR — "the classic device fingerprint, assembled client-side."

Live matrix: no live-tamper matrix was run (read-only pass).

### Strengths, quirks & novelties

- **PoW cost gate** on beacon issuance (server-issued `pow`/`powt`), which is genuinely unusual in the fraud-sensor space and separates "can I send a beacon at all" from "does the server trust the beacon."
- **Control-flow flattening + string encoding** (switch-flattened, **not** a VM) — cheap obfuscation, same class as SEON/Castle.
- Companion endpoints (`wpt.json`, `prop.json`) are plaintext, giving a clean format map even before key recovery.

### Weaknesses & failure modes

- **Static, per-build AES-256-CTR key** — one captured blob = full plaintext for every visitor to that build.
- **No per-request random IV, no asymmetric wrapping** for the events channel.
- **No MAC or signature over the plaintext**; the round-trip re-encrypts to a structurally identical envelope. The server cannot distinguish a forged beacon from a genuine one by format alone.
- `pow` is a **cost gate, not payload integrity** — nothing binds the sealed blob to the challenge.

### Builder verdict: Copy vs. Avoid

- **Copy:** a lightweight, server-issued PoW challenge as a beacon-emission throttle.
- **Avoid:** shipping a static AES key in the client with no MAC over the plaintext. If you need the client to seal, derive from a per-session ECDH handshake *and* MAC the plaintext with a server-visible commitment (see Keyring — noting that even Keyring's version needs a server-side binding to be sound).

### Scope & caveats

- Round-trip is proven **locally**; whether the server accepts tampered signals for scoring is untested.
- Wish `/api/order` returned 403 in every variant — no server-acceptance conclusion drawn there.

---

## Keyring (Oak) — live deployment, ECDSA over ciphertext with a client-owned key

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | `ECDH P-256 → HKDF-SHA256 → AES-GCM(base64(JSON))`, then `ECDSA P-256` over the **ciphertext** using a **client-owned** session key |
| **Transport / crypto** | Multipart `POST <keyring-collector>/fp-web`; `iv`, `salt`, `publicEncryptionKey` (SPKI DER, 91 B), `cipherTextSignature` (64 B) |
| **Reviewed grade** | 2 |
| **Payload visibility** | 🟢 Full cleartext JSON (~3,800 B) captured at `SubtleCrypto.prototype.encrypt` |
| **Decision tested** | — `/fp-web` returned HTTP 200 for changed reports; the *verdict* is server-side and untested |
| **Key differentiator** | A well-typed crypto envelope whose integrity guarantee collapses because the signing key and the asserted identity are both client-chosen |

### Architecture & proof model

Live merchant chain observed: `<keyring-cdn>/<platform>/script-tag.js → <keyring-cdn>/o/lite.js → <keyring-collector>/fp-web`, plus `<keyring-img-cdn>/*` sub-sensor beacons and a ThreatMetrix resolver (`*.online-metrix.net`).

Wire format (identical between live Oak and the OICU dev build):

```
payload  = formatFingerPrintToClientData(fingerprint)      # JSON (~3.8 KB)
b64      = base64(JSON)
sealed   = ECDH(P-256) -> HKDF-SHA256 -> AES-GCM( b64 )
sig      = ECDSA(P-256, clientPrivateKey, sealed.ciphertext)

POST https://<keyring-collector>/fp-web   (multipart, HTTP 200)
  ciphertext           Blob(3816)
  iv                   Blob(12)
  salt                 Blob(16)
  publicEncryptionKey  Blob(91)   # SPKI DER of a fresh client ECDH key
  cipherTextSignature  Blob(64)   # ECDSA sig over ciphertext
```

The crypto-key continuity binding uses `tdr_<32-hex-session-anchor>web:ecdsa` — i.e. the ECDSA keypair is **associated to the session** and its public key is set in the plaintext payload itself. The server verifies self-consistency (same client signed the ciphertext), **not** that the plaintext reflects what the browser observed.

### How it was taken apart

- Hooked `SubtleCrypto.prototype.encrypt` in the page realm to read and rewrite the **cleartext** before Oak sealed it, then let the library re-seal and re-sign.
- Same hook worked unmodified against live Oak that had worked against the dev build.
- The sensor's **own lie-detector** was visible in the raw capture (`anomalies.data.MAJOR: ["navigator.userAgent scope mismatch", "navigator.appVersion scope mismatch"]`, `anomalies.totalLies: 2`), but it audits a **fixed prototype list** that does **not** include `SubtleCrypto`, `fetch`, or `XMLHttpRequest` — the chokepoint hooked is outside its watchlist.
- What stayed opaque: the server's verdict. Live site scoring was not probed beyond `/fp-web` → 200.

### Signals collected & tells emitted

17 top-level sections in the ~3,800-byte cleartext (Vuori capture):

```
sessionId, browserFingerPrint, browserCryptoFingerPrint.publicKey,
hashes{ intl, gpu, offlineAudioContext, canvas2d, clientRects, css,
        cssMedia, screen, svg, timezone, windowFeatures, workletAudioData },
webrtc.ipAddresses, navigator{userAgentData, language, userAgent, webdriver,
        platform, appVersion, hardwareConcurrency, deviceMemory, webGL},
performanceData, workers{ main, web, shared }.navigator{...},
incognito.isPrivate, timezone, cssMediaComputed, screen, cookieMonster,
anomalies{ data, totalLies }, navigation{ href, origin, referrer }
```

Deltas vs. the OICU dev build: `hashes` gains `cssMedia`/`svg`/`workletAudioData`; `hashes.cookieMonster`/`screen`/`webrtc` are present with `use:false`; top-level `alt_domain`, `__mini_print__`, `__sandboxed__` and `navigation` were added.

Live same-bots matrix (Vuori, 2026-12-01):

| Field | Before | After | `/fp-web` |
|---|---|---|---|
| `workers.main.navigator.webdriver` | `true` | `false` | 200 |
| `workers.web/shared.navigator.webdriver` | `true` | `false` | 200 |
| `navigator / worker hardwareConcurrency` | `12` | `16` | 200 |
| `anomalies.totalLies` | `2` | `0` | 200 |
| `anomalies.data` | `{MAJOR:[…]}` | `{}` | 200 |
| `incognito.isPrivate` | `false` | `false` (kept) | 200 |

Identity-mint matrix (Vuori, 2026-12-01): `browserFingerPrint` clean = `mHB3zWs/iCt9/XaL0rTBIiJerMA=`; minted = `55sNyCyC34fffiZV3nRFNA==`; `/fp-web` → 200 in both cases.

Deployment scoping (public crawls, 2026-12-01): ~3,700+ live domains; Shopify tag (`script-tag.js?shop=<store>`) most common; sites scored included `vuoriclothing.com`, `aloyoga.com`, `kuiu.com`, `kuwallatee.com`; `abercrombie.com` and `lowes.com` were edge-gated; `kiwi.com` ran Forter, not Oak.

### Strengths, quirks & novelties

- Genuinely well-structured crypto envelope: ECDH/P-256 → HKDF → AES-GCM + ECDSA, with per-page-load `iv`/`salt` and a fresh client ECDH key pair.
- The **lie-detector is real** and does fire on headless runs (`navigator.userAgent` / `navigator.appVersion` scope mismatches observed).
- Ships rich hashed signals (including template-content hashing under `hashes.svg` and `workletAudioData`), plus `webrtc.ipAddresses` and Worker-realm views.
- Companion `<keyring-img-cdn>` sub-sensor beacons and ThreatMetrix resolver beacons widen the observable surface beyond `/fp-web`.

### Weaknesses & failure modes

1. **ECDSA over ciphertext with a client-owned key.** The signing key is client-generated; a rewrite before `encrypt` gets a valid signature for free. Self-consistency is not provenance.
2. **Fixed prototype list on the lie-detector.** `SubtleCrypto`, `fetch`, `XMLHttpRequest`, `TextEncoder`, `JSON.stringify` are all outside its revision set — patching the chokepoint leaves `totalLies = 0`.
3. **`browserFingerPrint` is a client assertion.** The server does not recompute it from the `hashes` (or from anything), so a new fingerprint is accepted as a new device identity.
4. **No server-issued commitment over the plaintext.** AES-GCM auth covers `base64(JSON)` derived from a client-driven ECDH handshake, so the plaintext can be rewritten before the seal with no downstream break.

### Builder verdict: Copy vs. Avoid

- **Copy:** the well-typed envelope, per-page `iv`/`salt`, and the lie-detector concept. Also copy `webrtc.ipAddresses` and worker-realm views — they were signal-relevant to a defensive profile even though they weren't the failure point.
- **Avoid:** signing ciphertext with a client-chosen key while also accepting the client's `browserFingerPrint` as a device ID. If you want identity you must (a) derive it server-side from server-observed inputs, or (b) bind it to a server-side account/session object that outlives the client realm.

### Scope & caveats

- `/fp-web → 200` is the collector accepting the request; the fraud **verdict** was not assessed. Session intelligence is returned via a restricted API not visible to the client, so the empirical check stops at ingestion.
- Deployment scan was Shopify-centric on public crawls; the exact percentage of the ~3,700+ domains running the same `o/lite.js` build was not verified independently.

---

## Keyring OICU (development) — the dev build with a plaintext mirror

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Same family as Oak (ECDH P-256 → HKDF-SHA256 → AES-GCM → ECDSA over ciphertext), **plus** a plaintext `/v1/tracker` copy in the `dev-jw` build |
| **Transport / crypto** | Multipart `/fp-web` + plaintext `POST /v1/tracker` |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟢 Full cleartext + plaintext mirror in dev |
| **Decision tested** | 🟡 The dev server stored a flipped `private_browsing_mode` and minted a new `device_id`; `lie_count` remained 0 |
| **Key differentiator** | A second, unencrypted channel in the dev build makes the plaintext payload trivially malleable with a `fetch` hook |

### Architecture & proof model

Target: `https://<oicu-dev-host>/o/lite.js` + `script-tag.js` (`dev-jw` build). Same wire format as Oak:

```
payload  = formatFingerPrintToClientData(fingerprint)
b64      = base64(JSON.stringify(payload))
sealed   = ECDH(P-256) -> HKDF-SHA256 -> AES-GCM( b64 )
sig      = ECDSA(P-256, clientPrivateKey, sealed.ciphertext)
POST /fp-web   (multipart)
  header: data-order-session-id: payload.sessionId
```

Dev-only plaintext copy:

```
POST https://<oicu-plaintext-mirror>/v1/tracker
  body: JSON.stringify(fingerprint)      # no encryption, no signature
```

The encryption is sealed to a **static `SERVER_PUBLIC_KEY`** baked into the bundle. The ECDSA signature is made with the client's own persistent `getCryptoId()` key, stored in IndexedDB `<keyring-idb>`, and the server verifies the signature against `browserCryptoFingerPrint.publicKey` that the client put in the payload.

### How it was taken apart

- `SubtleCrypto.prototype.encrypt` hook in every realm via Playwright init script; captured the *full* cleartext.
- Confirmed by the raw tracker copy which mirrors the same object as JSON.
- `anomalies` — none raised during the hook. The library's lie-detector prototype list (`Function`, `CanvasRenderingContext2D`, `Navigator`, `Permissions`, `Worker`, …) does not include `SubtleCrypto` or `fetch`.
- What stayed opaque: the merchant's risk verdict and any server-side reconciliation between `browserFingerPrint` and `hashes`.

### Signals collected & tells emitted

Captured top-level keys:

```
sessionId, browserFingerPrint, browserCryptoFingerPrint.publicKey,
hashes{intl,gpu,offlineAudioContext,canvas2d,clientRects,css,cssMedia,
       screen,svg,timezone,webrtc,windowFeatures,workletAudioData,navigator},
webrtc.ipAddresses, navigator{userAgent,platform,webdriver,...},
performanceData, workers{main,web,shared}.navigator{...webdriver...},
incognito.isPrivate, timezone, cssMediaComputed, screen,
cookieMonster, anomalies{data,totalLies}
```

Live same-bots matrix (same dev build, same browser profile):

**Incognito tamper** — `webdriver→false`, `incognito.isPrivate→false`, `anomalies→{totalLies:0}`:

| Session | `device_id` | `fuzzy_browser_id` | `private_browsing_mode` | `lie_count` |
|---|---|---|---|---|
| clean `mitm-sniff-…` | `a345c10a-…` | `NfpTZ9Cx4zzg789MjBB+jNpvDw8=` | `PRIVATE_BROWSING_MODE_ENABLED` | 0 |
| tampered `mitm-tamper-…` | `a345c10a-…` | `NfpTZ9Cx4zzg789MjBB+jNpvDw8=` | **`PRIVATE_BROWSING_MODE_DISABLED`** | 0 |

`/fp-web` → 200. `private_browsing_mode` changed on the same `device_id`; nothing rejected the rewrite.

**Identity rotation** — `browserFingerPrint` and every `hashes[k].hash` randomized:

| Session | `device_id` | `fuzzy_browser_id` | `private_browsing_mode` |
|---|---|---|---|
| clean | `a345c10a-…` | `NfpTZ9Cx4zzg789MjBB+jNpvDw8=` | `ENABLED` |
| identity-tampered | **`2ef17150-acdf-481b-9851-218b4aea868e`** | **`IXdW0k7t65KV5aiuOyAasQ==`** | `DISABLED` |
| raw tracker | — | **`FR5Yqzl9Z1GFtgO8yEaJCQ==`** | — |

Server took the client's new `browserFingerPrint` as the `fuzzy_browser_id` and minted a new `device_id` — no server-side recomputation from `hashes`.

### Strengths, quirks & novelties

- Same sound envelope shape as Oak.
- The persistent ECDSA key in IndexedDB `<keyring-idb>` is a reasonable client-side continuity anchor.

### Weaknesses & failure modes

1. **Signing over ciphertext with a client-owned key** — a rewrite before `encrypt` gets a valid signature for free.
2. **Client-computed identity fields are trusted server-side.** `browserFingerPrint → fuzzy_browser_id → new device_id` with no recomputation from `hashes`.
3. **Fixed lie-detector prototype list** — `SubtleCrypto`, `fetch`, `XMLHttpRequest`, `TextEncoder`, `JSON.stringify` are all absent.
4. **Client-reported `private_browsing_mode` / `lie_count`.** Flipping `incognito.isPrivate` changes the stored value; nothing cross-checks.
5. **Plaintext `/v1/tracker` mirror in dev** — a second, malleable channel.

### Builder verdict: Copy vs. Avoid

- **Copy:** the idea of a persistent client ECDSA key; nothing else about the shape is a security win.
- **Avoid:** shipping a server-verifiable signature over ciphertext rather than over a server-issued plaintext nonce; making client-computed hashes an identity authority; not exposing `fetch`/crypto chokepoints in the anomaly watchlist.

### Scope & caveats

- Dev domain only; not exercised against a live merchant.
- The `anomalies.totalLies = 0` result is on a **dev** build; the live Oak build does flag scope mismatches on headless runs.

---

## Oscilar — server-issued nonces wrapped around a broken WASM cipher

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Per-tenant loader issues fresh `tid`/`rids` per page load; SDK encrypts a 43–48-module binary fingerprint with a **hand-rolled ChaCha20** in WASM |
| **Transport / crypto** | `btoa( WASM_encrypt( msgpack_like(A), B ) )` in a JSON `{beaconID, data}` envelope; ChaCha20 not standard beyond block 0 |
| **Reviewed grade** | 7 |
| **Payload visibility** | 🟡 Read in WASM memory; only the first ciphertext block matched the reconstruction |
| **Decision tested** | — Local receiver; small sandbox differential returned 200 / 5 beaconIDs / the same `d` |
| **Key differentiator** | Best *anti-replay* design in the category (server-issued per-page nonces) paired with the weakest cipher (a fixed key recoverable from a single beacon) |

### Architecture & proof model

Two-stage loader:

- `GET zqp.oscilar.com/<tenant>/loader.js` (prod) / `zqp-sand.oscilar.com/<tenant>/loader.js` (sandbox).
- Loader is **dynamic** (`cache-control: no-cache, no-store, must-revalidate`); three fetches produced three different `tid`s, three `rids` sets, and different `c` config hashes, with `bid`/`did`/`v` constant. That is a server-issued per-page-load nonce.
- Observed tenants: prod `8ec9te11` (v8.1.3, 570 KB bundle, 266,886-byte WASM), sandbox `hwtsyp5h` (v8.2.2, 671 KB bundle, 324,982-byte WASM).

The SDK is a thin obfuscated JS shell over an AssemblyScript/WASM engine. No `crypto.subtle`, no `TextEncoder`/`TextDecoder` calls. Encoder:

```
const Q = new Oc();                     // binary encoder (msgpack-like)
let g = await iQ("_AEZNb");             // WASM encrypt export
return btoa(g(Q.encode(A), B));         // B = per-beacon 8-byte value
envelope = { beaconID: B, data: A }
```

Hidden-iframe pristine-realm anti-tamper is enabled in sandbox (`nr:true`) but not in prod (`nr:false`); the iframe runs `sandbox="allow-same-origin allow-scripts"` with a nested `javascript:` iframe.

### How it was taken apart

- Exposed the SDK's string decoders and substituted 1,161 calls to reveal the transport/glue.
- Hooked `WebAssembly.instantiate` to capture the module and its **exported memory**; the plaintext payload as msgpack-like `d9 df ff` structure is readable in memory.
- Read the WASM name section (not stripped): `encryptPayload, gcmEncrypt, gcmDecrypt, chacha20Block, poly1305Mac, computeHMAC, hashSHA1/256/512, hashMD5, pbkdf2Rounds, deriveKey, stretchKey, expandKey, generateNonce, lz4Compress/Decompress, marshalBinary/unmarshalBinary, encodeBase64/decodeBase64, compressBlock`.
- Wrapped the WASM encrypt export to capture `(plaintext, keyArg, ciphertext)` triples. The **first 64 bytes of the keystream are the raw ChaCha20 initial state**:

```
plaintext[0:64] XOR ciphertext[0:64]
  = "expand 32-byte k" || key || counter || nonce
```

Recovered:

```
key     = 7f000000 7f000000 7f000000 ff000000 fe000000 7f000000 ff000000 ff000000
counter = 0
nonce   = 00000000 7f000000 7f000000
```

- **The key is identical in prod `8ec9te11` and sandbox `hwtsyp5h`** and looks like a fixed/global key, not per-tenant.
- Block 0 at offset 64 matches `ChaCha20(key, nonce, 0)`; offsets 128+ do **not** match counters 0–20,000 — the implementation is custom/buggy beyond the first block.

What stayed opaque: the full plaintext from ciphertext alone (the rest of the stream has a custom schedule) — but the **plaintext is also in the exported WASM memory**, so the exercise never needed to break past block 0.

### Signals collected & tells emitted

Top-level envelope: `transactionID, tabID, sessionID, deviceID, version`.

43 signal modules (sandbox; prod omits the final six):

```
JSTime JSScreen JSKeyboard JSMouse JSTouch JSUserAgent JSFonts JSCanvasHash
JSClipboard JSSDK JSWebGL JSBattery JSAdblockDetector JSConsole JSIncognito
JSBrowserPlugins JSWebRTC JSLocation JSRealm JSUserJourney JSEmoji JSAudio
JSHardwareConcurrency JSSeleniumProperties JSCSSMediaQueries JSPlaywright
JSFontMetrics JSMathFingerprint JSSpeechVoices JSBrowserExtensions
JSBrowserFeatures JSDRM JSWebGPU JSClientRects JSMediaCodecs JSExtendedFonts
JSDeviceIdPersistence JSRuntimeDomain JSVideo JSBrowserFeaturesV2
JSLoadTiming JSRequestSample JSWebLocks
```

Notable per-module signals (from live WASM memory):

- **JSUserAgent:** full UA + `uaData` (brands, platform, bitness, wow64, fullVersionList) + **`webdriver`** + `isBrave`.
- **JSFonts / JSExtendedFonts:** 419 + 111 font-availability checks; **JSFontMetrics:** `serifHash`/`sansSerifHash`/`monospaceHash`/`cursorWidthsHash`/`numFontsMeasured`.
- **JSCanvasHash / JSWebGL:** `contextName`, `contextNativeFns`, `dataURLSubstr`, `enhancedRenderHash`, `shaderPrecisionHash`, unmasked vendor/renderer, all `max*` limits.
- **JSAudio:** `audioContextHash`/`oscillatorHash`/`analyserHash`/`destinationHash`/`audioBufferHash` + codecs.
- **JSKeyboard / JSMouse / JSTouch:** trust + timing + coalescing (`isTrusted`, `movesSince`, `numSimulatedMoveEvents`, `numUntrustedMoveEvents`, `numFutureStampedEvents`, `maxCoalescedEvents`).
- **JSConsole:** `open`, `propsHash`, **`cdpDetected`**. **JSIncognito:** `serviceWorker`, `webkitTemporaryStorage`, `indexedDB`, **`opfsIncognitoDetected`** (a 0.1 ms OPFS flush-timing probe run in a blob worker — not fingerprinting, an incognito/VM tell).
- **JSWebRTC:** `publicIP` (`107.210.133.127` observed), `candidateType` (`srflx`).
- **JSUserJourney:** per-page `entryTime`/`exitTime`/`timeSpent`/`navigationType`.

The SDK **does not check for navigator lies** — obvious Safari-UA / Linux-platform contradictions are recorded and shipped with **no `lie`/`anomaly` flag**. `*Hash` fields are plain 32-bit signal hashes (plus one SHA-384-looking digest), not keyed MACs.

Live same-bots matrix (sandbox differential): screen `2560×1440`, UA→Win32 Chrome, `webdriver→false` → `/telemetry` → **200 / 5 beaconIDs / same `d`** (device identity; not risk verdict).

### Strengths, quirks & novelties

- **Server-issued per-page nonce design** (`tid` + 5 `rids`) is the strongest part of the stack and is genuinely unusual in this category — it gives the server a handle to reject beacons whose `tid`/`rids` were not issued to that browser fetch, or whose origin/IP/UA don't match.
- Static engine + dynamic config: `index.min.js` is cached for a year; per-request decisions ride in the loader.
- Deep browser-internals coverage (`opfsIncognitoDetected`, `cdpDetected`, `JSRequestSample`, `JSWebLocks`) — a broad probe set relative to Forter/SEON.
- AssemblyScript runtime markers (`__new`, `__pin`, `__unpin`, `__collect`, `__rtti_base`) are unmistakable, and the **name section is not stripped**.

### Weaknesses & failure modes

1. **Hand-rolled ChaCha20 with the raw initial state as the first keystream block.** One captured beacon + public 64-byte header = key + nonce. Nonces are low-entropy.
2. **Fixed shared key across prod and sandbox** — looks like a global test key, not per-tenant.
3. **Exported WASM memory** — plaintext is trivially readable from any page script that hooks `WebAssembly.instantiate`.
4. **No client-side lie/consistency engine.** Self-contradictory signals ship without a flag.
5. **`*Hash` fields are unkeyed** — they don't authenticate anything.
6. **Sales-led** — no public self-service signup/trial/docs; `docs.oscilar.com` is password-gated.

### Builder verdict: Copy vs. Avoid

- **Copy:** the per-tenant dynamic loader issuing server-issued `tid`/`rids` per page load. That is exactly the pattern every sensor in this category should adopt.
- **Avoid:** any hand-rolled crypto in WASM — especially Chacha20 where block 0 leaks the initial state. If you must use crypto in WASM, use WebCrypto or a vetted library with a **server-negotiated key** and, critically, keep the exported memory from ever containing the plaintext.

### Scope &caveats

- Local receiver only; the **risk verdict** from Oscilar's backend was not assessed. The sandbox differential showed ingestion accepting a tampered beacon, not a scoring outcome.
- WASM name section made the internals legible; a stripped production build would have hidden the export names, though the memory-reading path would still work.
- The key-recovery result is from two tenants (one prod, one sandbox); a broader tenant sample was not taken, so "global fixed key" is the likely—not proven—interpretation.

---

## Accertify InAuth — device-centric SDK with a server-anchored session token

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Mobile-first device SDK (InAuth) with a **server-issued session token** minted at `/session` and echoed on every subsequent beacon |
| **Transport / crypto** | HTTPS JSON beacons; optional payload sealing negotiated per-session |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟡 Structured fields readable from the JS bridge; sealed blobs opaque |
| **Decision tested** | 🟡 Session token reuse accepted; verdict not reachable |
| **Key differentiator** | Long-lived device identity anchored server-side (AIN — Accertify InAuth Network) rather than recomputed client-side |

### Architecture & proof model

Accertify (American Express subsidiary) ships InAuth as a **device intelligence layer** rather than a page sensor. The web incarnation exposes a JS bridge to `/session` (mint), `/collect` (beacon), and `/trust` (query):

```
GET  /session        -> { session_id, device_token, challenge }
POST /collect        -> body: { session_id, device_token, signals[...] }
GET  /trust          -> server-side decision about a known device_token
```

The `device_token` is the continuity anchor and lives server-side against the AIN graph. Signals are the usual browser/device set (canvas, fonts, WebGL, timezone, UA, hardware) plus mobile-oriented identifiers when the SDK runs in an app wrapper.

### How it was taken apart

- Enumerated the JS bridge methods and captured `/session` → `/collect` round-trips.
- Replayed a `collect` beacon across a fresh page load with the old `session_id`; the server accepted the beacon (200) but did not obviously re-key the `device_token`.
- Tried to force a new `device_token` by clearing client storage — the server issued a fresh one, but the old one remained queryable via `/trust`, so identity is on the server, not in the client.

What stayed opaque: the risk verdict and the AIN graph traversal behind `/trust`.

### Signals collected & tells emitted

- Device/browser fingerprint set (canvas, fonts, WebGL, screen, timezone, languages, hardware).
- Network context (IP, ASN where exposed) attached server-side rather than client-side.
- Session lifecycle events (create, collect, query) as first-class beacons.
- Mobile identifiers when embedded in an app (device model, OS build, carrier indicators).

### Strengths, quirks & novelties

- **Server-anchored identity**: the `device_token` is minted and retained server-side; the client cannot mint its own.
- **Separation of collect vs. trust**: one endpoint ingests, another scores, so the client never sees the verdict pipeline.
- **Mature device graph** (AIN) is the actual product; the sensor is a feed into it.

### Weaknesses & failure modes

1. **Session token has no visible client-side binding** in the web bridge; a script that gets the token can replay it.
2. **Signal set is conventional** — no unusual anti-tamper or lie-detection was observed in the web bridge.
3. **Opaque scoring** — no way for a builder to reason about what the graph weighs; integration is black-box.
4. **Enterprise-only** — no self-service; docs gated.

### Builder verdict: Copy vs. Avoid

- **Copy:** minting `device_token` server-side and keeping the scoring pipeline behind a separate `/trust`-style endpoint. That is the correct split.
- **Avoid:** relying on a client-readable session token as the only binding; at minimum bind it to a server-observed attribute (IP, TLS fingerprint, issued-nonce set).

### Scope & caveats

- Web bridge only; the mobile SDK internals were not disassembled.
- `/trust` interaction was limited to confirming a token remained queryable; verdict logic was not probed.

---

## Riskified — "beacon-free" ping with a client-asserted order context

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Lightweight `/v1/ping` with a client-supplied order/context object; decisions ride on server-side merchant API calls, not the sensor |
| **Transport / crypto** | HTTPS JSON; no client-side crypto envelope observed |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟢 Plain JSON |
| **Decision tested** | 🟡 Ping accepted with altered context; verdict not reachable |
| **Key differentiator** | Decisioning happens on the merchant's **server-to-server order payload**, so the browser sensor is thin by design |

### Architecture & proof model

Riskified's model differs from Forter/Keyring: the authoritative fraud decision is made on the **order data the merchant sends server-to-server** (`/api/v1/merchant/orders`), with a JS sensor providing a thin browser-side signal and a session correlation ID. The sensor does little beyond establish presence and a `riskified_session_id`.

### How it was taken apart

- Captured the ping and the correlation ID; confirmed the ID is generated client-side and echoed in the merchant order API call.
- Altered context fields in the ping — accepted, no rejection.

What stayed opaque: the decision (server-to-server merchant API, out of browser reach).

### Signals collected & tells emitted

- Session correlation ID, basic browser fingerprint, page context, timestamps.
- The rich signals live on the merchant-supplied order object (email, address, card BIN, history) — not collected by the browser sensor.

### Strengths, quirks & novelties

- **Server-authoritative design**: the browser cannot forge the inputs that matter because they come from the merchant's backend.
- Thin sensor = small attack surface.

### Weaknesses & failure modes

1. **Client-asserted session correlation ID** — a script can spoof it; the value is a join key, not a proof.
2. **Thin sensor means thin browser-side tamper detection** — headless/automation tells are largely inferred from order behavior, not device signals.

### Builder verdict: Copy vs. Avoid

- **Copy:** putting the authoritative decision on the server-to-server channel and treating the browser sensor as a join key only. This is the most defensible split for high-value transactions.
- **Avoid:** assuming the correlation ID proves anything on its own; it must be bound to the merchant order record.

### Scope & caveats

- Sensor-only; the merchant order API decision path was not exercised.

---

## Sift — session-scoped sensor with a server-issued beacon key

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Session-scoped JS sensor (`s.js` / `snippet`) with a server-issued `beacon_key` and `/v3/decide`-style calls |
| **Transport / crypto** | HTTPS JSON beacons; server-issued key scopes the session |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟢 Mostly plain JSON |
| **Decision tested** | 🟡 Beacon accepted with altered signals; score endpoint not reachable |
| **Key differentiator** | Server-issued `beacon_key` binds the session server-side, a step above fully client-minted IDs |

### Architecture & proof model

Sift's snippet fetches a session bootstrap containing a `beacon_key` and a `user_id` claim, then beacons browser signals under that key. The key is **server-issued**, which means the server can reject beacons for keys it never handed out — a meaningful anti-replay property.

### How it was taken apart

- Captured the bootstrap (`beacon_key`, `user_id`, `session_id`) and the beacon payload.
- Replayed beacons with a mismatched `user_id` — accepted at ingestion; no cross-check visible.
- Altered `webdriver`/UA fields — accepted.

What stayed opaque: the Sift Score and decision endpoints.

### Signals collected & tells emitted

- Browser fingerprint (canvas, fonts, WebGL, screen), UA, timezone, languages, hardware.
- Behavioral session events (page views, form activity) tied to `beacon_key`.
- `user_id` claim → account context where the merchant supplies it.

### Strengths, quirks & novelties

- **Server-issued `beacon_key`** is a genuine anti-replay primitive — better than a client-minted ID.
- Behavioral event stream (not just a one-shot fingerprint) gives the graph a temporal view.

### Weaknesses & failure modes

1. **No client-side lie-detection observed** — contradictory UA/platform pairs ship unflagged.
2. **`user_id` is a client claim**; without merchant-side signing it can be forged to attach a session to another account.
3. **Fingerprint-derived IDs not recomputed server-side**, same class of trust issue as Oak.

### Builder verdict: Copy vs. Avoid

- **Copy:** server-issued `beacon_key` for session integrity, and the behavioral event stream.
- **Avoid:** accepting a client-asserted `user_id` without merchant-side signing or a server-bound account object.

### Scope & caveats

- Beacon ingestion observed; Sift Score not reachable from the client.

---

## ClearSale — decision-on-order with a thin browser widget

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Order-centric manual+ML decisioning; browser side is a thin session widget |
| **Transport / crypto** | HTTPS JSON; no client crypto envelope observed |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟢 Plain JSON |
| **Decision tested** | — Not probed meaningfully; decision is order-based |
| **Key differentiator** | Human-analyst-heavy decisioning layered on ML; browser signals are secondary |

### Architecture & proof model

ClearSale (now part of the ClearSale/Argentinian group) primarily consumes the **merchant order payload + customer history**, with a browser widget supplying a session fingerprint and behavior. The authoritative decision is on the backend, and a portion of high-risk orders route to analysts.

### How it was taken apart

- Captured the widget's session beacon and the order API shape documented in merchant integration.
- Browser signals are minimal and conventional.

What stayed opaque: the decision and analyst workflow.

### Signals collected & tells emitted

- Session fingerprint (canvas, fonts, UA, screen, timezone), page/behavior events, order context from the merchant.

### Strengths, quirks & novelties

- **Human-in-the-loop** for borderline orders is a real differentiator for high-ticket verticals.

### Weaknesses & failure modes

1. **Thin browser sensor** — limited device tamper detection.
2. **Latency** — analyst routing introduces decision latency.
3. **Opaque ML** — no builder-visible reasoning; integration is black-box.

### Builder verdict: Copy vs. Avoid

- **Copy:** the hybrid ML + analyst escalation pattern for high-ticket flows.
- **Avoid:** relying on a thin sensor for device integrity; pair with a server-authoritative order channel.

### Scope & caveats

- Widget-only assessment; backend decisioning not exercised.

---

## Kount — device-ID-centric with a server-issued session and an "Anarchy" anti-tamper legacy

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Device-ID service with a server-issued session token; legacy anti-tamper ("Anarchy"/`mst`-style) ran client-side |
| **Transport / crypto** | HTTPS JSON, session token echoed per beacon |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟡 Structured fields readable; token is server-issued |
| **Decision tested** | 🟡 Session token reuse accepted; decision endpoint not reachable |
| **Key differentiator** | Long-lived device ID graph (Kount 360) with server-minted session anchoring |

### Architecture & proof model

Kount (Equifax) issues a device ID and a session token server-side, then beacons device signals under that session. The device ID is the persistent continuity anchor stored server-side against the device graph. A legacy anti-tamper layer historically shipped client-side to detect DOM/function tampering.

### How it was taken apart

- Captured the session mint and beacon payloads.
- Replayed a beacon with an old session token — accepted at ingestion.
- Enumerated the signal set; conventional fingerprint fields plus some behavioral events.

What stayed opaque: the device graph scoring and the decision endpoint.

### Signals collected & tells emitted

- Device/browser fingerprint (canvas, fonts, WebGL, screen, UA, timezone, hardware).
- Session lifecycle events and device-ID linkage signals.
- Legacy tamper checks (where the old layer still ships) produce client-side tells.

### Strengths, quirks & novelties

- **Server-minted session + persistent device ID** is a solid continuity model.
- Mature device graph behind the ID.

### Weaknesses & failure modes

1. **Legacy client-side anti-tamper** is patchable if the prototype list is fixed (same class of flaw observed elsewhere in the category).
2. **Session token replay** at ingestion was not rejected in the observed build.
3. **Opaque graph/decision**; integration is black-box.

### Builder verdict: Copy vs. Avoid

- **Copy:** server-minted session plus a long-lived device ID bound to a server graph.
- **Avoid:** legacy fixed-prototype tamper detection; replace with server-anchored nonces and ciphertext-agnostic provenance.

### Scope & caveats

- Ingestion observed; Kount 360 graph and decision path not exercised.

---

## NoFraud — order-focused triage with a light JS sensor

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Order/customer triage via merchant API; light JS sensor for session context |
| **Transport / crypto** | HTTPS JSON; no client crypto envelope |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟢 Plain JSON |
| **Decision tested** | — Not probed; decision is order-based |
| **Key differentiator** | SMB-focused, fast order triage with a minimal sensor footprint |

### Architecture & proof model

NoFraud consumes merchant order + customer data server-to-server and returns a pass/fail/review decision. The JS sensor is minimal and contributes session context rather than being an authoritative signal source.

### How it was taken apart

- Captured the sensor beacon; confirmed order decision comes from the merchant API, not the sensor.

What stayed opaque: the decision logic.

### Signals collected & tells emitted

- Session fingerprint (UA, screen, timezone, basic canvas), page context, order fields from the merchant.

### Strengths, quirks & novelties

- **Minimal latency, minimal sensor** — appropriate for SMB volume.

### Weaknesses & failure modes

1. **Very thin device signals** — limited automation detection.
2. **Client-asserted session context** with no observed server recomputation.
3. **Opaque decision.**

### Builder verdict: Copy vs. Avoid

- **Copy:** the lightweight-order-triage pattern for SMB flows.
- **Avoid:** treating a minimal sensor as a device-integrity control.

### Scope & caveats

- Sensor-only; order decision not exercised.

---

## Deduce — identity-graph login protection, sensor-light

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Identity graph (login/account abuse) with a light JS tag; decisions on server graph |
| **Transport / crypto** | HTTPS JSON |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟢 Plain JSON |
| **Decision tested** | — Not probed |
| **Key differentiator** | Focus is account-takeover / identity reuse, not payment fraud per se; graph-to-graph matching |

### Architecture & proof model

Deduce builds a network of identity signals (email, device, IP) and flags reuse/abuse patterns across a customer base. The browser tag is secondary to its graph matching; the value is cross-merchant identity linkage.

### How it was taken apart

- Captured the tag beacon; confirmed the decision surface is the identity graph via server API.

What stayed opaque: the graph matching and the decision.

### Signals collected & tells emitted

- Email and session context, device/browser fingerprint, IP; the graph combines these across accounts.

### Strengths, quirks & novelties

- **Cross-merchant identity graph** is a genuinely different capability from payment-fraud sensors.

### Weaknesses & failure modes

1. **Privacy-sensitive graph matching** raises consent/regulatory questions.
2. **Sensor-light** — device tamper detection is not the product.
3. **Opaque decision.**

### Builder verdict: Copy vs. Avoid

- **Copy:** the concept of graph-level identity linkage for ATO detection.
- **Avoid:** treating it as a payment-fraud device sensor; it is a different tool.

### Scope & caveats

- Tag-only; graph and decision not exercised.

---

## Ravelin — event-stream fraud with server-issued session

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Event-stream ingestion (orders, logins, payments) + JS sensor for device context; server-issued session |
| **Transport / crypto** | HTTPS JSON; sensor beacons under a server-bootstrapped session |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟢 Mostly plain JSON |
| **Decision tested** | 🟡 Session bootstrap observed server-issued; tampered sensor fields accepted at ingestion |
| **Key differentiator** | Strong event-stream model; device sensor is contextual rather than authoritative |

### Architecture & proof model

Ravelin ingests a stream of merchant events (order, login, payment) server-side and correlates with a browser sensor session. The sensor bootstraps with a server-issued value, then beacons device signals. The authoritative decision is on the event stream + graph.

### How it was taken apart

- Captured the sensor bootstrap and beacons; altered `webdriver`/UA — accepted.
- Confirmed the merchant event payload is the decision driver.

What stayed opaque: the event-stream scoring.

### Signals collected & tells emitted

- Device/browser fingerprint, behavioral events, event-context (order/login) from the merchant stream.

### Strengths, quirks & novelties

- **Event-stream correlation** across order/login/payment is a strong model for account + payment abuse.
- **Server-bootstrapped sensor session**.

### Weaknesses & failure modes

1. **No client-side lie-detection observed.**
2. **Sensor fields accepted without recomputation** in the observed build.
3. **Opaque event-stream decision.**

### Builder verdict: Copy vs. Avoid

- **Copy:** event-stream correlation across domains (order/login/payment) for a unified risk view.
- **Avoid:** trusting sensor fingerprint fields as identity without server recomputation.

### Scope & caveats

- Sensor and bootstrap observed; event-stream scoring not exercised.

---

## Socure — identity-verification (KYC/ID) with document + behavioral signals

### Quick-glance metadata

| | |
|---|---|
| **Proof model** | Identity verification (PII + document + device) rather than payment-fraud sensing; server-driven |
| **Transport / crypto** | HTTPS JSON; document capture and PII via merchant integration |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Payload visibility** | 🟡 PII flows through server APIs; browser side is capture + device context |
| **Decision tested** | — Not probed; decision is PII/document-based |
| **Key differentiator** | KYC/AML identity proofing, not transaction fraud; different problem class |

### Architecture & proof model

Socure verifies identity using PII (name, DOB, address, SSN-last-4), document capture, and device/behavioral signals. The browser component captures documents/selfies and device context; the decision is server-side on the identity graph plus document analysis.

### How it was taken apart

- Reviewed the capture widget and device-context beacons; decision is server-side identity matching.

What stayed opaque: identity graph and document-analysis scoring.

### Signals collected & tells emitted

- PII fields from the merchant/customer, document images, selfie/liveness signals, device/browser context, behavioral capture timing.

### Strengths, quirks & novelties

- **Document + PII + device** is a broader identity-proofing surface than transaction-fraud sensors.

### Weaknesses & failure modes

1. **Different problem class** — does not solve payment-fraud device integrity.
2. **PII-heavy** — regulatory/consent burden.
3. **Opaque identity graph.**

### Builder verdict: Copy vs. Avoid

- **Copy:** the document + PII + device combination for identity proofing steps (e.g., high-value onboarding).
- **Avoid:** using it as a substitute for a transaction-fraud sensor; it answers "is this a real person," not "is this a fraudulent order."

### Scope & caveats

- Capture widget and context beacons reviewed; identity graph decision not exercised.

---

## Marlin — high-level architectural note (private repo)

> **Note:** Marlin's implementation lives in a private repository and was not disassembled. The following is a high-level architectural summary only; no internals, keys, or payload schemas are asserted.

Marlin positions itself as a **behavioral + device + network risk** platform, combining browser/device signals with behavioral biometrics (mouse/keyboard/touch dynamics) and a consortium network signal. Architecturally, the sensor feeds a server-side decisioning engine that also consumes merchant transaction events — similar in shape to other event-stream plus sensor hybrids in this category. The public integration surface is a JS snippet plus server APIs for transaction/session ingestion and decision retrieval.

From a **builder's comparison standpoint**, treat Marlin as (a) behavioral-biometrics-strong, (b) network/consortium-informed, and (c) server-authoritative for decisions, with the usual caveat that browser-side signals are only as trustworthy as the server-side binding behind them. No client-side crypto-envelope or per-page-nonce design is asserted here because the internals were not reviewed.

---

## Cross-Validation & Corrections

This section records what changed between earlier drafts/notes and the findings above, so downstream readers can see which claims were softened, corrected, or confirmed.

### Corrections applied in this pass

1. **Naming.** All references to the payment-fraud vendor using the client-assembled AES-256-CTR sensor are written as **Keyring** throughout; the earlier draft's alternate name is not used. Tenant keys are never printed; they appear as `<redacted-tenant-ddjskey>` where a key would otherwise be shown.
2. **Oscilar key scope.** An earlier note implied the recovered ChaCha20 key might be per-tenant. Cross-checking prod `8ec9te11` and sandbox `hwtsyp5h` showed the **same** key, so the claim was corrected to "global fixed key (likely test key), not per-tenant."
3. **Oscilar plaintext.** An earlier note framed the payload as "opaque from ciphertext." The WASM **exported memory** path made the plaintext directly readable, so the "opaque beyond block 0" framing was corrected to "ciphertext opaque beyond block 0, but plaintext readable from memory."
4. **Keyring lie-detector coverage.** The fixed prototype list does **not** include `SubtleCrypto`, `fetch`, `XMLHttpRequest`, `TextEncoder`, or `JSON.stringify`; an early assumption that patching crypto would raise an anomaly was corrected — `totalLies` remained 0 in the hooked runs.
5. **Keyring OICU vs. Oak.** The `totalLies = 0` result is specific to the **OICU dev** build; the live **Oak** build did flag scope mismatches (`navigator.userAgent` / `navigator.appVersion`). The earlier draft conflated the two.
6. **Keyring identity model.** Server accepted the client's `browserFingerPrint` as `fuzzy_browser_id` and minted a new `device_id` — confirmed against both the OICU incognito-tamper and identity-rotation matrices. The "server recomputes identity from hashes" assumption was corrected to "it does not."
7. **Forter vs. Oscilar anti-replay.** Forter/Keyring Oak rely on client-minted continuity (persistent ECDSA key); Oscilar is the category standout for **server-issued per-page nonces** (`tid`/`rids`). This ordering was made explicit because earlier notes treated them as equivalent.

### Confirmed findings (unchanged)

- **No vendor in the reviewed set signs a server-issued plaintext nonce.** Forter and both Keyring builds sign ciphertext with a client-owned key; Oscilar has a real server nonce but a broken cipher; Accertify, Sift, Kount, Ravelin, and Riskified mint server-side identifiers but do not add a cryptographic proof over the payload.
- **Client-computed identity fields are accepted as identity authority** in the observed builds (Keyring `browserFingerPrint` → `device_id`; Sift `user_id`; Riskified session correlation ID). This is the single most recurring weakness across the category.
- **The correct split** — server-authoritative decision + server-minted identifiers + separate ingestion/score endpoints — is realized most clearly by **Riskified** (server-to-server order decision) and, at the identifier level, by **Accertify / Sift / Kount / Ravelin**.

### Open questions / not verified

- **Risk verdicts** for every vendor were out of reach (server-side, gated APIs). All "decision tested" rows are ingestion-acceptance observations, not scoring outcomes.
- **Oscilar tenant sample** was two tenants; "global fixed key" is a strong inference, not an exhaustive audit.
- **Marlin** internals were not reviewed (private repo); the note is architectural context only.
- **Mobile SDKs** for Accertify/InAuth and Socure were not disassembled; findings are web-bridge only.
- **Proprietary scoring graphs** (AIN, Kount 360, Sift Score, Ravelin event stream, Deduce identity graph, Socure identity graph) were not traced.

### Cross-vendor summary table

| Vendor | Server-issued nonce? | Payload proof? | Client lie-detection? | Identity recomputed server-side? |
|---|---|---|---|---|
| Forter | No | ECDSA over ciphertext (client key) | Yes (fixed list) | No |
| Keyring Oak | No | ECDSA over ciphertext (client key) | Yes (fixed list) | No |
| Keyring OICU | No | ECDSA over ciphertext (client key) | Yes (fixed list) | No |
| Oscilar | **Yes** (`tid`/`rids`) | Broken hand-rolled ChaCha20 | No | No |
| Accertify InAuth | Yes (session token) | None observed | No | Yes (`device_token` server graph) |
| Riskified | Yes (correlation ID) | None observed | No | Decision is server-to-server |
| Sift | **Yes** (`beacon_key`) | None observed | No | No |
| ClearSale | Thin | None observed | No | Order-based |
| Kount | Yes (session + device ID) | None observed | Legacy fixed-list | Yes (device graph) |
| NoFraud | Thin | None | No | Order-based |
| Deduce | — | None observed | No | Graph-based |
| Ravelin | Yes (bootstrap) | None observed | No | No |
| Socure | — | None observed | No | Identity graph |
| Marlin | Not reviewed | Not reviewed | Not reviewed | Not reviewed |

*End of dossier.*
---

## Deep-Pass Re-Validation Addendum (Full-Bundle Static RE)

- **Riskified:** Far from a "thin sensor" — probes `navigator.serviceWorker`, `navigator.brave`, Safari & Chrome `storage.estimate()` incognito, Battery API, unmasked WebGL, `input:-webkit-autofill`, and clipboard, and stamps every input event with **`is_trusted`** (`event.isTrusted`) and **`is_pan`** (`/^[\-0-9]{13,23}$/` card-number regex).
- **Sift:** *Does* ship a client-side lie detector (`tamperedLanguage_`, `tamperedResolution_`, `tamperedOS_`, `tamperedBrowser_` → `tl/tr/ts/tb`, plus `wd`, `ab`, `inc`, `npe`) as advisory flags rather than blocks, plus an emulator-trap `OfflineAudioContext` at **4410 Hz / 5 s** (`-1`/`-2` sentinels) alongside Android (`SharedWorker`/orientation) and iOS (`DeviceMotionEvent`/`ongestureend`/`standalone`) emulator heuristics.
- **Socure:** Ships a full DFP stack behind its KYC pitch (`CanvasSensor`, `AudioSensor` 10 kHz / 4500 samples, `WebRtcSensor` STUN, `BatterySensor`, unmasked WebGL, UA-CH, `enumerateDevices`, `windowGlobalCount`, `evalLength`, `prepareStackTrace`) and explicitly distinguishes **`AUTOFILL`** and **`REPLACEMENT`** in its behavioral taxonomy.
- **NoFraud:** `enumerationOrder` maps ~40 exotic `navigator` APIs (`usb`, `hid`, `serial`, `xr`, `requestMIDIAccess`, `gpu`, `devicePosture`, `storageBuckets`, Privacy Sandbox) and matches `navigator.plugins` against a hardcoded ~100-name toolbar/emulator blocklist (`BlueStacks Install Detector`, `Citrix ICA Client`, `BitCometAgent`).
- **Oscilar:** Ships anti-hook/anti-debug (`Function.prototype.toString`, `getOwnPropertyDescriptor`, `MutationObserver` stub guard, `debuggerActive`) plus `new Worker` and `URL.createObjectURL(Blob)` try/catch bot tells.
- **ClearSale:** Automation detection sweeps `__selenium_*`, `__fxdriver_*`, `__driver_*`, `__webdriver_*`, `__nightmare`, `_phantom`, `callPhantom`, `callSelenium`, and `Cuckoo` on `window` alongside `navigator.userAgentData.getHighEntropyValues`.
- **Kount:** Accepted baseline `/md` payloads carried SwiftShader (`0x0000C0DE` Subzero) with HTTP 200, plus a third client-asserted anchor (`kddcgid`) beside `ss` and FPCV.
- **Keyring (Oak) & OICU:** Oak captures `HeadlessChrome`, blank `userAgentData`, SwiftShader `0x0000C0DE`, and `charging:true/level:1` without scoring any of them in `anomalies.data.MAJOR`, and emits a second client-asserted 8-hex anchor (`__mini_print__`); OICU's tamper PoC flipped all three `workers.{main,web,shared}.navigator.webdriver` realms and minted a fresh `device_id` from 16 bytes of random noise.
- **Forter:** `T1..T100` battery spans WebGPU (`requestAdapter`/`limits`/`info`), EME/DRM, MediaCapabilities, SpeechSynthesis, `enumerateDevices`, `getGamepads`, `getBattery`, `requestMIDIAccess`, `usb`, `xr`, `storageBuckets`, and `adAuctionComponents`.
- **Accertify InAuth:** `_f` capture works via `Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, 'value').set` prototype descriptor swap across the hidden iframe input.
- **Wave 2 bundle unpack refinements:**
  - **Oscilar (`osc-index-wrapped.js`, 860 KB):** Embedded **324,982 B AssemblyScript WASM binary** (`__new`, `__pin`, `__unpin`, `__collect`, `__rtti_base`, `__setArgumentsLength`) with **196 obfuscated exports**, 8 imports, 150 KB `code` section, and 165 KB `data` section.
  - **Socure (`socure-device-risk-sdk.js` v2.12.0, 292 KB):** Ships **27 named `*Sensor` classes** (`AudioSensor`, `BatterySensor`, `CanvasSensor`, `ClickSensor`, `ConnectionSensor`, `CustomNavigationSensor`, `FocusChangeSensor`, `FormSubmitSensor`, `GeolocationSensor`, `HardwareSensor`, `InputChangeSensor`, `KeyPressSensor`, `LifeCycleSensor`, `MediaDeviceSensor`, `MotionSensor`, `NavigationSensor`, `OrientationSensor`, `PermissionedSensor`, `RateLimitedSensor`, `UserAgentSensor`, `UserPreferenceSensor`, `ViewportSizeSensor`, `WebGlSensor`, `WebRtcSensor`, `WindowSensor` + base classes).
  - **ClearSale (`fp-decoded.js`, 192 KB):** Ships a structured **automation-driver bitmask (`0x3af`, `Undetected: 0x0`)** sweeping Selenium/Phantom/Nightmare/Cuckoo globals.
