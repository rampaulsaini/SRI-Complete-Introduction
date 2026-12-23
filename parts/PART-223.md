# भाग 223 — Enterprise Data Governance, Data Quality, Master Data Management, Metadata, Data Lineage एवं Interoperability

![डेटा शासन का ढाँचा: उद्देश्य और जवाबदेही से लेकर गुणवत्ता, साझा उपयोग, सुरक्षा और मापन तक](../assets/diagrams/part-223-enterprise-data-governance-quality.svg)

## 1. डेटा शासन क्यों आवश्यक है?

किसी संगठन के पास बहुत-सा डेटा होना और उस डेटा पर भरोसा कर पाना दो अलग बातें हैं। एक ही ग्राहक का नाम अलग-अलग प्रणालियों में अलग लिखा हो, बिक्री रिपोर्ट में दोहरी प्रविष्टियाँ हों, किसी संख्या की परिभाषा अस्पष्ट हो या यह मालूम न हो कि डेटा किसने बदला—तो निर्णय गलत हो सकते हैं।

**Enterprise Data Governance (EDG)** वह व्यवस्था है जिसके द्वारा संगठन डेटा के उपयोग, जिम्मेदारी, गुणवत्ता, पहुँच, सुरक्षा, साझाकरण और जीवनचक्र के बारे में नियम तथा निर्णय-अधिकार तय करता है।

डेटा शासन केवल IT विभाग का काम नहीं है। इसमें business owners, data stewards, technology, security, privacy, legal, operations और data users की साझा जिम्मेदारी होती है।

DAMA International डेटा प्रबंधन को डेटा परिसंपत्तियों के मूल्य को विकसित करने, नियंत्रित करने, सुरक्षित रखने और बढ़ाने वाली योजनाओं, नीतियों और प्रथाओं के रूप में देखता है। DAMA-DMBOK एक संदर्भ ढाँचा है, कोई कानून या हर संगठन पर लागू होने वाला एक ही अनिवार्य तरीका नहीं। [संदर्भ 1 और 2]

## 2. Data Governance और Data Management में अंतर

दोनों जुड़े हैं, पर समान नहीं:

- **Data Governance:** कौन निर्णय लेगा? कौन उत्तरदायी होगा? कौन-से नियम, मानक और नियंत्रण लागू होंगे?
- **Data Management:** उन नियमों के अनुसार डेटा को कैसे बनाया, संग्रहित, एकीकृत, सुरक्षित, उपयोग और नष्ट किया जाएगा?
- **Data Architecture:** डेटा की संरचना, प्रवाह, प्रणालियों और संबंधों का डिजाइन।
- **Data Operations:** रोजमर्रा के डेटा कार्य—लोडिंग, backup, monitoring, access, incident और maintenance।
- **Data Stewardship:** डेटा की परिभाषा, गुणवत्ता और उचित उपयोग की निगरानी करने वाली जिम्मेदारी।

सरल उदाहरण: ग्राहक का पता किस प्रारूप में होगा और उसका आधिकारिक स्रोत कौन होगा—यह शासन का निर्णय है। उस पते को systems में validate, store और sync करना data management/engineering का कार्य है।

## 3. Data Governance के मूल उद्देश्य

1. डेटा का अर्थ और परिभाषा स्पष्ट रखना।
2. सही डेटा के लिए accountable owner तय करना।
3. डेटा की गुणवत्ता मापना और सुधारना।
4. सुरक्षित तथा वैध access सुनिश्चित करना।
5. जरूरत के अनुसार systems के बीच data sharing संभव बनाना।
6. डेटा का स्रोत, परिवर्तन और उपयोग समझने योग्य रखना।
7. privacy, security, retention और deletion की जिम्मेदारी निभाना।
8. निर्णयों और रिपोर्टों को पुनः जाँचने योग्य बनाना।
9. डेटा से मिलने वाले वास्तविक लाभ को मापना।

शासन का उद्देश्य हर डेटा को केंद्रीकृत कर देना नहीं है। कई स्थितियों में federated व्यवस्था अधिक उपयुक्त होती है—अलग-अलग विभाग अपने डेटा की जिम्मेदारी रखते हैं, पर साझा परिभाषाओं और नियमों का पालन करते हैं।

