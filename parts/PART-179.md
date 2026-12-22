# भाग 179 — AI Inference Serving, Model Deployment, APIs एवं Model Lifecycle Operations
*(AI Inference Serving, Model Deployment, APIs and Model Lifecycle Operations)*

![AI inference serving, deployment और model lifecycle का शैक्षिक चित्र](../assets/diagrams/part-179-ai-inference-serving-model-deployment-apis-lifecycle.svg)

## भूमिका

भाग 178 में हमने समझा कि AI मॉडल कैसे प्रशिक्षित, fine-tune और optimize किया जाता है। प्रशिक्षण के बाद अगला प्रश्न है: उपयोगकर्ता उस मॉडल से उत्तर कैसे प्राप्त करेगा? इसी प्रक्रिया को **Inference** कहते हैं। मॉडल को भरोसेमंद कंप्यूटिंग वातावरण में उपलब्ध कराना **Deployment** और लगातार अनुरोधों को संभालने की व्यवस्था **Serving** कहलाती है।

यह भाग सामान्य शैक्षिक व्याख्या है। यहाँ वर्णित architecture किसी सक्रिय SRI server, deployed model, API या production service का प्रमाण नहीं है।

## 1. Training और Inference में अंतर

- **Training:** मॉडल के parameters को उदाहरणों से सीखने के लिए बदला जाता है। इसमें forward pass, loss calculation और backpropagation शामिल हो सकते हैं।
- **Inference:** प्रशिक्षित parameters का उपयोग नए input पर prediction या उत्तर बनाने के लिए होता है। सामान्य inference में parameters update नहीं किए जाते।
- **Serving:** inference को API, application या अन्य interface के माध्यम से उपलब्ध कराना।
- **Deployment:** model artifact, runtime, configuration, dependencies और access controls को चुने हुए वातावरण में जारी करना।

Training प्रायः अधिक compute-intensive होती है; inference की लागत अनुरोधों की संख्या, model size, input/output length और hardware पर निर्भर करती है।

## 2. Inference request का सामान्य प्रवाह

1. उपयोगकर्ता application में प्रश्न या input देता है।
2. Client सुरक्षित connection के माध्यम से API gateway या service endpoint तक पहुँचता है।
3. Authentication और authorization जाँचे जाते हैं।
4. Input validation, size limits और आवश्यक preprocessing लागू होती है।
5. Request queue या scheduler उपयुक्त model worker को काम देता है।
6. Model runtime inference चलाता है।
7. Output validation, post-processing और आवश्यक safety checks होते हैं।
8. API परिणाम, status और request identifier के साथ उत्तर लौटाती है।
9. अनुमति-प्राप्त operational metrics और audit events दर्ज होते हैं।

हर चरण पर timeout, error handling और privacy controls की आवश्यकता होती है।

## 3. Model artifact और runtime

**Model artifact** में weights, configuration, tokenizer या processor files, architecture metadata और कभी-कभी अतिरिक्त assets शामिल होते हैं। Artifact को versioned और integrity-checked रखना चाहिए।

**Runtime** वह software environment है जो model को load और execute करता है। इसमें framework, libraries, drivers, hardware support और runtime configuration शामिल हो सकते हैं।

संगतता जाँचें:
- model architecture और runtime version;
- tokenizer/processor तथा input schema;
- CPU/GPU, memory और accelerator support;
- dependency और driver versions;
- license तथा model usage restrictions;
- artifact checksum और provenance।

केवल model file उपलब्ध होना सफल deployment का प्रमाण नहीं है।

## 4. Serving architecture के विकल्प

- **Single-process service:** कम traffic या prototype के लिए सरल, पर सीमित scalability और fault isolation।
- **Dedicated model server:** model loading, batching, scheduling और metrics को अलग सेवा में संभाल सकता है।
- **Containerized service:** dependencies को repeatable image में पैक करता है; image security और resource limits जरूरी हैं।
- **Managed inference platform:** provider infrastructure संभालता है, लेकिन data location, cost, retention, lock-in और contractual controls की समीक्षा आवश्यक है।
- **Edge inference:** model को device या स्थानीय gateway पर चलाता है; latency और connectivity लाभ हो सकते हैं, पर hardware और update constraints रहते हैं।
- **Hybrid architecture:** संवेदनशील या latency-critical कार्य स्थानीय और अन्य कार्य cloud में चल सकते हैं।

