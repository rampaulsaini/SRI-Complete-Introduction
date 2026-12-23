# भाग 191 — AI Agent Privacy Engineering, Data Protection, Consent Management एवं Digital Rights

![AI Agent privacy engineering का डेटा-जीवनचक्र और अधिकार-सुरक्षा आरेख](../assets/diagrams/part-191-ai-agent-privacy-engineering-data-rights.svg)

## 1. परिचय

AI Agent उपयोगकर्ता से प्रश्न, दस्तावेज़, पहचान-संबंधी विवरण, स्थान, संपर्क, खरीद/लेन-देन संदर्भ, कार्य-इतिहास और कभी-कभी संवेदनशील जानकारी प्राप्त कर सकता है। यह जानकारी prompt, context window, memory, logs, embeddings, vector database, analytics, model provider और बाहरी tools तक पहुँच सकती है। इसलिए गोपनीयता केवल database की setting नहीं; यह पूरे data lifecycle का अभिन्न engineering गुण है।

**Privacy Engineering** वह व्यवस्थित प्रक्रिया है जिसमें सिस्टम के design, code, संचालन, vendor संबंध और deletion प्रक्रिया में व्यक्ति की गोपनीयता तथा डेटा-अधिकारों को तकनीकी और संगठनात्मक नियंत्रणों के रूप में लागू किया जाता है।

यह भाग सामान्य शैक्षिक मार्गदर्शिका है, कानूनी सलाह नहीं। लागू दायित्व देश, क्षेत्र, डेटा के प्रकार, संगठन की भूमिका और लागू कानून के अनुसार बदलते हैं।

## 2. Privacy by Design और Privacy by Default

Privacy by Design का अर्थ है कि गोपनीयता को उत्पाद बनने के बाद patch की तरह न जोड़ें; आवश्यकता, architecture, interface, data model और testing के आरंभ से शामिल करें।

Privacy by Default का अर्थ है कि उपयोगकर्ता को अतिरिक्त सुरक्षा पाने के लिए कठिन settings खोजनी न पड़ें। प्रारंभिक configuration में केवल आवश्यक डेटा, सीमित पहुँच, उचित retention और निजी विकल्प सक्रिय हों।

मुख्य design प्रश्न:

1. कौन-सा उद्देश्य पूरा करना है?
2. उस उद्देश्य के लिए कौन-सा न्यूनतम डेटा वास्तव में आवश्यक है?
3. क्या वही उद्देश्य कम निजी डेटा से पूरा हो सकता है?
4. डेटा कहाँ जाएगा और कौन उसे देख सकेगा?
5. कितने समय तक रखना आवश्यक है?
6. उपयोगकर्ता अपनी पसंद या अधिकार कैसे लागू कर सकेगा?
7. डेटा हटाने पर copies, logs, caches, embeddings और vendors में क्या होगा?

EU GDPR का Article 25 data protection by design और by default को स्पष्ट करता है। इसमें pseudonymisation, data minimisation और default accessibility सीमित रखने जैसे उपाय शामिल हैं। यह EU कानून का संदर्भ है; इसे हर देश का एक जैसा नियम नहीं मानना चाहिए।

## 3. Data Inventory, Mapping और Lineage

किसी Agent की privacy समीक्षा से पहले यह पता होना चाहिए कि डेटा वास्तव में कहाँ-कहाँ जाता है।

एक Data Inventory में कम-से-कम ये क्षेत्र दर्ज किए जा सकते हैं:

| क्षेत्र | उदाहरण |
|---|---|
| डेटा श्रेणी | नाम, ईमेल, दस्तावेज़, prompt, location |
| स्रोत | उपयोगकर्ता, संगठन, सार्वजनिक स्रोत, API |
| उद्देश्य | login, support, answer generation |
| संवेदनशीलता | सामान्य, संवेदनशील/विशेष श्रेणी, उच्च जोखिम |
| स्थान | मुख्य DB, object storage, logs, vector store |
| प्राप्तकर्ता | hosting provider, model provider, processor |
| retention | अवधि, deletion trigger, legal hold |
| सुरक्षा | encryption, access scope, audit |
| अधिकार प्रक्रिया | access, correction, deletion, objection |

**Data Flow Map** बताता है कि जानकारी कहाँ से आती है, किस component में बदलती है, किस बाहरी सेवा को भेजी जाती है और कहाँ समाप्त होती है। **Data Lineage** किसी डेटा रिकॉर्ड या derived artifact की उत्पत्ति और बदलावों का पता रखने में सहायता करता है।