## 4. संगठनात्मक शासन संरचना

एक व्यावहारिक संरचना में निम्न भूमिकाएँ हो सकती हैं:

| भूमिका | प्रमुख जिम्मेदारी |
|---|---|
| Executive Sponsor | रणनीतिक समर्थन, संसाधन और बाधा-निवारण |
| Data Governance Council | नीतियाँ, मानक, विवाद और प्राथमिकताएँ |
| Data Owner | किसी data domain के लिए अंतिम business जवाबदेही |
| Data Steward | परिभाषा, गुणवत्ता नियम, issue tracking |
| Data Custodian | तकनीकी संग्रहण, backup, access और संचालन |
| Data Architect | data models, integration और architecture |
| Security/Privacy Lead | जोखिम, access, privacy और controls |
| Data Consumer | डेटा का उचित उद्देश्य से उपयोग और त्रुटि रिपोर्ट |

एक व्यक्ति कई भूमिकाएँ निभा सकता है, खासकर छोटे संगठन में; पर जिम्मेदारियाँ और अधिकार लिखित होने चाहिए। “टीम जिम्मेदार है” कह देना पर्याप्त नहीं—किस व्यक्ति/भूमिका के पास निर्णय का अधिकार है, यह स्पष्ट होना चाहिए।

## 5. Data Domains और Data Ownership

डेटा को business domains में बाँटना उपयोगी है, जैसे:

- Customer / Party
- Product / Service
- Supplier / Vendor
- Employee / Workforce
- Finance / Transaction
- Location / Asset
- Reference / Classification

हर domain के लिए owner, steward, authoritative source, data consumers, sensitivity, quality rules और retention requirements तय करें।

Ownership का अर्थ व्यक्ति डेटा का निजी मालिक है, ऐसा नहीं। इसका अर्थ संगठन की ओर से जिम्मेदारी और निर्णय-अधिकार है। व्यक्तिगत डेटा पर लागू कानूनी अधिकार और संगठन की जिम्मेदारियाँ अलग से लागू रहती हैं।

## 6. Data Quality: गुणवत्ता के आयाम

डेटा गुणवत्ता का अर्थ केवल “सही दिखना” नहीं। उपयोग के उद्देश्य के अनुसार कई आयाम जाँचे जाते हैं:

- **Accuracy:** डेटा वास्तविकता को सही दर्शाता है?
- **Completeness:** आवश्यक fields उपलब्ध हैं?
- **Validity:** मान्य format, range और business rules पूरे हैं?
- **Consistency:** अलग प्रणालियों/रिकॉर्ड में विरोधाभास तो नहीं?
- **Timeliness:** डेटा निर्णय के लिए पर्याप्त नया है?
- **Uniqueness:** duplicate records तो नहीं?
- **Integrity:** संबंध और constraints सही हैं?
- **Relevance:** डेटा उपयोगकर्ता के उद्देश्य के लिए उपयुक्त है?

उदाहरण: फोन नंबर का format सही होना accuracy का प्रमाण नहीं। वह format valid हो सकता है, लेकिन नंबर गलत व्यक्ति का भी हो सकता है।

OECD के G7 AI Toolkit में data quality के संदर्भ में consistency, relevance, reliability और timeliness जैसे पहलुओं पर जोर दिया गया है। डेटा गुणवत्ता को AI या analytics के लिए भी आधारभूत समझना चाहिए। [संदर्भ 3]

## 7. Data Quality Rules और Scorecards

हर महत्वपूर्ण field या dataset के लिए नियम स्पष्ट लिखें:

- field का नाम और अर्थ;
- स्वीकार्य values या range;
- mandatory/optional स्थिति;
- validation formula;
- exception किसे भेजना है;
- सुधार की समय-सीमा;
- rule का owner;
- test frequency और evidence location।

एक सामान्य quality score का उदाहरण:

[
Quality Rate = \frac{Passed\ Validations}{Total\ Applicable\ Validations}\times 100
]

यह केवल उदाहरण है। सभी नियमों को समान वजन देना हमेशा उचित नहीं। Critical fields के लिए अलग threshold और severity रखें। अनुपलब्ध डेटा को चुपचाप denominator से हटाने के बजाय exclusion rule प्रकाशित करें।

