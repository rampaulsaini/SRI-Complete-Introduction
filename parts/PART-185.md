# भाग 185 — AI Agent Observability, Tracing, Logging, Monitoring एवं Performance Optimization

![AI Agent Observability, tracing और monitoring का आरेख](../assets/diagrams/part-185-ai-agent-observability-tracing-monitoring.svg)

## 1. परिचय

AI Agent कई घटकों के बीच काम कर सकता है—मॉडल, prompt, memory retrieval, tools, APIs, databases और workflow engine। यदि अंतिम उत्तर गलत हो या कार्य बीच में रुक जाए, तो केवल उत्तर देखकर मूल कारण समझना कठिन हो सकता है। **Observability (प्रेक्षणीयता)** ऐसी व्यवस्था है जिससे सिस्टम के आंतरिक व्यवहार के बारे में उपलब्ध संकेतों के आधार पर प्रश्न पूछे और जाँचे जा सकें।

Observability केवल dashboard या logs का नाम नहीं। इसमें traces, metrics, structured logs, events, evaluation results और incident context को जोड़कर यह समझना शामिल है कि अनुरोध कहाँ गया, कौन-से चरण चले, कितना समय लगा, कहाँ विफलता हुई और उपयोगकर्ता पर क्या प्रभाव पड़ा।

## 2. Monitoring और Observability में अंतर

**Monitoring** पहले से चुने गए संकेतकों और सीमाओं पर नज़र रखती है—जैसे error rate, latency या उपलब्धता। **Observability** उन संकेतों को जोड़कर अप्रत्याशित व्यवहार की जाँच में सहायता करती है।

- Monitoring पूछती है: “क्या error rate तय सीमा से ऊपर है?”
- Observability पूछती है: “यह अनुरोध क्यों विफल हुआ और किस dependency ने समस्या पैदा की?”
- Monitoring alert दे सकती है; Observability जाँच के लिए संदर्भ और संबंध देती है।
- दोनों एक-दूसरे के पूरक हैं; एक दूसरे का विकल्प नहीं।

किसी metric का हरा होना यह प्रमाण नहीं कि उत्तर तथ्यात्मक रूप से सही, सुरक्षित या उपयोगकर्ता के उद्देश्य के अनुरूप है।

## 3. तीन मुख्य संकेत: Logs, Metrics और Traces

| संकेत | क्या बताता है | उदाहरण |
|---|---|---|
| Logs | किसी घटना का विवरण | tool timeout, validation failure |
| Metrics | समय के साथ मापे गए संख्यात्मक संकेत | p95 latency, error rate |
| Traces | एक अनुरोध के जुड़े हुए चरण | model → retrieval → tool → response |

इनके साथ evaluation और audit records भी उपयोगी होते हैं। Logs घटना का विवरण देते हैं, metrics रुझान दिखाते हैं और traces घटकों के बीच यात्रा दिखाते हैं।

## 4. Distributed Tracing और Span

एक trace किसी अनुरोध या workflow की पूरी यात्रा का प्रतिनिधित्व कर सकती है। उसके भीतर छोटे चरण **spans** कहलाते हैं।

उदाहरण:

1. उपयोगकर्ता का अनुरोध प्राप्त हुआ।
2. Agent ने intent और policy जाँची।
3. Memory या knowledge retrieval हुआ।
4. मॉडल ने tool call प्रस्तावित किया।
5. Tool gateway ने अनुमति जाँची।
6. बाहरी API ने परिणाम लौटाया।
7. Agent ने परिणाम का मूल्यांकन करके उत्तर तैयार किया।

हर span में start/end time, operation name, status और सुरक्षित metadata हो सकता है। Parent-child संबंध से पता चलता है कि कौन-सा चरण किसके भीतर हुआ। Trace ID को सेवाओं के बीच आगे भेजना चाहिए, ताकि अलग-अलग systems के रिकॉर्ड जोड़े जा सकें।

## 5. Agentic Workflow में Trace Design

AI workflow में सामान्य HTTP request से अधिक जटिलता हो सकती है। एक agent कई model calls, retries, tool invocations और delegated tasks कर सकता है।

Trace में उपयोगी span प्रकार:

- agent.run — agent execution का समग्र चरण।
- model.generate — मॉडल अनुरोध।
- memory.retrieve — memory/knowledge खोज।
- tool.invoke — किसी tool का invocation।
- policy.evaluate — authorization निर्णय।
- human.approval — मानव समीक्षा या स्वीकृति।
- workflow.wait — प्रतीक्षा या asynchronous handoff।
- response.validate — अंतिम परिणाम की जाँच।

नाम और schema स्थिर रखें। हर span में पूरा prompt, निजी दस्तावेज़ या credential डालना आवश्यक नहीं; अक्सर सीमित metadata पर्याप्त होता है।

## 6. उपयोगी Performance Metrics

**Latency:** अनुरोध पूरा होने में लगा समय। केवल औसत latency देखने के बजाय p50, p90, p95 और p99 जैसे percentile देखें, क्योंकि कुछ अनुरोध बहुत धीमे हो सकते हैं।

