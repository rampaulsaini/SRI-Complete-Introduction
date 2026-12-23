# भाग 209 — AI Agent Data Integration, Data Pipelines, ETL/ELT, Data Synchronization एवं Real-Time Data Processing

![AI Agent Data Pipeline: स्रोत से भरोसेमंद उपयोग तक](../assets/diagrams/part-209-ai-agent-data-pipelines-etl-streaming.svg)

## 1. डेटा एकीकरण का अर्थ

किसी संगठन का उपयोगी डेटा अक्सर कई जगह रहता है—वेबसाइट, CRM, ERP, डेटाबेस, फ़ाइलें, सेंसर, भुगतान प्रणाली, API और बाहरी सेवाएँ। इन स्रोतों के डेटा को सही अर्थ, पहचान, सुरक्षा और समय-संदर्भ के साथ जोड़कर उपयोग योग्य बनाना **Data Integration (डेटा एकीकरण)** है।

**Data Pipeline (डेटा पाइपलाइन)** उन चरणों और नियमों की व्यवस्थित शृंखला है जिनसे डेटा स्रोत से गंतव्य तक जाता है। सामान्य प्रवाह है:

1. **Source:** मूल स्रोत की पहचान और अनुमति।
2. **Ingestion:** डेटा प्राप्त करना—फ़ाइल, API, संदेश या डेटाबेस परिवर्तन से।
3. **Validation:** प्रारूप, आवश्यक फ़ील्ड, सीमा और पहचान जाँचना।
4. **Transform:** सफाई, रूपांतरण, मानकीकरण और समृद्धि।
5. **Store:** उपयुक्त डेटाबेस, वेयरहाउस, लेक या अन्य भंडारण में रखना।
6. **Serve:** रिपोर्ट, खोज, एप्लिकेशन या AI Agent को नियंत्रित पहुँच देना।
7. **Observe:** गुणवत्ता, देरी, त्रुटि, लागत और स्रोत-वंशावली देखना।

हर चरण में स्रोत, समय, संस्करण और असफलता का रिकॉर्ड उपयोगी होता है।

## 2. ETL और ELT

| तरीका | क्रम | कहाँ उपयोगी |
|---|---|---|
| ETL | Extract → Transform → Load | लोड करने से पहले नियंत्रित सफाई/रूपांतरण आवश्यक हो |
| ELT | Extract → Load → Transform | पहले कच्चा डेटा सुरक्षित रखकर गंतव्य में रूपांतरण करना हो |

**Extract** में स्रोत से डेटा लिया जाता है। **Transform** में तारीख, मुद्रा, इकाई, नाम, डुप्लिकेट और व्यावसायिक नियम व्यवस्थित होते हैं। **Load** में डेटा गंतव्य में लिखा जाता है।

ELT में मूल/कच्ची प्रति को अलग सुरक्षित रखना पुनःप्रसंस्करण और ऑडिट में मदद कर सकता है। लेकिन कच्चा डेटा भी संवेदनशील हो सकता है; उसे अनिश्चितकाल तक रखना उचित नहीं। न्यूनतम आवश्यक डेटा, उद्देश्य और retention अवधि पहले तय हों।

## 3. Batch, Micro-batch और Streaming

- **Batch:** निश्चित समय या मात्रा पर समूह में डेटा संसाधित करना। दैनिक बिक्री रिपोर्ट इसका उदाहरण है।
- **Micro-batch:** छोटे-छोटे समूहों को नियमित अंतराल पर संसाधित करना।
- **Streaming:** घटनाओं को लगातार प्राप्त और संसाधित करना। उपकरण का नया मापन या नया ऑर्डर इसका उदाहरण है।

