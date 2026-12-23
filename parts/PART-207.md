# भाग 207 — AI Agent Implementation Engineering, Coding Standards, Integration एवं Maintainable Software Delivery

> **उद्देश्य:** AI Agent की architecture योजना को सुरक्षित, परीक्षणयोग्य और रखरखाव योग्य software implementation में बदलने की व्यावहारिक विधि समझना।

![AI Agent Implementation Engineering का lifecycle](../assets/diagrams/part-207-ai-agent-implementation-engineering.svg)

## 1. Architecture से implementation तक

Architecture बताती है कि प्रणाली के हिस्से क्या हैं और वे कैसे जुड़ेंगे। Implementation उन निर्णयों को code, configuration, interfaces, tests और operational instructions में बदलता है।

एक उपयोगी क्रम है:

1. आवश्यकताओं और acceptance criteria को स्पष्ट करना।
2. छोटे implementation tasks और interfaces तय करना।
3. repository, branch और development environment तैयार करना।
4. सबसे छोटा सुरक्षित vertical slice बनाना।
5. automated तथा manual tests चलाना।
6. code review और security review करना।
7. reproducible build तथा release artifact तैयार करना।
8. सीमित deployment और post-release verification करना।

हर चरण में evidence रखें। केवल code commit होना feature complete होने का प्रमाण नहीं है।

## 2. Repository और project structure

Repository में source code के साथ tests, documentation, configuration examples और build instructions भी होने चाहिए। एक सरल उदाहरण:

```text
agent-project/
  src/
    api/
    orchestration/
    tools/
    policies/
    retrieval/
  tests/
    unit/
    integration/
    evaluation/
    security/
  configs/
  prompts/
  schemas/
  docs/
  scripts/
  .github/workflows/
  README.md
```

यह केवल एक संभावित layout है; भाषा और framework के अनुसार संरचना बदल सकती है। Secrets, private customer data, production exports और credentials को source repository में न रखें।

## 3. Coding standards और maintainability

- स्पष्ट नाम, छोटे functions और सीमित जिम्मेदारी रखें।
- एक module में एक स्पष्ट concern रखें।
- input validation और error handling को स्पष्ट रखें।
- implicit global state तथा hidden side effects से बचें।
- type checking, linting और formatting को automated करें।
- dependencies को pin या lock करें; अनावश्यक packages न जोड़ें।
- public interfaces और breaking changes का दस्तावेज़ रखें।
- logs में secrets, tokens और अनावश्यक personal data न लिखें।

Code review में केवल शैली नहीं, correctness, security, permissions, failure modes और test coverage भी जाँचें। NIST SSDF सुरक्षित software development practices को पूरे development lifecycle में शामिल करने का ढाँचा देता है।

## 4. AI Agent के प्रमुख implementation modules

**Orchestrator:** चरणों का क्रम, state transitions, timeout, retry और stop conditions नियंत्रित करता है।

**Model adapter:** provider/model API को एक सीमित interface में रखता है। इससे model बदलने पर बाकी code में व्यापक बदलाव कम हो सकते हैं।

**Prompt manager:** system/developer instructions और task templates के version, owner तथा evaluation records रखता है। Prompt में credentials या secret values न रखें।

**Tool gateway:** प्रत्येक tool के लिए schema validation, identity, authorization, allowlist, rate limit और audit logging लागू करता है।

**Policy engine:** तय करता है कि कौन-सा action स्वतः हो सकता है, किसके लिए human approval चाहिए और कौन-सा action निषिद्ध है।

**Memory और retrieval:** tenant isolation, access filters, retention, deletion तथा source attribution लागू करते हैं।

**Observability:** request ID, trace, latency, model version, tool outcome और सुरक्षित error categories दर्ज करता है।

इन modules के बीच स्पष्ट contracts रखें। Model का text output अपने आप executable command या authorization नहीं बन जाना चाहिए।

## 5. Interface और schema contracts

हर API/tool interface में यह स्पष्ट होना चाहिए:

