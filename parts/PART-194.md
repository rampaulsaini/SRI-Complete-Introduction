# भाग 194 — AI Agent Reliability, Fault Containment, Resilience एवं Continuous Safety Assurance

![AI Agent Reliability and Resilience Architecture](../assets/diagrams/part-194-ai-agent-reliability-fault-containment.svg)

## 1. परिचय

AI Agent केवल मॉडल नहीं होता। उसके काम में model provider, prompt/context, memory, tools, APIs, databases, queues, network, credentials और human approvals शामिल हो सकते हैं। इनमें से किसी एक हिस्से की विफलता पूरे workflow को प्रभावित कर सकती है।

**Reliability** का अर्थ है कि प्रणाली अपेक्षित परिस्थिति में सही और लगातार काम करे। **Resilience** का अर्थ है कि व्यवधान आने पर प्रणाली उसका प्रभाव सीमित करे, आवश्यक कार्य जारी रखे या सुरक्षित रूप से वापस आए। **Fault containment** का अर्थ है कि एक घटक की गलती बाकी घटकों तक न फैले।

यह नया शैक्षिक लेख है। इससे SRI के किसी Agent या product की वास्तविक availability, backup, failover या recovery क्षमता प्रमाणित नहीं होती।

## 2. Agent की Reliability किन हिस्सों पर निर्भर है?

एक Agent workflow में model/API provider, prompt और configuration store, memory तथा databases, tool servers, queues, identity service, network, storage और monitoring शामिल हो सकते हैं। हर dependency के लिए owner, criticality, failure modes, timeout, retry policy, fallback, data sensitivity और recovery method दर्ज करें। जिस dependency का विकल्प नहीं है, उसे single point of failure मानकर risk review करें।

## 3. Failure Domains और Fault Containment

Failure domain वह सीमित क्षेत्र है जहाँ किसी खराबी का प्रभाव रोका जा सके। एक धीमे tool की समस्या सभी tenants या unrelated workflows को प्रभावित नहीं करनी चाहिए।

- **Bulkheads:** अलग tenants या workload classes के लिए अलग resource pools और concurrency limits।
- **Isolation:** अलग process/container, database schema, queue या credentials।
- **Bounded queues:** queue size और waiting time की सीमा; अनंत backlog नहीं।
- **Load shedding:** overload में कम महत्वपूर्ण requests को स्पष्ट रूप से reject या defer करना।
- **Dependency boundaries:** एक सेवा की failure को synchronous chain में फैलने से रोकना।
- **Blast-radius limits:** प्रत्येक Agent को केवल आवश्यक data और tools तक सीमित रखना।

Retry और autoscaling भी समस्या बढ़ा सकते हैं यदि fault isolation न हो। Google SRE cascading failures में overload और synchronized retries से छोटी खराबी के व्यापक outage में बदलने का जोखिम समझाता है। [Google SRE — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)

## 4. Timeouts, Retries और Backoff

हर network या tool call के लिए स्पष्ट timeout होना चाहिए। Timeout न हो तो Agent अनुपलब्ध dependency की प्रतीक्षा में resources रोक सकता है।

सुरक्षित retry के नियम:
1. **Exponential backoff:** हर असफल प्रयास के बाद प्रतीक्षा बढ़ाएँ।
2. **Jitter:** प्रतीक्षा समय में यादृच्छिक अंतर रखें ताकि सभी clients एक साथ retry न करें।
3. **Maximum attempts/deadline:** प्रयासों और कुल समय की सीमा रखें।
4. **Retry budget:** workflow द्वारा कुल retry load सीमित करें।
5. **Single retry owner:** कई layers पर एक ही request retry कराकर प्रयासों का गुणन न करें।
6. **Error classification:** permanent validation/authentication errors को बार-बार retry न करें।

AWS guidance bounded retries, backoff, jitter और idempotency की आवश्यकता बताती है। [AWS — Control and Limit Retry Calls](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp03.html)

