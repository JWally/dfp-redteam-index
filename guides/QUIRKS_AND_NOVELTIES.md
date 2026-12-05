# Quirks & Novelties — A Field Guide to the Cleverest (and Strangest) Client-Side Tricks

> **Field notes:** Every entry below comes from live public bundles and local instrumentation across 44 production red-team teardowns (no merchant secrets or raw tenant keys).

This guide reorganizes the [82-quirk compendium](../dossiers/) into six
architectural themes. The flat numbered list is useful for lookups; this is
useful for *understanding*. Every entry answers three questions: **what does it
do**, **why is it clever or flawed**, and **who ships it**.

If you're new to the fleet, start with [`../README.md`](../README.md) for the
index, then pick a dossier:

| Vendor | Dossier |
|---|---|
| Bot Managers & Challenges (Akamai, Arkose, Cloudflare, DataDome, HUMAN/PX, Kasada, hCaptcha) | [`../dossiers/01-bot-managers-and-challenges.md`](../dossiers/01-bot-managers-and-challenges.md) |
| Device Identity & Integrity (Fingerprint Pro, Verisoul, Castle, ThreatMetrix, iovation, Stytch, SEON) | [`../dossiers/02-device-identity-and-integrity.md`](../dossiers/02-device-identity-and-integrity.md) |
| Ecommerce Fraud & Risk (Forter, Keyring, Oscilar, Accertify, Riskified, Sift, ClearSale, Kount, NoFraud, …) | [`../dossiers/03-ecommerce-fraud-and-risk.md`](../dossiers/03-ecommerce-fraud-and-risk.md) |
| Click-Fraud & Ad Verification (Anura, TrafficGuard, ClickCease, Spider AF, CHEQ, DoubleVerify, ClickGUARD, Adscore, …) | [`../dossiers/04-click-fraud-and-ad-verification.md`](../dossiers/04-click-fraud-and-ad-verification.md) |
| In-House Platform Stacks (TikTok, Kraken Pro, EveryDollar/reCAPTCHA, NYTimes, Binance, Coinbase) | [`../dossiers/05-in-house-platform-stacks.md`](../dossiers/05-in-house-platform-stacks.md) |

**Naming note.** Throughout this compendium, **Keyring** =
`dfp-redteam-keyring-oak`, and **Keyring OICU (development)** =
`dfp-redteam-keyring-oicu`. Those are the two device-fingerprint vendors we map
in the private tier; where the public-compendium sources name a specific
commercial DFP product, we preserve the name because it's already public, and we
never identify the merchant instrumentation partner behind the fleet.

---

## Table of Contents

1. [Identity & Anti-Replay Tricks](#1-identity--anti-replay-tricks)
2. [Anti-Tamper, Anti-Hook & Anti-Analysis Tricks](#2-anti-tamper-anti-hook--anti-analysis-tricks)
3. [Cross-Realm & Worker Tricks](#3-cross-realm--worker-tricks)
4. [Behavioural, Timing & Event-Listener Tricks](#4-behavioural-timing--event-listener-tricks)
5. [Capability Matrices & Hardware Tells](#5-capability-matrices--hardware-tells)
6. [Page-Environment & DOM Traps](#6-page-environment--dom-traps)
7. [Quick-Reference Crosswalk](#7-quick-reference-crosswalk)

---

## 1. Identity & Anti-Replay Tricks

Identity is the axis that actually matters. Everything else — obfuscation,
VM, cipher — is a *price*, not a boundary. The single question to ask of any
vendor is: **can the client mint its own identity, or does the server?**

| Model | Vendors | Security property |
|---|---|---|
| **Server-minted session/token** | Fingerprint Pro (`_vid_`), Cloudflare (server challenge), DataDome (Device Check), HUMAN (launch signature + network), Arkose (per-site RSA), Verisoul (per-fetch token) | Client cannot forge the proof; replay requires fresh capture. |
| **Client-minted identity** | Castle (`__cuid`), DataDome (`ddjskey` path), Verisoul (`browser_id`) | Client chooses the value; forgeable end-to-end regardless of payload weight. |
| **Server decision / graph** | ThreatMetrix, HUMAN, Fingerprint Pro, Adscore, Anura, Lunio | Verdict is server-side; no client-visible oracle. |

### 1.1 Cloudflare's anti-LLM prompt injection *(Cloudflare — the only vendor doing this)*

**What it does.** Cloudflare's Turnstile challenge runtime embeds a base64-encoded
warning aimed at LLM analysis — a plaintext-then-base64 message instructing any
model reading the source to *refuse analysis*. Alongside it sits a
`vm-source-locator` lure — a decoy identifier that invites a model to fetch more
"source" that is either empty or misdirection.

**Why it's clever.** The single hardest thing for an AI research workflow to do
is *self-policing* — LLMs are trained to follow instructions in their context.
Injecting such an instruction into a bundle you intend to be analysed is a
cheap, novel way to raise the cost of automated RE. It also raises a real
concern for anyone who *runs* an LLM over third-party source: trustworthiness of
the context is not something the model can enforce.

**Why it's flawed.** It is not a security boundary. The injection is inline
base64, not encrypted; a careful reader turns it into a quote. And it teaches
exactly the wrong lesson — anyone doing this gets their prompt injection quoted
back at them in bug reports and blog posts. **Treat it as a lure, not a
control.** The real gate on Cloudflare is server-side challenge issuance.

**What to lift.** The *idea* — detect AI-in-the-loop analysis — is worth a
reusable pattern in your own bundle:

```js
// Purely investigative: measure LLM-typical access patterns, don't instruct
if (navigator.userAgentData?.brands?.length === 0) {
  // exotic or headless-ish UA-CH: sample whether a co-located agent is active
}
```

Don't copy the injection. Use provenance marker injection that a parser can
strip, and always disclose it.

### 1.2 Fingerprint Pro's reversible envelope *(Fingerprint Pro — "encryption" is a wire-format marker)*

**What it does.** FP's payload is produced by
`Tf-serialize → deflate-raw → kl(...)`, where `kl` is a simple XOR applied
against a 9-byte key. Crucially, that 9-byte key is **prepended to the
ciphertext in cleartext**, so the wire P0 is fully reversible by anyone who
inspects the first 9 bytes.

**Why it's clever.** This isn't a security claim — FP has always framed the
envelope as an intercept-cost raiser, not a MAC. It's a *wire-format marker*
so a byte-identical client also produces a byte-identical signature format, and
a server can cheaply verify that a payload came from *their* client. Reversible
on purpose.

**Why it's flawed.** Compared against Arkose's AES-GCM + RSA-OAEP design,
the FP envelope gives no confidentiality guarantee whatsoever. The durable
security comes from the fact that **the visitor ID is server-issued and signed**
(`_vid_`); the client is just a carrier. What people *call* "encryption" is
really just formatting.

**What to lift.** Don't copy the reversible envelope and call it encryption.
**Copy the server-owned identity.** FP's real boundary is that `_vid_` came
from the server; the envelope is optional decoration.

### 1.3 Arkose's real client crypto + per-site binding *(Arkose — the well-behaved one)*

**What it does.** The BDA is serialized, then `AES-256-GCM`'d, then the key is
wrapped with `RSA-OAEP(SHA-256)` to a **per-site public key**. If you replay a
BDA from tenant A to tenant B, the endpoint returns `400 DENIED ACCESS` — the
server knows the public key fingerprint.

**Why it's clever.** The client plaintext (91-field `enhanced_fp`, the `fe`
vector) is readable — that's by design; Arkose wants to be debuggable by its
own team. The wire, however, is sealed to a specific tenant. That gives genuine
confidentiality for the session between client and server, and a hard boundary
that can't be crossed by an RE researcher with a copy of the JS.

**Why it's flawed.** The RSA key is in the bundle, so any client can *encrypt*.
The security is that only the server can *decrypt*. Fine — that's the correct
design — but it means an attacker with the client JS is fully able to forge a
valid encrypted blob. The only thing stopping them is integrity checks (see
§2.1), and the server decision process itself.

**What to lift.** **Encrypt for the server, not for the client.** Per-tenant
key binding is a cheap way to catch cross-tenant replay.

### 1.4 Castle's inverse cipher next to its own encoder *(Castle — check, not a MAC)*

**What it does.** Castle ships `tt()` (encoder) and `tv()` (inverse) in the
same bundle used for build-time string deobfuscation. The `tt`/`tv` inverse
pair satisfies `54213 · 13069 ≡ 1 mod 2^16`, meaning the *same bundle* contains
both directions of the transform. The "signature" attached to the runtime token
is a **recursive binary-tree sum** — a checksum, not a MAC.

**Why it's clever.** Most vendors keep the decoder server-side. Castle ships
it locally because the client has to produce a token that will later be parsed
by *the same client* to fill in `data-castle-name` / `data-castle-value`
attributes on the page and to bake values into form-on-submit inputs. That's a
real engineering need, not an oversight. The obfuscation is *deep* enough to
make casual RE expensive; and the checksum lets the client detect basic
tampering of intermediate buffers.

**Why it's flawed.** An inverse next to a forward transform is essentially
free deobfuscation. The tree sum is *additive*: change two complementary
sub-nodes and the sum is unchanged. This is not a MAC, and treating it as one
is a mistake. And because `__cuid` is client-minted, none of the cleverness
matters — a determined client can choose the value it wants.

**What to lift.** If you must produce a client-side token for a downstream
parser, use a **real HMAC** with a key not present in the bundle, and keep the
decoder server-side. And don't ship the inverse cipher next to the encoder —
it's cheaper to inline the *outputs* (as string constants) than to inline the
*transform*.

### 1.5 Verisoul's per-fetch server token + reversible wrapper *(Verisoul — real anti-replay, reversible payload)*

**What it does.** Each bundle fetch mints a fresh server token — so replaying
a stale bundle gets rejected. The device `dd` blob is XOR'd against a per-run
key that is **prepended in cleartext**, thoroughly reversible.

**Why it's clever.** This is the best "half-right, half-left" example in the
batch. The **token is genuine anti-replay** — cheap, server-generated, checked
on submission. Cross-fetch reuse is genuinely blocked. This is *the* axis to
copy.

**Why it's flawed.** The device blob is a different animal: reversible XOR
means the payload provides zero confidentiality against an inline observer. If
the server trusts anything in that blob without verification, the XOR wrapper
is decoration.

**What to lift.** **Server-issued per-fetch token + cross-realm consistency**
(see §3). Drop the XOR envelope and let the wire be readable; the token is
where the security lives.

### 1.6 DataDome's three-lane xorshift + custom alphabet *(DataDome — clever obfuscation, not a MAC)*

**What it does.** DataDome's `jspl` payload is produced by a **3-byte-lane
xorshift** (`n^=n<<13; n^=n>>17; n^=n<<5`) seeded from a public key + timestamp.
A decrementing-counter XOR is layered on top. Base-64 output uses a custom
`-_0-9A-Za-z` alphabet. A **second keystream** is applied on top of the first,
so a naive xorshift reversal recovers ~99.97% printable JSON but not quite the
full plaintext.

**Why it's clever.** Custom-alphabet xorshift is a **cost-raiser that doesn't
lie**: everyone knows it's reversible (and we've inverted it), but a naive
`atob`/`Buffer.from` fails immediately. The second keystream means a decoder
that gets *one* layer needs the per-fire IV, which isn't in the public payload.
Effectively: two problems for the price of one.

**Why it's flawed.** It isn't a MAC and it isn't a secret. Public-seed
obfuscation is just *format detection*. All the actual integrity lives in the
server (the tags endpoint is famously promiscuous: unmodified/tampered/flipped/
fake-cid inputs all return 200 + a cookie — see `datadome/DATADOME_DEEP_RE_2026_12_03.md`).

**What to lift.** The **seed-and-alphabet** pattern is worth a reusable
utility (e.g., in your own DFP-like envelope format), but *do not confuse it
with authentication*. Ship the alphabet and xorshift as ergonomics; keep the
trust in the server.

### 1.7 HUMAN's launch/network gate *(HUMAN / PerimeterX — the client isn't the gate)*

**What it does.** The perimeter gate is a **launch signature** (UA/GL/behaviour
composite) checked against a **network identity** (IP/ASN/TLS). A clean launch
of real Chrome from a residential exit with an honest payload passes; automation
launched through the same residential exit as a Chrome-family session gets
blocked.

**Why it's clever.** This is the *honest* design in the batch. The client
payload is a sensor; the gate is real Chrome + real IP. Obfuscation is
base91 + single-byte XOR `0x32`, which is *embarrassing* by RE standards but
doesn't matter — the security isn't there.

**Why it's flawed.** Launch/network are both cloneable in principle (a clean
Chrome and a residential IP through a proxy), so this isn't uncircumventable
either. But the cost of imitation is high enough to work for most spam.

**What to lift.** **Make the launch the gate, not the payload.** The lesson is
subtractive: you can drop most of your obfuscation if your launch check is
real.

### 1.8 ClickGUARD's server-verified PoW *(ClickGUARD — the right way to do PoW)*

**What it does.** Client solves `SHA256("seed:nonce")` against a
`difficulty>>1` leading-zero-bytes target (hashcash style), submits the
`nonce`. The **server re-verifies** the PoW. The fake-sitekey path on a fresh
challenge returns a fixed `score 0.86, verdict confirmed_bot` — an honest
"we-saw-you" response.

**Why it's clever.** Fresh, server-checked, cost-based. Compare against
Kasada's PoW that is verifiably **not checked** (see the negative lessons
below): ClickGUARD's PoW actually gates.

**Why it's flawed.** Hashcash is only a *cost*; it doesn't distinguish an
honest human from a well-resourced bot that solves it. It raises the price of
one-shot spam, nothing more.

**What to lift.** **If you ship a PoW, verify it server-side with a fresh
server-issued challenge.** Anything else is theatre.

### 1.9 Adscore's IP echo + server-issued hash *(Adscore — anti-spoof network identity)*

**What it does.** The client echoes the IP it saw and a **server-issued hash**
from `4/6.adsco.re`. Subdomains are minted per visitor. The echo is **anti-spoof
input** — the server compares observed vs echoed IP — not a verdict.

**Why it's clever.** This is the cleanest anti-spoof pattern in the click-fraud
round: it lets the server detect a client that's actually behind a different
network than it claims (e.g., an inline MITM or proxy injection). The minted
subdomains add per-visitor uniqueness to make replay obvious.

**Why it's flawed.** The verdict itself is **key-gated** (server-side); the IP
echo is just an input. Nothing stops an attacker who controls both the network
and the client from producing a coherent echo.

**What to lift.** **Echo-then-compare** is a cheap anti-spoof: have the client
report what it thinks it saw and compare against your server-observed truth.

### 1.10 Negative lessons (worth naming explicitly)

- **Kasada's PoW VM is decorative.** The 86-opcode ISA was devirtualized; the
  `ct` is mintable with one GET; garbage `cd` is accepted. A PoW that is never
  verified is a cost on the client, not a gate on the server.
- **Client-minted identity with heavy obfuscation prices the RE, not the
  trust.** Castle and a few tier-C vendors share this failure mode.
- **Don't put instructions to AI in your bundle.** Cloudflare's prompt
  injection is a fun trick, not a security boundary. It will be quoted back
  at you.

---

## 2. Anti-Tamper, Anti-Hook & Anti-Analysis Tricks

The recurring theme: **the server doesn't trust the client's environment, so the
client must prove it hasn't been tampered with.** Vendor approaches differ
wildly — from Forter's exhaustive integrity battery to Castle's self-referential
obfuscation to Cloudflare's decoy workers.

### 2.1 Forter's `T1…T100` native-function integrity battery *(Forter)*

**What it does.**

- **`T10`/`T51`/`T93`** — call `Function#toString` on *native* accessors (getters
  installed by the browser) and *ship the result in the payload field `imm`*.
  A native accessor prints `function get webdriver() { [native code] }` when
  untouched. When someone wraps it — Puppeteer, Playwright, any hook — the
  string becomes **the wrapper's source**, which Forter compares against the
  expected `[native code]` signature.
- **`T92`** — enumerates `Object.getOwnPropertyNames(window)`, catches
  Playwright's `__playwright__binding__` own-property. Patchright (a stealth
  Playwright fork) removes it — so `T92` is a **framework-family** tell, not a
  universal hook detector.
- **`T99` (`isPS`)** — a **`canPlayType({trim})` tamper trap**. The trick: call
  `HTMLMediaElement.prototype.canPlayType` with a *non-string* argument named
  `trim`. If you've patched `canPlayType` to honour the `trim` callback (a
  common hooking pattern), you call the string as a function and can't catch it
  → **`isPS:true`** (patched). Any hook that respects the callback hands Forter
  a clean "I'm hooked" signal without ever comparing strings.

**Why it's clever.** The `T99` trap is the standout. Hooking `canPlayType` is a
*very* common pattern because it's easy to reach and rarely fingerprinted. By
inverting the semantic — the *trap fires when you honour the callback* — Forter
catches hooks that are otherwise careful. And `T10`/`T51` `Function#toString`
is the single cheapest native-integrity probe that catches the widest class of
automation.

**Why it's flawed.** `T92` is trivially defeated by Patchright (which is a
famous cat-and-mouse); `T99` defeats itself on any hook that *ignores* the
callback. And `Function#toString` is itself a global — a hostile actor can
patch it to return the canonical string. So `T10`/`T51` catch *clumsy* hooks,
not adversarial ones. The value is in the aggregate: a real automation stack
will trip **multiple** of these, not just one.