किसी एक architecture को हर उपयोग के लिए सर्वोत्तम नहीं माना जा सकता।

## 5. API की भूमिका

API (Application Programming Interface) software components के बीच स्पष्ट contract बनाती है। एक inference API में सामान्यतः ये तत्व होते हैं:

- endpoint और HTTP method;
- authentication mechanism;
- request और response schema;
- supported model/version identifier;
- error codes और status meanings;
- timeout, rate limit और payload-size limit;
- versioning तथा deprecation policy।

उदाहरण के लिए request में text, language और अपेक्षित output format हो सकता है। Response में generated result, model version, request ID और usage metadata दिया जा सकता है। निजी जानकारी को अनावश्यक रूप से response या logs में नहीं लौटाना चाहिए।

## 6. Authentication और authorization

Authentication बताता है कि caller कौन है; authorization बताता है कि उसे क्या करने की अनुमति है।

- प्रत्येक caller या service को अलग identity दें।
- Least privilege अपनाएँ।
- API keys या tokens को source code और public repository में न रखें।
- Secret rotation, expiry और revocation प्रक्रिया रखें।
- Sensitive endpoints पर TLS और मजबूत access policy लागू करें।
- Admin, inference और monitoring permissions अलग रखें।
- अनधिकृत उपयोग, credential leakage और abnormal traffic पर alert रखें।

API key को छिपा हुआ URL parameter बनाकर भेजना सुरक्षित विकल्प नहीं है। Secret को सुरक्षित secret manager या समकक्ष व्यवस्था में रखना चाहिए।

## 7. Input validation और abuse prevention

मॉडल को मिलने वाला input सीमित और अपेक्षित format में होना चाहिए।

- Schema, type, length और file type validate करें।
- Maximum token, image size और request size तय करें।
- Malformed input और unsupported content पर स्पष्ट error दें।
- Rate limiting, quotas और concurrency limits रखें।
- Prompt injection या hostile content को केवल input filtering से हल हुआ न मानें; system-level controls और tool permissions भी जरूरी हैं।
- User-supplied files को सुरक्षित ढंग से scan और process करें।
- High-risk actions के लिए human confirmation रखें।

Validation model की reasoning को पूर्णतः नियंत्रित नहीं करती; यह केवल कुछ input और system risks घटाती है।

## 8. Latency, throughput और concurrency

- **Latency:** एक request को उत्तर मिलने में लगा समय।
- **Throughput:** एक समयावधि में पूरी हुई requests या processed tokens की संख्या।
- **Concurrency:** एक साथ चल रही requests की संख्या।
- **Availability:** निर्धारित अवधि में सेवा उपलब्ध रहने का अनुपात।
- **Error rate:** असफल requests का अनुपात।

औसत latency अकेली पर्याप्त नहीं। p50, p95 और p99 जैसे percentile metrics tail latency दिखाते हैं। उदाहरण के लिए p95 बताता है कि 95 प्रतिशत requests उस समय या उससे कम में पूरी हुईं।

Concurrency बढ़ाने से throughput बढ़ सकता है, लेकिन memory pressure, queueing और latency भी बढ़ सकती है। Load test वास्तविक उपयोग के अनुरूप होना चाहिए।

## 9. Batching और dynamic batching

Batching में कई inputs को एक model execution में समूहित किया जाता है। इससे accelerator utilization बेहतर हो सकता है।

- **Static batching:** पहले से तय batch size।
- **Dynamic batching:** थोड़े समय तक requests इकट्ठी करके batch बनाना।
- **Continuous batching:** generation workload में उपलब्ध slots को लगातार भरना।

Batching का trade-off है: बड़े batches compute दक्षता बढ़ा सकते हैं, पर queue wait और memory use बढ़ाते हैं। Interactive और offline workloads के लिए अलग नीति उपयुक्त हो सकती है।

