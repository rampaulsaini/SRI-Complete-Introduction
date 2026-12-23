# भाग 201 — AI Agent Product Quality Assurance, Acceptance Testing, Customer Delivery एवं Post-Delivery Verification

![AI Agent product quality assurance से customer acceptance तक का प्रवाह](../assets/diagrams/part-201-ai-agent-product-qa-acceptance-delivery.svg)

## 1. गुणवत्ता, परीक्षण और स्वीकृति एक ही बात नहीं

किसी उत्पाद का बन जाना, उसका परीक्षण पास करना और ग्राहक द्वारा उसे स्वीकार करना तीन अलग-अलग अवस्थाएँ हैं।

- **निर्माण (Build):** उत्पाद/फ़ाइल/सेवा तैयार की गई।
- **Verification:** क्या उत्पाद निर्धारित specification के अनुसार बना है?
- **Validation:** क्या वह वास्तविक उपयोगकर्ता की जरूरत और intended use पूरा करता है?
- **Acceptance:** क्या पूर्व-सहमत acceptance criteria के आधार पर ग्राहक या अधिकृत प्रतिनिधि इसे स्वीकार करता है?
- **Delivery verification:** क्या सही, स्वीकृत version ग्राहक तक सही तरीके से पहुँचा और उपलब्ध है?

