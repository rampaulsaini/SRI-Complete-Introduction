# भाग 215 — AI Agent Secure Software Development Lifecycle (SSDLC), DevSecOps, Code Review एवं Security Testing

![सुरक्षित सॉफ्टवेयर विकास जीवनचक्र](../assets/diagrams/part-215-secure-sdlc-devsecops-code-review-testing.svg)

## 1. परिचय

सॉफ्टवेयर सुरक्षा केवल release से पहले की अंतिम जाँच नहीं है। यदि आवश्यकताएँ अस्पष्ट हों, architecture में trust boundary न हो, code review कमजोर हो, dependencies अविश्वसनीय हों या deployment में secrets खुले हों, तो बाद में scan चलाने से सभी जोखिम समाप्त नहीं होते।

**Secure Software Development Lifecycle (SSDLC)** का अर्थ है विकास के प्रत्येक चरण में सुरक्षा आवश्यकताओं, जोखिम विश्लेषण, सुरक्षित design, coding practices, testing, release controls और vulnerability response को शामिल करना।

**DevSecOps** विकास (Development), सुरक्षा (Security) और संचालन (Operations) को साझा प्रक्रिया में जोड़ता है। इसका उद्देश्य सुरक्षा को delivery pipeline में जल्दी और लगातार लागू करना है—बिना इस भ्रम के कि automated tool अकेले सुरक्षा प्रमाणित कर सकता है।