Streaming हमेशा आवश्यक नहीं। यदि रिपोर्ट दिन में एक बार पर्याप्त है, तो सरल batch व्यवस्था कम जटिल और कम खर्चीली हो सकती है। तत्काल प्रतिक्रिया आवश्यक होने पर streaming का औचित्य बढ़ता है। Google Cloud Dataflow का आधिकारिक परिचय batch और stream दोनों प्रकार की पाइपलाइन को एक ही processing model से समझाता है। [Google Cloud Dataflow overview](https://docs.cloud.google.com/dataflow/docs/overview)

## 4. Events, Queues और Event Streaming

**Event (घटना)** किसी तथ्य के घटित होने का रिकॉर्ड है—जैसे `InvoiceCreated`, `OrderPaid` या `DocumentUpdated`। एक event में सामान्यतः पहचान-कुंजी, घटना का प्रकार, समय, payload और metadata हो सकते हैं।

**Message Queue** निर्माता और उपभोक्ता को अलग रखती है: भेजने वाला संदेश रखता है और उपभोक्ता अपनी गति से पढ़ता है। **Event Stream** घटनाओं का क्रमबद्ध, टिकाऊ प्रवाह उपलब्ध करा सकती है, जिसे कई उपभोक्ता पढ़ें और आवश्यकता पर पुराने events फिर से संसाधित करें।

Apache Kafka के आधिकारिक दस्तावेज़ event streaming को घटनाएँ पकड़ने, टिकाऊ रूप से रखने, संसाधित करने और अलग-अलग प्रणालियों तक पहुँचाने की तकनीक बताते हैं। [Apache Kafka — Introduction](https://kafka.apache.org/documentation.html)

ध्यान दें: event का timestamp, उसे प्राप्त करने का समय और उसे संसाधित करने का समय अलग हो सकते हैं। इन्हें एक ही मान लेना देर से आने वाली घटनाओं में गलत परिणाम दे सकता है।

## 5. CDC — Change Data Capture

**CDC** डेटाबेस में committed insert, update और delete परिवर्तनों को पकड़ने की विधि है। हर बार पूरा डेटाबेस कॉपी करने के बजाय केवल परिवर्तन आगे भेजे जा सकते हैं।

उदाहरण:

- ग्राहक रिकॉर्ड में पता बदला।
- CDC ने परिवर्तन घटना बनाई।
- खोज सूचकांक और विश्लेषिकी भंडार ने उसे पढ़ा।
- उपभोक्ता ने नया संस्करण लागू किया।

Debezium जैसे उपकरण डेटाबेस परिवर्तनों को event stream के रूप में उपलब्ध करा सकते हैं। इसकी आधिकारिक सामग्री row-level बदलावों और restart के बाद stream से आगे पढ़ने की क्षमता का वर्णन करती है। [Debezium](https://debezium.io/) · [Debezium FAQ](https://debezium.io/documentation/faq/)

CDC अपनाने से पहले transaction log retention, प्रारंभिक snapshot, schema बदलाव, permissions, connector lag और delete propagation की योजना चाहिए। CDC अपने आप हर downstream प्रणाली को सही या तत्काल अद्यतन नहीं करता।

## 6. Schema, Data Contract और Versioning

**Schema** बताता है कि डेटा में कौन-से फ़ील्ड हैं और उनका प्रकार क्या है। **Data Contract** स्रोत और उपभोक्ता के बीच साझा अपेक्षा है—फ़ील्ड, अर्थ, वैध मान, संवेदनशीलता, गुणवत्ता, freshness और बदलाव की नीति।

उदाहरण के लिए `amount` केवल संख्या नहीं: उसकी मुद्रा, कर-स्थिति और decimal precision भी स्पष्ट होनी चाहिए।

अच्छे नियम:

- आवश्यक फ़ील्ड और nullable फ़ील्ड अलग घोषित हों।
- तारीख/समय का timezone स्पष्ट हो।
- मुद्रा और मापन इकाई स्पष्ट हो।
- अज्ञात अतिरिक्त फ़ील्ड पर व्यवहार तय हो।
- breaking बदलाव के लिए नया version या नियंत्रित migration हो।
- पुराने और नए producer/consumer के बीच compatibility test हो।

Schema validation केवल आकार जाँचती है; यह नहीं बताती कि रकम सचमुच सही है या ग्राहक की अनुमति वैध है।

## 7. Orchestration और Scheduling

**Orchestration** तय करता है कि कौन-सा काम कब और किसके बाद चलेगा। उदाहरण: पहले फ़ाइल डाउनलोड, फिर schema validation, फिर transformation, फिर warehouse load, फिर गुणवत्ता जाँच और अंत में रिपोर्ट।

Apache Airflow जैसे orchestrator में workflow को DAG—Directed Acyclic Graph—के रूप में व्यक्त किया जा सकता है। DAG कार्यों और उनकी निर्भरताओं को दिखाता है। [Apache Airflow Documentation](https://airflow.apache.org/docs/)

महत्त्वपूर्ण संचालन नियम:

- स्पष्ट schedule और timezone।
- task timeout और retry सीमा।
- dependency failure पर downstream रोकना।
- पुराने समय का डेटा फिर चलाने के लिए backfill प्रक्रिया।
- एक ही batch दोबारा चलने पर duplicate न बने।
- सफल/असफल run का audit record।
- secrets को code या logs में न रखना।

Retry हर त्रुटि का इलाज नहीं। स्थायी schema error पर बार-बार retry संसाधन बर्बाद कर सकता है; transient network failure पर सीमित exponential backoff उपयोगी हो सकता है।

## 8. Idempotency, Deduplication और Ordering

**Idempotency** का अर्थ है कि एक ही operation दोबारा चलने पर अनचाहा अतिरिक्त प्रभाव न हो। उदाहरण: एक ही invoice event दो बार आने पर भुगतान दो बार दर्ज न हो।

इसे पाने के तरीके:

- स्थिर event ID या idempotency key।
- processed-event ledger।
- unique constraint।
- upsert या version-aware write।
- transaction boundary और reconciliation।

**Deduplication** समान घटना की पुनरावृत्ति पहचानती है। **Ordering** घटनाओं का सही क्रम बनाए रखने का प्रश्न है। अलग partitions या स्रोतों से आने वाली घटनाओं का वैश्विक क्रम स्वतः सुनिश्चित नहीं होता। जहाँ आवश्यक हो, entity key, sequence number या version का उपयोग करें।

किसी प्रणाली में “exactly once” का दावा पूरे end-to-end व्यावसायिक प्रभाव पर लागू है या केवल एक processing boundary पर—यह स्पष्ट करना आवश्यक है। कई डिज़ाइन at-least-once delivery के साथ idempotent consumer बनाते हैं।

## 9. Late Events, Watermarks और समय

Streaming में कोई घटना देर से आ सकती है—नेटवर्क बंद था या उपकरण offline था। **Event time** घटना के घटित होने का समय है; **processing time** संसाधन द्वारा उसे पढ़ने का समय है।

**Window** घटनाओं को समय-खंडों में समूहित करती है। **Watermark** यह अनुमान/सीमा व्यक्त करता है कि किसी event-time अवधि का कितना डेटा आ चुका है। देर से आने वाली घटनाओं के लिए स्वीकार्य सीमा, पुनर्गणना और correction नीति तय करें। वित्तीय या inventory जैसे मामलों में देर से आया बदलाव पुराने परिणाम को संशोधित कर सकता है।

## 10. Data Quality: केवल डेटा पहुँचना पर्याप्त नहीं

डेटा गुणवत्ता के प्रमुख आयाम:

1. **Completeness:** आवश्यक रिकॉर्ड/फ़ील्ड मौजूद हैं?
2. **Validity:** मान तय प्रारूप और सीमा में हैं?
3. **Uniqueness:** जहाँ अपेक्षित है वहाँ डुप्लिकेट नहीं?
4. **Consistency:** अलग प्रणालियों में विरोधाभास तो नहीं?
5. **Timeliness:** डेटा अपेक्षित समय पर पहुँचा?
6. **Accuracy:** मूल वास्तविकता से मेल खाता है?
7. **Integrity:** संबंध, पहचान और संदर्भ सुरक्षित हैं?

हर जाँच के साथ नियम, sample, failure count, severity और owner दर्ज करें। गुणवत्ता परीक्षण को पाइपलाइन के बीच और अंतिम output पर दोनों जगह रखें। केवल “job succeeded” का अर्थ “data correct” नहीं है।

## 11. Storage: Database, Warehouse, Lake और Lakehouse

- **Operational Database:** रोज़मर्रा के लेन-देन और एप्लिकेशन संचालन।
- **Data Warehouse:** संरचित, विश्लेषण-उन्मुख और अक्सर रूपांतरित डेटा।
- **Data Lake:** अलग-अलग प्रारूपों का बड़े पैमाने पर संग्रह; metadata और governance आवश्यक।
- **Lakehouse:** lake के लचीलेपन और warehouse जैसी प्रबंधन/विश्लेषण क्षमताओं को जोड़ने का वास्तुशिल्प दृष्टिकोण।
- **Search/Vector Index:** खोज या semantic retrieval के लिए चुना हुआ प्रतिनिधि डेटा; यह प्रायः मूल स्रोत का विकल्प नहीं।

भंडारण चुनते समय query pattern, transaction आवश्यकता, लागत, retention, backup, access control और recovery लक्ष्य देखें। हर डेटा को हर जगह कॉपी करना लागत और जोखिम दोनों बढ़ाता है।

## 12. AI Agent और RAG Data Pipeline

AI Agent के लिए डेटा पाइपलाइन में सामान्यतः ये चरण हो सकते हैं:

1. अधिकृत दस्तावेज़/डेटा स्रोत पहचानना।
2. अनुमति और स्रोत-स्वामित्व जाँचना।
3. फ़ाइल पढ़ना और OCR/पाठ निष्कर्षण करना।
4. संवेदनशील जानकारी और अनुपयुक्त सामग्री की नीति लागू करना।
5. पाठ को अर्थपूर्ण chunks में बाँटना।
6. embedding model और उसका version दर्ज करना।
7. vector index में document ID, source URI, version और access metadata के साथ लिखना।
8. retrieval पर उपयोगकर्ता/tenant की अनुमति फिर जाँचना।
9. मूल स्रोत से उत्तर का संदर्भ जोड़ना।
10. स्रोत बदलने या अनुमति हटने पर पुनः-index अथवा deletion करना।

Embedding बदलने पर पुराने और नए vector को बिना version नियंत्रण मिलाना retrieval की गुणवत्ता बिगाड़ सकता है। दस्तावेज़ हटाने पर केवल मूल फ़ाइल हटाना पर्याप्त नहीं—cache, chunk store, vector index और backup lifecycle भी नीति के अनुसार संभालें।

## 13. Synchronization और Eventual Consistency

जब एक ही जानकारी कई प्रणालियों में रखी जाती है, तो उन्हें समान स्थिति में रखना कठिन हो सकता है। **Synchronization** का अर्थ बदलावों को प्रणालियों में पहुँचाना है।

**Eventual consistency** में कुछ समय के लिए प्रतियों में अंतर हो सकता है, पर सफल वितरण और प्रसंस्करण के बाद वे अंततः संगत हो सकती हैं। इसके लिए तय करें:

- authoritative source कौन है?
- कौन-सी प्रणाली लिख सकती है?
- conflict होने पर कौन-सा नियम लागू होगा?
- version या timestamp कैसे तुलना होंगे?
- sync lag की सीमा क्या है?
- reconciliation कब और कैसे होगा?

दो प्रणालियों को एक-दूसरे की हर बात का मालिक बना देने से update loops और conflicts बन सकते हैं। एक स्पष्ट source of truth और परिवर्तन-स्वामित्व रखें।

## 14. Privacy, Security और Tenant Isolation

डेटा पाइपलाइन में सुरक्षा केवल transport encryption नहीं है। हर चरण पर जाँचें:

- उद्देश्य और वैध अनुमति।
- न्यूनतम आवश्यक डेटा संग्रह।
- transit और at-rest encryption।
- least-privilege service identities।
- tenant/customer के डेटा का अलगाव।
- secrets manager और credential rotation।
- logs में व्यक्तिगत डेटा/secret का masking।
- retention और deletion की समय-सीमा।
- backup और downstream copies में deletion व्यवहार।
- audit trail और incident response।

किसी AI Agent को केवल इसलिए पूरा warehouse न दें कि उसे कुछ प्रश्नों के उत्तर देने हैं। retrieval के समय भी user-level authorization और row/document-level access लागू होना चाहिए।

## 15. Failure Recovery और Reconciliation

मजबूत पाइपलाइन विफलता को छिपाती नहीं, उसे पहचानती और नियंत्रित करती है।

- **Checkpoint:** आखिरी सफल processing position।
- **Retry:** सीमित और नियंत्रित पुनःप्रयास।
- **Dead-letter queue (DLQ):** बार-बार असफल संदेश अलग सुरक्षित करना।
- **Replay:** सुरक्षित सीमा से events दोबारा पढ़ना।
- **Backfill:** पुराने समय/डेटा का पुनःप्रसंस्करण।
- **Reconciliation:** स्रोत और गंतव्य के totals/IDs/versions का मिलान।

उदाहरण: स्रोत में 10,000 रिकॉर्ड थे, गंतव्य में 9,998 पहुँचे। केवल green job status पर भरोसा न करें; missing IDs खोजें, कारण दर्ज करें और नियंत्रित सुधार करें।

## 16. Observability और Data Lineage

तीन स्तरों पर निगरानी करें:

- **Pipeline health:** run status, duration, retries, backlog, throughput।
- **Data health:** freshness, row counts, null rate, duplicate rate, schema drift।
- **Business health:** totals, reconciliation difference, stale records, failed downstream action।

**Data Lineage** बताता है कि डेटा कहाँ से आया, किन चरणों से गुज़रा और कहाँ पहुँचा। इससे त्रुटि की जाँच, प्रभाव विश्लेषण और उत्तरदायित्व बेहतर होता है। [Google Cloud — Data Lineage](https://docs.cloud.google.com/dataflow/docs/guides/lineage)

## 17. एक व्यावहारिक संदर्भ-आर्किटेक्चर

किसी काल्पनिक संगठन में CRM, billing database और दस्तावेज़ भंडार से डेटा आता है। batch ingestion पुराने रिकॉर्ड लाती है; CDC नए database बदलाव पकड़ता है; message stream events वितरित करती है; validation और transformation नियम लागू करते हैं; warehouse विश्लेषण देता है; RAG index अधिकृत दस्तावेज़ खोजता है; monitoring और lineage पूरे प्रवाह का रिकॉर्ड रखते हैं।

इस architecture को अपनाने से पहले मात्रा, latency, बजट, संवेदनशीलता, कानूनी आधार, recovery लक्ष्य और टीम की संचालन क्षमता का आकलन आवश्यक है। हर संगठन को Kafka, CDC या streaming की जरूरत नहीं होती।

## 18. कार्यान्वयन जाँच-सूची

- [ ] हर स्रोत और डेटा-मालिक की पहचान।
- [ ] उपयोग का उद्देश्य, अनुमति और retention नीति।
- [ ] source of truth और data contract।
- [ ] batch/stream का तर्कसंगत चयन।
- [ ] schema validation और quality thresholds।
- [ ] idempotency, deduplication और ordering नियम।
- [ ] retry, checkpoint, DLQ, replay और backfill।
- [ ] access control, encryption और tenant isolation।
- [ ] lineage, metrics, logs और alerts।
- [ ] deletion propagation और backup recovery test।
- [ ] source-to-target reconciliation।
- [ ] AI retrieval में permission-aware filtering।
- [ ] लागत और operational ownership।

## 19. SRI के संदर्भ में प्रमाण-सीमा

यह भाग डेटा पाइपलाइन और AI Agent data integration का शैक्षिक संदर्भ है। इसमें बताए गए Kafka, Debezium, Airflow, Dataflow, CDC, RAG ingestion या governance ढाँचे के वर्णन से यह सिद्ध नहीं होता कि SRI में ये सेवाएँ स्थापित, जुड़ी हुई, चालू, सुरक्षित या production-tested हैं। किसी SRI प्रणाली के लिए वास्तविक स्थिति तभी कही जा सकती है जब संबंधित repository/configuration, runtime logs, परीक्षण परिणाम, access controls और स्वतंत्र सत्यापन उपलब्ध हों।

इस लेख को किसी उत्पाद की बिक्री-तैयारी, ग्राहक डेटा के उपयोग की अनुमति, कानूनी अनुपालन या वास्तविक आय का प्रमाण न माना जाए।

## 20. निष्कर्ष

विश्वसनीय AI Agent केवल अच्छे model पर निर्भर नहीं करता। उसे सही स्रोत, स्पष्ट data contract, गुणवत्ता जाँच, सुरक्षित synchronization, विफलता से पुनर्प्राप्ति और traceable lineage चाहिए। सरलतम पर्याप्त पाइपलाइन से शुरू करें; मापे गए कारण के बिना जटिल streaming architecture न जोड़ें।

## आधिकारिक संदर्भ

1. [Google Cloud Dataflow — Overview](https://docs.cloud.google.com/dataflow/docs/overview)
2. [Google Cloud Dataflow — Data Pipelines](https://docs.cloud.google.com/dataflow/docs/guides/data-pipelines)
3. [Apache Kafka — Documentation](https://kafka.apache.org/documentation.html)
4. [Debezium — Change Data Capture](https://debezium.io/)
5. [Debezium — FAQ](https://debezium.io/documentation/faq/)
6. [Apache Airflow — Documentation](https://airflow.apache.org/docs/)
7. [Google Cloud — Data Lineage](https://docs.cloud.google.com/dataflow/docs/guides/lineage)