## 10. Streaming और token-by-token response

कुछ generative systems पूरा उत्तर बनने से पहले tokens stream करते हैं। इससे उपयोगकर्ता को पहला output जल्दी दिख सकता है।

महत्वपूर्ण माप:
- Time to First Token (TTFT);
- inter-token latency;
- total generation time;
- stream interruption rate।

Streaming में client disconnect, cancellation, partial response और safety handling की स्पष्ट नीति होनी चाहिए। अधूरे output को पूर्ण उत्तर की तरह प्रस्तुत न करें।

## 11. Caching

Caching दोहराए गए काम को कम कर सकती है:
- response cache;
- embedding cache;
- model artifact cache;
- prompt-prefix या computation cache।

Cache key में model version, relevant configuration और input context का सही प्रतिनिधित्व होना चाहिए। निजी या tenant-specific उत्तर को गलत उपयोगकर्ता तक पहुँचाने का जोखिम cache isolation से नियंत्रित करें। TTL, invalidation और stale-result नीति लिखित होनी चाहिए।

## 12. Scaling और load balancing

- **Vertical scaling:** अधिक CPU, RAM या accelerator capacity।
- **Horizontal scaling:** कई workers या replicas।
- **Load balancing:** requests को उपलब्ध workers में बाँटना।
- **Autoscaling:** मापे गए demand के आधार पर capacity बदलना।

Autoscaling में cold-start, model loading time, accelerator availability, scale-down delay और लागत को ध्यान में रखें। केवल CPU utilization से AI workload का पूरा दबाव नहीं समझा जा सकता; GPU memory, queue depth और token throughput भी महत्वपूर्ण हैं।

## 13. Resource management और cost

Inference लागत पर प्रभाव डालने वाले कारक:
- model parameters और architecture;
- input तथा output token count;
- precision और quantization;
- hardware type और utilization;
- batching तथा cache hit rate;
- idle capacity और autoscaling;
- provider pricing और data transfer।

प्रति request या प्रति हजार tokens की लागत के साथ quality और latency भी मापें। सबसे सस्ता विकल्प तभी उपयोगी है जब वह आवश्यक गुणवत्ता, सुरक्षा और reliability पूरी करे।

## 14. Quantization और inference optimization

Quantization weights या activations को कम precision में दर्शा सकती है। इससे memory और compute लागत घट सकती है, लेकिन कुछ workloads में accuracy या output quality प्रभावित हो सकती है।

अन्य तकनीकें:
- operator/kernel optimization;
- graph compilation;
- pruning या distillation से छोटा model;
- efficient attention या KV-cache management;
- hardware-aware model selection।

हर optimization को representative evaluation set पर जाँचें। benchmark में hardware, batch size, sequence length, precision और runtime version दर्ज करें।

## 15. Deployment environments

सामान्यतः तीन वातावरण रखे जाते हैं:

1. **Development:** स्थानीय प्रयोग और प्रारंभिक integration।
2. **Staging:** production-जैसी configuration में release candidate की जाँच।
3. **Production:** वास्तविक उपयोगकर्ताओं के लिए नियंत्रित सेवा।

Environment variables, secrets, network access और data policies अलग रखें। Staging में production secrets या अनावश्यक वास्तविक customer data न डालें।

## 16. Release strategies और rollback

- **All-at-once:** एक साथ नया version जारी करना; सरल लेकिन जोखिम अधिक।
- **Rolling deployment:** replicas को क्रमशः बदलना।
- **Canary release:** थोड़े traffic पर नया version जाँचना।
- **Blue-green:** पुरानी और नई environments के बीच नियंत्रित switch।
- **Shadow evaluation:** नए model को copy किए गए traffic पर जाँचना, पर उसका output उपयोगकर्ता को न दिखाना।

Release से पहले health checks, smoke tests, load tests, security checks और quality gates रखें। Regression या गंभीर incident पर ज्ञात-अच्छे version पर rollback करने का अभ्यास करें।

## 17. Model versioning और lifecycle