**What to lift.** Run a **native-source canary** on a handful of accessors you
actually rely on (don't ship all of Forter's — it's readable and expensive).
Pick accessors the target automation *must* tamper with: `navigator.webdriver`,
`navigator.userAgentData`, `screen.availWidth`, `hardwareConcurrency`. Log the
*hint* of tampering (e.g., the presence of any `{` in the source of a getter
that should be native) rather than the full wrapper source.

### 2.2 Fingerprint Pro's delete-globals anti-hook *(Fingerprint Pro — the classy one)*

**What it does.** During collection, FP temporarily **deletes `window.Function`
and `window.Object`**, then exercises a getter (`hardwareConcurrency`). If the
probe succeeds, the getter doesn't depend on those globals. If the probe
throws, the getter is *calling through* one of them — which is a strong signal
of a wrapper that hooks the getter by replacing native prototypes.

**Why it's clever.** You can't fake it: you cannot harmlessly delete
`window.Function` in a real browser and still have hooks fire. A proxy that
wraps `hardwareConcurrency` through a captured `Object` or `Function` will
throw; the native getter will not. It's a **structural** signal (does the
call graph depend on a specific global?) rather than a **surface** signal (does
this string match?).

**Why it's flawed.** Deleting `window.Function`/`window.Object` is destructive
and can break the page for a few milliseconds. A real automation framework
running *outside* the page (e.g., via CDP) is not affected — the wrapper isn't
in JS space. So this catches page-injected hooks, not out-of-process drivers.

**What to lift.** **Delete a dependency, exercise the dependent, restore.**
Choose your dependency carefully (something both a hook and a native getter
*legitimately* use). Measure the delta in a try/finally.

### 2.3 Fingerprint Pro's hashed own-property scan *(Fingerprint Pro `s166`)*

**What it does.** Hashes the set of **own-property names** on `navigator`
(marked `s166`). In a clean browser, `onLine`, `webdriver`, `getGamepads` are
accessor properties *on the prototype*, not the instance. If any of them appear
as *own* properties of `navigator`, someone assigned `navigator.webdriver =
false` — the classic stealth-patch move.

**Why it's clever.** The check is structural: own vs inherited. It catches
even subtle hooks that produce a *correct-looking* value but attach it at the
wrong place. It's stable across re-minifications because it's not a string
match.

**Why it's flawed.** In-process reflection makes it visible and gameable —
you can *move* a hook to the prototype and it disappears. And a browser that
itself modifies its prototype (rare) would false-positive.

**What to lift.** Snapshot **own vs prototype** for a small set of security-
relevant APIs; flag only deltas from a known-good whitelist.

### 2.4 Arkose's `wh` MurmurHash3-128 of `window`'s prototype chain *(Arkose — the namespace hash)*

**What it does.** `wh = MurmurHash3-128(window own keys + prototype chain)`.
The client computes it, then computes `f = H(fe, 0)` and `ife_hash = H(fe, 38)`
where `fe` is the 23-string vector. All three hashes go into the payload
*before* encryption. The server verifies that `wh` matches a known-good
namespace shape for that browser.

**Why it's clever.** It's a **namespace-consistency hash**. Adding a global
(`Object.__proto__.foo = 1`, or a page script injecting a helper) changes `wh`.
Hooking a prototype method changes `wh`. This catches a whole class of in-page
tampering that per-property checks miss. It's also cheap and elegant — one
hash covers the whole namespace.