**Throughput:** समय की इकाई में पूरे हुए अनुरोध या tasks की संख्या।

**Error rate:** कुल अनुरोधों में विफल अनुरोधों का अनुपात। User error, policy denial, timeout और internal failure अलग-अलग वर्गीकृत करें।

**Availability:** सेवा कितनी बार उपयोग के लिए उपलब्ध रही। Availability का अर्थ सही उत्तर या सफल business outcome नहीं है।

**Resource utilization:** CPU, memory, GPU, network और storage का उपयोग।

**Queue depth / wait time:** लंबित कार्यों और queue में प्रतीक्षा का स्तर।

**Cost per task:** किसी सफल या प्रयास किए गए कार्य पर अनुमानित model, tool और infrastructure लागत। गणना में retry और failed run भी शामिल करें।

## 7. AI-विशिष्ट गुणवत्ता संकेत

पारंपरिक infrastructure metrics AI परिणाम की गुणवत्ता पूरी तरह नहीं बताते। अतिरिक्त संकेत उपयोगी हो सकते हैं:

- Task completion rate — परिभाषित शर्तों के अनुसार पूर्ण हुए कार्य।
- Tool success rate — सफल tool calls का अनुपात।
- Retrieval relevance — लौटे स्रोत प्रश्न से कितने संबंधित थे।
- Groundedness / citation coverage — उत्तर का स्रोतों से समर्थन।
- Policy violation rate — निषिद्ध या अनधिकृत व्यवहार।
- Human escalation rate — कितने कार्य मानव समीक्षा तक पहुँचे।
- Retry frequency — दोबारा प्रयास की आवश्यकता।
- User correction / complaint rate — उपयोगकर्ता द्वारा सुधार या शिकायत।
- Evaluation score — पूर्वनिर्धारित test set पर परिणाम।

हर metric की परिभाषा, denominator, sampling और सीमाएँ लिखें। अलग-अलग उपयोग-मामलों के scores की तुलना तभी करें जब evaluation method तुलनीय हो।

## 8. Structured Logging और Correlation

Structured log में key-value fields होते हैं, जिससे खोज और विश्लेषण आसान होता है। उदाहरण:

    {
      "timestamp": "2026-12-23T00:00:00Z",
      "level": "ERROR",
      "service": "agent-tool-gateway",
      "trace_id": "example-trace-id",
      "span_id": "example-span-id",
      "operation": "tool.invoke",
      "error_type": "UPSTREAM_TIMEOUT",
      "retryable": true
    }

यह केवल उदाहरण है, किसी वास्तविक SRI runtime log का रिकॉर्ड नहीं। Trace ID और request ID को logs, traces और metrics में जोड़ने से जाँच आसान होती है। Log में password, API key, access token, निजी संदेश या अनावश्यक व्यक्तिगत डेटा शामिल न करें।

## 9. Sampling, लागत और डेटा मात्रा

हर अनुरोध का पूरा trace और log रखना महँगा हो सकता है। Sampling नीति तय करती है कि किन अनुरोधों का विस्तृत रिकॉर्ड रखा जाए।

- सामान्य traffic पर नियंत्रित sampling।
- Error, timeout या high-risk event पर अधिक विस्तृत capture।
- Security और compliance के लिए आवश्यक audit events का अलग संरक्षण।
- High-volume metrics में cardinality सीमित करना।
- Retention अवधि और storage cost की समीक्षा।

Sampling से महत्त्वपूर्ण घटना छूट सकती है। इसलिए sampling design, incident capture और audit requirements को अलग-अलग सोचें। Metrics labels में user ID, email या अनियंत्रित unique values जोड़ने से cardinality और privacy जोखिम बढ़ते हैं।

## 10. Alerting और Service Level Objectives

Alert केवल तभी उपयोगी है जब वह कार्रवाई योग्य हो। हर छोटी असामान्यता पर alert भेजने से alert fatigue हो सकती है।

**SLI (Service Level Indicator):** सेवा की गुणवत्ता का माप, जैसे अनुरोध की सफलता या latency।

**SLO (Service Level Objective):** चुनी गई अवधि में SLI के लिए लक्ष्य।

**SLA (Service Level Agreement):** ग्राहक या पक्षों के बीच औपचारिक सेवा-स्तर प्रतिबद्धता; इसे SLO के समान नहीं मानना चाहिए।

Alert में symptom, प्रभावित सेवा, समयावधि, severity, संभावित user impact और runbook का संदर्भ हो। केवल CPU बढ़ने पर alert देने के बजाय user-facing failure या error-budget burn जैसे प्रभाव-आधारित संकेत अधिक उपयोगी हो सकते हैं।

## 11. Performance Bottleneck की पहचान

धीमे agent workflow में bottleneck किसी एक घटक में या कई चरणों के संयोजन में हो सकता है:

- Model response time या queue delay।
- Retrieval में धीमी vector/database query।
- Tool API का network timeout।
- अनावश्यक model calls या लंबा context।
- Retry loop या duplicate execution।
- Rate limit और concurrency सीमा।
- बड़े payload या serialization overhead।