विशेष ध्यान: prompt में आया निजी डेटा बाद में logs, analytics, embeddings या support exports में भी जा सकता है। केवल मुख्य database की सूची पर्याप्त नहीं है।

## 4. Purpose Limitation और Data Minimisation

Purpose Limitation का अर्थ है डेटा को बताए गए और वैध उद्देश्य से असंबंधित काम में चुपचाप उपयोग न करना।

Data Minimisation का अर्थ है उद्देश्य के लिए जितना आवश्यक हो उतना ही डेटा लेना और रखना।

उदाहरण: यदि AI Agent को दस्तावेज़ का सारांश बनाना है, तो उसे उपयोगकर्ता की पूरी contact list, लगातार location history या असंबंधित account details की आवश्यकता नहीं होनी चाहिए।

Implementation patterns:

- API schema में आवश्यक fields ही स्वीकार करें।
- optional fields को default रूप से बंद रखें।
- prompt में अनावश्यक personal data भेजने से पहले redact या transform करें।
- logs में पूरा prompt रखने के बजाय event ID और सीमित diagnostic fields रखें।
- training या product improvement के लिए अलग उद्देश्य, अधिकार और नियंत्रण रखें।
- test data में synthetic या de-identified data को प्राथमिकता दें।

## 5. Consent, Notice और अन्य Lawful Basis

Consent कोई सामान्य “हाँ” बटन नहीं है। जहाँ कानून सहमति को processing का आधार बनाता है, वहाँ सहमति स्वतंत्र, विशिष्ट, सूचित, स्पष्ट और उद्देश्य से जुड़ी होनी चाहिए। उसे वापस लेने की प्रक्रिया भी उचित रूप से सरल होनी चाहिए।

Consent Management System में इन बातों का रिकॉर्ड रखा जा सकता है:

- किस व्यक्ति ने विकल्प चुना;
- किस उद्देश्य और डेटा श्रेणी के लिए;
- किस notice/version को दिखाया गया;
- कब और किस माध्यम से affirmative action हुआ;
- सहमति बदली या वापस ली गई तो कब;
- downstream processors को परिवर्तन कब भेजा गया।

सहमति और अन्य वैध आधारों को एक न समझें। कुछ कानूनों में अलग-अलग lawful bases या वैधानिक अपवाद हो सकते हैं। केवल checkbox जोड़ देने से processing वैध सिद्ध नहीं होती।

भारत के Digital Personal Data Protection Act, 2023 में Data Principal की सहमति के लिए स्पष्ट शर्तें दी गई हैं और सहमति वापस लेने का अधिकार भी बताया गया है। लागू होने की तारीख, नियमों और विशिष्ट परिस्थितियों को आधिकारिक अधिसूचनाओं से जाँचना चाहिए। MeitY ने Digital Personal Data Protection Rules, 2025 तथा enforcement timeline प्रकाशित की है।

## 6. व्यक्तिगत डेटा के अधिकार

अलग-अलग कानूनों में अधिकारों के नाम, सीमा, अपवाद और प्रक्रिया अलग हो सकती है। उदाहरण के तौर पर कुछ व्यवस्थाएँ व्यक्ति को निम्न प्रकार के अधिकार देती हैं:

- **Notice / जानकारी:** डेटा और उद्देश्य के बारे में स्पष्ट जानकारी।
- **Access:** अपने डेटा और processing का विवरण माँगना।
- **Correction:** गलत या अधूरी जानकारी ठीक कराना।
- **Erasure / deletion:** लागू शर्तों के अनुसार डेटा मिटाने का अनुरोध।
- **Portability:** जहाँ कानून लागू करे, मशीन-पठनीय प्रति या हस्तांतरण।
- **Objection / restriction:** कुछ processing पर आपत्ति या सीमा।
- **Consent withdrawal:** जहाँ processing consent पर आधारित हो, सहमति वापस लेना।
- **Grievance / complaint:** शिकायत और समाधान का मार्ग।

इन सभी को हर jurisdiction में समान रूप से उपलब्ध अधिकार न समझें। उदाहरण के लिए GDPR में access, rectification, erasure, restriction, portability और objection के अधिकार हैं; भारत के DPDP Act में अलग शब्दावली और अधिकार संरचना है। अधिकार लागू करने से पहले व्यक्ति की पहचान की पर्याप्त पुष्टि करें, लेकिन अनावश्यक अतिरिक्त पहचान डेटा न माँगें।