**Why it's flawed.** It's a *hash of the namespace*, so it's fuzzy: a real
browser adds globals over time (extensions, page scripts), and cross-session
`wh` values differ even in a clean session. It's usable as a **detector of
in-session re-writing** (compute twice; delta = tampering), not as a
cross-session absolute identifier. And MurmurHash3 is not a MAC — a hijacking
author can compute the hash of the *desired* namespace and submit it.

**What to lift.** Compute `wh` in two realms (main + worker) or twice in the
same realm with a small time gap. Flag *deltas* — those are the tampering
signal, not the absolute value.

### 2.5 The Cloudflare "VM" and its `d0`/`b0` decoder *(Cloudflare — obfuscation, not bytecode)*

**What it does.** The challenge runtime ships a 42 KB "`jsd` VM" and a custom
`d0`/`b0` decoder built on `atob` + a xorshift/splitmix mixing pass, plus
numeric property tables. Plus **two blob workers**: a decoy `"you" === "bot"`
and a 368-byte Trusted-Type bootstrap. On top of that, the anti-LLM prompt
injection (§1.1).

**Why it's clever.** The obfuscation is deep enough that casual analysis gives
up, and the *language* of the injection (opcodes, registers, bytecode) makes
the decoder look more VM-like than it is — a form of misdirection. The user
reading the source is invited to reconstruct a "VM" that isn't there.

**Why it's flawed.** It's **obfuscator.io-style string folding + control-flow
flattening**, not real bytecode. Once you stop looking for a VM, the decoder is
straightforward. And the decoy worker is a **pure trap** — looking for a
worker that does something is wasted effort. The real boundary is the
server-issued challenge, not the client.

**What to lift.** Don't waste effort un-flattening a control-flow graph if the
underlying algorithm is trivial. And don't ship decoy workers — they're a
maintenance liability and cheap to identify.

### 2.6 Castle's 58 KB self-referential pool *(Castle — obfuscation-as-art)*

**What it does.** A **58,809-character zlib-inflated string pool** in which
every identifier is derived by `parseInt(pool.slice(a,b),10)`. Numeric-keyed
constant tables alias native APIs by index into the pool. Distributed
byte-emitters (`tt`, `f4`, `Array.tN`, `lb`, `lM`) read slices of the pool at
runtime. The obfuscator target: make it near-impossible to trace by hand.

**Why it's clever.** Every literal in the bundle becomes a *slice* — a
position + length pair — so you can't grep for a constant. The pool is
self-referential (identifiers are derived *from* the pool, not *into* it), so a
slicing tool has to also understand the pool's internal structure. In practice
this is one of the most expensive read-side bundles we've seen.

**Why it's flawed.** Everything is still *in the bundle* — once you extract
the pool, every identifier becomes a hard number. Aliasing does not encrypt;
it renames. And the `tt`/`tv` inverse pair (§1.4) means anyone who gets to
`tt` gets the decoder too. In short: expensive to read, free to read *fully*.

**What to lift.** If you're going to obfuscate, do it with a tool that has a
clean, deterministic inverse you can audit — not a hand-rolled pool. And be
aware that any use of slicing for identifiers is only a **one-time** cost per
build.

### 2.7 Verisoul's DOM-keyed string table *(Verisoul — seed the table from the environment)*

**What it does.** The string table is seeded from runtime DOM values:
`screen.pixelDepth`, `Node.*`, `XHR.DONE`, `Element.name`. If any of those are
patched, the string table seeds differently and **every encoded string in the
bundle comes out wrong**. Plus the table is **rotated per delivery** (so each
bundle fetch gets a new seed).

**Why it's clever.** Deceptively simple. If a tool patches `screen.pixelDepth`,
it silently *corrupts the entire bundle*. And because rotation is per-delivery,
a reverse engineer cannot reuse the recovered strings from a prior fetch.

**Why it's flawed.** Once you know the principle (seed from environment), you
can enumerate seeds by varying the inputs and look for stable outputs. Also,
if a legitimate environment *mutates* one of the seeds (e.g., a page that
temporarily patches `screen.pixelDepth` for compatibility), the whole payload
silently breaks and the vendor gets a null reading. This is fragile under
adversarial environments.

**What to lift.** Seeding with environment values is a legitimate obfuscation
technique when the seed depends on **immutable-at-time-of-seed** values
(e.g., `Node.*` constants, not `screen.pixelDepth`). Use it as *exactly one*
of many layers.

### 2.8 DataDome's rotating salted hashes *(DataDome — salt per session)*

**What it does.** Long-value tags (e.g., parts of the device fingerprint
payload) **rotate every session** even with **zero browser changes**. Each
field is `hash(salt, value)` with a per-session salt — so a client's identity is
stable *server-side* but the client-visible bytes are not.

**Why it's clever.** Great privacy property: a third-party observer on the
page can't tell if the person came back, because the visible payload is
different each time. Only the server can link across sessions.

**Why it's flawed.** None for the server; the client can't use this to
*identify* itself, which is correct. Cost: if you're doing your own
cross-session correlation, you can't reuse DataDome's payload — you need server
access to the salt table (you don't have it).

**What to lift.** **Salt per session.** Any DFP that ships an unsalted stable
device identifier across sessions is exposing the client to third-party
tracking. Salt it, keep the salt server-side.

### 2.9 DataDome's tenant gating on the public `ddjskey` *(DataDome — real code paths diverge per customer)*

**What it does.** The public `ddjskey` **controls server-side code path
selection** per tenant: cookie handling, auth-form watcher, refund watcher,
extension HEAD (see §6), `allow-popups` captcha keys.

**Why it's clever.** This is a genuine differentiator: two tenants on the same
DataDome version can see *completely different* client behaviour because the
key selects which branches execute.

**Why it's flawed.** Because the branches all ship in the bundle, an inline
reader can enumerate every tenant's code path by replaying the same bundle
with different `ddjskey` values. It does hide the *intent* of a given
deployment, but it does not hide *capabilities*.

**What to lift.** **Server-driven feature flags** are a good pattern for
splitting deployment configuration from capability. Just remember that if
you're shipping the flags to the client, the code paths they enable are
public.

### 2.10 Forter's hardcoded AES-256-CTR (with the key that survived re-minification) *(Forter — the negative lesson of the year)*

**What it does.** Forter's payload: `JSON → gzip → AES-256-CTR` with a
**hardcoded key** and a **fixed counter**. The **same key survived a full
re-minification** from the Oct-31 to the Dec-03 build. Any build decrypts any
blob.

**Why it's clever** (from the vendor's POV). It's a lightweight,
CPU-cheap wire format — you don't need a per-session key handshake, and the
server decrypts with a single static key. Zero handshake cost.

**Why it's flawed.** This is the single most embarrassing pattern in the batch.
It provides **zero** cryptographic integrity: anyone with the (public) key and
(public) decoder can read every payload ever produced, across tenants. The fact
that the key survived a re-minification means it's structurally baked into the
build process — every future build is a fresh copy of the same hole.

**What to lift — this is the one to actually lift.** **Don't ship a client
cipher with a hardcoded key.** If you want wire compression and a bit of
obfuscation, do `JSON → gzip → base64` and let the wire be readable. Trust the
server-issued token, not the wire wrapper. Forter's architecture would be *no
less secure and far simpler* if the AES layer were deleted entirely.

### 2.11 Forter's staged blobs: read plaintext before encryption *(Forter — the honest cheap read)*

**What it does.** The sensor creates a page-world `Blob(text/plain;
charset=UTF-8)` containing the **plaintext** first, then `Blob(…charset=gzip)`,
then `Blob(…charset=gzip+enc)`. Hook `Blob` at the constructor level and you
get the plaintext before crypto.

**Why it's clever.** This is a *design accident* that makes Forter's payload
fully readable to anyone who hooks `Blob`. From Forter's POV, this is
presumably a convenience (the plaintext is used for debug logging) that leaks
to the page.

**Why it's flawed.** For the vendor: any hook sees the payload. For the
researcher: this is gold — you don't need to decrypt. We covered the
implications in the Forter dossier §4.

**What to lift (as a *researcher*).** **Hook the constructor, not the
method.** `Blob` constructors are a rich source of pre-encryption plaintext
across DFP vendors.

**What to lift (as a *defender*).** Build the ciphertext *first*, in a worker,
and never materialize plaintext in the page realm.

---

## 3. Cross-Realm & Worker Tricks

The main-realm-only assumption is the most common weakness. Workers, iframes,
shared workers, service workers — each is a *separate* realm with its own
timing, its own prototype chain, its own hooks. The cross-realm vendors exploit
this; Verisoul's whole pitch is *do the same probes in multiple realms and score
the delta*.

### 3.1 Castle's worker-realm WebGL *(Castle)*

**What it does.** A dedicated worker runs the WebGL GPU probe off-thread, with
ROT13 + a nested lookup-map + a custom base64 + `debugger;`-guarded code.
Worker output is single-byte-encoded and returned to the main realm via
`postMessage`.

**Why it's clever.** Doing WebGL in a worker means:
1. The probe runs off-thread, so it doesn't block the main page.
2. The worker's realm can be patched independently of the main realm's.
3. Off-main-thread WebGL calls sometimes behave differently (GPU scheduling)
   — a good capability signal.
4. The `debugger;` guards trip most automation frameworks that auto-attach.

**Why it's flawed.** Worker output is single-byte-encoded and easy to hook at
the `postMessage` boundary. Obfuscation is ROT13 + lookup map: cheap. And
`debugger;` is a well-known nuisance, not a barrier.

**What to lift.** **Probe in at least two realms.** Cross-checking the same
capability (GPU, WebGL extensions, canvas) across realms catches tools that
only patch the main realm.

### ### 3.2 Verisoul's cross-realm probe delta *(Verisoul)*

**What it does.** Verisoul runs the *same* probe set in the main realm and in a
worker, then compares the two results. A clean browser produces matching
capability vectors (canvas hash, WebGL vendor/renderer, prototype-chain shape);
a hooked main realm — common with stealth extensions and page-injected
shims — produces a mismatch, and the worker realm is the "witness."

**Why it's clever.** The worker realm is much harder to hook than the main
realm: most automation stacks have no hook channel into a worker the page
spawns, and even CDP-based tooling must explicitly attach to the worker target.
A delta between realms is a **structural** contradiction that is expensive to
fake consistently.

**Why it's flawed.** If the tooling *does* attach to the worker (many CDP
setups auto-attach targets), the delta vanishes. Also, genuinely different
realm defaults (e.g., canvas rendering differences due to off-thread GPU
scheduling) can produce benign deltas → false positives. It's a scorer input,
not a verdict.

