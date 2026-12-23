# भाग 208 — AI Agent Integration Engineering, API Connectivity, External Services एवं Interoperability Standards

> **उद्देश्य:** AI Agent को बाहरी सेवाओं और प्रणालियों से जोड़ने के तकनीकी, सुरक्षा, संचालन और गुणवत्ता-संबंधी सिद्धांत समझना।

![AI Agent Integration Architecture](../assets/diagrams/part-208-ai-agent-integration-interoperability.svg)

## 1. Integration क्या है?

Integration का अर्थ दो या अधिक software systems के बीच नियंत्रित तरीके से data या actions का आदान-प्रदान करना है। उदाहरण के लिए Agent किसी CRM से customer record पढ़ सकता है, अनुमत database query चला सकता है, या किसी document service से file metadata प्राप्त कर सकता है।

Integration केवल endpoint का URL जोड़ना नहीं है। इसमें identity, authorization, data contract, error handling, retries, rate limits, version compatibility, observability और privacy भी शामिल हैं।

## 2. Integration के प्रमुख प्रकार

| प्रकार | उपयोग | सामान्य उदाहरण |
|---|---|---|
| REST/HTTP API | request-response | record पढ़ना या बनाना |
| GraphQL | client-selected data query | कई resources से चुने हुए fields |
| Webhook | event push | payment/order status event |
| Message broker | asynchronous messaging | queue में task भेजना |
| Database connector | structured data access | सीमित read-only query |
| File/object interface | file exchange | approved report export |
| Identity federation | delegated identity | OAuth/OIDC login |
| Agent tool protocol | tool/resource discovery | remote tool server |

सही तरीका workload, provider support, security और operational complexity पर निर्भर करता है। एक ही protocol हर स्थिति में सर्वोत्तम नहीं होता।

## 3. API contract और OpenAPI

HTTP API के लिए OpenAPI specification operations, paths, methods, parameters, request/response schemas और security requirements को machine-readable रूप में बताती है। इसे API का contract माना जा सकता है।

Contract में कम-से-कम शामिल करें:
- endpoint और HTTP method;
- request fields, types, constraints और required fields;
- response schema और error formats;
- authentication और per-operation scopes;
- pagination, filtering और sorting;
- rate limits, timeout और retry safety;
- versioning तथा backward compatibility।

Specification को version control में रखें और automated contract tests से वास्तविक API व्यवहार मिलाएँ। केवल documentation होना contract पालन का प्रमाण नहीं है। <Link ref="turn341367search0" title="OpenAPI Specification 3.2.1"/> HTTP API description का मानकीकृत स्वरूप बताती है।

## 4. Synchronous और asynchronous integration

**Synchronous:** caller request भेजता है और response की प्रतीक्षा करता है। कम latency वाले छोटे कार्यों में उपयोगी है। Timeout, cancellation और request deadline अनिवार्य रूप से सोचें।

**Asynchronous:** caller message/event भेजता है और processing बाद में होती है। लंबे कार्य, bursts और decoupled services के लिए उपयोगी है। इसमें queue, acknowledgment, retry, dead-letter queue और event correlation आवश्यक हो सकते हैं।

AsyncAPI event-driven APIs के message channels और operations का वर्णन करने के लिए specification उपलब्ध कराता है। <Link ref="turn341367search8" title="AsyncAPI Specification"/>

## 5. Authentication और authorization

Authentication बताता है कि caller कौन है। Authorization बताता है कि caller क्या कर सकता है।

- OAuth 2.0 delegated access और limited scopes दे सकता है।
- OpenID Connect identity layer उपलब्ध कराता है।
- API keys को सीमित scope, secure storage और rotation के साथ रखें; उन्हें पूर्ण user identity या resource-level authorization का विकल्प न समझें।
- Service-to-service calls में workload identity, short-lived credentials या mutual TLS पर विचार करें।
- हर operation पर server-side permission check करें।
- User token को अनावश्यक रूप से model context या prompt में न डालें।

OAuth security के लिए IETF का RFC 9700 वर्तमान Best Current Practice मार्गदर्शन देता है। <Link ref="turn341367search24" title="RFC 9700 — OAuth 2.0 Security Best Current Practice"/>। OpenAPI security schemes में scopes और authentication mechanisms को contract में वर्णित किया जा सकता है। <Cite refs={["turn341367search5","turn341367search24"]}/>

