# भाग 186 — AI Agent Reliability Engineering, Fault Tolerance, Resilience एवं Disaster Recovery

![भाग 186 का आरेख: विश्वसनीयता, विफलता-सहनशीलता और आपदा-पुनर्प्राप्ति](../assets/diagrams/part-186-ai-agent-reliability-disaster-recovery.svg)

## 1. परिचय

AI Agent केवल उत्तर देने वाला मॉडल नहीं होता। वह निर्देश समझ सकता है, उपकरणों/API का उपयोग कर सकता है, कई चरणों में काम कर सकता है और बाहरी प्रणालियों पर निर्भर रह सकता है। इसलिए उसकी विश्वसनीयता का अर्थ केवल सही उत्तर देना नहीं है। उसे विफलताओं के बीच सुरक्षित रहना, अधूरे काम की स्थिति पहचानना, अनावश्यक दोहराव रोकना और आवश्यकता पड़ने पर नियंत्रित ढंग से सेवा बहाल करना भी आना चाहिए।

**Reliability Engineering (विश्वसनीयता अभियांत्रिकी)** ऐसी विधियों का समूह है जिनसे प्रणाली निर्धारित परिस्थितियों में अपेक्षित काम लगातार और सुरक्षित रूप से कर सके। **Resilience (लचीलापन)** का अर्थ है व्यवधान के बावजूद आवश्यक कार्य जारी रखना या शीघ्रता से वापस आना। **Fault Tolerance (विफलता-सहनशीलता)** का अर्थ है किसी घटक के विफल होने पर भी प्रणाली का आवश्यक हिस्सा काम करता रहे।

## 2. विश्वसनीयता के मुख्य आयाम

- **Availability:** आवश्यकता के समय सेवा उपलब्ध होना।
- **Correctness:** परिणाम अपेक्षित नियमों और तथ्यों के अनुरूप होना।
- **Durability:** स्वीकृत डेटा और कार्य-स्थिति अनपेक्षित बंदी के बाद भी सुरक्षित रहना।
- **Recoverability:** विफलता के बाद ज्ञात, परीक्षणित प्रक्रिया से बहाली।
- **Consistency:** अलग-अलग घटकों में स्थिति का विरोधाभास न होना।
- **Safety:** पुनः प्रयास या fallback के कारण अनधिकृत/हानिकारक कार्रवाई न होना।

केवल uptime पर्याप्त नहीं है। कोई एजेंट लगातार उपलब्ध होकर भी गलत भुगतान, दोहरी बुकिंग या गलत डेटा परिवर्तन कर सकता है। इसलिए तकनीकी उपलब्धता और कार्य की शुद्धता दोनों मापें।

## 3. Failure Domains और निर्भरता मानचित्र

विफलता किसी एक मॉडल तक सीमित नहीं होती। संभावित क्षेत्र हैं:

1. मॉडल/API अनुपलब्ध या धीमा होना।
2. नेटवर्क, DNS या authentication विफल होना।
3. डेटाबेस, queue, object storage या cache का बाधित होना।
4. बाहरी tool/service का schema या व्यवहार बदलना।
5. गलत/दुर्भावनापूर्ण input और prompt injection।
6. rate limit, quota, capacity या लागत सीमा।
7. deployment/configuration की त्रुटि।
8. मानव स्वीकृति, भुगतान या ग्राहक-संबंधी चरण का अधूरा रहना।

हर निर्भरता के लिए owner, criticality, timeout, fallback, data classification और recovery प्रक्रिया दर्ज करें। साझा dependency कई सेवाओं को एक साथ रोक सकती है; इसे common-mode failure कहते हैं।

## 4. Timeout, Retry और Backoff

किसी बाहरी अनुरोध को अनिश्चित समय तक प्रतीक्षा नहीं करनी चाहिए। उचित timeout रखें और कुल workflow के लिए भी deadline निर्धारित करें।

- केवल अस्थायी और पुनः प्रयास योग्य त्रुटियों पर retry करें।
- **Exponential backoff** में प्रयासों के बीच प्रतीक्षा क्रमशः बढ़ती है।
- **Jitter** यादृच्छिक अंतर जोड़ता है ताकि अनेक clients एक ही क्षण फिर अनुरोध न भेजें।
- अधिकतम प्रयास और कुल समय सीमा तय करें।
- स्थायी त्रुटि, invalid input, permission denial या स्पष्ट business rejection को बार-बार retry न करें।

