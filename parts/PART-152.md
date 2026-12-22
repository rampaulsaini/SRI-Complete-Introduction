# भाग 152 — सार्वभौमिक डेटा आर्किटेक्चर एवं डेटा एकीकरण विज्ञान
## Universal Data Architecture and Integration Science

![डेटा आर्किटेक्चर एवं एकीकरण प्रवाह](../assets/diagrams/part-152-data-architecture-integration.svg)

## 1. परिचय
डेटा आर्किटेक्चर यह निर्धारित करता है कि संस्था में डेटा कहाँ उत्पन्न होगा, कैसे संग्रहीत होगा, प्रणालियों के बीच कैसे जाएगा, कौन उसे उपयोग कर सकेगा और उसकी गुणवत्ता, सुरक्षा तथा जीवनचक्र कैसे नियंत्रित होंगे। डेटा एकीकरण अलग-अलग स्रोतों और प्रणालियों के डेटा को इस प्रकार जोड़ता है कि आवश्यक उपयोगकर्ता और अनुप्रयोग उसे सही संदर्भ में समझ सकें। एकीकरण का अर्थ हर डेटा को एक ही डेटाबेस में डालना नहीं है।

## 2. आर्किटेक्चर के प्रमुख स्तर
1. **Source Layer:** CRM, ERP, वेबसाइट, मोबाइल ऐप, डेटाबेस, फ़ाइलें, सेंसर और बाहरी सेवाएँ।
2. **Ingestion Layer:** API, batch import, event stream, file transfer और database replication।
3. **Integration/Processing Layer:** mapping, validation, transformation, deduplication और orchestration।
4. **Storage Layer:** operational database, data lake, warehouse और analytical store।
5. **Serving Layer:** API, dashboards, reports, search, applications और AI/ML pipelines।
6. **Governance and Control Plane:** पहचान, अनुमति, गुणवत्ता, catalog, lineage, monitoring, retention और audit।

ये तार्किक स्तर हैं; इन्हें अलग-अलग उत्पादों या सर्वरों में रखना अनिवार्य नहीं।

## 3. डेटा प्रवाह और एकीकरण पैटर्न
| पैटर्न | उपयोग |
|---|---|
| Batch | निर्धारित अंतराल पर बड़े डेटा समूह का स्थानांतरण |
| Streaming | लगातार आने वाली घटनाओं का प्रसंस्करण |
| Request/Response API | अनुरोध पर डेटा प्राप्त या बदलना |
| Event-driven | घटना प्रकाशित करना और उपभोक्ताओं द्वारा प्रतिक्रिया |
| Change Data Capture (CDC) | स्रोत डेटाबेस के परिवर्तनों को पकड़ना |
| File exchange | CSV, JSON, XML या अन्य फ़ाइलों का नियंत्रित आदान-प्रदान |

चयन latency, मात्रा, विश्वसनीयता, लागत, स्रोत की क्षमता और व्यावसायिक आवश्यकता पर आधारित होना चाहिए।

## 4. API-आधारित एकीकरण
API प्रणालियों के बीच नियंत्रित अनुबंध प्रदान करती है। परिभाषा में endpoint, HTTP method, request/response schema, authentication, authorization, error codes, rate limits और version policy स्पष्ट होने चाहिए। API key या token सार्वजनिक कोड में न रखें। न्यूनतम अधिकार, सुरक्षित secret storage और TLS आवश्यक नियंत्रण हैं।

## 5. ETL और ELT
- **ETL (Extract, Transform, Load):** डेटा निकालना, लक्ष्य में रखने से पहले बदलना, फिर लोड करना।
- **ELT (Extract, Load, Transform):** डेटा पहले लक्ष्य प्लेटफ़ॉर्म में लोड करना, फिर वहाँ रूपांतरण करना।

ETL नियंत्रित पूर्व-प्रसंस्करण में उपयोगी हो सकता है। ELT आधुनिक warehouse/lakehouse वातावरण में बड़े डेटा और स्केलेबल compute का लाभ देता है। दोनों के लिए परीक्षण, lineage, access control और failure handling आवश्यक हैं।

## 6. डेटा मॉडल और schema
डेटा मॉडल संस्थाओं, गुणों और संबंधों को परिभाषित करता है। Conceptual Model व्यवसाय की मुख्य अवधारणाएँ दिखाता है; Logical Model संस्थाएँ, गुण, संबंध और नियम; Physical Model वास्तविक tables, columns, indexes, partitions और storage का विवरण देता है।

