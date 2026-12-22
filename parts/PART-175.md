# भाग 175 — AI अवसंरचना की मापनीयता, GPU/क्लाउड संसाधन प्रबंधन, ऊर्जा दक्षता एवं सतत कंप्यूटिंग
*(AI Infrastructure Scalability, GPU/Cloud Resource Management, Energy Efficiency and Sustainable Computing)*

![AI अवसंरचना, GPU संसाधन, ऊर्जा दक्षता और सतत कंप्यूटिंग का चित्र](../assets/diagrams/part-175-ai-infrastructure-sustainable-computing.svg)

## भूमिका

कृत्रिम बुद्धिमत्ता (AI) के मॉडल और सेवाएँ केवल एल्गोरिदम से नहीं चलतीं। उन्हें डेटा भंडारण, CPU, GPU, मेमोरी, नेटवर्क, बिजली, शीतलन, सॉफ्टवेयर, सुरक्षा और संचालन-कर्मियों की आवश्यकता होती है। जैसे-जैसे उपयोगकर्ता और कार्यभार बढ़ते हैं, अवसंरचना को इस तरह बढ़ाना पड़ता है कि सेवा विश्वसनीय रहे, लागत नियंत्रित हो और ऊर्जा तथा पर्यावरण पर अनावश्यक दबाव न पड़े।

**AI अवसंरचना (AI Infrastructure)** वह संपूर्ण तकनीकी आधार है जिस पर डेटा तैयारी, मॉडल प्रशिक्षण, मूल्यांकन, अनुमान (inference), तैनाती और निगरानी चलती है। **मापनीयता (Scalability)** का अर्थ है बढ़ती या बदलती माँग के अनुसार क्षमता को उचित ढंग से समायोजित करना। **सतत कंप्यूटिंग (Sustainable Computing)** संसाधनों का ऐसा उपयोग है जो ऊर्जा, पानी, सामग्री, उत्सर्जन, लागत और सामाजिक प्रभावों को ध्यान में रखता है।

यह लेख शैक्षिक परिचय है। इससे SRI में किसी सक्रिय GPU क्लस्टर, डेटा सेंटर, ऊर्जा-कुशल AI सुविधा या उत्पादन-स्तरीय क्लाउड अवसंरचना का दावा नहीं किया जाता।

## 1. AI अवसंरचना के मुख्य घटक

एक AI सेवा में निम्न परतें हो सकती हैं:

- **Compute:** CPU, GPU, TPU या अन्य accelerator।
- **Memory:** RAM, GPU memory और cache।
- **Storage:** datasets, model weights, checkpoints, logs और backups।
- **Network:** servers, storage और users के बीच डेटा संचार।
- **Software:** operating system, drivers, libraries, runtime और orchestration।
- **Platform:** job scheduler, model registry, deployment और monitoring।
- **Power and cooling:** बिजली वितरण, UPS, ताप नियंत्रण और वायु/द्रव शीतलन।
- **People and process:** क्षमता नियोजन, सुरक्षा, संचालन और incident response।

किसी एक घटक की सीमा पूरी सेवा की गति और विश्वसनीयता को सीमित कर सकती है।

## 2. प्रशिक्षण और अनुमान के कार्यभार में अंतर

AI का प्रशिक्षण (training) और उपयोग के समय अनुमान (inference) अलग प्रकार के संसाधन माँग सकते हैं।

**Training** में बड़े datasets पर अनेक चरणों में गणना, gradients, optimizer state और checkpoints शामिल हो सकते हैं। इसमें GPU memory, compute throughput और तेज़ storage महत्वपूर्ण होते हैं।

**Inference** में तैयार मॉडल से प्रश्नों या इनपुट का उत्तर उत्पन्न होता है। यहाँ latency, concurrent requests, batch size, context length, memory bandwidth और सेवा की उपलब्धता महत्वपूर्ण हो सकती है।

इसलिए प्रशिक्षण के लिए उपयुक्त मशीन जरूरी नहीं कि ऑनलाइन अनुमान के लिए भी सर्वोत्तम हो। क्षमता का चयन वास्तविक workload measurement से होना चाहिए।

## 3. CPU, GPU और अन्य Accelerators

CPU सामान्य उद्देश्य के कार्यों, नियंत्रण, preprocessing और अनेक छोटे या विविध कार्यों के लिए उपयोगी है। GPU समानांतर गणना के कारण अनेक AI workloads में तेज़ी दे सकता है। अन्य accelerators विशिष्ट कार्यों और सॉफ्टवेयर पारिस्थितिकी के अनुसार लाभ दे सकते हैं।

