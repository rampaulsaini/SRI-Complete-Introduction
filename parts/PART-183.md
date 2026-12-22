# भाग 183 — AI Agent Identity, Authentication, Credential Security एवं Secure Tool Access

![AI एजेंट पहचान और सुरक्षित टूल पहुँच का चित्र](../assets/diagrams/part-183-ai-agent-identity-authentication.svg)

## 1. परिचय

जब AI एजेंट किसी API, database, repository, cloud service या अन्य tool से जुड़ता है, तो सिस्टम को यह जानना चाहिए कि अनुरोध किसने किया और उसे क्या करने की अनुमति है। इसका उत्तर केवल API key देना नहीं है। सुरक्षित व्यवस्था में पहचान (Identity), प्रमाणीकरण (Authentication), अधिकार-जाँच (Authorization), credential lifecycle, सुरक्षित संचार और audit—सभी अलग भूमिकाएँ निभाते हैं।

- **Identity:** कौन-सा user, agent, service या workload अनुरोध कर रहा है?
- **Authentication:** अनुरोधकर्ता अपनी पहचान का प्रमाण कैसे देता है?
- **Authorization:** प्रमाणित पहचान कौन-सी क्रियाएँ कर सकती है?
- **Credential:** पहचान साबित करने के लिए इस्तेमाल होने वाला secret, key, certificate या token।
- **Audit:** किस पहचान ने किस संसाधन पर कौन-सी क्रिया की, इसका जाँच योग्य रिकॉर्ड।

प्रमाणीकरण सफल होना अपने आप किसी कार्रवाई की अनुमति नहीं देता।

## 2. Agent Identity क्यों आवश्यक है?

यदि सभी agents एक साझा administrator key उपयोग करें, तो यह पता लगाना कठिन हो जाता है कि किसने क्या किया। एक एजेंट compromise होने पर साझा key से जुड़े सभी संसाधन जोखिम में आ सकते हैं।

हर workload की अलग पहचान होने से अधिकार अलग रखे जा सकते हैं, संदिग्ध पहचान रोकी जा सकती है, audit में कार्रवाई का स्रोत पहचाना जा सकता है और credential का scope व जीवनकाल सीमित किया जा सकता है। नाम या label अकेले identity नहीं है; पहचान को विश्वसनीय issuer या cryptographic proof से बाँधना चाहिए।

## 3. Human Identity और Workload Identity

**Human identity** किसी व्यक्ति या कर्मचारी की पहचान है जो dashboard या application में sign in करता है। **Workload identity** किसी software process, agent, container, service या automated job की पहचान है, जिसका उपयोग service-to-service संचार में किया जा सकता है।

किसी कर्मचारी का login token agent को स्थायी रूप से दे देना सुरक्षित workload identity का विकल्प नहीं है। बेहतर है कि agent को अलग, सीमित workload identity मिले; user context की आवश्यकता हो तो उसे स्पष्ट delegation के रूप में जोड़ा जाए।

## 4. Authentication के सामान्य तरीके

| तरीका | उपयोग | मुख्य सावधानी |
|---|---|---|
| Password | मानव sign-in | MFA, सुरक्षित storage |
| API key | सरल API access | सीमित scope, rotation |
| OAuth 2.0 access token | delegated या service access | audience, scope और expiry |
| OpenID Connect (OIDC) | user authentication और identity claims | issuer, audience और signature validation |
| Client certificate / mTLS | service identity और सुरक्षित channel | issuance, expiry और revocation |
| Signed workload token | अस्थायी workload पहचान | trusted issuer और claims का सत्यापन |

सही तरीका use case, identity provider, जोखिम और target service की क्षमताओं पर निर्भर करता है। protocol का नाम लिखना सही configuration का प्रमाण नहीं है।

## 5. Authentication और Authorization का अंतर

मान लें कि agent की पहचान वैध है और उसने token प्राप्त कर लिया। अब भी policy engine को जाँचना होगा: token किसने जारी किया, किस API के लिए है, उसकी expiry क्या है, कौन-सा scope मौजूद है, resource किस tenant का है और requested operation अनुमत है या नहीं।

