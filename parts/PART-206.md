# भाग 206 — AI Agent Solution Architecture, Technical Feasibility, System Design एवं Integration Planning

> **प्रकृति:** नया शैक्षिक लेख (NORMALIZED_TRANSCRIPTION नहीं; किसी पुराने मूल संवाद की शब्दशः पुनर्प्राप्ति नहीं)।  
> **उद्देश्य:** आवश्यकता से लेकर परीक्षण योग्य, सुरक्षित और संचालन योग्य AI Agent architecture तक पहुँचने की व्यवस्थित विधि।

![भाग 206 — AI Agent architecture और integration planning](../assets/diagrams/part-206-ai-agent-architecture-integration.svg)


## 1. आर्किटेक्चर का अर्थ

Software/System Architecture किसी प्रणाली की उच्च-स्तरीय संरचना, उसके प्रमुख घटकों, उनके संबंधों, डेटा-प्रवाह, बाहरी निर्भरताओं और महत्वपूर्ण तकनीकी निर्णयों का वर्णन है। सरल भाषा में: कौन-सा हिस्सा क्या करेगा, किससे बात करेगा, कौन-सा डेटा कहाँ जाएगा और विफलता होने पर क्या होगा।

आर्किटेक्चर केवल सुंदर चित्र नहीं है। उपयोगी architecture में कम-से-कम ये बातें स्पष्ट होती हैं:

- प्रणाली का उद्देश्य, उपयोगकर्ता और सीमाएँ;
- मुख्य घटक और प्रत्येक की जिम्मेदारी;
- घटकों के बीच अनुरोध/डेटा का प्रवाह;
- पहचान, अनुमति और सुरक्षा की सीमाएँ;
- बाहरी सेवाएँ, निर्भरताएँ और उनके विफल होने का व्यवहार;
- क्षमता, latency, लागत, संचालन और recovery की अपेक्षाएँ;
- परीक्षण योग्य acceptance criteria और निर्णयों का रिकॉर्ड।

