# भाग 224 — Enterprise Analytics Architecture, Data Warehousing, Data Lakes, Lakehouse, Data Mesh एवं Analytical Data Products

![विश्लेषणात्मक डेटा प्लेटफ़ॉर्म: स्रोत प्रणालियों से लेकर डेटा वेयरहाउस, लेकहाउस, डेटा उत्पाद और निर्णय तक](../assets/diagrams/part-224-analytics-architecture-lakehouse-data-mesh.svg)

## 1. विश्लेषणात्मक डेटा आर्किटेक्चर क्या है?

संगठन के रोज़मर्रा के काम में अनेक प्रणालियाँ डेटा बनाती हैं—जैसे बिक्री, लेखा, ग्राहक सहायता, उत्पादन, वेबसाइट और संचालन। इन प्रणालियों का मुख्य उद्देश्य लेन-देन पूरा करना होता है। दूसरी ओर, प्रबंधन को यह समझना होता है कि समय के साथ क्या बदला, कौन-सा उत्पाद बेहतर चल रहा है, लागत कहाँ बढ़ रही है और भविष्य के निर्णयों के लिए कौन-से संकेत उपलब्ध हैं।

**Analytical Data Architecture** वह समग्र डिजाइन है जो डेटा के स्रोत, संग्रह, परिवर्तन, इतिहास, विश्लेषण, पहुँच, सुरक्षा और उपयोग को जोड़ता है। इसका लक्ष्य केवल डेटा जमा करना नहीं, बल्कि भरोसेमंद और समयानुकूल विश्लेषण उपलब्ध कराना है।

यह भाग भाग 223 के Data Governance, Quality, Metadata और Lineage विषयों पर आगे बढ़ता है। यहाँ मुख्य ध्यान अलग-अलग analytical storage और processing architectures के चुनाव तथा उनके संचालन पर है।

## 2. Operational और Analytical प्रणालियों का अंतर

| पहलू | Operational system | Analytical system |
|---|---|---|
| मुख्य उद्देश्य | वर्तमान काम/लेन-देन | प्रवृत्ति, तुलना और निर्णय |
| डेटा | प्रायः वर्तमान स्थिति | वर्तमान + ऐतिहासिक डेटा |
| कार्यभार | बहुत-से छोटे read/write | बड़े scans, joins, aggregations |
| उपयोगकर्ता | कर्मचारी, ग्राहक, applications | analysts, managers, data scientists |
| उदाहरण | order entry, billing | sales trend, margin analysis |

दोनों के बीच डेटा प्रवाह नियंत्रित होना चाहिए। Analytics के लिए production database पर भारी query चलाना प्रदर्शन और उपलब्धता को प्रभावित कर सकता है। आवश्यकता के अनुसार read replicas, change data capture, batch export या event streams का उपयोग किया जा सकता है।

## 3. Data Warehouse

**Data Warehouse** विश्लेषण के लिए व्यवस्थित, एकीकृत और ऐतिहासिक डेटा का भंडार है। इसमें अलग-अलग स्रोतों से डेटा लाकर सामान्य परिभाषाओं, संरचनाओं और व्यावसायिक नियमों के अनुसार तैयार किया जाता है।

सामान्य विशेषताएँ:
- विषय-आधारित संरचना—जैसे बिक्री, वित्त, ग्राहक या संचालन।
- समय के साथ इतिहास सुरक्षित रखने की क्षमता।
- कई स्रोतों के डेटा को एकीकृत करना।
- analytical queries, reporting और dashboards के लिए अनुकूलित storage।
- नियंत्रित schema, access और refresh प्रक्रिया।

Warehouse हर परिस्थिति में अनिवार्य नहीं। छोटे उपयोग या सीमित डेटा के लिए साधारण relational database और सुविचारित reporting पर्याप्त हो सकती है।

## 4. Data Mart और Enterprise Warehouse

**Data Mart** किसी विशेष विभाग या विषय के लिए सीमित analytical dataset है—जैसे Finance Mart या Sales Mart।

- Departmental mart किसी एक विभाग की जरूरत पूरी करता है।
- Enterprise warehouse संगठन के अनेक domains के साझा विश्लेषण का आधार बन सकता है।
- Dependent mart warehouse से तैयार हो सकता है; independent mart अलग स्रोतों से बन सकता है।

अलग-अलग marts में ग्राहक, उत्पाद या राजस्व की परिभाषा अलग हो जाए तो रिपोर्टों में विरोधाभास पैदा होगा। इसलिए साझा business definitions, conformed dimensions और data governance आवश्यक हैं।

## 5. Data Modeling: तथ्य और आयाम

Analytical modeling में **Fact** किसी मापनीय व्यावसायिक घटना या परिणाम को दर्शाता है—जैसे invoice line, shipment, payment या web session। **Dimension** घटना का संदर्भ देता है—जैसे ग्राहक, उत्पाद, तिथि, क्षेत्र या चैनल।

