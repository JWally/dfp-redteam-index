# Bot detection results

A storefront denied access and named automation as the reason. Other services returned a risk score or sent an invalid-traffic label to an advertising platform. The runs used different sites and browser configurations, so they cannot establish a detection rate or false-positive rate across products. [Exercise index](README.md#exercise-index)

## Page access and challenges

| Exercise | What happened to the session |
| --- | --- |
| [hCaptcha][hcaptcha-run] | The challenge rendered in a normally launched Chrome session. The interaction ended without a solved token. |
| [HUMAN Security (PerimeterX)][human-block] | One storefront displayed a denial that explicitly named automation. A separate publisher deployment served the requested article. Different sites and run conditions leave the deciding signal unknown. [Publisher run][human-page] |
| [New York Times (DataDome integration)][nyt] | An automated launch received HTTP 403 and a challenge. The same page loaded in a normally launched Chrome session. The comparison did not isolate a single cause. |
| [reCAPTCHA v2 (EveryDollar)][recaptcha] | The checkbox rendered on the hosted login page. The interaction produced no solved token or authenticated session. |

## Scores and classifications

| Exercise | What the service or SDK reported |
| --- | --- |
| [CHEQ][cheq-event] | On an unmodified headless run, the browser sent an advertising event labeled `Invalid_User`. The test did not measure whether the classification affected billing or access. |
| [ClickGUARD][clickguard-label] | The widget returned `confirmed_bot` at `0.86` across the tested variations with an unvalidated site key. One response paired that label with the widget action `allow`. [Response][clickguard-action] |
| [Fingerprint Pro][fingerprint-scores] | The server returned a `suspect_score` of 37 on the baseline and 51 on the modified run, along with different visitor IDs. Several inputs changed together, so the contribution of each is unknown. |
| [ThreatMetrix integration][tmx-comparison] | On the same test estate and IP, the profile reported three inconsistencies for headless Chrome and zero for normally launched Chrome. The exercise did not record a merchant transaction decision. |

## Where the record stops

Keyring recorded two browser inconsistencies and a collector acknowledgement. Sift likewise returned HTTP 200 for a tracking request. Neither report contained the merchant’s decision. [Keyring measurements][keyring-capture] · [Keyring response][keyring-receipt] · [Sift capture][sift]

A disabled Anura instance returned HTTP 403 before profiling began. In the Turnstile exercise, public test keys prescribed the outcomes in advance. These runs give no measure of production classification accuracy. [Anura run][anura] · [Turnstile test scope][turnstile]

[hcaptcha-run]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_CLEAN_LAUNCH_2026_10_31.md#L3-L12
[human-block]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_ASSESSMENT_2026_10_31.md#L7-L21
[human-page]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L64-L69
[nyt]: https://github.com/JWally/dfp-redteam-nytimes/blob/c89abfed3711635e3122eb7b158577f69ecca32b/NYTIMES_ASSESSMENT_2026_10_31.md#L19-L33
[recaptcha]: https://github.com/JWally/dfp-redteam-everydollar/blob/1e64839253e891996a8fbe7bd3004f5993038e8a/RECAPTCHA_DISSECTION_2026_10_31.md#L64-L73
[cheq-event]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/CHEQ_LIVE_2026_12_01.md#L76-L88
[clickguard-label]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L144-L170
[clickguard-action]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L78-L85
[fingerprint-scores]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PRO_LIVEKEY_2026_10_31.md#L65-L79
[tmx-comparison]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/THREATMETRIX_ASSESSMENT_2026_11_01.md#L107-L117
[keyring-capture]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/OAK_LIVE_MITM_2026_12_01.md#L65-L76
[keyring-receipt]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/OAK_LIVE_MITM_2026_12_01.md#L96-L107
[sift]: https://github.com/JWally/dfp-redteam-sift/blob/f73a4f7189de08d07ece8eecfa4ec7427daf990b/SIFT_LIVE_DEPLOYMENTS_2026_11_01.md#L37-L53
[anura]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L13-L27
[turnstile]: https://github.com/JWally/dfp-redteam-turnstile/blob/b06964e1b46794b9756938a0676a3771428bbac1/README.md#L46-L52
