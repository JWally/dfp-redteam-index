# Bot detection results

> **Full tool-by-tool matrix:** For the complete December 3 same-bots matrix (clean Chrome, Puppeteer, Playwright, stealth plugins, rebrowser, Patchright, and Camoufox) and per-tool explanations, see [`guides/BOT_AND_TOOL_MATRIX.md`](guides/BOT_AND_TOOL_MATRIX.md). Back to the [Exercise index](README.md#exercise-index).

A storefront denied access and named automation as the reason. Other services returned a risk score, fired an invalid-traffic label to an ad platform, or split cleanly across browser engines in our December 3 controlled same-bots sweep. Because individual runs hit different sites and tenant policies, these observations show **how specific gates behave**, not a universal vendor detection-rate benchmark.

## Controlled Same-Bots Highlights (December 3, 2026)

Running the exact same automation harness across live public deployments surfaced three sharp architectural lessons (full breakdowns in [`guides/BOT_AND_TOOL_MATRIX.md`](guides/BOT_AND_TOOL_MATRIX.md)):

| Vendor / Deployment | What actually separated tools | Key surprise |
|---|---|---|
| **[HUMAN Security (PX)][human-block]** | **Camoufox passed** (0 collector POSTs) while clean Chrome, Puppeteer, Playwright, stealth, rebrowser, and Patchright all hit the block gate. | The deciding gate was **launch/network identity**, not the client JS telemetry payload. |
| **[Fingerprint Pro v4.1.6][fingerprint-scores]** | Patchright and Camoufox both returned `botd: not detected` (Camoufox `suspectScore: 17`), while standard Puppeteer/Playwright tripped `s157` / automation vectors. | `s157` is an **automation-framework vector**, not an AI-agent marker — and patching out CDP runtime tells drops `botd` to clean. |
| **[Verisoul][verisoul-trace]** | `bot_webdriver` read `0` across every Chromium automation tool; separation came from **cross-realm discrepancies** (`worker_*`, `bot_iframe_tampering`) and CDP/timing tells. | `navigator.webdriver` is functionally dead as a standalone separator. |

## Page access and challenges

| Exercise | What happened to the session |
| --- | --- |
| [hCaptcha][hcaptcha-run] | The challenge rendered in a normally launched Chrome session. The interaction ended without a solved token. |
| [HUMAN Security (PerimeterX)][human-block] | One storefront displayed a denial that explicitly named automation; a separate publisher served the article; in the Dec 3 matrix Camoufox passed while every Chromium build blocked. [Publisher run][human-page] |
| [New York Times (DataDome integration)][nyt] | An automated launch received HTTP 403 and a challenge. The same page loaded in a normally launched Chrome session. |
| [reCAPTCHA v2 (EveryDollar)][recaptcha] | The checkbox rendered on the hosted login page. The interaction produced no solved token or authenticated session. |

## Scores and classifications

| Exercise | What the service or SDK reported |
| --- | --- |
| [CHEQ][cheq-event] | On an unmodified headless run, the browser sent an advertising event labeled `Invalid_User`. Billing/access impact was not measured. |
| [ClickGUARD][clickguard-label] | The widget returned `confirmed_bot` at `0.86` across tested variations with an unvalidated site key, while pairing that label with `allow` on one response. [Response][clickguard-action] |
| [Fingerprint Pro][fingerprint-scores] | Server `suspectScore` rose from `37` on baseline to `51` on the modified run (with a different `visitorId`). In the Dec 3 v4.1.6 matrix, Patchright and Camoufox both cleared `botd` (`not detected`). |
| [ThreatMetrix integration][tmx-comparison] | On the same test estate and IP, the profile reported **3 inconsistencies** for headless Chrome vs. **0** for normally launched Chrome; live payload tampering returned HTTP 400. Merchant transaction verdict was unobserved. |

## Where the record stops

- **Collector receipt ≠ merchant decision:** Keyring recorded two browser inconsistencies and returned HTTP 200; Sift returned a `1×1` pixel; ClearSale, Accertify, NoFraud, and TrafficGuard all returned HTTP 200 on changed payloads. None of those responses reveal what the downstream risk engine decided. [Keyring measurements][keyring-capture] · [Keyring response][keyring-receipt] · [Sift capture][sift]
- **Blocked or prescribed before scoring:** A disabled Anura instance returned HTTP 403 before profiling began; Lunio and Socure required tenant accounts/keys; Turnstile's public test keys prescribed outcomes in advance. [Anura run][anura] · [Turnstile test scope][turnstile]

---

[hcaptcha-run]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_CLEAN_LAUNCH_2026_10_31.md#L3-L12
[human-block]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_ASSESSMENT_2026_10_31.md#L7-L21
[human-page]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L64-L69
[nyt]: https://github.com/JWally/dfp-redteam-nytimes/blob/c89abfed3711635e3122eb7b158577f69ecca32b/NYTIMES_ASSESSMENT_2026_10_31.md#L19-L33
[recaptcha]: https://github.com/JWally/dfp-redteam-everydollar/blob/1e64839253e891996a8fbe7bd3004f5993038e8a/RECAPTCHA_DISSECTION_2026_10_31.md#L64-L73
[cheq-event]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/CHEQ_LIVE_2026_12_01.md#L76-L88
[clickguard-label]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L144-L170
[clickguard-action]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L78-L85
[fingerprint-scores]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PRO_LIVEKEY_2026_10_31.md#L65-L79
[verisoul-trace]: https://github.com/JWally/dfp-redteam-verisoul/blob/d47cf1b82cf8c24246dbc2a38d7ab046594b5699/VERISOUL_DETECTION_TRACE_2026_12_03.md#L13-L30
[tmx-comparison]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/THREATMETRIX_ASSESSMENT_2026_11_01.md#L107-L117
[keyring-capture]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/OAK_LIVE_MITM_2026_12_01.md#L65-L76
[keyring-receipt]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/OAK_LIVE_MITM_2026_12_01.md#L96-L107
[sift]: https://github.com/JWally/dfp-redteam-sift/blob/f73a4f7189de08d07ece8eecfa4ec7427daf990b/SIFT_LIVE_DEPLOYMENTS_2026_11_01.md#L37-L53
[anura]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L13-L27
[turnstile]: https://github.com/JWally/dfp-redteam-turnstile/blob/b06964e1b46794b9756938a0676a3771428bbac1/README.md#L46-L52