उदाहरण:
- Fact: एक invoice line पर मात्रा, छूट और शुद्ध राशि।
- Dimensions: invoice date, customer, product, sales region।

**Star Schema** में fact table के चारों ओर dimension tables व्यवस्थित रहती हैं। इससे विश्लेषण और समझना सरल हो सकता है। **Snowflake Schema** में dimensions को अधिक normalized उप-सारिणियों में बाँटा जाता है; इससे redundancy घट सकती है, पर queries अधिक जटिल हो सकती हैं।

मॉडल बनाते समय सबसे पहले **grain** लिखें—एक fact row वास्तव में किस एक घटना/स्तर का प्रतिनिधित्व करती है? Grain अस्पष्ट हो तो totals गलत जुड़ सकते हैं।

## 6. ETL और ELT

- **ETL:** Extract → Transform → Load. डेटा पहले स्रोत से निकाला जाता है, फिर target schema में बदलकर warehouse में लोड किया जाता है।
- **ELT:** Extract → Load → Transform. पहले raw या staged डेटा target platform में लोड होता है, फिर वहीं transform किया जाता है।

चयन डेटा की मात्रा, latency, सुरक्षा, लागत, processing engine और audit जरूरतों पर निर्भर है। दोनों में validation, retry, duplicate handling, schema change, lineage और failure recovery आवश्यक हैं।

## 7. Data Lake

**Data Lake** विभिन्न प्रकार के डेटा—structured, semi-structured और unstructured—को बड़े पैमाने पर रखने का तरीका है। इसमें मूल या निकट-मूल डेटा को बाद में अलग-अलग उद्देश्यों के लिए process किया जा सकता है।

उपयोग:
- logs, clickstreams और events;
- documents, images और media;
- sensor/IoT data;
- बड़े पैमाने पर exploratory analytics और machine learning।

लेकिन “सब कुछ lake में डाल देना” architecture नहीं है। बिना ownership, catalog, quality, access control, lifecycle और cost controls के lake **data swamp** बन सकता है—जहाँ डेटा मौजूद है, पर उसका अर्थ, भरोसा या उपयोग स्पष्ट नहीं।

## 8. Data Lakehouse

**Lakehouse** data lake की flexible/open storage विशेषताओं को warehouse जैसी data management क्षमताओं के साथ जोड़ने का architectural approach है। इसकी वास्तविक सुविधाएँ चुने हुए storage, table format, catalog और query engines पर निर्भर करती हैं।

कुछ implementations open table formats, metadata/catalog services, schema evolution और transaction support का उपयोग करती हैं। Apache Iceberg जैसे open table formats अलग compute engines के बीच tables तक पहुँच के लिए एक साझा संरचना प्रदान कर सकते हैं। किसी platform के सभी दावे हर दूसरे platform पर स्वतः लागू नहीं होते।

चुनते समय जाँचें:
1. कौन-सा table format और version है?
2. catalog और metadata का authoritative source कौन है?
3. concurrent writes और transaction guarantees क्या हैं?
4. schema/partition evolution कैसे संभलती है?
5. कौन-कौन से query engines वास्तव में compatible हैं?
6. backup, recovery, access control और audit कैसे होते हैं?
7. data egress, compute और storage की कुल लागत क्या है?

## 9. Medallion Architecture: Bronze, Silver और Gold

कुछ lakehouse implementations डेटा को क्रमिक परतों में व्यवस्थित करती हैं:

- **Bronze:** स्रोत से प्राप्त raw/landing डेटा, provenance और ingestion metadata सहित।
- **Silver:** validated, cleaned, standardized और deduplicated डेटा।
- **Gold:** विशिष्ट business use cases के लिए aggregated या curated datasets।

यह एक प्रचलित design pattern है, कोई सार्वभौमिक अनिवार्य standard नहीं। हर परत के लिए quality expectations, schema, access, owner और refresh policy स्पष्ट रखें। Bronze में भी संवेदनशील डेटा हो सकता है; “raw” होने का अर्थ unrestricted access नहीं।

## 10. Data Mesh और Domain Ownership

**Data Mesh** एक organizational और architectural दृष्टिकोण है जिसमें analytical data की जिम्मेदारी business domains के निकट रखी जाती है। इसके प्रमुख विचार हैं:
1. domain-oriented decentralized ownership;
2. data as a product;
3. self-serve data platform;
4. federated computational governance।

यह केवल नया storage product या data lake का दूसरा नाम नहीं। इसका उद्देश्य बड़े संगठनों में data ownership और delivery को अनेक domains में विस्तार देना है, जबकि साझा interoperability और governance बनाए रखना है।