**What to lift.** **Run the same probe twice, in two realms, and score the
delta.** Report the *pair*, not just one value. Bootstrapping a worker from an
inline `Blob` (rather than a separate request) keeps it same-origin and
unblockable.

### 3.2 Verisoul's cross-realm probe delta *(Verisoul)*

**What it does.** Verisoul runs a small set of the *same* probes (canvas read,
`navigator` facts, timing) in **both the main realm and a Worker realm**, then
reports the **delta** between them rather than either absolute value. A clean
browser produces a delta inside a narrow band; a shimmed main realm that patches
`navigator` or canvas produces a *worker-vs-main* mismatch that no patch of the
main realm alone can hide.

**Why it's clever.** Patching two independent realms *consistently* is much
harder than patching one — most stealth stacks only patch the main realm. The
delta is also stable across machines, so it needs no absolute threshold.

**Why it's flawed.** The worker realm has a *different* (smaller) `navigator`
and no DOM, so many probes aren't comparable and you must whitelist comparable
ones. A stack that injects into workers too (some do) closes the delta.

**What to lift.** Pick **three or four probes that exist identically in both
realms** (pure `navigator`/`crypto`/timing facts) and report the **delta**, not
the absolute.

---

### 3.3 Cloudflare's two blob workers + ICE candidate trick *(Cloudflare)*

**What it does.** The challenge page boots **two blob workers**: a decoy worker
whose only job is a tautological `"you" === "bot"` check, and a 368-byte
Trusted-Types bootstrap worker. Alongside them, the runtime gathers WebRTC ICE
candidates and feeds the mDNS-obfuscated candidate strings into the challenge
payload as a network-stack tell.

**Why it's clever.** Two things: (a) the **Trusted Types bootstrap** — a tiny
worker whose only purpose is to construct a policy that the main realm then
uses (`createScriptURL`), which sidesteps CSP `script-src` violations that would
otherwise leak; the worker is *part of the CSP-evasion story*. (b) The **ICE
candidate harvest** gives a coarse network fingerprint (local vs public host
candidates, number of candidates, mDNS hostname presence) without needing a
full STUN transaction.

**Why it's flawed.** The decoy worker is pure theater — it costs parse+spawn
time and gives an inline reader a distraction, nothing more. The ICE harvest is
weakly discriminating: modern browsers mDNS-obfuscate host candidates by
default, and the candidate list varies with network conditions. And Trusted
Types policies are themselves observable — a page that installs one is a page
that installed one.

**What to lift.** If you need **Trusted Types + workers + CSP** to coexist,
bootstrap the policy from a worker's `eval`-free path — it's a legitimate
pattern. Skip the decoy worker entirely.

### 3.4 Akamai's `SharedWorker` 61-extension sweep + worker UA-CH/WebGL *(Akamai)*

**What it does.** Akamai's sensor spawns a **`SharedWorker`** and enumerates
`navigator` capabilities **inside it**, including a sweep across roughly **61
extension telltale paths** (per-extension resource/`about:` probes, image-loading
probes, and known-extension globals). The worker also reads **`userAgentData`
(UA-CH)** and runs a **WebGL vendor/renderer + extension** probe off the main
thread, then `postMessage`s the results back.

**Why it's clever.** The extension sweep is the differentiator: many automation
and stealth profiles are *browser profile* manipulations (a profile built for
the automation framework also drags in / excludes certain extension surfaces).
Doing the sweep in a `SharedWorker` means (a) it survives across tabs, (b) it
isn't affected by main-realm hooks that most tools install, and (c) UA-CH read
in a worker is a **separate client-hint tuple** than the main realm's — a
tampering delta.

**Why it's flawed.** A `SharedWorker` is reachable by name from any same-origin
page and attachable via CDP, so a determined tool hooks it too. The
61-extension list is static, so it's enumerable and spoofable. And the
extension probes are a **privacy footprint** — a page reading 61 extension
paths is itself a tell (and increasingly blocked by browser extensions that
notice being probed).

**What to lift.** **UA-CH in a worker is a cheap fairness check** — read
`navigator.userAgentData` in both realms and compare. The 61-extension list is
better replaced with a *small, high-signal* set.

### 3.5 Forter's worker PoW / WebGL / LZW stack *(Forter)*

**What it does.** Forter's sensor pushes three jobs into a worker: a **PoW**
(hash-loop), a **WebGL** capability probe, and an **LZW** compressor used to
pre-shrink the payload before the (gzip + AES) staging of §2.10–2.11. The
worker returns the three results; the main realm assembles the blob.

**Why it's clever.** Doing PoW in a worker keeps the main thread responsive
while still burning a measurable amount of CPU — a *labor cost* signal that a
"too fast" automation stack trips. Pairing it with WebGL in the same worker
means the GPU probe runs under the worker's (often cleaner) prototype chain.
LZW in the worker means the plaintext never materializes in the main realm
*except* through the staged Blob (§2.11), which is the leak.

**Why it's flawed.** The PoW result is (per our own §1.10) **not a gate** — a
server that doesn't verify the PoW is a server that accepts `up: 0`. The LZW
step is redundant with gzip and adds an extra decompression surface for a
reader. And the WebGL-in-worker result differs from the main-realm result often
enough to be noisy.

**What to lift.** The **PoW-in-worker + WebGL-in-worker** pairing is a good way
to get a labor signal and a capability signal in one spawn. Just *verify the
PoW server-side*, or don't ship it.

### 3.6 The general cross-realm rule

Across all four vendors the same pattern appears: **the main realm is the
observed realm; a worker/frame is the witness realm.** The witness is valuable
only insofar as (a) the tooling *hasn't* attached to it, and (b) the vendor
*computes the delta* rather than just recording a second value. Recommending a
**pairwise capability vector** (main, worker) with a diff is the single most
portable trick in this section.

---

## 4. Behavioral, Timing & Event-Listener Tricks

Behavioral and timing signals are the hardest to fake because they depend on
*when* things happen, not *what* things look like. The vendors split into
"cheap timing jitter" and "honest event semantics" — and the honest ones are
the ones that matter.

### 4.1 Forter's `performance.now()` wrapper-count + microtask-order tells *(Forter)*

**What it does.** Forter samples `performance.now()` around known-empty
operations (a getter read, an `Array.prototype.push`) and looks at the
*delta distribution*. A wrapped getter adds measurable overhead in the nanosecond
range; a native getter is sub-100ns and stable. Forter also measures
**microtask ordering** — the relative order of `Promise.resolve().then` callbacks
against `queueMicrotask` — because most hooking frameworks insert their own
microtask that perturbs the order.

**Why it's clever.** Timing distribution is *very* hard to forge consistently:
to fake a native delta you must make the wrapper as cheap as native code, at
which point you might as well not wrap. Microtask ordering is even nastier
because it's an *invariant of the JS engine* — a page-level hook that adds a
`then` perturbs the fingerprint of every subsequent `Promise` read.

**Why it's flawed.** `performance.now()` is **coarsened** in most modern
browsers (0.1 ms or worse with isolation), so sub-microsecond deltas are
frequently *below the resolution*. The microtask tell is delicate: any legitimate
framework adds microtasks (React schedulers, etc.), so the "expected" ordering
is page-specific. Both signals are noisy as individual verdicts.

**What to lift.** Sample timing *repeatedly* and use the **distribution** (min,
median, p99) rather than a single delta. If the p50 is sub-resolution, you're
measuring the clock, not the code.

### 4.2 Fingerprint Pro's long-task / event-loop-lag probe *(Fingerprint Pro)*

**What it does.** FP schedules a short `setTimeout` and measures the actual
delay vs the requested one. A page that spent CPU on hooks, mutation observers,
or a script-injected bootstrapper shows **event-loop lag**. FP also installs a
`PerformanceObserver` for `longtask` entries and records the count and total
duration during collection.

**Why it's clever.** Event-loop lag is a **whole-environment** signal: it doesn't
matter *which* hook is slow, just that *something* is eating time. It catches
"slow but careful" tooling that a native-string check would miss.

**Why it's flawed.** Real pages are slow. A heavy SPA or a page with a
legitimate animation leads to high lag independent of automation. It's a
signal only in the presence of *other* contradictory evidence.

**What to lift.** The **event-loop-lag distribution** during your collection
window is a cheap, honest measure of "is this environment doing more work than
it says it is?"

### 4.3 Castle's synthetic-event `isTrusted` canary *(Castle)*

**What it does.** Castle dispatches a synthetic event to a scratch element and
reads `event.isTrusted` through several hook-safe paths. `isTrusted` is `false`
for synthetic events created via `new Event(...)`, and it's a *read-only*
native getter — the only way to make it read `true` on a synthetic event is to
replace the getter, which is exactly the tamper signal Castle wants.

**Why it's clever.** `isTrusted` is one of the few browser facts that has **no
legitimate page-level reason to be wrapped**. A hook on `Event.prototype.isTrusted`
is a near-pure automation tell. Combined with `element.dispatchEvent`, it's a
clean probe.

**Why it's flawed.** CDP `Input.dispatchMouseEvent` produces events with
`isTrusted: true` — so an out-of-process driver is invisible to this. Castle's
canary only detects *in-page* tampering.

**What to lift.** Use `isTrusted` as a probe on a **scratch element**, not on the
user's actual interactions; and read it via a `getOwnPropertyDescriptor` path so
you notice a replaced getter.

### 4.4 DataDome's per-session sandboxed-timing probe *(DataDome)*

**What it does.** DataDome measures the timing of a small set of **internally
observable** operations (a hash, a DOM append, a `Float64Array` fill) and
records the per-session *median* into the payload. The server compares the
client-reported timing distribution against the *same operation timings
expected for that browser/OS** — a tampered engine shows shifted medians.

**Why it's clever.** It's a **soft engine fingerprint**: V8 and SpiderMonkey
have genuinely different timing profiles for tight loops, and the medians are
stable enough per-engine to discriminate families without strings. It doubles
as a hook detector (a wrapped op is slower).

**Why it's flawed.** Laptop thermal throttling, battery saver, and other tabs
all shift medians. Real Signal:noise is low; it's useful only as one input in a
large vector.

**What to lift.** Report **median + IQR** (not a single sample) for two or
three tight operations; compare against a per-engine baseline you measure on
your own fleet.

### 4.5 Akamai's `pointermove`-coalescing + scroll-deadzone keys *(Akamai)*

