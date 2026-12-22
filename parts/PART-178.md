# भाग 178 — AI मॉडल प्रशिक्षण रणनीतियाँ, Fine-tuning, Transfer Learning एवं मॉडल अनुकूलन
*(AI Model Training Strategies, Fine-tuning, Transfer Learning and Model Optimization)*

![AI मॉडल प्रशिक्षण, Fine-tuning और Transfer Learning का चित्र](../assets/diagrams/part-178-ai-training-finetuning-transfer-learning.svg)

## भूमिका
AI मॉडल प्रशिक्षण (model training) वह प्रक्रिया है जिसमें उदाहरणों और चुने हुए उद्देश्य के आधार पर मॉडल के आंतरिक पैरामीटर बदले जाते हैं, ताकि वह नए इनपुट पर उपयोगी अनुमान या उत्तर दे सके। प्रशिक्षण केवल डेटा मॉडल में डाल देना नहीं है। इसमें उद्देश्य तय करना, डेटा और अधिकार जाँचना, मॉडल चुनना, गणना-संसाधन निर्धारित करना, प्रयोग चलाना, मूल्यांकन करना और जोखिमों के विरुद्ध निर्णय लेना शामिल है।

इस लेख में प्रशिक्षण की प्रमुख विधियाँ, fine-tuning, transfer learning और दक्षता के उपाय समझाए गए हैं। यह नया शैक्षिक लेख है; इसे किसी सक्रिय SRI प्रशिक्षण-क्लस्टर, प्रशिक्षित मॉडल, ग्राहक सेवा या उत्पादन क्षमता का प्रमाण न माना जाए।

## 1. प्रशिक्षण का मूल विचार
मॉडल इनपुट से आउटपुट का अनुमान लगाने वाला गणितीय फलन है। प्रशिक्षण के समय मॉडल के पैरामीटर ऐसे बदले जाते हैं कि चुने हुए प्रशिक्षण उदाहरणों पर उसकी त्रुटि कम हो। मॉडल का उद्देश्य (objective) बताता है कि किस व्यवहार को बेहतर करना है; loss function उस उद्देश्य से जुड़ी त्रुटि को संख्यात्मक रूप देता है।

उदाहरण के लिए, वर्गीकरण में cross-entropy loss और संख्यात्मक अनुमान में mean squared error उपयोग हो सकता है। कोई एक loss हर कार्य के लिए सही नहीं होता। गलत उद्देश्य को अत्यधिक कुशलता से optimize करने पर भी गलत परिणाम मिल सकता है।

## 2. सीखने के प्रमुख प्रकार
- **Supervised learning:** इनपुट के साथ सही लेबल/उत्तर दिए जाते हैं; मॉडल इन उदाहरणों से संबंध सीखता है।
- **Unsupervised learning:** बिना स्पष्ट लक्ष्य-लेबल के डेटा की संरचना, समूह या प्रतिनिधित्व खोजे जाते हैं।
- **Self-supervised learning:** डेटा से ही प्रशिक्षण लक्ष्य बनाया जाता है, जैसे भाषा में छूटे अगले token का अनुमान।
- **Reinforcement learning:** एजेंट वातावरण में कार्रवाई करता है और reward/feedback के आधार पर नीति सीखता है।
- **Hybrid learning:** वास्तविक प्रणालियों में कई विधियों का संयोजन हो सकता है।

कार्य की प्रकृति, उपलब्ध डेटा, जोखिम और मूल्यांकन की विश्वसनीयता के अनुसार विधि चुननी चाहिए।

## 3. डेटा विभाजन और निष्पक्ष मूल्यांकन
Training set पैरामीटर सीखने में, validation set विकल्पों और hyperparameters के चयन में, तथा test set अंतिम निष्पक्ष जाँच में उपयोग होता है। एक ही test set को बार-बार देखकर निर्णय लेने से वह अप्रत्यक्ष रूप से प्रशिक्षण प्रक्रिया का हिस्सा बन सकता है। समय-आधारित डेटा में भविष्य की जानकारी अतीत के प्रशिक्षण में नहीं जानी चाहिए। Part 177 में डेटा गुणवत्ता, lineage, leakage और labeling governance का विस्तार दिया गया है; Part 176 में मूल्यांकन मापदंड समझाए गए हैं।