Data Mesh की अवधारणा Zhamak Dehghani के मूल लेख में विस्तार से समझाई गई है। यह एक architectural proposal/practice है, सभी संगठनों के लिए स्वतः श्रेष्ठ विकल्प नहीं।

## 11. Data as a Product

किसी dataset को “data product” कहने से वह अपने-आप उपयोगी नहीं बनता। उपभोक्ता के लिए उसके साथ ये बातें उपलब्ध होनी चाहिए:
- स्पष्ट नाम, उद्देश्य और उपयोग-सीमा;
- domain owner और support route;
- schema, definitions और sample;
- freshness/refresh expectation;
- quality metrics और known limitations;
- lineage और source provenance;
- access conditions और security classification;
- versioning, change notice और deprecation policy;
- service-level expectations जहाँ उपयुक्त हों।

उदाहरण: “मासिक बिक्री” dataset में revenue की परिभाषा, tax/refund treatment, currency, time zone, refresh cut-off और exclusions स्पष्ट होने चाहिए।

## 12. Data Platform और Self-Service

Self-service platform उपयोगकर्ताओं और domain teams को मानकीकृत तरीके से data products बनाने, खोजने, access माँगने, process करने और monitor करने में सहायता देता है।

साझा क्षमताएँ:
- identity और access management;
- catalog, glossary और discovery;
- ingestion और orchestration;
- transformation और compute;
- data quality/observability;
- lineage और audit;
- cost allocation और usage monitoring;
- secure development environments।

Self-service का अर्थ नियंत्रण हटाना नहीं। उपयोगकर्ता को स्वीकृत सीमाओं के भीतर तेज़ और सुरक्षित रास्ता देना है।

## 13. Data Warehouse, Lake और Lakehouse की तुलना

| प्रश्न | Warehouse | Data Lake | Lakehouse |
|---|---|---|---|
| सामान्य उपयोग | BI/reporting | विविध raw data, exploration | BI + विविध analytics |
| schema | प्रायः curated/defined | कई बार ingest के बाद | table/catalog पर निर्भर |
| data types | मुख्यतः structured | structured से unstructured | अनेक प्रकार, engine पर निर्भर |
| governance | platform और model पर निर्भर | मजबूत catalog/controls जरूरी | catalog और table controls जरूरी |
| जटिलता | modeling और ETL | discovery और quality | storage, catalog, engines, governance |

यह सामान्य तुलना है, कठोर सीमा नहीं। आधुनिक platforms में इन क्षमताओं का overlap बहुत है। निर्णय marketing label से नहीं, workload और परीक्षण से करें।

## 14. Data Architecture चुनने का निर्णय-ढाँचा

पहले ये प्रश्न पूछें:
1. कौन-सा business decision बेहतर करना है?
2. कितने स्रोत और कितने उपभोक्ता हैं?
3. डेटा की मात्रा, प्रकार और वृद्धि कितनी है?
4. कितनी ताज़गी चाहिए—मिनट, घंटे या दिन?
5. क्या historical audit और reproducibility चाहिए?
6. कौन-सी privacy, residency और retention सीमाएँ लागू हैं?
7. कौन-सी skills और संचालन क्षमता उपलब्ध हैं?
8. storage, compute, network और licensing की कुल लागत क्या होगी?
9. क्या मौजूदा platform पर्याप्त है?
10. exit, portability और vendor lock-in का जोखिम क्या है?

पहले एक सीमित use case का proof of value बनाएं। वास्तविक workload पर performance, quality, security और cost मापे बिना बड़े platform का चयन न करें।

## 15. Data Pipeline Reliability और Observability

हर pipeline के लिए कम-से-कम ये माप उपयोगी हैं:
- freshness/maximum data delay;
- records received, rejected और processed;
- duplicate और missing record rate;
- schema change और validation failures;
- job duration और failure/retry rate;
- source-to-target reconciliation;
- cost per run या per data volume;
- downstream consumer impact।

**Data Observability** केवल server uptime नहीं है। यह डेटा की freshness, volume, schema, distribution और lineage में असामान्य बदलाव पहचानने का अभ्यास है। Alert तभी उपयोगी है जब उसका owner और response procedure भी तय हो।

## 16. Security, Privacy और Resilience

Analytical platform में संवेदनशील डेटा की प्रतियाँ कई जगह बन सकती हैं। इसलिए:
- least privilege और purpose-based access;
- encryption और key management;
- masking/tokenization जहाँ उपयुक्त;
- environment separation;
- audit logging और periodic access review;
- retention/deletion propagation;
- backup restore और disaster recovery tests;
- third-party processors और cross-border transfer review;
- incident response और breach escalation।

Raw, staging, curated और exported datasets सभी पर उपयुक्त controls लागू होने चाहिए। Analytics copy बन जाने से मूल privacy/security दायित्व समाप्त नहीं होते।

## 17. लागत और क्षमता प्रबंधन