**What it does.** Akamai's sensor binds a *passive* `pointermove` handler that
records **`getCoalescedEvents()`** — the browser's real merge of high-frequency
input into frame-aligned events. It also records a **scroll deadzone profile**
(the first N pixels of scroll that trigger the handler) and the
`requestAnimationFrame` cadence around scroll. Automation tools that synthesize
`pointermove` events at fixed rates have *coalescing profiles that don't match
rAF*, and CDP-dispatched scroll tends to have a deadzone of zero.

**Why it's clever.** Coalesced events are a browser-generated artifact — you
cannot synthesize a coalescing pattern from JS without going through the real
input pipeline. The **rAF-cadence vs event-rate** correlation is the key:
a real user's pointer events cluster around frame boundaries; synthetic ones
don't.

**Why it's flawed.** Accessibility tools and stylus/touch input produce different
coalescing profiles that can false-positive. And headless Chrome with a mobile
viewport can produce realistic coalescing. Read the *correlation*, not the
count.

**What to lift.** Correlate **`getCoalescedEvents().length`** against
**`requestAnimationFrame` timestamps** — a real input stream shows near-1:1
frame alignment; synthetic input does not.

### 4.6 HUMAN/PerimeterX's "network gate" event guard *(HUMAN)*

**What it does.** The tag only binds its *real* listeners (mouse, key, touch,
scroll) after a launch check (`window._pxAppId` present, launch script loaded
from the expected CDN) and, in some deployments, **after a same-origin network
fetch resolves**. Until then, all listeners are **no-ops** that record nothing.

**Why it's clever.** This is the "the client isn't the gate" pattern (§1.7):
the tag that *fires* is the tag that loaded from the expected network path with
the expected launch environment. A page that copies the tag string but doesn't
serve it from the expected CDN gets a silent no-op sensor. It also kills a
common "inline the sensor for research" move.

**Why it's flawed.** Same-origin and CDN-allowlist checks are network
properties — a research proxy that rewrites the fetch sees the real sensor.
And the gating logic is client-side, so it's readable; the vendor leans on
obfuscation to hide *which* checks gate binding.

**What to lift.** "Gate the real listeners on a same-origin fetch + a launch
constant" means the sensor **does nothing** unless the hosting story is exactly
what you ship. It's a legitimate way to make a naive copy fail silently.

### 4.7 ClickGUARD's `requestIdleCallback` + visibility gate *(ClickGUARD)*

**What it does.** ClickGUARD schedules behavioral capture via
`requestIdleCallback` with a timeout, and gates the *upload* of behav data on
`document.visibilityState === 'visible'` and a `performance.now()` *monotonic
dwell* counter — meaning data is only uploaded for intervals when the tab was
actually visible (per the browser's own visibility accounting).

**Why it's clever.** This is a **fairness-by-browser-fact** pattern: it uses the
browser's own visibility model as ground truth rather than a client-side timer
that can be manipulated. An automation setup that keeps the page "visible"
(headless with `--disable-backgrounding-of-document`) still produces a *visible*
interval; but a naive "simulate a click every 50 ms" bot produces a
**dwell-to-action** ratio no human produces.

**Why it's flawed.** Visibility is easy to force in headless — the fact that a
tab is "visible" does not mean it has a human in front of it. The idle-callback
timing is also easy to game by keeping the page busy.

**What to lift.** Use `document.visibilityState` as a **client-reported fact**
you correlate with the browser's own `visibilitychange` timestamps on the server
side — cross-check that the reported intervals close.

### 4.8 The behavioral anti-pattern: heavy in-page `mousemove` handlers

Across the batch, the behavioral signal that **doesn't** work is a heavy
`mousemove`/`scroll` handler that records raw coordinates. This is (a) a
performance tax on the main thread, (b) trivially polluted by the page itself,
and (c) the most commonly hooked listener in the whole ecosystem. The vendors
who get behavioral signal honestly (Akamai, ClickGUARD) use **passive,
frame-aligned, coalesced** streams and let the server do the modelling.

---

## 5. Capability Matrices & Hardware Tells

The capability probe is the connective tissue of the whole ecosystem: canvas,
WebGL, audio, hardware concurrency, `rndrtl` and the newer APIs. The rule of
thumb is that *capability* is stable, *tampering* is a delta — the clever
vendors report the **pair** and the delta, not the absolute value.

### 5.1 Forter's `rndrtl` — RTL-language rendering probe *(Forter)*

**What it does.** Forter renders a short string in an RTL locale (via
`dir="rtl"` on a scratch span and a language hint) and measures the intrinsic
width / direction-detection result. A clean browser shows RTL text layout per
its bundled font stack; a **missing RTL font** (common in stripped headless
images) shows a different width, and a script that flips `dir` without the
locale shows the LTR width.

**Why it's clever.** RTL rendering is a **font-stack + BiDi-engine** signal that is
not otherwise reachable from JS. Headless images frequently lack an Arabic/Hebrew
font — the width differs by a few pixels, which is a strong tell for a
minimal Linux image. It's also cheap (one span, one `getBoundingClientRect`).

**Why it's flawed.** Font rendering is OS-dependent and locale-dependent, so
the absolute width is not portable — you must compare **within a session** and
against a *known* pair (LTR width vs RTL width). And a headless image that
happens to bundle Noto Arabic gives a "clean" reading. It's a *negative* signal
(missing RTL font ⇒ suspicious), not a positive one.

**What to lift.** Render an LTR sample and an RTL sample on the **same scratch
element** and compare widths. A delta-of-zero on a system that claims to have
RTL support is suspicious; a delta that matches a *known font stack* is
expected.

### 5.2 Fingerprint Pro's WebAuthn availability probe *(Fingerprint Pro)*

**What it does.** FP checks `PublicKeyCredential.isUserVerifyingPlatformAuthenticatorAvailable()`
(a promise) and whether `navigator.credentials` and `PublicKeyCredential` are
present and **native** (`Function#toString` on the constructor and on
`isUserVerifyingPlatformAuthenticatorAvailable`). It records the *presence and
nativity* of the WebAuthn stack without ever prompting the user.

**Why it's clever.** WebAuthn APIs are **enumerated in a feature fingerprint**
across automation stacks: some headless builds ship `PublicKeyCredential` but
without the platform authenticator; others shim it entirely. Reading
`isUserVerifyingPlatformAuthenticatorAvailable()` (a passive `true`/`false`
without a prompt on most platforms) is a strong capability signal that most
fingerprinting vendors ignore.

**Why it's flawed.** The availability of a platform authenticator depends on
the OS/secure-enclave (Hello/Touch ID) — a disabled Hello gives `false` in a
real browser. And the nativity checks are the real signal, not the boolean.

**What to lift.** Check **presence + nativity** of `navigator.credentials`,
`PublicKeyCredential`, and the `toString` source of
`isUserVerifyingPlatformAuthenticatorAvailable`; skip the prompt-requiring
parts.

### 5.3 Fingerprint Pro's EME / MediaCapabilities / `canPlayType` matrix *(Fingerprint Pro)*

**What it does.** FP builds a matrix from **`navigator.requestMediaKeySystemAccess`**
(EME — which DRM key systems are available: `com.widevine.alpha`,
`com.apple.fps`, `com.microsoft.playready`) and **`navigator.mediaCapabilities.decodingInfo`**
(which codecs + `contentType` + `robustness` combinations the browser supports).
It also probes `HTMLMediaElement.prototype.canPlayType` for a small codec list.

**Why it's clever.** DRM availability is **hard to fake**: it's essentially an
OS/platform fact (Widevine on Linux/Android, FairPlay on Apple, PlayReady on
Windows). The `robustness: 'HW_SECURE_ALL'` support question is particularly
discriminating — headless Chrome on a VM lacks HW secure decode paths. This
matrix is one of the few fingerprints where **fake-it-consistently is more
work than native**.

**Why it's flawed.** It's *slow* (the `requestMediaKeySystemAccess` calls are
async and can take tens of ms), and some real browsers return flaky results for
a few codecs depending on installed codecs (a Linux desktop without `gst-libav`
returns `false` for `video/mp4` — a benign mismatch).

**What to lift.** Use **EME key-system availability** as a platform-family
signal. It's one of the strongest *non-forgeable* capability facts.

### 5.4 Fingerprint Pro's CSS-trigonometry / `@supports` probe *(Fingerprint Pro)*

**What it does.** FP uses a set of **`CSS.supports('(transform: ... )')`** and
**trig-function** checks (`sin`, `cos`, `tan` in `calc()`) plus a handful of
`@supports` feature strings to enumerate **CSS engine capabilities** by
browser version. Combined with a small **`style.supports`** matrix, the CSS
capability set is a strong version-family signal.

**Why it's clever.** CSS engine support is **monotonically tied to version** —
feature strings added in vX are absent before vX, so a set of supports-booleans
is a version fingerprint guard that is much harder to spoof than UA. And
because it runs through `CSS.supports` (no layout), it's cheap.

**Why it's flawed.** A UA-spoofing automation stack frequently *also* patches
the feature set (Patchright does); and a real browser with a polyfill can lie.
CSS support is a version-family signal, not a version-exact one.

**What to lift.** Use `CSS.supports` for a fixed list of **feature strings added
over a known range of browser versions** and record the bitmask. It's a cheap
version guard that doesn't rely on UA strings.

### 5.5 Fingerprint Pro's FileSystem / storage quota probe *(Fingerprint Pro)*

**What it does.** FP queries **`navigator.storage.estimate()`** (quota +
usage) and checks **`navigator.storage`**, **`FileSystemDirectoryHandle`**,
**`navigator.storage.persist`** presence. Storage quota is a **disk-size and
profile-type fact** — a fresh headless profile has a *small quota*; a long-lived
profile has a *large quota*.

**Why it's clever.** `navigator.storage.estimate().quota` is a
**profile-lifetime proxy** disguised as a capability. It's very hard to fake
consistently because it depends on real disk state — a real user's profile has
accrued quota over months, and a headless profile is fresh. Combined with
`persist`-granted state, it's a good "is this a real profile?" signal.

**Why it's flawed.** Quota varies with disk free space and browser policy, and
some browsers cap it per-origin. It's a *soft* signal, not a hard one, and a
real user who cleared their profile is indistinguishable from a bot.

**What to lift.** `navigator.storage.estimate().quota` (on a per-origin basis) is
a **profile-age proxy**. Persist-granted ⇒ a profile that has previously been
granted persistent storage — a *very* strong human signal you get for one
`navigator.storage.persist()` query.

### 5.6 Fingerprint Pro's RNG-quality / `crypto` probe *(Fingerprint Pro)*

**What it does.** FP samples a set of **`crypto.getRandomValues`** outputs and
runs a **very small** statistical check (distribution within a byte, presence
of the native `crypto.subtle` interface, nativity of
`getRandomValues`/`randomUUID`). It does not attempt to break RNG; it detects
**shimmed or weak RNG** in automation stacks.

**Why it's clever.** Some automation/emulation stacks ship a **seeded but
non-crypto** RNG shim inside the JS realm, so `getRandomValues` is present but
*not native* — the tell is **nativity**, not the values. The tiny distribution
check catches a completely broken (all-zeros) RNG; the nativity check catches
the rest.

**Why it's flawed.** A well-shimmed RNG that uses the real `crypto` under the
hood passes both checks. The statistical check is essentially useless with a
small sample (and you must not sample enough to be a privacy issue). Nativity is
the real signal — the statistical one is theater.

**What to lift.** Check the **native source** of `crypto.getRandomValues` and
`crypto.randomUUID`; the values themselves are noise.

### 5.7 Marlin's local-port scan + `rrweb` recorder *(Marlin)*

**What it does.** Marlin's sensor combines two probes: (a) a **local-network
port scan** via short-`timeout` `fetch`/`<img>`/`<script>` probes to a fixed set
of ports (common dev-server, RPC, and internal-service ports), used as a
**local-network-profile tell**; and (b) an inline **`rrweb` recorder** that
records a coarsened DOM-mutation/session-replay stream, sampled at low frequency
and uploaded in batches.

**Why it's clever.** The port scan is a **network-context fingerprint** — a VM
on a cloud subnet with no dev ports is different from a dev laptop with `3000`,
`8080`, and `8000` open. It's cheap (only a handful of probes with
short timeouts) and it reveals information that no in-page API can reach.
The `rrweb` stream is a well-understood, high-signal behavioural recorder: DOM
mutation order is a strong human/bot signal *and* it makes the payload
auditable.

