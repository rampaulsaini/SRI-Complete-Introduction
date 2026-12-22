# भाग 177 — AI डेटा गुणवत्ता, डेटा पाइपलाइन सत्यापन, लेबलिंग शासन एवं मूल्यांकन डेटा प्रबंधन
*(AI Data Quality, Pipeline Validation, Labeling Governance and Evaluation Data Management)*

![AI डेटा गुणवत्ता, पाइपलाइन सत्यापन और लेबलिंग शासन का चित्र](../assets/diagrams/part-177-ai-data-quality-pipeline-labeling-governance.svg)

## भूमिका

AI प्रणाली की गुणवत्ता केवल मॉडल के algorithm या parameters पर निर्भर नहीं करती। जिस डेटा से मॉडल सीखता है, जिस डेटा से उसका परीक्षण होता है और जिस डेटा को उत्पादन में प्राप्त करता है, उसकी गुणवत्ता परिणामों को सीधे प्रभावित करती है। गलत, अधूरा, पक्षपाती, पुराना या अनधिकृत डेटा अच्छे मॉडल को भी अविश्वसनीय बना सकता है।

**डेटा गुणवत्ता (Data Quality)** यह बताती है कि डेटा किसी निश्चित उपयोग के लिए कितना सही, पूर्ण, संगत, समयोचित और उपयुक्त है। **डेटा पाइपलाइन (Data Pipeline)** वह क्रम है जिसमें डेटा प्राप्त, जाँचा, बदला, संग्रहित और आगे भेजा जाता है। **लेबलिंग शासन (Labeling Governance)** यह सुनिश्चित करता है कि डेटा के labels स्पष्ट नियमों, योग्य समीक्षा और दर्ज किए गए निर्णयों के अनुसार बनाए जाएँ।

यह लेख शैक्षिक परिचय है। इससे SRI में किसी सक्रिय AI data pipeline, dataset audit, labeling operation या प्रमाणित data-governance व्यवस्था का दावा नहीं किया जाता।

## 1. AI डेटा जीवनचक्र

AI डेटा सामान्यतः कई चरणों से गुजरता है:

1. उद्देश्य और उपयोग-सीमा तय करना।
2. डेटा स्रोतों की पहचान और अनुमति जाँचना।
3. डेटा संग्रह या ingestion।
4. गुणवत्ता और सुरक्षा जाँच।
5. सफाई, रूपांतरण और annotation।
6. dataset विभाजन और versioning।
7. प्रशिक्षण, validation और evaluation।
8. उपयोग के दौरान निगरानी।
9. retention, archive या सुरक्षित deletion।

हर चरण में जिम्मेदारी, अनुमोदन और प्रमाण दर्ज होना चाहिए। किसी एक चरण में हुई त्रुटि आगे के परिणामों में छिप सकती है।

## 2. डेटा गुणवत्ता के प्रमुख आयाम

- **Accuracy:** रिकॉर्ड वास्तविकता या स्वीकृत स्रोत से मेल खाता है या नहीं।
- **Completeness:** आवश्यक fields और रिकॉर्ड मौजूद हैं या नहीं।
- **Consistency:** अलग प्रणालियों में अर्थ और मान समान हैं या नहीं।
- **Validity:** डेटा निर्धारित format और नियमों का पालन करता है या नहीं।
- **Uniqueness:** अनावश्यक duplicate रिकॉर्ड तो नहीं।
- **Timeliness:** डेटा निर्णय के लिए पर्याप्त नया है या नहीं।
- **Representativeness:** डेटा उपयोग के वास्तविक समूहों और परिस्थितियों को दर्शाता है या नहीं।
- **Traceability:** स्रोत और बदलावों का पता लगाया जा सकता है या नहीं।

गुणवत्ता का अर्थ केवल “साफ डेटा” नहीं। कोई डेटा तकनीकी रूप से साफ हो सकता है, लेकिन उपयोग के उद्देश्य के लिए अनुपयुक्त या पक्षपाती हो सकता है।

## 3. उद्देश्य के अनुसार डेटा उपयुक्तता