चयन के समय देखें:

- वास्तविक workload और गणना प्रकार।
- उपलब्ध memory तथा memory bandwidth।
- मॉडल आकार और batch आकार।
- software/library compatibility।
- नेटवर्क और multi-device communication।
- बिजली, लागत, उपलब्धता और support।
- उपयोग अवधि और कुल स्वामित्व लागत।

सिर्फ accelerator की सैद्धांतिक गति देखकर निर्णय नहीं लेना चाहिए। वास्तविक मॉडल, डेटा और सॉफ्टवेयर के साथ benchmark आवश्यक है।

## 4. GPU Memory और मॉडल आकार

GPU memory में मॉडल के weights के अतिरिक्त activations, gradients, optimizer state, temporary buffers और inference cache भी स्थान लेते हैं।

Training में mixed precision, gradient checkpointing, accumulation और model parallelism जैसे उपाय memory दबाव घटा सकते हैं, लेकिन इनके अपने trade-offs हैं।

Inference में context length, concurrent users और key-value cache memory की माँग बढ़ा सकते हैं। इसलिए मॉडल का आकार ही कुल memory आवश्यकता नहीं बताता।

Memory अनुमान में सुरक्षा मार्जिन रखें और वास्तविक peak usage मापें।

## 5. मापनीयता के प्रकार

- **Vertical scaling:** एक मशीन को अधिक CPU, memory या accelerator क्षमता देना।
- **Horizontal scaling:** कई मशीनों या instances में workload बाँटना।
- **Elastic scaling:** माँग के अनुसार क्षमता बढ़ाना या घटाना।
- **Geographic scaling:** अलग क्षेत्रों में सेवाएँ उपलब्ध कराना, जहाँ इसकी वास्तविक आवश्यकता हो।

Vertical scaling सरल हो सकती है, लेकिन मशीन की सीमा और single point of failure बनी रह सकती है। Horizontal scaling अधिक क्षमता और resilience दे सकती है, लेकिन networking, coordination और संचालन जटिल होते हैं। हर workload को समान रूप से scale नहीं किया जा सकता।

## 6. Distributed Training

बड़े मॉडल या datasets के लिए अनेक accelerators पर प्रशिक्षण किया जा सकता है।

मुख्य पद्धतियाँ:

- **Data Parallelism:** मॉडल की प्रतियाँ अलग डेटा batches पर काम करती हैं और gradients समन्वित होते हैं।
- **Tensor Parallelism:** मॉडल के कुछ tensor operations कई devices में बाँटे जाते हैं।
- **Pipeline Parallelism:** मॉडल की परतें अलग devices पर रखी जाती हैं।
- **Hybrid Parallelism:** एक से अधिक पद्धतियों का संयोजन।

Distributed training में communication overhead, synchronization, network topology और straggler devices प्रदर्शन को प्रभावित कर सकते हैं। अधिक GPU जोड़ने से गति हमेशा समान अनुपात में नहीं बढ़ती।

## 7. Storage और डेटा प्रवाह

AI workload में storage की गति और डेटा की गुणवत्ता दोनों महत्वपूर्ण हैं।

- datasets को स्पष्ट संस्करण और schema दें।
- training और inference के डेटा पथ अलग आवश्यकताओं के अनुसार बनाएँ।
- hot, warm और cold storage स्तरों का उपयोग जरूरत के अनुसार करें।
- checkpoint और model artifact की अखंडता जाँचें।
- backup और restore का अभ्यास करें।
- logs में संवेदनशील डेटा का अनावश्यक संग्रह न करें।
- retention और deletion नियम लागू करें।

यदि GPU डेटा की प्रतीक्षा कर रहा है, तो केवल अधिक GPU खरीदना समस्या हल नहीं करेगा। Data pipeline और storage bottleneck पहले मापें।

## 8. नेटवर्क और संचार

Distributed AI में network bandwidth, latency, packet loss और topology का प्रभाव पड़ता है। कई devices के बीच gradients या tensors का आदान-प्रदान प्रशिक्षण समय बढ़ा सकता है।

उपयुक्त network design में:

- compute और storage के बीच आवश्यक throughput।
- सुरक्षित segmentation और access control।
- monitoring तथा congestion visibility।
- redundancy और failure handling।
- encryption और identity controls।