## 7. Retention, Deletion और Backup Lifecycle

डेटा अनिश्चितकाल तक रखना सुरक्षित default नहीं है। Retention Schedule में प्रत्येक श्रेणी के लिए उद्देश्य, अवधि, trigger, अपवाद और deletion तरीका लिखें।

Deletion workflow में इन सभी की जाँच करें:

1. मुख्य database record;
2. object/file storage;
3. search index और vector embeddings;
4. agent memory और conversation summaries;
5. cache और temporary files;
6. application, security और analytics logs;
7. exports, replicas और backups;
8. processor तथा model provider की retained copies।

कुछ backups तुरंत बदलना संभव नहीं होता। ऐसे में backup expiry, restore के बाद deletion replay, legal hold और documented exception जैसी प्रक्रियाएँ तय करें। उपयोगकर्ता को “delete complete” तभी बताएँ जब परिभाषित scope में सत्यापन हुआ हो; अन्यथा “request received”, “in progress” या “partially completed” जैसी सही स्थिति दें।

## 8. AI Agent के विशेष Privacy Risk

AI Agent सामान्य web application से आगे जाकर prompt और context को कई tools में भेज सकता है। मुख्य जोखिम:

- **Prompt leakage:** prompt या context में निजी जानकारी अनधिकृत output में आना।
- **Memory over-collection:** जरूरत से अधिक स्थायी स्मृति रखना।
- **Embedding exposure:** vector database में मौजूद derived data से व्यक्ति की जानकारी उजागर होना।
- **Log leakage:** debug logs या traces में पूरा निजी prompt सुरक्षित न होना।
- **Cross-tenant exposure:** एक ग्राहक का डेटा दूसरे ग्राहक के retrieval या response में आ जाना।
- **Provider retention:** model/API provider द्वारा अनुरोध या output को अपनी नीति के अनुसार रखना।
- **Training reuse:** ग्राहक डेटा को model training या improvement में उपयोग करना, जबकि उद्देश्य/अनुमति स्पष्ट न हो।
- **Indirect disclosure:** tool output, generated report या citations से पहचान योग्य जानकारी उजागर होना।

Mitigations में tenant-scoped retrieval, field-level filtering, output checks, prompt redaction, provider contract review, retention settings, access audit और adversarial privacy testing शामिल हैं।

## 9. Pseudonymisation, Anonymisation और Encryption

**Pseudonymisation:** प्रत्यक्ष पहचानकर्ता को अलग पहचान-चिह्न से बदलना। यदि अतिरिक्त key या अन्य जानकारी से व्यक्ति की पहचान वापस संभव है, तो डेटा अभी भी व्यक्तिगत डेटा हो सकता है।

**Anonymisation:** डेटा को इस प्रकार बदलना कि उचित रूप से उपलब्ध साधनों से व्यक्ति की पहचान संभव न रहे। केवल नाम हटाना पर्याप्त नहीं; rare attributes, combinations और external datasets से पुनःपहचान संभव हो सकती है।

**Encryption:** डेटा को cryptographic key के बिना पढ़ना कठिन बनाना। यह transit और at-rest दोनों में लागू हो सकता है। Encryption स्वयं access governance, retention या वैध उद्देश्य का विकल्प नहीं है।

मुख्य नियंत्रण:

- TLS जैसे सुरक्षित transport;
- storage encryption;
- key separation, rotation और revocation;
- secrets को source code से बाहर रखना;
- role-based और attribute-based access;
- least privilege;
- sensitive fields का selective masking;
- key access तथा decryption का audit।

## 10. Access Control और Multi-Tenant Isolation

AI Agent को केवल उपयोगकर्ता की पहचान जानना पर्याप्त नहीं। हर request पर यह तय होना चाहिए कि उस उपयोगकर्ता को कौन-सा डेटा और कौन-सा tool action उपलब्ध है।

उपाय:

- tenant ID को server-side trusted context से बाँधें;
- client-provided tenant ID पर अकेले भरोसा न करें;
- database query और vector retrieval दोनों में tenant filter लागू करें;
- प्रत्येक tool के लिए अलग न्यूनतम scope दें;
- administrator access को सीमित और auditable रखें;
- background jobs में भी वही authorization लागू करें;
- cross-tenant negative tests चलाएँ।