**Why it's flawed.** The port scan is **blocked or noisy** in many real
environments (CSP `connect-src`, extension traffic, browsers that defer
connection), and the *false-positive* rate is high — a real home user often has
few open ports, matching a bot. It's also a privacy strike: a page that probes
local ports is doing something users would object to. The `rrweb` recorder is
heavyweight and is a common source of performance regressions.

**What to lift.** If you want a local-context signal, the
**timeout+error-branch on a fixed probe set** (report only *whether* the probe
resolved before the timeout) is a legitimate way to build a coarse local-profile
signal — but keep the probe set short and disclose it. `rrweb` is a legitimate
recorder; sample at low frequency and dedupe mutations server-side.

### 5.8 The OPFS stall — quota API hang on fresh origins *(cross-vendor observation)*

**What it does.** Several vendors (Fingerprint Pro and Marlin among them) call
**`navigator.storage.getDirectory()`** (OPFS) or `navigator.storage.estimate()`
on a scratch `FileSystemDirectoryHandle`. On a **fresh origin** in some
browsers, the promise **stalls** (never resolves) until storage service
initializes — a *first-visit* timing quirk.

**Why it's clever.** A stalled OPFS promise is a **profile-age tell**: an
origin with existing storage state resolves promptly; a fresh origin hangs for
up to a few hundred ms. The stall *itself* is the signal, and it's one you
cannot easily fake (you cannot make a fresh origin resolve faster).

**Why it's flawed.** The stall is **browser-version and disk-speed dependent**
— a fast NVMe masks it, a slow HDD exaggerates it — and it's a *bug*, not a
contract. Relying on it is reliance on an implementation quirk; it can be
fixed and the signal vanishes.

**What to lift.** **Race against a timeout** and record the resolve/hang branch
as a **profile-age hint**. It's a quirk, not a spec guarantee — use it as one
of many signals.

### 5.9 The hardware-tell summary

The hardware tells that **earn their keep** across the batch: `hardwareConcurrency`,
`deviceMemory`, **WebGL max-vertex-uniforms / max-texture-size**, the **`EXT_disjoint_timer_query`**
presence, and the **EME key-system set** (per §5.3). The tells that **don't**:
`screen.colorDepth` alone, `navigator.plugins.length` (dead since Chrome 100+),
and per-browser `canvas` hash *across sessions* (too variable — use it only as a
**within-session delta**, per §5.5-style reasoning).

---

## 6. Page-Environment & DOM Traps

The DOM traps are where "the page is the arena" gets its teeth: hidden elements,
canary DOM farms, cookie-domain ladders, storage side channels, frame trees, and
decoy elements. These tricks cost almost nothing and catch whole families of
tooling.

### 6.1 Castle's 50-selector canary DOM farm *(Castle)*

**What it does.** Castle installs a set of **~50 canary DOM elements** (mostly
off-screen or zero-opacity) with **specific class names, IDs, and structural
relationships**. It then **re-scans** them via `querySelector` /
`getElementsByClassName` and compares the set to what it inserted. A tampering
tool that **removes or hides** canary elements (a common cleanup step) is caught
because the re-scan misses entries; if a tool **adds** elements with the same
selectors (an attempt to dilute), the count is over.

**Why it's clever.** The canary farm turns **`querySelector` into a tripwire**
for the most common tampering pattern in stealth tooling: removing "suspicious"
elements. The structural relationships (canary X is a child of canary Y) catch
a tool that removes only *some* of them. And because the selectors look like
ordinary utility classes, a tool can't just blanket-remove them without
removing real page furniture.

**Why it's flawed.** A tool that **doesn't remove** the canaries is invisible;
a tool that **does** is caught. So it's a **negative** check: "did you clean
up your tracks?" — which is a great detector of *careless* tooling and useless
against careful tooling. It's also a DOM-pollution hazard: 50 extra elements on
the page is a footprint.

**What to lift.** **Re-scan every DOM element you insert** and compare against
what you inserted; the *count delta* is the signal. Prefer a *small* set with
structural relationships over a large flat set.

### 6.2 Castle's cookie-domain ladder *(Castle)*

**What it does.** Castle walks a **domain ladder** for the current host —
`a.b.example.com` → `b.example.com` → `example.com` — sets a **probe cookie at
each** level (`__ctst_p_<n>` style), then reads back which levels accepted the
cookie. The resulting bitmask is a **registrable-domain + hosting** tell:
a host on a shared domain shows all levels; a per-subdomain deployment shows
only the leaf.

**Why it's clever.** The domain ladder reads **hosting** out of the browser's
cookie-scope model without touching the network. And the `__ctst_*` prefix is a
**storage canary** (see §6.3) — the probe doubles as a check that
`document.cookie` writes are not being shimmed.

**Why it's flawed.** Cookie behaviour is heavily affected by **partitioned
storage**, third-party-cookie policies, and ITP; and `document.cookie` reads on
public-suffix-list entries are blocked. The bitmask therefore varies across
browsers for reasons unrelated to tampering. And it's a privacy footprint —
setting cookies on parent domains is a third-party-tracking pattern.

**What to lift.** If you need a hosting signal, **probe the domain ladder
once** with a clearly-named cookie and record the bitmask; don't rely on it for
anything but a coarse hosting-family hint, and clean up after yourself.

### 6.3 Castle's `__ctst` storage canary *(Castle)*

**What it does.** Castle writes a **sentinel value** to `localStorage` /
`sessionStorage` / a cookie under a `__ctst*`-prefixed key, reads it back, and
compares. If the read fails or returns a different value, storage writes are
being shimmed (a common stealth-tool pattern is to stub `localStorage` with a
proxy). It also checks **storage quota error handling** — a shim frequently
throws on `setItem` under quota.

**Why it's clever.** Storage **round-trip** is a direct, cheap tamper check that
catches the very common "stub `localStorage`" shim in stealth tooling. It's
independent of the canary DOM farm and the domain ladder, so it costs one
write+read.

**Why it's flawed.** A shim that implements `localStorage` as an in-memory
`Map` with **correct round-trip semantics** passes the canary. And private modes
/ storage-partitioning can produce a `SecurityError` that is *legitimate* but
looks like tampering.

**What to lift.** Do a **write-read-compare** of a sentinel key on
`localStorage`, `sessionStorage`, and a cookie; distinguish *legitimate*
`SecurityError` from *unexplained* success-with-wrong-value. The wrong-value case
is the real signal.

### 6.4 Arkose's frame-tree probe + `lfasdgs` decoy *(Arkose)*

**What it does.** Arkose's challenge page maps its **frame tree**
(`window.top` vs `window.parent` vs self) and reads a small set of
**`window.length` / parent-frame ancestors** facts. Alongside it, the page
plants a **decoy global `lfasdgs`** (a random-looking name) whose access trap
fires on read — an automation tool that enumerates globals (or a "stealth"
extension that walks the window object) touches it and the read is recorded
as `touched: true`.

**Why it's clever.** The frame tree tells Arkose **whether the widget is
iframed** and by whom — a strong signal for a legitimate embed vs a
page-injected copy. The **`lfasdgs` decoy** is a *window-enumeration* tripwire:
any tool that reflects over globals triggers it, but the *name* looks like
ordinary obfuscated vendor internals, so a tool can't special-case it) without knowing it exists. It's a one-line trap with almost no cost.

**Why it's flawed.** The frame-tree facts are visible to ordinary pages, so a real embed and a benign page differ but a careful injector can match the expected tree. The `lfasdgs` decoy only catches **enumeration** — a tool that accesses globals by name (never reflect) misses it entirely. And at this point `lfasdgs`-style decoys are pattern-matched by the more mature stealth stacks.

**What to lift.** A **single,** randomly-named decoy global whose `get` trap records access is a cheap, high-signal tripwire for enumeration-based tooling. Keep exactly one (a farm of decoys is itself a tell) and re-randomize the name per build.

---

## 7. Quick-Reference Index of All Quirks

A one-line index to every trick in this guide, grouped by section, with the
vendor and the single "why it's clever" hook. Use it as a lookup table.

### Section 1 — Identity & Anti-Replay
- **1.1** Cloudflare — anti-LLM **prompt injection** planted in page text/comments to poison scrapers. *Only vendor doing it.*
- **1.2** Fingerprint Pro — "encryption" is a **reversible wire-format marker**, not a MAC. *Reversible envelope.*
- **1.3** Arkose — **real client crypto + per-site binding**; the well-behaved one. *Actual MAC + site-key binding.*
- **1.4** Castle — **inverse cipher** next to its own encoder; a check, **not a MAC**. *Self-consistent, not authenticating.*
- **1.5** Verisoul — **per-fetch server token + reversible wrapper**; real anti-replay, reversible payload. *Server token per request.*
- **1.6** DataDome — **three-lane xorshift + custom alphabet**; obfuscation, not a MAC. *Lane-mixed keystream.*
- **1.7** HUMAN/PerimeterX — **launch/network gate**; the client isn't the gate. *Gate lives server-side.*
- **1.8** ClickGUARD — **server-verified PoW**; the right way to do PoW. *Server checks the work.*
- **1.9** Adscore — **IP echo + server-issued hash**; anti-spoof network identity. *Server binds the IP.*
- **1.10** Negative lessons — named explicitly (see §1.10).