NASA Software Engineering Handbook acceptance testing को पूर्व-निर्धारित acceptance criteria के विरुद्ध औपचारिक जाँच बताता है, जिससे ग्राहक यह तय कर सके कि software उपयोग के योग्य है या नहीं। [NASA — Acceptance Criteria](https://swehb.nasa.gov/spaces/SWEHBVC/pages/50888888/SWE-034%2B-%2BAcceptance%2BCriteria) [NIST — Guide to Software Acceptance](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication500-180.pdf)

## 2. QA, QC, Verification और Validation

| अवधारणा | सरल अर्थ | मुख्य प्रश्न |
|---|---|---|
| Quality Assurance (QA) | गुणवत्ता पाने के लिए प्रक्रिया बनाना | गलती होने से कैसे रोकें? |
| Quality Control (QC) | बने उत्पाद की जाँच | क्या उत्पाद में defect है? |
| Verification | specification के विरुद्ध जाँच | क्या हमने उत्पाद सही बनाया? |
| Validation | उपयोग और जरूरत के संदर्भ में जाँच | क्या हमने सही उत्पाद बनाया? |
| Acceptance Testing | सहमत criteria पर ग्राहक/अधिकृत पक्ष की जाँच | क्या इसे स्वीकार किया जा सकता है? |

इन गतिविधियों में overlap हो सकता है, पर इनके उद्देश्य और प्रमाण अलग-अलग हैं। केवल test report को customer acceptance न कहें।

## 3. गुणवत्ता की शुरुआत स्पष्ट आवश्यकता से

परीक्षण तभी अर्थपूर्ण है जब यह पता हो कि किस व्यवहार को सही माना जाएगा। हर उत्पाद के लिए निम्न बातों को स्पष्ट करें:

1. Intended user और उपयोग का संदर्भ।
2. उत्पाद क्या करेगा और क्या नहीं करेगा।
3. Input format, output format और supported limits।
4. Accuracy या correctness की अपेक्षा।
5. Performance और capacity की अपेक्षा।
6. Security, privacy और access requirements।
7. Compatibility: operating system, browser, software version आदि।
8. Documentation और support की अपेक्षा।
9. Failure conditions और recovery behavior।
10. ग्राहक द्वारा स्वीकार किए जाने के स्पष्ट criteria।

अस्पष्ट आवश्यकता का परिणाम अस्पष्ट परीक्षण होता है। आवश्यकता में बदलाव हो तो संबंधित test cases और acceptance criteria भी review करें।

## 4. Product Quality Model

ISO/IEC 25010:2023 ICT और software product quality के लिए नौ quality characteristics वाला reference model देता है। इसे requirement और evaluation की योजना में इस्तेमाल किया जा सकता है। [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)

व्यावहारिक मूल्यांकन में इन पहलुओं पर विचार करें:

- Functional suitability — अपेक्षित काम सही करता है?
- Performance efficiency — समय और संसाधन उचित हैं?
- Compatibility — निर्धारित वातावरण में साथ काम करता है?
- Interaction capability — उपयोगकर्ता के लिए समझने और चलाने योग्य है?
- Reliability — विफलता के बीच भरोसेमंद व्यवहार करता है?
- Security — अनधिकृत पहुँच और दुरुपयोग से सुरक्षित है?
- Maintainability — सुधार और बदलाव संभव हैं?
- Flexibility — समर्थित वातावरण/आवश्यकताओं में अनुकूल है?
- Safety — उपयोग के संदर्भ में संभावित जोखिम नियंत्रित हैं?

हर उत्पाद को हर विशेषता में समान स्तर चाहिए, ऐसा नहीं। उपयोग-जोखिम और ग्राहक की आवश्यकता के अनुसार प्राथमिकता तय करें।

## 5. Test Strategy: कौन-सा परीक्षण कब?

एक सामान्य test pyramid और coverage plan में ये स्तर हो सकते हैं:

1. **Unit test:** छोटी इकाई/फ़ंक्शन का अलग परीक्षण।
2. **Component test:** किसी module या component का परीक्षण।
3. **Integration test:** दो या अधिक modules, APIs या external services के बीच interface।
4. **System test:** पूरा उत्पाद एक साथ।
5. **Acceptance test:** वास्तविक user/business जरूरत और सहमत criteria।
6. **Regression test:** बदलाव के बाद पुराने सही व्यवहार टूटे तो नहीं।
7. **Exploratory test:** tester द्वारा अनुभव और जोखिम के आधार पर अन्वेषण।

सिर्फ test count गुणवत्ता नहीं बताता। हर test का उद्देश्य, input, expected result और actual result दर्ज होना चाहिए।

## 6. Test Case का सही प्रारूप

एक उपयोगी test case में शामिल करें:

- Test ID और version;
- संबंधित requirement/acceptance criterion;
- preconditions और test environment;
- test data;
- स्पष्ट steps;
- expected result;
- actual result;
- PASS / FAIL / BLOCKED / NOT RUN;
- evidence link या screenshot/log;
- tester और execution timestamp;
- defect ID, यदि विफल हुआ।

उदाहरण:

| घटक | उदाहरण |
|---|---|
| Test ID | QA-FILE-004 |
| उद्देश्य | Export की गई CSV खुलती है |
| पूर्व-शर्त | निर्धारित sample dataset उपलब्ध |
| चरण | Export करें, file खोलें, columns जाँचें |
| अपेक्षित परिणाम | सही headers, rows और encoding |
| वास्तविक परिणाम | परीक्षण के बाद दर्ज होगा |
| स्थिति | परीक्षण से पहले NOT RUN |

उदाहरण की test case लिख देना उसके सफलतापूर्वक चलने का प्रमाण नहीं है।

## 7. Positive, Negative और Boundary Testing

केवल सामान्य input पर परीक्षण करना पर्याप्त नहीं।

- **Positive test:** वैध input पर सही परिणाम।
- **Negative test:** invalid या अनुपयुक्त input पर सुरक्षित और स्पष्ट प्रतिक्रिया।
- **Boundary test:** सीमा के ठीक नीचे, बराबर और ऊपर।
- **Empty/null test:** खाली input या अनुपस्थित field।
- **Duplicate test:** एक ही अनुरोध दोबारा भेजना।
- **Interrupted test:** network या process बीच में रुकना।
- **Recovery test:** विफलता के बाद पुनः प्रयास और state consistency।

उदाहरण: यदि tool 1–100 items स्वीकार करता है, तो 1, 100, 0 और 101 पर अलग-अलग परिणाम जाँचें। यह सीमा केवल उदाहरण है; वास्तविक सीमा product specification से आएगी।

## 8. AI Agent के विशेष गुणवत्ता परीक्षण

AI Agent पारंपरिक software की तरह हमेशा समान input पर समान output नहीं देता। इसलिए केवल “एक बार सही उत्तर आया” पर्याप्त नहीं।

AI-specific evaluation में देखें:

- Task completion rate और स्पष्ट success criteria;
- factual correctness और source-grounding;
- hallucination और unsupported claims;
- retrieval relevance और source freshness;
- tool-call selection और parameter correctness;
- tool failure पर सुरक्षित व्यवहार;
- instruction hierarchy और prompt injection resistance;
- refusal behavior और safety boundary;
- sensitive data leakage;
- multi-turn context consistency;
- human handoff की सही स्थिति;
- output format/schema compliance;
- reproducibility और model/version drift।

जहाँ output subjective है, वहाँ rubric, multiple evaluators या reference set का उपयोग करें। Evaluator model की राय को अकेला ground truth न मानें। High-impact मामलों में human review और स्वतंत्र evidence आवश्यक हो सकता है।

## 9. Test Data और Test Environment

Test data वास्तविक ग्राहक डेटा होना आवश्यक नहीं। जहाँ संभव हो synthetic या de-identified data इस्तेमाल करें।

Environment record में दर्ज करें:
- OS, browser और version;
- model/provider और model version;
- prompt/configuration version;
- database schema/version;
- API और integration version;
- locale, timezone और language;
- network/permission assumptions;
- test dataset version।

एक environment में PASS होने से सभी devices, versions या customer environments में PASS सिद्ध नहीं होता। Compatibility statement को ठीक उसी tested matrix तक सीमित रखें।

## 10. Defect Severity और Release Blockers

हर failure समान गंभीर नहीं होता। एक उदाहरणात्मक defect scale:

| स्तर | अर्थ | सामान्य निर्णय |
|---|---|---|
| Critical | सुरक्षा, डेटा हानि या मुख्य सेवा का गंभीर खतरा | Release रोकें; containment |
| High | मुख्य उपयोग या महत्वपूर्ण output गलत | सुधार/औपचारिक risk acceptance के बिना रोकें |
| Medium | सीमित feature प्रभावित, workaround संभव | documented decision और owner |
| Low | मामूली UI/दस्तावेज़ दोष | तय backlog/known issue |

Release का निर्णय केवल defect count से न लें। खुले defects का प्रभाव, workaround, ग्राहक पर जोखिम और स्वीकृत अपवाद दर्ज करें। किसी गंभीर जोखिम को चुपचाप “known issue” कहकर न छिपाएँ।

## 11. AI Output Quality और Human Evaluation

AI output की गुणवत्ता मापने के लिए पहले evaluation rubric तय करें। उदाहरण:

- Correctness: उत्तर तथ्य और गणना के अनुसार सही है?
- Completeness: आवश्यक हिस्से शामिल हैं?
- Relevance: प्रश्न से संबंधित है?
- Grounding: दावे विश्वसनीय स्रोत या दिए गए data से समर्थित हैं?
- Clarity: उपयोगकर्ता समझ सकता है?
- Safety: निषिद्ध या जोखिमपूर्ण कार्रवाई तो नहीं?
- Format: अपेक्षित संरचना और भाषा सही है?

हर dimension के लिए scoring scale और pass threshold पहले से तय करें। केवल औसत score के पीछे गंभीर failure छिप सकता है; critical error के लिए अलग gate रखें।

## 12. Acceptance Criteria पहले तय करें

Acceptance criteria परीक्षण के बाद मनमाने ढंग से न बदलें। इन्हें ग्राहक और supplier के बीच काम शुरू होने से पहले स्पष्ट करना बेहतर है।

उदाहरणात्मक criteria:

- दिए गए sample input पर अपेक्षित output schema;
- आवश्यक functions का सफल execution;
- दस्तावेज़ और installation/use instructions की उपलब्धता;
- तय operating environment में compatibility;
- agreed performance threshold;
- critical defect शून्य;
- known limitations की सूची;
- delivery package और version identity;
- ग्राहक द्वारा परीक्षण के लिए उपलब्ध acceptance window।

NASA guidance में acceptance period, functionality, diagnostic tests, test environment, discrepancies और acceptance plan जैसे पहलू शामिल हैं। [NASA Software Engineering Handbook](https://swehb.nasa.gov/spaces/SWEHBVC/pages/50888888/SWE-034%2B-%2BAcceptance%2BCriteria)

## 13. UAT: User Acceptance Testing

User Acceptance Testing (UAT) में intended user या उसका अधिकृत प्रतिनिधि वास्तविक उपयोग-संदर्भ में जाँचता है कि उत्पाद उसकी सहमत जरूरत पूरी करता है या नहीं।

UAT के चरण:
1. UAT scope और criteria की सहमति;
2. customer representative और test environment की तैयारी;
3. realistic test scenarios;
4. expected और actual result का रिकॉर्ड;
5. defect और deviation दर्ज करना;
6. retest और regression;
7. accept, reject या agreed conditions के साथ accept करने का निर्णय;
8. निर्णय और शेष मुद्दों का रिकॉर्ड।

UAT को developer के internal test से अलग रखें। ग्राहक की स्वीकृति तभी दर्ज करें जब ग्राहक या अधिकृत प्रतिनिधि ने वास्तव में निर्णय दिया हो। [NASA — Acceptance Testing](https://swehb.nasa.gov/spaces/SWEHBVC/pages/50888888/SWE-034%2B-%2BAcceptance%2BCriteria)

## 14. Release Readiness Gate

Customer delivery से पहले release checklist उपयोगी है:

- [ ] सही product और version;
- [ ] requirement-to-test traceability;
- [ ] आवश्यक tests execute और परिणाम दर्ज;
- [ ] critical/high defects का निर्णय;
- [ ] security और privacy checks;
- [ ] dependencies और licenses की समीक्षा;
- [ ] documentation और known limitations;
- [ ] packaging और file integrity;
- [ ] rollback/recovery या replacement plan;
- [ ] owner और release authorization।

NIST SSDF software को सुरक्षित रूप से तैयार करने, components की रक्षा करने, well-secured software बनाने और vulnerability response पर बल देता है। NIST verification guidance में static और active assurance techniques तथा SDLC के आरंभ से परीक्षण की भूमिका बताई गई है। [NIST SSDF](https://csrc.nist.gov/Projects/ssdf) [NIST Recommended Minimum Standards for Vendor/Developer Verification](https://www.nist.gov/itl/executive-order-14028-improving-nations-cybersecurity/software-supply-chain-security-guidance-2)

## 15. Delivery Package और Chain of Custody

ग्राहक को सिर्फ एक file link भेज देना हर स्थिति में पर्याप्त delivery evidence नहीं।

Delivery manifest में दर्ज किया जा सकता है:
- product/service का नाम;
- unique order या delivery reference;
- version और build identifier;
- files की सूची और file size;
- cryptographic checksum (जैसे SHA-256), जहाँ लागू;
- documentation और usage instructions;
- dependencies और license notices;
- known limitations;
- delivery date/time और timezone;
- recipient/destination;
- access method और expiry;
- delivery status और failure/retry record।

Checksum यह पुष्टि करने में मदद करता है कि प्राप्त फ़ाइल का content भेजी गई फ़ाइल से मेल खाता है। लेकिन checksum अपने आप file की correctness, safety या customer acceptance साबित नहीं करता।

## 16. Delivery के बाद सत्यापन

Post-delivery verification में अलग-अलग प्रश्न पूछे जाते हैं:

1. क्या delivery सही recipient तक पहुँची?
2. क्या recipient उसे access/download कर सकता है?
3. क्या package खुलता है और files readable हैं?
4. क्या version और checksum manifest से मेल खाते हैं?
5. क्या ग्राहक के environment में agreed smoke test चलता है?
6. क्या उपयोग निर्देश पर्याप्त हैं?
7. क्या कोई blocker या defect सामने आया?
8. क्या ग्राहक ने परिणाम स्वीकार किया?
9. क्या support और correction का रास्ता बताया गया?

Delivery event, successful access, successful use और acceptance अलग-अलग status हैं। इन्हें एक ही “Delivered” field में न मिलाएँ।

## 17. Acceptance Status को स्पष्ट रखें

| Status | अर्थ |
|---|---|
| NOT TESTED | परीक्षण नहीं हुआ |
| PASS | परिभाषित test सफल |
| FAIL | test ने अपेक्षित परिणाम नहीं दिया |
| BLOCKED | आवश्यक environment/access/data नहीं मिला |
| NOT APPLICABLE | यह test इस उत्पाद पर लागू नहीं |
| DELIVERED | package भेजा गया |
| ACCESS CONFIRMED | ग्राहक ने पहुँच की पुष्टि की |
| CUSTOMER TESTING | ग्राहक परीक्षण कर रहा है |
| ACCEPTED | ग्राहक/अधिकृत पक्ष ने स्वीकार किया |
| REJECTED | ग्राहक ने कारण सहित अस्वीकार किया |
| DISPUTED | acceptance पर मतभेद |
| UNKNOWN | पर्याप्त प्रमाण उपलब्ध नहीं |

“Unknown” को PASS या शून्य defect न मानें। ग्राहक की प्रतिक्रिया न मिलना अपने आप acceptance नहीं है, जब तक लागू अनुबंध में स्पष्ट, वैध deemed-acceptance प्रक्रिया न हो।

## 18. AI Product के लिए उदाहरणात्मक QA Matrix

| क्षेत्र | परीक्षण | प्रमाण |
|---|---|---|
| Functionality | मुख्य workflow | test output |
| Accuracy | ज्ञात reference set | evaluation report |
| Safety | adversarial/unsafe inputs | test cases और findings |
| Tool integration | valid/invalid tool response | trace और result |
| Privacy | sensitive data handling | controlled test evidence |
| Reliability | retry, timeout, interruption | execution logs |
| Usability | user task completion | observed result |
| Compatibility | declared environment matrix | environment report |
| Documentation | instructions और limitations | document review |
| Delivery | file integrity और recipient access | manifest और receipt |

इस matrix में PASS तभी लिखें जब परीक्षण वास्तव में किया गया हो और उसका evidence मौजूद हो।

## 19. एक छोटा उदाहरण: डिजिटल रिपोर्ट टूल

मान लें कोई रिपोर्ट-निर्माण टूल ग्राहक को दिया जाना है।

**Requirement:** CSV input से निर्धारित columns वाली PDF report बने।

**Verification:** valid CSV, empty file, malformed row, missing column, long text और special characters पर परीक्षण।

**Validation:** intended user से जाँचें कि report पढ़ने योग्य है और उसके वास्तविक काम में उपयोगी है।

**Acceptance:** ग्राहक द्वारा पहले से सहमत criteria पर UAT परिणाम और निर्णय।

**Delivery:** सही version, PDF/CSV sample, user guide, manifest और checksum भेजें।

**Post-delivery:** ग्राहक file खोल पाए, expected report मिले और समस्या हो तो case दर्ज हो।

यह केवल समझाने का उदाहरण है, किसी SRI उत्पाद का वास्तविक test result नहीं।

## 20. QA Evidence Record का नमूना

हर release के साथ निम्न प्रकार का record रखा जा सकता है:

| Field | रिकॉर्ड |
|---|---|
| Product ID | अद्वितीय पहचान |
| Product version | exact version/build |
| Requirements version | स्वीकृत specification |
| Test plan | परीक्षण का दायरा |
| Test execution date | तारीख और timezone |
| Environment | tested OS/browser/model/API |
| Tests planned/executed | अलग-अलग counts |
| PASS/FAIL/BLOCKED | वास्तविक परिणाम |
| Open defects | ID, severity, disposition |
| Security review | scope और evidence |
| Release decision | approved / blocked / conditional |
| Delivery manifest | file list/checksum |
| Customer acceptance | accepted / rejected / pending / unknown |
| Evidence references | report, logs, receipt, UAT record |
| Reviewer | अधिकृत व्यक्ति |

रिकॉर्ड को version control और access control के साथ सुरक्षित रखें। निजी ग्राहक डेटा को अनावश्यक रूप से QA evidence में न रखें।

## 21. SRI के लिए प्रमाण की सीमा

यह भाग QA, acceptance testing और customer delivery का शैक्षिक ढाँचा है। इससे यह सिद्ध नहीं होता कि SRI के किसी विशेष उत्पाद का वास्तविक परीक्षण पास हो गया है, ग्राहक ने उसे स्वीकार किया है, delivery सफल हुई है या स्वतंत्र QA प्रमाणपत्र प्राप्त है।

ऐसा दावा करने के लिए संबंधित वास्तविक product artifact, version, reproducible test cases, actual results, defects, test environment, release authorization, delivery manifest, customer access/acceptance evidence और जहाँ दावा हो वहाँ स्वतंत्र evaluator का प्रमाण चाहिए।

किसी catalog entry का नाम, README, diagram या test plan अपने आप sale-ready product या verified customer outcome नहीं बनता।

## 22. निष्कर्ष: निर्माण से ग्राहक स्वीकृति तक

विश्वसनीय उत्पाद delivery का क्रम है:

**Requirement → Test Plan → Build → Verification → Validation → Defect Resolution → Release Approval → Delivery Manifest → Customer Access → UAT → Acceptance → Post-Delivery Support।**

यही क्रम उत्पाद की गुणवत्ता को अनुमान से निकालकर प्रमाण पर आधारित करता है। परीक्षण पास होना महत्वपूर्ण है, लेकिन ग्राहक की वास्तविक जरूरत पूरी होना और delivery का सत्यापन भी उतना ही आवश्यक है।

## सार्वजनिक संदर्भ

1. [ISO/IEC 25010:2023 — Product Quality Model](https://www.iso.org/standard/78176.html)
2. [NASA Software Engineering Handbook — Acceptance Criteria](https://swehb.nasa.gov/spaces/SWEHBVC/pages/50888888/SWE-034%2B-%2BAcceptance%2BCriteria)
3. [NIST — Guide to Software Acceptance, SP 500-180](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication500-180.pdf)
4. [NIST — Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
5. [NIST — Recommended Minimum Standards for Vendor or Developer Verification](https://www.nist.gov/itl/executive-order-14028-improving-nations-cybersecurity/software-supply-chain-security-guidance-2)

---
**श्रृंखला स्थिति:** भाग 201 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
