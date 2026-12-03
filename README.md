# Device fingerprinting and bot detection

These red-team exercises follow the data a browser supplies to a fraud or bot-detection service. We ask what the client collects, how the service handles changed measurements, and who issues the identifier or proof a site relies on.

The companion report compares the runs that exposed a score, a classification or an access decision. [Bot detection results](BOT_DETECTION_RANKING_2026_12_02.md)

## Exercise index

The table covers 44 exercises in 34 repositories as of December 3, 2026. The **reviewed grade** measures work on client-side encodings, cryptography and proof code on a scale of 1–10. Numeric grades run highest first. Ties and studies without numeric grades are alphabetical. [Grading notes](#grading-notes)

- **Payload** 🟢 Read the report from a captured request or traced its final plaintext to that request. 🟡 Read only part, decoded only some tested versions, or recovered a local record without a matching request. 🔴 Tried to capture or decode the report and recovered no readable contents.
- **Decision** 🟢 Observed access to a protected page or action, or a change in the final verdict. 🟡 Observed a change in a score, a reported anomaly count or a challenge step. 🔴 Tested for approval and the service still rejected or blocked the attempt.

A dash (—) means the exercise did not test that question or could not reach the relevant service. A collector receipt, cookie, token or device ID alone leaves approval unverified.

| Exercise | Reviewed | Could we read the outbound payload? | Did we get approval or influence a decision? |
| --- | ---: | --- | --- |
| [TikTok web][tiktok] | 9 | 🟡 Ran the signing virtual machine and its wrappers locally. Some fields in the signed output stayed opaque. | — All API calls ended at a local receiver. |
| [Stytch][stytch] | 8 | 🟢 Traced the compiled client and decrypted several outbound telemetry requests. | — The SDK sent the requests to a local receiver. [Test scope][stytch-scope] |
| [Verisoul][verisoul] | 8 | 🟢 An independent decoder matched the SDK’s plaintext byte for byte. A later trace captured two 212-field reports. [Trace][verisoul-trace] | — The trace used a local receiver. |
| [Castle][castle] | 7 | 🟡 Decoded and rebuilt the outer token. Several inner fields stayed opaque. | — The exercise did not measure how the risk service scored the token. [Scope][castle-limit] |
| [Forter][forter] | 7 | 🟢 Decoded a captured event request and re-encoded a changed event locally. | — The changed event was tested locally. |
| [Oscilar][oscilar] | 7 | 🟡 Read the fingerprint in SDK memory. Only the first ciphertext block matched the reconstruction. | — A local receiver handled the traffic. [Test scope][oscilar-scope] |
| [Arkose Labs (FunCaptcha)][arkose] | 5 | 🟢 Read the full browser-data record before encryption, matched it to the outgoing envelope and mapped fields across 47 controlled variations. | 🔴 Original and altered requests both returned “DENIED ACCESS” from this test origin. The effect of the payload change could not be isolated. [Responses][arkose-response] |
| [ClickGUARD][clickguard] | 5 | 🟢 Read the 31 KB challenge body and verified the proof-of-work calculation on four test cases. [Capture][clickguard-label] | 🟡 The widget returned both allow and block actions. Its risk label stayed `confirmed_bot` at 0.86. Site access was untested. [Widget responses][clickguard-action] |
| [Fingerprint Pro][fingerprint] | 4 | 🟢 Read all 153 top-level fields at the SDK’s final encoder in a local capture. [Captured record][fingerprint-record] | 🟡 The server’s suspect score rose from 37 to 51 when several inputs changed. Approval was untested. [Scores][fingerprint-scores] |
| [HUMAN Security (PerimeterX)][human] | 4 | 🟡 Decoded the transport and identified about 75 of 189 signals. Some inner values stayed opaque. | 🟢 A protected publisher article loaded with an unmodified report. A separate storefront blocked the visit. [Article][human-page] · [Block][human-block] |
| [SEON][seon] | 4 | 🟡 Read the full fingerprint before the SDK created its encrypted session string. No outbound submission was matched to that record. | — The SDK ran locally. The exercise did not call the risk API. |
| [Akamai Bot Manager][akamai] | 3 | 🟢 Read the full sensor report before encryption and captured the corresponding sealed POST. [Capture][akamai-capture] | — The service issued session cookies. The exercise did not test access. |
| [DataDome][datadome] | 3 | 🟡 Decoded the captured v5.6.6 report. The v5.11.2 report stayed opaque. | — The later collector issued a cookie. The exercise did not test a protected page. [Response][datadome-response] |
| [Kraken Pro][kraken] | 3 | 🟡 Reconstructed the proof format using synthetic challenges. No authenticated live proof was captured. | — The test could not reach the challenge without an authenticated session. |
| [Riskified][riskified] | 3 | 🟡 A reconstructed event survived local encoding and decoding. No outbound event was captured. [Test scope][riskified-limit] | — The comparison ran locally. |
| [ThreatMetrix][threatmetrix] | 3 | 🟡 Verified one beacon format locally and decoded part of a later deployment’s profile message. [Follow-up][tmx-deployment] | 🟡 The test integration reported three inconsistencies on one launch and zero on another. The merchant verdict was unobserved. [Profiles][tmx-comparison] |
| [CHEQ][cheq] | 2 | 🟡 Read device IDs and an outgoing analytics event. The monitoring request carried an opaque token. [Event][cheq-event] | 🔴 The classifier still reported invalid traffic after the device identity changed. [Comparison][cheq-comparison] |
| [ClearSale][clearsale] | 2 | 🟢 Read the outbound sandbox report and independently matched its graphics-renderer hash. | — The sandbox collector returned HTTP 200 for changed reports. [Responses][clearsale-response] |
| [Keyring][keyring] | 2 | 🟢 Read the full device report at the encryption step and captured the sealed POST from the same page load. [Capture][keyring-send] | — The collector returned HTTP 200 for a changed report. |
| [Accertify (InAuth InBrowser)][accertify] | 1 | 🟢 Decoded the device fields in reports captured on two deployments. | — The collector returned HTTP 200 for a changed report. |
| [Adscore][adscore] | N/A | 🟡 Captured network probes that returned an IP address and a hash. The study did not recover a full scoring request. | — Reading the score required an API key. |
| [Anura][anura] | Unrated | 🔴 The instance returned HTTP 403 before a report could be captured. | — The instance was disabled. |
| [Binance][binance] | N/A | 🟡 Read the stored browser fingerprint and saw its hash change. The exercise did not match it to an outbound report. | — The exercise did not test whether the change affected access or risk. |
| [ClickCease][clickcease] | N/A | 🟢 Read the referrer, fingerprint field and time spent in the conversion request. | — The collector returned HTTP 204 with an empty body. |
| [ClickPatrol][clickpatrol] | N/A | 🟢 Read the visitor and session IDs in the tracking request. | — The collector returned HTTP 200. |
| [Cloudflare Turnstile][turnstile] | N/A | 🔴 The capture showed the widget and a test token. The challenge data stayed opaque. [Test scope][turnstile-scope] | — Public test keys prescribed the outcomes. |
| [Coinbase][coinbase] | N/A | — The exchange study traced an analytics ID. It did not capture a device-fingerprinting report. | — The public site presented a challenge. The exercise stopped there. [Test scope][coinbase-scope] |
| [Deduce][deduce] | N/A | — Documentation described the collection pixel. The exercise did not capture a request. | — The exercise reviewed the server-side risk API documentation. |
| [DoubleVerify][doubleverify] | N/A | 🟡 Read the impression ID in the outgoing request. The brand-safety and viewability data came back in responses. | — The impression endpoint returned HTTP 204. |
| [hCaptcha][hcaptcha] | Unrated | 🔴 Captured the encrypted challenge request. Its fingerprint fields stayed opaque. | 🟡 One run got a retry message. Another reached a visual challenge. Neither produced a solved token. [Widget run][hcaptcha-run] |
| [iovation (TruValidate)][iovation] | N/A / Unrated | 🟡 Read one device message as JSON. The separate fingerprint report stayed encrypted. | — The service issued a session ID. The merchant verdict was unobserved. |
| [Kasada][kasada] | N/A | 🟡 Read the outgoing proof-of-work header. The initial sensor request stayed encrypted. [Wire capture][kasada-wire] | — The integrity service issued a token. The exercise did not use it for a protected action. |
| [Keyring OICU (development)][oicu] | — | 🟢 The development build sent a plaintext copy of the fingerprint in a separate request. [Development build][oicu-wire] | — The service stored the changed private-browsing flag. Its reported inconsistency count stayed at zero. The exercise did not measure approval. [Profile comparison][oicu-profile] |
| [Kount][kount] | N/A | 🟢 Read plaintext device fields and a separate device ID in the request. | — The service validated the ID. The exercise did not measure merchant scoring. |
| [Lunio][lunio] | Unrated | 🔴 The account requirement prevented capture of a device report. | — The score endpoint required an account and returned HTTP 403. |
| [New York Times (DataDome integration)][nyt] | N/A | — This site-access study did not capture the DataDome fingerprint report. | 🟢 One visit received HTTP 403. The comparison visit loaded the same page. Subscriber access was untested. |
| [NoFraud][nofraud] | N/A | 🟢 Read the outgoing device JSON, including hashes of browser measurements. | — The collector issued a new ID. The merchant verdict was unobserved. [Response][nofraud-response] |
| [Ravelin][ravelin] | N/A | — Source review identified a browser-generated device ID. No request was captured. | — The study did not exercise a merchant integration. |
| [reCAPTCHA v2 (EveryDollar)][recaptcha] | N/A | 🔴 The capture attempt ended before the widget submitted a challenge response. | 🔴 The checkbox interaction produced no solved token. The login did not progress. |
| [Sardine][sardine] (private) | — | 🟢 Decoded a report sent by the real SDK to a local receiver. [Local capture][sardine-capture] | — The receiver was local. |
| [Sift][sift] | N/A | 🟢 Read device and browser fields from the outgoing tracking request. | — The collector returned a one-pixel image. No merchant score was observed. |
| [Socure][socure] | Unrated | — The study inspected the public SDK. A tenant key was required for a live capture. | — No tenant verdict was available. |
| [Spider AF][spider] | N/A | 🟢 Read the browser and page fields in the tracking request. | — The response specified which advertising tags to run. |
| [TrafficGuard][trafficguard] | N/A | 🟢 Read the submitted device report, including its headless-browser flag. | — The collector returned HTTP 200 for a changed report. |

## Grading notes

- **1–2** covers a simple encoding, a single calculation, or the application of a previously verified method.
- **3–5** covers reconstructing a data format across several steps, mapping an obfuscated client, or reproducing part of a proof.
- **6–8** requires substantial reconstruction of compiled code, a cipher or a token format, checked against captures or a local round trip.
- **9–10** requires several interdependent layers to run together and reproduce the client’s output.

**N/A** means the part examined required no cryptographic reconstruction. **Unrated** means a relevant component remained unresolved or inaccessible. A dash means the exercise has no reviewed grade on record.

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
[clickguard-action]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L78-L90
[fingerprint]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PLAINTEXT_PAYLOAD_2026_11_01.md#L49-L70
[fingerprint-record]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/artifacts/plaintext/shipped-payload-plaintext.json
[fingerprint-scores]: https://github.com/JWally/dfp-redteam-fingerprint-pro/blob/c2e410a12e9138711de30657152ae3d674e79abe/FINGERPRINT_PRO_LIVEKEY_2026_10_31.md#L65-L79
[human]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L80-L95
[human-block]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_ASSESSMENT_2026_10_31.md#L7-L21
[human-page]: https://github.com/JWally/dfp-redteam-human-px/blob/3d799d5919f2a569e4d24574a9306187862ad4c9/HUMAN_PX_PRODUCTION_2026_11_02.md#L64-L69
[seon]: https://github.com/JWally/dfp-redteam-seon/blob/69871bb0fee0ee67977c17dde6d6105776ef5a0c/SEON_WRITEUP_2026_10_31.md#L115-L123
[akamai]: https://github.com/JWally/dfp-redteam-akamai-botmanager/blob/5e2b873f7faa89a1d2e9e2413d93d997ecea476c/README.md#L8-L28
[akamai-capture]: https://github.com/JWally/dfp-redteam-akamai-botmanager/blob/5e2b873f7faa89a1d2e9e2413d93d997ecea476c/AKAMAI_BOTMANAGER_2026_12_01.md#L67-L84
[datadome]: https://github.com/JWally/dfp-redteam-datadome/blob/e000a31f9dc3db6d140e742740af9ae59229c8f9/README.md#L71-L88
[datadome-response]: https://github.com/JWally/dfp-redteam-datadome/blob/e000a31f9dc3db6d140e742740af9ae59229c8f9/README.md#L90-L95
[kraken]: https://github.com/JWally/dfp-redteam-kraken/blob/f5f09981c817c2e1d1c3267db6ebccfa017c6c52/KRAKEN_POW_DEEP_2026_11_01.md#L80-L85
[riskified]: https://github.com/JWally/dfp-redteam-riskified/blob/3009df8913541c955653a211e48dcc7ba7ac4e97/RISKIFIED_ASSESSMENT_2026_11_01.md#L58-L68
[riskified-limit]: https://github.com/JWally/dfp-redteam-riskified/blob/3009df8913541c955653a211e48dcc7ba7ac4e97/RISKIFIED_ASSESSMENT_2026_11_01.md#L83-L91
[threatmetrix]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/README.md#L58-L68
[tmx-deployment]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/TMX_ALOYOGA_LIVE_2026_12_02.md#L96-L110
[tmx-comparison]: https://github.com/JWally/dfp-redteam-threatmetrix/blob/cf1bcf54feef9f6c2f48e0ffb3c6bf40d64069a6/THREATMETRIX_ASSESSMENT_2026_11_01.md#L107-L117
[cheq]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/README.md#L26-L33
[cheq-event]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/CHEQ_LIVE_2026_12_01.md#L76-L88
[cheq-comparison]: https://github.com/JWally/dfp-redteam-cheq/blob/a5949d1ba7a22cf4b19fc9662b3b878dfa097c94/CHEQ_LIVE_2026_12_01.md#L119-L127
[clearsale]: https://github.com/JWally/dfp-redteam-clearsale/blob/1ce6df38b972946477b633cf6f4c3016a1a9f275/CLEARSALE_BREAK_2026_11_02.md#L82-L108
[clearsale-response]: https://github.com/JWally/dfp-redteam-clearsale/blob/1ce6df38b972946477b633cf6f4c3016a1a9f275/CLEARSALE_BREAK_2026_11_02.md#L61-L66
[keyring]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/README.md#L5-L24
[keyring-send]: https://github.com/JWally/dfp-redteam-keyring-oak/blob/470c9208c3c126c9a23903216b665c1e400bd806/OAK_LIVE_MITM_2026_12_01.md#L83-L88
[accertify]: https://github.com/JWally/dfp-redteam-accertify-inauth/blob/6e301ef30b2840863c1ec0fdb58d48a77fe2dc8e/README.md#L14-L29
[adscore]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L47-L57
[anura]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L13-L27
[binance]: https://github.com/JWally/dfp-redteam-binance/blob/b9d4a280924e44aab512cf99ec3cb60e46c5592b/BINANCE_ASSESSMENT_2026_10_31.md#L78-L88
[clickcease]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L55-L70
[clickpatrol]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L36-L45
[turnstile]: https://github.com/JWally/dfp-redteam-turnstile/blob/b06964e1b46794b9756938a0676a3771428bbac1/README.md#L46-L52
[turnstile-scope]: https://github.com/JWally/dfp-redteam-turnstile/blob/b06964e1b46794b9756938a0676a3771428bbac1/README.md#L56-L62
[coinbase]: https://github.com/JWally/dfp-redteam-coinbase/blob/83df2eebd2e90647e87261a2a420ae30f8da89af/COINBASE_ASSESSMENT_2026_10_31.md#L19-L36
[coinbase-scope]: https://github.com/JWally/dfp-redteam-coinbase/blob/83df2eebd2e90647e87261a2a420ae30f8da89af/COINBASE_ASSESSMENT_2026_10_31.md#L111-L118
[deduce]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L45-L55
[doubleverify]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L19-L34
[hcaptcha]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_ASSESSMENT_2026_10_31.md#L64-L85
[hcaptcha-run]: https://github.com/JWally/dfp-redteam-hcaptcha/blob/e8892ab06dd6a9391565dbb7a105b04645e0cce3/HCAPTCHA_CLEAN_LAUNCH_2026_10_31.md#L3-L12
[iovation]: https://github.com/JWally/dfp-redteam-iovation-truvalidate/blob/5792d21ebd5abc5ae4cc0bdfd6c24fa2b43e15ff/IOVATION_TRUVALIDATE_2026_12_01.md#L83-L92
[kasada]: https://github.com/JWally/dfp-redteam-kasada/blob/b1e6a96c4e2dd99b5d5c7c7b36fed2a6a64dbeaa/KASADA_DEEP_CT_MINT_2026_11_01.md#L61-L62
[kasada-wire]: https://github.com/JWally/dfp-redteam-kasada/blob/b1e6a96c4e2dd99b5d5c7c7b36fed2a6a64dbeaa/KASADA_MERCHANT_PASS_2026_10_31.md#L26-L45
[oicu]: https://github.com/JWally/dfp-redteam-keyring-oicu/blob/a0cbbaf43d95225033816ecf2525e02484aa474a/README.md#L7-L33
[oicu-wire]: https://github.com/JWally/dfp-redteam-keyring-oicu/blob/a0cbbaf43d95225033816ecf2525e02484aa474a/OICU_LIBRARY_MITM_2026_10_25.md#L22-L42
[oicu-profile]: https://github.com/JWally/dfp-redteam-keyring-oicu/blob/a0cbbaf43d95225033816ecf2525e02484aa474a/OICU_LIBRARY_MITM_2026_10_25.md#L109-L116
[kount]: https://github.com/JWally/dfp-redteam-kount/blob/d7f41009840c3d99bb661eaa047194974fed8a2c/KOUNT_BREAK_2026_11_02.md#L83-L91
[lunio]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/CLICKFRAUD_ROUND2_2026_12_02.md#L272-L276
[nyt]: https://github.com/JWally/dfp-redteam-nytimes/blob/c89abfed3711635e3122eb7b158577f69ecca32b/NYTIMES_ASSESSMENT_2026_10_31.md#L19-L33
[nofraud]: https://github.com/JWally/dfp-redteam-nofraud/blob/d1319cf4ee112d1a668b07f66443e61f7c174c85/NOFRAUD_BREAK_2026_11_02.md#L78-L86
[nofraud-response]: https://github.com/JWally/dfp-redteam-nofraud/blob/d1319cf4ee112d1a668b07f66443e61f7c174c85/NOFRAUD_BREAK_2026_11_02.md#L74-L86
[ravelin]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L10-L30
[recaptcha]: https://github.com/JWally/dfp-redteam-everydollar/blob/1e64839253e891996a8fbe7bd3004f5993038e8a/RECAPTCHA_DISSECTION_2026_10_31.md#L64-L73
[sardine]: https://github.com/JWally/dfp-redteam-sardine/blob/765b51d01bb2b26aa5a9d40cd6936fa04fa2bc33/README.md
[sardine-capture]: https://github.com/JWally/dfp-redteam-sardine/blob/765b51d01bb2b26aa5a9d40cd6936fa04fa2bc33/harness/README.md#L69-L85
[sift]: https://github.com/JWally/dfp-redteam-sift/blob/f73a4f7189de08d07ece8eecfa4ec7427daf990b/SIFT_LIVE_DEPLOYMENTS_2026_11_01.md#L37-L53
[socure]: https://github.com/JWally/dfp-redteam-fraud-sensors/blob/aa489048680faaecaaf9067003cdffd5b739777b/README.md#L32-L43
[spider]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L72-L90
[trafficguard]: https://github.com/JWally/dfp-redteam-clickfraud/blob/8d9f0109a9f99633b8d2a41d3c80f42db62e3208/README.md#L29-L45