**Authentication पूछता है “कौन?”; Authorization पूछता है “क्या कर सकता है?”** सफल login के आधार पर सभी tools खोल देना privilege escalation का जोखिम है।

## 6. Tokens, Claims और Scope

Access token सीमित अवधि के लिए किसी सेवा तक पहुँच का प्रमाण हो सकता है। उसमें या उससे जुड़े authorization context में ये claims हो सकते हैं:

- issuer (iss): token किसने जारी किया।
- subject (sub): token किस पहचान के लिए है।
- audience (aud): token किस सेवा के लिए है।
- expiry (exp): token कब समाप्त होगा।
- not-before (nbf): token कब से मान्य होगा।
- scope/roles: कौन-सी क्रियाएँ संभव हैं।
- tenant/project/resource context: अधिकार किस सीमा तक लागू हैं।

हर API को signature, issuer, audience, expiry और आवश्यक claims जाँचने चाहिए। केवल token decode करके payload पढ़ लेना signature verification नहीं है। JWT payload सामान्यतः encrypted नहीं होता; उसमें password या secret नहीं रखना चाहिए।

## 7. OAuth 2.0, OpenID Connect और Delegation

OAuth 2.0 मुख्यतः authorization framework है; OpenID Connect, OAuth 2.0 के ऊपर identity layer प्रदान करता है।

- **Authorization Code + PKCE:** user-facing applications के लिए सामान्य pattern।
- **Client Credentials:** service-to-service access के लिए, जब workload अपने अधिकार से कार्य करता है।
- **Token Exchange / Delegation:** एक service सीमित context में दूसरी service के लिए token प्राप्त कर सकती है; policy और trust configuration अनिवार्य हैं।

Agent को user की ओर से कार्य करने का अधिकार तभी मिले जब delegation स्पष्ट, सीमित, उद्देश्य-विशिष्ट और वापस लिया जा सकने योग्य हो। User token को logs, prompts या shared memory में copy नहीं करना चाहिए।

## 8. Credential सुरक्षा और Secrets Management

API keys, client secrets, private keys, refresh tokens और passwords को source code, public repository, screenshots, issue comments या सामान्य logs में नहीं रखना चाहिए।

1. Dedicated secrets manager या platform secret store उपयोग करें।
2. Secret केवल आवश्यक workload तक उपलब्ध कराएँ।
3. Development, staging और production credentials अलग रखें।
4. Secret को prompt या retrieved document में शामिल न करें।
5. Logs और error messages में secret redaction लागू करें।
6. Leak का संदेह हो तो credential revoke/rotate करें और उपयोग की जाँच करें।
7. Secret की उपलब्धता को समय, environment और scope से सीमित करें।

Environment variable कई platforms में व्यावहारिक है, लेकिन अपने आप पूर्ण secrets-management समाधान नहीं है। Process dump, debug endpoint और crash report से secret उजागर हो सकता है।

## 9. Rotation, Expiry और Revocation

Credential lifecycle में जारी करना, उपयोग, rotation, expiry और revocation शामिल हैं।

- **Short-lived credential:** चोरी होने पर उपयोग की अवधि सीमित करता है।
- **Rotation:** पुराने secret को नियंत्रित प्रक्रिया से नए secret से बदलना।
- **Revocation:** संदिग्ध या अनावश्यक credential को अमान्य करना।
- **Overlap window:** rotation के दौरान पुराने और नए credential का सीमित सह-अस्तित्व।
- **Emergency procedure:** leak पर रोक, जाँच और replacement।

Rotation के दौरान dependent services का परीक्षण करें; अन्यथा outage हो सकता है। केवल नया secret बनाना पर्याप्त नहीं—पुराना secret वास्तव में निष्क्रिय हुआ या नहीं, सत्यापित करें।

## 10. Secure Tool Access Architecture

