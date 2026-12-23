# भाग 198 — AI Agent Cost Engineering, FinOps, Resource Optimization एवं Sustainable AI Operations

![AI लागत, उपयोग, मूल्य और पर्यावरणीय प्रभाव का नियंत्रण चक्र](../assets/diagrams/part-198-ai-agent-cost-finops-sustainable-operations.svg)

## 1. परिचय

AI Agent चलाने की लागत केवल model API के token bill तक सीमित नहीं होती। इसमें inference, GPU/CPU, memory, storage, vector database, retrieval, network, observability, security, human review, software licences, backups और संचालन का श्रम भी शामिल हो सकता है।

**Cost Engineering** का अर्थ है लागत को शुरू से मापना, उसकी वजह समझना, विकल्पों की तुलना करना और गुणवत्ता/सुरक्षा घटाए बिना अनावश्यक खर्च कम करना। **FinOps** engineering, finance और business के बीच साझा अनुशासन है, जिसमें तकनीकी उपयोग को व्यावसायिक मूल्य और वित्तीय जवाबदेही से जोड़ा जाता है। FinOps Foundation के अनुसार AI भी FinOps का एक scope है; tokens के साथ सफल परिणाम की लागत देखना अधिक उपयोगी है। [FinOps Framework](https://www.finops.org/framework/) [AI FinOps Overview](https://www.finops.org/wg/finops-for-ai-overview/)

## 2. AI Agent की लागत कहाँ बनती है?

| लागत-श्रेणी | उदाहरण | मापन का आधार |
|---|---|---|
| Model inference | Input/output tokens, image/audio requests | API usage और provider bill |
| Compute | GPU, CPU, RAM, VM/container | समय, क्षमता और utilization |
| Retrieval | Embedding, vector search, reranking | queries, vectors, compute |
| Data | Object storage, database, backup | GB-month, I/O, retention |
| Network | Egress, API transfer | GB और request count |
| Platform | Logs, traces, monitoring, orchestration | ingest volume, retention |
| Security | Scanning, identity, key management | licences और usage |
| Human operations | Review, exception handling, support | वास्तविक श्रम-समय |
| Reliability | Redundancy, recovery, test environments | reserved capacity और drills |

किसी provider का invoice केवल उसी provider के billable items दिखाता है। पूर्ण लागत निकालने के लिए अन्य vendors, shared infrastructure और human work को भी शामिल करना पड़ सकता है।

## 3. लागत मापन की मूल इकाइयाँ

पहले मापने योग्य denominator चुनें:
- प्रति API request;
- प्रति Agent task;
- प्रति सफल और स्वीकार किया गया परिणाम;
- प्रति ग्राहक या सक्रिय seat;
- प्रति 1,000 दस्तावेज़;
- प्रति workflow या resolved case।

सबसे महत्वपूर्ण अंतर है **प्रति token लागत** और **प्रति सफल परिणाम लागत** में। कम token खर्च करने वाला Agent यदि गलत उत्तर दे और task दोहराना पड़े, तो कुल लागत अधिक हो सकती है। FinOps Foundation Unit Economics में लागत को प्रति request, customer, case या token जैसे परिभाषित units से जोड़ने की सलाह देता है। [Unit Economics](https://framework.finops.org/framework/capabilities/unit-economics/)

### सरल गणना

`प्रति सफल परिणाम लागत = उस अवधि की कुल संबद्ध लागत ÷ उसी अवधि के सफल, स्वीकार किए गए परिणाम`

उदाहरण (केवल समझाने के लिए): यदि किसी परीक्षण अवधि में कुल संबद्ध खर्च ₹2,400 है और 120 परिणाम गुणवत्ता-जाँच में स्वीकार हुए, तो:

`₹2,400 ÷ 120 = ₹20 प्रति स्वीकार परिणाम`

यह काल्पनिक गणना है, SRI का वास्तविक खर्च, बिक्री मूल्य या आय नहीं।

## 4. लागत की दृश्यता और Allocation

बिना सही attribution के यह पता नहीं चलता कि खर्च किस product, environment, customer या team ने किया। प्रत्येक workload को उपयुक्त metadata दें:
- project / product;
- environment (dev, test, staging, production);
- owner और cost centre;
- model/provider;
- workload या feature;
- customer/tenant ID का सुरक्षित, गैर-व्यक्तिगत रूप;
- data retention और region।

जहाँ खर्च साझा हो, वहाँ allocation का नियम लिखें—जैसे वास्तविक usage, compute time, request count या स्पष्ट रूप से परिभाषित अनुपात। अनुमानित allocation को वास्तविक provider invoice न कहें। FinOps Allocation guidance tags, labels और साझा लागत के पारदर्शी नियमों पर बल देती है। [FinOps Allocation](https://framework.finops.org/framework/capabilities/allocation/)

## 5. Budget, Forecast और Guardrails

तीन अलग बातें दर्ज करें:
1. **Budget:** अधिकतम स्वीकृत खर्च सीमा।
2. **Forecast:** वर्तमान usage के आधार पर संभावित खर्च।
3. **Actual:** invoice या usage export से प्रमाणित वास्तविक खर्च।

उदाहरणात्मक नियंत्रण:
- दैनिक/मासिक खर्च सीमा;
- प्रति task token limit;
- model/API request rate limit;
- GPU runtime ceiling;
- alert threshold;
- anomaly पर नई non-essential jobs रोकना;
- खर्च सीमा के पास human approval;
- emergency shutdown और पुनःचालू करने का अधिकृत व्यक्ति।

Budget alert अपने आप खर्च रोकता है—ऐसा न मानें। वास्तविक enforcement के लिए provider/service की verified quota, application-level guard और परीक्षण आवश्यक हैं।

## 6. Model Selection और Routing

हर task के लिए सबसे बड़ा या सबसे महँगा model चुनना आवश्यक नहीं। पर केवल कम कीमत के आधार पर model चुनना भी सही नहीं।

तुलना में देखें:
- task success और factual accuracy;
- safety और refusal behavior;
- latency और throughput;
- input/output token usage;
- retry तथा failure rate;
- privacy, data residency और provider terms;
- fallback की लागत;
- human review की आवश्यकता।

कम जोखिम वाले सरल task के लिए छोटा model पर्याप्त हो सकता है; उच्च प्रभाव वाले task में अधिक सक्षम model या human review उचित हो सकता है। Model routing के नियम version-controlled हों और quality regression पर route वापस बदला जा सके।

## 7. Token और Prompt Efficiency

- System prompt में अनावश्यक दोहराव घटाएँ।
- Conversation history को नीति के अनुसार summarize करें; जरूरी संदर्भ न हटाएँ।
- Retrieval से केवल प्रासंगिक passages भेजें।
- Output length और schema सीमित करें।
- Tool calls को दोहराने से पहले idempotency और prior result जाँचें।
- Retry में exponential backoff और अधिकतम प्रयास तय करें।
- Cache केवल तब करें जब privacy, freshness और tenant isolation सुरक्षित हों।
- Batch processing तभी अपनाएँ जब latency आवश्यकता अनुमति दे।

Token reduction का मूल्यांकन task quality और पुनःप्रयास सहित करें। गलत या अधूरा परिणाम देकर token बचाना optimization नहीं है।

## 8. Compute और Infrastructure Optimization

- वास्तविक utilization के आधार पर CPU/GPU/RAM right-size करें।
- Idle development resources बंद या scale down करें।
- Queue और concurrency को hardware capacity से जोड़ें।
- छोटे batch और बड़े batch के latency/cost trade-off को मापें।
- Autoscaling के साथ maximum capacity और budget ceiling रखें।
- GPU memory, utilization, queue wait और throughput मापें।
- Model quantization या caching से पहले quality और security regression test करें।
- Persistent storage और backup retention को आवश्यकता के अनुसार रखें।

Reserved/committed capacity केवल स्थिर, मापे गए उपयोग और exit terms समझने के बाद चुनें। छूट के लिए खरीदी गई क्षमता यदि खाली पड़ी रहे तो कुल खर्च बढ़ सकता है।

## 9. Retrieval, Embeddings और Data Storage

RAG Agent में खर्च सिर्फ answer generation का नहीं:
- source parsing और chunking;
- embedding creation और refresh;
- vector database storage;
- similarity search;
- reranking;
- document versioning;
- access-control filtering;
- index backup और rebuild।

हर document update पर पूरा corpus दोबारा embed करना आवश्यक है या नहीं—यह architecture पर निर्भर करता है। Incremental update, deduplication, lifecycle policy और stale-index cleanup की जाँच करें। पुराने index को हटाने से पहले restore और traceability की जरूरत समझें।

## 10. Caching, Batching और Queue Design

**Caching:** बार-बार आने वाले समान, गैर-व्यक्तिगत और अभी भी वैध परिणामों के लिए उपयोगी हो सकती है। Cache key में tenant, permissions, model/prompt version और data freshness शामिल न हों तो एक ग्राहक का डेटा दूसरे को दिख सकता है।

**Batching:** अधिक throughput और कम overhead दे सकती है, लेकिन response latency बढ़ सकती है।

**Queueing:** traffic spikes को नियंत्रित करती है। Queue depth, age, retry count और dead-letter queue पर alert रखें। पुराने काम को अनिश्चित समय तक queue में रखना सेवा-गुणवत्ता बिगाड़ सकता है।

## 11. Reliability बनाम Cost

सबसे सस्ता architecture हमेशा सर्वोत्तम नहीं। High availability, backups, security, observability और human review की लागत का मूल्य जोखिम के संदर्भ में समझें। लागत घटाने के नाम पर आवश्यक backups, security checks या safety review हटाना अनुचित है।

लागत optimization के साथ इनका संतुलन रखें:
- availability और recovery objectives;
- data integrity;
- privacy और access control;
- response quality;
- safety;
- customer commitments।

## 12. Sustainable AI Operations

Sustainable computing में ऊर्जा, hardware lifecycle, water/cooling और emissions का प्रभाव भी देखा जाता है। जहाँ विश्वसनीय data उपलब्ध हो, वहाँ energy use और carbon impact दर्ज करें। जहाँ data उपलब्ध न हो, अनुमान को अनुमान ही लिखें।

व्यावहारिक कदम:
- केवल आवश्यक workload चलाएँ;
- idle compute और duplicate processing घटाएँ;
- right-sized model और infrastructure चुनें;
- storage और logs की retention आवश्यकता तय करें;
- efficient scheduling और batching पर विचार करें;
- provider की sustainability disclosures और measurement boundaries जाँचें;
- cost, latency, quality और environmental impact के trade-offs दर्ज करें।

FinOps Foundation की Sustainability capability technology usage का पर्यावरणीय प्रभाव मापने और cost/performance/sustainability के बीच trade-offs स्पष्ट करने की सलाह देती है। [FinOps Sustainability](https://www.finops.org/framework/capabilities/sustainability/)

## 13. Cost Anomaly Detection

अचानक खर्च बढ़ने के संभावित कारण:
- runaway loop या Agent self-calling;
- prompt या context size में बदलाव;
- retry storm;
- compromised API key;
- traffic spike या abuse;
- vector index rebuild;
- गलत autoscaling;
- model/provider pricing change;
- logs या data egress में उछाल।

प्रतिक्रिया क्रम: alert → scope पहचानें → सुरक्षित रूप से workload सीमित करें → credentials/permissions जाँचें → usage और invoices reconcile करें → root cause दर्ज करें → सुधार और पुनःपरीक्षण करें। किसी लागत anomaly को स्वतः fraud या breach घोषित न करें; प्रमाण जाँचें।

## 14. AI FinOps Dashboard के आवश्यक संकेतक

| संकेतक | अर्थ |
|---|---|
| Total actual spend | सत्यापित वास्तविक खर्च |
| Forecast vs budget | अनुमान और सीमा का अंतर |
| Cost per request | प्रति अनुरोध लागत |
| Cost per accepted outcome | प्रति स्वीकार परिणाम लागत |
| Input/output tokens | उपयोग की मात्रा |
| Retry / failure rate | दोहराव और विफलता |
| GPU/CPU utilization | संसाधन उपयोग |
| p50 / p95 latency | सामान्य और उच्च latency |
| Cache hit rate | cache से पूरे हुए अनुरोध |
| Energy / emissions estimate | पद्धति सहित पर्यावरणीय अनुमान |

हर metric के साथ source, unit, time window, allocation method और confidence दर्ज करें। अधूरा data शून्य नहीं होता।

## 15. व्यावहारिक Cost Review Checklist

- [ ] सभी model, cloud, SaaS, GPU और data costs की सूची बनी है।
- [ ] प्रत्येक workload का owner और environment पहचाना गया है।
- [ ] Invoice और usage export की तारीख/अवधि मेल खाती है।
- [ ] अनुमानित और वास्तविक खर्च अलग रखे गए हैं।
- [ ] प्रति सफल परिणाम की परिभाषा और denominator स्पष्ट है।
- [ ] Budget alerts और hard limits का व्यवहार परीक्षण किया गया है।
- [ ] Retry, loop और abuse controls लागू होने का प्रमाण है।
- [ ] Model routing quality evaluation से जुड़ा है।
- [ ] Caching में tenant isolation और freshness सुरक्षित हैं।
- [ ] Backups, security और safety controls को अनावश्यक रूप से नहीं हटाया गया।
- [ ] Sustainability metrics की सीमा और अनुमान-पद्धति लिखी है।
- [ ] Optimization के पहले और बाद का तुलनात्मक प्रमाण सुरक्षित है।

## 16. Cost Record का नमूना

| Field | क्या दर्ज करें |
|---|---|
| Period | आरंभ/समाप्ति और timezone |
| Workload | Agent, product या feature |
| Cost source | Invoice, usage export, internal estimate |
| Currency | INR, USD आदि |
| Direct cost | API, compute, storage |
| Shared cost | Allocation method सहित |
| Human operations | समय और दर का स्रोत |
| Workload volume | requests/tasks/documents |
| Accepted outcomes | स्पष्ट acceptance rule |
| Unit cost | formula और denominator |
| Quality guardrail | evaluation परिणाम |
| Sustainability | measured या estimated |
| Evidence status | VERIFIED / ESTIMATED / INCOMPLETE |

## 17. SRI के संदर्भ में प्रमाण की सीमा

यह भाग FinOps और Sustainable AI Operations का शैक्षिक ढाँचा है। इससे यह सिद्ध नहीं होता कि SRI के किसी Agent या product का वास्तविक GPU खर्च, token खर्च, cloud invoice, प्रति सफल परिणाम लागत, carbon footprint, budget enforcement या सकारात्मक unit economics मापे गए हैं।

ऐसे दावों के लिए provider invoices, usage exports, resource metrics, task acceptance records, cost allocation rules और पुनरुत्पादित गणना चाहिए। वास्तविक भुगतान या आय का दावा केवल संबंधित authoritative financial record से मिलान के बाद किया जाना चाहिए। लागत का अनुमान, बिक्री, settled income या लाभ का प्रमाण नहीं है।

## 18. निष्कर्ष

AI cost engineering का क्रम है: **मापें → लागत आवंटित करें → मूल्य से जोड़ें → बजट तय करें → optimize करें → गुणवत्ता और सुरक्षा जाँचें → परिणाम फिर मापें।**

सही लक्ष्य केवल सबसे कम खर्च नहीं, बल्कि सुरक्षित, विश्वसनीय और उपयोगी परिणाम को उचित लागत तथा जिम्मेदार संसाधन उपयोग के साथ उपलब्ध कराना है।

## सार्वजनिक संदर्भ

1. [FinOps Framework Overview](https://www.finops.org/framework/)
2. [FinOps Foundation — AI FinOps Overview](https://www.finops.org/wg/finops-for-ai-overview/)
3. [FinOps — Unit Economics](https://framework.finops.org/framework/capabilities/unit-economics/)
4. [FinOps — Allocation](https://framework.finops.org/framework/capabilities/allocation/)
5. [FinOps — Sustainability](https://www.finops.org/framework/capabilities/sustainability/)
6. [FinOps — Usage Optimization](https://www.finops.org/framework/capabilities/usage-optimization/)

---
**श्रृंखला स्थिति:** भाग 198 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