Schema बदलाव के लिए compatibility जाँच जरूरी है। किसी field का नाम/प्रकार बदलना या उसे हटाना पुराने consumers को तोड़ सकता है। Versioning, deprecation अवधि और migration योजना स्पष्ट रखें।

## 7. डेटाबेस और संग्रहण विकल्प
- **Relational Database:** संरचित रिकॉर्ड, constraints और transactional workloads।
- **Document Store:** लचीली JSON-जैसी संरचनाएँ।
- **Key-Value Store:** तेज़ key-आधारित lookup।
- **Columnar Warehouse:** विश्लेषणात्मक queries।
- **Object Storage/Data Lake:** फ़ाइलों और बड़े विविध datasets का संग्रह।
- **Time-Series Store:** समय-आधारित मापन और घटनाएँ।
- **Search Index:** पाठ और खोज-केंद्रित उपयोग।

चयन query pattern, consistency, scale, operational skill, recovery और कुल लागत पर आधारित हो।

## 8. Data Lake, Warehouse और Lakehouse
Data Lake विविध स्वरूपों का मूल या संसाधित डेटा रख सकता है। Data Warehouse विश्लेषण के लिए संरचित और नियंत्रित डेटा देता है। Lakehouse lake-जैसी storage flexibility के साथ warehouse-जैसी table management और analytical सुविधाएँ जोड़ने का प्रयास करता है। इन नामों से गुणवत्ता या governance अपने आप सुनिश्चित नहीं होती।

## 9. डेटा रूपांतरण और मानकीकरण
एकीकरण के दौरान तारीख, समय-क्षेत्र, मुद्रा, इकाई, भाषा, पहचानकर्ता और null values का अर्थ एकसमान होना चाहिए। उदाहरण के लिए 01/02/2026 अलग प्रणालियों में 1 फरवरी या 2 जनवरी समझा जा सकता है। ISO-आधारित प्रारूप, स्पष्ट timezone और documented units भ्रम घटाते हैं। मूल स्रोत मान को जहाँ आवश्यक हो सुरक्षित रखें।

## 10. विश्वसनीयता और त्रुटि-संभाल
एकीकरण प्रणाली को network failure, timeout, duplicate message, partial write, malformed payload और unavailable dependency के लिए तैयार होना चाहिए।
- सीमित retry और exponential backoff।
- Idempotency key या duplicate detection।
- Dead-letter queue या quarantine क्षेत्र।
- स्पष्ट error logs और correlation IDs।
- Replay और reconciliation प्रक्रिया।
- Alerting तथा recovery runbook।

हर त्रुटि को अंधाधुंध दोहराना उचित नहीं; स्थायी validation failure को retry करने से समस्या बढ़ सकती है।

## 11. Consistency और transaction
एक डेटाबेस के भीतर ACID transaction कई बदलावों को एकसाथ सुरक्षित कर सकता है। वितरित प्रणालियों में सेवाओं के बीच एकल transaction कठिन हो सकता है। ऐसे मामलों में Saga pattern, outbox pattern, compensating action और eventual consistency उपयोगी हो सकते हैं।

Eventual consistency में अलग प्रतियाँ कुछ समय के लिए अलग दिख सकती हैं, लेकिन सफल प्रसंस्करण के बाद निर्धारित शर्तों में संगत होनी चाहिए। उपयोगकर्ता को संभावित विलंब की जानकारी दें।

## 12. सुरक्षा, गोपनीयता और शासन
- Transit में TLS और आवश्यकतानुसार at-rest encryption।
- Authentication तथा least-privilege authorization।
- Network segmentation और private connectivity जहाँ उपयुक्त हो।
- Secrets और encryption keys का सुरक्षित प्रबंधन।
- Data classification और minimization।
- Tenant/organization स्तर पर isolation।
- Audit logs, monitoring और incident response।
- Retention और deletion नियम।

एकीकरण से डेटा नई जगहों पर पहुँचता है; प्रत्येक destination पर उपयोग-अधिकार और प्रतिधारण की जाँच होनी चाहिए।

## 13. प्रदर्शन और लागत
Indexing, partitioning, caching, batching, compression, query optimization और workload isolation उपयोगी तकनीकें हैं। Streaming में throughput, event lag और processing delay मापें। Batch में completion time, failure rate और freshness मापें। अनावश्यक प्रतियाँ, अत्यधिक transfer, महँगी queries और बिना उपयोग का storage लागत तथा जोखिम बढ़ाते हैं।

