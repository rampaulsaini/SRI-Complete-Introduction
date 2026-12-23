# भाग 216 — Software Quality Engineering, Test Automation, Regression Testing एवं Reliability

![Software Quality Engineering का परीक्षण-चक्र और विश्वसनीयता ढाँचा](../assets/diagrams/part-216-software-quality-engineering-test-automation-reliability.svg)

## 1. Software Quality Engineering क्या है?

Software Quality Engineering (SQE) का अर्थ है उत्पाद की गुणवत्ता को केवल अंत में जाँचने के बजाय आवश्यकताओं, डिजाइन, निर्माण, परीक्षण, रिलीज और संचालन—हर चरण में योजनाबद्ध तरीके से बनाना और मापना।

गुणवत्ता का अर्थ केवल यह नहीं कि बटन दबाने पर स्क्रीन खुल जाए। यह भी देखना होता है कि:
- अपेक्षित काम सही और लगातार हो;
- गलत, अनुपस्थित या दुर्भावनापूर्ण input सुरक्षित ढंग से संभले;
- उपयोगकर्ता आसानी से काम कर सके;
- अलग browser/device और अन्य प्रणालियों के साथ व्यवहार सही हो;
- अधिक उपयोगकर्ताओं पर गति और संसाधन-उपयोग स्वीकार्य रहे;
- खराबी के बाद सेवा सुरक्षित रूप से पुनः प्राप्त हो;
- code और configuration को भविष्य में समझना, सुधारना और जाँचना संभव हो।

**QA (Quality Assurance)** प्रक्रिया और रोकथाम पर केंद्रित है—गलतियाँ बनने की संभावना कैसे घटे। **QC (Quality Control)** तैयार output की जाँच पर केंद्रित है—क्या तय मानदंड पूरे हुए। **Testing** QC का महत्वपूर्ण तरीका है, लेकिन SQE में design review, static analysis, monitoring, usability research और process improvement भी आते हैं।

## 2. Verification और Validation

- **Verification:** क्या उत्पाद निर्धारित specification के अनुसार बनाया गया? उदाहरण: API schema, calculations और permissions अपेक्षित नियमों से मेल खाते हैं या नहीं।
- **Validation:** क्या बना हुआ उत्पाद वास्तविक उपयोगकर्ता की जरूरत पूरी करता है? उदाहरण: उपयोगकर्ता invoice ढूँढकर सही रूप से डाउनलोड कर पाता है या नहीं।

दोनों अलग प्रश्न हैं। Specification सही हो लेकिन उपयोगकर्ता की जरूरत गलत समझी गई हो, तो verification सफल होने पर भी उत्पाद उपयोगी नहीं होगा।

हर requirement को जाँचने योग्य बनाइए। अस्पष्ट वाक्य “तेज़ होना चाहिए” की जगह मापने योग्य शर्त लिखें—जैसे निर्दिष्ट test load पर 95वें percentile की response latency निर्धारित सीमा में हो। लक्ष्य उत्पाद और उपयोग के संदर्भ के अनुसार तय होना चाहिए; उदाहरण की संख्या को सार्वभौमिक मानक न समझें।

## 3. उत्पाद गुणवत्ता का मॉडल

ISO/IEC 25010:2023 का Product Quality Model नौ विशेषताओं का संदर्भ देता है। यह 2011 संस्करण के आठ-विशेषता मॉडल से अलग है; इसलिए पुराने और नए संस्करण की सूची को मिलाकर प्रस्तुत नहीं करना चाहिए। [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)

| विशेषता | सरल अर्थ | जाँच का उदाहरण |
|---|---|---|
| Functional suitability | जरूरी कार्य सही और पूरे हैं | सही गणना, सही परिणाम, सभी आवश्यक workflows |
| Performance efficiency | समय और संसाधन का उचित उपयोग | latency, throughput, CPU, memory |
| Compatibility | अन्य प्रणालियों के साथ सह-अस्तित्व और आदान-प्रदान | API integration, file format, browser |
| Interaction capability | उपयोगकर्ता प्रभावी ढंग से समझ और उपयोग कर सके | navigation, feedback, accessibility |
| Reliability | निर्धारित समय/स्थितियों में स्थिर व्यवहार | failure rate, recovery, availability |
| Security | सूचना और कार्यों की रक्षा | authorization, confidentiality, integrity |
| Maintainability | समझना, बदलना और test करना आसान | modularity, code review, testability |
| Flexibility | अलग परिवेश/आवश्यकता में अनुकूलन | scalability, adaptability, installability |
| Safety | अस्वीकार्य जोखिम और हानिकारक परिणाम रोकना | safe defaults, hazardous action रोकना |