पहले trace से धीमे spans पहचानें। फिर नियंत्रित परीक्षण में एक समय पर एक कारक बदलें। बिना baseline और repeatable test के केवल अनुमान के आधार पर optimization न करें।

## 12. लागत और दक्षता अनुकूलन

- छोटे कार्यों के लिए उपयुक्त छोटा model चुनने का मूल्यांकन करें।
- Prompt और context में अनावश्यक सामग्री घटाएँ।
- Retrieval को सीमित और प्रासंगिक रखें।
- सुरक्षित caching अपनाएँ; user/tenant boundary cache key में शामिल हो।
- समानांतर कार्य तभी चलाएँ जब dependency और अनुमति इसकी इजाज़त दें।
- Retry में exponential backoff और jitter का उपयोग करें।
- Timeout, cancellation और concurrency limits तय करें।
- गुणवत्ता घटाकर लागत बचाने से पहले task-level evaluation करें।

Optimization का लक्ष्य केवल token कम करना नहीं; सही परिणाम, सुरक्षा, latency, reliability और लागत के बीच संतुलन है।

## 13. Failure Analysis और Incident Response

किसी incident की जाँच में व्यवस्थित क्रम अपनाएँ:

1. प्रभावित service, workflow और समयावधि निर्धारित करें।
2. Trace ID, request ID और संबंधित logs सुरक्षित करें।
3. User impact और scope समझें।
4. बदलाव, dependency outage, rate limit और configuration history जाँचें।
5. Root cause और contributing factors अलग करें।
6. आवश्यकतानुसार सुरक्षित mitigation लागू करें।
7. सुधार के बाद repeatable test करें।
8. घटना, प्रभाव, अनिश्चितता और follow-up दर्ज करें।

केवल अंतिम error message देखकर root cause घोषित न करें। Correlation अपने आप causation सिद्ध नहीं करता।

## 14. सुरक्षा और गोपनीयता

Observability data में संवेदनशील जानकारी जमा हो सकती है। इसलिए:

- Logs और traces में secrets redact करें।
- Least-privilege access और role separation लागू करें।
- Sensitive payload capture को default रूप से बंद या सीमित रखें।
- Encryption, retention और deletion policies तय करें।
- Production और development telemetry अलग रखें।
- Audit access और export activity दर्ज करें।
- Multi-tenant trace और log isolation का परीक्षण करें।
- सार्वजनिक dashboards में निजी identifiers न दिखाएँ।

Debugging के नाम पर पूरे prompts, memory records या customer documents को अनिश्चितकाल तक रखना उचित नहीं।

## 15. सामान्य गलतियाँ

- केवल average latency देखना।
- Trace ID को services के बीच आगे न भेजना।
- हर tool call को अलग request समझकर workflow संबंध खो देना।
- Error और policy denial को एक ही श्रेणी में रखना।
- Retry से duplicate side effects पैदा करना।
- High-cardinality labels से metrics backend पर भार डालना।
- Logs में credentials या personal data छोड़ देना।
- Dashboard को correctness या compliance का प्रमाण मान लेना।
- Alert बनाना लेकिन owner और response runbook तय न करना।
- बिना baseline के optimization का दावा करना।

## 16. लागू करने की चरणबद्ध योजना

1. मुख्य user journeys और critical workflows सूचीबद्ध करें।
2. हर workflow के लिए success, failure और latency की परिभाषा बनाएँ।
3. Trace context और structured log schema तय करें।
4. Model, retrieval, tool और approval चरणों पर spans जोड़ें।
5. Infrastructure तथा AI-specific metrics चुनें।
6. Sampling, redaction, access और retention policy लागू करें।
7. SLI/SLO और actionable alerts तय करें।
8. Failure injection और load tests चलाएँ।
9. Incident runbooks और ownership निर्धारित करें।
10. समय-समय पर telemetry की गुणवत्ता, लागत और privacy की समीक्षा करें।

## 17. SRI के संदर्भ में सीमित निष्कर्ष

यह भाग AI Agent observability, tracing, logging, monitoring और performance optimization की शैक्षिक रूपरेखा है। इससे यह सिद्ध नहीं होता कि SRI में कोई production tracing platform, centralized log service, metrics backend, alerting system, SLO program या AI performance dashboard सक्रिय है। ऐसे दावों के लिए वास्तविक configuration, सुरक्षित telemetry samples, dashboards, incident records, repeatable tests और स्वतंत्र सत्यापन आवश्यक हैं।

## निष्कर्ष

विश्वसनीय AI Agent के लिए केवल काम करना पर्याप्त नहीं; उसके काम का निरीक्षण, कारणों की जाँच और प्रभाव का मापन भी संभव होना चाहिए। Logs घटनाएँ बताते हैं, metrics रुझान दिखाते हैं और traces workflow की यात्रा जोड़ते हैं। इन संकेतों को privacy, security और वास्तविक task-quality evaluation के साथ उपयोग करने पर ही observability भरोसेमंद बनती है।

---
**स्रोत-स्वरूप:** नया शैक्षिक लेख; यह किसी पुराने भाग का शब्दशः पुनर्प्राप्त transcript नहीं है।