मॉडल को सीधे हर API का secret देने के बजाय नियंत्रित tool gateway उपयोग किया जा सकता है:

1. Agent workload identity से gateway के सामने authenticate होता है।
2. Gateway issuer, audience, token validity और identity जाँचता है।
3. Policy layer tool, resource, operation और scope का मूल्यांकन करती है।
4. उच्च प्रभाव वाली कार्रवाई के लिए अलग approval माँगा जाता है।
5. Gateway सीमित credential से target service को अनुरोध भेजता है।
6. परिणाम schema और data policy के अनुसार agent तक लौटता है।
7. अनुरोध, अनुमति निर्णय और परिणाम audit trail में दर्ज होते हैं।

Gateway को केवल proxy न समझें। उसे स्वतंत्र authorization enforcement, rate limiting, input validation और safe error handling लागू करनी चाहिए।

## 11. Service-to-Service भरोसा और mTLS

Mutual TLS (mTLS) में client और server दोनों certificates के माध्यम से एक-दूसरे की पहचान सत्यापित कर सकते हैं। इससे transport channel और service identity की सुरक्षा में मदद मिलती है।

लेकिन mTLS का अर्थ यह नहीं कि client को हर API operation की अनुमति मिल गई। Application-level authorization, resource scope और tenant checks फिर भी आवश्यक हैं। Certificate authority, trust store, expiry, revocation और private-key protection की जिम्मेदारी स्पष्ट होनी चाहिए।

## 12. Agent-to-Agent Delegation

एक agent दूसरे agent को कार्य सौंपे तो पहचान और अधिकार स्वतः विरासत में न जाएँ।

- मूल requester और delegated agent दोनों की पहचान दर्ज हो।
- delegation का उद्देश्य, अवधि और resource सीमा स्पष्ट हो।
- delegated अधिकार मूल अधिकार से अधिक न हों।
- प्रत्येक handoff पर policy लागू हो।
- chain अस्पष्ट होने पर अनुरोध अस्वीकार या मानव समीक्षा के लिए रोका जाए।
- revocation और audit संभव हों।

किसी agent का message स्वयं signed authorization नहीं है। विश्वसनीय identity और policy check के बिना “दूसरे agent ने अनुमति दी” स्वीकार नहीं करना चाहिए।

## 13. Multi-Tenant Isolation

यदि एक agent service अनेक ग्राहकों के लिए काम करती है, तो हर request में tenant context विश्वसनीय स्रोत से प्राप्त और सत्यापित होना चाहिए। केवल user द्वारा भेजे गए tenant ID पर भरोसा करना पर्याप्त नहीं।

Database queries, object storage paths, vector search, caches और logs में tenant boundary लागू करें। Cache key में tenant/resource context छूटने से एक ग्राहक का डेटा दूसरे को दिख सकता है। Cross-tenant access tests नियमित रूप से करें।

## 14. सामान्य सुरक्षा-विफलताएँ

- सभी agents के लिए एक साझा admin API key।
- लंबे समय तक वैध, व्यापक scope वाला token।
- token signature जाँचे बिना केवल payload पढ़ना।
- गलत audience का token स्वीकार करना।
- user token को agent memory या prompt में रखना।
- secret को Git repository या debug log में commit करना।
- authentication को authorization समझ लेना।
- revoked credential को किसी dependent service में सक्रिय छोड़ देना।
- delegation में मूल पहचान खो देना।
- tenant ID को user input से बिना सत्यापन स्वीकार करना।

## 15. परीक्षण और निगरानी

सुरक्षा परीक्षण में जाँचें कि गलत signature, issuer या audience वाला token अस्वीकार होता है; expired token रोका जाता है; सीमित scope से बाहर की क्रिया विफल होती है; दूसरे tenant के resource तक पहुँच रोकी जाती है; revoked key/token काम नहीं करता; secret logs या prompts में नहीं आता; delegated agent को अनावश्यक अधिकार नहीं मिलते; certificate expiry और rotation पर alert मिलता है।