हर release में model version के साथ निम्न जानकारी रखें:
- artifact identifier और checksum;
- source तथा license;
- training/fine-tuning lineage;
- tokenizer, runtime और dependency versions;
- evaluation report;
- configuration और safety policy;
- release date, owner और approval;
- known limitations और rollback target।

Lifecycle में development, validation, release, monitoring, update, retirement और archival शामिल हैं। पुराने model को हटाने से पहले dependent applications और retention obligations की समीक्षा करें।

## 18. Monitoring और observability

Monitoring के चार महत्वपूर्ण क्षेत्र हैं:

**Service metrics:** request count, latency percentiles, error rate, availability, queue depth।

**Resource metrics:** CPU/GPU utilization, memory, temperature, disk, network और worker restarts।

**Model metrics:** output quality indicators, refusal rate, drift signals, user feedback और task-specific evaluation।

**Operational events:** deployment, configuration change, incident, access denial और rollback।

Logs में passwords, tokens, निजी prompts या संवेदनशील customer data को बिना आवश्यकता न रखें। जहाँ संभव हो, data minimization, redaction और retention limits लागू करें।

## 19. Model quality और production feedback

Production में response मिलना यह साबित नहीं करता कि उत्तर सही है। Quality की जाँच task के अनुसार करनी चाहिए:
- factuality और correctness;
- relevance और completeness;
- robustness और consistency;
- bias और subgroup performance;
- unsafe output और policy violations;
- human review तथा user feedback।

भाग 176 में मॉडल मूल्यांकन और monitoring के सिद्धांत विस्तार से दिए गए हैं। Production feedback को सीधे training data में डालना उचित नहीं; पहले consent, rights, privacy, quality और poisoning risks जाँचें।

## 20. Privacy, security और governance

- Data minimization और purpose limitation अपनाएँ।
- Applicable privacy laws, contracts और retention rules की समीक्षा करें।
- Model provider की data-use और retention terms समझें।
- Network segmentation और least privilege रखें।
- Software/model supply chain और dependency vulnerabilities जाँचें।
- Prompt injection, model extraction, denial-of-service और data leakage जैसे जोखिमों का threat model बनाएँ।
- Incident response, notification और recovery procedures तैयार रखें।
- High-impact निर्णयों में human oversight और appeal path रखें।

सुरक्षा एक बार का deployment task नहीं, निरंतर lifecycle responsibility है।

## 21. Reliability और failure handling

सामान्य failure स्थितियाँ: model load न होना, GPU memory समाप्त होना, provider timeout, malformed response, network failure और overload।

उपाय:
- bounded retries और exponential backoff;
- circuit breaker;
- queue limits और backpressure;
- graceful degradation;
- health/readiness probes;
- timeout और cancellation;
- tested backup/rollback;
- incident runbook।

Retries सीमित रखें। अनियंत्रित retry storm समस्या को और बढ़ा सकता है।

## 22. Service Level Objectives

SLO (Service Level Objective) सेवा के अपेक्षित स्तर का मापनीय लक्ष्य है। उदाहरण: निर्धारित समयावधि में p95 latency किसी स्वीकृत सीमा के भीतर रहे या error rate तय सीमा से नीचे रहे।

SLA एक औपचारिक सेवा प्रतिबद्धता हो सकती है; SLO आंतरिक संचालन लक्ष्य है। किसी लक्ष्य को सार्वजनिक वादा बनाने से पहले वास्तविक मापन, क्षमता और अपवाद स्पष्ट होने चाहिए।

## 23. परीक्षण और release checklist

- Functional tests: input से अपेक्षित output path काम करता है?
- Contract tests: API schema और error responses संगत हैं?
- Load tests: अपेक्षित traffic पर latency और throughput स्वीकार्य हैं?
- Security tests: authentication, authorization और rate limits सही हैं?
- Privacy tests: logs और responses में अनावश्यक निजी डेटा तो नहीं?
- Resilience tests: dependency failure पर सेवा कैसे व्यवहार करती है?
- Model tests: representative evaluation पर quality बनी हुई है?
- Rollback test: पिछले सुरक्षित version पर लौटना संभव है?