### Section 2 — Anti-Tamper, Anti-Hook & Anti-Analysis
- **2.1** Forter — **`T1…T100` native-function integrity battery**. *Bulk nativity sweep.*
- **2.2** Fingerprint Pro — **delete-globals anti-hook**; the classy one. *Remove the hook targets.*
- **2.3** Fingerprint Pro (`s166`) — **hashed own-property scan**. *Hash the property set, compare.*
- **2.4** Arkose — **`wh` MurmurHash3-128 of `window`'s prototype chain**. *Namespace hash.*
- **2.5** Cloudflare — the **"VM" and its `d0`/`b0` decoder**; obfuscation, not bytecode. *Fake VM, real decode.*
- **2.6** Castle — **58 KB self-referential pool**; obfuscation-as-art. *Data that references itself.*
- **2.7** Verisoul — **DOM-keyed string table**; seed the table from the environment. *Table keyed by live DOM.*
- **2.8** DataDome — **rotating salted hashes**; salt per session. *Per-session salt.*
- **2.9** DataDome — **tenant gating on the public `ddjskey`**; real code paths diverge per customer (`<redacted-tenant-ddjskey>`). *Per-tenant branches.*
- **2.10** Forter — **hardcoded AES-256-CTR** (with the key that survived re-minification); the negative lesson of the year. *Key shipped in the bundle.*
- **2.11** Forter — **staged blobs**; read plaintext before encryption. *The honest cheap read.*

### Section 3 — Cross-Realm & Worker
- **3.1** Castle — **worker-realm WebGL**. *WebGL read off the main thread.*
- **3.2** Verisoul — **cross-realm probe delta**. *Report the worker-vs-main delta.*
- **3.3** Cloudflare — **two blob workers + ICE candidate trick**. *Probe code out of main realm; NAT read.*
- **3.4** Akamai — **`SharedWorker` 61-extension sweep + worker UA-CH/WebGL**. *Second navigator realm; extension inventory.*
- **3.5** Forter — **worker PoW / WebGL / LZW stack**. *Three jobs, one worker.*
- **3.6** The general cross-realm rule — *probe in the realm the tool isn't watching.*

### Section 4 — Behavioral, Timing & Event-Listener
- **4.1** Forter — **`performance.now()` wrapper-count + microtask-order tells**. *Count the wrappers; order the ticks.*
- **4.2** Fingerprint Pro — **long-task / event-loop-lag probe**. *Lag is a tamper tell.*
- **4.3** Castle — **synthetic-event `isTrusted` canary**. *Synthetic ⇒ not trusted.*
- **4.4** DataDome — **per-session sandboxed-timing probe**. *Timing salt per session.*
- **4.5** Akamai — **`pointermove`-coalescing + scroll-deadzone keys**. *Frame-aligned, coalesced stream.*
- **4.6** HUMAN/PerimeterX — **"network gate" event guard**. *Event only counts if the gate is open.*
- **4.7** ClickGUARD — **`requestIdleCallback` + visibility gate**. *Browser visibility as ground truth.*
- **4.8** The behavioral anti-pattern — **heavy in-page `mousemove` handlers**. *Passive + coalesced, or nothing.*

### Section 5 — Capability Matrices & Hardware Tells
- **5.1** Forter — **`rndrtl` RTL-language rendering probe**. *Missing RTL font ⇒ suspicious.*
- **5.2** Fingerprint Pro — **WebAuthn availability probe**. *Presence + nativity, no prompt.*
- **5.3** Fingerprint Pro — **EME / MediaCapabilities / `canPlayType` matrix**. *DRM set is OS-bound and hard to fake.*
- **5.4** Fingerprint Pro — **CSS-trigonometry / `@supports` probe**. *CSS support ⇒ version guard.*
- **5.5** Fingerprint Pro — **FileSystem / storage quota probe**. *Quota as profile-age proxy.*
- **5.6** Fingerprint Pro — **RNG-quality / `crypto` probe**. *Nativity, not the values.*
- **5.7** Marlin — **local-port scan + `rrweb` recorder**. *Network-context tell + replay stream.*
- **5.8** — **The OPFS stall**; quota API hangs on fresh origins. *The hang itself is the signal.*
- **5.9** — **The hardware-tell summary**; what earns its keep, what doesn't.

### Section 6 — Page-Environment & DOM Traps
- **6.1** Castle — **50-selector canary DOM farm**. *`querySelector` as tripwire for cleanup.*
- **6.2** Castle — **cookie-domain ladder**. *Hosting tell via cookie scope.*
- **6.3** Castle — **`__ctst` storage canary**. *Write-read-compare catches storage shims.*
- **6.4** Arkose — **frame-tree probe + `lfasdgs` decoy**. *Window-enumeration tripwire.*

---

*End of field guide. Every quirk above is described as observed behaviour, not as
a recommendation; the "what to lift" notes are the reusable core, and the
"why it's flawed" notes are the honesty check that keeps a fingerprinting
capability from turning into a false-positive generator.*


---

## 8. Deep-Pass Discoveries — Non-Arsenal & Second-Pass Arsenal Gems

A second, full-bundle static RE pass across all **23 non-Arsenal repos** (including previously uninspected multi-MB production bundles in `assets/`) and all **10 public Arsenal repos** surfaced **26 additional high-signal tricks and re-validation refinements** that weren't in the first compendium:

### 8.1 WebMCP (`navigator.modelContext` / `window.modelContext.getTools()`) — the newest AI-agent probe *(DoubleVerify & SEON)*
- **What it does:** Both **DoubleVerify** (`dv-measurements11498.js` / `dv-measurements11166.js`) and **SEON** (`decoded-strings.json`) already probe **`ModelContext` / `window.modelContext.getTools()`** — the emerging W3C **WebMCP** in-browser LLM tool registry. DoubleVerify stashes the result in **`dvpf_wmhec`** alongside `__generateAccessibilityTree` and `hasFocus()`; SEON probes `ModelContext` right next to `LanguageDetector` and `Summarizer` (and lists `com.openai.chat` in its mobile package catalog).
- **Why it's clever:** Unlike fragile DOM-ID hunting for individual extensions, probing WebMCP catches any agentic browser exposing a structured tool surface directly to pages.

### 8.2 `Server-Timing` header as a client-read nonce/echo *(HUMAN / PX)*
- **What it does:** `px-main.js` reads `performance.getEntriesByName(...)[0].serverTiming` and extracts a named entry's `description` field to echo back to the collector.
- **Why it's clever:** Piggybacks a server→client nonce/signal inside a standard HTTP performance timing header that ordinary `fetch`/XHR body interceptors ignore.

### 8.3 Press-and-hold captcha backed by a WASM trajectory oracle *(HUMAN / PX)*
- **What it does:** `px-captcha.js` runs `WebAssembly.instantiate` to evaluate the press-and-hold interaction inside WASM rather than pure DOM JS.
- **Why it's clever:** Moving trajectory verification and proof generation into WASM breaks naive DOM button-event dispatchers.

### 8.4 Sandboxed challenge iframe with hardware motion-sensor delegation + `getPredictedEvents` *(DataDome)*
- **What it does:** DataDome's challenge frame (`id="ddChallengeBody…"`, served via `datado.me` / `captcha-delivery.com`) is a `sandbox`ed iframe requesting `allow="accelerometer; gyroscope; magnetometer"` — turning the challenge frame itself into a motion-sensor probe. On pointer telemetry, DataDome reads **both** `getCoalescedEvents` and **`getPredictedEvents`**, plus a one-shot `m_pp` pressure capture on first mousedown.
- **Why it's clever:** Re-validates and sharpens earlier notes: the challenge is a sandboxed iframe with sensor delegation, and `getPredictedEvents` exposes synthetic pointer streams that only spoof basic `mousemove`.

### 8.5 Google Docs Offline absence-as-anti-detect probe + `drmWVAttest` *(Verisoul)*
- **What it does:** Verisoul hardcodes `chrome-extension://ghbmnnjooekpmoecnnnilnnbdlolhkhi/page_embed_script.js` (**Google Docs Offline**, preinstalled in standard Chrome desktop profiles) right next to `not_chrome_desktop` and `antiDetectChrome` — treating its *absence* on Chrome desktop as a stripped/headless/anti-detect tell. Separately, its DRM stack includes **`drmWVAttest` / `drm_wv_cert`** (Widevine certificate attestation) and a global kill-switch (`__vs_disable_drm`).

### 8.6 Closed Shadow Root + `Reflect.get` native-iframe audit *(Cloudflare Turnstile)*
- **What it does:** Turnstile mounts inside `attachShadow({mode:"closed"})` containing a `sandbox="allow-same-origin allow-scripts allow-popups allow-forms"` iframe with `allow="cross-origin-isolated; fullscreen"`. Inside the challenge runtime, `fbe` checks `"[native code]"` and audits `Reflect.get(iframe, "contentWindow")` / `"contentDocument"` to catch realm hooks.

### 8.7 `Proxy`-trapped WASM import table *(hCaptcha `hsw.js`)*
- **What it does:** `hsw.js` (1.5 MB) wraps its `WebAssembly.instantiate(lt, LP)` import object in `new Proxy(baW, { get(anr, lt) { ... } })`, decoding every import lookup dynamically through its `aIW` XOR/URI string decoder (`Oj` string cache).
- **Why it's clever:** Monkey-patching the WASM import object before instantiation trips the `Proxy` trap immediately.

### 8.8 Self-spoofing `[native code]` VM + `Proxy` closure dispatch + dual exfil *(Kasada `p.js`)*
- **What it does:** Kasada's VM actively writes `[native code]` onto its own wrapped functions using `getPrototypeOf`/`getOwnPropertyDescriptor`/`bind`, dispatches opcodes through **`new Proxy([fn, fn, ...])`** (a `Proxy` over closure handlers, NOT a `switch`), checks `isTrusted` + `visibilitychange` + `contentWindow`, and can exfiltrate via **both** `XMLHttpRequest.setRequestHeader` and `navigator.sendBeacon`.