एक component में access control होने से दूसरे component में स्वतः सुरक्षा नहीं मिलती। Retrieval, export, logs और support tooling की अलग समीक्षा करें।

## 11. Third-Party Processors और Data Transfers

Hosting, analytics, model API, vector database, email और support vendors डेटा processing chain का हिस्सा हो सकते हैं। प्रत्येक vendor के लिए पूछें:

- कौन-सी data categories भेजी जाती हैं?
- किस उद्देश्य से?
- डेटा कहाँ process और store होता है?
- retention और deletion policy क्या है?
- provider data को training/improvement में उपयोग करता है या नहीं?
- subprocessors कौन हैं?
- breach notification और assistance की शर्तें क्या हैं?
- cross-border transfer पर कौन-से नियम लागू हैं?
- ग्राहक या उपयोगकर्ता के अनुरोध पर vendor क्या सहायता देगा?

केवल marketing page या सामान्य सुरक्षा badge से पूरा privacy compliance सिद्ध नहीं होता। लागू contract, technical configuration और वास्तविक data flow को साथ जाँचें।

## 12. Privacy Threat Modelling और DPIA/PIA

Privacy threat model में assets, actors, data flows, trust boundaries, misuse cases और संभावित हानि पहचानें।

उदाहरण के खतरे:

- support कर्मचारी बिना जरूरत account history देख सके;
- गलत tenant filter से दूसरे संगठन का दस्तावेज़ लौट आए;
- deleted user का embedding search में बना रहे;
- vendor log में secret या personal data रह जाए;
- agent गलत व्यक्ति को निजी report भेज दे।

Risk assessment में संभावना, प्रभाव, प्रभावित व्यक्तियों की संख्या, संवेदनशीलता, नियंत्रण और शेष जोखिम दर्ज करें। कुछ कानूनों या उच्च-जोखिम processing में DPIA/PIA जैसे औपचारिक मूल्यांकन आवश्यक हो सकते हैं। NIST Privacy Framework जोखिम-आधारित privacy management के लिए एक स्वैच्छिक ढाँचा देता है; उसका उपयोग अपने आप किसी कानून के अनुपालन की गारंटी नहीं है।

## 13. Data Subject Request (DSR) Workflow

एक व्यवस्थित request workflow इस प्रकार हो सकता है:

1. अनुरोध प्राप्त करें और सुरक्षित case ID दें।
2. अनुरोधकर्ता की पहचान अनुपातिक तरीके से सत्यापित करें।
3. अनुरोध का प्रकार और लागू jurisdiction पहचानें।
4. संबंधित systems और processors में डेटा खोजें।
5. कानूनी अपवाद, retention obligation और third-party rights की समीक्षा करें।
6. अनुमोदित correction, export, restriction या deletion लागू करें।
7. completion evidence और exception दर्ज करें।
8. समय-सीमा के भीतर स्पष्ट उत्तर दें।

Agent स्वयं संवेदनशील deletion या disclosure का अंतिम निर्णय न करे जब तक ऐसा करने का अधिकार, policy और परीक्षणित नियंत्रण स्पष्ट न हों। जटिल या विवादित अनुरोध मानव समीक्षा तक भेजें।

## 14. Privacy Incident और Breach Response

संभावित incident मिलने पर:

- प्रभावित token/session या access path को सीमित करें;
- evidence सुरक्षित रखें और scope पता करें;
- कौन-सा डेटा, किस व्यक्ति और किस system से प्रभावित हुआ, जाँचें;
- processors और internal response owners को सूचित करें;
- लागू कानून और contract के अनुसार notification दायित्व निर्धारित करें;
- सुधार, credential rotation, deletion या recovery लागू करें;
- root cause और corrective action दर्ज करें।

हर incident का अर्थ स्वतः reportable breach नहीं होता; पर निर्णय documented और जिम्मेदार अधिकारी द्वारा होना चाहिए। लागू समय-सीमाएँ jurisdiction-specific हैं।

## 15. Privacy Metrics और Audit Evidence

मापने योग्य संकेतकों के उदाहरण:

- data inventory coverage;
- unclassified data stores की संख्या;
- retention policy से बाहर records;
- deletion requests का समय और सत्यापित completion;
- consent withdrawal propagation success;
- cross-tenant test failures;
- sensitive fields वाले logs का अनुपात;
- third-party processor review coverage;
- privacy incidents और पुनरावृत्ति;
- overdue risk treatment actions।

