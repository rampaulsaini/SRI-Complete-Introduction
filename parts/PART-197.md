# भाग 197 — AI Agent Change Management, Version Control, Release Engineering एवं Safe Deployment Governance

> **उद्देश्य:** AI Agent के महत्वपूर्ण बदलाव को पहचानना, जाँचना, अनुमोदित करना, संस्करणबद्ध करना, सुरक्षित रूप से जारी करना और आवश्यकता पड़ने पर वापस लेना।

![AI Agent Change Management और Safe Release Lifecycle](../assets/diagrams/part-197-ai-agent-change-management-safe-release.svg)

## 1. Change Management क्यों आवश्यक है?

AI Agent केवल application code से नहीं बनता। उसके व्यवहार को कई चीजें बदल सकती हैं: application और tool integration का code; system prompt, developer instructions और policy; model/provider या model version; model parameters; tools की सूची, permissions और API schemas; memory, retrieval index और knowledge sources; workflow definitions; dependencies, runtime और infrastructure configuration; data schemas तथा feature flags।

इनमें से किसी एक में बदलाव से Agent का उत्तर, अधिकार, लागत, गति, सुरक्षा या उपयोगकर्ता को मिलने वाला परिणाम बदल सकता है। इसलिए छोटा prompt edit भी प्रभाव के अनुसार महत्वपूर्ण change हो सकता है।