डेटा उपयोग करने से पहले पूछें:
- कौन-सा निर्णय या कार्य इससे समर्थित होगा?
- क्या डेटा उस उपयोग के लिए एकत्र किया गया था?
- क्या अनुमति और कानूनी आधार मौजूद हैं?
- क्या डेटा समय, क्षेत्र, भाषा और उपयोगकर्ता समूह के हिसाब से उपयुक्त है?
- क्या महत्वपूर्ण समूह अनुपस्थित हैं?
- क्या डेटा में संवेदनशील जानकारी है?
- क्या उपयोगकर्ता को डेटा के उपयोग के बारे में उचित जानकारी दी गई है?

एक dataset एक काम के लिए उपयुक्त हो सकता है, लेकिन किसी दूसरे उद्देश्य के लिए नहीं। उद्देश्य बदलने पर उपयुक्तता और अनुमति का पुनर्मूल्यांकन करें।

## 4. स्रोत और डेटा provenance

**Data provenance** डेटा के स्रोत, संग्रह, स्वामित्व/अधिकार, रूपांतरण और उपयोग इतिहास को दर्ज करता है।

प्रत्येक स्रोत के लिए उपयोगी रिकॉर्ड:
- स्रोत का नाम और जिम्मेदार पक्ष।
- संग्रह की तारीख और विधि।
- licence, consent या अन्य वैध अनुमति।
- मूल format और schema।
- डेटा में ज्ञात सीमाएँ।
- transformation और filtering का इतिहास।
- dataset में शामिल करने का निर्णय।
- हटाने या सुधार का अनुरोध और उसका निपटान।

वेब से उपलब्ध होना अपने आप पुनःउपयोग का अधिकार नहीं देता। कॉपीराइट, अनुबंध, गोपनीयता और क्षेत्रीय कानूनों का मूल्यांकन आवश्यक है।

## 5. Data Ingestion और प्रारंभिक जाँच

Ingestion वह चरण है जिसमें स्रोत से डेटा पाइपलाइन में प्रवेश करता है। इस चरण में:
- file type और encoding जाँचें।
- schema और required fields सत्यापित करें।
- record count और आकार सीमा देखें।
- malformed या corrupt records अलग करें।
- duplicate पहचानें।
- स्रोत authentication और integrity जाँचें।
- ingestion समय और source version दर्ज करें।

अज्ञात या अविश्वसनीय स्रोत को सीधे trusted dataset में शामिल न करें। quarantine क्षेत्र में रखकर जाँच करना अधिक सुरक्षित हो सकता है।

## 6. Schema और Data Contracts

Schema बताता है कि डेटा में कौन-से fields, types और नियम अपेक्षित हैं। **Data Contract** स्रोत और उपभोक्ता के बीच डेटा संरचना, अर्थ, गुणवत्ता, बदलाव और सेवा अपेक्षाओं का स्पष्ट समझौता है।

उदाहरण के तौर पर contract में field name, type, nullability, allowed values, units, timezone और compatibility नियम शामिल हो सकते हैं।

Schema में बदलाव होने पर पुराने उपभोक्ता टूट सकते हैं। इसलिए versioning, change notice, compatibility test और rollback योजना आवश्यक हैं।

## 7. Missing Values और गलत रिकॉर्ड

Missing value का अर्थ हमेशा शून्य या “लागू नहीं” नहीं होता। यह अलग-अलग कारणों से हो सकती है:
- जानकारी कभी एकत्र नहीं हुई।
- उपयोगकर्ता ने साझा नहीं की।
- स्रोत में त्रुटि थी।
- डेटा हटाया गया।
- field उस रिकॉर्ड पर लागू नहीं होता।

Missingness का कारण समझे बिना values भरना भ्रामक हो सकता है। Imputation की विधि, assumptions और प्रभाव दर्ज करें। गंभीर मामलों में रिकॉर्ड को अलग रखना या उस उपयोग से बाहर करना अधिक उचित हो सकता है।

## 8. Duplicate और Entity Resolution

Duplicate records आँकड़ों और प्रशिक्षण को असंतुलित कर सकते हैं। लेकिन समान दिखने वाले दो रिकॉर्ड जरूरी नहीं कि एक ही व्यक्ति, संस्था या घटना हों।