## 4. मॉडल, डेटा और गणना का चुनाव
मॉडल का आकार, architecture, pretrained आधार, डेटा की मात्रा/गुणवत्ता, latency की आवश्यकता, memory, hardware और लागत परस्पर जुड़े निर्णय हैं। बड़ा मॉडल हमेशा बेहतर विकल्प नहीं होता। छोटा, विशिष्ट और सही ढंग से मूल्यांकित मॉडल किसी सीमित कार्य में अधिक व्यावहारिक हो सकता है।

डेटा का अधिकार, अनुमति, गोपनीयता, प्रतिनिधित्व और उपयोग-सीमा प्रशिक्षण शुरू होने से पहले स्पष्ट होनी चाहिए। संवेदनशील डेटा को केवल इसलिए शामिल नहीं किया जा सकता कि वह उपलब्ध है।

## 5. प्रशिक्षण pipeline के मुख्य घटक
1. डेटा पढ़ना और preprocessing करना।
2. बैच (batch) बनाना।
3. मॉडल से prediction प्राप्त करना।
4. loss की गणना करना।
5. gradients निकालना।
6. optimizer से पैरामीटर अपडेट करना।
7. validation करना और checkpoints सुरक्षित रखना।
8. प्रयोगों का रिकॉर्ड और अंतिम मूल्यांकन करना।

**Batch size** एक update में उपयोग किए गए उदाहरणों की संख्या है। **Epoch** का अर्थ प्रशिक्षण डेटा पर एक पूर्ण चक्र है। **Learning rate** अपडेट के कदम का आकार नियंत्रित करता है। बहुत अधिक learning rate प्रशिक्षण अस्थिर कर सकता है; बहुत कम होने पर सीखना धीमा हो सकता है।

SGD, Momentum और Adam जैसे optimizers अलग-अलग update रणनीतियाँ अपनाते हैं। कोई optimizer हर dataset और architecture में सर्वोत्तम नहीं होता।

## 6. Overfitting और underfitting
**Overfitting** में मॉडल प्रशिक्षण उदाहरणों को अत्यधिक याद कर लेता है और नए डेटा पर कमजोर रहता है। **Underfitting** में मॉडल प्रशिक्षण डेटा के मूल पैटर्न भी पर्याप्त नहीं सीखता।

उपायों में उचित डेटा, regularization, dropout, data augmentation, मॉडल क्षमता का संतुलन, early stopping और validation शामिल हैं। Data augmentation केवल तभी उचित है जब बदला हुआ उदाहरण मूल कार्य का अर्थ सुरक्षित रखता हो। Early stopping validation प्रदर्शन के आधार पर प्रशिक्षण रोकता है; test set को इस निर्णय के लिए बार-बार उपयोग नहीं करना चाहिए।

## 7. Transfer learning
Transfer learning में पहले से सीखे गए प्रतिनिधित्व या ज्ञान को नए, संबंधित कार्य में उपयोग किया जाता है। इससे कम डेटा या कम compute में उपयोगी परिणाम मिल सकते हैं। उदाहरण: सामान्य चित्रों पर pretrained vision model को किसी विशेष प्रकार की छवियों के लिए अनुकूलित करना।

**Feature extraction** में pretrained model के कुछ या सभी आधार पैरामीटर स्थिर रखकर नया task-specific head प्रशिक्षित किया जाता है। **Domain adaptation** तब उपयोगी होती है जब स्रोत और लक्ष्य डेटा-वितरण में अंतर हो। स्रोत मॉडल की सीमाएँ और संभावित bias नए कार्य में भी आ सकते हैं।

## 8. Fine-tuning क्या है?
Fine-tuning का अर्थ pretrained मॉडल को नए कार्य, डोमेन या निर्देशों के लिए अतिरिक्त प्रशिक्षण देना है। यह मॉडल को शून्य से प्रशिक्षित करने के समान नहीं है।

मुख्य रूप:
- **Full fine-tuning:** मॉडल के अधिकांश या सभी trainable parameters अपडेट होते हैं; अधिक memory और compute की आवश्यकता हो सकती है।
- **Feature extraction:** आधार मॉडल स्थिर रहता है और task head प्रशिक्षित होता है।
- **Supervised fine-tuning (SFT):** उदाहरण input–desired output जोड़ों से मॉडल का व्यवहार अनुकूलित किया जाता है।
- **Instruction tuning:** निर्देशों और अपेक्षित उत्तरों के उदाहरणों से निर्देश पालन बेहतर करने का प्रयास होता है।
- **Preference optimization:** पसंद/तुलना संबंधी feedback से उत्तरों की प्राथमिकता-आधारित गुणवत्ता सुधारी जाती है; इसकी विधियाँ और जोखिम अलग से जाँचे जाते हैं।