Monitoring में असफल sign-in, token issuance anomalies, असामान्य scope, बहुत अधिक requests, privilege changes, secret access और cross-tenant denial देखें। Alert में secret स्वयं शामिल न करें।

## 16. घटना-प्रतिक्रिया

Credential compromise का संदेह हो तो संबंधित token/key/certificate revoke करें, प्रभावित workload को आवश्यकतानुसार isolate करें, identity provider और service logs सुरक्षित रखें, प्रभावित resources व समय-अवधि जाँचें, नया credential सुरक्षित रूप से जारी करें, data exposure या अनधिकृत बदलाव का प्रभाव आँकें और सुधार के बाद परीक्षण दोहराएँ। आवश्यक संगठनात्मक और कानूनी सूचना-प्रक्रिया अपनाएँ। बिना प्रमाण किसी व्यक्ति या agent पर दोष न डालें।

## 17. Governance और जिम्मेदारी

संगठन को तय करना चाहिए कि identity provider का owner कौन है, credentials कौन जारी करता है, policy कौन स्वीकृत करता है, secrets कौन rotate करता है, audit कौन देखता है और incident में किसे निर्णय का अधिकार है। बदलाव के लिए review, approval, versioning और rollback प्रक्रिया होनी चाहिए।

NIST Digital Identity Guidelines, OAuth 2.0 Security Best Current Practice, OpenID Connect Core, SPIFFE/SPIRE जैसे workload identity संदर्भ और OWASP guidance उपयोगी तकनीकी आधार दे सकते हैं। किसी framework का उल्लेख या कुछ controls अपनाना अपने आप certification अथवा compliance सिद्ध नहीं करता।

## 18. व्यावहारिक चेकलिस्ट

- [ ] हर agent/workload की अलग पहचान है।
- [ ] Human identity और workload identity अलग रखी गई हैं।
- [ ] Authentication और authorization स्वतंत्र रूप से लागू हैं।
- [ ] Token में issuer, audience, expiry और scope सत्यापित होते हैं।
- [ ] Credentials सीमित, अल्पकालिक और सुरक्षित रूप से संग्रहित हैं।
- [ ] Rotation, expiry और revocation की प्रक्रिया जाँची गई है।
- [ ] Secrets code, prompt, logs और public repository से बाहर हैं।
- [ ] Tool gateway resource और operation की स्वतंत्र अनुमति-जाँच करता है।
- [ ] Agent-to-agent delegation सीमित और audit योग्य है।
- [ ] Multi-tenant boundaries का परीक्षण किया गया है।
- [ ] Certificate/key बदलाव और असामान्य access पर monitoring है।
- [ ] Incident response और credential recovery का अभ्यास हुआ है।

## 19. SRI के संदर्भ में सीमित निष्कर्ष

यह भाग SRI के परिचय-संग्रह के लिए एजेंट पहचान और सुरक्षित टूल पहुँच की शैक्षिक रूपरेखा है। इससे यह सिद्ध नहीं होता कि SRI के किसी agent के लिए workload identity, OAuth/OIDC, mTLS, secrets manager, token rotation या production authorization gateway सक्रिय है। ऐसे दावे के लिए वास्तविक configuration, access policy, परीक्षण परिणाम, audit evidence और स्वतंत्र सत्यापन आवश्यक हैं।

## निष्कर्ष

विश्वसनीय agent केवल इसलिए सुरक्षित नहीं हो जाता कि उसने सही उत्तर दिया। उसकी पहचान सत्यापित होनी चाहिए, credential सुरक्षित होना चाहिए, अधिकार सीमित होने चाहिए और हर संवेदनशील tool call स्वतंत्र नीति-जाँच से गुजरना चाहिए। पहचान बताती है कि अनुरोध किसका है; अनुमति तय करती है कि वह क्या कर सकता है; audit यह दिखाता है कि वास्तव में क्या हुआ।

---
**स्रोत-स्वरूप:** नया शैक्षिक लेख; यह किसी पुराने भाग का शब्दशः पुनर्प्राप्त transcript नहीं है।
