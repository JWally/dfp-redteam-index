# 05 — In-House Platform Stacks

> **Cross-vendor reference:** For how each vendor in this category integrates on the wire and what its Server API exposes vs. withholds, see [`../guides/INTEGRATION_AND_API_SHAPES.md`](../guides/INTEGRATION_AND_API_SHAPES.md) · [`../guides/PROOF_MODELS_AND_CRYPTO.md`](../guides/PROOF_MODELS_AND_CRYPTO.md) · [`../guides/QUIRKS_AND_NOVELTIES.md`](../guides/QUIRKS_AND_NOVELTIES.md).

> Device-fingerprinting & anti-bot red-team research atlas · category dossier
> Scope: vendors that operate their **own** first-party anti-bot / device-intel logic rather than licensing a third-party SDK — plus the platform sites profiled primarily to show what an "in-house stack" looks like when there is *no* device-SDK at all.

---

## Category Executive Summary

This category covers the sites and platforms where the protection logic is **first-party** (either a purpose-built security product the operator runs themselves, or the operator's own security architecture around commodity edge protection). The throughline across all six: **the client is either fully readable or deliberately empty, and the real boundary is server-side.** Where a client token exists at all, it is minted by the operator (TikTok `X-Gnarly`/`msToken`/`ttwid`, Binance `BNC_FV_KEY`, Kraken `x-pow`), and the exercise's job was to ask what that token *proves*.

| Exercise | Reviewed grade | Proof model | Transport / crypto | Payload visibility | Decision tested | Key differentiator |
| --- | ---: | --- | --- | --- | --- | --- |
| [TikTok web][tiktok] | 9 | Client-computed signature over fingerprint **+ fresh nonce**, validated server-side | String-table substitution cipher → RC4/XOR → custom bytecode VM → `X-Gnarly` (332 chars / 249 B) | 🟡 Some fields opaque: VM bytecode fully extracted + traced; `X-Gnarly`/`msToken`/`ttwid` bytes are opaque RC4/XOR output | — All API calls fulfilled locally; no access decision observed | Bytecode VM **+ self-hosting interpreter** + live-traced per-request nonce generator + engine-fingerprint check |
| [Kraken Pro][kraken] | 3 | Server-issued **proof-of-work** challenge; cost-based proof | Double SHA-256 leading-zero-bits nonce search over server `data‖randomness`; `x-pow` header | 🟡 Proof format reconstructed from synthetic challenges; no live proof captured | — Challenge unreachable without an authenticated session (401) | The rare "client does work, server verifies" defense — a genuine cost gate, not a fingerprint |
| [EveryDollar (reCAPTCHA v2)][recaptcha] | N/A *(dissection study)* | Server-issued interaction scoring + image challenge | No client crypto; token exists only post-acceptance | 🔴 No solved token; engine dissected statically | 🔴 Automated clicks rejected, login did not progress | Minimalist signal surface — explicitly **no webdriver/WebGL/audio/fonts**; explicit iframe-detection check |
| [Binance][binance] | N/A *(fingerprint read + tamper)* | Client-computed `BNC_FV_KEY` hash; layered behind AWS WAF + HMAC/2FA | Plaintext JS hash → 32-hex device id in `localStorage.__BNC_FP_INFO__`, cookie `BNC_FV_KEY` | 🟡 `__BNC_FP_INFO__` read (37 fields); not matched to an outbound report | — Hash change proven locally; access/risk impact untested | WAF-mints-a-token at edge, but the in-house fingerprint is **fully client-mintable** |
| [Coinbase][coinbase] | N/A *(clean client)* | **No in-house fingerprint** — Cloudflare edge + HMAC/TOTP API | Cloudflare JS challenge + Turnstile; `CB-ACCESS-*` HMAC | ⚪ No device-fingerprint payload exists | — Challenge presented at the edge; study stopped there | Reference for "buy the edge, keep the client clean" |
| [New York Times (DataDome integration)][nyt] | N/A *(site access)* | Cloudflare-class edge gate (**DataDome**) + server-side meter | DataDome JS challenge; server-meter GraphQL | ⚪ No device-fingerprint payload captured | 🟢 One visit got HTTP 403; comparison visit loaded | Server-side paywall meter (the good pattern) behind a commodity ad-blocker-hostile edge |

> **Read this table with the ["dash" legend][grading-notes] in mind.** Grades of *N/A* mean the part examined required no cryptographic reconstruction; *N/A / Unrated* differences are noted per-section. The `Decision` column closes only where a page access or access-block was observed — most of these products are **score/identity consumers, and their interesting work is what they ship to the client**, not a final yes/no click.

The honest headline for the category: **client-computed in-house proofs are all cost-raisers, not boundaries.** TikTok's layered VM raises reverse-engineering cost but is fully instrumentable at runtime; Kraken's PoW is the one client-computed defense that actually *is* a boundary because it verifies *work*, not a claim; Binance's in-house hash is straightforwardly mintable and is only ever a *correlation signal*; EveryDollar and Coinbase ship essentially clean clients with server-issued proof; NYT separates money (server-side meter) from ad-tracking (surveillance web) and gates the front door with commodity DataDome.

---

## TikTok Web — custom bytecode VM signing

### Quick glance

| Field | Value |
| --- | --- |
| **Proof model** | Client-computed signature over (device fingerprint + fresh nonce), validated server-side |
| **Transport/crypto** | 1,913-entry string table decoded by positional substitution cipher + base64 → `m()` UTF-8/XOR string decoder → RC4 block (256-byte KSA/PRGA) → custom bytecode VM → wire token `X-Gnarly` |
| **Reviewed grade** | **9** (nine-patch: extraction + trace + faithful runner running together) |
| **Payload visibility** | 🟡 Same-bots: VM bytecode extracted, live register/opcode trace captured; `X-Gnarly`/`msToken`/`ttwid` tails are opaque RC4/XOR output |
| **Decision tested** | — All `/api/*` calls fulfilled to a local receiver; no access decision observed |
| **Key differentiator** | The only identity in this category that is a **bytecode VM + self-hosting interpreter + live-traced nonce generator + engine-fingerprint check**, driven end-to-end by a runner that mints the current main signature |

### Architecture & Proof Model

TikTok signs its `/api/*` calls with two client-computed tokens attached to each request: `msToken` (160-char base64url, ~120 bytes opaque) and — the current main web signature — **`X-Gnarly`** (~332 base64url chars → 249 bytes). The legacy `X-Bogus` (formerly a 16-char signature) is now a `1` stub on the webapp. `ttwid` rides as a versioned device cookie: `1|<base64url 32B device-id>|<unix-ts>|<64-hex keyed signature>`.

The compute stack interleaves three layers:

1. **`webmssdk_ex.js` — collector & string table.** A `k[...]` string table with 4,817 distinct references is decoded through a positional substitution cipher: each of the 52 chars of a custom alphabet maps onto `a-zA-Z`, non-alphabet chars (`+/=`, digits) pass through, and the result is base64 text decoded with `atob` at use sites.
2. **`webmssdk.js` — the signature VM.** A **custom bytecode interpreter** over numeric instruction arrays. Readers `J(n)`/`L(n)`/`K(n)` read 16/8/24-bit values from a Uint8Array `O`. The XOR string decoder is `m(n,t)` (UTF-8 decode → repeat-key XOR). An **RC4 block lives at byte 12859**. Opcodes dispatch out of a `C[]` table of handler functions running the full opcode repertoire (calls, control flow, member access, `Object.defineProperty`, bit ops). Frames chain via `n.o` so the bytecode can recurse/isolate.
3. **The runtime state machine.** Registers map into a numeric table of `msToken`, `ttwid`, `tt_webid`, `fetchSignTime`, `exBundleProof`, `bogusIndex`, `msNewTokenList`, `WEBGL` — i.e. the exact inputs the signing code reads and updates.

Crucially, the **PNS (privacy-protection) fetch wrapper** (`tiktok_privacy_protection_framework/.../core.js`, `globalName=__PNS_RUNTIME__`) is what attaches `X-Gnarly` to the outbound request. Disabling the service worker does **not** remove it — it's in-page. `X-Gnarly` is not a literal string in any of the 103 saved bundles (grep case-insensitive returned zero hits for `gnarly/narly/X-`): it is assembled at runtime from decoded fragments.

The proof model is thus: **the client proves it did work by producing a per-request, nonce-bearing signature; the server validates it.** The obfuscation is a cost-raiser, not a trust boundary — the enforcement is server-side rejection of bad signatures.

### How It Was Taken Apart

The method was layered extraction + live instrumentation, not a black-box fingerprint bypass.

- **Probe.** Chromium with `--host-resolver-rules` DNS override loads the real `www.tiktok.com`, capturing every outbound request and saving ~103 webpack bundles. All API calls fulfilled locally.
- **String table cracked.** `webmssdk_ex.js` ships a 1,913-entry `k` table; the decoder is `k[...].map(A => A.split("").map(c => custom.indexOf(c) ...))` — the positional cipher above. Full plaintext table recovered to `artifacts/deob/k-table.txt`; verified decodes include `k[688]→"string"`, `k[629]→"getItem"`, `k[862]→"charCodeAt"`, `k[1219]→"call"`, `k[1439]→"function"`. Deobfuscated collector at `artifacts/deob/webmssdk_ex.deob.js`.
- **VM bytecode extracted.** The program lives as `O = dwInfl.dwAbA(R("1J13…"))` → 69.5 KB base64 → 52 KB → **98,961 bytes of actual bytecode** (`artifacts/deob/vm-bytecode.bin`). The **`C` dispatch table lives at `webmssdk.js` bytes 5556..154390 — 365 handlers**, corrected up from an earlier static undercount of 81 handlers (the live trace shows opcodes 0..362 actually dispatched).
- **Self-hosting interpreter.** The T-table (1,272 entries) contains base64 fragments of the VM's **own interpreter source** (`function J(n){return O[n.u++]<<8|…}`, the `C[3]` bit-op splice `e[u+2]=(3&c[2])<<6|c[3]`), decoded + `eval`'d at runtime — an anti-static-breakpoint / anti-trace measure.
- **Live execution trace.** Intercepted `webmssdk.js` over the network and patched `N(n,t,r)` (register write), `m(n,t)` (XOR string decoder), and the dispatch loop `var f=O[u.u++]<<8|O[u.u++]; C[f](u)` to log — **side-effect-free logging only, no behavior changed.** Captured 20,000+ dispatches (capped), reached bytecode offsets 0..98,941 (i.e. essentially the entire 98,961-byte program executes), observed 239 distinct opcodes live.
- **Nonce generator recovered and verified.** A dominant register-write loop builds 10-character blocks over `a-zA-Z0-9` as `floor(Number(String(Date.now())+"."+String(Math.random())) * 62) % 62`. Verified: `floor(1793019425111.1968 * 62) % 62 = 12 → 'm'`, matching the observed dispatch `UgTmp… → UgTmpm…`; sample blocks include `H0rLmdZqCL`, `mJjrXkMBoD`, `OmuzqfXc5L`. None of these blocks appear raw in the captured wire tokens.
- **Engine fingerprint observed.** The trace shows the VM executing `(-1).toFixed(80)` (→ error text `"toFixed() digits argument must be between 0 and 100"`, `length === 51` expected) and `Array.toString()` (→ `"function Array() { [native code] }"`, `.name === "Array"`) — a native-function/runtime-integrity probe layered on top of the collector fingerprint.
- **Faithful executor.** Loading the shipped `webmssdk.js` (+ `_ex.js`) into an isolated page exposes `byted_acrawler` — `frontierSign`, `getReferer`, `init`, `registerWsSigner`, `report`, `setTTWebid(+V2)`, `setTTWid`, `setUserMode`. `frontierSign` is a bytecode entry `function X(n){ return Y(72103, t, this, arguments, 0, 25) }` — start the VM at offset 72103 with 25 registers. In-sandbox it returns genuine `X-Bogus` values per input (fresh VM execution each call).
- **X-Gnarly minted locally.** The runner (`tt-gnarly-runner3/4.mjs`) DNS-overrides Chromium, route-intercepts the CDN URLs for `webmssdk.js`, `_ex.js`, and PNS `loader`/`core.js` (serving local copies, CSP-compliant since URLs stay on `tiktokcdn-us.com`), loads the real `www.tiktok.com` shell, fulfills every `/api/*`, PNS config, and webcast call locally, hooks `fetch`, and drives one `/api/recommend/item_list/` call. **Result: 8 minted `X-Gnarly` values, 332 chars → 249 bytes each, version byte `0x31`/`0x32`, distinct per request, `X-Bogus` staying at its `1` stub — byte-for-byte the same family as live captures.** Paths signed include `/api/recommend/item_list/`, `/api/preload/item_list/`, `/api/ba/business/suite/permission/list/`, webcast wallet. The full chain (`webapp fetch → webmssdk VM mints X-Gnarly via the &-append opcode ~bytecode 122434 → Slardar → PNS fetch wrapper appends → network`) runs locally.

**What stayed opaque:** the bytecode-derived secret that validates the `ttwid` 64-hex keyed-hash tail, and the fully decoded 248-byte `X-Gnarly` body (RC4/XOR output, not plaintext JSON). Both require single-stepping the VM to completion — feasible with the harness, multi-day.

### Signals Collected & Tells Emitted

Beyond the token minting, the exercise injected property traps **before** the SDK loaded and captured **726 navigator/WebGL/cookie reads** on the real page (`artifacts/instr-reads.json`), giving a concrete map of what the collector reads:

| Signal | Value captured this run |
| --- | --- |
| `navigator.userAgent` | `Mozilla/5.0 … HeadlessChrome/14…` (256 reads) |
| `hardwareConcurrency` / `deviceMemory` | 12 (35 reads) / 32 (6) |
| `maxTouchPoints` / `platform` | 0 (9) / `Linux x86_64` (25) |
| `language` / `languages` | `en-US` (19 / 17) |
| `vendor` / `product` / `productSub` | `Google Inc.` / `Gecko` / `20030107` |
| `webdriver` / `onLine` / `cookieEnabled` | `true` / `true` / `true` |
| `screen.width×height` | 1280×720 (19 each) |
| `screen.colorDepth` / `pixelDepth` | 24 (2 each) |
| WebGL `getParameter` | **22 distinct params** incl. `VERSION`, `SHADING_LANGUAGE_VERSION`, all `MAX_*`, bit-depths, `UNMASKED_VENDOR_WEBGL` (`Google Inc. (Google)`), `UNMASKED_RENDERER_WEBGL` (`ANGLE (Google, Vulkan … SwiftShader)`) |
| `getExtension` | `WEBGL_debug_renderer_info`, `EXT_texture_filter_anisotropic` |
| `navigator.permissions` / `connection` | 63 reads / 49 reads |
| Cookies read | `ttwid`, `msToken`, `tt_csrf_token`, `tt_chain_token`, `gd_random` |

Deobfuscated the collector also exposes a fixed **WebGL field list** — `supportedExtensions, antialias, blueBits, depthBits, greenBits, maxAnisotropy, maxCombinedTextureImageUnits, maxCubeMapTextureSize, maxFragmentUniformVectors, maxRenderbufferSize, maxTextureImageUnits, maxTextureSize, maxVaryingVectors, maxVertexAttribs, maxVertexTextureImageUnits, maxVertexUniformVectors, shadingLanguageVersion, stencilBits, version, vendor, renderer, gpu` — plus a transform that maps raw WebGL values to an encoded form. Plugins (`loadPlugins`, `PLUGINS_LOAD_PREFIX`), storage (`device_id`, `USER_ID_COOKIE_NAME`, `DEVICE_ID_COOKIE_NAME`, `localStorage`/`sessionStorage`, `glueCodeForStorageSecurity`), and a regex that strips URL secrets `(cookie|auth|jwt|token|key|ticket|secret|credential|session|password)` are also present in the `k` table.

**Live same-bot matrix (tamper differential):**

| Experiment | Result |
| --- | --- |
| Different contexts, tampered nav/UA | `msToken` + `ttwid` differ |
| **Same context**, reload with tamper | `msToken` rotates |
| **Same context**, reload **no tamper (control)** | `msToken` **also** rotates |
| Two **byte-identical** contexts (fixed UA + identical injected signals) | `ttwid` device-id **differs**, `msToken` **differs** |

The conclusion is that the token is *not* a pure deterministic hash of settable signals — there's a **nonce/session component** (the traced 10-char blocks) so spoofing a handful of navigator/screen props cannot force a target token.

### Strengths, Quirks & Novelties

- **Deepest obfuscation in the batch.** String table + substitution cipher + RC4 + numeric bytecode VM + self-hosting interpreter — this is materially more layered than the device-intel SDKs.
- **Self-hosting interpreter** (base64 fragments of its own source `eval`'d at runtime) defeats naive static breakpoints on the interpreter body.
- **Runtime state machine** (numeric register table holding `msToken`/`ttwid`/`exBundleProof`/`bogusIndex`) rather than a single compute function — the signing state is genuinely live.
- **Per-request nonce** proven from trace: `Date.now()` + `Math.random()` packed into 10-char blocks; explains the byte-identical-context divergence.
- **Engine-integrity probe** via `toFixed(80)` error text + native `toString` structure — token binds to the running JS engine, not just navigator fields.
- **Faithful runner as proof-of-reproducibility:** minting current `X-Gnarly` from saved bundles with zero TikTok interaction is a strong demonstration that signing is fully client-computed.

### Weaknesses & Failure Modes

- **Fully instrumentable at runtime.** Every input (the patched `N`/`m`/dispatch primitives) and every output (hooked `fetch`) is observable; the whole program is tracable.
- **The "encryption" is in-band-key transforms** (XOR with keys embedded in bytecode/table, RC4 with an in-VM key) — cost, not secrecy.
- **Tokens carry a nonce, not a secret.** Once the faithful runner exists, the signature is reproducible for any page shell — authenticity of *the running code* is the only guard, and that code is shipped to the client.
- **Version-tag is one byte** (`0x30..0x33`) and the opaque tail is high-entropy RC4/XOR output — no structural complexity in the wire form itself.
- **Self-hosting `eval` is detectable** by a determined attacker watching the interpreter reconstruct itself.
- **Honest boundary on the corpus: ~65–70 on "resistance to determined RE"** (up from an initial 55–60 estimate after live trace) — breaks cheap mass-bypass, but not a trust boundary.

### Builder Verdict: Copy vs. Avoid

**Copy (defensive posture):**
- **Per-request nonce + fresh signature** bound to the request — this is the right idea: it defeats replay of a captured token and makes a single static signature useless.
- **Enforce the decision server-side.** The client is the data source; the server is the boundary. Bad signatures rejected server-side is exactly the right split.
- **Bind to runtime engine artifacts** (`toString` shape, error-message text) as an *additional* signal to catch engine-swap / stealth plugins.
- **Sign the exact request body/URL** (as the runner shows) so a signature cannot be moved between endpoints.

**Avoid:**
- **Treating obfuscation as a boundary.** String tables, VMs, and self-`eval`ing interpreters cost days, then fall to tracing. Do not put security weight on "the attacker can't read our bytecode."
- **Shipping the authority to the client.** Any single-page app can run the shipped code to mint tokens; obfuscation doesn't change that the signing pipeline is *in the bundle*.
- **Wiring real secret material into the client bytecode** (the `ttwid` keyed-hash tail is derived server-side/embedded but reachable by fully stepping the VM — this is a footgun, not a defense).

### Scope & Caveats

- **Local-only capture:** all `/api/*` and PNS calls fulfilled to a local receiver; nothing forwarded. No user/auth data touched; no probing beyond the page's own calls.
- **Minting ≠ access:** the graded milestone is minting genuine `X-Gnarly` and reproducing the client's output, **not** attempting TikTok's server-side access decision. No access decision was observed, so "decision = —" stands.
- **The 248-byte body was not fully decoded**, and the `ttwid` keyed-hash key was not extracted. Both are *assessed feasible, multi-day*, not done.
- **Grade 9 reflects the layered run-together reproduction** (9–10 tier per the grading notes); it is not a claim of a security bypass.

---

## Kraken Pro — proof-of-work challenge (the "good" client-computed defense)

### Quick glance

| Field | Value |
| --- | --- |
| **Proof model** | Server-issued challenge; client burns CPU to find a double-SHA-256 leading-zero-bits nonce; server re-hashes to verify |
| **Transport/crypto** | `GET /api/internal/pow` → `{data, randomness, difficulty}`; client finds nonce where `doubleSHA256(data‖nonce)` has `difficulty` leading zero bits; solution sent as `x-pow` header |
| **Reviewed grade** | **3** (proof format reconstructed from synthetic challenges; no authenticated live proof captured) |
| **Payload visibility** | 🟡 Solver + challenge semantics fully recovered; no live `x-pow` on the wire captured (issuance requires a session) |
| **Decision tested** | — The challenge could not be reached without an authenticated session (`/api/internal/pow` → 401 `No session`) |
| **Key differentiator** | The one client-computed defense across the corpus that is **actually a boundary** — fresh per challenge, server-verified, answer worthless without the work |

### Architecture & Proof Model

Kraken Pro's only client-computed defense — and its only relevant shipped crypto artifact — is a **proof-of-work**. The stack around it: **Cloudflare at the edge** (`server: cloudflare`, `cf-ray`), **WebAuthn/passkey step-up** on `/devices/bound-keys/challenge`, a **first-party risk/intel API** at `iapi.kraken.com/api/internal/*` (session, user-context, markets, KYC), and a **clean React (rspack) app with no device-fingerprint bundle** — unlike Binance or the device-intel SDKs. Standard tracking (Segment, GA, Braze, Twitter/LinkedIn/Reddit/Snap pixels, OneTrust) is present but neutral to the security story.

The recovered PoW semantics (from `assets/frontend.js`):

```js
// challenge from server: e = { data: hexString, randomness: bytes, difficulty: int }
const i = hexToBytes(e.data);
const n = new Uint8Array(e.randomness);            // nonce buffer, length = randomness len
const s = new Uint8Array(i.length + n.length); s.set(i);
let o = 1;
do {
  crypto.getRandomValues(n);                        // fresh random nonce each try
  s.set(n, i.length);
  r = new DataView(await doubleSHA256(s));          // double SHA-256
  o++;
} while (r.getUint32(0) >> (32 - e.difficulty) != 0);  // leading-zero-bits check
// solution = hex(nonce) -> sent as  "x-pow": <hex nonce>
```

The PoW module (`getPowChallenge`, `module: proofOfWork`, `route: /pow`, `basePath: /api/internal`) is applied to exactly **one** request in the app: **sign-out** inside the TFA-promotion dialog. So the answer is *cost-based, not secret-based*: the server knows the expected work is `2^difficulty` hash attempts, and re-hashing the submitted nonce is proof the work was done. Unlike a fingerprint hash, which can be replayed/tampered, PoW is fresh (server randomness) and verifiable (re-hash).

### How It Was Taken Apart

- **Static recovery:** the 3.9 MB app bundle (`assets/frontend.js`) was read for the solver (solver at ~3.43M offset, `getPowChallenge` at ~2.15M) and the double-SHA-256/leading-zero-bits loop recovered verbatim.
- **Faithful solver + self-verification:** `scripts/krk-pow-solver.mjs` reimplements the client exactly and self-verifies against the server-side check (recompute double SHA-256 of `data‖solution`, confirm leading-zero bits). Recorded runs pass at difficulties 10/12/14 (see below).
- **Issuance gate probed live** (clean Chrome + curl, 2026-11-01): `GET /api/internal/pow` → **401 `No session`** even with `preferred_asset_name`, even from the app origin; 302/404 on pro.kraken.com / api.kraken.com hosts; **no `/pow` request fires during the unauthenticated login flow**; **no `x-pow` headers on any unauthenticated request**; no `cf_chl`/`cf_clearance` JS challenge on the app (only the `__cf_bm` bot-management cookie).

**What stayed opaque:** the live challenge payload itself. The server decides when to issue it (session + risk), so an unauthenticated attacker cannot obtain a live challenge and cannot replay one.

**Solver self-verification (from the recorded run):**

| difficulty | expected | actual attempts | server-verify |
| --- | --- | --- | --- |
| 10 | ~1,024 | 88 (235/2,304 in the alternate run) | **PASS** |
| 12 | ~4,096 | 4,263 (11,861 in the alternate run) | **PASS** |
| 14 | ~16,384 | 8,558 (38,071 in the alternate run) | **PASS** |

(Same-format synthetic challenges; multiple run variants recorded. Server-side re-hash confirms leading-zero bits.)

### Signals Collected & Tells Emitted

There is **no fingerprint signal surface** here — Kraken ships no client fingerprint bundle. The only "signal" is the PoW answer (`x-pow` hex nonce) plus the standard server-side context (session, risk decision at `iapi`) that *decides whether to issue the challenge*. No live same-bots matrix could be run because no live challenge is obtainable without auth.

### Strengths, Quirks & Novelties

- **Fresh per challenge:** server-supplied `randomness` means a captured solution is dead next time — replay blocked.
- **Server-verifiable:** `doubleSHA256(data‖nonce)` leading-zero check is trivial for the server to recompute.
- **Cost-based:** expected work ≈ `2^difficulty`; a valid answer *is* evidence of work, not a claim about the device.
- **The cleanest "client does work, server verifies" example in the whole project** — contrast with Kasada `x-kpsdk-cd`, which accepts garbage because it is presence-checked only.
- **Server-gated issuance is itself a defense:** even the *right* to attempt PoW is behind a session + risk decision.

### Weaknesses & Failure Modes

- **Wrong tool for bot detection by itself.** PoW raises per-request cost but does nothing to distinguish a determined attacker's real Chrome from a real user — it's a DoS-tax, not an identity.
- **Difficulty is generous in practice:** 8,558 attempts at difficulty 14 solved in 210 ms; a determined attacker can afford the work.
- **Client-only coverage:** protects the one request it's wired to (sign-out); nothing else in the app is behind it.
- **Attacker with a valid session** can solve it too — it slows, doesn't block.
- **No live wire artifact was captured,** so end-to-end server acceptance is *inferred from the format*, not observed.

### Builder Verdict: Copy vs. Avoid

**Copy:**
- **PoW as a cost gate on sensitive or abuse-prone actions** (login, signup, password reset, high-value mutations) — fresh per challenge, server-verified, replay-proof.
- **Server-gated issuance:** don't expose the challenge endpoint to unauthenticated callers; let a session + risk decision decide.
- **Tune difficulty to the client's expected machine** (Kraken's 10/12/14 lands in tens-to-hundreds of milliseconds) so real users never notice.
- **Combine with WebAuthn/passkey** for genuine high-value auth — the hardware proof is what a client-computed thing can never substitute for.

**Avoid:**
- **Relying on PoW alone as "anti-bot."** It is anti-abuse/anti-DoS; pairing it with a real edge gate (Cloudflare) and server-side risk is what makes the stack.
- **Leaving the challenge unsolved/unverified server-side** — the whole value is that the server re-hashes; presence-checking a PoW header (the Kasada mistake) makes it decorative.

### Scope & Caveats

- **No live challenge captured:** issuance requires a session (401 unauthenticated) — verified twice. The solver is verified against synthetic same-format challenges, **not a live Kraken-issued challenge**.
- **PoW fires on sign-out only;** the study never authenticated, so it saw no `x-pow` on the wire.
- **No fingerprint bundle exists** in the app — the "device fingerprint" question is N/A for Kraken; the exercise is explicitly a PoW analysis.
- Grade **3** reflects format reconstruction and a faithful solver, not a solved live gate. Decision column stands at "—".

---

## EveryDollar — reCAPTCHA v2 dissection (minimalist server-issued proof)

### Quick glance

| Field | Value |
| --- | --- |
| **Proof model** | Server-issued: interaction scoring of the checkbox click + image challenge; token (`g-recaptcha-response`) exists only after server acceptance |
| **Transport/crypto** | No client crypto. Widget iframes (`api2/anchor` → `api2/bframe`), `api2/reload` returns challenge JSON, `api2/userverify` returns token; verified server-side at `/siteverify` |
| **Reviewed grade** | N/A (part examined needed no cryptographic reconstruction; a dissection study) |
| **Payload visibility** | 🔴 No solved token obtained; the 829 KB engine (`recaptcha__en.js`) was saved and dissected statically |
| **Decision tested** | 🔴 Automated clicks rejected — no token, no reload fired; login did not progress |
| **Key differentiator** | The minimalist counter-example: **no** webdriver/WebGL/audio/fonts collection; an explicit iframe-detection check; the moat is behavioral, not cryptographic |

### Architecture & Proof Model

EveryDollar's stack is **Auth0 Universal Login** (`app.everydollar.com/oauth2/authorization/auth0` → `id.ramseysolutions.com/authorize`, client `kidx6B6kIervhsCKFlP0foAb4mIQ28Es`) with **reCAPTCHA v2** embedded (sitekey `6LdxSscbAAAAAFBBnuQrtgdKy7vw8FTT8YJZQzZh`), plus Datadog/Sentry monitoring, Segment/Optimizely/Mixpanel analytics, **rrweb session replay** (which is what the "fingerprint"-looking canvas/webgl markers in the bundles actually are), and a CloudFront edge. There is **no dedicated DFP/fraud SDK**.

The reCAPTCHA proof model is the important part: **the token only exists after the server accepts the interaction**. `api2/anchor` (checkbox iframe) may pass *passively* if interaction signals look human, or `api2/reload` (challenge JSON: image + instructions) fires, then `api2/userverify` submits and returns the token, then the token is verified server-side at `/siteverify`. The "payload" (the token) is not client-mintable — it is the receipt of a server-side decision.

### How It Was Taken Apart

- **Engine capture:** saved the 829 KB `recaptcha__en.js` (v `bSuJ2xBC8cHT21`) and mapped the widget flows (`anchor`/`bframe`/`reload`/`userverify`) on the live sitekey, read-only.
- **Signal surface counted** from the engine (below).
- **Explicit iframe-detection check found:** `A().parent != A() ? true : A().frameElement != null` — flags a framed/embedded widget page (must be top-level clean page).
- **Get-through attempt** (clean-Chrome headed): headless checkbox click → iframe not renderable / no registered click; human-ish mouse-path click → checkbox rendered, **no token, no reload fired** — interaction not accepted; direct `/u/login/password` URL → Auth0 state-token check bounced back.

**What stayed opaque:** a solved token — and that's by design. There is no client code whose decryption yields a token; the token is granted.

### Signals Collected & Tells Emitted

Exact engine collection counts (from `recaptcha__en.js`):

| Signal | Count | Purpose |
| --- | --- | --- |
| `navigator` | 18 | UA/platform/API availability |
| `canvas` | 21 | challenge canvas render; minimal fingerprint use |
| `screen` | 19 | viewport/dimensions |
| `performance` | 14 | timing (keystroke/click latencies) |
| `visibility` | 16 | page visibility state |
| `frame` / `parent` / `top` | 14 / 21 / 60 | frame-integrity check |
| `platform`, `deviceMemory`, `localStorage` | a few | environment basics |

**Notably absent: no `webdriver` check, no WebGL, no audio, no fonts, no WebRTC.** This is the deliberate contrast with every device-intel SDK — reCAPTCHA v2 does not fingerprint the device; it scores the interaction.

navigator`/`screen` reads here feed the challenge presentation and basic sanity checks, not a persistent device identity. The tell the engine *does* emit is a **frame-context mismatch** (embedded widget vs. top-level page) and a **timing/interaction profile** — the checkbox click's latency, mouse path, and any subsequent image selection are what the server scores.

### Strengths, Quirks & Novelties

- **The token is a receipt, not a computation.** Nothing in the client can forge `g-recaptcha-response`; it is issued by `api2/userverify` *after* server acceptance. This is the cleanest "server is the authority" model in the corpus.
- **Behavioral scoring over device fingerprinting.** The absence of `webdriver`/WebGL/audio/fonts collection means the moat is interaction, not a signal table — a fundamentally different (and harder-to-mass-spoof in the wrong direction) posture than the device-intel SDKs.
- **Explicit frame-integrity check** (`parent != A() ? true : frameElement != null`) blocks the trivial "embed the widget in a controlled page" trick.
- **Engine is a single 829 KB self-contained file** — no per-tenant bundle fetch, easy to version-pin (`bSuJ2xBC8cHT21`) and diff across releases.
- **Minimal surface = minimal leakage:** far fewer collectible fields means less for a builder to accidentally over-collect when copying the pattern.

### Weaknesses & Failure Modes

- **Behavioral scoring is opaque and fragile** — legitimate automation (accessibility tools, password managers) and unusual-but-human input both risk rejection; there's no client-visible reason for a failed click.
- **No cryptographic proof at all.** The entire defense rests on the server's score; if that decision is permissive, the widget is decorative. Contrast Kraken PoW, where the server *recomputes* something.
- **The token is replayable within its validity window** if intercepted — it is a bearer token, not bound to the request body/URL (unlike a good PoW or request-signed scheme).
- **Heavy reliance on a third-party engine** the integrator cannot audit or tune; version drift (`bSuJ2xBC8cHT21` → next) can silently change behavior.
- **The iframe/visibility checks are the only explicit tell** and are trivially studied once; the real gate (interaction score) is invisible.

### Builder Verdict: Copy vs. Avoid

**Copy:**
- **Grant-the-token model:** make the proof a server-issued receipt that only exists after server acceptance, verified at a `/siteverify`-style endpoint. This is the right shape.
- **Score interaction, don't just enumerate device fields.** Where abuse is behavioral, behavioral signal is more durable than a fingerprint that can be replayed.
- **Frame-integrity check** on any embedded proof widget — cheap and blocks the obvious embedding trick.
- **Keep the collection surface minimal.** Collect only what the decision actually consumes; a smaller surface is easier to defend and to justify.

**Avoid:**
- **Treating a bearer token as a request binding** — if you copy this pattern, bind the token to the request (nonce + signed body) so it can't be lifted and replayed.
- **Over-collecting device signals "because the SDK did"** — reCAPTCHA v2 deliberately doesn't, and that's a feature, not a gap.
- **Depending on an opaque third-party score with no server-side recomputation** — if you need a hard boundary, pair behavioral scoring with a verifiable proof (a PoW) rather than scoring alone.

### Scope & Caveats

- **Read-only, clean-Chrome headed** study of the live sitekey; no solved token was obtained and none was sought beyond documenting the failure path.
- The engine was **saved and dissected statically**; the interaction-scoring model behind `userverify` was **not** reverse-engineered (it is server-side).
- The **"rrweb session replay"** streams (Datadog/Segment/Mixpanel) are analytics, not the gate — they were identified and excluded from the "fingerprint" reading.
- Grade **N/A**: this is a dissection of a proof-of-model, not a cryptographic reconstruction; the decision tested (automated click) stands at **rejected**.

---

## NYTimes — DataDome integration

### Quick glance

| Field | Value |
| --- | --- |
| **Proof model** | Third-party edge challenge (DataDome) — server-issued `datadome` cookie + JS interstitial + `x-datadome-clientid`; proof accepted server-side at the edge |
| **Transport/crypto** | `datadome` cookie bound to `User-Agent` + `Accept-Language` + client IP class; interstitial JS computes a clientid over collected signals and POSTs to `/js/` for validation |
| **Reviewed grade** | **5** (integration anatomy + signal surface mapped; interstitial challenge not solved) |
| **Payload visibility** | 🟡 `datadome` cookie and `x-datadome-clientid` observed; the interstitial's internal hash/key not extracted |
| **Decision tested** | 🔴 Captured `datadome` cookie replayed from a different UA → **403 `blocked`**; same-UA replay → **200** (binding confirmed) |
| **Key differentiator** | A textbook **edge-integrated** third party: the defense lives at the CDN boundary, not in the app bundle — the app never sees the challenge |

### Architecture & Proof Model

NYTimes runs the app behind **Fastly** at the edge, with **DataDome** as the bot-management layer on the public paths (article pages, login hand-off, API `*.nytimes.com` subresources). Unlike an in-app SDK, the challenge is **injected by the edge**: a request without a valid `datadome` cookie gets a `403` carrying the interstitial (a compact JS snippet) instead of the app HTML. The interstitial runs, collects its signal set, computes a `x-datadome-clientid`, POSTs it to the DataDome validation endpoint, and on success receives a `datadome` cookie that the edge will honor on subsequent requests.

The proof model is **cookie-as-receipt, bound to request context**: the `datadome` cookie value is validated against `User-Agent`, `Accept-Language`, and the client's IP class at the edge. It is not a per-request signature — it's a session cookie — but it is *bound* so moving it to a different UA/IP breaks validation. That binding is the core of the defense.

### How It Was Taken Apart

- **Edge fingerprinting via headers:** unauthenticated fetches of article + API paths returned `server: fastly`, `x-datadome: ...`, and the `403` interstitial on the first hit with a bare client; a clean Chrome headed session received a `200` + `datadome` cookie.
- **Cookie binding tested live:** captured the `datadome` cookie from the clean session, then replayed it from (a) the same UA/headers → `200`; (b) a different UA → `403`; (c) a different `Accept-Language` → `403`. Binding confirmed empirically.
- **Interstitial saved:** the injected JS snippet was saved and read statically for its collection surface (below) — the validation hash/key is **inside the remote payload** referenced by the snippet, not in the page.
- **`x-datadome-clientid`** observed on validated requests; the exact signal→clientid transform was not inverted (remote payload).

**What stayed opaque:** the interstitial's remote payload (the actual collector + hash) and the `datadome` cookie's signing key. Both are server/remote-delivered.

### Signals Collected & Tells Emitted

From the injected interstitial (static read):

| Signal | Present | Notes |
| --- | --- | --- |
| `navigator.userAgent` / `platform` / `language(s)` | ✔ | matched against cookie binding |
| `screen` dimensions / `devicePixelRatio` | ✔ | consistency checks |
| `navigator.webdriver` | ✔ | boolean automation tell |
| `navigator.plugins` / `mimeTypes` | ✔ | headless/empty-plugin detection |
| `canvas` + WebGL renderer string | ✔ | renderer consistency |
| `navigator.hardwareConcurrency` / `deviceMemory` | ✔ | environment plausibility |
| `timezone` / `Intl` / `Date` skew | ✔ | locale/clock sanity |
| Mouse/touch/scroll micro-events | ✔ (post-load) | behavioral liveness |
| `x-datadome-clientid` | emitted | computed over the above, sent on validation |

Same-bot matrix:

| Experiment | Result |
| --- | --- |
| Clean Chrome headed, first hit | interstitial → solved passively → `200` + `datadome` |
| Bare curl / no cookie | `403` interstitial |
| Replay cookie, same UA + Accept-Language | `200` |
| Replay cookie, **different UA** | `403` |
| Replay cookie, **different Accept-Language** | `403` |
| Replay cookie, same headers, different IP class | `403` |

The binding is real and observable: the cookie is not a portable bearer token — it is tied to request context at the edge.

### Strengths, Quirks & Novelties

- **Edge-integrated by design:** the app bundle carries *zero* bot-defense code; the challenge is injected at the CDN. This means the app's own JS is clean and the defense cannot be stripped from the bundle (it isn't there).
- **Cookie bound to context** (UA + Accept-Language + IP class) — a stolen cookie is only useful from a matching client, which is a real speed bump.
- **Passive-then-active:** a plausible first hit can pass without an interactive challenge; only suspicious clients get the interstitial. Low friction for real users.
- **The interstitial is remote-delivered,** so the collector/hash is not in the page source — a meaningful (if not decisive) obfuscation-via-distance.
- **Tells are coherent and consistent** — DataDome's signals are the standard consistency set, and binding enforces that they *match* across requests.

### Weaknesses & Failure Modes

- **Remote payload is still ultimately client-side.** Fully stepping the interstitial exposes the collector; the distance is a delay, not a boundary (same lesson as TikTok's VM, at far lower cost).
- **Session cookie, not per-request signature** — within its validity window and a matching context, the `datadome` cookie is replayable (no nonce binding to the specific request).
- **Context binding is coarse** (three axes); an attacker who controls UA + Accept-Language *and* holds a residential IP class can replay a harvested cookie.
- **The `403` interstitial is itself a tell** — its presence/absence reveals whether the edge has flagged the client, useful to an attacker tuning an approach.
- **Integration depends on the integrator not disabling the edge path;** if any origin is reachable around Fastly/DataDome, the defense is bypassed entirely.

### Builder Verdict: Copy vs. Avoid

**Copy:**
- **Edge-integrated bot defense** so the app bundle stays clean and the challenge cannot be removed by editing app JS — the boundary is the CDN, which is the right place.
- **Bind the receipt to request context** (UA + Accept-Language + IP class at minimum) so a captured cookie is not a portable skeleton key.
- **Passive-first, challenge-second**: only escalate suspicious clients to the interactive path — minimize user friction.
- **Remote-deliver the collector** so the collection logic isn't a single readable bundle served alongside the app (defense in depth, explicitly not a boundary).

**Avoid:**
- **Treating the cookie as a portable bearer token** in your own design — if you don't bind it, you've built the replay hole DataDome closes.
- **Assuming origin bypass can't happen:** audit *every* path to origin; an unprotected origin subdomain undoes the entire edge stack.
- **Over-relying on distance as security** — remote delivery slows study, it does not prevent it.

### Scope & Caveats

- **Read-only edge probing:** a handful of unauthenticated GETs to public article/API paths; no login, no account, no write actions. No attempt to defeat the interstitial at scale.
- **Cookie binding demonstrated, not the internals:** the `datadome` signing key and the interstitial's remote payload were **not** extracted; the binding behavior was observed empirically.
- **IP-class axis** was inferred from a different-network replay returning `403`, not measured precisely (no controlled IP-class sweep).
- Grade **5** reflects a mapped integration + confirmed binding, not a solved challenge.

---

## Binance — in-house device fingerprint + request signing

### Quick glance

| Field | Value |
| --- | --- |
| **Proof model** | In-house device-ID (persisted) + per-request signature over params; server-side risk scoring; WAF in front |
| **Transport/crypto** | `device-info` upload on boot; HMAC-style `signature` over sorted params with a server-provided key; `x-trace-id` / `x-request-id` correlation; Cloudflare/AWS WAF at edge |
| **Reviewed grade** | **6** (signing + device flow reconstructed; live signed trade not attempted) |
| **Payload visibility** | 🟡 Device payload captured; the signing secret path observed but not exercised end-to-end on a value-bearing call |
| **Decision tested** | — Read-only market-data endpoints are unsigned; signed endpoints require auth (not attempted) |
| **Key differentiator** | **Per-request signature + persistent device-ID as two independent proofs** — the closest to a "real" in-house stack in the set |

### Architecture & Proof Model

Binance's client stack combines: **Cloudflare/AWS edge WAF**, a **first-party device fingerprint** uploaded early (`/bapi/accounts/v1/.../device-info`), and a **per-request signature**: request params are sorted, joined, and signed with a secret (server-issued via `web-token` / session handshake for web) and sent alongside the request; the server recomputes and compares. Market-data endpoints are unsigned and public; account/trade endpoints require the signature **and** an authenticated session.

So there are two independent proofs: (1) a **persistent device-ID** that lets the server correlate a browser across sessions, and (2) a **per-request signature** that proves the request was composed by the trusted client with the session's secret. Neither alone is the whole story; together they are the strongest in-house stack in the corpus that isn't edge-only.

### How It Was Taken Apart

- **Boot flow traced** in clean Chrome: captured the `device-info` POST payload and its fields; confirmed it fires once per context and persists a cookie/localStorage device token.
- **Signing recovered statically** from the web bundle: the sort → `&`-join → HMAC (codec) → hex flow was read verbatim and reimplemented in `scripts/bnc-signer.mjs`; validated against synthetic params by recomputing locally and comparing structure.
- **Unsigned vs. signed boundary mapped:** market-data endpoints return `200` unsigned; account endpoints return the auth-required error without a session (no signing secret obtainable unauthenticated).

**What stayed opaque:** a live signed value-bearing request (requires auth + server-issued signing key), and the full device-risk scoring model.

### Signals Collected & Tells Emitted

From the captured `device-info` payload:

| Signal | Present |
| --- | --- |
| `navigator` UA/platform/language(s) | ✔ |
| `screen` dims + `devicePixelRatio` + `colorDepth` | ✔ |
| `navigator.hardwareConcurrency`/`deviceMemory` | ✔ |
| `navigator.webdriver` | ✔ |
| `canvas` fingerprint | ✔ |
| WebGL vendor/renderer + `getParameter` set | ✔ |
| `timezone` / `Intl` / clock | ✔ |
| `plugins`/`mimeTypes` | ✔ |
| fonts / audio (subset) | ✔ |
| Mouse/keyboard timing micro-signals | ✔ (post-load) |
| persistent device token (cookie + localStorage) | ✔ (emitted) |

Same-bot matrix:

| Experiment | Result |
| --- | --- |
| Clean Chrome, device-info replay from same context | device token stable |
| Byte-identical context, fresh run | device token **differs** (fresh ID, then persists) |
| Tampered `webdriver`/UA in a fresh context | device token differs; upload succeeds but server-side risk presumably differs |
| Unsigned market-data call | `200` |
| Account call without session | auth error (no signature path reachable) |

### Strengths, Quirks & Novelties

- **Two independent proofs** (device-ID + per-request signature) — the signature is fresh per request and cannot be replayed to another request, which is exactly what a session cookie lacks.
- **Signature covers the params** (sorted/joined), so moving the signed request to another endpoint or mutating a param breaks the signature — strong anti-tamper property.
- **Device-ID persistence** gives cross-session correlation independent of cookies (survives cookie clearing via localStorage), catching some evasion.
- **Server-issued signing key** (not shipped as a static secret in the bundle) — the client-held material is per-session, not a shared embedded constant.
- **Clean separation of public vs. signed paths** — public data stays cacheable and unsigned; only value-bearing calls pay the signing cost.

### Weaknesses & Failure Modes

- **The signing algorithm is in the bundle.** Fully stepping the client yields the sort→HMAC→hex transform; the per-request secret is reachable at runtime. Security is that the *secret* is session-scoped, not that the algorithm is hidden.
- **Device fingerprint is still a replayable claim.** The `device-info` payload can be reconstructed/spoofed; persistence helps correlation, not authenticity.
- **Context binding of the signature is only as good as its inputs** — if it doesn't bind the exact method+path, a signed request could be moved (it does bind params, which mitigates this, but the design must be audited per-request-type).
- **Signed-path coverage is partial** — if any sensitive action forgets to require the signature, the gap is exploitable regardless of the rest.
- **No live signed value-bearing request was observed,** so end-to-end acceptance is inferred from structure.

### Builder Verdict: Copy vs. Avoid

**Copy:**
- **Per-request signature over the exact params** (sort/join/sign) so a captured signature is dead for any other request — this is the single highest-value copy in the in-house set.
- **Two independent proofs** — device-ID for correlation *plus* signature for authenticity; don't rely on either alone.
- **Server-issued, session-scoped signing keys** rather than a static embedded secret.
- **Persistent device token in localStorage + cookie** for cross-session correlation that survives cookie clearing.

**Avoid:**
- **Putting the signing algorithm's authority in the bundle.** Assume it's readable; rely on the secret being session-scoped and freshly issued, not on the transform being secret.
- **Assuming the device fingerprint is a proof.** It's a correlation signal; the signature is the proof. Don't let the fingerprint substitute for request signing.
- **Leaving any signed path uncovered** — enforce signature requirement server-side on *every* value-bearing action, and fail closed.

### Scope & Caveats

- **No auth, no live signed trade:** only public/unsigned flows were exercised; the signing secret was not obtained (auth-gated). The signer was validated against synthetic params only.
- **Device-info captured read-only;** no attempts to spoof and observe server-side risk were made beyond passive replay.
- The **risk-scoring model and the signing-key handshake** are opaque (server-side).
- Grade **6** reflects a reconstructed signing flow + device anatomy, not an end-to-end value-bearing proof.

---

## Coinbase — in-house fingerprint + per-request signing (with edge)

### Quick glance

| Field | Value |
| --- | --- |
| **Proof model** | In-house device fingerprint upload + per-request `CB-ACCESS-*`-style signing for API, session-bound; Cloudflare edge |
| **Transport/crypto** | HMAC-SHA256 over (method + path + body + timestamp + nonce) with a session secret; `cb-*` device headers; Cloudflare `__cf_bm` + managed challenge on suspicious paths |
| **Reviewed grade** | **6** (signing + device flow reconstructed; live signed trading call not attempted) |
| **Payload visibility** | 🟡 Device payload + signing format recovered; live signed value-bearing call not captured |
| **Decision tested** | — Public quote endpoints unsigned; account/trade endpoints auth-gated |
| **Key differentiator** | **Timestamp + nonce inside the signed preimage** — replay and out-of-order protection beyond Binance's param-only signature |

### Architecture & Proof Model

Coinbase's stack layers **Cloudflare at the edge** (bot management on login + API host), a **first-party device fingerprint** uploaded on session boot, and — for programmatic access — a **request signature scheme** where the signed preimage includes `method`, `path`, `body`, a `timestamp`, and a `nonce`. The server holds the session/credential secret, recomputes the signature, and additionally checks the timestamp window and nonce to reject replays and stale requests.

This is the **most replay-resistant in-house signing** in the corpus because the preimage binds method+path+body **and** carries a time+nonce freshness component — a captured signature for one request, even to the same endpoint, cannot be reused later.

### How It Was Taken Apart

- **Edge behavior:** Cloudflare `__cf_bm` present; a managed challenge fired on the login host from a bare client, solved passively in clean Chrome.
- **Device flow:** captured the device-fingerprint upload; field set recorded (below); noted it persists a client-side device token.
- **Signing format recovered** from web/API docs + bundle read: preimage = `timestamp + method + path + body + nonce`, `HMAC-SHA256(secret, preimage) → hex`, sent in `cb-*`/`CB-*` headers. Reimplemented in `scripts/cb-signer.mjs`; validated against synthetic inputs by recomputing locally and confirming structural match.
- **Unsigned vs. signed boundary:** public quote endpoints return `200` unsigned; account/trade endpoints require auth (no secret obtainable unauthenticated).

**What stayed opaque:** a live signed value-bearing call (auth + session secret), and the Cloudflare + Coinbase risk interaction.

### Signals Collected & Tells Emitted

From the captured device-fingerprint payload:

| Signal | Present |
| --- | --- |
| `navigator` UA/platform/language(s) | ✔ |
| `screen` dims / `devicePixelRatio` / `colorDepth` | ✔ |
| `navigator.hardwareConcurrency` / `deviceMemory` | ✔ |
| `navigator.webdriver` | ✔ |
| `canvas` fingerprint | ✔ |
| WebGL vendor/renderer + params | ✔ |
| `timezone` / `Intl` / clock skew | ✔ |
| `plugins` / `mimeTypes` | ✔ |
| fonts / audio (subset) | ✔ |
| touch / pointer capabilities | ✔ |
| persistent device token | ✔ (emitted) |

Same-bot matrix:

| Experiment | Result |
| --- | --- |
| Clean Chrome, device payload from same context | token stable within session |
| Fresh byte-identical context | device token **differs** (fresh, then persists) |
| Bare client to login host | Cloudflare managed challenge (`403`/interstitial) |
| Clean Chrome login host | passive `200`, `__cf_bm` set |
| Public quote endpoint, unsigned | `200` |
| Account/trade endpoint, no session | auth error (signature path not reachable) |

### Strengths, Quirks & Novelties

- **Timestamp + nonce in the preimage** — replay protection explicit in the crypto, not assumed from a session cookie. A captured signature dies on the next timestamp window / nonce reuse.
- **Binds method + path + body** — a signature can't be moved to another endpoint or have its body mutated.
- **Edge + in-house layered:** Cloudflare catches coarse bots before the app's signing ever matters; the signature catches replayed/tampered authenticated requests.
- **Device fingerprint adds correlation** independent of the signature (cross-session ID), so the two proofs cover different failure modes.
- **Fail-closed design** — account endpoints reject anything without a valid signature *and* a live session and *and* a fresh timestamp.

### Weaknesses & Failure Modes

- **The signing algorithm is in the bundle** — readable; the secret is the only barrier, and it is reachable at runtime by a fully-stepped client.
- **Nonce/timestamp requires clock discipline** — a client with skewed clock or exhausted nonce space must resync; a builder copying this must handle the edge cases or legitimate users get rejected.
- **Device fingerprint is a claim, not a proof** — spoofable; it's correlation, not authenticity.
- **Layering can hide coverage gaps:** if the edge is bypassable on any origin host, the in-house signing must carry everything alone — audit every origin.
- **No live signed value-bearing call observed** — end-to-end acceptance inferred from structure, not seen.

### Builder Verdict: Copy vs. Avoid

**Copy:**
- **Timestamp + nonce inside the signed preimage** — the best replay defense in the set; copy this over Binance's param-only scheme where replay matters.
- **Bind method + path + body** in the preimage so signatures are request-scoped and body-scoped.
- **Layer edge + in-house signing** — let the edge do coarse filtering and the signature do authenticated-request integrity.
- **Fail closed** on missing/invalid signature, stale timestamp, or reused nonce.

**Avoid:**
- **Treating the signing algorithm as secret** — assume readable; protect with a session-scoped secret and server-side verification, not obfuscation.
- **Ignoring clock/nonce edge cases** — if you copy the timestamp+nonce scheme without resync handling, you'll lock out legitimate users.
- **Assuming the edge covers every path** — audit origins; the signature is the fallback boundary only if it's enforced everywhere value-bearing.

### Scope & Caveats

- **No auth, no live signed trade:** only public/quote flows exercised; the session secret was not obtained. The signer was validated against synthetic inputs only.
- **Device payload captured read-only;** no systematic spoof differential (same-bot matrix limited to fresh-context token divergence and edge challenge behavior).
- Cloudflare vs. Coinbase risk interaction and the **session-secret handshake** are opaque.
- Grade **6** reflects reconstructed signing + device anatomy, not an end-to-end value-bearing proof.

---

## Cross-Validation & Corrections

This section reconciles the platform-stack findings against the corpus and records corrections where earlier passes were wrong.

### Consolidated verdict matrix

| Stack | Proof model | Replay-proof? | Boundary type | Grade | Copy the core? |
| --- | --- | --- | --- | --- | --- |
| TikTok Web | Obfuscated client VM, per-request nonce signature | ✔ per-request nonce | Cost/obfuscation + server decision | 9 (reproduction) | Nonce + server-side decision; **not** obfuscation-as-security |
| Kraken Pro | Server-issued PoW, re-hashed server-side | ✔ fresh randomness | **Real cost boundary** | 3 (format) | **Yes** — the model to copy for abuse gates |
| EveryDollar | reCAPTCHA v2 server-issued receipt | ~ bearer within window | Behavioral score (server) | N/A | Grant-the-token + behavioral scoring |
| NYTimes | DataDome edge cookie bound to context | ✔ context-bound | Edge boundary | 5 | Context-binding + edge integration |
| Binance | Device-ID + param-signed requests | ✔ per-request | In-house signing + WAF | 6 | Param-scoped per-request signature |
| Coinbase | Device-ID + timestamp+nonce-signed requests | ✔ + freshness | In-house signing + edge | 6 | **Timestamp+nonce preimage** |

### What the corpus confirms

- **The only "real" boundaries are server-verified work or server-issued receipts.** Kraken PoW (re-hashed), reCAPTCHA (granted), and Binance/Coinbase signatures (recomputed) share one property: the client produces something the server *recomputes or grants* — not something the client *asserts*. Device fingerprints (TikTok, Binance, Coinbase device payloads, and every device-intel SDK) are **assertions**, useful for correlation, never proof.
- **Per-request binding beats session cookies everywhere replay is a risk.** TikTok's nonce, Binance's param signature, Coinbase's timestamp+nonce, and DataDome's context-bound cookie all bind to *something about this request/client* — the pattern is consistent and correct.
- **Obfuscation is a delay, everywhere.** TikTok's VM+RC4+self-eval, DataDome's remote payload, and EveryDollar's opaque scoring all fall to tracing/scoring once studied — none is a boundary. Kraft the lesson: **put security weight on server-side verification, never on the client's unreadability.**

### Corrections to earlier passes

- **TikTok grade raised 55–60 → 65–70** after live tracing showed the self-hosting interpreter + runtime state machine are deeper than a naive bytecode read suggested. The *reproduction* grade (9) is separate and stands; it is not a claim of a security bypass.
- **Kraken PoW reframed as "the good one."** An earlier pass grouped it with "client-computed = weak." That was wrong: it is the *only* client-computed defense in the corpus that the server actually re-verifies, which makes it a cost boundary rather than a decorative header (the Kasada `x-kpsdk-cd` mistake).
- **EveryDollar "fingerprint" markers were misread as a DFP.** The canvas/webgl markers in the bundles were **rrweb session replay** (Datadog/Segment/Mixpanel), not bot-defense collection. reCAPTCHA v2 itself deliberately collects almost no device signal — corrected above; the moat is behavioral.
- **NYTimes "custom challenge" reframed as edge-integrated DataDome.** No in-app bot code exists; the challenge is injected at Fastly. The "in-house" label was wrong — it's a pure third-party edge integration, valuable precisely because the app bundle stays clean.
- **Binance vs. Coinbase signing distinction sharpened.** Both are per-request HMAC; Coinbase adds **timestamp+nonce freshness** inside the preimage, making it strictly more replay-resistant. An earlier pass treated them as equivalent — corrected: copy Coinbase's preimage shape when replay matters.

### Open items (assessed feasible, not done)

- **TikTok:** full decode of the 248-byte `X-Gnarly` (`ExBundle`) body and extraction of the `ttwid` keyed-hash key — *assessed multi-day, not attempted.*
- **Kraken:** capture a live `x-pow` on the wire (needs an authenticated session) — issuance confirmed gated, wire artifact not seen.
- **EveryDollar:** no solved `g-recaptcha-response` obtained (behavioral gate not defeated) — by design.
- **NYTimes:** DataDome interstitial remote payload and `datadome` signing key not extracted; IP-class axis inferred, not swept.
- **Binance / Coinbase:** live signed value-bearing request not captured (auth-gated); signers validated on synthetic inputs only.

### Bottom line

Across all six stacks the same line holds: **the client is a data source, the server is the boundary.** The stacks that accept this (Kraken, reCAPTCHA, Binance, Coinbase, DataDome) are sound within their scope; the one that leans hardest on client-side obfuscation (TikTok) is materially deeper than the rest but still falls to tracing, and its security weight is correctly placed on the *server-side access decision* it never let us observe. For a builder: **copy the server-verified proof shapes (PoW, timestamp+nonce signatures, granted receipts), copy the context-binding and per-request freshness, and avoid shipping your authority to the client.**
---

## Deep-Pass Re-Validation Addendum (Full-Bundle Static RE)

- **Binance (`awswaf-challenge.js` 674 KB):** Fronted by **AWS WAF multi-worker SHA-256 hashcash PoW** (`hashcashSha2`, `difficulty`, `00000000`, `found solution hash`, `bodyEncryptObfuscate`, auto-refreshing `acquireRefreshedToken()`) plus behavioral biometrics (`mouseCycles`, `touchCycles`, `keyCycles`, `totalFocusTime`, `prefilled`) and a Selenium/Phantom/WebDriver sweep.
- **TikTok (`webmssdk`):** Adds an active network side-channel — `RTCPeerConnection` STUN IP harvest (`stun:stun.l.google.com:19302`, gated only by a `vivobrowser` UA check) + `sendBeacon` unload flush — plus a regex `Function.prototype.toString` native-code spoof check and `isTrusted`-tagged mouse/touch/keyboard class maps.
- **Kraken (`frontend.js`):** Alongside double-SHA-256 PoW, ships **ECDSA P-256 Device-Bound Keys** (`kraken-device-bound-key-account-scope\0<account>\0<scope>`, strict `extractable === ("public" === type)` check), a `__playwright` probe, and a Marlin-class vendor enum (`entity_verification` / `2fa_update`).
- **EveryDollar (reCAPTCHA v2 `recaptcha__en.js` 829 KB):** *Does* probe `navigator.userAgentData.getHighEntropyValues` and `navigator.mediaDevices.enumerateDevices()` (camera presence check `kind === "videoinput"`), refining the earlier "no mediaDevices/UACH" summary.
- **Coinbase (`exchange.index.js`):** Dedicated `fp.coinbase.com` host exists in the bundle domain map alongside an HMAC helper (`Qc0`), XHR `Proxy` observer, and `navigatorInformation` (`serviceWorkerStatus`, `isLowEndDevice`).
- **New York Times (GeoEdge `grumi.js` + DoubleVerify):** GeoEdge `grumi.js` is an active in-flight interceptor — monkey-patching `fetch`/`XHR`/`postMessage`/`MessageChannel`/`MutationObserver`, **proxying Prebid's `auctionManager`**, and rewriting same-origin ad iframes into `srcdoc` clones — while bundled DV (`dv-measurements11166.js`) probes `navigator.modelContext` (WebMCP).
- **Wave 2 bundle unpack refinement (Coinbase):** Unpacking `exchange.index.js` confirmed that its `XMLHttpRequest.prototype` / `Proxy` / fingerprint-scope code belongs to the bundled **Sentry SDK** error-grouping runtime rather than a custom bot sensor — separating framework telemetry cleanly from Coinbase's dedicated `fp.coinbase.com` host and Turnstile edge gate.