Fine-tuning हर समस्या का समाधान नहीं। यदि समस्या अद्यतन तथ्यों की उपलब्धता है, तो retrieval या ज्ञान-स्रोत एकीकरण बेहतर हो सकता है। यदि कार्य बहुत सरल है, तो prompt design या पारंपरिक software logic पर्याप्त हो सकती है।

## 9. Parameter-efficient fine-tuning
बड़े मॉडल के सभी पैरामीटर अपडेट करने के बजाय सीमित trainable parameters जोड़ने/बदलने की विधियाँ compute और storage की माँग घटा सकती हैं।

- **Adapters:** नेटवर्क में छोटे trainable मॉड्यूल जोड़े जाते हैं।
- **LoRA:** कुछ weight updates को कम rank वाले matrices के माध्यम से दर्शाया जाता है।
- **QLoRA:** quantized base model के साथ LoRA जैसे trainable adapters का उपयोग किया जाता है; quantization और training precision के प्रभावों का परीक्षण आवश्यक है।
- **Prompt/prefix tuning:** मॉडल के सीखे हुए weights को बड़े पैमाने पर बदले बिना trainable prompt representations का उपयोग होता है।

इन विधियों से लागत घट सकती है, पर गुणवत्ता, latency, memory, compatibility और सुरक्षा के trade-offs रहते हैं। “कम पैरामीटर” अपने आप “बेहतर” या “सुरक्षित” नहीं बनाता।

## 10. Hyperparameter tuning
Hyperparameters वे सेटिंग हैं जिन्हें प्रशिक्षण प्रक्रिया नियंत्रित करने के लिए चुना जाता है, जैसे learning rate, batch size, epochs, weight decay और dropout। Grid search संभावित संयोजनों की व्यवस्थित जाँच करता है; random search सीमित बजट में अलग-अलग संयोजन खोजता है; Bayesian optimization पिछले परिणामों से अगली जाँच का चुनाव कर सकता है।

Validation data और स्पष्ट चयन नियम जरूरी हैं। बहुत अधिक प्रयोग validation set पर overfit करा सकते हैं। प्रयोगों की संख्या, compute खर्च और असफल प्रयास भी दर्ज किए जाने चाहिए।

## 11. बड़े प्रशिक्षण में compute तकनीकें
- **Mixed precision:** कुछ गणनाएँ कम precision में करके गति और memory दक्षता बढ़ाई जा सकती है; numerical stability जाँचें।
- **Gradient accumulation:** कई छोटे batches के gradients जोड़कर बड़े प्रभावी batch का अनुमान बनाया जा सकता है।
- **Distributed training:** डेटा या मॉडल का काम कई devices पर बाँटा जाता है; communication overhead और failure recovery महत्त्वपूर्ण हैं।
- **Checkpointing:** प्रशिक्षण की स्थिति सुरक्षित रखी जाती है ताकि interruption के बाद पुनः शुरू किया जा सके।
- **Gradient clipping:** अत्यधिक बड़े gradients को सीमित कर प्रशिक्षण स्थिर रखने में मदद मिल सकती है।

अधिक hardware जोड़ना हमेशा रैखिक गति-वृद्धि नहीं देता। नेटवर्क, storage, synchronization और उपयोग-दर bottleneck बन सकते हैं।

## 12. मॉडल अनुकूलन और संपीड़न
**Quantization** weights/activations को कम bit representation में बदल सकती है। **Pruning** कम उपयोगी connections या संरचनाओं को हटाती है। **Knowledge distillation** में छोटा student model बड़े teacher model के व्यवहार से सीखता है। इनसे inference लागत और आकार घट सकते हैं, लेकिन accuracy, calibration, robustness और hardware compatibility पर असर पड़ सकता है।

अनुकूलन से पहले baseline मापें और बाद में समान परीक्षण चलाएँ। केवल file size या tokens per second देखकर गुणवत्ता का निर्णय न करें।

## 13. प्रयोगों की पुनरुत्पादकता
हर प्रयोग में model/version, dataset version, preprocessing, code revision, hyperparameters, random seed, hardware, start/end समय, metrics और checkpoint पहचान दर्ज करें। Random seed दोहराव में मदद करता है, लेकिन अलग hardware/software stack पर पूर्ण समानता की गारंटी नहीं देता। Dataset lineage और model lineage एक-दूसरे से जुड़े रहने चाहिए।