Network performance को वास्तविक job के दौरान मापें; केवल link की advertised speed पर्याप्त नहीं।

## 9. Cloud, On-Premises और Hybrid विकल्प

**Cloud** में माँग के अनुसार संसाधन लेना आसान हो सकता है और प्रारंभिक hardware निवेश कम हो सकता है। लेकिन लगातार उपयोग, data transfer, storage, support और idle resources लागत बढ़ा सकते हैं।

**On-premises** व्यवस्था में hardware और डेटा पर अधिक प्रत्यक्ष नियंत्रण हो सकता है, लेकिन खरीद, बिजली, cooling, maintenance और क्षमता-उपयोग की जिम्मेदारी संस्था पर रहती है।

**Hybrid** मॉडल कुछ workloads को स्थानीय और कुछ को cloud में रख सकता है। इससे flexibility मिलती है, पर identity, networking, data movement और governance जटिल हो सकते हैं।

कोई एक विकल्प सभी संस्थाओं के लिए सर्वोत्तम नहीं है। निर्णय workload profile, डेटा संवेदनशीलता, नियामक दायित्व, कौशल, लागत और उपलब्धता पर आधारित होना चाहिए।

## 10. कुल स्वामित्व लागत (TCO)

AI संसाधन की लागत केवल GPU की कीमत या cloud hourly rate नहीं है।

TCO में शामिल हो सकते हैं:

- compute किराया या hardware depreciation।
- बिजली और cooling।
- storage और backup।
- network तथा data egress।
- software licences और support।
- कर्मचारी और संचालन समय।
- security, compliance और audit।
- downtime, capacity reserve और replacement।

Cloud में खर्च का मूल्यांकन करते समय idle instances, unattached storage, logs, snapshots और data transfer भी देखें। On-premises में utilization कम होने पर खरीदी गई क्षमता निष्क्रिय रह सकती है।

## 11. क्षमता नियोजन और Benchmarking

Capacity planning का उद्देश्य अनुमान को माप और प्रमाण से जोड़ना है।

एक व्यावहारिक क्रम:

1. उपयोगकर्ता, requests और job प्रकार पहचानें।
2. औसत और peak workload मापें।
3. latency, throughput और memory के लक्ष्य तय करें।
4. representative dataset और model से benchmark करें।
5. bottleneck पहचानें।
6. लागत और ऊर्जा प्रति कार्य मापें।
7. growth और failure के लिए reserve रखें।
8. समय-समय पर पुनःमापन करें।

Benchmark में model version, hardware, software, batch size, context length, precision, concurrency और measurement अवधि दर्ज होनी चाहिए। अलग परिस्थितियों के आँकड़ों की सीधी तुलना भ्रामक हो सकती है।

## 12. ऊर्जा दक्षता के माप

AI संसाधन की ऊर्जा दक्षता को अलग-अलग स्तरों पर मापा जा सकता है:

- कुल ऊर्जा (kWh)।
- प्रति request ऊर्जा।
- प्रति token ऊर्जा।
- प्रति training run ऊर्जा।
- प्रति उपयोगी परिणाम ऊर्जा।
- utilization के अनुपात में ऊर्जा।
- data center स्तर पर Power Usage Effectiveness (PUE)।

PUE कुल data center energy और IT equipment energy का अनुपात है। यह सुविधा की ऊर्जा overhead समझने में मदद करता है, लेकिन अकेले AI workload की दक्षता, renewable energy की हिस्सेदारी या कुल पर्यावरणीय प्रभाव नहीं बताता।

माप की सीमा, समयावधि और उपकरण स्पष्ट रूप से दर्ज होने चाहिए।

## 13. ऊर्जा और कार्बन प्रभाव

AI computing का पर्यावरणीय प्रभाव केवल server electricity तक सीमित नहीं है। इसमें hardware निर्माण, खनिज और सामग्री, परिवहन, भवन, cooling water, बिजली उत्पादन का स्रोत और उपकरणों का जीवन-अंत शामिल हो सकता है।

सही आकलन के लिए:

- ऊर्जा स्रोत और समय के अनुसार carbon intensity समझें।
- hardware lifecycle और embodied emissions पर विचार करें।
- cooling water तथा स्थानीय जल तनाव का संदर्भ लें।
- उपकरणों का जीवनकाल बढ़ाने और मरम्मत को प्राथमिकता दें।
- e-waste के सुरक्षित पुनर्चक्रण/निपटान की योजना रखें।
- दावे की सीमा और गणना पद्धति प्रकाशित करें।

