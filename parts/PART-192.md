# भाग 192 — Privacy-Preserving AI, Differential Privacy, Federated Learning एवं Secure Computation

![Privacy-preserving AI की तकनीकों और डेटा-प्रवाह का आरेख](../assets/diagrams/part-192-privacy-preserving-ai-pets.svg)

## 1. परिचय

AI प्रणालियों को उपयोगी बनाने के लिए डेटा का विश्लेषण, तुलना, प्रशिक्षण और कभी-कभी अनेक संगठनों के बीच सहयोग आवश्यक होता है। लेकिन डेटा में लोगों की पहचान, स्वास्थ्य, वित्त, व्यवहार, व्यावसायिक रहस्य या अन्य गोपनीय जानकारी हो सकती है। प्रश्न यह है कि उपयोगी गणना कैसे हो, जबकि मूल डेटा का अनावश्यक खुलासा न हो।

**Privacy-Enhancing Technologies (PETs)** तकनीकों का ऐसा समूह है जो डेटा के संग्रह, उपयोग, विश्लेषण, साझा करने या परिणाम जारी करने के दौरान privacy risk कम करने में सहायता करता है।

इस भाग में Differential Privacy, Federated Learning, Secure Multi-Party Computation, Homomorphic Encryption, Trusted Execution Environments, Synthetic Data और इनके संयोजन को समझेंगे।

यह शैक्षिक सामग्री है, कानूनी या cryptographic implementation सलाह नहीं। किसी तकनीक का नाम लेना अपने आप सुरक्षा, compliance या certification का प्रमाण नहीं है।

## 2. PETs का उद्देश्य और सीमा

PETs का लक्ष्य हर स्थिति में डेटा को पूरी तरह छिपा देना नहीं है। अलग तकनीक अलग threat model और चरण को संबोधित करती है:

- कुछ तकनीकें डेटा को एक जगह इकट्ठा किए बिना गणना कराती हैं।
- कुछ गणना के दौरान inputs को छिपाने में मदद करती हैं।
- कुछ प्रकाशित परिणाम में व्यक्ति के योगदान को सीमित करती हैं।
- कुछ कृत्रिम डेटा बनाती हैं, ताकि परीक्षण और विकास में वास्तविक रिकॉर्ड का उपयोग कम हो।
- कुछ trusted hardware या cryptographic protocols से processing boundary सुरक्षित करती हैं।

इसलिए पहले यह स्पष्ट करें: किससे सुरक्षा चाहिए—अन्य सहभागी, cloud operator, database administrator, model recipient, बाहरी attacker, या स्वयं output देखने वाला व्यक्ति?

## 3. Differential Privacy (DP)

Differential Privacy एक गणितीय privacy framework है। सरल विचार यह है कि किसी dataset में एक व्यक्ति का रिकॉर्ड शामिल हो या न हो, तो किसी स्वीकृत analysis का परिणाम बहुत अधिक अलग नहीं होना चाहिए।

