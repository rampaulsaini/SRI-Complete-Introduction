# भाग 199 — AI Agent Service-Level Objectives (SLO), Service-Level Agreements (SLA), Performance Guarantees एवं Customer Experience Engineering

![AI Agent सेवा-स्तर: उपयोगकर्ता अनुभव से माप, लक्ष्य, अनुबंध और सुधार तक](../assets/diagrams/part-199-ai-agent-slo-sla-customer-experience.svg)

## 1. सेवा की गुणवत्ता का वास्तविक अर्थ

किसी AI Agent का केवल online दिखाई देना पर्याप्त नहीं है। ग्राहक को अपना काम पूरा करने के लिए सेवा उपलब्ध, समय पर, भरोसेमंद, सुरक्षित और समझने योग्य भी चाहिए। यदि वेब पेज खुलता है लेकिन Agent उत्तर नहीं देता, यदि उत्तर जल्दी आता है लेकिन गलत है, या यदि भुगतान के बाद ग्राहक को काम की स्थिति पता नहीं चलती—तो केवल server uptime अच्छी ग्राहक-सेवा सिद्ध नहीं करता।

Service-Level Engineering का उद्देश्य उपयोगकर्ता की अपेक्षाओं को मापने योग्य संकेतकों, यथार्थवादी लक्ष्यों और स्पष्ट परिचालन प्रतिक्रियाओं में बदलना है। इस भाग में SLI, SLO और SLA के अंतर, Error Budget, AI-विशिष्ट गुणवत्ता संकेतक, latency, observability, graceful degradation और ग्राहक अनुभव की पूरी प्रक्रिया समझेंगे।

## 2. SLI, SLO और SLA में अंतर

ये तीन शब्द आपस में जुड़े हैं, लेकिन एक-दूसरे के स्थान पर उपयोग नहीं किए जाने चाहिए।

| शब्द | पूरा नाम | सरल अर्थ | उदाहरण |
|---|---|---|---|
| SLI | Service Level Indicator | सेवा का वास्तविक माप | सफल अनुरोधों का प्रतिशत |
| SLO | Service Level Objective | SLI के लिए आंतरिक/घोषित लक्ष्य | मासिक सफल अनुरोध ≥ 99.5% |
| SLA | Service Level Agreement | ग्राहक के साथ सेवा-स्तर का अनुबंध और परिणाम | लक्ष्य चूकने पर निर्धारित service credit |

**SLI माप बताता है। SLO लक्ष्य बताता है। SLA बताता है कि अनुबंधित लक्ष्य पूरा न होने पर पक्षों के बीच क्या परिणाम या उपाय लागू होंगे।**

उदाहरण: यदि 10,000 वैध अनुरोधों में 9,970 सफल हुए, तो success-rate SLI = 99.7% है। यदि टीम का SLO 99.5% है, तो इस अवधि में लक्ष्य पूरा हुआ। लेकिन यदि किसी ग्राहक के अनुबंध में 99.9% availability और उसके उल्लंघन पर service credit है, तो वह SLA का विषय है।