### 8.9 Same-origin `MessageChannel` iframe re-execution + TURN/STUN `RTCSDP` *(iovation `wdp-snare-5.2.2.js`)*
- **What it does:** `wdp-snare-5.2.2.js` is readable at the tag level (`ADWDRV`, `JLANGS`, `BATL`, `CHUA`, `RTCSDP`, `PTYP`, `CLIP`, `PMDIMS`), re-executes probes inside a same-origin iframe over `MessageChannel` (`wdp-msg-01`, `ADWCTFERR`) to defeat main-world hooks, decodes TURN/STUN credentials from base64 to exfiltrate full WebRTC SDP (`RTCSDP`), and captures pointer `pressure`/`tangentialPressure`, clipboard (`CLIP`), and `devicemotion` (`AXEL`/`AXINT`).

### 8.10 AWS WAF multi-worker SHA-256 hashcash PoW + behavioral cycles *(Binance `awswaf-challenge.js`)*
- **What it does:** Fronting Binance's web stack is a 674 KB AWS WAF runtime that runs multi-threaded `new Worker` SHA-256 hashcash (`hashcashSha2`, `difficulty`, `00000000`, `found solution hash`) with `bodyEncryptObfuscate`, auto-refreshing `acquireRefreshedToken()`, behavioral counters (`mouseCycles`, `touchCycles`, `keyCycles`, `totalFocusTime`, `prefilled`), and a full Selenium/Phantom/WebDriver sweep.

### 8.11 Sync-XHR `chrome-extension://` enumeration + `$cdc_` regex sweep *(CHEQ)*
- **What it does:** `melio-engine-47f20c4e.js` is a full bot-detection engine: scans `K.slice(-300)` against `/^cdc_[a-zA-Z0-9]{22}_(Array|Promise|Symbol)$/` (`doc-cdc`), captures `__webdriver_script_func` source (`doc-wsf`), checks Phantom/Nightmare/Awesomium/Sequentum, runs WebGL-in-Worker + Proxy/`prepareStackTrace` anti-hook, and probes extensions via synchronous XHR to `chrome-extension://`.

### 8.12 `is_pan` card-number regex + `is_trusted` on every event *(Riskified)*
- **What it does:** Far from a "thin sensor," Riskified's beacon probes `serviceWorker`, `navigator.brave`, Safari & Chrome `storage.estimate()` incognito, Battery API, unmasked WebGL, `input:-webkit-autofill`, and clipboard — and stamps every input event with `is_trusted` (`event.isTrusted`) plus **`is_pan`** (`/^[\\-0-9]{13,23}$/`) to detect card-number-shaped entry.

### 8.13 `4410 Hz / 5 s` emulator audio trap + advisory `tampered*` lie detector *(Sift)*
- **What it does:** Sift DOES ship a client-side lie detector (`tamperedLanguage_`, `tamperedResolution_`, `tamperedOS_`, `tamperedBrowser_` → `tl/tr/ts/tb`, `wd`, `ab`, `inc`, `npe`) as advisory flags, plus an `OfflineAudioContext` render at **4410 Hz / 5 s** (`fmf`) returning `-1` on emulator heuristics alongside Android (`SharedWorker`/orientation ≥2-of-4) and iOS (`DeviceMotionEvent`/`ongestureend`/`standalone` ≥3-of-4) emulator detectors.

### 8.14 ~40-entry exotic-API `enumerationOrder` + ~100-name plugin/emulator blocklist *(NoFraud)*
- **What it does:** NoFraud's `enumerationOrder` maps ~40 exotic `navigator` APIs (`usb`, `hid`, `serial`, `xr`, `requestMIDIAccess`, `gpu`, `devicePosture`, `storageBuckets`, Privacy Sandbox `runAdAuction`/`canLoadAdAuctionFencedFrame`) and checks `navigator.plugins` against a hardcoded ~100-name toolbar/emulator blocklist (`BlueStacks Install Detector`, `Citrix ICA Client`, `BitCometAgent`, `Alipay Security Control 3`).

### 8.15 `AUTOFILL` / `REPLACEMENT` behavioral taxonomy + full DFP stack *(Socure)*
- **What it does:** Behind its KYC pitch, Socure's public bundle ships a complete DFP stack (`CanvasSensor`, `AudioSensor` 10 kHz / 4500 samples, `WebRtcSensor` STUN, `BatterySensor`, unmasked WebGL, UA-CH, `enumerateDevices`, `windowGlobalCount`, `evalLength`, `prepareStackTrace`) and explicitly distinguishes **`AUTOFILL`** and **`REPLACEMENT`** from `CUT`/`PASTE`.

### 8.16 `Blob`-URL & `new Worker` try/catch tells + `MutationObserver` guard *(Oscilar)*
- **What it does:** Wraps `new Worker` and `URL.createObjectURL(new Blob([], {type:"text/javascript"}))` in try/catch factories so worker/CSP/extension blocking becomes a bot tell, paired with `Function.prototype.toString`, `getOwnPropertyDescriptor`, `MutationObserver` stub detection, and `debuggerActive`.

### 8.17 `vivobrowser`-gated WebRTC STUN IP harvest + regex `toString` check *(TikTok `webmssdk`)*
- **What it does:** Opens `RTCPeerConnection` to `stun:stun.l.google.com:19302` (`createDataChannel("")` + `createOffer()`) to scrape local/reflexive IPv4/IPv6 candidates (gated only by a `vivobrowser` UA check), flushes via `sendBeacon` on `pagehide`/`visibilitychange`, checks `Function.prototype.toString` against `/\\s*\\(\\)\\s*{\\s*\\[\\s*native\\s+code\\s*]\\s*}\\s*$/`, and logs `isTrusted` per mouse/touch/key class map.

### 8.18 Prebid `auctionManager` Proxy + `srcdoc` ad-iframe rewriter *(GeoEdge `grumi.js` in NYTimes)*
- **What it does:** Not a passive auditor — monkey-patches `fetch`/`XHR`/`postMessage`/`MessageChannel`/`MutationObserver`, **proxies Prebid's `auctionManager`**, and rewrites same-origin ad iframes into `srcdoc` clones in flight.

### 8.19 ECDSA P-256 Device-Bound Keys *(Kraken `frontend.js`)*
- **What it does:** Alongside PoW (`double-SHA-256`) and a `__playwright` probe, Kraken builds scoped hardware/device keys (`kraken-device-bound-key-account-scope\\0<account>\\0<scope>` → SHA-256 → ECDSA P-256) with strict `extractable === ("public" === type)` and single-usage (`sign`/`verify`) validation — separating cost (PoW) from device identity (non-extractable private key).

### 8.20 Embedded FingerprintJS OSS + ≥3-of-4 headless heuristic *(TrafficGuard)*
- **What it does:** Decompressed `tg.js` embeds FingerprintJS OSS (`sourcesToLoad`, `OfflineAudioContext`, unmasked WebGL) plus a `DOMRectList` / `RTCPeerConnectionIceEvent` / `SVGGeometryElement` / `ontransitioncancel` ≥3-of-4 headless check.

### 8.21 Additional surgical refinements from the deep pass
- **reCAPTCHA v2 (`recaptcha__en.js`):** *Does* call `navigator.userAgentData.getHighEntropyValues` and `navigator.mediaDevices.enumerateDevices()` (checking `kind === "videoinput"` for camera presence).
- **Fingerprint Pro:** `s71` leaks the full window/location/ancestor origins (`w`/`l`/`a` cross-origin ancestor probe), and `s145` dumps the full `Navigator`-prototype method inventory including Privacy Sandbox `adAuctionComponents`/`runAdAuction`.
- **Castle:** Automation sweep is 7+ strings deep (`domAutomation`, `__phantomas`, `callPuppeteer.callbacks`, `driver`, `unwrapped`, `pdfViewerEnabled`) across a `SharedWorker` + Blob-URL + sandboxed iframe mesh, plus active `chatgpt-sidebar` / `sidebarr-app` DOM queries.
- **Kount:** Baseline accepted `/md` payloads carried SwiftShader (`0x0000C0DE` Subzero) with HTTP 200, plus a third client-asserted anchor (`kddcgid`) beside `ss` and FPCV.
- **Keyring (Oak):** Captures `HeadlessChrome`, blank `userAgentData`, SwiftShader `0x0000C0DE`, and `charging:true/level:1` in plaintext yet scores *none* of them in `anomalies.data.MAJOR`, and emits a second client-asserted 8-hex anchor (`__mini_print__`).
- **Coinbase:** Dedicated `fp.coinbase.com` host appears in the bundle domain map alongside an HMAC helper (`Qc0`), XHR `Proxy` observer, and `navigatorInformation` (`serviceWorkerStatus`, `isLowEndDevice`).
### 8.22 Wave 2 Heavyweight Unpack Gems
- **CHEQ's 68 decoded XOR strings (`*.On(str, k)`):** Discovered CSS `-electron-corner-smoothing` (`37%` / `system-ui` / `37px` vs. `definitely-not-valid`) + `<webview>.getWebContentsId` to detect Electron-based AI browsers, `document.oai.annotation.{request, registerControls, registerSurface}` for OpenAI Atlas/Codex, `-opera-shader` for Opera Browser Operator, Nanobrowser (`imbddededgmcgfhfpcjmijokokekbkal`), a self-deleting 10 s `document.elementFromPoint` stack-trace trap for `deepestHitAt`, and CapMonster (`__cmRecaptcha2InterceptorInstalled`).
- **Oscilar's 325 KB AssemblyScript WASM:** Full AssemblyScript runtime (`__new`/`__pin`/`__unpin`/`__collect`/`__rtti_base`) with 196 obfuscated exports, 150 KB `code`, and 165 KB `data`.
- **Socure's 27 `*Sensor` classes (`v2.12.0`):** Modular 27-class sensor hierarchy (`AudioSensor` through `WindowSensor`) hiding behind a KYC SDK.
- **ClearSale's `0x3af` automation-driver bitmask:** Compact bitmask encoding Selenium, Phantom, Nightmare, and Cuckoo globals.
- **DoubleVerify's declarative + imperative WebMCP pair:** `dvpf_wmhec` (`querySelectorAll("[toolname]")`) + `dvpf_wmtc` (`navigator.modelContext.getTools()`).
- **Oraami's SHA-256 UUIDv8 IDs:** Deterministic `oraami.protection.{subject,capture}.v1` IDs prefixed `"0aa1"`.
- **Coinbase Sentry separation:** Confirmed `exchange.index.js`'s XHR/Proxy/fingerprint-scope layer is Sentry SDK plumbing, distinct from `fp.coinbase.com` + Turnstile.
