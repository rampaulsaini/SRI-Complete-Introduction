# भाग 210 — AI Agent Data Quality, Validation, Governance, Lineage एवं Trustworthy Data Operations

![AI Agent Data Trust Framework: नियम, जाँच, वंशावली और प्रमाण](../assets/diagrams/part-210-data-quality-governance-lineage-trust.svg)

## 1. डेटा की गुणवत्ता का वास्तविक अर्थ

किसी dataset में बहुत सारे records होना उसकी गुणवत्ता का प्रमाण नहीं है। डेटा तभी उपयोगी है जब वह अपने निर्धारित उद्देश्य के लिए पर्याप्त रूप से सही, पूर्ण, सुसंगत, समयोचित, समझने योग्य और पहुँच योग्य हो।

**Data Quality (डेटा गुणवत्ता)** का अर्थ है—किसी उपयोग के लिए डेटा कितना उपयुक्त है। एक ही dataset किसी सामान्य trend analysis के लिए पर्याप्त हो सकता है, लेकिन भुगतान मिलान, चिकित्सा निर्णय या कानूनी रिपोर्ट के लिए अपर्याप्त हो सकता है। इसलिए गुणवत्ता का मूल्यांकन उपयोग और जोखिम के संदर्भ में होना चाहिए।

UK Government Data Quality Framework छह सामान्य आयाम बताता है: accuracy, completeness, consistency, timeliness, validity और uniqueness। अन्य ढाँचे अतिरिक्त आयाम जोड़ सकते हैं; कोई एक सूची हर क्षेत्र के लिए अंतिम नहीं है। [UK Government Data Quality Framework](https://www.gov.uk/government/publications/the-government-data-quality-framework/the-government-data-quality-framework) · [Canada.ca Data Quality Guidance](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/information-management/guidance-data-quality.html)

## 2. डेटा गुणवत्ता के प्रमुख आयाम

| आयाम | सरल अर्थ | उदाहरण जाँच |
|---|---|---|
| Accuracy — शुद्धता | वास्तविकता से मेल | अधिकृत स्रोत से रकम/पता मिलाना |
| Completeness — पूर्णता | जरूरी रिकॉर्ड और फ़ील्ड मौजूद | अनिवार्य customer_id खाली न हो |
| Validity — वैधता | निर्धारित प्रारूप/सीमा में | तारीख वैध हो, रकम ऋणात्मक न हो जहाँ निषिद्ध |
| Consistency — संगति | अलग जगह विरोधाभास न हो | एक ही invoice की मुद्रा समान |
| Uniqueness — अद्वितीयता | अनुचित duplicate न हों | invoice_id unique हो |
| Timeliness — समयोचितता | जरूरत के समय अद्यतन | दैनिक रिपोर्ट तय समय तक तैयार |
| Relevance — प्रासंगिकता | उद्देश्य से संबंधित | रिपोर्ट में अनावश्यक निजी फ़ील्ड न हों |
| Reliability — विश्वसनीयता | प्रक्रिया और स्रोत पर भरोसा | ज्ञात स्रोत, स्थिर नियम, audit trail |
| Interpretability — अर्थबोध | अर्थ स्पष्ट हो | “revenue” की परिभाषा दस्तावेज़ित |

**महत्त्वपूर्ण अंतर:** पूर्ण dataset गलत हो सकता है; सही रिकॉर्ड वाला dataset अधूरा हो सकता है; नवीनतम डेटा गलत स्रोत से आ सकता है। इसलिए एक ही score से सभी गुणवत्ता समस्याएँ छिप सकती हैं। [ISO/IEC 25024:2015](https://www.iso.org/standard/35749.html) डेटा गुणवत्ता के मापन पर मार्गदर्शन देता है, लेकिन वास्तविक लक्ष्य और सीमा उपयोग-परिस्थिति के अनुसार तय करनी पड़ती है।

## 3. Validation के स्तर

Validation (सत्यापन) एक बार की जाँच नहीं, कई स्तरों पर नियंत्रण है:

1. **Schema validation:** फ़ील्ड, प्रकार, आवश्यक/वैकल्पिक मान।
2. **Format validation:** ईमेल, तारीख, मुद्रा, पहचान संख्या का प्रारूप।
3. **Range validation:** रकम, प्रतिशत, उम्र या मापन की वैध सीमा।
4. **Referential validation:** foreign key या संबंधित रिकॉर्ड मौजूद है?
5. **Business-rule validation:** नियमों के अनुसार स्थिति संभव है?
6. **Cross-source validation:** अलग अधिकृत स्रोतों के बीच अंतर तो नहीं?
7. **Temporal validation:** घटनाओं का समय और क्रम तार्किक है?
8. **Permission validation:** इस व्यक्ति/Agent को यह डेटा देखने का अधिकार है?

उदाहरण: `invoice_total = 0` तकनीकी रूप से वैध संख्या हो सकती है, पर व्यावसायिक संदर्भ में उसे review की आवश्यकता हो सकती है। इसलिए syntax check और business meaning check अलग रखें।

## 4. Data Profiling और Baseline

**Data Profiling** डेटा की वास्तविक संरचना और व्यवहार को समझना है। इसमें शामिल हो सकते हैं:

- कुल rows और columns।
- null/blank मानों का अनुपात।
- distinct values और duplicate keys।
- न्यूनतम, अधिकतम, औसत और वितरण।
- असामान्य/अप्रत्याशित मान।
- तारीखों की सीमा और freshness।
- अलग स्रोतों में unmatched records।

पहले baseline मापें। उदाहरण के लिए यदि किसी फ़ील्ड में पहले 2% null थे और अब 35% हो गए, तो यह संभावित schema या ingestion समस्या है। बिना baseline के अचानक बदलाव पकड़ना कठिन है।

## 5. Quality Rules और Measurable Thresholds

हर नियम को स्पष्ट और परीक्षण योग्य बनाएं। उदाहरण:

- `customer_id` null नहीं होना चाहिए।
- `invoice_id` unique होना चाहिए।
- `currency_code` अनुमत सूची में होना चाहिए।
- `created_at` भविष्य की असंभव तारीख न हो।
- कुल invoice value और line-item total का अंतर तय tolerance में हो।
- स्रोत से अपेक्षित समय में डेटा पहुँचे।

Threshold को मनमाने ढंग से 100% न रखें। कुछ स्रोतों में अपूर्णता स्वाभाविक है; कुछ critical fields में एक भी त्रुटि स्वीकार्य नहीं। Threshold का आधार उपयोग, जोखिम, कानूनी आवश्यकता, स्रोत-क्षमता और business impact होना चाहिए।

प्रत्येक नियम के लिए दर्ज करें: rule ID, परिभाषा, dataset/field, owner, गंभीरता, threshold, परीक्षण समय, परिणाम, exception और सुधार की स्थिति।

## 6. Data Quality Tests के प्रकार

- **Unit test:** एक transformation या function का छोटा परीक्षण।
- **Schema test:** संरचना और प्रकार का परीक्षण।
- **Integration test:** स्रोत से गंतव्य तक वास्तविक जोड़ का परीक्षण।
- **Reconciliation test:** source और target totals/IDs का मिलान।
- **Regression test:** बदलाव के बाद पुराने अपेक्षित व्यवहार की पुनः जाँच।
- **Freshness test:** डेटा कितना नया है।
- **Anomaly detection:** ऐतिहासिक व्यवहार से असामान्य विचलन।
- **Human review:** उच्च जोखिम वाले अपवाद पर सक्षम व्यक्ति की समीक्षा।

Automated test मानवीय निर्णय का विकल्प नहीं। संदिग्ध या विवादित डेटा को स्पष्ट रूप से quarantine/review queue में भेजना चाहिए, न कि चुपचाप सुधार देना चाहिए।

## 7. Data Governance: नियम, भूमिका और अधिकार

**Data Governance** वह व्यवस्था है जो तय करती है कि डेटा का स्वामित्व किसके पास है, उसका उपयोग किस उद्देश्य से हो सकता है, गुणवत्ता कौन देखेगा, बदलाव कौन मंजूर करेगा और समस्या पर जवाबदेही किसकी होगी।

मुख्य भूमिकाएँ:

- **Data Owner:** व्यावसायिक उपयोग और जोखिम के लिए उत्तरदायी।
- **Data Steward:** परिभाषाएँ, गुणवत्ता नियम और metadata संभालता है।
- **Data Custodian/Operator:** तकनीकी भंडारण, access और backup चलाता है।
- **Data Producer:** डेटा बनाता या उपलब्ध कराता है।
- **Data Consumer:** स्वीकृत उद्देश्य के लिए डेटा उपयोग करता है।
- **Privacy/Security Reviewer:** गोपनीयता, सुरक्षा और अनुमति की समीक्षा करता है।

एक व्यक्ति कई भूमिकाएँ निभा सकता है, लेकिन जिम्मेदारी स्पष्ट लिखी हो। “सबकी जिम्मेदारी” अक्सर व्यवहार में किसी की जिम्मेदारी नहीं बनती।

## 8. Data Classification और Access Control

डेटा को उसकी संवेदनशीलता और प्रभाव के अनुसार वर्गीकृत करें, जैसे:

- Public
- Internal
- Confidential
- Restricted / Highly Sensitive

वर्गीकरण का नाम संस्था अपनी नीति के अनुसार तय करे। इसके बाद access नियम लागू करें:

1. Least privilege—केवल आवश्यक अधिकार।
2. Role-based या attribute-based access।
3. Tenant/customer isolation।
4. Sensitive fields का masking/tokenization।
5. Credentials और secrets का सुरक्षित प्रबंधन।
6. Access review और समय पर revocation।
7. Logs में secrets/व्यक्तिगत डेटा न लिखना।

किसी AI Agent को पूरा dataset देना आवश्यक नहीं। प्रश्न के उद्देश्य के अनुरूप सीमित fields और authorized rows/documents ही उपलब्ध हों।

## 9. Consent, Purpose Limitation और Retention

डेटा उपलब्ध होना अपने आप हर उपयोग की अनुमति नहीं है। उपयोग से पहले उद्देश्य, वैध आधार/सहमति जहाँ लागू हो, स्रोत की शर्तें, साझा करने की अनुमति और retention अवधि जाँचें।

**Purpose limitation:** जिस उद्देश्य के लिए डेटा लिया गया, उससे असंबंधित उपयोग न करें।  
**Data minimization:** जितना जरूरी है उतना ही रखें।  
**Retention:** निर्धारित अवधि के बाद सुरक्षित हटाने या archive करने की नीति।  
**Deletion propagation:** मूल डेटा हटने पर संबंधित replicas, derived tables, caches और search/vector indexes में भी लागू प्रक्रिया।

Backup में deletion तुरंत संभव न हो तो backup expiry, restore के बाद deletion replay और कानूनी retention अपवाद स्पष्ट लिखें।

## 10. Metadata, Catalog और Business Glossary

**Metadata** डेटा के बारे में जानकारी है—नाम, परिभाषा, मालिक, स्रोत, schema, sensitivity, refresh समय, version और उपयोग की शर्तें।

**Data Catalog** dataset खोजने और उसका संदर्भ समझने का साधन है। **Business Glossary** व्यावसायिक शब्दों की साझा परिभाषा देता है। उदाहरण: “Settled Revenue” और “Booked Revenue” एक ही बात नहीं; उनकी परिभाषा और गणना अलग हो सकती है।

प्रत्येक महत्वपूर्ण dataset के लिए कम-से-कम ये दर्ज हों:
- नाम और स्पष्ट विवरण।
- मालिक/steward।
- authoritative source।
- schema और version।
- refresh/freshness अपेक्षा।
- quality rules और आखिरी परिणाम।
- classification और access policy।
- downstream उपयोग।
- retention और deletion नियम।

## 11. Data Lineage और Provenance

**Data Lineage** दिखाता है कि डेटा किन स्रोतों से आया, किन jobs/transformations से गुज़रा और किन outputs में पहुँचा। **Provenance** स्रोत और निर्माण/संग्रह के इतिहास का प्रमाण-संदर्भ देता है। दोनों संबंधित हैं, लेकिन हर बार समानार्थी नहीं।

उदाहरण: रिपोर्ट में ₹50,000 की बिक्री दिखाई गई। Lineage यह बताए कि कौन-सी source tables और transformation ने उस मान को बनाया। Provenance रिकॉर्ड यह बताए कि मूल transaction किस प्रमाणित स्रोत से आया और किस version पर आधारित था।

OpenLineage एक खुला metadata model देता है जिसमें Job, Run और Dataset की पहचान और उनके संबंध दर्ज किए जा सकते हैं। [OpenLineage Specification](https://openlineage.io/docs/spec/) · [OpenLineage Facets](https://openlineage.io/docs/spec/facets/)

Lineage के स्तर:
- Dataset-level: कौन-सा dataset किससे बना।
- Table/view-level: कौन-सी तालिका किस स्रोत पर निर्भर।
- Column-level: किसी field का स्रोत और transformation।
- Run-level: किसी विशेष execution में कौन-सा input/output उपयोग हुआ।

Lineage तभी उपयोगी है जब वह वास्तविक execution से जुड़ा, अद्यतन और सही हो। हाथ से बनाई पुरानी diagram को वास्तविक lineage प्रमाण न मानें।

## 12. Data Observability और Alerting

Data Observability डेटा संचालन की स्थिति देखने की व्यवस्था है। यह केवल server up/down नहीं देखती, बल्कि डेटा की freshness, volume, distribution, schema और lineage में असामान्य बदलाव भी पकड़ती है।

मूल संकेतक:
- **Freshness:** आखिरी सफल update कब?
- **Volume:** अपेक्षित मात्रा से कितना अंतर?
- **Distribution:** values का वितरण बदला?
- **Schema:** अनपेक्षित field/type परिवर्तन?
- **Lineage:** upstream failure से कौन प्रभावित?
- **Quality:** कितने नियम सफल/असफल?
- **Cost/Performance:** संसाधन उपयोग और processing समय।

Alert में dataset, प्रभावित उपयोग, severity, पहली घटना का समय, evidence और owner शामिल हों। केवल “pipeline failed” लिखना पर्याप्त नहीं।

## 13. AI/ML और Agent के लिए अतिरिक्त जोखिम

AI प्रणालियों में खराब डेटा कई रूपों में प्रभाव डाल सकता है:

- Training data में गलत labels या असंतुलित प्रतिनिधित्व।
- Retrieval corpus में पुराना या विरोधाभासी दस्तावेज़।
- Prompt injection जैसी दुर्भावनापूर्ण सामग्री।
- Embedding/index का source version से अलग हो जाना।
- Tenant boundary टूटने से दूसरे ग्राहक का दस्तावेज़ मिलना।
- गलत metadata से retrieval filter विफल होना।
- Feedback data में spam या manipulation।
- Evaluation set का training data से अनजाने में मिल जाना।

उपाय:
1. स्रोत और अधिकार की जाँच।
2. दस्तावेज़/record version और ingestion timestamp।
3. content validation तथा suspicious content handling।
4. tenant और document-level access filter।
5. embedding model/version और chunk strategy का रिकॉर्ड।
6. source update/delete पर re-index policy।
7. retrieval quality और citation accuracy का परीक्षण।
8. मानव समीक्षा और incident escalation।

डेटा की गुणवत्ता अच्छी होने से AI output स्वतः सही नहीं हो जाता। Model behavior, retrieval, prompt, tools और user context भी परीक्षण के विषय हैं।

## 14. Risk-Based Quality: हर डेटा को एक जैसा न जाँचें

डेटा की गंभीरता उसके उपयोग से तय होती है:

- **Low impact:** आंतरिक exploratory chart—कुछ अपूर्णता स्वीकार्य हो सकती है।
- **Medium impact:** संचालन रिपोर्ट—स्पष्ट freshness और reconciliation चाहिए।
- **High impact:** भुगतान, ग्राहक अधिकार, कानूनी या सुरक्षा निर्णय—मजबूत source evidence, independent checks और human approval आवश्यक हो सकते हैं।

Risk register में failure mode, likelihood, impact, detection method, preventive control, response owner और residual risk दर्ज करें।

## 15. त्रुटि मिलने पर सुधार प्रक्रिया

1. समस्या का पता लगाएँ और प्रभावित dataset/run की पहचान करें।
2. प्रभावित downstream reports, agents और decisions की सूची बनाएँ।
3. आवश्यकता हो तो डेटा को quarantine करें या संबंधित output रोकें।
4. स्रोत और transformation तक lineage trace करें।
5. मूल कारण का प्रमाण इकट्ठा करें।
6. अधिकृत correction करें; मूल रिकॉर्ड का audit trail रखें।
7. प्रभावित downstream outputs पुनः बनाएं।
8. reconciliation और regression tests चलाएँ।
9. उपयोगकर्ताओं/हितधारकों को प्रभाव और सुधार की सूचना दें।
10. post-incident review में रोकथाम के सुधार दर्ज करें।

गलत डेटा को चुपचाप overwrite करने से समस्या का इतिहास मिट सकता है। सुधार के साथ पुराने मान, कारण, समय और स्वीकृति का रिकॉर्ड रखें जहाँ नीति/कानून अनुमति दे।

## 16. Trustworthy Data का Evidence Pack

किसी dataset या AI input को “verified” कहने से पहले एक प्रमाण-पैक तैयार करें:

| प्रमाण | क्या दिखाना चाहिए |
|---|---|
| Source evidence | स्रोत की पहचान और अनुमति |
| Definition | अर्थ, इकाई और उपयोग का उद्देश्य |
| Schema/version | फ़ील्ड और बदलाव इतिहास |
| Quality report | नियम, sample, परिणाम और exceptions |
| Lineage | स्रोत से output तक संबंध |
| Access review | कौन देख/बदल सकता है |
| Privacy record | उद्देश्य, retention, deletion |
| Run evidence | execution ID, समय, logs |
| Reconciliation | स्रोत और output का मिलान |
| Approval | जिम्मेदार व्यक्ति और निर्णय |

एक green status या एक test pass पूरे evidence pack का विकल्प नहीं है। “Not tested”, “Not available” और “Failed” अलग-अलग स्थितियाँ हैं।

## 17. व्यावहारिक उदाहरण: ग्राहक-ऑर्डर डेटा

मान लें किसी संगठन के पास orders, payments और delivery के अलग records हैं।

- Order source में order ID और amount है।
- Payment source में payment reference और settled status है।
- Delivery source में dispatch/acceptance status है।
- Validation duplicate IDs, missing amount और invalid status पकड़ती है।
- Reconciliation order amount और settled payment का मिलान करती है।
- Lineage बताती है कि revenue report किन स्रोतों और नियमों से बनी।
- Access policy ग्राहक की निजी जानकारी को सीमित करती है।
- AI Agent केवल अधिकृत रिकॉर्ड पढ़कर स्थिति का सार देता है।
- किसी mismatch पर Agent अनुमान से settled घोषित नहीं करता; वह “मिलान लंबित” दिखाता है।

इस उदाहरण में सत्यापन का अर्थ है कि हर दावे के पीछे संबंधित स्रोत और जाँच उपलब्ध हो।

## 18. संचालन जाँच-सूची

- [ ] Dataset का उद्देश्य और उपयोगकर्ता स्पष्ट हैं।
- [ ] Source owner और steward नियुक्त हैं।
- [ ] गुणवत्ता आयाम और मापने योग्य नियम लिखे हैं।
- [ ] Baseline और threshold का आधार दर्ज है।
- [ ] Schema/business validation चलती है।
- [ ] Exceptions quarantine और review में जाते हैं।
- [ ] Source-to-target reconciliation उपलब्ध है।
- [ ] Metadata, glossary और lineage अद्यतन हैं।
- [ ] Access, tenant isolation और privacy लागू हैं।
- [ ] Retention, deletion और backup व्यवहार परखा गया है।
- [ ] Alerts और incident response owner निर्धारित हैं।
- [ ] AI retrieval में permission और version जाँचे जाते हैं।
- [ ] स्वतंत्र समीक्षा और approval evidence सुरक्षित है।

## 19. SRI के संदर्भ में प्रमाण-सीमा

यह भाग data quality, governance, lineage और trustworthy data operations का शैक्षिक ढाँचा प्रस्तुत करता है। इससे यह प्रमाणित नहीं होता कि SRI के किसी database, catalog, AI Agent या pipeline में ये नियंत्रण लागू, चालू, audited या स्वतंत्र रूप से सत्यापित हैं। किसी वास्तविक SRI dataset को verified कहने के लिए उसके स्रोत, अनुमति, परीक्षण परिणाम, lineage, access policy, reconciliation और audit evidence का निरीक्षण आवश्यक होगा।

इस लेख की उपस्थिति स्वयं किसी उत्पाद की गुणवत्ता, ग्राहक डेटा उपयोग की अनुमति, कानूनी अनुपालन, certification, बिक्री-तैयारी या आय का प्रमाण नहीं है।

## 20. निष्कर्ष

विश्वसनीय डेटा केवल साफ-सुथरी spreadsheet नहीं है। वह स्पष्ट अर्थ, प्रमाणित स्रोत, मापने योग्य गुणवत्ता, जिम्मेदार स्वामित्व, नियंत्रित पहुँच, अद्यतन lineage और सुधार योग्य संचालन का संयुक्त परिणाम है। AI Agent को डेटा देने से पहले यह जानना जरूरी है कि डेटा क्या है, कहाँ से आया, किसे दिखाया जा सकता है और गलती होने पर उसे कैसे सुधारा जाएगा।

## आधिकारिक संदर्भ

1. [UK Government Data Quality Framework](https://www.gov.uk/government/publications/the-government-data-quality-framework/the-government-data-quality-framework)
2. [UK Government — Implementing a Data Quality Action Plan](https://www.gov.uk/government/publications/implement-a-data-quality-action-plan/data-quality-action-plan-implementation-guide)
3. [Government of Canada — Guidance on Data Quality](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/information-management/guidance-data-quality.html)
4. [ISO — ISO/IEC 25024:2015, Measurement of Data Quality](https://www.iso.org/standard/35749.html)
5. [OpenLineage — Specification](https://openlineage.io/docs/spec/)
6. [OpenLineage — Facets](https://openlineage.io/docs/spec/facets/)
7. [GOV.UK — Guidelines for Making Government Datasets Ready for AI](https://www.gov.uk/government/publications/making-government-datasets-ready-for-ai/guidelines-and-best-practices-for-making-government-datasets-ready-for-ai)
8. [NIST — Research Data Framework, Version 2.0](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.pdf)