Retry से पहले पूछें: क्या operation दोहराने पर सुरक्षित रहेगा? यदि नहीं, तो idempotency key या operation-status reconciliation के बिना retry न करें।

## 5. Circuit Breaker और Bulkhead

**Circuit breaker** किसी लगातार विफल dependency को कुछ समय के लिए calls भेजना रोकता है:
- **Closed:** calls सामान्य रूप से जाती हैं; failures मापे जाते हैं।
- **Open:** failure threshold पार होने पर calls रोक दी जाती हैं।
- **Half-open:** सीमित probe calls से जाँचा जाता है कि dependency वापस आई या नहीं।

Circuit breaker retry का विकल्प नहीं; दोनों अलग समस्याएँ हल करते हैं। गलत threshold या बहुत तेज probe recovery कठिन बना सकता है, इसलिए माप और परीक्षण से tune करें।

Bulkhead अलग-अलग कार्यों को resource isolation देता है। उदाहरण: एक धीमा research tool सभी support tasks के worker slots न घेर ले।

## 6. Graceful Degradation और Safe Fallback

जब पूरा workflow उपलब्ध न हो, तब प्रणाली सीमित लेकिन सुरक्षित कार्यक्षमता दे सकती है।

- Live search अनुपलब्ध हो तो cached जानकारी को स्पष्ट timestamp के साथ दिखाएँ।
- Model provider unavailable हो तो draft सुरक्षित रखकर execution रोकें।
- Memory service न मिले तो पुरानी preferences का अनुमान न गढ़ें।
- Approval service unavailable हो तो high-impact action pending रहे, स्वतः स्वीकृत न हो।
- Tool unavailable हो तो success का झूठा दावा न करें।

Fallback में data freshness, reduced capability और uncertainty साफ दिखनी चाहिए। पुराना data नया बताकर दिखाना graceful degradation नहीं है।

## 7. Durable Workflow State और Checkpoints

लंबे Agent workflow को केवल chat history या process memory पर निर्भर न रखें। Durable state में workflow/run ID, current state, input reference, policy version, completed steps, evidence, pending operation, idempotency key, approval reference, retry count, deadline और last successful checkpoint दर्ज हो सकते हैं।

हर चरण को state machine की तरह परिभाषित करें—जैसे PENDING, RUNNING, WAITING_APPROVAL, SUCCEEDED, FAILED और CANCELLED। वैध transitions स्पष्ट हों। दो workers एक ही task उठाएँ तो concurrency control duplicate effects से बचाए।

## 8. Idempotency और Reconciliation

Distributed systems में network timeout का अर्थ यह नहीं कि remote operation हुआ ही नहीं। संभव है कि API request सफल हुई हो, लेकिन response वापस न पहुँचा हो।

- Unique idempotency key से logical operation पहचानें।
- Operation status endpoint या authoritative record से परिणाम जाँचें।
- Duplicate submission रोकें।
- “Request भेजा” और “काम पूरा हुआ” को अलग states रखें।
- External system से reconciliation करें।

Exactly-once का दावा तभी करें जब संबंधित system और transaction boundary में उसका तकनीकी प्रमाण हो। सामान्यतः सुरक्षित design idempotent processing, deduplication और reconciliation पर आधारित होता है।

## 9. Backup, Restore, RPO और RTO

Backup तभी उपयोगी है जब उसे restore करके जाँचा गया हो। योजना में data inventory, owner, backup frequency, retention, encryption, access separation, immutable/offline copy जहाँ आवश्यक हो, backup alerts, restore procedure और restore test evidence शामिल हों।

**RPO (Recovery Point Objective):** अधिकतम कितना data loss स्वीकार्य है।  
**RTO (Recovery Time Objective):** सेवा को वापस लाने के लिए स्वीकार्य अधिकतम समय।