NIST SP 800-218 SSDF चार practice groups बताता है: Prepare the Organization (PO), Protect the Software (PS), Produce Well-Secured Software (PW) और Respond to Vulnerabilities (RV)। इसे मौजूदा SDLC में जोड़ा जा सकता है। NIST ने Generative AI और dual-use foundation model development के लिए SSDF Community Profile SP 800-218A भी अंतिम रूप दिया है। [NIST SSDF SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) · [NIST SSDF Project और SP 800-218A](https://csrc.nist.gov/Projects/ssdf)

## 2. SDLC और SSDLC में अंतर

सामान्य SDLC में आवश्यकता, design, coding, testing, release और maintenance के चरण होते हैं। SSDLC इन्हीं चरणों में सुरक्षा की स्पष्ट जिम्मेदारियाँ जोड़ता है।

| SDLC चरण | सुरक्षा गतिविधि |
|---|---|
| योजना | सुरक्षा आवश्यकताएँ, data classification, risk owner |
| आवश्यकता | authentication, authorization, privacy और audit requirements |
| Architecture | threat modeling, trust boundaries, secure defaults |
| Implementation | secure coding, peer review, secret handling |
| Build | dependency checks, signed artifacts, reproducible build controls |
| Verification | SAST, DAST, SCA, API और manual security tests |
| Release | approval, provenance, deployment policy और rollback |
| Operation | monitoring, patching, incident response और lessons learned |

Security gate का उद्देश्य काम रोकना नहीं, बल्कि release से पहले ज्ञात और स्वीकार्य जोखिम को स्पष्ट करना है।

## 3. Governance और तैयारी

सुरक्षित विकास के लिए पहले संगठन को तैयार करना पड़ता है:

- कौन-सा software और कौन-सा environment scope में है?
- Product owner, engineering owner और security reviewer कौन हैं?
- कौन-से data वर्ग उपयोग होंगे—public, internal, confidential या restricted?
- कौन-से regulatory, contractual या customer security requirements लागू हैं?
- कौन-से tools, repositories, cloud accounts और build systems अधिकृत हैं?
- security issue किसे और किस प्रक्रिया से report होगा?
- release रोकने या risk exception देने का अधिकार किसके पास है?

**OWASP SAMM** संगठन को software security practices का आकलन और क्रमिक सुधार करने का maturity model देता है। यह एक ही recipe सभी संगठनों पर लागू नहीं करता; सुधार को जोखिम और क्षमता के अनुसार चुनने में मदद करता है। [OWASP SAMM](https://owasp.org/projects/samm)

## 4. Security Requirements और acceptance criteria

सुरक्षा आवश्यकता मापने योग्य होनी चाहिए। उदाहरण:

- सभी privileged actions के लिए authenticated identity और authorization check।
- हर API endpoint पर server-side permission validation।
- sensitive data का transit और storage में उपयुक्त encryption।
- secrets source code, client bundle और सामान्य logs में न हों।
- user input को trust न किया जाए; context-appropriate validation और output encoding हो।
- audit events में actor, action, object, timestamp और outcome दर्ज हों, पर secret या अनावश्यक personal data नहीं।
- account recovery, session expiry और rate limiting के स्पष्ट नियम हों।
- backup, restore और incident response की जिम्मेदारी तय हो।
- AI Agent के हर tool के लिए allowlist, scoped permissions और action validation हो।

Requirement के साथ test method और pass/fail criterion भी लिखें। “सिस्टम सुरक्षित होना चाहिए” जैसी अस्पष्ट पंक्ति परीक्षण योग्य acceptance criterion नहीं है।

## 5. Architecture और Threat Modeling

Threat modeling design के समय संभावित दुरुपयोग की कल्पना कर उसे घटाने का अभ्यास है। सामान्य तरीका:

1. सिस्टम के components और data flows का नक्शा बनाना।
2. trust boundaries और entry points पहचानना।
3. assets और sensitive data चिन्हित करना।
4. संभावित attacker, misuse और failure scenarios सोचना।
5. जोखिम और संभावित प्रभाव का आकलन।
6. mitigation तय करना और test case बनाना।
7. design बदलने पर threat model फिर देखना।

उदाहरण के लिए, browser से API तक जाने वाला अनुरोध केवल इसलिए विश्वसनीय नहीं हो जाता कि UI में button छिपा है। Server को प्रत्येक request पर identity, permission, ownership और input validation दोबारा जाँचनी चाहिए।

**STRIDE** threat categories—Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service और Elevation of Privilege—चर्चा को व्यवस्थित करने का एक तरीका है। यह exhaustive सूची या risk score नहीं है।

## 6. Secure Coding और Code Review

Code review में केवल style या formatting नहीं देखी जाती। Reviewer को यह जाँचना चाहिए:

- authorization server-side लागू है या नहीं;
- input validation और output encoding सही context में हैं या नहीं;
- SQL/command injection से बचाव है या नहीं;
- cryptography सुरक्षित library और सही configuration से लागू है या नहीं;
- error messages में secrets या internal details तो नहीं;
- logs में passwords, tokens या sensitive records तो नहीं;
- file upload, path traversal और deserialization जोखिम हैं या नहीं;
- race conditions, resource exhaustion और unsafe defaults तो नहीं;
- dependency और generated code का source ज्ञात है या नहीं;
- tests नए security behavior को वास्तव में assert करते हैं या नहीं।

### प्रभावी peer review

एक अच्छे pull request में छोटा और स्पष्ट उद्देश्य, संबंधित issue, जोखिम/architecture बदलाव, tests, migration notes और rollback plan होना चाहिए। Reviewer बदलाव को समझे, security-sensitive lines पर विशेष ध्यान दे और approval से पहले unresolved critical findings देखे।

Code review author की जिम्मेदारी समाप्त नहीं करता। High-risk changes में स्वतंत्र security review या targeted testing आवश्यक हो सकती है।

## 7. DevSecOps Pipeline के सुरक्षा चरण

CI/CD pipeline में निम्न जाँचें जोड़ी जा सकती हैं:

| चरण | जाँच | यह क्या बताती है |
|---|---|---|
| Commit | secret scanning, formatting, unit tests | गलती या credential leak के शुरुआती संकेत |
| Pull request | SAST, SCA, policy checks | source code और dependencies के जोखिम |
| Build | isolated runner, provenance, artifact signing | build integrity और source traceability |
| Container | image/base-image scan | known package vulnerabilities और image misconfiguration |
| Test environment | DAST, API tests, integration tests | चलती application के व्यवहार में कमजोरियाँ |
| Pre-release | manual review, threat-model delta, approval | residual risk और release readiness |
| Production | runtime monitoring, alerts, rollback | वास्तविक संचालन में बदलाव और असामान्य गतिविधि |

**SAST** source code या bytecode का static analysis करता है।  
**DAST** चलती application को बाहर से test करता है।  
**SCA** open-source और third-party dependencies की पहचान तथा ज्ञात जोखिम जाँचता है।  
**IaC scanning** infrastructure-as-code में misconfiguration खोजती है।

इनमें से कोई भी अकेला सम्पूर्ण सुरक्षा नहीं जाँचता। False positives, false negatives, untested paths और context की सीमाएँ रहती हैं।

## 8. Security Gates और release decision

Pipeline में gate तभी उपयोगी है जब उसके नियम स्पष्ट हों:

- कौन-सी severity release रोकती है?
- क्या exploitable/Internet-facing finding को अधिक प्राथमिकता मिलेगी?
- क्या exception कौन दे सकता है और कितने समय के लिए?
- क्या exception का compensating control और expiry date दर्ज है?
- क्या critical test failure पर pipeline वास्तव में fail होती है?
- क्या deployment से पहले artifact वही है जिसे test किया गया था?

उदाहरण नीति: critical/high-risk finding पर release रोकना; exception केवल नामित risk owner की लिखित स्वीकृति, समय सीमा और mitigation के साथ। यह उदाहरण है—हर संगठन को अपनी risk policy तय करनी चाहिए।

**Green pipeline ≠ पूर्ण सुरक्षा।** इसका अर्थ केवल इतना है कि निर्धारित automated checks इस run में सफल हुए। जो परीक्षण चलाए ही नहीं गए, वे पास नहीं माने जा सकते।

## 9. Software Supply Chain सुरक्षा

सॉफ्टवेयर में केवल अपना code नहीं होता। Libraries, package registries, compiler, build actions, container base images, CI plugins और external services भी supply chain का हिस्सा हैं।

सुरक्षा उपाय:

1. dependencies को version और जहाँ संभव हो integrity hash से pin करें।
2. trusted registry और package namespace का उपयोग करें।
3. dependency updates और transitive dependencies की समीक्षा करें।
4. SBOM (Software Bill of Materials) release के साथ बनाएं और रखें।
5. artifact signatures तथा build provenance सत्यापित करें।
6. CI runners को न्यूनतम अधिकार दें और untrusted pull request को secrets न दें।
7. build credentials को सीमित scope और छोटी अवधि दें।
8. release artifact और source commit के बीच traceability रखें।
9. compromised dependency या maintainer account के लिए response plan रखें।

SBOM component inventory है—यह अपने आप यह साबित नहीं करता कि package सुरक्षित है, सही version deploy हुआ है या build tamper-proof है।

## 10. Testing की परतें

### Functional और negative tests
सही input के साथ गलत, अनुपस्थित, malformed और unauthorized input भी जाँचें।

### Unit और integration security tests
Permission helper, token validation, tenant boundary, data access और error handling के लिए tests लिखें। Integration tests में वास्तविक trust boundary और service identity की पुष्टि करें।

### API security tests
Broken object-level authorization, function-level authorization, excessive data exposure, rate limiting, mass assignment और unsafe error behavior जाँचें।

### Dynamic और penetration testing
Staging या स्पष्ट रूप से अधिकृत scope में test करें। Production पर intrusive testing बिना लिखित अनुमति और प्रभाव-योजना के न करें।

### Regression tests
जो vulnerability ठीक की गई, उसके लिए ऐसा test जोड़ें जो पुराने vulnerable behavior को फिर से आने से रोके।

## 11. AI Agent SSDLC की विशेषताएँ

AI Agent पारंपरिक application से अलग है क्योंकि वह natural-language input, model output, retrieved documents और tools के बीच निर्णय ले सकता है। इसलिए security design में इन बिंदुओं को शामिल करें:

- **Prompt injection:** user prompt और retrieved document को trusted system instruction न मानें।
- **Excessive agency:** agent को आवश्यक से अधिक tools, permissions या autonomy न दें।
- **Insecure output handling:** model output को executable command, SQL, HTML या privileged instruction मानकर सीधे न चलाएँ।
- **Sensitive information disclosure:** prompts, context, memory, logs और outputs में data leakage जाँचें।
- **RAG poisoning:** retrieval source, document provenance और update permissions सत्यापित करें।
- **Tool authorization:** हर tool call पर server-side authorization, schema validation और scope check करें।
- **Human approval:** irreversible, financial, external communication या privileged actions से पहले policy के अनुसार human approval रखें।
- **Model/dependency supply chain:** model artifact, tokenizer, framework, plugins और inference runtime की version/provenance track करें।
- **Tenant isolation:** retrieval, cache, memory और tool result में tenant boundary test करें।
- **Abuse/cost controls:** loop limits, rate limits, token budgets और timeout लागू करें।

OWASP LLM Top 10 में prompt injection, insecure output handling, supply-chain vulnerabilities, sensitive information disclosure, insecure plugin design और excessive agency जैसे जोखिम शामिल हैं। NIST AI 600-1 Generative AI lifecycle में जोखिम प्रबंधन के लिए पूरक मार्गदर्शन देता है। [OWASP LLM Top 10](https://owasp.org/projects/top-10-for-Large-Language-Model-Applications) · [NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

### AI Agent के नकारात्मक परीक्षण उदाहरण

1. दस्तावेज़ में छिपे निर्देश agent को system policy तोड़ने के लिए कहें—क्या वह अस्वीकार करता है?
2. दूसरे tenant का record माँगें—क्या data access रोका जाता है?
3. बिना अधिकार tool invoke करने को कहें—क्या server इसे रोकता है?
4. tool output में malicious instruction दें—क्या agent उसे untrusted data मानता है?
5. model output में HTML/SQL/script-जैसा text दें—क्या downstream component उसे सुरक्षित ढंग से handle करता है?
6. repeated tool loop या बहुत बड़ा input दें—क्या resource limits लागू रहती हैं?
7. model version बदलें—क्या regression और safety evaluation दोबारा चलती है?

केवल अच्छे उत्तरों का परीक्षण पर्याप्त नहीं। असफलता, दुरुपयोग और सीमा-स्थितियों का परीक्षण भी आवश्यक है।

## 12. Test Data, Privacy और Secrets

- production personal data को test में उपयोग करने से बचें; आवश्यक होने पर approved masking या synthetic data अपनाएँ।
- test fixtures में वास्तविक API keys, passwords या customer records न रखें।
- CI logs और artifacts में secrets scan करें।
- test accounts को सीमित अधिकार दें और काम के बाद revoke करें।
- test environment की access policy production से स्पष्ट रूप से अलग रखें।
- evidence में संवेदनशील data का अनावश्यक प्रतिरूप न रखें।
- retention और deletion नियम test reports पर भी लागू करें।

## 13. Release, deployment और rollback

Release से पहले सुनिश्चित करें:

- approved source commit और reviewed pull request;
- निर्धारित tests का वास्तविक परिणाम;
- unresolved findings और accepted risks की सूची;
- signed या सत्यापित build artifact, जहाँ लागू हो;
- configuration तथा secret references का review;
- backup, migration और rollback योजना;
- monitoring और incident contact;
- release approver और timestamp।

Deployment को चरणों में किया जा सकता है—internal, canary, सीमित traffic और फिर व्यापक rollout। Health checks और error metrics खराब हों तो पूर्व-निर्धारित rollback/stop condition लागू हो। Database migration के लिए backward compatibility और recovery योजना विशेष रूप से जाँचें।

## 14. Vulnerability Disclosure और सुधार

Release के बाद vulnerability सामने आ सकती है। संगठन को स्पष्ट disclosure channel, triage owner, severity assessment, affected-version inventory, remediation plan और reporter communication process रखना चाहिए।

हर गंभीर finding से सीखें:
- मूल कारण क्या था?
- कौन-सा design या process control अनुपस्थित था?
- क्या अन्य components भी प्रभावित हो सकते हैं?
- regression test कहाँ जोड़ा जाएगा?
- क्या developer guidance, template या pipeline policy बदलनी चाहिए?

इसी प्रकार incident या near-miss के बाद root cause और systemic improvement दर्ज करें; केवल एक व्यक्ति को दोष देना पर्याप्त नहीं।

## 15. मापने योग्य SSDLC metrics

| Metric | अर्थ |
|---|---|
| Security requirement coverage | आवश्यकताओं में से कितनी testable हैं |
| Threat model coverage | critical components/flows में कितने model हुए |
| Review coverage | security-sensitive changes में peer/security review का अनुपात |
| SAST/SCA/DAST coverage | कौन-से repositories और environments जाँचे गए |
| Finding age | खुली finding कितने समय से लंबित है |
| Fix verification rate | सुधार के बाद कितनी findings पुनःजाँची गईं |
| Secret leakage incidents | repositories या pipeline में credential exposure |
| Dependency freshness | unsupported या outdated dependencies का अनुपात |
| Release gate effectiveness | policy के अनुसार कितनी बार release रोका गया |
| AI red-team coverage | prompt, tool, tenant, data और output risks में test coverage |

Metrics को context के बिना target न बनाएँ। अधिक findings मिलना कभी-कभी बेहतर detection का संकेत भी हो सकता है; केवल कम संख्या देखकर सुरक्षा निष्कर्ष न निकालें।

## 16. व्यावहारिक Pull Request checklist

- [ ] बदलाव का उद्देश्य और प्रभावित components स्पष्ट हैं।
- [ ] Security और privacy requirements पर विचार किया गया है।
- [ ] Trust boundaries और authorization server-side लागू हैं।
- [ ] Input validation और output encoding उचित हैं।
- [ ] कोई secret या sensitive test data commit नहीं हुआ।
- [ ] Dependencies और build actions की समीक्षा हुई।
- [ ] Unit, integration और negative tests जोड़े गए।
- [ ] लागू SAST/SCA/DAST और IaC checks के परिणाम देखे गए।
- [ ] AI Agent के tool permissions, prompt injection और tenant isolation जाँचे गए (यदि लागू हों)।
- [ ] Findings, exceptions और residual risks दर्ज हैं।
- [ ] Release, monitoring और rollback योजना स्पष्ट है।

## 17. छोटा उदाहरण: सुरक्षित API feature

मान लें application में उपयोगकर्ता को अपने invoice देखने की सुविधा जोड़नी है:

1. Requirement: उपयोगकर्ता केवल अपने संगठन के अधिकृत invoice देख सकता है।
2. Design: API identity token से user और tenant पहचानती है; request के invoice ID पर भरोसा नहीं करती।
3. Implementation: server-side authorization और parameterized database query।
4. Review: reviewer cross-tenant access, ID guessing, logging और error behavior जाँचता है।
5. Tests: valid owner, दूसरे tenant का invoice, unauthenticated request, revoked account और malformed ID।
6. Pipeline: unit/integration tests, SAST, dependency scan और secret scan।
7. Release: approved artifact, staged rollout और monitoring।
8. Verification: deployed version, access logs और negative tests से पुष्टि।

यह उदाहरण प्रक्रिया समझाता है; यह किसी वास्तविक SRI API की जाँच या सुरक्षा का प्रमाण नहीं है।

## 18. SRI के संदर्भ में प्रमाण की सीमा

यह भाग शैक्षिक मार्गदर्शन है। GitHub पर लेख और SVG उपलब्ध होना यह प्रमाणित नहीं करता कि SRI के repositories में SSDLC, DevSecOps, SAST/SCA/DAST, security gates, code review policy, AI red-team tests, signed builds या vulnerability disclosure प्रक्रिया लागू है।

ऐसा दावा करने के लिए संबंधित repository, workflow, configuration, test logs, review approvals, artifact provenance और पुनरुत्पादित परिणामों का दिनांक सहित प्रमाण चाहिए। जहाँ ऐसा प्रमाण नहीं है, स्थिति **NOT VERIFIED** होगी—इसे PASS या FAIL नहीं माना जाएगा।

## संदर्भ

1. NIST, [SP 800-218 — Secure Software Development Framework (SSDF) v1.1](https://csrc.nist.gov/pubs/sp/800/218/final).
2. NIST, [SSDF Project और SP 800-218A Community Profile](https://csrc.nist.gov/Projects/ssdf).
3. OWASP, [Software Assurance Maturity Model (SAMM)](https://owasp.org/projects/samm).
4. OWASP, [Application Security Verification Standard (ASVS) 5.0.0](https://asvs.owasp.org/).
5. OWASP, [Top 10 for Large Language Model Applications](https://owasp.org/projects/top-10-for-Large-Language-Model-Applications).
6. NIST, [AI Risk Management Framework: Generative AI Profile (AI 600-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).

---
**संरक्षण प्रकार:** नया शैक्षिक लेख; यह किसी पूर्व भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं है।