Quality score अकेले पूरी गुणवत्ता नहीं बताता। कुछ गंभीर गलतियाँ छोटी संख्या में हों, फिर भी बड़ा नुकसान कर सकती हैं। इसलिए error severity, business impact और trend भी मापें।

## 8. Master Data Management (MDM)

Master Data वह साझा business entities का डेटा है जिसका उपयोग कई प्रणालियाँ करती हैं—जैसे ग्राहक, उत्पाद, supplier, कर्मचारी या स्थान।

**Master Data Management** का उद्देश्य इन entities की परिभाषा, पहचान, मिलान, survivorship और वितरण को नियंत्रित करना है।

उदाहरण: एक ग्राहक CRM, billing और support systems में तीन अलग IDs से दर्ज हो सकता है। MDM प्रक्रिया तय करती है कि ये रिकॉर्ड एक ही व्यक्ति/संस्था से संबंधित हैं या नहीं और कौन-सा attribute किस स्रोत से authoritative होगा।

MDM में सामान्य कार्य:

1. Domain और scope चुनना।
2. पहचानकर्ता (identifier) तय करना।
3. duplicate detection और matching rules बनाना।
4. conflicting attributes के लिए survivorship rules तय करना।
5. golden record या linked master view बनाना।
6. source systems को updates वितरित करना।
7. corrections, audit और stewardship workflow रखना।

**Golden record** का अर्थ हर field में एक ही स्रोत हमेशा सही है, ऐसा नहीं। अलग attributes के लिए अलग authoritative sources हो सकते हैं। निर्णय नियम और audit trail के साथ होना चाहिए।

## 9. Reference Data और Code Sets

Reference Data वर्गीकरण और मानकीकृत मानों का समूह है—जैसे country codes, currency codes, product categories, status values और tax classifications।

गलत या असंगत code sets रिपोर्टिंग और integration बिगाड़ सकते हैं। इसलिए:

- code का अर्थ और owner दर्ज करें;
- मान्य सूची तथा version रखें;
- deprecated values की migration नीति तय करें;
- नए codes की approval प्रक्रिया रखें;
- अलग प्रणालियों में mapping प्रकाशित करें।

किसी external standard को अपनाने से पहले उसके version, licensing और लागू क्षेत्र की पुष्टि करें।

## 10. Metadata Management और Data Catalog

Metadata का सरल अर्थ है “डेटा के बारे में डेटा”। उदाहरण: dataset का नाम, उद्देश्य, owner, schema, update frequency, source, classification और retention।

Metadata के उपयोग:

- dataset खोजने में मदद;
- business शब्दों की एकसमान परिभाषा;
- data lineage समझना;
- access और risk review;
- data quality monitoring;
- dataset का पुनः उपयोग।

**Business Glossary** में business terms की स्वीकृत परिभाषाएँ रहती हैं। **Data Catalog** में datasets और उनसे जुड़ा metadata खोजने योग्य रूप में रखा जाता है। दोनों संबंधित हैं, लेकिन एक ही वस्तु नहीं।

Catalog में हर उपलब्ध dataset को भरोसेमंद या उपयोग योग्य न मानें। certification/status, last refresh, known issues और owner प्रदर्शित करें।

## 11. Data Lineage और Provenance

Data Lineage बताता है कि डेटा कहाँ से आया, किन प्रणालियों/नियमों से गुजरा, कैसे बदला और कहाँ उपयोग हुआ।

उदाहरण:

Source invoice → ingestion → validation → transformation → finance warehouse → monthly report.

Lineage के लाभ:

- रिपोर्ट में असामान्य संख्या का स्रोत ढूँढना;
- किसी field के बदलने पर downstream प्रभाव जानना;
- audit और impact analysis;
- migration और incident investigation;
- AI/analytics में input provenance समझना।

**Provenance** किसी डेटा वस्तु की उत्पत्ति और उसके इतिहास का प्रमाण/विवरण है। Lineage तकनीकी प्रवाह दिखा सकता है; provenance में स्रोत, समय, जिम्मेदार पक्ष और परिवर्तन की जानकारी भी शामिल हो सकती है।