## 14. Observability और संचालन
- **Logs:** किसी घटना में क्या हुआ।
- **Metrics:** latency, throughput, error rate और lag जैसे समय-आधारित संकेत।
- **Traces:** एक अनुरोध या event का कई सेवाओं से होकर गुजरना।

Correlation ID से संबंधित logs और traces जोड़े जा सकते हैं। Alerts स्पष्ट कार्रवाई और जिम्मेदार व्यक्ति से जुड़े हों। Dashboard मात्र उपलब्ध होना सेवा की विश्वसनीयता का प्रमाण नहीं।

## 15. AI/ML और विश्लेषण के साथ एकीकरण
AI/ML pipelines में source ingestion, data validation, feature processing, training, evaluation और inference के चरण हो सकते हैं। Dataset और feature के संस्करण, स्रोत-अधिकार, गुणवत्ता, lineage तथा model version दर्ज करें। Training और inference डेटा के बीच schema drift या distribution shift की निगरानी करें। संवेदनशील डेटा prompts, logs या third-party endpoints में भेजने से पहले उद्देश्य, अनुमति, retention और vendor controls की समीक्षा करें।

## 16. SRI में संभावित उपयोग
यह आर्किटेक्चर SRI के संभावित उत्पाद कैटलॉग, परीक्षण रिकॉर्ड, दस्तावेज़ भंडार और आंतरिक सेवाओं के बीच नियंत्रित एकीकरण की योजना में उपयोगी हो सकता है। यह प्रस्तावित डिजाइन-ज्ञान है—इस लेख से किसी SRI API gateway, production database integration, event bus या live data pipeline के सक्रिय होने की पुष्टि नहीं होती। वास्तविक implementation से पहले मौजूदा प्रणालियों, डेटा स्वामित्व, अधिकार, जोखिम, लागत और recovery requirements की सूची तथा प्रमाण-आधारित परीक्षण आवश्यक होंगे।

## 17. परीक्षण एवं सत्यापन मैट्रिक्स
| परीक्षण | अपेक्षित प्रमाण |
|---|---|
| स्रोत सूची | स्रोत, मालिक और उद्देश्य का रजिस्टर |
| Schema | संस्करणित schema और compatibility test |
| API | contract tests और authentication checks |
| Data mapping | source-to-target mapping तथा sample reconciliation |
| गुणवत्ता | completeness, validity और duplicate tests |
| विश्वसनीयता | retry, idempotency और replay test |
| सुरक्षा | access review, TLS और secret-handling evidence |
| गोपनीयता | purpose, minimization और retention review |
| प्रदर्शन | latency, throughput और load-test परिणाम |
| संचालन | logs, metrics, traces और alert test |
| पुनर्प्राप्ति | backup restore और failure recovery test |
| AI pipeline | dataset lineage, version और drift checks |

हर परीक्षण में तारीख, संस्करण, वातावरण, परीक्षणकर्ता, परिणाम और ज्ञात सीमाएँ दर्ज करें। सफल demo को production readiness या customer acceptance न मानें।

## 18. सामान्य वास्तु-दोष
- बिना स्पष्ट उद्देश्य हर स्रोत को जोड़ देना।
- schema बदलाव से उपभोक्ता तोड़ देना।
- duplicate events और retry से दोहरा लेन-देन।
- गलत timezone, currency या unit conversion।
- integration logs में secrets या निजी डेटा लिखना।
- lineage और ownership के बिना data copies बनाना।
- failure recovery और reconciliation न रखना।
- latency, लागत और data freshness न मापना।

## 19. निष्कर्ष
डेटा आर्किटेक्चर स्रोत, प्रवाह, भंडारण, उपयोग और नियंत्रण की समग्र रूपरेखा है। डेटा एकीकरण उस रूपरेखा को व्यवहार में जोड़ता है। सफल व्यवस्था केवल डेटा को एक जगह पहुँचाने से नहीं बनती; उसे सही अर्थ, सुरक्षित पहुँच, गुणवत्ता, त्रुटि-संभाल, निगरानी और पुनर्प्राप्ति के साथ उपलब्ध कराना आवश्यक है।

**अगला भाग 153:** सार्वभौमिक डेटाबेस प्रबंधन एवं डेटा भंडारण विज्ञान (Universal Database Management and Data Storage Science)।