किसी उत्पाद के लिए सभी विशेषताएँ समान महत्व की नहीं होतीं। भुगतान प्रणाली, चिकित्सा उपकरण, शिक्षा ऐप और आंतरिक रिपोर्टिंग tool के जोखिम अलग होंगे। इसलिए quality requirements को उपयोग, जोखिम और प्रभावित लोगों के आधार पर प्राथमिकता दें।

## 4. Testing के स्तर और प्रकार

### परीक्षण के स्तर

1. **Unit test:** छोटे function या component को अलग से जाँचना।
2. **Integration test:** दो या अधिक components/services के बीच डेटा और व्यवहार जाँचना।
3. **System test:** पूरे system को एक इकाई की तरह जाँचना।
4. **Acceptance test:** उपयोगकर्ता/खरीदार द्वारा तय acceptance criteria पूरे होने की पुष्टि।

### सामान्य प्रकार

- **Smoke test:** build की बुनियादी कार्यक्षमता चलती है या नहीं।
- **Sanity test:** सीमित बदलाव के बाद संबंधित हिस्से की त्वरित जाँच।
- **Regression test:** नए बदलाव से पहले से काम कर रहे व्यवहार में टूट-फूट तो नहीं आई।
- **Exploratory test:** tester व्यवस्थित रूप से प्रयोग करके अप्रत्याशित समस्याएँ खोजता है।
- **Compatibility test:** browser, OS, device, file format और integration के अलग संयोजन।
- **Usability test:** वास्तविक उपयोगकर्ता काम समझ और पूरा कर सकता है या नहीं।
- **Accessibility test:** keyboard, screen reader, contrast, focus और semantic labels जैसे पहलू।
- **Negative/security test:** गलत input, अनधिकृत access और दुरुपयोग के प्रयास।

ISTQB CTFL 4.0 test analysis, design techniques, defect management, test management और automation के लाभ/जोखिम को व्यवस्थित रूप से समझाता है। [ISTQB CTFL 4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)

## 5. Test cases कैसे बनाएँ?

हर test case में उद्देश्य, पूर्व-शर्त, input, steps, अपेक्षित परिणाम, वास्तविक परिणाम, test environment और evidence रखें।

उपयोगी test design तकनीकें:

- **Equivalence partitioning:** समान व्यवहार वाले inputs के समूह बनाना; हर समूह से प्रतिनिधि input चुनना।
- **Boundary value analysis:** सीमा के ठीक नीचे, सीमा पर और ठीक ऊपर जाँचना। यदि स्वीकृत सीमा 1–100 है, तो 0, 1, 100 और 101 महत्वपूर्ण हैं।
- **Decision table:** अनेक शर्तों के संयोजन और उनके परिणाम दर्ज करना।
- **State transition:** status बदलने के वैध और अवैध रास्ते जाँचना—जैसे Draft → Submitted → Approved।
- **Pairwise testing:** अनेक configuration variables के सभी जोड़े कवर करने का प्रयास; यह हर संभावित संयोजन की पूर्ण जाँच नहीं है।
- **Risk-based testing:** जहाँ नुकसान, संभावना या exposure अधिक हो, वहाँ अधिक परीक्षण प्रयास लगाना।

केवल happy path जाँचना पर्याप्त नहीं। Empty value, duplicate request, timeout, expired session, permission denial, malformed file, retry और interrupted workflow भी जाँचें।

## 6. Automation: कहाँ और क्यों?

Automation बार-बार होने वाले परीक्षणों को तेज और नियमित बना सकती है, लेकिन हर test को automate करना उचित नहीं। बदलते UI पर brittle script, खराब test data या अनियंत्रित timing से flaky tests बनते हैं—जो कभी पास और कभी fail होते हैं।

एक सामान्य test pyramid:

- **नीचे: Unit tests** — संख्या अधिक, सामान्यतः तेज और कम खर्चीले।
- **बीच: API/component/integration tests** — services और contracts की जाँच।
- **ऊपर: UI end-to-end tests** — कम संख्या में, पर पूरे user journey की पुष्टि।