Retry से duplicate side effects हो सकते हैं। इसलिए बाहरी write operation के लिए idempotency key या समान नियंत्रण आवश्यक है।

## 5. Idempotency और Duplicate रोकथाम

**Idempotent operation** वह है जिसे समान पहचान के साथ दोहराने पर अनचाहा अतिरिक्त प्रभाव न हो। उदाहरण के लिए, एक ही order ID के लिए payment capture को बिना जाँच दो बार चलाना सुरक्षित नहीं है।

सुरक्षित pattern:

1. हर logical operation को unique request/operation ID दें।
2. उस ID और परिणाम को durable store में दर्ज करें।
3. दोबारा अनुरोध आने पर पहले का परिणाम लौटाएँ या स्थिति जाँचें।
4. बाहरी provider की idempotency सुविधा उपलब्ध हो तो उसका उपयोग करें।
5. अनिश्चित परिणाम पर नया भुगतान/आदेश बनाने के बजाय reconciliation करें।

Idempotency key अकेले पर्याप्त नहीं; उसकी अवधि, scope, concurrency और data retention भी परिभाषित हों।

## 6. Circuit Breaker और Bulkhead

**Circuit breaker** लगातार विफल dependency को कुछ समय के लिए call करना रोकता है। सामान्य अवस्थाएँ:

- Closed: अनुरोध सामान्य रूप से जा रहे हैं।
- Open: विफलताओं के बाद अनुरोध रोक दिए गए हैं।
- Half-open: सीमित परीक्षण अनुरोध से जाँचा जाता है कि सेवा वापस आई या नहीं।

**Bulkhead** अलग-अलग कार्यों के संसाधन अलग रखता है, ताकि एक धीमा या विफल कार्य पूरी प्रणाली के worker, connection या queue संसाधन समाप्त न कर दे।

इन controls को स्पष्ट threshold, cooldown और monitoring के साथ लागू करना चाहिए। अत्यधिक आक्रामक circuit breaker स्वयं उपलब्धता घटा सकता है।

## 7. Graceful Degradation और Safe Fallback

जब कोई dependency उपलब्ध न हो, तब प्रणाली को सुरक्षित रूप से सीमित सेवा देनी चाहिए। उदाहरण:

- नवीन जानकारी न मिले तो पुरानी जानकारी को स्पष्ट timestamp के साथ दिखाएँ।
- गैर-आवश्यक summarization रोककर मुख्य सुरक्षित workflow चालू रखें।
- confidence या validation कम हो तो स्वचालित निर्णय रोककर मानव समीक्षा माँगें।
- अनुमति सेवा अनुपलब्ध हो तो संवेदनशील कार्रवाई को default रूप से रोकें।

Fallback को चुपचाप कम गुणवत्ता वाला परिणाम नहीं देना चाहिए। उपयोगकर्ता और downstream system को सीमा, freshness और स्थिति बतानी चाहिए। सुरक्षा नियंत्रणों को fallback के नाम पर कभी bypass न करें।

## 8. Durable Queue, Checkpoint और Workflow Recovery

बहु-चरणीय agent workflow में हर चरण की स्थिति स्पष्ट होनी चाहिए: Pending, Running, Succeeded, Failed, Waiting for Approval या Cancelled।

- Queue संदेशों को durable रूप से रखें और acknowledgement का अर्थ स्पष्ट करें।
- **Checkpoint** में अंतिम सुरक्षित प्रगति और आवश्यक संदर्भ सहेजें।
- Worker बंद होने पर lease/visibility timeout समाप्त होने के बाद काम पुनः उपलब्ध हो।
- पुनः शुरू करते समय पहले से सफल side effects की जाँच करें।
- poison message को सीमित retry के बाद quarantine/dead-letter queue में भेजें।
- मानव स्वीकृति की प्रतीक्षा में workflow को durable pause दें; उसे अनंतकाल तक worker में न रोकें।

Checkpoint में secrets या अनावश्यक निजी सामग्री न रखें। State versioning और migration नीति भी आवश्यक है।

## 9. Redundancy, Failover और Dependency Health

Redundancy में एक से अधिक instance या failure domain तैयार रखे जाते हैं। Failover प्राथमिक घटक विफल होने पर दूसरे घटक पर संचालन स्थानांतरित करता है।

लेकिन केवल दूसरा server होना पर्याप्त नहीं। जाँचें:

- क्या replica में पर्याप्त ताज़ा डेटा है?
- क्या credentials, DNS, certificates और network routes उपलब्ध हैं?
- क्या failover स्वचालित है या मानव निर्णय चाहिए?
- क्या split-brain या दो सक्रिय writers का जोखिम है?
- क्या backup/replica उसी खाते, क्षेत्र या अधिकार-सीमा में फँसा है?

Health check केवल process चलने का संकेत न हो। Liveness, readiness और dependency health अलग-अलग मापें। Deep health check को स्वयं महँगा या अस्थिर न बनाएँ।

## 10. Backup, Restore और Data Integrity

Backup तभी उपयोगी है जब उसे वास्तव में restore किया जा सके।

- आवश्यक डेटाबेस, object files, configuration और recovery metadata का backup लें।
- Encryption, least-privilege access और अलग failure domain में प्रतियाँ रखें।
- Retention, deletion और legal hold नियम लिखें।
- Backup की integrity और restore procedure नियमित जाँचें।
- Restore के बाद referential integrity, record counts, checksums और application-level consistency सत्यापित करें।
- Backup में secrets हों तो उनका अलग सुरक्षा नियंत्रण रखें।

Replication, backup का विकल्प नहीं है: गलती या malicious deletion replica तक भी पहुँच सकती है।

## 11. RTO और RPO

**RTO (Recovery Time Objective):** व्यवधान के बाद सेवा कितनी देर में वापस आनी चाहिए।

**RPO (Recovery Point Objective):** बहाली के समय अधिकतम कितना पुराना डेटा स्वीकार्य है; अर्थात कितना डेटा खोने का जोखिम बजट में है।

उदाहरण: यदि किसी सेवा का RTO 4 घंटे और RPO 15 मिनट है, तो योजना को सेवा चार घंटे के भीतर वापस लानी होगी और डेटा-हानि का लक्ष्य अधिकतम 15 मिनट रखना होगा। ये केवल उदाहरण हैं—हर प्रणाली के लिए वास्तविक लक्ष्य business impact और लागत के आधार पर स्वीकृत होने चाहिए।

## 12. SLI, SLO और Error Budget

- **SLI:** वास्तविक माप, जैसे सफल अनुरोधों का अनुपात या p95 latency।
- **SLO:** चुनी गई अवधि में SLI का लक्ष्य।
- **SLA:** ग्राहक/पक्षों के बीच औपचारिक सेवा प्रतिबद्धता, यदि लागू हो।
- **Error budget:** SLO के भीतर स्वीकार्य विफलता की सीमा।

Agent systems में केवल HTTP success न मापें। Task completion, सही tool selection, policy compliance, duplicate side effects, human escalation और परिणाम की गुणवत्ता भी मापें। Metric की परिभाषा और गणना पारदर्शी होनी चाहिए।

## 13. Chaos Testing और Fault Injection

नियंत्रित fault injection से जाँचा जाता है कि dependency बंद होने, latency बढ़ने, queue भरने या worker crash होने पर प्रणाली कैसा व्यवहार करती है।

सुरक्षित परीक्षण के नियम:

1. पहले अलग test/staging वातावरण चुनें।
2. स्पष्ट hypothesis और rollback प्रक्रिया लिखें।
3. प्रभाव-सीमा सीमित रखें।
4. भुगतान, ग्राहक डेटा या production writes को बिना स्वीकृति प्रयोग में न लें।
5. निर्धारित stop condition पर परीक्षण रोकें।
6. अपेक्षित और वास्तविक परिणाम दर्ज करें।
7. कमियों को सुधारकर परीक्षण दोहराएँ।

Chaos engineering का उद्देश्य अव्यवस्था फैलाना नहीं, बल्कि नियंत्रित प्रयोग से अज्ञात कमजोरी खोजकर जोखिम घटाना है।

## 14. Incident Response और सुरक्षित Rollback

घटना के समय पहले उपयोगकर्ता, डेटा और सुरक्षा की रक्षा करें। फिर:

- घटना की पहचान, गंभीरता और समयरेखा दर्ज करें।
- प्रभावित सेवा, डेटा और निर्भरताओं की सीमा निर्धारित करें।
- जोखिमपूर्ण automation या writes को रोकें।
- सुरक्षित fallback या rollback अपनाएँ।
- payment/order जैसे बाहरी प्रभावों का reconciliation करें।
- बहाली के बाद integrity और access checks करें।
- मूल कारण, योगदान देने वाले कारक और सुधार कार्य दर्ज करें।