“Green AI” का दावा केवल कम बिजली उपयोग या renewable energy खरीदने से पूर्ण नहीं हो जाता; व्यापक जीवनचक्र देखना चाहिए।

## 14. दक्षता बढ़ाने के उपाय

कुछ तकनीकी उपाय उपयोगी हो सकते हैं:

- **Quantization:** weights या computations की precision घटाना।
- **Pruning:** कम उपयोगी parameters या संरचना हटाना।
- **Distillation:** बड़े मॉडल से छोटे मॉडल को व्यवहार सिखाना।
- **Batching:** कई requests को साथ संसाधित करना।
- **Caching:** दोहराए जाने वाले परिणाम या intermediate computation का पुनः उपयोग।
- **Efficient architectures:** कार्य के लिए उपयुक्त कम संसाधन वाले मॉडल चुनना।
- **Right-sizing:** आवश्यकता से अधिक compute न चलाना।
- **Autoscaling:** माँग कम होने पर अनावश्यक instances बंद करना।

हर उपाय गुणवत्ता, latency, memory, सुरक्षा और ऊर्जा पर अलग प्रभाव डाल सकता है। बदलाव के बाद परिणाम फिर से मापना चाहिए।

## 15. Scheduling और संसाधन साझा करना

Job scheduler अलग-अलग प्रशिक्षण और inference jobs को उपलब्ध compute पर व्यवस्थित कर सकता है।

योजना में priority, deadline, fairness, quota और resource reservation शामिल हो सकते हैं। कम प्राथमिकता वाले jobs को उपलब्ध खाली समय में चलाना उपयोगी हो सकता है, लेकिन उच्च प्राथमिकता वाले कार्यों की विश्वसनीयता प्रभावित नहीं होनी चाहिए।

GPU sharing, partitioning या time-slicing से उपयोगिता बढ़ सकती है; पर isolation, performance interference और security का परीक्षण आवश्यक है।

## 16. विश्वसनीयता और Fault Tolerance

AI workloads लंबे समय तक चल सकते हैं और कई घटकों पर निर्भर होते हैं। इसलिए failure की तैयारी जरूरी है।

- नियमित checkpoints।
- पुनःआरंभ योग्य jobs।
- redundant storage और tested backups।
- health checks और alerting।
- सीमित retry और backoff।
- capacity reserve।
- सुरक्षित fallback model या manual mode।
- स्पष्ट recovery time और recovery point लक्ष्य।

Checkpoint फाइल होना पर्याप्त नहीं; उससे job को सफलतापूर्वक restore करने का अभ्यास भी होना चाहिए।

## 17. Kubernetes और Orchestration का परिचय

Container orchestration platform containers को deploy, schedule और manage करने में मदद कर सकता है। Kubernetes जैसे प्लेटफॉर्म में GPU resources को उपलब्ध कराने के लिए device plugins, resource requests/limits और node configuration की आवश्यकता हो सकती है।

Orchestration अपने आप लागत-कुशलता या सुरक्षा सुनिश्चित नहीं करता। सही quotas, namespaces, access control, network policy, monitoring, upgrades और operational expertise आवश्यक हैं।

छोटे workload के लिए सरल managed service अधिक उपयुक्त हो सकती है; जटिल platform अपनाना हमेशा लाभकारी नहीं।

## 18. Observability और संचालन संकेतक

सतत संचालन के लिए तीन प्रकार की जानकारी उपयोगी है:

- **Metrics:** utilization, latency, throughput, queue depth, memory, power और cost।
- **Logs:** घटनाओं और त्रुटियों का संदर्भ।
- **Traces:** अनुरोध के विभिन्न घटकों से गुजरने का क्रम।

मुख्य संकेतकों में GPU utilization, memory pressure, job completion rate, error rate, p50/p95 latency, tokens per second, cost per request और energy per useful task शामिल हो सकते हैं।

उच्च utilization अपने आप अच्छे परिणाम का प्रमाण नहीं। यदि उपयोगकर्ता प्रतीक्षा कर रहे हों या त्रुटियाँ बढ़ रही हों, तो केवल utilization लक्ष्य गलत प्रोत्साहन दे सकता है।

## 19. सुरक्षा और सततता का संयुक्त प्रबंधन

संसाधन दक्षता बढ़ाते समय सुरक्षा कम नहीं होनी चाहिए।

