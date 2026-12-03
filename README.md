# Device fingerprinting and bot detection

These red-team exercises follow the data a browser supplies to a fraud or bot-detection service. We ask what the client collects, how the service handles changed measurements, and who issues the identifier or proof a site relies on.

A collector’s HTTP 200 establishes receipt. A claim that a site allowed or blocked a visit needs evidence from the protected page or action. The companion report compares the runs that exposed a score, a classification or an access decision. [Bot detection results](BOT_DETECTION_RANKING_2026_12_02.md)

## Exercise index

The table covers 45 exercises in 35 repositories as of December 3, 2026. **Original** is the study’s first published numeric grade. **Reviewed** scores the work demonstrated on client-side encodings, cryptography and proof code on a scale of 1–10. Numeric grades run highest first. Ties and studies without numeric grades are alphabetical. [Grading notes](#grading-notes)

| Exercise | Original | Reviewed | Client-side finding | Service or site outcome |
| --- | ---: | ---: | --- | --- |
| [TikTok web][tiktok] | 9.5 | 9 | The signing virtual machine and its wrappers ran together. Part of the signed payload remained opaque. | All API calls terminated locally. |
| [Stytch][stytch] | 9 | 8 | Tracing the compiled client revealed how to decrypt the telemetry across multiple captures. | Submissions went to a local receiver. [Test scope][stytch-scope] |
| [Verisoul][verisoul] | 9.5 | 8 | An independent decoder matched a capture byte for byte. A December trace recorded two 212-field reports in one page load. [Trace][verisoul-trace] | The trace used a local receiver. |
| [Castle][castle] | 8 | 7 | The outer token could be decoded and rebuilt. Several inner fields still used an unresolved encoding. | The study did not verify how the risk service scored the token. [Scope][castle-limit] |
| [Forter][forter] | 7 | 7 | The decoder recovered the event data and the encoder rebuilt a changed event in the original format. | Local round trip only. |
| [Oscilar][oscilar] | 7.5 | 7 | The reconstructed cipher state matched the first output block. Later blocks diverged. | A local receiver handled the SDK traffic. [Test scope][oscilar-scope] |
| [Arkose Labs (FunCaptcha)][arkose] | 7 | 5 | Recomputed hashes matched the integrity fields. Forty-seven controlled variations linked browser inputs to fingerprint fields. | The original and altered requests both received HTTP 400 in the test context. [Responses][arkose-response] |
| [ClickGUARD][clickguard] | — | 5 | An independent implementation matched the WebAssembly proof-of-work calculation on four test cases. | The widget returned `confirmed_bot` at `0.86` throughout the test. [Responses][clickguard-label] |
| [Fingerprint Pro][fingerprint] | — | 4 | The capture contained 153 top-level fields, including 145 numbered signal records. The outer encoding was partly understood. [Captured record][fingerprint-record] | The server returned suspect scores of 37 and 51 in a separate comparison. [Scores][fingerprint-scores] |
| [HUMAN Security (PerimeterX)][human] | 4 | 4 | Decoding the transport exposed 189 signals. About 75 were identified by name. | One storefront explicitly blocked automation. A different deployment served the article. [Block][human-block] · [Article][human-page] |
| [SEON][seon] | 7 | 4 | The obfuscated client yielded a readable fingerprint record before encryption. The custom cipher remains unresolved. | Collection ran locally. |
| [Akamai Bot Manager][akamai] | 3 | 3 | About 90 fields were visible before encryption. The outer message format was identified. | The service issued session cookies. Its risk decision was unobserved. |
| [DataDome][datadome] | 2 | 3 | The decoder recovered fields from v5.6.6. It failed on v5.11.2, which remains unrated. | The later collector issued a cookie. Access to a protected resource was untested. [Response][datadome-response] |
| [Kraken Pro][kraken] | 6 | 3 | The reconstructed proof-of-work calculation passed synthetic challenges. | A live challenge required an authenticated session. |
| [Riskified][riskified] | 5 | 3 | Encoding and then decoding a reconstructed event returned identical JSON. | The test ran locally. [Test scope][riskified-limit] |
| [ThreatMetrix][threatmetrix] | — | 3 | One beacon encoding passed a round-trip check. A later deployment yielded a partially decoded profile message. [Follow-up][tmx-deployment] | The test integration reported three inconsistencies on one launch and zero on another. [Profiles][tmx-comparison] |
| [Button Solutions][button] (private) | 1 | 2 | The decoder recovered 101 browser records. [Public summary][button-public] | The service issued a cookie. The run stopped before a page-access decision. |
| [CHEQ][cheq] | 2 | 2 | The client’s string encoding was recovered. A separate server-issued token stayed opaque. | On a headless run, the browser sent the ad platform an `Invalid_User` event. [Event][cheq-event] |
| [ClearSale][clearsale] | 1 | 2 | Recomputing the graphics renderer hash produced the exact value sent by the SDK. | The sandbox collector acknowledged changed reports with HTTP 200. [Responses][clearsale-response] |
| [Keyring Oak][oak] | 6 | 2 | The method used in development also recovered the deployed SDK’s device report. | The live collector acknowledged a changed report with HTTP 200. |
| [Accertify (InAuth InBrowser)][accertify] | 1 | 1 | A single fixed encoding accounted for the device fields captured on two deployments. | The collector acknowledged a changed report with HTTP 200. |
| [Adscore][adscore] | — | N/A | The browser received its server-observed IP address and a hash. | Reading the score required API credentials. |
| [Anura][anura] | — | Unrated | The disabled instance prevented a payload capture. | HTTP 403 with `Instance disabled`. |
| [Binance][binance] | 5 | N/A | Changing browser inputs changed the fingerprint hash. The calculation itself was not reconstructed. | No account or risk decision was observed. |
| [ClickCease][clickcease] | — | N/A | The conversion report contained a referrer, a fingerprint field and time spent. | HTTP 204 with an empty body. |
| [ClickPatrol][clickpatrol] | — | N/A | The tracking request exposed the visitor and session IDs. | The collector acknowledged the request with HTTP 200. |
| [Cloudflare Turnstile][turnstile] | — | N/A | The widget ran with public test keys. | The keys prescribed the outcomes. Production verification was outside scope. |
| [Coinbase][coinbase] | — | N/A | The exchange bundles inspected in the study used a device ID for analytics. | The public site presented a Cloudflare challenge. |
| [Deduce][deduce] | — | N/A | The documented integration used a browser pixel for collection. | The risk API runs server to server. The exercise reviewed its documentation. |
| [DoubleVerify][doubleverify] | — | N/A | The publisher tag exposed readable brand-safety and viewability data. | The impression request received HTTP 204. |
| [hCaptcha][hcaptcha] | — | Unrated | The study identified the encrypted challenge request and the module that handled it. The request contents stayed opaque. | The challenge rendered. The exercise ended without a solved token. [Widget run][hcaptcha-run] |
| [iovation (TruValidate)][iovation] | 1 | N/A / Unrated | The device signals were readable JSON (N/A). A separate device fingerprint remained sealed (unrated). | The service issued the session identifier. The merchant risk decision was unobserved. |
| [Kasada][kasada] | 4 | N/A | The token under review came from the server, so issuance required no client-side reconstruction. | A fresh integrity token was returned. Its use for a protected application action was untested. |
| [Keyring OICU (development)][oicu] | 2 | — | The development test traced the signed device report. [Original grade][oicu-original] | The test integration returned a new device ID. The risk decision was unmeasured. |
| [Kount][kount] | 0.5 | N/A | The test collector received plaintext device fields alongside a separate device identifier. | The service validated the identifier. Merchant risk scoring was outside scope. |
| [Lunio][lunio] | — | Unrated | The client script required an account. No payload was captured. | The score request received HTTP 403. |
| [New York Times (DataDome integration)][nyt] | — | N/A | The site integration used DataDome at the edge and a separate server-side paywall meter. | An automated launch received HTTP 403. A normally launched Chrome session loaded the page. |
| [NoFraud][nofraud] | 0.5 | N/A | The device report was plaintext JSON with hashes of browser measurements. | The collector issued a fresh identifier. The merchant decision was unobserved. [Response][nofraud-response] |
| [Ravelin][ravelin] | — | N/A | The published SDK generates a device ID in the browser. Card-data encryption belongs to a separate module. | Source review only. |
| [reCAPTCHA v2 (EveryDollar)][recaptcha] | — | N/A | The study followed the checkbox challenge in EveryDollar’s hosted login. | The interaction ended without a solved token. |
| [Sardine][sardine] (private) | — | — | The report covers device fingerprinting and behavioral telemetry in the web SDK. | Local collection study. |
| [Sift][sift] | — | N/A | The device ID and browser fields were readable in the tracking request. | The collector returned HTTP 200. No merchant risk score was recorded. |
| [Socure][socure] | — | Unrated | The public SDK exposed the session-token interface. | A live capture required a tenant key. |
| [Spider AF][spider] | — | N/A | The tracking request carried readable browser and page fields. | The service returned instructions for which advertising tags to run. |
| [TrafficGuard][trafficguard] | — | N/A | The device report included an explicit headless-browser flag. | The collector acknowledged a changed report with HTTP 200. |

## Grading notes

- **1–2** covers a simple encoding, a single calculation, or the application of a previously verified method.
- **3–5** covers reconstructing a data format across several steps, mapping an obfuscated client, or reproducing part of a proof.
- **6–8** requires substantial reconstruction of compiled code, a cipher or a token format, checked against captures or a local round trip.
- **9–10** requires several interdependent layers to run together and reproduce the client’s output.

**N/A** means the part examined required no cryptographic reconstruction. **Unrated** means a relevant component remained unresolved or inaccessible. A dash means there is no individual grade on record for that column.

The earlier scorecard preserves the original resistance estimates and the separate workload calculation based on scripts, phases and commits. Some workloads cover several vendors in one repository. [Historical scorecard][history]

[tiktok]: https://github.com/JWally/dfp-redteam-tiktok-web/blob/42786bccc1789ea97e0fd4f39e32063601995c5a/TIKTOK_GNARLY_RUNNER_2026_10_26.md#L62-L74
[stytch]: https://github.com/JWally/dfp-redteam-stytch/blob/9418c90323f125463cdf2b4b866decc63d344a08/README.md#L15-L36
[stytch-scope]: https://github.com/JWally/dfp-redteam-stytch/blob/9418c90323f125463cdf2b4b866decc63d344a08/README.md#L99-L107
[verisoul]: https://github.com/JWally/dfp-redteam-verisoul/blob/d47cf1b82cf8c24246dbc2a38d7ab046594b5699/VERISOUL_WRITEUP_2026_10_25.md#L27-L38
[verisoul-trace]: https://github.com/JWally/dfp-redteam-verisoul/blob/d47cf1b82cf8c24246dbc2a38d7ab046594b5699/VERISOUL_DETECTION_TRACE_2026_12_03.md#L13-L30
[castle]: https://github.com/JWally/dfp-redteam-castle/blob/039514df28b9e86625b54d3da1fee3f9d832273c/CASTLE_XCOM_PRODUCTION_2026_11_02.md#L80-L102
[castle-limit]: https://github.com/JWally/dfp-redteam-castle/blob/039514df28b9e86625b54d3da1fee3f9d832273c/CASTLE_XCOM_PRODUCTION_2026_11_02.md#L96-L105
[forter]: https://github.com/JWally/dfp-redteam-forter/blob/96d1a1fbcb076ecc1a8cf189cbabe9d4f2d0dfe7/FORTER_DECRYPT_2026_11_01.md#L43-L60
[oscilar]: https://github.com/JWally/dfp-redteam-oscilar/blob/99095ab63125e5438a22518d91e7609d8391470a/OSCILAR_CRYPTO_DEEP_2026_10_25.md#L15-L31
[oscilar-scope]: https://github.com/JWally/dfp-redteam-oscilar/blob/99095ab63125e5438a22518d91e7609d8391470a/README.md#L97-L105
[arkose]: https://github.com/JWally/dfp-redteam-arkose/blob/1b6b42438cd4277e3a1e258c7c58cd0eab3377c9/README.md#L29-L43
[arkose-response]: https://github.com/JWally/dfp-redteam-arkose/blob/1b6b42438cd4277e3a1e258c7c58cd0eab3377c9/README.md#L106-L109
[clickguard]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L60-L75
[clickguard-label]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L144-L170
[fingerprint]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PLAINTEXT_PAYLOAD_2026_11_01.md#L49-L70
[fingerprint-record]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/artifacts/plaintext/shipped-payload-plaintext.json
[fingerprint-scores]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PRO_LIVEKEY_2026_10_31.md#L65-L79
[human]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L80-L95
[human-block]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_ASSESSMENT_2026_10_31.md#L7-L21
[human-page]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L64-L69
[seon]: https://github.com/JWally/dfp-redteam-seon/blob/69871bb0fee0ee67977c17dde6d6105776ef5a0c/SEON_WRITEUP_2026_10_31.md#L115-L123
[akamai]: https://github.com/JWally/dfp-redteam-akamai-botmanager/blob/5e2b873f7faa89a1d2e9e2413d93d997ecea476c/README.md#L8-L28
[datadome]: https://github.com/JWally/dfp-redteam-datadome/blob/e000a31f9dc3db6d140e742740af9ae59229c8f9/README.md#L71-L88
[datadome-response]: https://github.com/JWally/dfp-redteam-datadome/blob/e000a31f9dc3db6d140e742740af9ae59229c8f9/README.md#L90-L95
[kraken]: https://github.com/JWally/dfp-redteam-kraken/blob/f5f09981c817c2e1d1c3267db6ebccfa017c6c52/KRAKEN_POW_DEEP_2026_11_01.md#L80-L85
[riskified]: https://github.com/JWally/dfp-redteam-riskified/blob/3009df8913541c955653a211e48dcc7ba7ac4e97/RISKIFIED_ASSESSMENT_2026_11_01.md#L58-L68
[riskified-limit]: https://github.com/JWally/dfp-redteam-riskified/blob/3009df8913541c955653a211e48dcc7ba7ac4e97/RISKIFIED_ASSESSMENT_2026_11_01.md#L83-L91
[threatmetrix]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/README.md#L58-L68
[tmx-deployment]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/TMX_ALOYOGA_LIVE_2026_12_02.md#L96-L110
[tmx-comparison]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/THREATMETRIX_ASSESSMENT_2026_11_01.md#L107-L117
[button]: https://github.com/JWally/dfp-redteam-button-solutions/blob/56ca27cfee7483148232b804a88f3ef73294262e/runs/2026-12-02/RUN.md#L96-L107
[button-public]: https://github.com/JWally/dfp-redteam-index/blob/45ea2b61a2fb6923b01cfdb9214f66b153742256/README.md#L39
[cheq]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/README.md#L26-L33
[cheq-event]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/CHEQ_LIVE_2026_12_01.md#L76-L88
[clearsale]: https://github.com/JWally/dfp-redteam-clearsale/blob/1ce6df38b972946477b633cf6f4c3016a1a9f275/CLEARSALE_BREAK_2026_11_02.md#L82-L108
[clearsale-response]: https://github.com/JWally/dfp-redteam-clearsale/blob/1ce6df38b972946477b633cf6f4c3016a1a9f275/CLEARSALE_BREAK_2026_11_02.md#L61-L66
[oak]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/README.md#L5-L24
[accertify]: https://github.com/JWally/dfp-redteam-accertify-inauth/blob/6e301ef30b2840863c1ec0fdb58d48a77fe2dc8e/README.md#L14-L29
[adscore]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L47-L57
[anura]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L13-L27
[binance]: https://github.com/JWally/dfp-redteam-binance/blob/b9d4a280924e44aab512cf99ec3cb60e46c5592b/BINANCE_ASSESSMENT_2026_10_31.md#L78-L88
[clickcease]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L55-L70
[clickpatrol]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L36-L45
[turnstile]: https://github.com/JWally/dfp-redteam-turnstile/blob/b06964e1b46794b9756938a0676a3771428bbac1/README.md#L46-L52
[coinbase]: https://github.com/JWally/dfp-redteam-coinbase/blob/83df2eebd2e90647e87261a2a420ae30f8da89af/COINBASE_ASSESSMENT_2026_10_31.md#L19-L36
[deduce]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L45-L55
[doubleverify]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L19-L34
[hcaptcha]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_ASSESSMENT_2026_10_31.md#L64-L85
[hcaptcha-run]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_CLEAN_LAUNCH_2026_10_31.md#L3-L12
[iovation]: https://github.com/JWally/dfp-redteam-iovation-truvalidate/blob/5792d21ebd5abc5ae4cc0bdfd6c24fa2b43e15ff/IOVATION_TRUVALIDATE_2026_12_01.md#L83-L92
[kasada]: https://github.com/JWally/dfp-redteam-kasada/blob/b1e6a96c4e2dd99b5d5c7c7b36fed2a6a64dbeaa/KASADA_DEEP_CT_MINT_2026_11_01.md#L61-L62
[oicu]: https://github.com/JWally/dfp-redteam-keyring-oicu/blob/a0cbbaf43d95225033816ecf2525e02484aa474a/README.md#L7-L33
[oicu-original]: https://github.com/JWally/dfp-redteam-tiktok-web/blob/42786bccc1789ea97e0fd4f39e32063601995c5a/CROSS_VENDOR_CRACK_TABLE_2026_10_26.md#L40
[kount]: https://github.com/JWally/dfp-redteam-kount/blob/d7f41009840c3d99bb661eaa047194974fed8a2c/KOUNT_BREAK_2026_11_02.md#L83-L91
[lunio]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L272-L276
[nyt]: https://github.com/JWally/dfp-redteam-nytimes/blob/c89abfed3711635e3122eb7b158577f69ecca32b/NYTIMES_ASSESSMENT_2026_10_31.md#L19-L33
[nofraud]: https://github.com/JWally/dfp-redteam-nofraud/blob/d1319cf4ee112d1a668b07f66443e61f7c174c85/NOFRAUD_BREAK_2026_11_02.md#L78-L86
[nofraud-response]: https://github.com/JWally/dfp-redteam-nofraud/blob/d1319cf4ee112d1a668b07f66443e61f7c174c85/NOFRAUD_BREAK_2026_11_02.md#L74-L86
[ravelin]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L10-L30
[recaptcha]: https://github.com/JWally/dfp-redteam-everydollar/blob/1e64839253e891996a8fbe7bd3004f5993038e8a/RECAPTCHA_DISSECTION_2026_10_31.md#L64-L73
[sardine]: https://github.com/JWally/dfp-redteam-sardine/blob/765b51d01bb2b26aa5a9d40cd6936fa04fa2bc33/README.md
[sift]: https://github.com/JWally/dfp-redteam-sift/blob/f73a4f7189de08d07ece8eecfa4ec7427daf990b/SIFT_LIVE_DEPLOYMENTS_2026_11_01.md#L37-L53
[socure]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L32-L43
[spider]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L72-L90
[trafficguard]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L29-L45
[history]: https://github.com/JWally/dfp-redteam-index/blob/45ea2b61a2fb6923b01cfdb9214f66b153742256/README.md#L6-L48
