# भाग 217 — Product Release Engineering, Versioning, Change Management, CI/CD एवं Deployment Reliability

![उत्पाद रिलीज़ अभियांत्रिकी का संस्करण से सुरक्षित rollout और निगरानी तक का प्रवाह](../assets/diagrams/part-217-product-release-versioning-change-ci-cd-deployment-reliability.svg)

## 1. Product Release Engineering क्या है?

Product Release Engineering वह अनुशासित प्रक्रिया है जिसमें source code, configuration, dependencies, documentation और अन्य आवश्यक artifacts को नियंत्रित करके एक पहचाने जा सकने वाले product version में बदला जाता है; फिर उसे जाँचा, स्वीकृत, वितरित, तैनात और निगरानी के अधीन रखा जाता है।

**Release** केवल “नया code upload” नहीं है। एक भरोसेमंद release में यह पता होना चाहिए:
- कौन-सा बदलाव किया गया और किस कारण से;
- किस source commit और build से release बनी;
- कौन-सी dependencies और configuration इस्तेमाल हुई;
- कौन-से tests और approvals सफल हुए;
- किस environment में कौन-सा version चल रहा है;
- समस्या आने पर rollback या forward-fix कैसे होगा;
- उपयोगकर्ता और संचालन टीम को क्या सूचना दी गई।

Release engineering का लक्ष्य गति के साथ नियंत्रण, दोहराव-योग्यता, traceability और जोखिम कम करना है। Google SRE के अनुसार release प्रक्रिया को स्वचालित करने से manual असंगति और rollback की कठिनाई कम हो सकती है; canary rollout वास्तविक traffic पर सीमित जोखिम के साथ नई release का मूल्यांकन करता है।

## 2. Versioning: हर release की पहचान

Versioning का अर्थ software या product के प्रत्येक जारी संस्करण को स्पष्ट पहचान देना है। यह ग्राहक सहायता, defect reproduction, compatibility और rollback में मदद करता है।

### Semantic Versioning (SemVer)

सामान्य format: `MAJOR.MINOR.PATCH`

| भाग | कब बढ़ाएँ | उदाहरण |
|---|---|---|
| MAJOR | पुराने interface/API के साथ असंगत बदलाव | 2.4.3 → 3.0.0 |
| MINOR | पीछे की compatibility बनाए रखते हुए नई सुविधा | 2.4.3 → 2.5.0 |
| PATCH | compatibility बनाए रखते हुए bug fix | 2.4.3 → 2.4.4 |

SemVer तभी सही अर्थ देता है जब उत्पाद की public API और compatibility promises स्पष्ट हों। हर परियोजना पर बिना सोचे SemVer लागू नहीं करना चाहिए। कुछ उत्पाद date-based versioning (जैसे 2026.12), calendar release या internal build number अपनाते हैं। नीति लिखित और एकसमान होनी चाहिए।

Pre-release identifiers जैसे `2.0.0-rc.1` बताते हैं कि यह अंतिम release नहीं है। Build metadata जैसे `2.0.0+build.52` build की अतिरिक्त पहचान दे सकता है; SemVer में metadata precedence तय नहीं करता।

**महत्वपूर्ण:** Version number अपने आप गुणवत्ता, सुरक्षा, पूर्णता या customer acceptance का प्रमाण नहीं है।

## 3. Release artifact और provenance

Artifact वह निर्मित deliverable है जिसे वितरित या deploy किया जाता है—उदाहरण: package, executable, container image, static site bundle, database migration bundle या signed installer।

हर release के साथ एक evidence record रखें:
1. repository और source commit SHA;
2. version/tag और build identifier;
3. build workflow तथा timestamp;
4. dependency lockfile और महत्वपूर्ण dependency versions;
5. test results और known limitations;
6. artifact checksum (जैसे SHA-256);
7. signature/attestation, जहाँ लागू और उपलब्ध हो;
8. release notes तथा approval record।

एक ही source commit से अलग environment-specific artifacts बनाना जोखिम बढ़ा सकता है। जहाँ संभव हो, artifact को एक बार build करके उसी immutable artifact को staging और production में promote करें; environment configuration अलग, नियंत्रित और सुरक्षित रखें। Artifact का checksum दोबारा जाँचने से यह पता चलता है कि प्राप्त फ़ाइल अपेक्षित फ़ाइल से मेल खाती है या नहीं—यह अपने आप artifact की सुरक्षा सिद्ध नहीं करता।