Lineage diagram तभी उपयोगी है जब वास्तविक pipelines और systems से सत्यापित हो। केवल हाथ से बनाया चित्र automated lineage का प्रमाण नहीं है।

## 12. Data Architecture और Data Modeling

Data Architecture डेटा के संगठन, प्रवाह, storage और उपयोग का समग्र डिजाइन है। Data Modeling entities, attributes, relationships और constraints को स्पष्ट करता है।

मुख्य मॉडल:

- **Conceptual Model:** business entities और उनके संबंधों का उच्च-स्तरीय दृश्य।
- **Logical Model:** attributes, keys, relationships और rules का तकनीकी रूप से स्वतंत्र विवरण।
- **Physical Model:** चुने हुए database/platform में वास्तविक tables, columns, indexes और constraints।

सही मॉडल business भाषा और तकनीकी संरचना को जोड़ता है। अनावश्यक जटिलता, duplicate sources और अस्पष्ट definitions से बचें।

## 13. Data Integration और Interoperability

Integration का अर्थ प्रणालियों के बीच डेटा का आदान-प्रदान या संयोजन है। Interoperability का अर्थ प्रणालियाँ डेटा का अर्थ समझते हुए विश्वसनीय तरीके से साथ काम कर सकें।

सामान्य तरीके:

- API-based exchange;
- event/message streaming;
- batch ETL/ELT;
- file exchange;
- shared reference/master data;
- federated query या data virtualization।

Integration में schema, semantics, identity, authorization, error handling, retries, idempotency, versioning और monitoring पर ध्यान दें।

केवल दो APIs जुड़ जाने से semantic interoperability सुनिश्चित नहीं होती। यदि दोनों systems “active customer” का अलग अर्थ लेते हैं, तो data exchange के बावजूद गलत परिणाम मिल सकते हैं।

## 14. Data Sharing: अधिकार, उद्देश्य और सुरक्षा

डेटा साझा करने से पहले तय करें:

1. किस उद्देश्य के लिए?
2. किस वैध अधिकार/आधार पर?
3. कौन-सा न्यूनतम डेटा आवश्यक है?
4. कौन प्राप्त करेगा और किस भूमिका में?
5. किस अवधि तक उपयोग/संग्रह होगा?
6. आगे साझा करने की अनुमति है या नहीं?
7. सुरक्षा और audit कैसे होंगे?
8. त्रुटि, breach या विवाद पर कौन कार्रवाई करेगा?

Data Sharing Agreement में उद्देश्य, dataset, roles, permitted use, retention, security, quality, incident notification, audit, termination और deletion/return जैसे विषय शामिल हो सकते हैं। कानूनी सलाह और लागू कानून का पालन आवश्यकतानुसार लें।

OECD के अनुसार प्रभावी data governance trusted sharing, interoperability, stewardship और जवाबदेही को सहारा देता है; संवेदनशील डेटा का अनावश्यक केंद्रीकरण जरूरी नहीं। [संदर्भ 4]

## 15. Data Security और Privacy

डेटा को sensitivity और risk के अनुसार वर्गीकृत करें, उदाहरण:

- Public
- Internal
- Confidential
- Restricted / Highly Sensitive

यह illustrative classification है; हर संस्था अपनी नीति और कानून के अनुसार वर्ग तय करे।

नियंत्रणों में शामिल हो सकते हैं:

- least-privilege access;
- role/attribute-based access control;
- encryption at rest/in transit;
- key management;
- audit logs और access review;
- masking/tokenization;
- secure backup और recovery;
- retention/deletion controls;
- incident response।

सिर्फ “डेटा encrypted है” कहने से privacy या security पूरी नहीं होती। उद्देश्य-सीमा, वैध उपयोग, access governance, human process और operational monitoring भी आवश्यक हैं।

## 16. Data Lifecycle Management

डेटा का जीवनचक्र सामान्यतः इन अवस्थाओं से गुजरता है:

1. Create / Collect
2. Validate / Classify
3. Store / Protect
4. Use / Share
5. Archive / Retain
6. Dispose / Delete

हर चरण में owner, access, quality, retention और evidence स्पष्ट हों। डेटा को हमेशा रखना सुरक्षित विकल्प नहीं—अनावश्यक संग्रह जोखिम और लागत बढ़ा सकता है। दूसरी ओर, कानूनी या व्यावसायिक दायित्व के दौरान डेटा समय से पहले हटाना भी गलत हो सकता है।

