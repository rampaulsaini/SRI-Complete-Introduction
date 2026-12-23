# भाग 202 — AI Agent Product Packaging, Licensing, Versioning, Documentation एवं Commercial Readiness

![उत्पाद पहचान से ग्राहक उपयोग तक packaging और release का प्रवाह](../assets/diagrams/part-202-ai-agent-product-packaging-licensing-release.svg)

## 1. Packaging का अर्थ

Product packaging का अर्थ केवल कई फ़ाइलों को ZIP में डालना नहीं है। इसका अर्थ है किसी निश्चित उत्पाद संस्करण को इस तरह व्यवस्थित करना कि ग्राहक और तकनीकी टीम जान सकें:

- वास्तव में कौन-सा उत्पाद और संस्करण दिया जा रहा है;
- उसमें कौन-सी फ़ाइलें, मॉडल, scripts और dependencies शामिल हैं;
- उसे स्थापित, चलाना, configure, update और हटाना कैसे है;
- किन उपयोगों की अनुमति है और किनकी नहीं;
- कौन-से अधिकार, third-party notices और दायित्व लागू होते हैं;
- कौन-सी सीमाएँ, ज्ञात समस्याएँ और support शर्तें हैं;
- प्राप्त package मूल release से मेल खाता है या नहीं।