## 14. मूल्यांकन और release gates
प्रशिक्षण loss कम होना अंतिम सफलता नहीं है। स्वतंत्र test data पर task metrics, वास्तविक उपयोग के प्रतिनिधि उदाहरण, failure cases, fairness, robustness, privacy leakage, latency, memory और लागत जाँचें। Part 176 के मूल्यांकन ढाँचे के अनुरूप release gate तय करें: कौन-सी शर्त अनिवार्य है, कौन-सा जोखिम स्वीकार्य नहीं, और असफलता पर rollback या पुनःप्रशिक्षण कैसे होगा।

## 15. सुरक्षा, गोपनीयता और डेटा अधिकार
Training data में निजी या copyrighted सामग्री हो सकती है। वैध आधार, license, consent/अनुमति, retention और deletion नियम जाँचें। मॉडल अनजाने में training examples याद कर सकता है या संवेदनशील अंश उजागर कर सकता है। Membership inference, memorization और data extraction जैसे जोखिमों के लिए उपयुक्त परीक्षण और नियंत्रण रखें।

Training pipeline और checkpoints तक पहुँच सीमित रखें। Model weights, logs और experiment artifacts में भी संवेदनशील जानकारी हो सकती है। Supply-chain में base model, tokenizer, libraries और datasets की provenance दर्ज करें।

## 16. लागत और पर्यावरणीय दक्षता
प्रशिक्षण का कुल खर्च केवल GPU घंटे नहीं है। डेटा तैयारी, storage, network, failed runs, engineering time, cooling और inference की दीर्घकालीन लागत भी शामिल है। छोटे प्रयोग, early feasibility checks, efficient batching, उपयोगी checkpoints और सही आकार के मॉडल संसाधन बचा सकते हैं। ऊर्जा और carbon estimates को मापन-पद्धति और सीमाओं के साथ दर्ज करें।

## 17. प्रशिक्षण से inference तक
प्रशिक्षित मॉडल को उपयोग में लाने से पहले serialization, tokenizer/config compatibility, hardware support, quantization, batch serving, caching और latency budgets जाँचे जाते हैं। Training और inference environments अलग हो सकते हैं। मॉडल version, dependencies, API contract, monitoring और rollback प्रक्रिया दस्तावेज़ित होनी चाहिए। प्रशिक्षण पूरा होना deployment की अनुमति या production readiness का प्रमाण नहीं है।

## 18. Model card और दस्तावेज़ीकरण
Model card में intended use, out-of-scope use, architecture, training data का सार, evaluation, limitations, known risks, fairness considerations, license, version और maintenance जानकारी दर्ज की जा सकती है। गोपनीय या प्रतिबंधित डेटा का खुलासा किए बिना पर्याप्त पारदर्शिता देना आवश्यक है।

## 19. संबंधित मानक और मार्गदर्शन
अध्ययन के लिए NIST AI Risk Management Framework, ISO/IEC 23894 (AI risk management), ISO/IEC 23053 (ML framework), ISO/IEC 42001 (AI management systems), तथा Hugging Face/अन्य मॉडल दस्तावेज़ीकरण मार्गदर्शन उपयोगी संदर्भ हो सकते हैं। मानकों का नवीन संस्करण और लागू क्षेत्र आधिकारिक स्रोत से जाँचना चाहिए; संदर्भ का उल्लेख अनुपालन प्रमाणपत्र नहीं है।

## 20. SRI के संदर्भ में सीमा
यह लेख AI प्रशिक्षण और अनुकूलन की अवधारणाएँ समझाता है। इससे यह सिद्ध नहीं होता कि SRI के पास GPU cluster, proprietary foundation model, fine-tuning pipeline, प्रमाणित AI training facility या production model deployment मौजूद है। किसी वास्तविक क्षमता का दावा करने के लिए अलग, वर्तमान और पुनःजाँचे जा सकने वाले तकनीकी तथा अधिकार-संबंधी प्रमाण चाहिए।

## निष्कर्ष
अच्छा प्रशिक्षण केवल अधिक डेटा, बड़े मॉडल या अधिक GPU का नाम नहीं है। सही उद्देश्य, वैध और प्रतिनिधि डेटा, उपयुक्त विधि, नियंत्रित प्रयोग, स्वतंत्र मूल्यांकन, सुरक्षा, पुनरुत्पादकता और जीवनचक्र लागत—इन सबका संतुलन आवश्यक है।

**अगला भाग 179:** AI inference serving, model deployment, APIs एवं model lifecycle operations।