Retention schedule और deletion process लागू कानून, contract, litigation hold और operational needs के अनुसार निर्धारित करें।

## 17. Data Governance Council और नीति-निर्माण

Governance Council को केवल बैठक करने वाली समिति न बनाएं। उसके पास स्पष्ट charter और निर्णय-सीमा हो:

- policy approval;
- data owner नियुक्ति;
- standards और definitions;
- quality issue escalation;
- cross-domain conflict resolution;
- access/sharing principles;
- investment priorities;
- exception approval;
- performance review।

बैठक के निर्णय, owner, due date और evidence दर्ज करें। Council को रोजमर्रा के technical tickets में उलझाने के बजाय उच्च-प्रभाव वाले निर्णयों पर ध्यान देना चाहिए।

## 18. Data Governance Maturity

परिपक्वता का आकलन कई स्तरों पर किया जा सकता है:

| स्तर | सामान्य लक्षण |
|---|---|
| प्रारंभिक | अनौपचारिक, व्यक्ति-निर्भर काम |
| दोहराने योग्य | कुछ लिखित नियम और जिम्मेदारियाँ |
| परिभाषित | स्वीकृत policies, roles और standards |
| मापा हुआ | quality metrics, controls और नियमित review |
| अनुकूलनीय | evidence के आधार पर निरंतर सुधार |

यह एक सरल शिक्षण मॉडल है, कोई आधिकारिक certification scale नहीं। संगठन अपने क्षेत्र के अनुकूल maturity model बना सकता है। केवल policy दस्तावेज़ होना उच्च maturity सिद्ध नहीं करता—नियमों का व्यवहार में पालन और परिणाम भी जाँचना चाहिए।

## 19. Data Governance Metrics

उपयोगी संकेतक:

- critical data elements की ownership coverage;
- approved definitions वाले key terms का प्रतिशत;
- data quality rule pass rate;
- duplicate master records;
- unresolved quality issues और उनकी उम्र;
- lineage coverage for critical reports;
- metadata completeness;
- access review completion;
- unauthorized access incidents;
- data sharing request turnaround;
- retention exceptions;
- downstream report corrections।

हर metric के साथ formula, source, scope, period, owner और exclusions दर्ज करें। केवल dashboard में रंगीन score दिखाना शासन का प्रमाण नहीं है।

## 20. AI और Analytics के लिए Data Governance

AI/analytics के परिणाम input data की गुणवत्ता, प्रतिनिधित्व, वैधता और संदर्भ पर निर्भर करते हैं।

AI use case में जाँचें:

- training/evaluation data का source और अधिकार;
- personal/sensitive data का उचित उपयोग;
- label quality और known bias;
- missingness और representation gaps;
- data leakage;
- dataset versioning;
- lineage और reproducibility;
- access controls;
- retention और deletion;
- model output के आधार पर निर्णय की जवाबदेही।

AI model का अच्छा benchmark score अकेले डेटा governance, fairness, privacy या वास्तविक उपयोग-सुरक्षा का प्रमाण नहीं है।

## 21. Data Governance लागू करने का चरणबद्ध तरीका

छोटे और बड़े दोनों संगठनों के लिए अनुपातिक क्रम:

1. एक महत्वपूर्ण business problem और data domain चुनें।
2. dataset inventory और owners पहचानें।
3. business glossary में प्रमुख शब्द परिभाषित करें।
4. critical data elements और quality rules तय करें।
5. data classification, access और retention जाँचें।
6. lineage तथा integration dependencies दर्ज करें।
7. issues के लिए steward workflow बनाएं।
8. quality baseline और metrics मापें।
9. सीमित दायरे में सुधार लागू करें।
10. परिणाम और लागत की समीक्षा कर अगला domain चुनें।

पहले दिन से पूरे संगठन का विशाल data governance program शुरू करना आवश्यक नहीं। छोटा, मापने योग्य और उच्च-मूल्य वाला क्षेत्र चुनना अधिक व्यावहारिक हो सकता है।

## 22. सामान्य गलतियाँ