अच्छी packaging reproducibility, traceability, सुरक्षा और ग्राहक के अनुभव में मदद करती है। U.S. CMS की application-development guidance package में आवश्यक files, configuration, third-party component inventory और install/update/remove instructions का manifest रखने पर बल देती है। [CMS Technical Reference Architecture](https://security.cms.gov/technical-reference-architecture/application-development)

## 2. Product, Package, Build और Release में अंतर

| शब्द | सरल अर्थ |
|---|---|
| Product | ग्राहक की समस्या हल करने वाला वास्तविक समाधान |
| Source | वह मूल सामग्री/कोड जिससे उत्पाद बनता है |
| Build | source और dependencies से तैयार output |
| Package | ग्राहक या installer को देने के लिए व्यवस्थित सामग्री |
| Release | स्वीकृत, पहचाना हुआ और घोषित संस्करण |
| Distribution | package ग्राहक तक पहुँचाने की व्यवस्था |
| License | उपयोग, संशोधन या वितरण के अधिकार और शर्तें |

एक product के कई packages हो सकते हैं—जैसे Windows installer, Linux archive, web service deployment bundle और documentation-only pack। प्रत्येक package का platform और version स्पष्ट होना चाहिए।

## 3. Packaging से पहले Product Identity

हर उत्पाद की एक स्थिर पहचान होनी चाहिए। उदाहरण के लिए:

- Product ID: `SRI-TOOL-001`
- Product Name: Invoice Reconciliation Helper
- Product Type: Desktop tool / Web service / Template / Research report
- Owner/Publisher: सत्यापित अधिकारधारी का नाम
- Canonical Version: `1.2.0`
- Release Channel: Draft / Preview / Beta / Stable / Retired
- Supported Platforms: स्पष्ट OS/browser/software versions
- Source Revision: Git commit या अन्य source identifier
- Release Date: timezone सहित
- Package Digest: SHA-256, जहाँ लागू

यह केवल उदाहरणात्मक पहचान है; किसी वास्तविक SRI उत्पाद का ID या release status नहीं।

नाम, logo या catalog number अकेले product identity नहीं हैं। एक ही नाम से अलग-अलग file content वितरित होने से रोकने के लिए version और content digest को साथ रखें।

## 4. Semantic Versioning

Semantic Versioning (SemVer) में सामान्य रूप `MAJOR.MINOR.PATCH` होता है। उदाहरण: `2.4.1`।

- **MAJOR:** ऐसा बदलाव जो पुराने उपयोग या compatibility को तोड़ सकता है।
- **MINOR:** पुराने उपयोग को बनाए रखते हुए नई सुविधा।
- **PATCH:** पुराने interface को बदले बिना bug fix या सुधार।

उदाहरण:
- `1.0.0` — पहली stable release;
- `1.1.0` — नई सुविधा, पुराना व्यवहार बनाए रखते हुए;
- `1.1.1` — छोटा सुधार;
- `2.0.0` — breaking change।

Pre-release पहचान जैसे `2.0.0-beta.1` का उपयोग परीक्षण के लिए हो सकता है। Beta, preview या nightly build को stable release के रूप में प्रस्तुत न करें। SemVer का चुनाव product और ecosystem की प्रकृति के अनुसार करें; हर data file या research deliverable को software की तरह version करना आवश्यक नहीं। [Semantic Versioning](https://semver.org/)

Version को source commit, build metadata और package digest से जोड़ें। इससे defect report मिलने पर पता चल सकता है कि ग्राहक के पास कौन-सा content है। Octopus Deploy की versioning guidance भी package version को source commit से trace करने और version number को user के लिए समझने योग्य रखने पर बल देती है। [Octopus — Versioning Schemes](https://octopus.com/docs/packaging-applications/create-packages/versioning)

## 5. Release Channel और Lifecycle

Release channel उपयोगकर्ता को बताता है कि software कितना स्थिर है और किस उद्देश्य से दिया गया है।

| Channel | अर्थ | सामान्य उपयोग |
|---|---|---|
| Development | लगातार बदलाव | आंतरिक निर्माण |
| Nightly | स्वचालित दैनिक build | developer testing |
| Preview | सीमित प्रारंभिक समीक्षा | feedback |
| Beta | व्यापक परीक्षण, अभी अंतिम नहीं | चुने हुए testers |
| Release Candidate | संभावित अंतिम release | अंतिम validation |
| Stable | release criteria पूरे | सामान्य ग्राहक उपयोग |
| Deprecated | भविष्य में हटाया जा सकता है | migration की तैयारी |
| Retired | समर्थन/वितरण समाप्त | केवल archive/reference |

हर product को ये सभी channel देना जरूरी नहीं। Channel का अर्थ, support सीमा और upgrade मार्ग दस्तावेज़ में स्पष्ट करें।

## 6. Package Structure

एक सामान्य digital product package इस प्रकार व्यवस्थित हो सकता है:

```text
Product-Name-1.2.0/
├── README.md
├── LICENSE
├── NOTICE
├── CHANGELOG.md
├── MANIFEST.json
├── CHECKSUMS.txt
├── docs/
│   ├── user-guide.pdf
│   ├── installation.md
│   └── troubleshooting.md
├── app/                 # वास्तविक product files
├── examples/            # सुरक्षित sample data
├── tests/               # यदि वितरित करना उचित हो
└── third-party/
    └── licenses/
```

यह illustrative structure है। हर package में हर folder जरूरी नहीं। जो सामग्री package में नहीं है, उसके बारे में package में होने का दावा न करें।

## 7. Manifest: Package के अंदर क्या है?

Manifest package की inventory है। इसमें यह जानकारी हो सकती है:

- product ID और product name;
- version, release channel और release date;
- package file names, sizes और media types;
- source revision/build identifier;
- target platform/architecture;
- runtime और third-party dependencies;
- installation और configuration steps;
- license और third-party notice references;
- checksums;
- known limitations;
- documentation links।

Manifest machine-readable JSON/YAML में और जरूरत हो तो सरल मानव-पठनीय summary में भी रखा जा सकता है। CMS guidance package manifest में आवश्यक files और third-party components की सूची का उल्लेख करती है। [CMS Application Development](https://security.cms.gov/technical-reference-architecture/application-development)

## 8. Dependencies और Software Bill of Materials (SBOM)

Dependency वह बाहरी component है जिस पर उत्पाद निर्भर करता है—जैसे library, framework, runtime, model, API या container image।

हर dependency के लिए जहाँ संभव हो, दर्ज करें:
- component का नाम और exact version;
- source/repository या publisher;
- license identifier और license text का स्रोत;
- direct या transitive dependency;
- bundled या externally installed स्थिति;
- known vulnerability/compatibility review;
- update और replacement policy।

**SBOM (Software Bill of Materials)** software में मौजूद components की structured inventory है। SPDX और CycloneDX जैसे formats इसका प्रतिनिधित्व कर सकते हैं। SBOM अपने आप security certification नहीं है; वह inventory और risk review का आधार है। [SPDX Specification](https://spdx.dev/specifications/) [NIST SSDF](https://csrc.nist.gov/Projects/ssdf)

किसी AI Agent में model/provider, model version, SDK, vector database, retrieval library, prompt assets और external API dependencies भी relevant हो सकते हैं। Proprietary provider की शर्तें और runtime availability अलग से जाँचें।

## 9. License: ग्राहक को कौन-से अधिकार मिलते हैं?

License उत्पाद के उपयोग और वितरण की शर्तें बताता है। यह copyright ownership से अलग है।

कुछ सामान्य license categories:

- **Proprietary/Commercial License:** उपयोग की अनुमति सीमित अनुबंध के अनुसार।
- **Permissive Open Source:** शर्तों के साथ उपयोग, संशोधन और redistribution की अनुमति।
- **Copyleft Open Source:** कुछ परिस्थितियों में derivative/distributed work पर समान license obligations।
- **Creative Commons:** कुछ creative works और content के लिए अलग-अलग permissions।
- **Data/Model/API Terms:** dataset, model या hosted service की अलग शर्तें।

किसी license का नाम देखकर यह न मानें कि वह हर component या use case के लिए उपयुक्त है। Product में शामिल code, fonts, images, datasets, model weights, prompts और documentation के अधिकार अलग-अलग हो सकते हैं।

## 10. Ownership, Copyright और Permission Review

Release से पहले अधिकार-समीक्षा में ये प्रश्न पूछें:

1. कौन-सी सामग्री SRI ने स्वयं बनाई?
2. किस सामग्री का अधिकार किसी तीसरे पक्ष के पास है?
3. क्या contractor/contributor ने आवश्यक assignment या permission दी?
4. क्या third-party code और assets की license शर्तें पूरी हैं?
5. क्या model, dataset, image, font और API के commercial-use terms अनुमति देते हैं?
6. क्या trademark/logo का उपयोग अधिकृत है?
7. क्या customer data या personal data package में गलती से शामिल है?
8. क्या attribution, notice या source disclosure की शर्त है?

जहाँ अधिकार अस्पष्ट हों, उस सामग्री को बिक्री package से रोकें या अनुमति स्पष्ट होने तक अलग रखें। Copyright © SRI लिख देना अपने आप हर included component का ownership प्रमाण नहीं है।

Apache Software Foundation की release policy उदाहरण देती है कि release package में LICENSE और NOTICE जैसे दस्तावेज़ और वितरित सामग्री के licensing review का महत्व है। यह Apache projects की अपनी policy है; हर commercial product पर वही policy स्वतः लागू नहीं होती। [Apache Release Policy](https://www.apache.org/legal/release-policy.html)

## 11. Third-Party Notices और License Inventory

Package में third-party components हों तो उनके लिए उपयुक्त notice और license सामग्री रखें। Inventory में कम से कम यह हो:

| Field | उदाहरणात्मक जानकारी |
|---|---|
| Component | Library A |
| Version | 4.2.1 |
| Source | upstream project |
| License | सत्यापित SPDX identifier |
| Included? | bundled / external |
| Notice required? | yes / no / review |
| Review status | verified / unresolved |

किसी dependency की license जानकारी केवल package manager के अनुमान से final न करें। मूल repository, distribution और लागू terms की जाँच करें। अस्पष्ट या conflicting license को अनुमान से resolve न करें।

## 12. Documentation: ग्राहक को क्या जानना चाहिए?

एक उपयोगी documentation set में शामिल हो सकता है:

- **Product Overview:** यह क्या करता है और किसके लिए है।
- **Quick Start:** पहली बार चलाने के चरण।
- **Installation Guide:** आवश्यक software, permissions और setup।
- **User Guide:** सामान्य कार्य और workflows।
- **Configuration Guide:** settings और environment variables।
- **API Reference:** endpoints, authentication और error codes, यदि लागू।
- **Troubleshooting:** सामान्य समस्याएँ और समाधान।
- **Security & Privacy Notes:** data handling और security assumptions।
- **Known Limitations:** क्या supported नहीं है।
- **Changelog:** version में क्या बदला।
- **Support Policy:** संपर्क, scope और response commitment।
- **License/Terms:** उपयोग के अधिकार और शर्तें।

Documentation वास्तविक product version के अनुरूप होनी चाहिए। पुरानी screenshots या अलग version के instructions ग्राहक को गलत दिशा दे सकते हैं।

## 13. AI Agent के लिए अतिरिक्त Documentation

AI Agent की documentation में विशेष रूप से यह बताना चाहिए:

- समर्थित tasks और unsupported tasks;
- model/provider और version, जहाँ disclosure उचित हो;
- data sources और retrieval boundaries;
- कौन-से tools/actions agent चला सकता है;
- कौन-सी actions human approval मांगती हैं;
- output की संभावित variability;
- factual error और hallucination के जोखिम;
- prompt/data retention और privacy व्यवहार;
- human escalation और incident reporting;
- rate limits, usage limits और external service dependencies;
- model/provider बदलने पर compatibility का प्रभाव।

“AI-powered” कहना capability specification नहीं है। ग्राहक को समझना चाहिए कि agent वास्तव में क्या कर सकता है और क्या नहीं।

## 14. Reproducible Build और Artifact Integrity

Reproducible build का लक्ष्य यह है कि documented inputs, tools और process से अपेक्षित build output को दोबारा बनाया या सत्यापित किया जा सके। हर ecosystem में bit-for-bit reproducibility संभव नहीं होती; दावा उतनी ही सीमा तक करें जितना test किया गया है।

अच्छी release practice:
1. source revision/tag निश्चित करें;
2. dependency versions lock करें;
3. build environment दर्ज करें;
4. build instructions version control में रखें;
5. tests और packaging steps record करें;
6. final artifact का digest निकालें;
7. package को साफ environment में install/run करके जाँचें;
8. release artifact को immutable पहचान दें।

Apache release policy source package, release signing और package content के licensing review का उदाहरण देती है। [Apache Release Policy](https://www.apache.org/legal/release-policy.html)

## 15. Checksums और Signatures

SHA-256 checksum file के content की पहचान और integrity जाँच में उपयोगी है।

उदाहरण:
```text
Product-1.2.0.zip
SHA256: <वास्तविक 64-hex digest>
```

यह placeholder है, कोई वास्तविक digest नहीं।

Checksum और digital signature में अंतर:
- Checksum बताता है कि content का hash क्या है।
- Signature cryptographic identity/key के माध्यम से यह सत्यापित करने में मदद करती है कि signed statement किस key से आया और उसमें बदलाव हुआ या नहीं।
- Signature तभी उपयोगी है जब ग्राहक signer identity और trust chain को सही तरीके से verify कर सके।

केवल checksum को publisher authentication या malware-free होने का प्रमाण न कहें।

## 16. Installation, Update और Uninstall

ग्राहक को सिर्फ installation नहीं, lifecycle के सभी आवश्यक चरण बताएं:

- supported platform और prerequisites;
- installation steps और permissions;
- first-run configuration;
- license activation, यदि लागू;
- update path और compatibility;
- backup/export प्रक्रिया;
- uninstall/deactivation;
- data retention/deletion का व्यवहार;
- rollback या previous version पर लौटने का तरीका।

Update के समय user data या configuration नष्ट होने का जोखिम हो तो पहले से स्पष्ट करें। Upgrade path को वास्तविक test environment में जाँचें।

## 17. Product Variants और Compatibility Matrix

यदि product के अलग-अलग editions, plans या platforms हैं, तो उनके अंतर स्पष्ट लिखें।

| Variant | Platform | Included features | सीमा |
|---|---|---|---|
| Desktop | Windows (tested versions लिखें) | सूचीबद्ध features | केवल घोषित versions |
| Web | supported browsers | hosted workflow | network आवश्यक |
| API | declared API version | documented endpoints | rate limits लागू |
| Template | declared file format | editable template | compatible app आवश्यक |

यह केवल उदाहरण है। जब तक वास्तव में परीक्षण न हो, “Windows/Mac/Linux compatible” जैसा व्यापक दावा न करें।

## 18. Commercial Readiness: तकनीकी पैकेज से आगे

Commercial readiness में product के अतिरिक्त व्यावसायिक और operational प्रश्न आते हैं:

- क्या product का intended customer और use case स्पष्ट है?
- क्या अधिकार और license शर्तें जाँची गई हैं?
- क्या features, exclusions और limitations स्पष्ट हैं?
- क्या कीमत, tax, refund और payment terms अधिकृत रूप से तय हैं?
- क्या delivery और customer acceptance process मौजूद है?
- क्या support channel और जिम्मेदार owner उपलब्ध हैं?
- क्या privacy/security commitments वास्तविक क्षमताओं के अनुरूप हैं?
- क्या buyer को सही product version और documentation मिलेगा?
- क्या order, payment, delivery और acceptance records reconcile किए जा सकते हैं?

Commercial readiness checklist पूरी होने पर भी बिक्री तभी शुरू होनी चाहिए जब आवश्यक अनुमोदन और वास्तविक operating capability मौजूद हों।

## 19. Product Readiness के अलग-अलग Gates

| Gate | प्रश्न | प्रमाण |
|---|---|---|
| Identity | क्या उत्पाद और version पहचाने जा सकते हैं? | Product record |
| Functionality | क्या आवश्यक काम करता है? | Test evidence |
| Quality | क्या जोखिम और defects नियंत्रित हैं? | QA report |
| Rights | क्या वितरण और उपयोग अधिकृत हैं? | License/permission record |
| Packaging | क्या सभी आवश्यक files और dependencies हैं? | Manifest |
| Documentation | क्या ग्राहक setup/use समझ सकता है? | Version-matched guide |
| Security | क्या security review हुआ? | Review/test record |
| Commercial | क्या terms और fulfilment प्रक्रिया स्वीकृत हैं? | Approved commercial record |
| Delivery | क्या सही package ग्राहक तक पहुँचा? | Delivery evidence |
| Acceptance | क्या ग्राहक ने सहमत परिणाम स्वीकार किया? | Customer decision |

एक gate का PASS दूसरे gate का PASS नहीं है। उदाहरण के लिए, तकनीकी रूप से काम करने वाला tool अधिकार-समीक्षा अधूरी होने पर वितरित करने योग्य नहीं हो सकता।

## 20. Release Checklist

- [ ] Product ID, name और version निर्धारित।
- [ ] Release channel स्पष्ट।
- [ ] Source revision और build record सुरक्षित।
- [ ] आवश्यक package files शामिल।
- [ ] Dependencies और third-party components सूचीबद्ध।
- [ ] License/ownership/permission review पूरा या unresolved items से release रोका।
- [ ] LICENSE/NOTICE/attribution जहाँ लागू शामिल।
- [ ] User guide और installation instructions version-matched।
- [ ] Known limitations और support scope दर्ज।
- [ ] Security/privacy review scope दर्ज।
- [ ] Tests और release approval evidence मौजूद।
- [ ] Package साफ environment में install/open/run करके जाँचा।
- [ ] Checksum और signature जहाँ लागू तैयार एवं सत्यापित।
- [ ] Backup, update और rollback प्रक्रिया documented।
- [ ] Commercial terms और delivery route अधिकृत।
- [ ] Final package immutable archive/location में सुरक्षित।

## 21. Release Manifest का उदाहरण

```yaml
product_id: SRI-EXAMPLE-001
product_name: Example AI Assistant
version: 1.2.0
release_channel: preview
release_date: "YYYY-MM-DD"
source_revision: "<commit-id>"
platforms:
  - "<tested-platform>"
artifacts:
  - name: "example-package.zip"
    sha256: "<actual-digest>"
dependencies:
  - name: "<component>"
    version: "<exact-version>"
    license: "<verified-license>"
documentation:
  - "README.md"
  - "USER-GUIDE.pdf"
rights_review: "pending"
qa_status: "not-tested"
commercial_status: "not-approved"
```

इस manifest में `pending`, `not-tested` और placeholder fields जानबूझकर हैं। इन्हें वास्तविक प्रमाण के बिना PASS या approved में न बदलें।

## 22. SRI के लिए व्यावहारिक उपयोग

SRI के प्रत्येक मौजूदा product/tool/service के लिए पहले वास्तविक artifact पहचानें। फिर product identity, version, dependencies, ownership, license, packaging, documentation, QA evidence और customer delivery route को एक ही record से जोड़ें।

Catalog में 5,000 entries होने से 5,000 पूर्ण packages या 5,000 commercial-ready products सिद्ध नहीं होते। हर entry के लिए वास्तविक artifact और उसका evidence अलग-अलग सत्यापित होना चाहिए। जहाँ artifact नहीं मिला, अधिकार अस्पष्ट हैं या packaging अधूरी है, वहाँ स्थिति स्पष्ट रूप से NOT VERIFIED / ACCESS BLOCKED / INCOMPLETE रखें।

यह ढाँचा SRI की बिक्री-तैयारी को व्यवस्थित कर सकता है, लेकिन किसी विशिष्ट SRI product के अधिकार, गुणवत्ता, packaging, कीमत, listing या commercial approval का प्रमाण नहीं है।

## 23. निष्कर्ष

विश्वसनीय product release में छह बातें एक साथ जुड़ती हैं:

**पहचान → version → अधिकार → package → documentation → release evidence।**

इसके बाद ही commercial terms, customer delivery और acceptance को सही version से जोड़ा जा सकता है। एक अच्छा package ग्राहक को केवल फ़ाइल नहीं देता; वह उसे यह समझने का साधन देता है कि उसे क्या मिला है, उसका उपयोग कैसे करना है, कौन-सी सीमाएँ हैं और उसे किस आधार पर भरोसा करना चाहिए।

## सार्वजनिक संदर्भ

1. [Semantic Versioning 2.0.0](https://semver.org/)
2. [CMS — Application Development Technical Reference Architecture](https://security.cms.gov/technical-reference-architecture/application-development)
3. [Apache Software Foundation — Release Policy](https://www.apache.org/legal/release-policy.html)
4. [SPDX — Specifications](https://spdx.dev/specifications/)
5. [NIST — Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
6. [Octopus Deploy — Versioning Schemes](https://octopus.com/docs/packaging-applications/create-packages/versioning)

---
**श्रृंखला स्थिति:** भाग 202 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