कुल लागत में केवल storage bill शामिल नहीं:
- ingestion और transformation compute;
- query/warehouse compute;
- storage tiers और replication;
- network transfer/egress;
- catalog और governance services;
- backup, observability और security;
- engineering और on-call संचालन;
- migration और vendor exit।

Cost allocation के लिए domain, workload या product के आधार पर tags/chargeback/showback उपयोगी हो सकते हैं। केवल कम storage price देखकर architecture न चुनें।

## 18. Migration और Modernization

पुराने reporting database या warehouse से नए platform पर जाते समय:
1. reports, pipelines और consumers की inventory बनाएं;
2. business definitions और dependencies दर्ज करें;
3. data volume तथा quality baseline मापें;
4. target model और security controls तय करें;
5. representative datasets migrate करें;
6. parallel reconciliation करें;
7. performance और cost तुलना करें;
8. user acceptance और rollback plan रखें;
9. approved cutover के बाद पुराने system को नियंत्रित ढंग से retire करें।

सिर्फ tables कॉपी करना migration की सफलता नहीं। अर्थ, totals, history, access और downstream reports भी सही होने चाहिए।

## 19. व्यावहारिक Blueprint / Checklist

| चरण | प्रमाण/आउटपुट |
|---|---|
| Business purpose | लिखित use case और decision owner |
| Source inventory | systems, owners, data classes |
| Data model | grain, entities, facts, dimensions |
| Architecture choice | विकल्प, trade-offs, कारण |
| Pipeline design | schedule, retries, idempotency, lineage |
| Quality | rules, thresholds, reconciliation |
| Security | access matrix, classification, audit |
| Operations | freshness, alerts, runbooks |
| Cost | baseline, forecast, cost owner |
| Adoption | consumers, documentation, feedback |
| Recovery | backup, restore test, rollback |
| Review | benefits, defects, next decision |

छोटे संगठन में यह checklist सरल spreadsheet या दस्तावेज़ से शुरू हो सकती है। महँगा platform खरीदना शुरुआती आवश्यकता नहीं।

## 20. सामान्य गलतियाँ

- हर समस्या का उत्तर “बड़ा data lake” मान लेना।
- data warehouse को केवल पुरानी तकनीक समझकर बिना कारण बदलना।
- lakehouse label को feature guarantee मान लेना।
- data mesh को केवल teams का पुनर्गठन समझना।
- data product बनाकर documentation और support भूलना।
- star schema में fact grain तय न करना।
- अलग marts में अलग-अलग revenue definitions रखना।
- raw zone को unrestricted छोड़ना।
- pipeline success को data correctness समझना।
- cost, egress और operational staffing को न गिनना।
- migration में old/new totals का reconciliation न करना।
- बिना recovery test के backup को पर्याप्त मान लेना।

## 21. SRI संदर्भ में प्रमाण की सीमा

यह भाग enterprise analytics architecture, warehouse, lake, lakehouse, data mesh और analytical data products का शैक्षिक परिचय है। यह प्रमाणित नहीं करता कि SRI ने इनमें से कोई architecture चुना, लागू किया, production में चलाया, किसी platform पर data lake/warehouse बनाया या measurable analytics outcomes प्राप्त किए हैं।

ऐसे दावे के लिए स्वीकृत architecture decision record, वास्तविक system configuration, data lineage, security/access evidence, workload tests, cost records, recovery tests और स्वतंत्र समीक्षा आवश्यक होंगे। यह लेख किसी product certification, legal compliance या customer-ready capability का प्रमाण नहीं है।

## संदर्भ

1. Zhamak Dehghani, Martin Fowler, [Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html) — domain ownership, data as a product, self-service platform और federated governance के मूल सिद्धांत।
2. Google Cloud Documentation, [What is a borderless Lakehouse?](https://docs.cloud.google.com/lakehouse/docs/introduction) — open table formats, storage/compute separation और analytics/AI architecture का platform-specific उदाहरण।
3. Google Cloud Documentation, [Key Concepts: Lakehouse](https://docs.cloud.google.com/lakehouse/docs/key-concepts) — lakehouse, medallion architecture और संबंधित शब्दावली।
4. Google Cloud Documentation, [How borderless Lakehouse works](https://docs.cloud.google.com/lakehouse/docs/lakehouse-basics) — catalog, open storage, query engines और governance का architecture विवरण।
5. Google Cloud Documentation, [Create a lakehouse with Spark and Lakehouse runtime catalog](https://docs.cloud.google.com/managed-spark/docs/guides/create-lakehouse) — Apache Iceberg, Spark और catalog के साथ एक implementation उदाहरण।

*स्रोतों में vendor documentation platform-specific capabilities समझाती है; उसे हर vendor या deployment पर लागू सार्वभौमिक गारंटी न समझें।*