## 4. Change Management और नियंत्रण

Change Management का उद्देश्य बदलाव को रोकना नहीं, बल्कि उसके कारण, प्रभाव, जोखिम, स्वीकृति और वापसी का तरीका स्पष्ट करना है।

एक सामान्य change record में:
- उद्देश्य और समस्या का वर्णन;
- scope: कौन-सी services, APIs, data या users प्रभावित होंगे;
- जोखिम और dependencies;
- backward compatibility और migration प्रभाव;
- test plan तथा acceptance criteria;
- deployment window और जिम्मेदार व्यक्ति;
- rollback/forward-fix plan;
- approval, execution और post-change review।

हर बदलाव के लिए भारी committee जरूरी नहीं। छोटे, कम जोखिम वाले बदलावों के लिए हल्का review और बड़े, सुरक्षा/डेटा/वित्तीय प्रभाव वाले बदलावों के लिए मजबूत approval और स्वतंत्र समीक्षा उचित हो सकती है।

### Change के प्रकार

- **Standard:** बार-बार होने वाला, पहले से स्वीकृत और documented कम जोखिम वाला बदलाव।
- **Normal:** विशिष्ट review और approval की जरूरत वाला बदलाव।
- **Emergency:** तत्काल incident या गंभीर जोखिम के लिए शीघ्र बदलाव; बाद में अनिवार्य समीक्षा और रिकॉर्डिंग।

Emergency का अर्थ नियंत्रण हटाना नहीं है। न्यूनतम सुरक्षित जाँच, जिम्मेदार स्वीकृति, audit trail और बाद की समीक्षा बनी रहनी चाहिए।

## 5. Release lifecycle: विचार से संचालन तक

1. **Plan:** scope, version, release date/window, dependencies और risk तय करें।
2. **Develop:** code/configuration बदलाव करें; peer review और static checks चलाएँ।
3. **Build:** reproducible build और versioned artifact बनाएँ।
4. **Verify:** unit, integration, system, security, compatibility और acceptance tests चलाएँ।
5. **Stage:** production-समान environment में smoke और migration rehearsal करें।
6. **Approve:** evidence, unresolved defects और rollback readiness की समीक्षा करें।
7. **Deploy:** नियंत्रित तरीके से artifact को target environment में promote करें।
8. **Validate:** health checks, synthetic tests, logs, metrics और वास्तविक user outcomes देखें।
9. **Close:** release notes, incident/defect records और lessons learned दर्ज करें।

हर चरण का परिणाम स्पष्ट हो: PASS, FAIL, BLOCKED या NOT VERIFIED। किसी missing test को सफल मानकर आगे न बढ़ें।

## 6. CI, Continuous Delivery और Continuous Deployment

- **CI (Continuous Integration):** बदलाव नियमित रूप से साझा branch में जोड़ना और automated build/tests से जल्दी समस्याएँ पकड़ना।
- **Continuous Delivery:** हर सफल बदलाव को deploy-ready स्थिति तक पहुँचाना; production release सामान्यतः मानवीय या नीति-आधारित स्वीकृति से होती है।
- **Continuous Deployment:** निर्धारित quality gates सफल होने पर बदलाव स्वतः production में deploy हो जाता है।

इन शब्दों को एक-दूसरे का पर्याय न समझें। किसी संगठन के लिए continuous deployment अनिवार्य नहीं; नियंत्रित manual approval भी एक स्वस्थ delivery प्रणाली हो सकती है।

### एक सामान्य pipeline

```text
Commit / Pull Request
        ↓
Lint + Static Checks + Unit Tests
        ↓
Build + Dependency / Security Checks
        ↓
Integration + API + Contract Tests
        ↓
Package + Checksum + Provenance
        ↓
Staging Deploy + Smoke / Acceptance Tests
        ↓
Approval / Release Gate
        ↓
Production Rollout
        ↓
Health, SLI, Logs, Alerts, User Validation
        ↓
Complete / Halt / Rollback / Forward-fix
```

CI/CD pipeline में secrets को logs या source code में न लिखें। Least privilege, protected environments, restricted deployment branches, review approvals और अलग deployment credentials का उपयोग करें। GitHub Actions environments approvals और environment-specific secrets के लिए उपयोगी हो सकते हैं; concurrency से एक ही deployment target पर एक साथ कई deploy jobs चलने से रोका जा सकता है।

## 7. Deployment strategies