एक सफल health endpoint केवल process की स्थिति बताता है; यह model quality या business readiness का प्रमाण नहीं।

## 24. Documentation और user communication

हर deployed model के लिए उपयोगी documentation में purpose, intended users, limitations, supported languages, input constraints, known risks, data handling, version, evaluation summary, contact/escalation path और change history शामिल हों।

उपयोगकर्ता को स्पष्ट बताया जाए कि उत्तर AI द्वारा बनाया गया है, कहाँ human review आवश्यक है और किन कार्यों के लिए प्रणाली उपयुक्त नहीं है।

## 25. उपयोग के प्रकार के अनुसार architecture चुनना

- कम traffic वाला internal tool: सरल authenticated service और सीमित capacity।
- बड़े पैमाने का public API: gateway, quotas, monitoring, scalable workers और incident response।
- संवेदनशील enterprise workload: tenant isolation, data governance, access controls और contractual review।
- कम connectivity वाला device: edge runtime, signed updates और local resource limits।
- Batch processing: asynchronous queue, job status और retry-safe processing।

Architecture चुनने से पहले user needs, risk, workload, budget और operational skill का आकलन करें।

## 26. मानक और संदर्भ

अध्ययन के लिए उपयोगी संदर्भ:
- NIST AI Risk Management Framework (AI RMF);
- NIST Cybersecurity Framework (CSF);
- ISO/IEC 42001 — AI management systems;
- ISO/IEC 27001 — information security management;
- ISO/IEC 23894 — AI risk management;
- OWASP Machine Learning Security Top 10;
- OpenTelemetry — observability instrumentation;
- Kubernetes documentation — container orchestration concepts;
- relevant model/framework/provider documentation और license terms।

इनका उल्लेख अनुपालन प्रमाणपत्र या certification का दावा नहीं है। लागू संस्करण और स्थानीय कानूनी आवश्यकताएँ अलग से जाँचें।

## 27. मुख्य शब्दावली

| शब्द | सरल अर्थ |
|---|---|
| Inference | प्रशिक्षित मॉडल से नया उत्तर/prediction प्राप्त करना |
| Serving | मॉडल को application/API से उपलब्ध कराना |
| Endpoint | सेवा तक पहुँचने का निर्धारित address |
| Runtime | मॉडल चलाने वाला software environment |
| Latency | उत्तर आने में लगा समय |
| Throughput | समय में पूरे हुए कार्यों की संख्या |
| Batching | कई requests को एक समूह में चलाना |
| Canary | सीमित traffic पर नया version जाँचना |
| Rollback | समस्या पर पिछले version पर लौटना |
| Observability | metrics, logs और traces से प्रणाली समझना |
| SLO | सेवा के लिए मापनीय आंतरिक लक्ष्य |

## निष्कर्ष

AI model का प्रशिक्षण पूरा होना केवल एक चरण है। उपयोगी सेवा बनाने के लिए सुरक्षित API, उपयुक्त runtime, capacity planning, latency और quality measurement, monitoring, incident handling, versioning और governance भी आवश्यक हैं। सही deployment वही है जो उपयोगकर्ता की जरूरत पूरी करे, सीमाएँ स्पष्ट बताए और असफलता की स्थिति में नियंत्रित ढंग से संभाली जा सके।

**SRI-संबंधी सीमा:** यह भाग सामान्य शैक्षिक ज्ञान है। इससे SRI में सक्रिय inference server, API, model hosting, customer-facing AI service, uptime commitment या प्रमाणित operational capability स्थापित नहीं होती।

## अगले भाग की झलक — भाग 180

**AI Applications, Retrieval-Augmented Generation (RAG), Vector Databases एवं Enterprise Knowledge Systems** — इसमें समझेंगे कि AI को दस्तावेज़ों, खोज प्रणालियों और संस्थागत ज्ञान से कैसे जोड़ा जाता है तथा स्रोत-आधारित उत्तरों की गुणवत्ता और गोपनीयता कैसे जाँची जाती है।