NIST SP 800-128 configuration management को system configuration की सुरक्षा-केंद्रित निगरानी और नियंत्रण के रूप में समझाता है। NIST SP 800-53 Rev. 5 का Configuration Change Control प्रस्ताव, औचित्य, परीक्षण, समीक्षा, अनुमोदन, कार्यान्वयन और रिकॉर्ड रखने पर बल देता है। [NIST SP 800-128](https://csrc.nist.gov/pubs/sp/800/128/upd1/final) [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)

## 2. Change के प्रकार

| बदलाव | उदाहरण | सामान्य जाँच |
|---|---|---|
| Code | Tool adapter या API handler | Unit, integration, security tests |
| Prompt/policy | निर्देश या safety policy | Golden tests, adversarial evaluation |
| Model | Provider या model version | Quality, safety, latency, cost comparison |
| Tool/permission | नया write tool | Authorization और abuse tests |
| Data | Schema, index या knowledge corpus | Migration, integrity, privacy checks |
| Infrastructure | Runtime, network, secrets config | Configuration review, rollback readiness |
| Dependency | Library/package upgrade | Vulnerability और compatibility |
| Emergency | सक्रिय vulnerability fix | सीमित scope, expedited approval, बाद की समीक्षा |

जोखिम बदलाव के नाम से तय नहीं होता। छोटा permission change किसी बड़े UI बदलाव से अधिक गंभीर हो सकता है।

## 3. Change Request (CR)

हर महत्वपूर्ण बदलाव के लिए लिखित Change Request तैयार करें:

1. **ID:** अद्वितीय change identifier।
2. **उद्देश्य:** कौन-सी समस्या या आवश्यकता हल होगी?
3. **Scope:** कौन-सी सेवाएँ, repositories, models, tools या data प्रभावित होंगे?
4. **Owner:** बदलाव का उत्तरदायी व्यक्ति।
5. **Risk:** सुरक्षा, गोपनीयता, उपलब्धता, गुणवत्ता, लागत और ग्राहक प्रभाव।
6. **Dependencies:** किन प्रणालियों पर निर्भरता है?
7. **Test plan:** कौन-से परीक्षण और PASS की परिभाषा?
8. **Approval:** किस अधिकृत व्यक्ति ने किस scope को मंजूर किया?
9. **Release plan:** कब, किस चरण में और किस वातावरण में बदलाव होगा?
10. **Rollback plan:** विफलता पर ज्ञात सुरक्षित स्थिति कैसे बहाल होगी?
11. **Evidence:** commit, build, test report, artifact digest और approval record।

CR का स्वीकृत होना deployment की स्वतः अनुमति नहीं है। परीक्षण, वातावरण और release gate अलग से पूरे होने चाहिए।

## 4. Configuration Baseline और Version Control

**Baseline** किसी निश्चित समय पर सिस्टम की स्वीकृत और पहचानी गई configuration है। इसी से तुलना करके पता चलता है कि वास्तव में क्या बदला।

AI Agent baseline में कम-से-कम ये पहचानें शामिल हो सकती हैं:
- source commit या release tag;
- prompt/policy file का version और checksum;
- model provider, model identifier और उपलब्ध immutable model revision;
- inference parameters;
- tool schema और permission set;
- dependency lockfile और runtime version;
- data/index snapshot identifier;
- workflow definition और feature flags;
- deployment manifest तथा environment configuration reference।

Secrets को source control में नहीं रखना चाहिए। Secret-manager reference, access policy और rotation status का सुरक्षित record रखें; वास्तविक secret value logs या release manifest में न लिखें।

Git commit history उपयोगी है, लेकिन केवल commit hash पूरी reproducibility की गारंटी नहीं देता। बाहरी model बदल सकता है, hosted provider का व्यवहार बदल सकता है, data snapshot अनुपलब्ध हो सकता है या dependencies बदल सकती हैं। इन निर्भरताओं को भी रिकॉर्ड करें।

## 5. Versioning: एक Agent, कई घटक

“Agent v2” कहना पर्याप्त नहीं हो सकता। अलग-अलग घटकों के स्वतंत्र version हो सकते हैं।

उदाहरणात्मक release manifest:

| घटक | उदाहरण पहचान |
|---|---|
| Agent application | agent-app 2.4.1 |
| Prompt package | prompt-set 1.8.0 |
| Tool contract | tools-api 3.2.0 |
| Policy bundle | policy 1.5.2 |
| Knowledge snapshot | kb-2026-12-20-a |
| Model | Provider/model identifier + revision |
| Container | Immutable image digest |
| Source | Git commit SHA |

यह केवल उदाहरण है, किसी वास्तविक SRI release का विवरण नहीं।

Semantic Versioning (MAJOR.MINOR.PATCH) उपयोगी हो सकता है, लेकिन AI model और prompt व्यवहार के लिए अलग evaluation और compatibility record भी आवश्यक है। Version number बढ़ने से सुरक्षा या गुणवत्ता अपने-आप सिद्ध नहीं होती।

## 6. Impact और Risk Review

बदलाव से पहले पूछें:
- क्या Agent को पहले से अधिक अधिकार मिलेंगे?
- क्या नया data source या external tool जुड़ेगा?
- क्या निजी डेटा का प्रवाह बदलेगा?
- क्या निर्णय का प्रभाव उपयोगकर्ता पर अधिक होगा?
- क्या irreversible action संभव होगा?
- क्या लागत, rate limit या latency बदलेगी?
- क्या पुराने workflows या ग्राहक डेटा के साथ compatibility बनी रहेगी?
- rollback के बाद data schema या side effects कैसे ठीक होंगे?

जोखिम का आकलन likelihood और impact से करें, पर केवल score पर निर्भर न रहें। गंभीर सुरक्षा या irreversible परिवर्तन के लिए स्पष्ट approval gate रखें।

## 7. Automated Tests और Evaluation Gates

### Code और integration
- Unit tests;
- API contract और tool integration tests;
- database migration tests;
- backward compatibility tests।

### AI व्यवहार
- Golden evaluation set;
- expected output और structured response validation;
- hallucination/factuality evaluation;
- prompt injection और adversarial tests;
- refusal तथा policy-boundary tests;
- multilingual और edge-case tests;
- पुराने संस्करण से regression comparison।

### Security और permissions
- unauthorized tool call रोकना;
- privilege escalation जाँचना;
- secret exposure और log leakage जाँचना;
- tenant isolation और access control;
- dependency vulnerability scanning।

### Operational readiness
- latency, error rate और token/cost budgets;
- timeout और retry behavior;
- rate limits और circuit breaker;
- observability और alert checks;
- rollback तथा recovery rehearsal।

Test suite PASS होने का अर्थ केवल उसी suite की परिभाषित शर्तें पूरी होना है। यह हर परिस्थिति में सही व्यवहार का प्रमाण नहीं है।

## 8. Build Provenance और Supply Chain

Build provenance वह सत्यापन योग्य जानकारी है जो बताती है कि कोई artifact कहाँ, कब, किस source और किस build प्रक्रिया से बना।

अच्छे release record में source repository और commit, build workflow/identity, dependency versions, artifact digest, build time, attestation/signature verification और approver शामिल हो सकते हैं।

SLSA Build Provenance specification artifact के निर्माण के स्रोत और प्रक्रिया का विवरण देने के लिए मानक संरचना परिभाषित करती है। Provenance होने का अर्थ अपने-आप artifact सुरक्षित होना नहीं; authenticity, completeness और accuracy भी जाँची जानी चाहिए। [SLSA Build Provenance](https://slsa.dev/spec/v1.2/build-provenance) [SLSA Build Requirements](https://slsa.dev/spec/v1.2/build-requirements)

## 9. Git Branch Protection और Review

मुख्य branch को सुरक्षित रखने के लिए उपयुक्त नियंत्रण:
- Pull Request के माध्यम से बदलाव;
- जोखिम के अनुसार स्वतंत्र review;
- आवश्यक CI status checks;
- force push और branch deletion पर रोक;
- संवेदनशील फाइलों के लिए CODEOWNERS review;
- secrets scanning और dependency checks;
- signed commits/tags जहाँ आवश्यक और समर्थित हों।

GitHub protected branches required status checks और अन्य merge requirements लागू कर सकती हैं। पर branch protection तभी उपयोगी है जब सही checks चुने गए हों और वास्तव में enforce हो रहे हों। [GitHub — Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) [GitHub — Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)

## 10. Release Strategies

- **Big-bang:** सभी instances एक साथ बदलना; rollback प्रभाव बड़ा हो सकता है।
- **Rolling release:** समूहों में क्रमशः नए संस्करण पर जाना।
- **Canary:** पहले सीमित traffic या instances पर नया संस्करण चलाना; metrics ठीक हों तभी विस्तार।
- **Blue-green:** दो environments में नया environment जाँचकर traffic switch करना।
- **Shadow evaluation:** नया Agent समान input पर परिणाम तैयार करे, लेकिन वास्तविक user action न करे; परिणाम तुलना के लिए हों।
- **Feature flag:** किसी सुविधा को सीमित समूह के लिए चालू/बंद करना; flag भी version-controlled और access-controlled हो।

Google SRE की Canarying guidance सीमित और समयबद्ध rollout के दौरान प्रभाव मापकर धीरे-धीरे विस्तार करने की सलाह देती है। [Google SRE — Canary Releases](https://sre.google/workbook/canarying-releases/) [Google SRE — Release Engineering](https://sre.google/sre-book/release-engineering/)

## 11. AI Agent के विशेष Release Gates

1. **Model gate:** नए model की गुणवत्ता, safety और लागत की तुलना।
2. **Prompt gate:** instruction hierarchy और prompt injection resistance।
3. **Tool gate:** प्रत्येक tool के लिए न्यूनतम आवश्यक permission।
4. **Memory gate:** schema migration, retention और contamination checks।
5. **Retrieval gate:** index freshness, source quality और access filtering।
6. **Human approval gate:** payment, publication, deletion और external communication जैसे कार्य।
7. **Autonomy gate:** कौन-से कार्य स्वतः होंगे और किन पर मानव निर्णय जरूरी है।
8. **Data migration gate:** rollback के समय data consistency।
9. **Provider gate:** model/API provider की version और policy changes।
10. **Cost gate:** अचानक खर्च बढ़ने पर pause/limit।

Model या prompt बदलने के बाद पुराने evaluation results को नए संस्करण पर लागू मान लेना उचित नहीं है।

## 12. Rollback, Roll-forward और Data Safety

Rollback पुराने सुरक्षित संस्करण पर लौटना है। Roll-forward दोष ठीक करके नया संशोधित संस्करण जारी करना है।

Release से पहले तय करें: rollback trigger क्या होगा; कौन निर्णय लेगा; वापसी में कितना समय लगेगा; database migration backward-compatible है या नहीं; पुराने prompt/model/tool schema को फिर चलाना सुरक्षित है या नहीं; नए संस्करण ने कोई irreversible action किया है या नहीं; feature flag बंद करने से समस्या रुकेगी या data repair भी चाहिए।

कभी-कभी केवल application rollback पर्याप्त नहीं होता। यदि Agent ने बाहरी संदेश भेजा, payment initiate किया या database record बदला, तो उस side effect का reconciliation अलग करना होगा। Rollback plan में compensating action और human approval शामिल हो सकते हैं।

## 13. Release के बाद Monitoring और Stop Conditions

रिलीज़ के बाद error/timeout rate, latency, throughput, tool-call failure, unauthorized-call attempts, policy regression, evaluation score, user-reported defects, data integrity, duplicate side effects और token/tool cost देखें।

Stop condition पहले से लिखें। उदाहरण: यदि canary में error rate baseline से तय सीमा से ऊपर जाए या unauthorized write मिले, तो rollout रोकें और incident response शुरू करें।

केवल औसत नहीं, high-impact दुर्लभ घटनाएँ भी देखें।

## 14. Emergency Changes

सक्रिय सुरक्षा खतरे में सामान्य approval प्रक्रिया का समय उपलब्ध न हो सकता है। फिर भी emergency change अनियंत्रित बदलाव का बहाना नहीं है:
- न्यूनतम आवश्यक scope;
- उपलब्ध अधिकृत approver;
- बदलाव से पहले और बाद का record;
- त्वरित targeted tests;
- rollback या containment उपाय;
- घटना स्थिर होने के बाद स्वतंत्र review;
- emergency exception की समयसीमा और closure।

## 15. Release Record का उदाहरण

| Field | दर्ज जानकारी |
|---|---|
| Release ID | अद्वितीय पहचान |
| Change IDs | संबंधित स्वीकृत CR |
| Source commit | Git SHA |
| Artifact digest | SHA-256 या immutable digest |
| Prompt/model versions | सटीक पहचान |
| Test evidence | रिपोर्ट और परिणाम |
| Security review | reviewer और निष्कर्ष |
| Approval | अधिकार-प्राप्त स्वीकृति |
| Deployment scope | environment/traffic प्रतिशत |
| Start/end | समय और timezone |
| Rollback reference | वापसी प्रक्रिया |
| Final status | PASS / ROLLED BACK / BLOCKED |

## 16. SRI के संदर्भ में प्रमाण की सीमा

यह भाग शैक्षिक release governance ढाँचा है। इससे यह सिद्ध नहीं होता कि SRI के किसी repository, AI Agent, model, website या service में formal approval workflow, protected branch rules, reproducible builds, signed provenance, पूर्ण model/prompt/tool/data version records, canary deployment या tested rollback लागू हैं।

इन दावों के लिए वास्तविक configuration, pull requests, CI logs, release manifests, approvals, artifact digests और परीक्षण प्रमाण आवश्यक हैं। दस्तावेज़ या योजना का मौजूद होना संचालन में लागू होने का प्रमाण नहीं है।

## 17. निष्कर्ष

सुरक्षित बदलाव का क्रम है: प्रस्ताव → प्रभाव समीक्षा → स्वीकृति → version control → build provenance → परीक्षण → सीमित release → monitoring → rollout या rollback → रिकॉर्ड और सीख।

AI Agent में code के साथ prompt, model, tools, permissions, memory और data भी release का हिस्सा हैं। **हर release पहचानने योग्य, परीक्षण योग्य, स्वीकृत, निगरानी योग्य और वापस लेने योग्य होना चाहिए।**

## सार्वजनिक संदर्भ

1. [NIST SP 800-128 — Guide for Security-Focused Configuration Management](https://csrc.nist.gov/pubs/sp/800/128/upd1/final)
2. [NIST SP 800-53 Rev. 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
3. [GitHub Docs — Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
4. [Google SRE Workbook — Canarying Releases](https://sre.google/workbook/canarying-releases/)
5. [SLSA — Build Provenance](https://slsa.dev/spec/v1.2/build-provenance)

---
**श्रृंखला स्थिति:** भाग 197 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