## 6. Agent tool gateway

Agent और बाहरी service के बीच एक नियंत्रित gateway रखने से permissions और policy एक जगह लागू हो सकती हैं।

Gateway की जिम्मेदारियाँ:
1. Tool name और schema allowlist से मिलाना।
2. Input type, length, format और business constraints validate करना।
3. Caller identity और tenant context जाँचना।
4. न्यूनतम आवश्यक scope लागू करना।
5. High-impact write action पर human approval लेना।
6. Timeout, rate limit और output size enforce करना।
7. Response को normalize और sensitive data को redact करना।
8. Tool invocation का audit record रखना।

Model का सुझाव authorization नहीं है। अंतिम अनुमति trusted application layer में लागू होनी चाहिए। Tool output को भी untrusted input मानकर validate करें।

## 7. Webhooks और event-driven integration

Webhook में बाहरी system आपके endpoint को event notification भेजता है। सुरक्षित webhook processing में:
- signature या provider-supported verification;
- timestamp और replay protection;
- TLS;
- event ID और deduplication;
- fast acknowledgment तथा background processing;
- retry और dead-letter handling;
- event schema/version checks;
- audit और alerting शामिल हैं।

Webhook sender को बिना verification trusted न मानें। Duplicate event आ सकता है, events क्रम से बाहर आ सकते हैं और delivery देर से हो सकती है।

## 8. Idempotency, retries और error handling

Network failure के बाद client को पता न हो कि server ने action पूरा किया या नहीं। यदि वही payment/order/write request दोबारा चली तो duplicate effect हो सकता है।

Idempotency key या unique operation ID का उपयोग करके repeated request को एक ही logical operation से बाँधें।

Retry नीति में:
- केवल transient errors पर retry;
- exponential backoff और jitter;
- maximum attempts और overall deadline;
- retryable और non-retryable error classification;
- circuit breaker और fallback;
- dead-letter queue तथा manual replay controls रखें।

Permission denied, invalid schema या user rejection को अनंत बार retry न करें। Non-idempotent action को बिना सुरक्षित deduplication के retry न करें।

## 9. Data mapping और interoperability

अलग systems एक ही अर्थ के लिए अलग field names, units, date formats और identifiers उपयोग कर सकते हैं। Integration layer में canonical data model या explicit mapping रखें।

उदाहरण:
- currency amount के साथ currency code;
- timestamps के साथ timezone/UTC convention;
- stable external IDs और internal IDs का अलगाव;
- enum values और unknown future values का व्यवहार;
- null, missing और empty values के अलग अर्थ;
- Unicode, locale और decimal precision।

Field mapping को implicit assumptions पर न छोड़ें। Data lineage और source attribution भी बनाए रखें।

## 10. Versioning और compatibility

API version बदलने पर पुराने clients टूट सकते हैं। बदलाव को additive, backward-compatible और documented रखने का प्रयास करें।

- नए optional fields जोड़ना अक्सर कम disruptive होता है।
- existing field का type/meaning बदलना breaking change हो सकता है।
- removed fields के लिए deprecation window दें।
- consumer-driven contract tests रखें।
- schema migration और dual-read/dual-write जैसे उपाय केवल जरूरत और स्पष्ट migration plan के साथ अपनाएँ।
- supported versions और end-of-life तारीख प्रकाशित करें।

## 11. Rate limits, quotas और cost controls

External services requests पर quota, burst limits और billing लागू कर सकती हैं। प्रत्येक integration के लिए:
- provider quota और local per-tenant limit;
- concurrency cap;
- queue backpressure;
- payload size और pagination limit;
- cache policy और freshness;
- usage budget तथा alert threshold तय करें।

429 या provider quota error पर तेज़ loop में requests भेजना समस्या बढ़ाता है। Retry-After header और provider guidance का पालन करें।

## 12. Privacy और data minimization

केवल वही data भेजें जो task के लिए आवश्यक है। Sensitive data के लिए classification, lawful purpose, consent/notice जहाँ लागू हो, retention, deletion और processor/vendor terms समझें।

- credentials, access tokens और secrets को logs/prompts में न डालें;
- tenant boundary को हर request पर लागू करें;
- external provider को भेजे जाने वाले data fields की सूची रखें;
- data residency और retention terms जाँचें;
- test में synthetic data प्राथमिकता दें;
- tool response में आए prompt-injection instructions को execute न करें।