| तरीका | व्यवहार | मुख्य जोखिम/उपयोग |
|---|---|---|
| Recreate | पुराना बंद, फिर नया शुरू | downtime हो सकता है; सरल सेवाओं में उपयोग |
| Rolling | instances धीरे-धीरे बदले जाते हैं | mixed versions के बीच compatibility चाहिए |
| Blue-Green | दो environments; traffic switch | तेज switch, पर दोहरा संसाधन और data compatibility चाहिए |
| Canary | सीमित traffic को नई release | कम users पर शुरुआती defect पकड़ने में मदद |
| Feature Flag | deploy के बाद feature अलग से enable | flag lifecycle और authorization नियंत्रण जरूरी |

Canary में केवल “कुछ traffic भेज दिया” पर्याप्त नहीं। पहले से मापदंड तय करें—error rate, latency, crash rate, business-critical success, resource saturation और security signals। तय अवधि और sample size के बाद ही आगे rollout करें। खराब संकेत पर rollout रोकें और निर्धारित recovery path अपनाएँ।

## 8. Database और data migration

Code rollback सरल हो सकता है; data rollback अक्सर नहीं। इसलिए database change के लिए विशेष योजना चाहिए।

- जहाँ संभव हो **expand-and-contract** तरीका अपनाएँ: पहले नया schema जोड़ें, फिर compatible code deploy करें, data migrate करें, पुराने consumers हटाएँ और अंत में अप्रयुक्त schema हटाएँ।
- Migration को staging में वास्तविक-जैसे आकार के data पर rehearse करें।
- Backup उपलब्ध होना पर्याप्त नहीं—restore और recovery test का प्रमाण चाहिए।
- लंबे migrations, locks, downtime, partial completion और duplicate execution के जोखिम समझें।
- Destructive migration से पहले owner approval, backup validation और recovery plan आवश्यक हैं।
- Application का पुराना और नया version कुछ समय साथ चल सकता है; schema/API compatibility उसी अवधि में बनी रहनी चाहिए।

## 9. Rollback, roll-forward और recovery

**Rollback** का अर्थ पिछली ज्ञात-सही release पर लौटना है। **Roll-forward** का अर्थ नई corrective release बनाकर समस्या ठीक करना है। दोनों के लिए पहले से निर्णय नियम तय होने चाहिए।

Rollback से पहले जाँचें:
- क्या पिछला artifact उपलब्ध और पहचाना हुआ है?
- क्या database schema पुराने version के साथ compatible है?
- क्या migration ने irreversible data change किया?
- क्या feature flag से प्रभाव सीमित किया जा सकता है?
- क्या rollback के बाद health और user flows फिर जाँचे जाएँगे?

कभी-कभी database migration या external side effects के कारण rollback सुरक्षित नहीं होता। ऐसी स्थिति में forward-fix, traffic isolation या compensating action बेहतर हो सकता है। “Rollback button मौजूद है” को recovery readiness न मानें; वास्तविक rehearsal और evidence जरूरी है।

## 10. Release observability और DORA मापन

Release के बाद केवल workflow green होना पर्याप्त नहीं। Production पर service और उपयोगकर्ता के संकेत देखें।

DORA के वर्तमान पाँच software delivery metrics:
1. **Change lead time:** commit से production deployment तक का समय।
2. **Deployment frequency:** कितनी बार deployment होता है।
3. **Failed deployment recovery time:** deployment से हुई खराबी के बाद सेवा पुनः ठीक करने का समय।
4. **Change fail rate:** कितने deployments को तत्काल intervention, hotfix या rollback की जरूरत पड़ी।
5. **Deployment rework rate:** production समस्या के कारण हुए अनियोजित corrective deployments का अनुपात।

इन metrics को टीमों की ranking या केवल तेज़ deployment के दबाव के लिए उपयोग न करें। इन्हें समय के साथ सुधार और delivery throughput तथा instability के संतुलन को समझने के लिए देखें।

साथ में release health के लिए:
- version-wise error rate और latency;
- failed login/checkout/API requests;
- crash/restart और resource usage;
- support tickets और customer-reported defects;
- data integrity तथा migration status;
- security alerts और dependency advisories;
- rollback frequency और recovery duration।

## 11. Release governance, security और supply chain