Google SRE के अनुसार SLO को SLI से मापा जाता है; SLA में लक्ष्य न पूरा होने पर परिणाम शामिल होते हैं। [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

## 3. उपयोगकर्ता की जरूरत से SLI चुनना

मापने में आसान metric चुनना पर्याप्त नहीं। पहले पूछें: ग्राहक किस परिणाम की अपेक्षा करता है?

- क्या वह अपना अनुरोध जमा कर सकता है?
- क्या उसे निर्धारित समय में उपयोगी परिणाम मिलता है?
- क्या परिणाम सही स्रोतों पर आधारित है?
- क्या उसका डेटा सुरक्षित रहता है?
- क्या विफलता होने पर उसे स्पष्ट सूचना और अगला कदम मिलता है?
- क्या काम बीच में रुकने पर दोबारा शुरू किया जा सकता है?

इन जरूरतों के आधार पर SLI चुने जाते हैं। केवल CPU utilization, server uptime या HTTP 200 response को ग्राहक की सफलता का पूर्ण प्रतिनिधि नहीं मानना चाहिए।

## 4. Availability, Reliability, Durability और Correctness

ये अलग-अलग गुण हैं:

- **Availability:** सेवा जरूरत के समय उपयोग के लिए उपलब्ध है या नहीं।
- **Reliability:** सेवा समय के साथ अपेक्षित व्यवहार कितनी निरंतरता से करती है।
- **Durability:** स्वीकार किए गए डेटा/परिणाम खोने से कितने सुरक्षित हैं।
- **Latency:** अनुरोध से उत्तर तक कितना समय लगा।
- **Throughput:** एक समय में कितने वैध कार्य पूरे किए जा सकते हैं।
- **Correctness/Quality:** परिणाम अपेक्षित और सत्यापन योग्य है या नहीं।
- **Safety:** सेवा अनुचित, जोखिमपूर्ण या अनधिकृत कार्रवाई से बचती है या नहीं।

एक सेवा उपलब्ध हो सकती है, पर गलत परिणाम दे सकती है। डेटाबेस तेज हो सकता है, लेकिन डेटा सुरक्षित न हो। इसलिए एक अकेला uptime नंबर संपूर्ण गुणवत्ता नहीं बताता।

AWS Well-Architected मार्गदर्शन availability को उस समय के अनुपात के रूप में देखता है जब workload अपना सहमत कार्य सफलतापूर्वक कर सके। [AWS — Availability and Recovery Objectives](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel-availability-and-recovery-objectives.html)

## 5. Availability की गणना और सावधानियाँ

सरल गणना:

**Availability (%) = सफल उपलब्ध समय ÷ कुल मापन समय × 100**

यदि किसी 30-दिवसीय अवधि में कुल 720 घंटे हैं और परिभाषा के अनुसार 3.6 घंटे सेवा अनुपलब्ध रही, तो availability = (716.4 ÷ 720) × 100 = 99.5%।

यह उदाहरण केवल गणना समझाने के लिए है, किसी वास्तविक सेवा का मापा परिणाम नहीं।

मापन नीति में पहले से स्पष्ट करें:
1. कौन-सी सेवा और endpoint मापा जा रहा है?
2. मापन window क्या है—दिन, सप्ताह या महीना?
3. ग्राहक के दृष्टिकोण से सफल request की परिभाषा क्या है?
4. timeout, rejected request, partial response और retry कैसे गिने जाएँगे?
5. planned maintenance को शामिल करेंगे या अलग दिखाएँगे?
6. provider outage और अपने integration की विफलता कैसे वर्गीकृत होगी?
7. denominator में कौन-से अनुरोध शामिल या बाहर होंगे?

Exclusion को बाद में सुविधानुसार बदलना परिणाम को भ्रामक बना सकता है। उपयोगकर्ता के अनुरोध को चुपचाप denominator से हटाने के बजाय नीति, कारण और प्रभाव प्रकाशित करें। AWS की guidance भी बताती है कि planned interruption को बाहर रखने से उपयोगकर्ता के वास्तविक अनुभव का चित्र अधूरा हो सकता है।

## 6. Error Budget: विश्वसनीयता और बदलाव का संतुलन

Error Budget, SLO द्वारा स्वीकार की गई सीमित असफलता का बजट है।

**Error Budget = 100% − SLO**

यदि किसी सेवा का availability SLO 99.9% है, तो error budget 0.1% है। दस लाख वैध अनुरोधों पर request-based budget में यह 1,000 असफल अनुरोधों के बराबर हो सकता है—बशर्ते SLI request-based हो और denominator ठीक परिभाषित हो।

Error budget का उद्देश्य विफलता को सामान्य बताना नहीं है। इसका उद्देश्य टीम को डेटा के आधार पर तय करने में मदद करना है कि नई सुविधाएँ जारी रखनी चाहिए या पहले reliability सुधारना चाहिए।

उदाहरणात्मक नीति:
- बजट सामान्य स्थिति में है: सामान्य release प्रक्रिया जारी।
- बजट तेजी से खर्च हो रहा है: जोखिम समीक्षा, अतिरिक्त परीक्षण और rollout धीमा।
- बजट समाप्त: गैर-जरूरी बदलाव रोकें; सुरक्षा सुधार और reliability fixes को प्राथमिकता दें।
- घटना के बाद: कारण, सुधार और पुनःमापन दर्ज करें।

Google SRE error budgets को reliability और feature development के बीच संतुलन बनाने का नियंत्रण मानता है। [Google SRE — Error Budget Policy](https://sre.google/workbook/error-budget-policy/)

## 7. Latency: औसत से आगे सोचें

Latency का अर्थ है अनुरोध शुरू होने और परिणाम मिलने के बीच का समय। केवल average latency देखने से धीमे अनुभव वाले ग्राहकों की समस्या छिप सकती है।

- **p50:** आधे अनुरोध इस समय या इससे कम में पूरे हुए।
- **p95:** 95% अनुरोध इस समय या इससे कम में पूरे हुए।
- **p99:** 99% अनुरोध इस समय या इससे कम में पूरे हुए।

उदाहरण: p50 = 1.2 सेकंड और p95 = 8 सेकंड हो सकता है। इसका अर्थ है कि अधिकांश अनुरोध तेज हैं, लेकिन धीमे अनुरोधों का एक महत्वपूर्ण हिस्सा बहुत अधिक समय ले रहा है।

AI Agent की end-to-end latency में कई चरण शामिल हो सकते हैं:
1. ग्राहक का अनुरोध प्राप्त करना;
2. authentication और authorization;
3. retrieval/search;
4. model inference;
5. tool/API call;
6. validation या human approval;
7. अंतिम परिणाम लौटाना और सुरक्षित रूप से दर्ज करना।

हर चरण का समय अलग trace/span में मापें। केवल model-provider latency देखकर पूरे Agent का प्रदर्शन घोषित न करें।

## 8. AI Agent के लिए विशेष SLIs

AI Agent में HTTP availability के अतिरिक्त कार्य और परिणाम की गुणवत्ता भी महत्वपूर्ण है।

| SLI | क्या मापता है | मापन में सावधानी |
|---|---|---|
| Task completion rate | सफलतापूर्वक पूरे हुए कार्य | “सफल” की acceptance rule तय हो |
| Valid answer rate | समीक्षा में वैध पाए गए उत्तर | नमूना, rubric और reviewer दर्ज हों |
| Groundedness | उत्तर का स्वीकृत स्रोतों से समर्थन | citation मौजूद होना अपने आप सत्यता नहीं |
| Tool-call success | सफल tool calls का अनुपात | logical task और individual retry अलग रखें |
| Retrieval relevance | उपयोगी संदर्भ प्राप्त होने की गुणवत्ता | benchmark dataset और relevance rubric |
| Human escalation rate | मानव सहायता को भेजे गए कार्य | हर escalation खराबी नहीं; कभी यह सुरक्षा उपाय है |
| Safety incident rate | परिभाषित सुरक्षा घटनाएँ | घटना की गंभीरता और denominator अलग दर्ज हों |
| Data freshness | स्रोत डेटा कितना नया है | source update और index update का अंतर |
| Customer acceptance | ग्राहक द्वारा स्वीकार परिणाम | acceptance criteria और response window स्पष्ट हों |
| Abandonment rate | अधूरे छोड़े गए कार्य | ग्राहक के स्वैच्छिक रुकने और system failure में अंतर |

Quality metrics के लिए मानवीय समीक्षा, परीक्षण dataset और समय-समय पर पुनर्मूल्यांकन आवश्यक है। एक model score को वास्तविक ग्राहक सफलता का पूर्ण विकल्प न मानें।

## 9. सही denominator और निष्पक्ष रिपोर्टिंग

Metric तभी उपयोगी है जब numerator और denominator दोनों स्पष्ट हों।

उदाहरण:
- “100% tool success” कहने से पहले बताएं कि कुल कितने tool calls हुए।
- 2 सफल requests को 2/2 = 100% बताना गणितीय रूप से सही है, पर बड़े पैमाने की reliability का प्रमाण नहीं।
- Retry के बाद सफल हुई request को एक logical request के रूप में गिनना है या हर attempt को अलग—यह पहले तय करें।
- ग्राहक द्वारा cancel किया गया कार्य, system timeout और safety refusal एक ही category नहीं हैं।
- छोटे sample पर confidence सीमाएँ और sample size दिखाएँ।

रिपोर्ट में केवल प्रतिशत न दें; count, measurement window, source, exclusions, sample size और data completeness भी लिखें। “डेटा उपलब्ध नहीं” का अर्थ शून्य विफलता नहीं है।

## 10. सेवा की सीमाएँ अलग-अलग मापें

एक AI सेवा अक्सर कई निर्भरताओं से बनती है। प्रत्येक सीमा का अपना SLI और owner हो सकता है:

| सेवा सीमा | संभावित माप |
|---|---|
| Frontend | page load, usable interaction, browser error |
| Public API | successful requests, latency, rate-limit response |
| Identity | sign-in success, authorization failure |
| Model provider | request success, provider latency, quota errors |
| Retrieval | query success, relevance, index freshness |
| Tool integration | tool success, timeout, permission denial |
| Database | query latency, connection saturation, error rate |
| Queue/worker | queue age, processing delay, dead-letter count |
| Delivery | artifact availability, integrity, customer receipt |

किसी third-party model provider का uptime आपके पूरे उत्पाद का uptime नहीं है। इसी प्रकार आपके API का 200 response ग्राहक के लिए उपयोगी अंतिम परिणाम की गारंटी नहीं देता।

## 11. Observability: Metrics, Logs और Traces

तीन प्रकार के telemetry data एक-दूसरे के पूरक हैं:

- **Metrics:** समय के साथ aggregated माप—request rate, error rate, latency, queue depth।
- **Logs:** किसी घटना का संदर्भ—कब क्या हुआ, किस component ने error दिया।
- **Traces:** एक request की पूरी यात्रा—कौन-सा component कब चला और कितना समय लगा।

OpenTelemetry common semantic conventions के माध्यम से spans, metrics और attributes को एकसमान नाम और अर्थ देने में मदद करता है। इससे अलग-अलग components के telemetry को जोड़ना सरल होता है। [OpenTelemetry — Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/) और [How to Write Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/how-to-write-conventions/)

Privacy-सुरक्षित telemetry के नियम:
- Password, API key, access token या पूरा निजी prompt log न करें।
- Customer identifiers को जहाँ संभव हो pseudonymous रखें।
- Logs में retention और access policy लागू करें।
- Trace attributes में high-cardinality या संवेदनशील डेटा अनावश्यक रूप से न जोड़ें।
- Sampling policy और dropped telemetry का प्रभाव दर्ज करें।
- Production telemetry को debugging के नाम पर सार्वजनिक repository में न डालें।

## 12. Capacity, Quotas और Backpressure

अचानक traffic बढ़ने पर सेवा की रक्षा के लिए पहले से सीमा और प्रतिक्रिया तय होनी चाहिए।

- **Rate limit:** किसी ग्राहक या key के अनुरोधों की अधिकतम दर।
- **Quota:** अवधि के भीतर उपयोग की सीमा।
- **Concurrency limit:** एक समय में चल रहे कार्यों की सीमा।
- **Queue:** अस्थायी रूप से काम को क्रम में रखना।
- **Backpressure:** क्षमता भरने पर नए काम को नियंत्रित या धीमा करना।
- **Circuit breaker:** लगातार विफल dependency को कुछ समय के लिए call न करना।
- **Retry with backoff:** अस्थायी विफलता के बाद नियंत्रित अंतराल से पुनः प्रयास।
- **Fallback:** मुख्य component उपलब्ध न हो तो सुरक्षित वैकल्पिक व्यवहार।

Fallback को गलत उत्तर देने का बहाना न बनाएं। यदि सुरक्षित विकल्प उपलब्ध नहीं है, तो ग्राहक को स्पष्ट रूप से बताएं कि कार्य पूरा नहीं हुआ और आगे क्या किया जा सकता है।

## 13. Graceful Degradation और Customer Experience

अच्छा ग्राहक अनुभव केवल तेज उत्तर नहीं, बल्कि हर अवस्था में स्पष्टता है।

1. **Onboarding:** सेवा क्या कर सकती है और क्या नहीं—पहले से स्पष्ट।
2. **Request confirmation:** ग्राहक को अनुरोध ID और प्राप्ति की पुष्टि।
3. **Progress:** लंबा काम हो तो वर्तमान चरण और अनुमानित स्थिति।
4. **Timeout:** अनिश्चित प्रतीक्षा के बजाय समय सीमा और recovery विकल्प।
5. **Retry:** दोबारा भेजने से duplicate payment या duplicate action न हो।
6. **Partial result:** अधूरे परिणाम को पूर्ण बताने के बजाय सीमा स्पष्ट करें।
7. **Human handoff:** मानव सहायता कब और कैसे मिलेगी, यह स्पष्ट हो।
8. **Delivery:** फ़ाइल/परिणाम की integrity, version और receipt दर्ज हों।
9. **Feedback:** शिकायत, correction और acceptance का सरल रास्ता।
10. **Accessibility:** keyboard, screen reader, भाषा और स्पष्ट error message का ध्यान।

ग्राहक को “सिस्टम में समस्या है” कहने से अधिक उपयोगी है: कौन-सा काम प्रभावित है, क्या सुरक्षित है, क्या दोबारा करने की जरूरत है और अगला update कब मिलेगा।

## 14. SLA लिखने से पहले

SLA व्यावसायिक और कानूनी महत्व वाला दस्तावेज़ हो सकता है। इसे केवल marketing वाक्य या अनुमानित uptime के आधार पर प्रकाशित न करें। आवश्यक विषयों में शामिल हो सकते हैं:

- सेवा का नाम, संस्करण और scope;
- उपलब्धता या अन्य SLI की स्पष्ट परिभाषा;
- measurement window और authoritative measurement source;
- ग्राहक/प्रदाता की जिम्मेदारियाँ;
- support hours और response-time tiers;
- planned maintenance की सूचना;
- exclusions और third-party dependency boundaries;
- incident notification और communication channel;
- लक्ष्य चूकने पर service credits या अन्य remedies;
- claim submission की प्रक्रिया और समय-सीमा;
- data protection, retention और termination के संबंधित प्रावधान;
- संशोधन, renewal और dispute प्रक्रिया।

किसी SLA में “99.9% uptime” लिखना तभी अर्थपूर्ण है जब यह स्पष्ट हो कि कौन-सी सेवा, किस अवधि में, किस गणना से और किन शर्तों पर मापी जाएगी। कानूनी समीक्षा और वास्तविक operational capability की पुष्टि के बिना SLA प्रकाशित नहीं करना चाहिए। यह लेख कानूनी सलाह नहीं है।

## 15. उदाहरणात्मक SLO तालिका

नीचे के लक्ष्य केवल design exercise के उदाहरण हैं—सार्वभौमिक मानक, SRI के लक्ष्य या किसी सेवा की गारंटी नहीं।

| क्षेत्र | उदाहरणात्मक SLI | उदाहरणात्मक लक्ष्य |
|---|---|---|
| API availability | सफल वैध अनुरोध | मासिक ≥ 99.5% |
| API latency | p95 response time | ≤ 1 सेकंड |
| Agent completion | स्वीकृत test tasks | ≥ 95% |
| Tool integration | सफल logical tool calls | ≥ 99% |
| Delivery integrity | checksum सत्यापित artifacts | 100% |
| Support acknowledgement | support request पर प्रथम प्रतिक्रिया | निर्धारित support window में |
| Safety | गंभीर अनधिकृत action | शून्य सहनशीलता नीति; घटना-परिभाषा स्पष्ट |

लक्ष्य तय करने से पहले baseline data, customer needs, architecture, provider limits, staffing, cost और जोखिम समझें। पहले से असंभव लक्ष्य घोषित करने के बजाय मापें, समीक्षा करें और फिर जिम्मेदारी से प्रतिबद्ध हों।

## 16. Monitoring और Alerting का व्यावहारिक ढाँचा

हर SLO के लिए:
1. SLI की लिखित परिभाषा बनाएं।
2. मापन source और owner तय करें।
3. Dashboard पर current value, target और trend दिखाएँ।
4. Error budget burn rate पर alert रखें।
5. ग्राहक-प्रभाव वाले synthetic checks चलाएँ।
6. वास्तविक user journeys को privacy-safe तरीके से मापें।
7. Alert में action, severity और escalation owner लिखें।
8. False alarms और missed incidents की नियमित समीक्षा करें।

हर metric पर alert भेजना उपयोगी नहीं। Alert उस स्थिति में होना चाहिए जहाँ किसी व्यक्ति से कार्रवाई अपेक्षित है। अन्यथा dashboard या periodic report पर्याप्त हो सकती है।

## 17. Incident Communication और Status Page

सेवा में बाधा आने पर संचार भी service quality का हिस्सा है। Incident update में:
- घटना की शुरुआत और ज्ञात प्रभाव;
- प्रभावित सेवा/ग्राहक समूह;
- क्या काम कर रहा है और क्या बाधित है;
- सुरक्षित workaround, यदि उपलब्ध हो;
- अगला update कब आएगा;
- समाधान के बाद कारण और सुधार की स्थिति।

कारण की पुष्टि से पहले अनुमान को तथ्य न बताएं। “समस्या हल हो गई” तभी कहें जब recovery checks और ग्राहक-प्रभाव वाले परीक्षण सफल हों। Status page का हरा रंग अपने आप स्वतंत्र सत्यापन नहीं है; उसका data source और update process भी विश्वसनीय होना चाहिए।

## 18. Service Review Report का नमूना

| Field | दर्ज करने योग्य जानकारी |
|---|---|
| Service/version | मापी गई सेवा और version |
| Reporting period | आरंभ/समाप्ति, timezone |
| SLI definition | numerator, denominator, exclusions |
| Target/SLO | लक्ष्य और अनुमोदित owner |
| Actual result | मापा परिणाम और sample size |
| Error budget | उपलब्ध, खर्च और burn rate |
| Customer impact | प्रभावित कार्य/ग्राहक |
| Incidents | घटना ID, अवधि, स्थिति |
| Dependencies | model, cloud, database, external APIs |
| Quality/safety | evaluation और incident evidence |
| Support | tickets, acknowledgement, resolution |
| Evidence | dashboard/export/report reference |
| Status | VERIFIED / INCOMPLETE / NOT MEASURED |

इस रिपोर्ट को केवल वास्तविक telemetry और support records से भरें। अनुमान को actual, test result को production result और provider status को end-to-end customer experience न बताएं।

## 19. SRI के संदर्भ में प्रमाण की सीमा

यह भाग AI Agent SLO, SLA, performance measurement और customer experience का नया शैक्षिक लेख है। इससे यह सिद्ध नहीं होता कि SRI ने कोई सार्वजनिक SLA प्रकाशित किया है, किसी उत्पाद का uptime मापा है, निर्धारित SLO अपनाए हैं, ग्राहक support team स्थापित की है, service credits की व्यवस्था बनाई है या वास्तविक customer experience metrics एकत्र किए हैं।

ऐसे दावों के लिए versioned service definition, वास्तविक production telemetry, measurement method, समय-अवधि, incident records, support records, ग्राहक acceptance evidence और अधिकृत SLA दस्तावेज़ आवश्यक होंगे। जहाँ प्रमाण उपलब्ध नहीं है, स्थिति **NOT MEASURED** या **NOT VERIFIED** लिखें—शून्य त्रुटि या 100% गुणवत्ता नहीं।

## 20. निष्कर्ष

Service-Level Engineering का मूल क्रम है:

**ग्राहक की अपेक्षा समझें → SLI परिभाषित करें → यथार्थवादी SLO तय करें → telemetry से मापें → Error Budget देखें → incident और customer feedback पर कार्रवाई करें → प्रमाण के आधार पर सुधारें।**

SLA तभी जिम्मेदार प्रतिबद्धता बनता है जब सेवा की वास्तविक क्षमता, मापन और ग्राहक-उपाय स्पष्ट हों। AI Agent के लिए सफलता का अर्थ केवल server का चालू रहना नहीं, बल्कि ग्राहक का सुरक्षित और स्वीकार्य काम पूरा होना है।

## सार्वजनिक संदर्भ

1. [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
2. [Google SRE Workbook — Error Budget Policy](https://sre.google/workbook/error-budget-policy/)
3. [AWS Well-Architected — Availability and Recovery Objectives](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel-availability-and-recovery-objectives.html)
4. [OpenTelemetry — Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/)
5. [OpenTelemetry — How to Write Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/how-to-write-conventions/)

---
**श्रृंखला स्थिति:** भाग 199 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