Rollback हमेशा सुरक्षित नहीं होता—नए schema या irreversible data migration के बाद पुराने version पर लौटना डेटा बिगाड़ सकता है। इसलिए backward-compatible बदलाव, migration plan और tested restore path आवश्यक हैं।

## 15. AI Agent के लिए विशेष जोखिम

Agent की स्वायत्तता reliability को अधिक जटिल बनाती है:

- मॉडल अलग-अलग प्रयासों में अलग tool चुन सकता है।
- prompt injection एजेंट को असुरक्षित कार्रवाई की ओर ले जा सकता है।
- context खोने पर workflow गलत चरण से शुरू हो सकता है।
- tool timeout के बाद भी बाहरी side effect सफल हो चुका हो सकता है।
- multi-agent प्रणाली में एक agent की गलत धारणा दूसरे तक फैल सकती है।

उपाय: tool allowlist, least privilege, schema validation, operation ID, approval gate, durable state, bounded retries, output verification और audit trail। संवेदनशील या अपरिवर्तनीय कार्रवाई के लिए मानव स्वीकृति आवश्यक रखें।

## 16. Reliability Readiness Checklist

- [ ] निर्भरता और failure-domain मानचित्र उपलब्ध है।
- [ ] प्रत्येक network/API call की timeout और कुल deadline है।
- [ ] Retry केवल transient errors पर, सीमा और jitter के साथ है।
- [ ] Write operations में duplicate रोकने का नियंत्रण है।
- [ ] Circuit breaker और bulkhead का व्यवहार परीक्षणित है।
- [ ] Fallback सुरक्षा और data policy का पालन करता है।
- [ ] Queue, checkpoint और workflow state durable हैं।
- [ ] Backup restore और integrity checks सफलतापूर्वक परीक्षणित हैं।
- [ ] RTO/RPO business owner द्वारा स्वीकृत और अभ्यासित हैं।
- [ ] SLI/SLO और alert thresholds परिभाषित हैं।
- [ ] Incident, rollback और reconciliation runbooks उपलब्ध हैं।
- [ ] Fault-injection परीक्षण नियंत्रित और दर्ज हैं।
- [ ] Agent tools की अनुमति सीमित है और संवेदनशील कार्रवाई पर approval है।

## 17. SRI के संदर्भ में सत्यापन की सीमा

यह भाग AI Agent reliability और disaster recovery का शैक्षिक ढाँचा प्रस्तुत करता है। इस लेख का commit होना अपने आप SRI में high availability, redundant deployment, automatic failover, tested backup, RTO/RPO compliance, chaos testing, incident-response readiness या production-grade disaster recovery सिद्ध नहीं करता। ऐसी स्थिति तभी कही जा सकती है जब संबंधित संसाधन, configuration, परीक्षण परिणाम, समय-मुद्रित logs और restore/failover evidence उपलब्ध हों।

**मुख्य सिद्धांत:** विश्वसनीय प्रणाली वह नहीं जिसमें कभी विफलता न हो; विश्वसनीय प्रणाली वह है जो विफलता को पहचानती है, उसके प्रभाव को सीमित करती है, डेटा और अधिकारों की रक्षा करती है तथा प्रमाणित प्रक्रिया से सुरक्षित रूप से वापस आती है।

## शब्दावली

| शब्द | सरल अर्थ |
|---|---|
| Reliability | अपेक्षित काम लगातार सही ढंग से करना |
| Resilience | व्यवधान के बाद संभलकर काम जारी रखना |
| Fault tolerance | घटक विफल होने पर भी आवश्यक सेवा बचाए रखना |
| Idempotency | एक ही operation दोहराने पर duplicate प्रभाव रोकना |
| Circuit breaker | विफल dependency को अस्थायी रूप से रोकना |
| Bulkhead | संसाधनों को अलग रखकर failure फैलने से रोकना |
| Checkpoint | सुरक्षित प्रगति का सहेजा हुआ बिंदु |
| RTO | सेवा बहाली का समय लक्ष्य |
| RPO | स्वीकार्य डेटा-हानि/पुराने डेटा का लक्ष्य |
| Failover | दूसरे घटक पर संचालन स्थानांतरित करना |

---
**संरक्षण स्थिति:** नया शैक्षिक लेख (NORMALIZED_TRANSCRIPTION); मूल पुराने संवाद का पुनर्प्राप्त शब्दशः transcript नहीं।