Deduplication नियम में:
- exact match और fuzzy match का अंतर।
- normalization के नियम।
- false merge और false split का जोखिम।
- पहचानकर्ता की गोपनीयता।
- merge decision का audit trail।

व्यक्तियों के रिकॉर्ड जोड़ते समय विशेष सावधानी आवश्यक है। गलत पहचान किसी व्यक्ति को नुकसान पहुँचा सकती है।

## 9. Data Cleaning और Transformation

Data cleaning में format सुधार, invalid values की पहचान, normalization और त्रुटिपूर्ण रिकॉर्ड का प्रबंधन शामिल हो सकता है।

हर transformation के लिए दर्ज करें:
- input और output schema।
- लागू नियम और code version।
- बदले या हटाए गए records की संख्या।
- अपवाद और error handling।
- reproducibility के लिए environment और dependencies।

मूल स्रोत को सुरक्षित रखना और transformed dataset को अलग version के रूप में बनाना उपयोगी है। चुपचाप मूल डेटा बदलने से audit और पुनरुत्पादन कठिन हो जाता है।

## 10. Labeling और Annotation

Supervised learning में labels मॉडल को बताते हैं कि उदाहरण का अपेक्षित उत्तर क्या है। Annotation में text classification, entity tagging, image boxes, audio transcription, ranking या अन्य निर्णय शामिल हो सकते हैं।

अच्छी labeling प्रक्रिया के लिए:
- task की स्पष्ट परिभाषा।
- label taxonomy और codebook।
- positive, negative और ambiguous उदाहरण।
- annotator प्रशिक्षण।
- कठिन मामलों के लिए escalation।
- quality sampling और review।
- label revision history।

यदि निर्देश अस्पष्ट हों, तो अलग-अलग annotators एक ही उदाहरण को अलग label दे सकते हैं। यह केवल annotator की गलती नहीं; taxonomy या task design की समस्या भी हो सकती है।

## 11. Label Taxonomy और Annotation Guidelines

Label taxonomy में प्रत्येक वर्ग का अर्थ, सीमा और अन्य वर्गों से संबंध स्पष्ट होना चाहिए।

Guidelines में शामिल करें:
- label की परिभाषा।
- शामिल और बाहर रखे जाने वाले मामले।
- overlapping labels के नियम।
- अस्पष्ट उदाहरणों का निर्णय।
- “unknown”, “not applicable” और “insufficient evidence” के अलग अर्थ।
- निर्णय बदलने की प्रक्रिया।

Taxonomy में बदलाव से पहले और बाद के labels को सीधे मिलाना गलत निष्कर्ष दे सकता है। संस्करण और प्रभाव दर्ज करें।

## 12. Annotator Agreement और Adjudication

एक ही उदाहरण पर अलग annotators की सहमति मापने से guideline की स्पष्टता का संकेत मिलता है। प्रतिशत agreement सरल है, जबकि Cohen’s kappa या Krippendorff’s alpha जैसे माप संयोग से होने वाली सहमति को भी ध्यान में रख सकते हैं; उपयुक्त metric task और data structure पर निर्भर है।

मतभेद के मामलों में:
1. disagreement को दर्ज करें।
2. कारण और guideline देखें।
3. आवश्यक हो तो विशेषज्ञ adjudicator से निर्णय लें।
4. guideline में सुधार करें।
5. प्रभावित पुराने labels की समीक्षा करें।

उच्च agreement अपने आप label की सत्यता सिद्ध नहीं करता। सभी annotators एक ही गलत नियम का पालन कर सकते हैं।

## 13. Human-in-the-Loop और विशेषज्ञ समीक्षा

कुछ labels के लिए domain expertise आवश्यक होती है। चिकित्सा, कानून, वित्त, सुरक्षा या अन्य उच्च-प्रभाव क्षेत्रों में केवल सामान्य crowd annotation पर्याप्त नहीं हो सकती।

जोखिम के अनुसार:
- विशेषज्ञ review।
- दोहरी annotation।
- blind adjudication।
- disagreement escalation।
- reviewer qualification।
- नियमित calibration exercises।