- input fields, data types और required/optional स्थिति;
- output structure और error codes;
- authentication तथा authorization;
- timeout, retry और rate limit;
- idempotency व्यवहार;
- version compatibility;
- data classification और retention।

JSON Schema या OpenAPI जैसे औपचारिक contracts validation और integration को आसान बनाते हैं। Invalid, missing या अतिरिक्त fields पर प्रणाली का व्यवहार पहले से परिभाषित करें।

## 6. Tool execution को सुरक्षित बनाना

Agent को tool चुनने की क्षमता देना, उसे असीमित अधिकार देना नहीं है।

1. हर tool को न्यूनतम आवश्यक permission दें।
2. read और write operations अलग रखें।
3. high-impact action से पहले स्पष्ट human approval लें।
4. untrusted input को validate और sanitize करें।
5. external URLs, file paths और query parameters पर सीमाएँ लागू करें।
6. timeout, quota, rate limit और output size limit रखें।
7. प्रत्येक action के लिए actor, purpose, input summary, approval और outcome का audit record रखें।
8. duplicate request से दोहरा payment, message या write न हो—idempotency key या equivalent control उपयोग करें।

Prompt instruction को access-control boundary न मानें। वास्तविक अनुमति application/backend में लागू होनी चाहिए। OWASP LLM guidance prompt injection, insecure output handling, sensitive information disclosure और excessive agency जैसे जोखिमों को रेखांकित करती है।

## 7. State machine और failure handling

जटिल workflow को अस्पष्ट chat history के बजाय स्पष्ट states में दर्शाएँ। उदाहरण:

```text
RECEIVED
  -> VALIDATED
  -> PLANNED
  -> AWAITING_APPROVAL
  -> EXECUTING
  -> VERIFYING
  -> COMPLETED
```

असफलता के लिए FAILED, CANCELLED, EXPIRED और NEEDS_REVIEW जैसी अवस्थाएँ परिभाषित की जा सकती हैं। हर transition के लिए वैध पूर्व-स्थिति, अनुमति, timeout और audit event निर्धारित करें।

Retry केवल transient failures के लिए करें। Validation failure, permission denial या user rejection को बार-बार retry करना समाधान नहीं है। Partial completion की स्थिति में compensating action या manual recovery का तरीका दस्तावेज़ित करें।

## 8. Testing pyramid और AI-specific evaluation

**Unit tests:** छोटे functions, parsers, validators, policy decisions और state transitions।

**Integration tests:** model adapter, database, retrieval, queue और tool gateway के बीच interfaces।

**End-to-end tests:** उपयोगकर्ता के वास्तविक workflow का सीमित, नियंत्रित परीक्षण।

**Security tests:** prompt injection, authorization bypass, cross-tenant access, data leakage, unsafe output और excessive tool use।

**Evaluation tests:** factuality, groundedness, task success, refusal behavior, consistency, latency और cost।

LLM outputs में variability हो सकती है। इसलिए केवल एक exact expected sentence की तुलना पर्याप्त नहीं। Rubric, reference set, statistical threshold और मानव समीक्षा को मिलाकर देखें। प्रत्येक model, prompt, retrieval index और tool-policy बदलाव के बाद regression evaluation दोहराएँ।

## 9. Data, privacy और dependency controls

- test data में वास्तविक personal/customer data के स्थान पर synthetic या properly de-identified data प्राथमिकता दें।
- data source, license, provenance और permitted use दर्ज करें।
- dependency lockfile, vulnerability scan और SBOM रखें।
- model/provider की retention, training और data-location शर्तें जाँचें।
- logs तथा traces में sensitive fields redact करें।
- retention और deletion प्रक्रिया को storage, caches, indexes और backups के संदर्भ में परिभाषित करें।

केवल database record हटना सभी derived copies हटने का प्रमाण नहीं है। Data lifecycle को end-to-end जाँचना आवश्यक है।

## 10. CI pipeline और quality gates

एक सामान्य pipeline:

1. formatting और lint;
2. type/static analysis;
3. unit tests;
4. integration tests;
5. dependency तथा secret scanning;
6. security और AI evaluation suite;
7. build तथा artifact checksums;
8. approval और release record।