UI tests वास्तविक उपयोगकर्ता व्यवहार पर केंद्रित हों, implementation के आंतरिक विवरण पर नहीं। प्रत्येक test को यथासंभव स्वतंत्र रखें: अपनी test data, session और cleanup हो। Playwright की आधिकारिक सलाह भी user-visible behavior और test isolation पर जोर देती है। [Playwright Best Practices](https://playwright.dev/docs/best-practices)

**Flaky test सुधारने के उपाय:** स्थिर selectors, explicit waits, isolated test data, deterministic clocks/fixtures, नियंत्रित network dependencies, साफ setup/teardown और failure trace/video/log सुरक्षित रखना। बार-बार retry करके लाल test को हरा दिखाना समस्या का समाधान नहीं है; retry rate भी मापें।

## 7. Test data और environment

- वास्तविक ग्राहक/व्यक्तिगत data की जगह synthetic या स्वीकृत masked data लें।
- test data में password, API key या वास्तविक भुगतान विवरण न रखें।
- environment configuration और software version दर्ज करें।
- seed और cleanup प्रक्रिया दोहराने योग्य रखें।
- timezone, locale, currency, encoding और date boundaries जाँचें।
- production से मिलते-जुलते staging environment का उपयोग करें, लेकिन उसे production के बराबर मानने का दावा तभी करें जब configuration और dependencies का प्रमाण हो।
- tests के logs और screenshots में निजी data छिपाएँ।

Test environment में मिली सफलता production की सफलता की गारंटी नहीं है। अंतर—traffic, data volume, permissions, network, external providers और configuration—स्पष्ट रूप से दर्ज करें।

## 8. Regression strategy और CI quality gates

हर बदलाव के लिए पहले impact analysis करें: कौन-से modules, APIs, database tables, permissions और user journeys प्रभावित हो सकते हैं?

एक व्यावहारिक क्रम:
1. Formatting, lint और static checks।
2. Unit tests।
3. Component/API/integration tests।
4. चुने हुए critical end-to-end journeys।
5. Security/dependency checks, जहाँ लागू हों।
6. आवश्यक performance smoke checks।
7. मानव review और release approval।

CI (Continuous Integration) में प्रत्येक pull request पर test परिणाम, commit पहचान, tool version, logs और report artifact सुरक्षित रखें। Gate तभी उपयोगी है जब failure पर जिम्मेदार व्यक्ति, रोकने का नियम और exception approval स्पष्ट हो।

Code coverage यह बताती है कि कितना code execute हुआ; यह नहीं बताती कि assertions अच्छे हैं या सभी business risks जाँचे गए। Coverage को test quality का अकेला प्रमाण न मानें।

## 9. Performance testing

Performance test का उद्देश्य केवल “कितने users” नहीं, बल्कि workload के नीचे latency, throughput, errors और संसाधन व्यवहार समझना है।

| परीक्षण | उद्देश्य |
|---|---|
| Baseline | सामान्य स्थिति का संदर्भ मापना |
| Load | अपेक्षित सामान्य/peak load पर व्यवहार |
| Stress | सीमा से अधिक load पर टूटने का तरीका |
| Spike | अचानक traffic बढ़ने पर प्रतिक्रिया |
| Soak/Endurance | लंबे समय तक चलने पर leak या degradation |
| Scalability | संसाधन/लोड बढ़ने पर क्षमता कैसे बदलती है |
| Concurrency | एक साथ कई requests/transactions का व्यवहार |

महत्वपूर्ण माप:
- **Latency:** request पूरा होने में समय।
- **p50/p95/p99:** क्रमशः median और ऊँचे latency percentiles; केवल average से धीमे अनुभव छिप सकते हैं।
- **Throughput:** प्रति समय सफल requests/transactions।
- **Error rate:** विफल requests का अनुपात।
- **Resource saturation:** CPU, memory, disk, connection pool और network का दबाव।

Grafana k6 performance, load, spike, stress और soak testing के लिए thresholds को automated pass/fail criteria में बदल सकता है। Threshold वास्तविक उपयोगकर्ता अपेक्षा और मापे गए baseline से तय करें; tool का होना अपने आप performance प्रमाणित नहीं करता। [k6 documentation](https://grafana.com/docs/k6/latest/) · [k6 thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)

## 10. Reliability: SLI, SLO, SLA और Error Budget

- **SLI (Service Level Indicator):** सेवा का मापा गया संकेतक—जैसे सफल requests का अनुपात या latency।
- **SLO (Service Level Objective):** उस संकेतक के लिए तय लक्ष्य—जैसे एक निश्चित अवधि में 99.9% valid requests सफल हों।
- **SLA (Service Level Agreement):** ग्राहक के साथ औपचारिक समझौता; इसमें लक्ष्य चूकने पर परिणाम/उपचार हो सकते हैं।
- **Error budget:** SLO और पूर्णता के बीच स्वीकार्य असफलता की सीमा। यह जोखिम और बदलाव की गति पर निर्णय लेने में मदद करती है।

SLI को उपयोगकर्ता के अनुभव से जोड़ें। केवल server “up” होना पर्याप्त नहीं यदि login या payment workflow विफल है। Google SRE मार्गदर्शन SLI, SLO और SLA में अंतर तथा error budget के उपयोग को स्पष्ट करता है। [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) · [Google SRE Workbook — Error Budget Policy](https://sre.google/workbook/error-budget-policy/)

विश्वसनीयता जाँच में failure modes, graceful degradation, bounded retries, exponential backoff, circuit breaker, health checks, backup restore और disaster recovery अभ्यास शामिल हो सकते हैं। Backup file मौजूद होना restore सफल होने का प्रमाण नहीं; restore test करें।

**MTTD** का अर्थ समस्या पहचानने में लगा समय और **MTTR** का अर्थ recovery/repair में लगा समय है। इनकी परिभाषा संगठन में स्पष्ट रखें, क्योंकि MTTR के अलग-अलग विस्तार प्रचलित हैं।

## 11. Defect lifecycle और रिपोर्ट

एक सामान्य defect lifecycle: New → Triaged → Assigned → In Progress → Fixed → Retest → Closed; यदि सुधार असफल हो तो Reopened। संगठन के workflow में नाम बदल सकते हैं।

- **Severity:** दोष का तकनीकी/व्यावसायिक प्रभाव कितना गंभीर है?
- **Priority:** इसे कितनी जल्दी ठीक करना चाहिए?

उदाहरण: एक दुर्लभ लेकिन डेटा मिटाने वाला defect severity में उच्च हो सकता है; cosmetic typo की severity कम हो सकती है, भले किसी प्रमुख campaign के कारण उसकी priority बढ़े।

अच्छी bug report में शामिल करें:
- स्पष्ट शीर्षक और प्रभावित version/build;
- reproducible steps;
- अपेक्षित बनाम वास्तविक परिणाम;
- test environment और test data;
- screenshot/log/trace (संवेदनशील जानकारी हटाकर);
- frequency, impact और workaround;
- severity/priority का कारण।

**Escaped defect** वह समस्या है जो परीक्षण/रिलीज़ से आगे निकलकर उपयोगकर्ता या production में सामने आती है। इसका विश्लेषण blame के बजाय detection gap, requirement ambiguity, test data, review और process सुधार पर केंद्रित हो।

## 12. गुणवत्ता माप (Metrics)

| माप | क्या बताता है | सावधानी |
|---|---|---|
| Requirement/test traceability | आवश्यकताओं के साथ tests का संबंध | link होना test की गुणवत्ता नहीं |
| Risk coverage | उच्च जोखिम वाले flows कितने जाँचे गए | risk assessment अद्यतन हो |
| Defect escape rate | release के बाद मिले defects | reporting discipline पर निर्भर |
| Flaky test rate | अस्थिर tests का अनुपात | retries छिपाएँ नहीं |
| Pass/fail rate | test run का परिणाम | pass अकेले गुणवत्ता नहीं |
| Test duration | feedback मिलने का समय | तेज़ी में coverage न घटे |
| p95/p99 latency | उपयोगकर्ता को दिखने वाली गति | workload और अवधि दर्ज करें |
| Availability/SLO compliance | तय अवधि में service behavior | user journey के अनुसार मापें |

माप का उद्देश्य सुधार है, टीम को केवल एक संख्या पर पुरस्कृत/दंडित करना नहीं। NIST SP 800-55 Vol. 2 सूचना-सुरक्षा मापन कार्यक्रम विकसित करने के लिए एक उपयोगी संदर्भ है; यह हर software quality metric की सार्वभौमिक सूची नहीं है। [NIST SP 800-55 Vol. 2](https://csrc.nist.gov/pubs/sp/800/55/v2/final)

## 13. AI Agent की गुणवत्ता कैसे जाँचें?

AI Agent के उत्तर केवल सही भाषा में होना पर्याप्त नहीं। एक versioned evaluation set और नियंत्रित test harness बनाकर जाँचें:

- factuality और source-groundedness;
- सही समय पर refusal और सुरक्षित विकल्प;
- prompt injection और untrusted document handling;
- tool selection, arguments और tool result की व्याख्या;
- tool authorization और permission boundary;
- cross-user/tenant data isolation;
- repeated tool loops, timeouts और cost limits;
- model/version बदलने पर regression;
- sensitive data leakage और output handling;
- मानव समीक्षा तथा appeal/escalation प्रक्रिया।

हर test case में input, expected behavior, scoring rubric, model/version, tool configuration और observed output दर्ज करें। Model बदलने पर पुराना evaluation set दोबारा चलाएँ और drift देखें।

Evaluation score किसी उत्तर के सत्य होने, सुरक्षा प्रमाणन, कानूनी अनुपालन या पूर्ण निष्पक्षता का स्वतः प्रमाण नहीं है। जोखिम के अनुसार मानव समीक्षा और स्वतंत्र सत्यापन आवश्यक हो सकते हैं।

## 14. उदाहरण: एक डिजिटल invoice tool की जाँच

1. Requirement: उपयोगकर्ता अपने अधिकृत invoice देख और डाउनलोड कर सके।
2. Functional tests: सही invoice, खाली सूची, invalid ID, duplicate click।
3. Authorization tests: unauthenticated user और दूसरे account का invoice।
4. Integration tests: API, database और file storage का समन्वय।
5. Compatibility: समर्थित browser, mobile screen और PDF reader।
6. Performance: सामान्य तथा peak workload पर latency और error rate।
7. Reliability: storage timeout, network interruption और restore scenario।
8. Acceptance: वास्तविक उपयोगकर्ता तय workflow पूरा करे।
9. Release evidence: commit, test run, unresolved defects, approver और version दर्ज हों।

यह केवल प्रक्रिया का उदाहरण है; किसी वास्तविक SRI invoice tool की जाँच नहीं।

## 15. व्यावहारिक Quality Gate checklist

- [ ] प्रत्येक critical requirement स्पष्ट और testable है।
- [ ] Functional, negative और boundary tests उपलब्ध हैं।
- [ ] Unit, integration और acceptance coverage जोखिम के अनुसार है।
- [ ] Regression tests प्रभावित workflows को कवर करते हैं।
- [ ] Test data सुरक्षित और पुनःनिर्मित करने योग्य है।
- [ ] Flaky tests पहचाने और दर्ज किए गए हैं।
- [ ] Browser/device/accessibility checks लागू सीमा में हुए हैं।
- [ ] Performance workload, percentile और thresholds दर्ज हैं।
- [ ] SLI/SLO तथा alert/incident ownership स्पष्ट है।
- [ ] Backup restore और recovery का वास्तविक अभ्यास हुआ है (जहाँ लागू हो)।
- [ ] AI Agent के tool permissions, prompt injection और data boundaries जाँचे गए हैं (जहाँ लागू हो)।
- [ ] Defects, exceptions और शेष जोखिम स्वीकृत/दर्ज हैं।
- [ ] Release artifact, commit और test evidence में traceability है।
- [ ] Acceptance और release approval का प्रमाण उपलब्ध है।

## 16. SRI के संदर्भ में प्रमाण की सीमा

यह भाग Software Quality Engineering का शैक्षिक परिचय है। इस लेख और SVG का GitHub पर होना यह सिद्ध नहीं करता कि SRI के किसी उत्पाद में ऊपर बताए गए tests, automated CI gates, performance benchmarks, SLOs, uptime, backup restore, accessibility audit या AI Agent evaluations वास्तव में लागू हैं।

किसी SRI उत्पाद को **PASS**, बिक्री-तैयार या विश्वसनीय कहने से पहले वास्तविक artifact/version, test environment, reproducible test cases, dated logs, defects, acceptance evidence और स्वतंत्र जाँच (जहाँ आवश्यक हो) चाहिए। प्रमाण न होने पर स्थिति **NOT VERIFIED** लिखें—अनुमान से PASS या FAIL न दें।

## संदर्भ

1. ISO, [ISO/IEC 25010:2023 — Product quality model](https://www.iso.org/standard/78176.html).
2. ISTQB, [Certified Tester Foundation Level (CTFL) v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/).
3. Playwright, [Best Practices](https://playwright.dev/docs/best-practices).
4. Grafana, [k6 documentation](https://grafana.com/docs/k6/latest/) और [Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/).
5. Google SRE, [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) और [Error Budget Policy](https://sre.google/workbook/error-budget-policy/).
6. NIST, [SP 800-55 Vol. 2 — Developing an Information Security Measurement Program](https://csrc.nist.gov/pubs/sp/800/55/v2/final).

---
**संरक्षण प्रकार:** नया शैक्षिक लेख; यह किसी पूर्व भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं है।