- Data Governance को केवल IT project समझना।
- Owner और steward में अंतर न करना।
- अस्पष्ट business definitions रखना।
- सभी डेटा को एक केंद्रीय database में जमा करना।
- quality score को accuracy का पूर्ण प्रमाण मानना।
- metadata को बिना owner और refresh के छोड़ देना।
- data sharing में purpose और retention भूलना।
- lineage diagram को वास्तविक system evidence मान लेना।
- duplicate removal में गलत records merge कर देना।
- हर domain पर एक ही control लागू करना, बिना risk assessment।
- policies बनाकर adoption और exceptions न मापना।
- AI/analytics को बिना data provenance और quality review चलाना।

## 23. व्यावहारिक दस्तावेज़ और Registers

| दस्तावेज़ | न्यूनतम सामग्री |
|---|---|
| Data Governance Charter | उद्देश्य, scope, authority, council |
| Data Domain Register | domain, owner, steward, systems |
| Business Glossary | term, definition, owner, status |
| Data Inventory/Catalog | dataset, source, classification, refresh |
| Critical Data Elements | field, importance, rule, owner |
| Data Quality Rulebook | formula, threshold, exceptions, tests |
| Master Data Policy | identifiers, matching, survivorship |
| Metadata Standard | required metadata, naming, version |
| Data Lineage Register | source, transformations, destination |
| Data Sharing Register | purpose, recipient, authority, expiry |
| Access Review Register | role, access, approval, review date |
| Retention Schedule | record type, duration, disposal rule |
| Data Issue Log | issue, severity, owner, due date, closure proof |
| Governance Metrics | formula, source, target, trend |

हर दस्तावेज़ में version, date, owner, approval status और evidence location रखें। Credentials, private keys या वास्तविक personal data को सार्वजनिक registers में न रखें।

## 24. SRI संदर्भ में प्रमाण की सीमा

यह भाग Enterprise Data Governance, Data Quality, MDM, Metadata, Lineage और Interoperability के शैक्षिक सिद्धांत प्रस्तुत करता है। यह प्रमाणित नहीं करता कि SRI ने कोई approved enterprise data governance policy, appointed data owners, verified data catalog, quality scorecard, master data system, complete lineage, compliant data sharing या operational governance council स्थापित किया है।

ऐसे किसी वास्तविक दावे के लिए स्वीकृत नीति, वास्तविक data inventory, जिम्मेदार owner, system evidence, परीक्षण, access/retention controls और जहाँ आवश्यक हो स्वतंत्र समीक्षा चाहिए। इस लेख या इसके चित्र को operational capability, legal compliance, certification या customer-ready product का प्रमाण न माना जाए।

यह नया शैक्षिक लेख है; किसी पुराने भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं।

## संदर्भ

1. DAMA International, [DAMA Data Management Body of Knowledge (DAMA-DMBOK)](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/) — डेटा प्रबंधन के ज्ञान-क्षेत्र और संदर्भ ढाँचा।
2. DAMA International, [What is Data Management?](https://dama.org/about-dama/what-is-data-management/) — data governance, quality, security, architecture, metadata और interoperability के क्षेत्र।
3. OECD/UNESCO, [G7 Toolkit for Artificial Intelligence in the Public Sector](https://www.oecd.org/content/dam/oecd/en/publications/reports/2024/10/g7-toolkit-for-artificial-intelligence-in-the-public-sector_f93fb9fb/421c1244-en.pdf) — dataset consistency, relevance, reliability और timeliness।
4. OECD, [Strengthening digital public infrastructure and data governance — Digital Government Outlook 2026](https://www.oecd.org/en/publications/digital-government-outlook_0496b2bc-en/full-report/strengthening-digital-public-infrastructure-and-data-governance_2c7323c7.html) — data governance, metadata, inventories, quality और data sharing।
5. NSW Government, [Data Governance Toolkit — Introduction](https://data.nsw.gov.au/data-capability/data-governance-toolkit/module-1-introduction-to-data-governance) — शासन, जवाबदेही और संगठनात्मक भूमिकाएँ।
6. OECD, [The Path to Becoming a Data-Driven Public Sector](https://www.oecd.org/en/publications/the-path-to-becoming-a-data-driven-public-sector_059814a7-en.html) — data governance, architecture, interoperability और public value।