मानव समीक्षक भी थकान, bias और संदर्भ की कमी से प्रभावित हो सकते हैं। इसलिए workload, privacy और review quality पर ध्यान दें।

## 14. डेटा में Bias और प्रतिनिधित्व

डेटा का स्रोत समाज की असमानताओं और ऐतिहासिक निर्णयों को प्रतिबिंबित कर सकता है। कुछ समूहों का कम प्रतिनिधित्व, गलत labels या अलग गुणवत्ता के रिकॉर्ड मॉडल को असमान रूप से प्रभावित कर सकते हैं।

जाँचें:
- कौन शामिल और कौन अनुपस्थित है।
- collection process किसे बाहर कर सकती है।
- अलग समूहों में label quality कैसी है।
- error और missingness में अंतर।
- sampling और weighting से क्या बदलाव आता है।

समूहवार विश्लेषण संवेदनशील डेटा के उपयोग और स्थानीय कानूनों के अनुरूप होना चाहिए। केवल dataset को “balanced” कहना पर्याप्त नहीं; balance का आधार स्पष्ट करें।

## 15. Privacy और Data Minimization

AI dataset में व्यक्तिगत या संवेदनशील जानकारी हो सकती है। आवश्यक नियंत्रण:
- उद्देश्य के लिए न्यूनतम डेटा।
- वैध आधार और आवश्यक consent।
- pseudonymization या de-identification जहाँ उपयुक्त हो।
- encryption और access control।
- retention schedule।
- deletion और correction प्रक्रिया।
- logs में संवेदनशील सामग्री का सीमित उपयोग।

Pseudonymized data हमेशा anonymous नहीं होता। अन्य डेटा के साथ जोड़कर पहचान संभव हो सकती है। इसलिए जोखिम का वास्तविक आकलन करें।

## 16. Dataset Splitting और Leakage नियंत्रण

Training, validation और test datasets का विभाजन सावधानी से करें।

- संबंधित records को अलग-अलग split में जाने से रोकें।
- समय-आधारित डेटा में chronology बनाए रखें।
- duplicate और near-duplicate cross-split जाँचें।
- preprocessing parameters केवल training data से सीखें जहाँ आवश्यक हो।
- test set को tuning से अलग रखें।
- evaluation dataset तक पहुँच सीमित रखें।

Data leakage से मॉडल परीक्षण में बहुत अच्छा दिख सकता है, लेकिन वास्तविक उपयोग में कमजोर हो सकता है।

## 17. Data Pipeline Testing

पाइपलाइन को भी सॉफ्टवेयर की तरह test करना चाहिए।

- **Unit tests:** transformation functions की जाँच।
- **Schema tests:** fields और types की पुष्टि।
- **Integration tests:** source, storage और downstream systems का संपर्क।
- **Data quality tests:** nulls, ranges, duplicates और distributions।
- **Contract tests:** producer-consumer compatibility।
- **End-to-end tests:** source से final dataset तक प्रवाह।
- **Recovery tests:** failure के बाद पुनःआरंभ और replay।

हर test में अपेक्षित परिणाम और असफलता पर कार्रवाई स्पष्ट होनी चाहिए।

## 18. Data Validation Rules और Monitoring

Validation rules को उपयोग और जोखिम के आधार पर बनाएं। उदाहरण:
- आवश्यक field का null अनुपात।
- मानों की अनुमत सीमा।
- तारीखों का क्रम।
- category values की सूची।
- duplicate threshold।
- source-wise record count।
- अचानक distribution change।

Threshold बहुत कठोर हो तो वैध डेटा रुक सकता है; बहुत ढीला हो तो खराब डेटा आगे जा सकता है। Threshold का आधार historical behavior, domain requirements और जोखिम होना चाहिए।

## 19. Data Drift और Pipeline Drift

Data drift में incoming data का distribution बदलता है। Pipeline drift में source schema, transformation, dependency या processing behavior बदल सकता है।

दोनों को अलग पहचानें:
- source ने नया field जोड़ा।
- unit या timezone बदल गया।
- records की संख्या अचानक कम हुई।
- label taxonomy बदल गई।
- upstream filtering बदल गई।
- encoding या language distribution बदला।