C4 Model में system context, container, component और code स्तर पर क्रमशः अधिक विवरण दिखाया जा सकता है। Dynamic और deployment diagrams जैसे सहायक चित्र भी उपयोगी हैं। हर प्रणाली को चारों स्तरों पर अनावश्यक रूप से जटिल बनाना जरूरी नहीं; diagram का स्तर प्रश्न और पाठक के अनुसार चुनें। [C4 Model](https://c4model.com/) और [C4 introduction](https://c4model.com/introduction)।

## 2. आवश्यकता को तकनीकी डिजाइन में बदलना

Part 205 में discovery और requirements की चर्चा हुई थी। अब उन आवश्यकताओं को तकनीकी निर्णयों में बदलिए।

उदाहरण:
- आवश्यकता: उपयोगकर्ता दस्तावेज़ अपलोड कर प्रश्न पूछ सके।
- डिजाइन परिणाम: authenticated upload endpoint, file-type/size validation, malware scanning जहाँ उपयुक्त हो, private object storage, document-processing queue, extraction service, access-controlled retrieval और उत्तर में source references।
- परीक्षण: स्वीकृत फ़ाइल सफलतापूर्वक संसाधित हो; अस्वीकृत फ़ाइल सुरक्षित रूप से रोकी जाए; दूसरे उपयोगकर्ता का दस्तावेज़ कभी वापस न आए; त्रुटि पर उपयोगकर्ता को स्पष्ट स्थिति मिले।

हर आवश्यकता को एक ID दें, जैसे REQ-01। उससे जुड़े design component, test case और acceptance result को traceability table में जोड़ें। इससे “बन गया” और “सिद्ध हुआ” अलग रहेंगे।

## 3. System Context: सीमा और बाहरी पक्ष

सबसे पहले तय करें कि सिस्टम के अंदर क्या है और बाहर क्या है।

संभावित actors और बाहरी प्रणालियाँ:
- अंतिम उपयोगकर्ता और संगठन का administrator;
- SRI/उत्पाद का operator या human reviewer;
- identity provider और authentication सेवा;
- AI model provider;
- ग्राहक का CRM, ERP या अन्य business API;
- email/SMS या notification provider;
- storage, database और monitoring platform;
- भुगतान/लाइसेंस सेवा, यदि वास्तविक उपयोग-मामले में स्वीकृत और आवश्यक हो।

हर बाहरी संबंध के लिए लिखें: डेटा किस दिशा में जाएगा, कौन-सी पहचान उपयोग होगी, कौन अनुमति देगा, सेवा बंद होने पर क्या होगा और क्या उस vendor का विकल्प उपलब्ध है।

**सीमा का नियम:** किसी बाहरी API का नाम diagram में लिखना integration का प्रमाण नहीं। Integration तभी सिद्ध होगी जब अनुमत वातावरण में सफल request/response, error handling, authorization और repeatable test evidence उपलब्ध हो।

## 4. प्रमुख घटक और उनकी जिम्मेदारियाँ

एक AI Agent सिस्टम में आवश्यकता के अनुसार निम्न घटक हो सकते हैं:

| घटक | जिम्मेदारी |
|---|---|
| UI / Client | उपयोगकर्ता से इनपुट, स्थिति और परिणाम |
| API Gateway / Backend API | request validation, routing, rate limits |
| Identity & Access | authentication, role/tenant permissions |
| Agent Orchestrator | task state, steps, tool selection, limits |
| Model Adapter | model provider से नियंत्रित संपर्क |
| Tool Gateway | अनुमत tools के schema और permission checks |
| Retrieval / RAG | अधिकृत ज्ञान-स्रोत खोजना और संदर्भ लौटाना |
| Database | users, jobs, metadata, state, audit references |
| Object Storage | अपलोड और तैयार फ़ाइलें |
| Queue / Worker | लंबे या asynchronous कार्य |
| Human Review | संवेदनशील/महत्वपूर्ण कार्रवाई की स्वीकृति |
| Observability | logs, metrics, traces, alerts |
| Policy / Safety Layer | input/output checks, data boundaries, action policy |

छोटे उपयोग-मामले में कई जिम्मेदारियाँ एक ही backend में रह सकती हैं। शुरुआत में microservices बनाना अनिवार्य नहीं। अलग service तभी बनाएँ जब स्वतंत्र scaling, अलग security boundary, अलग deployment cadence या ownership का स्पष्ट लाभ हो।

## 5. अनुरोध और डेटा का प्रवाह

एक सामान्य synchronous flow:
1. उपयोगकर्ता request भेजता है।
2. API identity, permission, schema और rate limit जाँचता है।
3. backend task context और आवश्यक सीमित डेटा तैयार करता है।
4. orchestrator model को निर्देश और केवल आवश्यक context देता है।
5. model tool call सुझाए तो policy/tool gateway उसकी अनुमति और arguments जाँचता है।
6. tool का परिणाम वापस आता है; आवश्यक हो तो सीमित चरणों में model फिर चलता है।
7. output को validate और redact किया जाता है।
8. उपयोगकर्ता को उत्तर और आवश्यक source/evidence दिया जाता है।
9. सुरक्षित audit event और operational metrics दर्ज होते हैं।

लंबे कार्यों के लिए asynchronous flow बेहतर हो सकता है: API job स्वीकार कर job ID देता है; queue worker काम करता है; UI polling या सुरक्षित notification से स्थिति दिखाता है। Queue में duplicate delivery संभव मानें। इसलिए महत्वपूर्ण operations idempotent हों—एक ही request दोबारा आने पर अनचाहा दोहरा प्रभाव न पड़े।

## 6. API और integration contract

दो प्रणालियों को जोड़ने से पहले interface contract तय करें:
- endpoint, method और version;
- request/response schema और field constraints;
- authentication तथा authorization;
- success और error codes;
- timeout, retry और rate limit;
- pagination, idempotency key और correlation ID;
- version deprecation और backward compatibility;
- test environment और contract tests।

HTTP API का OpenAPI description मनुष्यों और tools को endpoints, operations और data structures समझने में मदद करता है। वर्तमान आधिकारिक specification [OpenAPI 3.2.1](https://spec.openapis.org/oas/latest.html) है। Schema validation जरूरी है, पर यह अकेले पूर्ण security या business correctness सिद्ध नहीं करता।

Retry हर error पर अंधाधुंध न करें। केवल retry योग्य transient failures पर सीमित exponential backoff और jitter अपनाएँ। Payment, email, order creation या अन्य side-effect operation में idempotency और duplicate protection आवश्यक हैं। Timeout के बाद परिणाम अनिश्चित हो तो पहले operation status जाँचें; उसे बिना जाँच दोबारा न चलाएँ।

## 7. AI Agent के विशेष design controls

साधारण API backend की तुलना में agent में model द्वारा चुने गए अगले कदम और tool calls का जोखिम अतिरिक्त होता है।

- **Least privilege:** हर tool को न्यूनतम आवश्यक permission दें। Read-only और write actions अलग रखें।
- **Allowlist:** model को मनमाना URL, shell command, SQL या filesystem access न दें। उपलब्ध tools और arguments सीमित schema से तय हों।
- **Human approval:** भुगतान, बाहरी संदेश, सार्वजनिक प्रकाशन, डेटा मिटाना, account परिवर्तन या अन्य consequential action से पहले अधिकृत मानव की स्पष्ट स्वीकृति लें।
- **Untrusted content:** वेबपेज, अपलोड और retrieved documents को निर्देश नहीं, अविश्वसनीय data मानें। Prompt injection के कारण tool policy न बदलने दें।
- **Output validation:** model output को सीधे SQL, HTML, shell या privileged API में न चलाएँ। Schema, escaping और business rules जाँचें।
- **Sandbox:** code execution या file conversion हो तो isolated environment, resource/time limits और restricted network रखें।
- **Budget/step limits:** maximum tool calls, tokens, wall-clock time, concurrency और spend limits रखें।
- **Auditability:** किस actor ने किस अनुमति से कौन-सा action किया, उसका सुरक्षित रिकॉर्ड रखें; secrets और अनावश्यक personal data logs में न लिखें।
- **Evaluation:** representative test set, adversarial cases, regression tests और human review से गुणवत्ता जाँचें।

OWASP LLM guidance prompt injection, insecure output handling, sensitive information disclosure, insecure plugin design और excessive agency जैसे जोखिमों को रेखांकित करती है। देखें [OWASP Top 10 for LLM Applications](https://owasp.org/projects/top-10-for-Large-Language-Model-Applications)। यह checklist उपयोगी है, पर अपने आप सुरक्षा प्रमाणपत्र नहीं।

## 8. Data architecture और privacy

डेटा का नक्शा बनाएँ: कौन-सा डेटा collect होगा, कहाँ store होगा, किसे दिखेगा, कितने समय रखा जाएगा, किसके साथ साझा होगा और हटाने का अनुरोध कैसे पूरा होगा।

व्यावहारिक controls:
- data minimization: task के लिए जितना जरूरी उतना ही;
- classification: public, internal, confidential, restricted;
- tenant/user isolation और object-level authorization;
- transport और storage encryption;
- secrets manager या सुरक्षित environment configuration;
- retention/deletion policy और backup lifecycle;
- logs में redaction तथा access audit;
- data residency, vendor processing और applicable legal duties की समीक्षा।

Vector database में embedding होने से मूल दस्तावेज़ स्वतः anonymous या सुरक्षित नहीं हो जाता। Retrieval query पर भी वही tenant, user और document permissions लागू होनी चाहिए जो मूल source पर हैं।

## 9. Deployment, संचालन और recovery

एक सामान्य release path:
1. Development — अलग test data और सीमित credentials।
2. Automated checks — lint, unit, integration, security, dependency और policy tests।
3. Staging — production-समान configuration, पर नियंत्रित data।
4. Approval — release notes, risk और rollback योजना।
5. Production — सीमित rollout, health checks और monitoring।
6. Post-release — errors, latency, cost, user feedback और security alerts की समीक्षा।

संचालन के लिए तय करें:
- SLI/SLO: latency, availability, successful task completion, error rate;
- alert thresholds और जिम्मेदार responder;
- backup frequency और restore test;
- RPO (कितना data loss स्वीकार्य) और RTO (कितने समय में recovery);
- provider outage के लिए fallback/degraded mode;
- model version/prompt/tool changes का version control;
- rollback या feature disable करने का tested तरीका।

Google Cloud Well-Architected Framework operational excellence, security, reliability, performance, cost optimization और sustainability को साथ देखने की सलाह देता है। उसके सिद्धांत अन्य platforms पर भी design prompts की तरह उपयोगी हो सकते हैं; platform-specific implementation अलग होगी। [Framework](https://docs.cloud.google.com/architecture/framework), [Reliability](https://docs.cloud.google.com/architecture/framework/reliability)।

सुरक्षित software development के लिए NIST SSDF को SDLC में जोड़ने योग्य practices के रूप में देखता है; इसे किसी एक tool या अंतिम audit का विकल्प न समझें। [NIST SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)।

## 10. Technical feasibility matrix

निर्माण से पहले हर क्षेत्र को evidence सहित जाँचें। Status के लिए PASS, PARTIAL, FAIL या UNKNOWN का प्रयोग करें।

| क्षेत्र | जाँच का प्रश्न | अपेक्षित प्रमाण |
|---|---|---|
| Functional | क्या आवश्यक काम पूरा हो सकता है? | prototype और acceptance tests |
| Integration | क्या बाहरी API सच में उपलब्ध है? | authorized test request/response |
| Performance | क्या latency/throughput लक्ष्य संभव हैं? | load test और measured results |
| Security | क्या access boundaries लागू हैं? | threat model, security tests |
| Privacy | क्या data handling वैध और सीमित है? | data map, retention और review |
| Reliability | failure पर recovery संभव है? | failure injection, restore test |
| Operations | क्या टीम इसे चला और support कर सकती है? | runbook, alert और owner |
| Cost | क्या अनुमानित usage वहन योग्य है? | workload assumptions और cost model |
| Legal/licensing | क्या data, model और dependencies का उपयोग अनुमत है? | license/contract review |
| Vendor lock-in | provider बदलने पर क्या टूटेगा? | portability test और exit plan |

UNKNOWN को PASS न मानें। अनुमानित cost को actual invoice न कहें। Demo success को production readiness न मानें।

## 11. Buy, Build या Integrate?

- **Buy:** बाजार में उपलब्ध product पर्याप्त हो और नियंत्रण/लागत/डेटा शर्तें स्वीकार्य हों।
- **Build:** आवश्यकता अलग हो, महत्वपूर्ण नियंत्रण चाहिए और उसे बनाने/चलाने की क्षमता उपलब्ध हो।
- **Integrate:** मौजूदा प्रणाली को API/connector से जोड़ना कम जोखिम और कम लागत वाला हो।
- **Hybrid:** सामान्य capability खरीदी जाए, जबकि विशिष्ट workflow और policy स्वयं नियंत्रित हों।

निर्णय केवल license price पर न लें। Total Cost of Ownership में implementation, migration, support, model usage, storage, monitoring, security, training, exit और downtime की लागत जोड़ें।

## 12. Proof of Concept (PoC) और exit criteria

PoC का लक्ष्य “कुछ चलता हुआ दिखाना” नहीं; एक सीमित तकनीकी अनिश्चितता को प्रमाण से हल करना है।

उदाहरण:
- केवल एक सुरक्षित test dataset;
- एक निश्चित workflow और सीमित tools;
- अधिकतम request volume और खर्च सीमा;
- पहले से तय test cases;
- success threshold और failure threshold;
- security/privacy review;
- समय सीमा और stop condition।

Exit criteria का उदाहरण: 30 निर्धारित test cases में कम-से-कम 27 सही परिणाम; कोई cross-tenant data leak नहीं; सभी write actions approval-gated; latency और cost निर्धारित सीमा में। ये केवल उदाहरणात्मक thresholds हैं—वास्तविक threshold उपयोग-मामले और जोखिम से तय होंगे।

यदि PoC threshold पूरा न करे, तो उसे production में न बढ़ाएँ। कारण दर्ज करें: requirement गलत, data अनुपयुक्त, provider सीमा, architecture दोष या लागत अस्वीकार्य।

## 13. Architecture documentation और decision records

हर परियोजना में कम-से-कम निम्न artifacts उपयोगी हैं:
1. System Context Diagram — actor और बाहरी dependencies।
2. Container/Component Diagram — अंदर के प्रमुख हिस्से।
3. Sequence/Dynamic Diagram — request का क्रम।
4. Data Flow Diagram — data movement और trust boundaries।
5. Deployment Diagram — runtime, network और environments।
6. Threat Model — assets, threats, controls और residual risks।
7. API Contract — OpenAPI या उपयुक्त interface specification।
8. ADR (Architecture Decision Record) — निर्णय, विकल्प, कारण और परिणाम।
9. Test/Feasibility Matrix — हर दावे के सामने प्रमाण।
10. Runbook — failure, escalation, backup और recovery steps।

ADR का छोटा प्रारूप: ID, तारीख, स्थिति, संदर्भ/समस्या, विकल्प, निर्णय, कारण, परिणाम/जोखिम और पुनर्विचार की शर्त।

## 14. लागत और क्षमता का अनुमान

एक अनुमानित monthly cost model में model input/output tokens, embedding, retrieval, database, object storage, network egress, queue/compute, observability, backup और human review शामिल करें।

गणना का सरल रूप:

**कुल अनुमानित लागत = स्थिर platform लागत + usage-आधारित लागत + मानव संचालन लागत + सुरक्षा/backup लागत**

फिर प्रति सफल कार्य की लागत निकालें:

**प्रति स्वीकार्य परिणाम लागत = कुल अवधि लागत ÷ उसी अवधि के स्वीकार किए गए सफल परिणाम**

सिर्फ request count या model token count व्यावसायिक सफलता नहीं है। साथ में failure/retry, average और peak concurrency, context size तथा seasonal spikes का अनुमान रखें। Google का [Cost Optimization pillar](https://docs.cloud.google.com/architecture/framework/cost-optimization) workload-based cost management पर मार्गदर्शन देता है।

## 15. काल्पनिक उदाहरण: दस्तावेज़-विश्लेषण AI Agent

मान लें एक संस्था ऐसा Agent चाहती है जो अनुमति-प्राप्त दस्तावेज़ों से प्रश्नों के उत्तर दे।

1. उपयोगकर्ता login करता है और दस्तावेज़ upload करता है।
2. backend ownership/tenant permission और file constraints जाँचता है।
3. file private storage में जाती है; queue processing शुरू करती है।
4. worker text extraction और indexing करता है।
5. प्रश्न आने पर retrieval केवल उसी उपयोगकर्ता/tenant के अनुमत दस्तावेज़ों से होता है।
6. model उत्तर का मसौदा और source references बनाता है।
7. output validator unsupported claim और sensitive data जाँचता है।
8. उपयोगकर्ता उत्तर देखता है; महत्वपूर्ण निर्णय मानव reviewer को भेजा जाता है।
9. monitoring latency, retrieval failures, model errors और लागत दर्ज करती है।

यह केवल architecture example है। इससे किसी वास्तविक SRI उत्पाद में यह workflow मौजूद होने का निष्कर्ष नहीं निकाला जा सकता।

## 16. सामान्य architecture गलतियाँ

- आवश्यकता स्पष्ट होने से पहले technology चुन लेना।
- एक ही diagram में पूरी प्रणाली ठूँस देना।
- model को unrestricted tools देना।
- हर error पर retry करके duplicate action पैदा करना।
- vector search को authorization समझ लेना।
- secrets और personal data logs में लिखना।
- vendor outage, rate limit और quota को अनदेखा करना।
- PoC को production-ready घोषित करना।
- backup बनाकर restore test न करना।
- वास्तविक workload मापे बिना लागत/scale का दावा करना।
- API का नाम जोड़कर integration complete बताना।

## 17. SRI के संदर्भ में प्रमाण की सीमा

इस लेख और इसके चित्र से SRI के किसी वास्तविक Agent की architecture, code completeness, deployed integration, production availability, security certification, privacy compliance, load capacity, cost viability, customer acceptance या sale-readiness सिद्ध नहीं होती।

इनमें से प्रत्येक दावे के लिए संबंधित repository/code, configuration (secrets के बिना), test outputs, authorized integration evidence, deployment records, operational metrics और स्वतंत्र समीक्षा जैसे उपयुक्त प्रमाण चाहिए। जो प्रमाण उपलब्ध नहीं है उसे UNKNOWN या NOT VERIFIED ही लिखें।

## निष्कर्ष

मजबूत AI Agent architecture आवश्यकता से शुरू होता है और प्रमाणित संचालन पर समाप्त होता है। पहले सीमा और data flow स्पष्ट करें; फिर components, API contracts, permissions, failure handling और लागत तय करें; सीमित PoC में परीक्षण करें; और तभी नियंत्रित deployment पर विचार करें। **डायग्राम डिजाइन का संचार है—चलता हुआ, सुरक्षित और स्वीकार्य सिस्टम होने का प्रमाण नहीं।**

## संदर्भ

1. [C4 Model — Visualising Software Architecture](https://c4model.com/)
2. [C4 Model — Introduction](https://c4model.com/introduction)
3. [OpenAPI Specification 3.2.1](https://spec.openapis.org/oas/latest.html)
4. [OWASP Top 10 for Large Language Model Applications](https://owasp.org/projects/top-10-for-Large-Language-Model-Applications)
5. [NIST SP 800-218 — Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
6. [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework)
7. [Google Cloud Reliability Pillar](https://docs.cloud.google.com/architecture/framework/reliability)
8. [Google Cloud Cost Optimization Pillar](https://docs.cloud.google.com/architecture/framework/cost-optimization)