- Source branch protection, peer review और signed/tagged release जहाँ संभव हो।
- Build dependencies pin/lock करें; untrusted build scripts और third-party actions को सीमित करें।
- SBOM (Software Bill of Materials) से घटकों की सूची और dependency exposure समझें।
- Artifact checksum/signature और provenance का सत्यापन करें।
- Build और deployment secrets को अलग रखें; least privilege और rotation अपनाएँ।
- Release notes में breaking changes, known issues, migration steps और support window लिखें।
- Vulnerability disclosure और emergency patch path पहले से तय रखें।
- Audit records में who/what/when/where और approval evidence रखें।

SBOM या digital signature अकेले यह साबित नहीं करते कि software सुरक्षित है। वे supply-chain transparency और integrity verification के घटक हैं।

## 12. AI Agent और data-driven products की release

AI-enabled product में release केवल application code बदलने से नहीं होती। निम्न वस्तुओं का version और evaluation record भी जरूरी हो सकता है:
- model/provider और model configuration;
- system prompts, tool schemas और permission policies;
- retrieval index, embeddings और source corpus snapshot;
- evaluation dataset तथा test harness;
- guardrails, refusal policy और human escalation rules;
- external APIs और connector versions।

हर release में factuality/groundedness, prompt-injection resistance, tool authorization, data leakage, refusal behavior, latency, cost और regression evaluation दोहराएँ। Model provider द्वारा model बदलने पर भी व्यवहार बदल सकता है; इसलिए model identifier, evaluation date और test inputs दर्ज करें। Evaluation score को पूर्ण सत्यता या सुरक्षा प्रमाण न समझें।

## 13. व्यावहारिक release checklist

- [ ] बदलाव का उद्देश्य, scope और owner दर्ज है।
- [ ] Version और release notes सही हैं।
- [ ] Source commit, artifact और checksum जुड़े हुए हैं।
- [ ] Dependencies और build provenance उपलब्ध हैं।
- [ ] आवश्यक tests के परिणाम दर्ज हैं।
- [ ] Known defects और residual risks स्पष्ट हैं।
- [ ] Staging smoke/acceptance tests सफल हैं।
- [ ] Data migration rehearsal और recovery plan उपलब्ध है।
- [ ] Approval और deployment permissions सही हैं।
- [ ] Rollout, halt और rollback/forward-fix प्रक्रिया लिखित है।
- [ ] Monitoring, alerts और success thresholds तैयार हैं।
- [ ] Post-release verification और customer communication की जिम्मेदारी तय है।

## 14. छोटा उदाहरण

मान लें किसी inventory application का version 1.4.2 है और नया export feature जोड़ना है:
- यदि API backward compatible है, तो SemVer के अनुसार 1.5.0 उपयुक्त हो सकता है।
- Pull Request पर lint, unit, API और security checks चलें।
- Build artifact को commit SHA और checksum से पहचाना जाए।
- Staging में export, permission और large-file behavior जाँचा जाए।
- Approval के बाद सीमित users/traffic पर feature flag enable करें।
- Error rate, export success और latency तय सीमा में हों तभी विस्तार करें।
- समस्या पर flag बंद करें या compatible prior release पर लौटें; data side effects अलग से जाँचें।
- अंतिम परिणाम, version, समय, परीक्षण और incident/rollback रिकॉर्ड करें।

यह केवल समझाने का उदाहरण है; किसी वास्तविक SRI release का विवरण नहीं।

## 15. SRI के संदर्भ में प्रमाण की सीमा

इस लेख और उसके SVG चित्र का GitHub पर होना यह सिद्ध नहीं करता कि SRI ने version policy, protected release branches, CI/CD approvals, artifact signing, SBOM, canary deployment, rollback rehearsal, production monitoring या change management लागू किया है।

किसी वास्तविक SRI product release को verified कहने से पहले कम-से-कम source commit, versioned artifact, repeatable test results, release approval, deployment record, post-release checks और आवश्यक recovery evidence चाहिए। प्रमाण उपलब्ध न हो तो स्थिति **NOT VERIFIED** या **NOT YET MEASURABLE** लिखें।

---
**संरक्षण प्रकार:** नया शैक्षिक लेख; यह किसी पूर्व भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं है।

## संदर्भ
1. [Semantic Versioning 2.0.0](https://semver.org/).
2. [DORA software delivery metrics](https://dora.dev/guides/dora-metrics/).
3. [GitHub Actions deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) और [workflow concurrency](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax).
4. Google SRE, [Canarying Releases](https://sre.google/workbook/canarying-releases/).
5. NIST, [SP 800-128 — Guide for Security-Focused Configuration Management of Information Systems](https://csrc.nist.gov/pubs/sp/800/128/upd1/final).