Alert आने पर पहले स्रोत और pipeline changes की जाँच करें। हर drift पर automatic retraining करना सुरक्षित समाधान नहीं है।

## 20. Dataset Versioning और Reproducibility

Dataset versioning यह बताती है कि किसी training या evaluation run में कौन-सा डेटा इस्तेमाल हुआ।

प्रत्येक version के साथ रखें:
- unique identifier या immutable snapshot।
- source versions और timestamps।
- transformation code version।
- schema और taxonomy version।
- record counts और quality summary।
- access and licence notes।
- cryptographic checksum जहाँ उपयोगी हो।

केवल “latest dataset” लिखना पर्याप्त नहीं। बाद में वही डेटा प्राप्त न हो सके तो परिणाम reproduce करना कठिन होगा।

## 21. Data Lineage और Audit Trail

Data lineage डेटा के स्रोत से अंतिम उपयोग तक का संबंध दिखाती है। Audit trail महत्वपूर्ण बदलाव और निर्णयों का रिकॉर्ड रखता है।

एक lineage map में source, ingestion job, transformation, storage location, dataset version, model run और downstream use दिख सकते हैं।

Audit record में actor, timestamp, action, reason और approval जैसी जानकारी शामिल हो सकती है। Logs को स्वयं सुरक्षित रखना चाहिए; उनमें अनावश्यक व्यक्तिगत डेटा न रखें।

## 22. Dataset Documentation और Data Cards

Dataset documentation में उद्देश्य, स्रोत, संग्रह प्रक्रिया, संरचना, सीमाएँ और अनुशंसित उपयोग दर्ज किए जाते हैं। Data Cards या Datasheets जैसे ढाँचे इस दस्तावेज़ीकरण को व्यवस्थित करने में मदद कर सकते हैं।

दस्तावेज़ में:
- dataset का उद्देश्य।
- collection और sampling।
- population और coverage।
- label definitions।
- quality checks।
- known biases और limitations।
- privacy और licensing।
- version और maintenance owner।

दस्तावेज़ वास्तविकता से मेल खाना चाहिए; केवल औपचारिक template भरना पर्याप्त नहीं।

## 23. Evaluation Data की विशेष सुरक्षा

Evaluation dataset मॉडल की गुणवत्ता के निर्णय को प्रभावित करता है। इसलिए इसकी integrity और गोपनीयता महत्वपूर्ण है।

- test data तक सीमित पहुँच।
- hidden test cases जहाँ उपयुक्त हों।
- benchmark contamination की जाँच।
- version freeze और change control।
- scoring script का सत्यापन।
- evaluation run का audit।
- परिणाम और confidence interval का संरक्षण।

यदि evaluation examples सार्वजनिक हो जाएँ या training में शामिल हो जाएँ, तो पुराने score की स्वतंत्रता कम हो सकती है।

## 24. Synthetic Data: उपयोग और सीमाएँ

Synthetic data कृत्रिम रूप से बनाया गया डेटा है। यह rare cases, privacy-aware development या testing में मदद कर सकता है।

लेकिन synthetic data:
- वास्तविक दुनिया के पैटर्न छोड़ सकता है।
- मूल डेटा के bias को दोहरा सकता है।
- असली रिकॉर्ड की विशेषताएँ अनजाने में उजागर कर सकता है।
- गलत labels या अवास्तविक उदाहरण बना सकता है।

इसे वास्तविक डेटा का स्वतः सुरक्षित या पूर्ण विकल्प न मानें। गुणवत्ता, privacy leakage और representativeness का परीक्षण करें।

## 25. Data Governance में भूमिकाएँ

एक जिम्मेदार व्यवस्था में भूमिकाएँ स्पष्ट हों:
- Data owner: उपयोग और जवाबदेही।
- Data steward: परिभाषा, गुणवत्ता और metadata।
- Data engineer: pipeline और तकनीकी नियंत्रण।
- Domain expert: अर्थ और label validity।
- Privacy/security team: जोखिम और सुरक्षा नियंत्रण।
- Model team: training तथा evaluation आवश्यकताएँ।
- Auditor/reviewer: स्वतंत्र जाँच जहाँ आवश्यक हो।