किसी critical security test के fail होने पर release रोकें। Test skip या flaky test को छिपाएँ नहीं; कारण, owner और expiry date दर्ज करें। Build artifact को एक बार बनाकर उसी immutable artifact को आगे के environments में promote करना, हर environment में अलग build करने से अधिक traceable होता है।

## 11. Configuration और environment separation

Development, test, staging और production के data, identities, credentials तथा permissions अलग रखें। Configuration को version करें, लेकिन secrets को secret manager या सुरक्षित environment mechanism में रखें।

Production जैसी configuration का परीक्षण staging में करें, पर production customer data को अनावश्यक रूप से staging में copy न करें। Feature flags उपयोगी हैं, लेकिन flag स्वयं authorization या security control का विकल्प नहीं है।

## 12. Documentation और developer handover

कम-से-कम ये दस्तावेज़ रखें:

- setup और local run instructions;
- architecture तथा data-flow diagram;
- API/tool contracts;
- configuration reference (secret values के बिना);
- test commands और expected results;
- threat model तथा permissions matrix;
- deployment, rollback और recovery runbook;
- known limitations और unresolved risks;
- version history तथा ownership/contact responsibility।

ऐसी documentation दें जिसे दूसरा engineer fresh environment में follow कर सके। “मेरे computer पर चलता है” reproducibility का प्रमाण नहीं है।

## 13. Implementation completion checklist

| जाँच | अपेक्षित प्रमाण |
|---|---|
| Requirements | acceptance criteria और traceability |
| Code | reviewed commit और version |
| Interfaces | schema/API contract validation |
| Permissions | least-privilege और negative tests |
| Tests | unit, integration, end-to-end results |
| AI quality | versioned evaluation report |
| Security | dependency, secret और threat checks |
| Data | source, privacy और retention controls |
| Build | reproducible instructions और artifact identity |
| Operations | logs, metrics, alerts और runbook |
| Release | approval, deployment record और rollback plan |

## 14. सामान्य विफलताएँ

- पूरी प्रणाली एक बड़े prompt या एक विशाल function में बनाना।
- model-generated output को बिना validation सीधे execute करना।
- tool permission को prompt के भरोसे छोड़ देना।
- test data और production data मिला देना।
- dependencies को बिना pin किए बदलते रहना।
- केवल happy-path demo चलाकर सफलता घोषित करना।
- failures पर अनंत retry करना।
- logs में credentials या customer data लिखना।
- documentation और recovery instructions को बाद के लिए टालना।
- code commit को customer-ready product या commercial acceptance मान लेना।

## 15. SRI के संदर्भ में प्रमाण की सीमा

यह भाग सामान्य engineering education है। इससे यह सिद्ध नहीं होता कि SRI के किसी repository में ऊपर बताई गई पूरी module architecture, automated test suite, CI quality gates, secure tool gateway, reproducible build, privacy controls या production deployment वास्तव में मौजूद और सफल हैं।

SRI के किसी विशिष्ट product या service के लिए प्रत्येक दावे को संबंधित source code, configuration, test output, dependency record, authorized integration evidence और operational proof से अलग-अलग सत्यापित करना होगा। जहाँ प्रमाण उपलब्ध नहीं है, स्थिति UNKNOWN या NOT VERIFIED ही रहेगी।

## निष्कर्ष

विश्वसनीय AI Agent केवल model और prompt से नहीं बनता। उसके लिए स्पष्ट interfaces, सीमित permissions, नियंत्रित state, सुरक्षित data handling, automated tests, मानव समीक्षा और maintainable code आवश्यक हैं। Implementation का वास्तविक परिणाम वही है जिसे दूसरा व्यक्ति दोहरा सके, जाँच सके और सुरक्षित रूप से चला सके।

## संदर्भ

1. [NIST Secure Software Development Framework (SP 800-218)](https://csrc.nist.gov/pubs/sp/800/218/final)
2. [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
3. [OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
4. [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
5. [JSON Schema](https://json-schema.org/)
6. [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
7. [Google SRE — Testing for Reliability](https://sre.google/sre-book/testing-reliability/)