## 13. Observability और supportability

हर integration call के लिए correlation ID, service/tool name, version, latency, outcome category और retry count दर्ज करें। Logs में secrets या अनावश्यक personal data न रखें।

उपयोगी metrics:
- success/error rate;
- p50/p95 latency;
- timeout और retry rate;
- queue age और dead-letter count;
- rate-limit responses;
- per-tenant usage और cost;
- schema validation failures।

Dashboard के साथ alert thresholds, owner और runbook भी होना चाहिए।

## 14. Integration testing checklist

| परीक्षण | अपेक्षित प्रमाण |
|---|---|
| Contract validation | schema और endpoint match |
| Authentication | valid/expired/invalid credential cases |
| Authorization | denied scopes और cross-tenant negative tests |
| Error handling | timeout, 4xx, 5xx, 429 |
| Retry/idempotency | duplicate request का सुरक्षित परिणाम |
| Webhook | signature, replay और duplicate event tests |
| Compatibility | old/new schema consumer tests |
| Privacy | data minimization और log redaction |
| Load limits | quota, concurrency और backpressure |
| Recovery | provider outage और replay runbook |

## 15. काल्पनिक उदाहरण: Agent और CRM

मान लें Agent को CRM से customer का नाम और account status पढ़ना है।

1. User request देता है।
2. Agent तय करता है कि CRM lookup आवश्यक है।
3. Tool gateway user identity और tenant permission जाँचता है।
4. OAuth token सुरक्षित तरीके से प्राप्त/प्रयोग होता है।
5. CRM API contract के अनुसार सीमित read request भेजी जाती है।
6. Response schema validate और आवश्यक fields तक सीमित किया जाता है।
7. Agent परिणाम का सार देता है; स्रोत और retrieval time बताता है।
8. Audit record में request ID, tool, permission outcome और status दर्ज होते हैं।

यदि Agent को CRM record बदलना हो, तो अलग write permission, field-level validation और आवश्यकता के अनुसार human approval चाहिए। यह उदाहरण किसी वास्तविक SRI CRM integration का प्रमाण नहीं है।

## 16. सामान्य integration गलतियाँ

- API endpoint जोड़कर integration complete घोषित करना।
- Authentication को authorization समझना।
- API key को prompt या repository में रखना।
- Webhook signature जाँचे बिना event स्वीकारना।
- Duplicate requests से repeated write/payment होना।
- Provider quota और rate limits अनदेखे करना।
- हर error को retry करना।
- Schema बदलने पर consumer tests न चलाना।
- Tool response को trusted instruction मान लेना।
- Logs में tokens या personal data छोड़ना।
- External dependency outage के लिए fallback न रखना।

## 17. SRI के संदर्भ में प्रमाण की सीमा

यह लेख integration engineering का शैक्षिक मार्गदर्शन है। इससे SRI में किसी बाहरी CRM, payment gateway, database, API, webhook, OAuth connection, MCP server या अन्य service का वास्तविक integration, authorization, successful data exchange या production operation सिद्ध नहीं होता।

किसी SRI integration को VERIFIED कहने के लिए authorized configuration, provider-side connection evidence, contract tests, successful request/response traces, permission-negative tests, error/retry evidence और operational monitoring जैसे उपयुक्त प्रमाण चाहिए। Secrets या customer data प्रकाशित किए बिना प्रमाण सुरक्षित रखें। प्रमाण न हो तो UNKNOWN या NOT VERIFIED लिखें।

## निष्कर्ष

मजबूत integration केवल systems को जोड़ना नहीं है; यह उनके बीच भरोसे की सीमाएँ, data contracts, permissions, failure recovery और observability स्थापित करना है। AI Agent को बाहरी tools देने से पहले तय करें कि वह क्या देख सकता है, क्या बदल सकता है, किसकी ओर से कार्य कर सकता है और किस स्थिति में उसे रुककर मानव सहायता लेनी चाहिए।

## संदर्भ

1. [OpenAPI Specification 3.2.1](https://spec.openapis.org/oas/latest.html)
2. [AsyncAPI Specification 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0)
3. [IETF RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
4. [Microsoft REST API implementation best practices](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-implementation)
5. [AWS Prescriptive Guidance — Agentic AI frameworks, protocols, and tools](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-frameworks/agentic-ai-frameworks.html)