एक सामान्य रूप में, mechanism (M) और neighboring datasets (D,D') के लिए:

[
P[M(D)\in S] \leq e^{\varepsilon}P[M(D')\in S]+\delta
]

यहाँ:

- (D,D'): ऐसे दो datasets जिनमें निर्धारित परिभाषा के अनुसार एक व्यक्ति का योगदान अलग है।
- (S): संभावित output का कोई समूह।
- (arepsilon) (epsilon): privacy loss का प्रमुख parameter; छोटा epsilon सामान्यतः मजबूत guarantee देता है, पर उपयोगिता प्रभावित हो सकती है।
- (delta): सीमित अतिरिक्त probability term; इसे संदर्भ और dataset size के अनुसार सावधानी से चुनना पड़ता है।

यह guarantee केवल formula लिख देने से नहीं मिलती। सही adjacency definition, contribution bounds, sampling, noise mechanism, implementation, composition और privacy accounting आवश्यक हैं।

### 3.1 Noise क्यों जोड़ा जाता है?

किसी count, average या model update में calibrated random noise जोड़ने से किसी एक रिकॉर्ड के प्रभाव को सीमित किया जा सकता है। अधिक noise अक्सर privacy को मजबूत करता है, लेकिन परिणाम की सटीकता या उपयोगिता घटा सकता है।

उदाहरण: किसी समूह में कितने लोगों ने किसी सेवा का उपयोग किया, इसका aggregate count प्रकाशित करना हो। यदि समूह बहुत छोटा है, तो सटीक संख्या से व्यक्ति का अनुमान लग सकता है। DP mechanism output को नियंत्रित रूप से randomize कर सकता है।

### 3.2 Privacy Budget और Composition

एक DP release का epsilon अकेले पूरी कहानी नहीं है। कई बार query या model update जारी करने पर privacy loss जुड़ सकता है। इसे composition कहते हैं।

- हर release का budget दर्ज करें।
- एक केंद्रीय privacy accountant रखें।
- repeated queries और overlapping cohorts की समीक्षा करें।
- बजट समाप्त होने पर नए release को रोकें या पुनर्मूल्यांकन करें।
- epsilon और delta के अर्थ को stakeholder को सरल भाषा में समझाएँ।

### 3.3 DP-SGD

Differentially Private Stochastic Gradient Descent में प्रत्येक training example के gradient को सीमित (clip) किया जाता है और फिर calibrated noise जोड़ा जाता है। इससे training data के किसी एक रिकॉर्ड का model पर प्रभाव सीमित करने का प्रयास होता है।

यह तकनीक model memorization और training-data leakage के कुछ जोखिम घटा सकती है, पर:
- model की accuracy घट सकती है;
- छोटे या दुर्लभ समूहों का प्रतिनिधित्व कमजोर हो सकता है;
- गलत sampling या accounting से दावा अमान्य हो सकता है;
- DP होने का अर्थ हर तरह के model attack से सुरक्षा नहीं है।

## 4. Federated Learning (FL)

Federated Learning में कई devices या संस्थान अपना raw training data एक केंद्रीय स्थान पर भेजने के बजाय स्थानीय स्तर पर model training करते हैं। वे model updates या gradients जैसी जानकारी साझा करते हैं, जिन्हें coordinator aggregate कर सकता है।

एक सामान्य चक्र:

1. Coordinator model version और training task जारी करता है।
2. चुने हुए participants स्थानीय डेटा पर training करते हैं।
3. Participants updates वापस भेजते हैं।
4. Coordinator updates को aggregate करता है।
5. नया global model बनता है और अगला round शुरू होता है।

**महत्वपूर्ण सीमा:** raw data का स्थान पर बने रहना यह सिद्ध नहीं करता कि privacy सुरक्षित है। Gradients या updates से भी training data के बारे में जानकारी निकल सकती है। इसलिए secure aggregation, differential privacy, participant authentication, update validation और threat modeling की आवश्यकता हो सकती है।

### 4.1 Centralised और Decentralised FL

- **Centralised FL:** coordinator updates एकत्र करता है और model बनाता है।
- **Decentralised FL:** participants के बीच coordination अलग architecture से होता है; कोई एक केंद्रीय coordinator आवश्यक नहीं भी हो सकता।

### 4.2 Client Selection और Non-IID Data

अलग participants के data distributions अलग हो सकते हैं—इसे non-IID data कहते हैं। उदाहरण के लिए अलग अस्पतालों या क्षेत्रों के डेटा में आबादी और रिकॉर्डिंग पद्धति अलग हो सकती है। इससे model convergence, fairness और accuracy प्रभावित हो सकती है।

## 5. Secure Aggregation

Secure Aggregation ऐसा cryptographic protocol है जिसमें coordinator individual participant update पढ़े बिना कई updates का aggregate प्राप्त कर सके।

यह विशेष रूप से उपयोगी है जब:
- कई devices या संस्थान model training में योगदान देते हैं;
- coordinator को केवल संयुक्त update चाहिए;
- individual update में निजी संकेत हो सकते हैं।

पर secure aggregation यह नहीं बताता कि aggregate स्वयं privacy-safe है, participants ईमानदार हैं या model output में leakage नहीं होगा। छोटे participant groups, collusion, dropout और malicious updates के लिए अलग controls चाहिए।

## 6. Secure Multi-Party Computation (MPC / SMPC)

Secure Multi-Party Computation कई पक्षों को अपने-अपने inputs छिपाए रखते हुए संयुक्त computation करने देती है।

उदाहरण: तीन संस्थान अपने ग्राहक रिकॉर्ड साझा किए बिना कुल संयुक्त संख्या निकालना चाहते हैं। Protocol inputs को secret shares में बाँटकर या अन्य cryptographic techniques से संयुक्त परिणाम निकाल सकता है।

सामान्य प्रक्रिया:
1. Function और security model पर सहमति।
2. Inputs का सुरक्षित encoding या secret sharing।
3. Protocol के अनुसार messages का आदान-प्रदान।
4. आवश्यक computation।
5. केवल अनुमत output का reconstruction।

MPC में communication cost, latency, participant count, dropout और protocol assumptions महत्वपूर्ण होते हैं। सभी parties या सभी colluding participants के विरुद्ध समान guarantee मान लेना गलत है।

## 7. Homomorphic Encryption (HE)

Homomorphic Encryption encrypted data पर कुछ प्रकार की गणना करने देती है, ताकि computation करने वाले पक्ष को plaintext देखने की आवश्यकता न पड़े।

उदाहरण: client डेटा encrypt करके server को भेजता है; server encrypted values पर समर्थित गणना करता है; परिणाम encrypted ही लौटता है; decryption key रखने वाला पक्ष परिणाम खोलता है।

प्रमुख प्रकार:
- **Partially Homomorphic:** सीमित प्रकार की operation, जैसे addition या multiplication।
- **Somewhat/Leveled Homomorphic:** सीमित गहराई तक कई operations।
- **Fully Homomorphic Encryption (FHE):** सैद्धांतिक रूप से arbitrary computable functions के लिए encrypted computation संभव बनाती है, लेकिन लागत और implementation complexity अधिक हो सकती है।

HE में key management, supported operation, ciphertext expansion, performance और side-channel threat model का मूल्यांकन आवश्यक है।

## 8. Trusted Execution Environments (TEE)

TEE एक hardware-supported isolated execution environment है जिसमें कुछ code और data को सामान्य operating system या अन्य software से अलग रखने का प्रयास किया जाता है।

कुछ architectures remote attestation प्रदान करते हैं, जिससे verifier यह जाँच सके कि अपेक्षित hardware/software configuration चल रही है या नहीं।

सीमाएँ:
- hardware और firmware vulnerabilities;
- side-channel attacks;
- attestation trust chain;
- patch और version management;
- cloud operator तथा vendor पर निर्भरता।

TEE को “पूर्ण सुरक्षित बॉक्स” नहीं मानना चाहिए। यह एक अतिरिक्त trust boundary है जिसकी अपनी सीमाएँ हैं।

## 9. Synthetic Data और Privacy

Synthetic Data वास्तविक dataset के statistical patterns से प्रेरित होकर कृत्रिम records बनाता है। इसका उपयोग software testing, demos, model development और data-sharing के कुछ परिदृश्यों में किया जा सकता है।

लाभ:
- production personal data का उपयोग कम करना;
- test environments को सुरक्षित बनाना;
- data schema और workflow परीक्षण;
- controlled sharing में सहायता।

जोखिम:
- generator वास्तविक records याद कर सकता है;
- rare records लगभग copy हो सकते हैं;
- synthetic data से व्यक्ति की पुनःपहचान संभव हो सकती है;
- वास्तविक population के महत्वपूर्ण समूह गायब हो सकते हैं;
- उपयोगकर्ता synthetic output को वास्तविक तथ्य समझ सकता है।

Synthetic label अपने आप anonymisation या DP guarantee नहीं है। उपयोग से पहले membership inference, nearest-neighbor similarity, attribute inference, utility और subgroup coverage जाँचें।

## 10. Tokenisation, Pseudonymisation और Data Masking

- **Tokenisation:** पहचान योग्य value को नियंत्रित token से बदलना; mapping vault या service में रह सकती है।
- **Pseudonymisation:** पहचानकर्ता को अलग code से बदलना; अतिरिक्त जानकारी से पहचान संभव रह सकती है।
- **Masking:** display या test में कुछ characters/fields छिपाना।
- **Anonymisation:** उचित साधनों से व्यक्ति की पहचान संभव न रहने की प्रक्रिया।

इनमें से कोई भी एक तकनीक हर परिस्थिति में पूर्ण privacy नहीं देती। Token vault, mapping key, rare attributes और बाहरी datasets की सुरक्षा भी जरूरी है।

## 11. PETs का संयोजन

कई बार एक ही technique पर्याप्त नहीं होती। उदाहरण के लिए multi-hospital learning pipeline:

1. Raw records प्रत्येक hospital में रहें।
2. Local training में DP-SGD का उपयोग हो।
3. Updates secure aggregation से भेजे जाएँ।
4. Coordinator केवल aggregate update देखे।
5. Final model का memorization और membership inference परीक्षण हो।
6. Release से पहले privacy accounting और utility evaluation हो।

एक दूसरे उपयोग में MPC से संयुक्त statistic निकाला जा सकता है, फिर प्रकाशित output पर differential privacy लागू की जा सकती है।

Technique selection threat model और आवश्यक output पर निर्भर है; अधिक techniques जोड़ने से architecture अपने आप अधिक सुरक्षित नहीं हो जाता।

## 12. Threats और Evaluation

PETs का मूल्यांकन इन प्रश्नों से करें:

| जोखिम | मूल्यांकन प्रश्न |
|---|---|
| Membership inference | क्या attacker जान सकता है कि कोई व्यक्ति training set में था? |
| Model inversion | क्या model output से input features का अनुमान लगाया जा सकता है? |
| Reconstruction | क्या aggregate या update से मूल records पुनर्निर्मित हो सकते हैं? |
| Collusion | यदि कुछ participants मिल जाएँ तो क्या leakage संभव है? |
| Poisoning | क्या malicious update model को प्रभावित कर सकता है? |
| Re-identification | क्या auxiliary data जोड़कर व्यक्ति पहचाना जा सकता है? |
| Side-channel | क्या timing, memory या hardware behavior जानकारी उजागर करता है? |
| Budget exhaustion | क्या repeated releases privacy guarantee कमजोर कर देते हैं? |

Evaluation में attack simulation, cryptographic protocol review, implementation review, privacy accounting, performance tests और subgroup utility tests शामिल होने चाहिए।

## 13. Utility, Accuracy और Fairness

Privacy और utility का संबंध सरल “एक बढ़ाओ, दूसरा घटाओ” नियम नहीं है। परिणाम dataset, model, task, mechanism और parameters पर निर्भर करता है।

जाँचें:
- overall accuracy और calibration;
- छोटे समूहों और दुर्लभ वर्गों का प्रदर्शन;
- false positive/negative;
- privacy budget और release frequency;
- training तथा inference latency;
- communication और compute cost;
- model stability और reproducibility।

अत्यधिक noise किसी छोटे समूह को असमान रूप से नुकसान पहुँचा सकती है। इसलिए privacy metrics के साथ fairness और human impact का मूल्यांकन करें।

## 14. PETs चयन का सरल ढाँचा

| आवश्यकता | संभावित तकनीक |
|---|---|
| Aggregate statistics जारी करना | Differential Privacy |
| डेटा संस्थानों में ही रखकर training | Federated Learning |
| Individual updates छिपाकर aggregate | Secure Aggregation |
| अलग पक्षों के private inputs पर joint computation | MPC |
| Encrypted data पर computation | Homomorphic Encryption |
| Isolated hardware environment में processing | TEE |
| Development/testing में वास्तविक records का विकल्प | Synthetic Data |
| पहचानकर्ता बदलना | Tokenisation/Pseudonymisation |

यह तालिका प्रारंभिक दिशा है, अंतिम architecture prescription नहीं।

## 15. AI Agent के लिए PETs Architecture

AI Agent में PETs को केवल model training तक सीमित न रखें। देखें कि:
- prompt और context में कौन-सा निजी डेटा है;
- tool call में कौन-से fields बाहरी सेवा को भेजे जाते हैं;
- memory और retrieval में क्या स्थायी रूप से रहता है;
- model provider inputs और outputs कैसे संभालता है;
- analytics और telemetry में क्या निकलता है;
- generated answer में sensitive facts लौट सकते हैं या नहीं।

Agent के हर tool के लिए data classification, approved purpose, allowed fields और retention निर्धारित करें। जहाँ आवश्यक हो, user approval और human review जोड़ें।

## 16. व्यावहारिक Readiness Checklist

- [ ] Threat model और privacy objective लिखित हैं।
- [ ] PETs चुनने का कारण दर्ज है।
- [ ] DP उपयोग होने पर adjacency, epsilon, delta और accountant परिभाषित हैं।
- [ ] FL updates के leakage और poisoning risks जाँचे गए हैं।
- [ ] Secure aggregation में participant/collusion assumptions स्पष्ट हैं।
- [ ] MPC protocol और adversary model की समीक्षा हुई है।
- [ ] HE keys और supported operations का lifecycle परिभाषित है।
- [ ] TEE attestation, firmware और side-channel सीमाएँ जाँची गई हैं।
- [ ] Synthetic data पर re-identification और memorization परीक्षण हुए हैं।
- [ ] Accuracy, fairness, latency और compute लागत मापी गई है।
- [ ] Model extraction, inversion और membership inference tests हुए हैं।
- [ ] Release और privacy-budget records सुरक्षित हैं।
- [ ] स्वतंत्र विशेषज्ञ समीक्षा और reproducible evidence उपलब्ध हैं।

## 17. SRI के संदर्भ में प्रमाण की सीमा

यह भाग PETs का शैक्षिक परिचय है। इससे यह प्रमाणित नहीं होता कि SRI के किसी AI Agent, model या product में Differential Privacy, Federated Learning, MPC, Homomorphic Encryption, TEE या Synthetic Data controls लागू हैं।

किसी SRI उत्पाद में इन तकनीकों का दावा तभी किया जाना चाहिए जब वास्तविक code/configuration, threat model, privacy accounting, test results, model evaluation और स्वतंत्र समीक्षा उपलब्ध हों। प्रमाण न होने पर स्थिति **NOT VERIFIED** होगी।

## 18. निष्कर्ष

Privacy-Preserving AI का उद्देश्य डेटा उपयोग को पूरी तरह रोकना नहीं, बल्कि उपयोगी गणना और व्यक्तिगत गोपनीयता के बीच अधिक जिम्मेदार संतुलन बनाना है।

Differential Privacy output और training leakage को सीमित करने का औपचारिक तरीका देती है; Federated Learning डेटा को स्थानीय स्तर पर रखकर सहयोग की सुविधा दे सकती है; MPC और HE संयुक्त या encrypted computation में सहायता करते हैं; Secure Aggregation updates को छिपा सकती है; TEE hardware isolation देती है; Synthetic Data वास्तविक records पर निर्भरता घटा सकता है।

हर तकनीक की अपनी assumptions और सीमाएँ हैं। सही चुनाव हमेशा स्पष्ट threat model, measurable privacy guarantee, उपयोगिता परीक्षण और जवाबदेही से शुरू होता है।

## आधिकारिक संदर्भ

1. NIST — [SP 800-226: Guidelines for Evaluating Differential Privacy Guarantees (March 2025)](https://csrc.nist.gov/pubs/sp/800/226/final)
2. NIST — [Privacy-Preserving Federated Learning Testbed and Curated Dataset (29 October 2026)](https://www.nccoe.nist.gov/news-insights/privacy-preserving-federated-learning-ppfl-testbed-and-curated-dataset)
3. NIST — [Privacy-Enhancing Technologies Testbeds](https://www.nist.gov/itl/applied-cybersecurity/privacy-engineering/collaboration-space/pets-testbeds)
4. NIST — [How to Deploy Machine Learning with Differential Privacy](https://www.nist.gov/blogs/cybersecurity-insights/how-deploy-machine-learning-differential-privacy)
5. NIST — [Protecting Trained Models in Privacy-Preserving Federated Learning](https://www.nist.gov/blogs/cybersecurity-insights/protecting-trained-models-privacy-preserving-federated-learning)
6. NIST — [Privacy Risk Assessment Methodology and Resources](https://www.nist.gov/itl/applied-cybersecurity/privacy-engineering/resources)

---
*संस्करण: 1.0 | भाग: 192 | स्थिति: नया शैक्षिक लेख; मूल पुराने transcript की पुनर्प्राप्ति नहीं।*