Metrics को संदर्भ के साथ पढ़ें। “शून्य incident” का अर्थ यह नहीं कि जोखिम शून्य है; detection कमजोर भी हो सकती है। Audit evidence में policy version, data map, access logs, test results, request records, vendor review और approved exceptions शामिल हो सकते हैं—लेकिन public repository में वास्तविक निजी डेटा या secrets प्रकाशित नहीं किए जाने चाहिए।

## 16. व्यावहारिक Privacy Readiness Checklist

- [ ] प्रत्येक डेटा श्रेणी और उद्देश्य सूचीबद्ध है।
- [ ] prompt, memory, logs, embeddings और vendor flows data map में शामिल हैं।
- [ ] केवल आवश्यक fields एकत्र होते हैं।
- [ ] notice और consent flow स्पष्ट तथा versioned हैं।
- [ ] consent withdrawal और preference changes downstream तक पहुँचते हैं।
- [ ] access, correction, deletion और grievance के अनुरोधों का workflow है।
- [ ] retention तथा backup deletion की परिभाषित प्रक्रिया है।
- [ ] encryption, key management और least privilege लागू हैं।
- [ ] tenant isolation के positive और negative tests हैं।
- [ ] provider retention, training use और subprocessors की समीक्षा है।
- [ ] privacy threat model और आवश्यक impact assessment है।
- [ ] incident response और evidence preservation का अभ्यास हुआ है।
- [ ] प्रत्येक दावा परीक्षण, रिकॉर्ड या स्वतंत्र प्रमाण से समर्थित है।

## 17. SRI के संदर्भ में प्रमाण की सीमा

यह भाग AI Agent privacy engineering का शैक्षिक ढाँचा प्रस्तुत करता है। इससे यह प्रमाणित नहीं होता कि SRI के किसी उत्पाद या सेवा में ऊपर दिए गए सभी controls लागू हैं, DPDP/GDPR compliance प्राप्त है, deletion workflow परीक्षणित है, vendor contracts समीक्षा किए गए हैं या कोई privacy certification/independent audit हुआ है।

ऐसा दावा करने के लिए वास्तविक system inventory, लागू configuration, test evidence, contracts, request logs, incident records और स्वतंत्र समीक्षा आवश्यक होगी। जब तक ऐसा प्रमाण उपलब्ध न हो, स्थिति को **NOT VERIFIED** कहना चाहिए।

## 18. निष्कर्ष

विश्वसनीय AI Agent केवल सही उत्तर देने वाला Agent नहीं है। उसे निजी जानकारी का उद्देश्य समझना, कम से कम डेटा लेना, पहुँच सीमित रखना, अवधि पूरी होने पर हटाना, अधिकार अनुरोधों का सम्मान करना और अपनी सीमाएँ स्पष्ट बताना भी आना चाहिए।

Privacy Engineering का मूल प्रश्न है: **क्या यह डेटा लेना आवश्यक है, क्या इसका उपयोग उचित है, क्या व्यक्ति इसे समझ सकता है, और क्या वह अपने अधिकार वास्तव में लागू कर सकता है?**

## आधिकारिक संदर्भ

1. भारत — [Digital Personal Data Protection Act, 2023 (MeitY PDF)](https://www.meity.gov.in/static/uploads/2024/02/Digital-Personal-Data-Protection-Act-2023.pdf)
2. भारत — [Digital Personal Data Protection Rules, 2025 और enforcement timeline (MeitY)](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa?pageTitle=Digital-Personal-Data-Protection-Rules-2025)
3. EU — [General Data Protection Regulation, विशेषकर Article 25](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
4. European Commission — [GDPR के data processing principles](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en)
5. European Commission — [व्यक्तियों के GDPR अधिकार](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en)
6. NIST — [Privacy Framework: Enterprise Risk Management](https://www.nist.gov/publications/nist-privacy-framework-tool-improving-privacy-through-enterprise-risk-management)
7. NIST — [Privacy Framework FAQ और सीमाएँ](https://www.nist.gov/privacy-framework/frequently-asked-questions)

---
*संस्करण: 1.0 | भाग: 191 | स्थिति: नया शैक्षिक लेख; मूल पुराने transcript की पुनर्प्राप्ति नहीं।*