छोटी संस्था में एक व्यक्ति कई भूमिकाएँ निभा सकता है, लेकिन जिम्मेदारियों और अनुमोदन का रिकॉर्ड स्पष्ट रहना चाहिए।

## 26. Data Quality Incident और सुधार

यदि खराब डेटा मॉडल या निर्णय को प्रभावित करे:
1. प्रभावित स्रोत और dataset versions पहचानें।
2. downstream jobs या model use को आवश्यकतानुसार रोकें।
3. प्रभावित परिणाम और उपयोगकर्ता प्रभाव का आकलन करें।
4. मूल रिकॉर्ड और logs सुरक्षित रखें।
5. स्रोत पर सुधार करें।
6. dataset पुनर्निर्मित और पुनःजाँचें।
7. आवश्यक हो तो मॉडल का पुनर्मूल्यांकन करें।
8. सुधार, स्वीकृति और पुनर्बहाली दर्ज करें।

गलत डेटा को केवल overwrite करके इतिहास मिटाना उचित नहीं। सुधार का कारण और प्रभाव traceable होना चाहिए।

## 27. Data Pipeline के लिए उपयोगी संकेतक

- ingestion success rate।
- schema validation failure rate।
- missing और duplicate record ratio।
- label disagreement rate।
- adjudication rate।
- data freshness और processing delay।
- source coverage।
- rejected/quarantined record count।
- pipeline retry और failure rate।
- dataset version reproducibility।
- privacy deletion request completion।

इन संकेतकों की व्याख्या संदर्भ के साथ करें। उदाहरण के लिए, अधिक rejected records कभी खराब source का संकेत हो सकते हैं और कभी अधिक कठोर validation rule का।

## 28. संदर्भ और अध्ययन के ढाँचे

अध्ययन के लिए उपयोगी संदर्भ:
- **DAMA-DMBOK:** data management के व्यापक विषय।
- **W3C PROV:** provenance और data lineage की अवधारणाएँ।
- **NIST Privacy Framework:** privacy risk management।
- **NIST AI RMF:** AI जोखिम शासन और मापन।
- **ISO/IEC 5259 series:** analytics और machine learning के लिए data quality।
- **ISO/IEC 25012:** data quality model।
- **Datasheets for Datasets:** dataset documentation का शोध-आधारित दृष्टिकोण।
- **Data Cards:** dataset पारदर्शिता और documentation का ढाँचा।

मानक का नाम लेना अनुपालन, audit या प्रमाणन का प्रमाण नहीं है। लागू संस्करण, सीमा और स्थानीय आवश्यकताओं की जाँच करें।

## 29. SRI के संदर्भ में सीमा

यह भाग AI data quality, pipeline validation, labeling governance और evaluation data management का शैक्षिक परिचय है। इससे SRI में किसी सक्रिय dataset pipeline, independently audited dataset, verified labeling workforce, production data lineage या प्रमाणित governance system का दावा नहीं किया जाता। ऐसे दावों के लिए वास्तविक datasets, permissions, versioned code, validation outputs, reviewer records और स्वतंत्र रूप से जाँचे जा सकने वाले प्रमाण आवश्यक होंगे।

## निष्कर्ष

AI की विश्वसनीयता डेटा के स्रोत से शुरू होती है। स्पष्ट उद्देश्य, वैध अनुमति, गुणवत्ता नियम, सावधान labeling, leakage नियंत्रण, versioning और निरंतर निगरानी डेटा को अधिक भरोसेमंद बनाते हैं। अच्छी डेटा व्यवस्था केवल त्रुटियाँ हटाती नहीं; वह यह भी बताती है कि डेटा कहाँ से आया, किस उपयोग के लिए उपयुक्त है और उसकी सीमाएँ क्या हैं।

**अगला भाग 178:** AI मॉडल प्रशिक्षण रणनीतियाँ, Fine-tuning, Transfer Learning एवं मॉडल अनुकूलन *(AI Model Training Strategies, Fine-tuning, Transfer Learning and Model Optimization)*।