- workload identity और न्यूनतम अधिकार बनाए रखें।
- model तथा dataset provenance सुरक्षित रखें।
- secrets को सुरक्षित रूप से प्रबंधित करें।
- multi-tenant workloads के बीच अलगाव रखें।
- logs और metrics में निजी डेटा सीमित करें।
- capacity optimization के बाद regression और security tests करें।
- vendor और cloud region के जोखिम समझें।

सततता का लक्ष्य सुरक्षा, गुणवत्ता और उपलब्धता को कमजोर करके प्राप्त नहीं करना चाहिए।

## 20. जिम्मेदार AI अवसंरचना के निर्णय

किसी संस्था को निम्न प्रश्नों के उत्तर प्रमाण सहित देने चाहिए:

1. कौन-सा कार्यभार चलाना है और क्यों?
2. क्या छोटा या कम ऊर्जा वाला मॉडल पर्याप्त है?
3. कितनी compute क्षमता वास्तव में चाहिए?
4. डेटा किस स्थान पर रहेगा और किसे पहुँच होगी?
5. ऊर्जा और पानी का प्रभाव कैसे मापा जाएगा?
6. hardware का उपयोगी जीवन और अंत-जीवन योजना क्या है?
7. सेवा बंद होने पर डेटा और मॉडल कैसे हटेंगे?
8. लागत, ऊर्जा और गुणवत्ता के trade-offs कौन स्वीकृत करेगा?

इन प्रश्नों का उत्तर तकनीकी टीम, वित्त, सुरक्षा, कानूनी और पर्यावरणीय जिम्मेदारों के सहयोग से देना चाहिए।

## 21. संदर्भ और अध्ययन के ढाँचे

अध्ययन के लिए उपयोगी संदर्भ:

- **NIST AI Risk Management Framework:** AI जोखिमों और जीवनचक्र शासन के लिए।
- **ISO/IEC 42001:** AI प्रबंधन प्रणाली।
- **ISO/IEC 23894:** AI जोखिम प्रबंधन मार्गदर्शन।
- **ISO/IEC 30134 series:** Data centre key performance indicators, जिनमें PUE जैसे माप शामिल हैं।
- **ISO 50001:** ऊर्जा प्रबंधन प्रणाली।
- **Greenhouse Gas Protocol:** उत्सर्जन लेखांकन के लिए व्यापक संदर्भ।
- **The Green Software Foundation:** ऊर्जा और सॉफ्टवेयर दक्षता पर मार्गदर्शन।
- **ENERGY STAR Data Center resources:** डेटा सेंटर ऊर्जा प्रदर्शन के अध्ययन हेतु।

किसी मानक या ढाँचे का उल्लेख अनुपालन या प्रमाणन का प्रमाण नहीं है। लागू संस्करण और आवश्यकताओं की जाँच अलग से करनी चाहिए।

## 22. SRI के संदर्भ में सीमा

यह भाग AI अवसंरचना, GPU/क्लाउड संसाधन, मापनीयता और सतत कंप्यूटिंग का शैक्षिक परिचय है। इससे SRI में किसी GPU cluster, data centre, production AI compute platform, ऊर्जा दक्षता प्रमाणन, renewable-energy व्यवस्था या मापी गई carbon reduction का दावा नहीं किया जाता। ऐसे दावों के लिए वास्तविक संसाधन, बिल/मीटर या telemetry, परीक्षण, संचालन रिकॉर्ड और स्वतंत्र रूप से जाँचे जा सकने वाले प्रमाण आवश्यक होंगे।

## निष्कर्ष

AI की मापनीयता केवल अधिक GPU जोड़ने का नाम नहीं है। सही अवसंरचना वही है जो वास्तविक workload को सुरक्षित, विश्वसनीय और उचित लागत पर संभाले। ऊर्जा, पानी, hardware lifecycle और उत्सर्जन को मापे बिना सततता का दावा अधूरा रहता है। बेहतर मॉडल चयन, संसाधन नियोजन, कुशल सॉफ्टवेयर और पारदर्शी मापन मिलकर जिम्मेदार AI कंप्यूटिंग का आधार बनाते हैं।

**अगला भाग 176:** AI मॉडल मूल्यांकन, प्रदर्शन मापन, गुणवत्ता आश्वासन एवं निरंतर निगरानी *(AI Model Evaluation, Performance Measurement, Quality Assurance and Continuous Monitoring)*।