RPO/RTO लक्ष्य तभी विश्वसनीय हैं जब वास्तविक restore exercise में मापे गए हों। केवल configuration में लक्ष्य लिखना परीक्षण नहीं है। NIST SP 800-160 Vol. 2 Rev. 1 anticipation, withstand, recovery और adaptation को system engineering का हिस्सा मानता है। [NIST SP 800-160 Vol. 2 Rev. 1](https://csrc.nist.gov/pubs/sp/800/160/v2/r1/final)

## 10. Model और Tool Provider Failure

- Provider timeout, quota exhaustion और rate limiting को अलग पहचानें।
- Model fallback से पहले model identity, capabilities और safety differences जाँचें।
- एक model की output को दूसरे model में बिना provenance के trusted instruction न बनाएँ।
- Tool unavailable हो तो action pending रखें; fabricated success न दिखाएँ।
- Tool response partial हो तो completeness marker और source record रखें।
- Provider switch होने पर regression, privacy और data-residency requirements जाँचें।
- Fallback model को अधिक permissions स्वतः न दें।

Provider बदलना केवल availability का प्रश्न नहीं; quality, security, privacy, cost और behavior भी बदल सकते हैं।

## 11. Continuous Safety Assurance

| संकेतक | अर्थ |
|---|---|
| Availability | आवश्यक समय में service उपलब्ध रही या नहीं |
| Success rate | वैध requests में सफल परिणाम का अनुपात |
| Latency percentiles | सामान्य और धीमे requests का समय |
| Error budget | SLO के विरुद्ध स्वीकार्य failure सीमा |
| Retry amplification | एक logical request से बने अतिरिक्त calls |
| Queue age/depth | backlog कितना बढ़ रहा है |
| Dependency health | model, tools और storage की स्थिति |
| Recovery time | failure से recovery तक समय |
| Data-loss window | recovery के दौरान खोया data |
| Unsafe fallback count | degraded mode में policy breach |
| Duplicate side effects | retry/concurrency से दोहराए गए actions |

NIST AI RMF नियमित परीक्षण, risk measurement और operation के दौरान monitoring पर बल देता है। [NIST AI RMF — Measure](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) तथा [NIST RMF — Monitor](https://csrc.nist.gov/Projects/risk-management/about-rmf/monitor-step)

## 12. Chaos Engineering और Failure Drills

Chaos engineering नियंत्रित तरीके से failure inject करके जाँचता है कि प्रणाली अपेक्षित रूप से व्यवहार करती है या नहीं। शुरुआत isolated test environment से करें; बिना अनुमति सीधे production में failure inject न करें।

उदाहरण scenarios:
- model API latency या temporary outage;
- database read-only या connection exhaustion;
- queue backlog और worker crash;
- DNS/network interruption;
- invalid/partial tool response;
- expired credential;
- approval service unavailable;
- duplicate event delivery;
- storage capacity limit;
- configuration regression।

हर exercise में hypothesis, scope, abort condition, expected behavior, actual evidence, impact और remediation दर्ज करें। छोटे blast radius से शुरू करें और stop/rollback control सुनिश्चित करें।

## 13. Incident Response और Recovery Runbook

1. Alert की पुष्टि और severity निर्धारित करें।
2. प्रभावित Agent, tenant, tool और data scope पहचानें।
3. नुकसान बढ़ने से रोकें—traffic रोकें, queue pause करें या credential revoke करें।
4. सुरक्षित checkpoint और logs संरक्षित करें।
5. Dependency restore या known-good version पर वापसी करें।
6. Pending external operations की reconciliation करें।
7. Isolated smoke tests और safety checks चलाएँ।
8. अधिकृत व्यक्ति से recovery approval लें।
9. सीमित traffic में सेवा बहाल करें और निगरानी बढ़ाएँ।
10. Root cause, timeline और सुधारात्मक कार्रवाइयाँ दर्ज करें।

Incident के समय अनुमान को तथ्य की तरह न लिखें। CONFIRMED, SUSPECTED, UNKNOWN और NOT YET VERIFIED जैसी स्थितियाँ स्पष्ट रखें।

## 14. Release Reliability और Change Management

नई model version, prompt, tool schema, dependency या configuration reliability बदल सकती है। Version pinning, change log, automated regression tests, staging/canary rollout, feature flag, kill switch, health metrics पर आधारित rollout decision और rollback plan रखें।

एक साथ सभी components बदलने से failure का कारण पहचानना कठिन हो सकता है। परिवर्तन छोटे, मापने योग्य और वापस लिए जा सकने योग्य रखें। [AWS Well-Architected — Reliability](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html)

## 15. लागू करने की जाँच-सूची

- [ ] Critical dependencies और owners दर्ज हैं।
- [ ] Failure domains और blast radius परिभाषित हैं।
- [ ] प्रत्येक external call पर timeout है।
- [ ] Retry policy में backoff, jitter और maximum attempts हैं।
- [ ] Non-idempotent actions के लिए duplicate protection है।
- [ ] Circuit breaker और bulkhead behavior जाँचा गया है।
- [ ] Queue depth, age और concurrency bounded हैं।
- [ ] Degraded mode में data freshness और limits स्पष्ट हैं।
- [ ] Workflow state durable और recoverable है।
- [ ] Backup restore का अभ्यास किया गया है।
- [ ] RPO/RTO वास्तविक test से मापे गए हैं।
- [ ] Model/provider fallback का security और quality review है।
- [ ] Incident runbook और recovery owner उपलब्ध हैं।
- [ ] Failure drills नियंत्रित environment में हुए हैं।
- [ ] SLI/SLO, alerts और error budget की समीक्षा होती है।
- [ ] Release के बाद regression और recovery tests हुए हैं।

## 16. SRI के संदर्भ में प्रमाण की सीमा

यह लेख reliability और resilience का शैक्षिक framework है। इससे यह सिद्ध नहीं होता कि SRI की वेबसाइट, repository, Agent, Automission, database या किसी product में high availability, tested backup, circuit breaker, failover, durable workflow engine, chaos testing या घोषित RPO/RTO लागू हैं।

ऐसे दावे के लिए वास्तविक configuration, test output, backup-restore evidence, monitoring records, incident logs और production scope का सत्यापन आवश्यक है। प्रमाण न होने पर स्थिति **NOT VERIFIED** रहेगी। केवल documentation या checklist होने से operational reliability प्रमाणित नहीं होती।

## 17. निष्कर्ष

विश्वसनीय Agent वह नहीं जो कभी विफल न हो—ऐसा दावा व्यावहारिक नहीं। विश्वसनीय Agent वह है जिसकी विफलता सीमित हो, जिसका state समझा जा सके, जिसके retry सुरक्षित हों, जिसका data पुनर्प्राप्त किया जा सके और जो अनिश्चितता में गलत सफलता दिखाने के बजाय रुक सके।

Resilience का मूल सूत्र है: **पहचानो → अलग करो → सीमित करो → सुरक्षित अवस्था में रखो → पुनर्प्राप्त करो → प्रमाणित करो → सीखो।**

## आधिकारिक संदर्भ

1. NIST — [SP 800-160 Vol. 2 Rev. 1: Developing Cyber-Resilient Systems](https://csrc.nist.gov/pubs/sp/800/160/v2/r1/final)
2. Google SRE — [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
3. AWS — [Control and Limit Retry Calls](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp03.html)
4. AWS — [Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html)
5. NIST — [AI Risk Management Framework: Measure](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
6. NIST — [Risk Management Framework: Monitor Step](https://csrc.nist.gov/Projects/risk-management/about-rmf/monitor-step)

---
*संस्करण: 1.0 | भाग: 194 | स्थिति: नया शैक्षिक लेख; मूल पुराने transcript की पुनर्प्राप्ति नहीं।*
