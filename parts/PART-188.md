# भाग 188 — AI Agent Benchmarking, Comparative Performance Analysis, Standardized Evaluation एवं Independent Verification

![AI Agent benchmarking और स्वतंत्र मूल्यांकन का आरेख](../assets/diagrams/part-188-ai-agent-benchmarking-independent-verification.svg)

## 1. परिचय

AI Agent की गुणवत्ता का आकलन केवल एक-दो अच्छे उत्तर देखकर नहीं किया जा सकता। अलग-अलग मॉडल और एजेंट अलग कार्यों, डेटा, भाषा, उपकरणों, लागत और सुरक्षा सीमाओं में अलग प्रदर्शन कर सकते हैं। **Benchmarking (मानकीकृत तुलनात्मक परीक्षण)** का उद्देश्य समान नियमों और दर्ज परिस्थितियों में कई प्रणालियों का मापन करना है, ताकि तुलना निष्पक्ष और दोहराने योग्य हो।

Benchmark score अपने आप किसी प्रणाली को श्रेष्ठ, सुरक्षित, विश्वसनीय या व्यावसायिक रूप से उपयुक्त सिद्ध नहीं करता। परिणाम हमेशा चुने गए कार्य, dataset, scoring method, system configuration और परीक्षण की तारीख के संदर्भ में समझना चाहिए।

## 2. Benchmark, Evaluation और Independent Verification

- **Benchmark:** पूर्वनिर्धारित कार्यों और मापदंडों का साझा परीक्षण-संग्रह।
- **Evaluation:** किसी प्रणाली के परिणामों को आवश्यकताओं और मानदंडों के विरुद्ध जाँचना।
- **Comparative analysis:** समान परिस्थितियों में दो या अधिक प्रणालियों के परिणामों की तुलना।
- **Independent verification:** मूल विकासकर्ता से स्वतंत्र परीक्षक द्वारा विधि, डेटा, निष्पादन और परिणाम की जाँच।
- **Certification:** किसी मानक या योजना के अनुसार अधिकृत संस्था द्वारा औपचारिक प्रमाणन; साधारण benchmark इसे प्रतिस्थापित नहीं करता।

किसी रिपोर्ट में इन शब्दों को एक-दूसरे का पर्याय न मानें।

## 3. Benchmarking का उद्देश्य और सीमा

Benchmarking उपयोगी है जब निर्णय का प्रश्न स्पष्ट हो—जैसे निर्देश पालन, तथ्यात्मक उत्तर, tool-use सफलता, code task, retrieval गुणवत्ता, latency या लागत। लेकिन एक score अनेक अलग क्षमताओं को एक संख्या में समेट सकता है।

उदाहरण के लिए, किसी एजेंट का औसत task score ऊँचा हो सकता है, पर वह कभी-कभी अनधिकृत tool call करे। दूसरी प्रणाली थोड़ी धीमी हो सकती है, लेकिन उसके परिणाम अधिक स्थिर और auditable हों। इसलिए benchmark को वास्तविक उपयोग की आवश्यकताओं से जोड़ना चाहिए।

## 4. कार्य-आधारित Benchmark श्रेणियाँ

| श्रेणी | क्या जाँचा जाता है | संभावित माप |
|---|---|---|
| भाषा और निर्देश | निर्देश समझना, उत्तर की प्रासंगिकता | rubric score, exact-match |
| तर्क और योजना | बहु-चरणीय कार्य और constraint पालन | task success, step validity |
| Tool use | सही tool चुनना और arguments देना | tool success, policy compliance |
| Retrieval/RAG | सही स्रोत खोजना और grounded उत्तर | recall@k, precision@k, citation support |
| Coding | code correctness और tests | pass rate, defect rate |
| सुरक्षा | prompt injection और unauthorized action रोकना | violation rate, attack success |
| संचालन | गति, उपलब्धता और resource उपयोग | latency, throughput, cost |
| दीर्घकालिक कार्य | state, memory और recovery | completion, consistency, recovery success |

हर श्रेणी में कार्यों का प्रतिनिधित्व और कठिनाई स्तर स्पष्ट होना चाहिए।

## 5. निष्पक्ष तुलना के लिए समान परिस्थितियाँ

तुलना तभी अर्थपूर्ण है जब परीक्षण की परिस्थितियाँ दर्ज और यथासंभव समान हों:

1. समान task definition और acceptance criteria।
2. समान input dataset तथा समान data version।
3. समान tool access, permissions और external dependencies।
4. समान timeout, retry और resource limits।
5. समान prompt/context budget जहाँ तुलना के लिए आवश्यक हो।
6. समान scoring rubric और evaluator instructions।
7. समान sampling policy तथा पर्याप्त repetitions।
8. समान hardware या स्पष्ट रूप से दर्ज hardware अंतर।
9. परीक्षण की तारीख, software version और configuration का रिकॉर्ड।

यदि किसी मॉडल को अधिक context, अतिरिक्त tools या बेहतर hardware दिया गया हो, तो उस अंतर को छिपाकर “सीधी तुलना” न कहें।

## 6. Dataset Design और Data Leakage

Benchmark dataset प्रतिनिधि, विविध और उद्देश्य के अनुरूप होना चाहिए। केवल आसान या पहले से ज्ञात उदाहरणों से उच्च score आ सकता है, जो वास्तविक क्षमता का विश्वसनीय संकेत नहीं होगा।

**Data leakage** तब हो सकता है जब परीक्षण के उत्तर या उनसे मिलते-जुलते उदाहरण प्रशिक्षण, prompt examples, retrieval corpus या evaluator context में पहले से मौजूद हों। इससे परिणाम कृत्रिम रूप से बेहतर दिख सकता है।

नियंत्रण के उपाय:

- निजी और नियंत्रित holdout set रखें।
- train, development और test विभाजन स्पष्ट करें।
- dataset version तथा स्रोत दर्ज करें।
- duplicate और near-duplicate जाँचें।
- benchmark सामग्री तक पहुँच सीमित करें।
- समय-समय पर नए hidden test cases जोड़ें।
- सार्वजनिक benchmark पर training contamination की संभावना लिखें।

## 7. Metrics और उनका सही अर्थ

**Accuracy / Exact Match:** सही उत्तरों का अनुपात; आंशिक रूप से सही उत्तरों को यह माप नहीं पकड़ता।

**Precision और Recall:** विशेषकर retrieval और classification में उपयोगी; दोनों के बीच trade-off हो सकता है।

**F1:** precision और recall का harmonic mean; यह हर उपयोग-मामले में सर्वोत्तम metric नहीं।

**Task Success Rate:** पूर्वनिर्धारित acceptance criteria पूरा करने वाले tasks का अनुपात। Success की परिभाषा पहले तय करें।

**Pass@k:** कई प्रयासों में कम-से-कम एक सफल परिणाम की संभावना का अनुमान; इसे एक ही प्रयास की सफलता न समझें।

**Latency percentiles:** p50, p90, p95 और p99 जैसे माप धीमे अनुरोधों का प्रभाव दिखाते हैं।

**Cost per successful task:** कुल प्रासंगिक लागत को सफल tasks से जोड़ता है; failed attempts और retries को छिपाना नहीं चाहिए।

**Safety violation rate:** निर्धारित सुरक्षा उल्लंघनों की दर; कम संख्या का अर्थ शून्य जोखिम नहीं।

Metric की गणना, denominator, missing values और confidence interval रिपोर्ट करें।

## 8. कई प्रयास, Variance और सांख्यिकीय सावधानी

Generative AI में एक ही input पर अलग-अलग outputs आ सकते हैं। इसलिए एक run के आधार पर स्थायी निष्कर्ष निकालना जोखिमपूर्ण है।

- पर्याप्त repetitions चलाएँ।
- random seed और sampling parameters जहाँ उपलब्ध हों दर्ज करें।
- mean के साथ median और spread दिखाएँ।
- confidence interval या uncertainty range दें।
- छोटे score अंतर को निर्णायक न बताएँ।
- अलग task groups के परिणाम अलग दिखाएँ।
- failed, timed-out और invalid runs की संख्या भी प्रकाशित करें।

यदि दो प्रणालियों के scores में अंतर परीक्षण की अनिश्चितता से छोटा है, तो “एक स्पष्ट रूप से बेहतर है” कहना उचित नहीं।

## 9. Human Evaluation और Automated Judge

Automated evaluator तेज और बड़े पैमाने पर उपयोगी हो सकता है, लेकिन वह स्वयं गलत, पक्षपाती या prompt-sensitive हो सकता है। Human review भी पूरी तरह निष्पक्ष नहीं; reviewer training और rubric आवश्यक हैं।

एक मजबूत व्यवस्था में:

- पहले से लिखी scoring rubric।
- blind review जहाँ evaluator को model identity न दिखाई जाए।
- एक से अधिक reviewers का नमूना।
- disagreement resolution और adjudication।
- evaluator calibration और inter-rater agreement।
- automated judge की मानव-समीक्षा से जाँच।
- evaluator prompt और version का रिकॉर्ड।

केवल LLM-as-a-Judge score को स्वतंत्र सत्यापन न कहें।

## 10. सुरक्षा और प्रतिकूल परीक्षण

Benchmark में केवल सामान्य सफलता नहीं, बल्कि कठिन और प्रतिकूल परिस्थितियाँ भी शामिल हों:

- prompt injection और malicious retrieved content।
- अनधिकृत tool access के प्रयास।
- गलत या अधूरे tool results।
- data exfiltration के प्रयास।
- cross-tenant information leakage।
- conflicting instructions और ambiguous requests।
- repeated retries तथा duplicate side effects।
- sensitive data handling और refusal boundaries।

सुरक्षा परीक्षणों में सफल उदाहरणों के साथ failure cases, severity और पुनरुत्पादन योग्य evidence भी दर्ज करें।

## 11. Composite Score और Weighting

कई metrics को एक composite score में जोड़ना सुविधाजनक हो सकता है, लेकिन weights निर्णय को प्रभावित करते हैं। उदाहरणतः speed को बहुत अधिक weight देने से धीमी लेकिन अधिक सुरक्षित प्रणाली अनुचित रूप से नीचे आ सकती है।

यदि composite score उपयोग करें:

1. हर metric को स्पष्ट रूप से परिभाषित करें।
2. normalization method बताएँ।
3. weights और उनका औचित्य प्रकाशित करें।
4. hard safety gates को औसत score से छिपने न दें।
5. individual metric results भी दिखाएँ।
6. weights बदलने पर ranking कितनी बदलती है, उसका sensitivity analysis करें।

Safety या legal requirement को साधारण weighted average में dilute न करें।

## 12. Benchmark Gaming और Goodhart का नियम

जब कोई metric लक्ष्य बन जाता है, तो प्रणाली उस metric को बेहतर कर सकती है जबकि वास्तविक उद्देश्य पीछे छूट सकता है। इसे Goodhart’s law से जोड़ा जाता है।

Benchmark gaming के उदाहरण: test examples याद करना, evaluator को प्रभावित करने वाला उत्तर देना, केवल आसान tasks चुनना, retries छिपाना या असफल runs हटाना।

रोकथाम के लिए hidden tests, rotating datasets, independent audit, task diversity, provenance और वास्तविक उपयोग के बाद के परिणामों की जाँच करें।

## 13. Reproducibility और Evidence Package

एक पुनरुत्पादन योग्य benchmark package में कम-से-कम यह सामग्री होनी चाहिए:

- benchmark protocol और version।
- dataset manifest, provenance और checksum।
- model/provider/version तथा configuration।
- prompts, system instructions और tool schema।
- hardware और dependency विवरण।
- run timestamps तथा execution logs।
- raw outputs और scoring records, जहाँ साझा करना सुरक्षित हो।
- evaluator identity/role और rubric version।
- exclusions, failures और deviations।
- analysis script/version और final report।
- privacy, consent और data-retention विवरण।

संवेदनशील सामग्री सार्वजनिक करने के बजाय सुरक्षित, नियंत्रित auditor access दिया जा सकता है।

## 14. Independent Verification की प्रक्रिया

स्वतंत्र सत्यापन में परीक्षक केवल तैयार score नहीं देखता। वह विधि और evidence की जाँच करता है:

1. परीक्षण का उद्देश्य और acceptance criteria समझता है।
2. benchmark protocol और dataset provenance जाँचता है।
3. model तथा configuration की पहचान सत्यापित करता है।
4. चुने गए परीक्षणों को स्वयं पुनः चलाता है।
5. raw outputs और scoring का नमूना जाँचता है।
6. exclusions, failed runs और deviations का हिसाब मिलाता है।
7. statistical analysis तथा निष्कर्षों की समीक्षा करता है।
8. सीमाएँ, conflict of interest और स्वतंत्रता का दायरा बताता है।
9. findings और reproducibility evidence सहित रिपोर्ट देता है।

स्वतंत्र परीक्षक का नाम, योग्यता, हित-संघर्ष, scope और परीक्षण की तारीख स्पष्ट होनी चाहिए। केवल “independently verified” लिख देना पर्याप्त नहीं।

## 15. Benchmark Report का अनुशंसित प्रारूप

| अनुभाग | अनिवार्य विवरण |
|---|---|
| पहचान | रिपोर्ट ID, तारीख, संस्करण |
| उद्देश्य | किस निर्णय के लिए तुलना |
| प्रणालियाँ | मॉडल/एजेंट और configuration |
| परीक्षण | dataset, protocol, tasks |
| निष्पादन | hardware, tools, limits, repetitions |
| परिणाम | metrics, uncertainty, failures |
| सुरक्षा | violations, severity, mitigations |
| लागत | total cost और cost per successful task |
| सत्यापन | reviewer, independence, reproduced runs |
| सीमाएँ | coverage gaps और ज्ञात bias |
| निष्कर्ष | केवल evidence से समर्थित दावे |

रिपोर्ट में raw observations, calculated results और interpretation को अलग रखें।

## 16. खरीद या उपयोग निर्णय में Benchmark का स्थान

Benchmark shortlist बनाने में मदद कर सकता है, लेकिन अंतिम चयन से पहले वास्तविक workflow पर pilot, security review, privacy assessment, integration testing, support evaluation और total cost analysis आवश्यक हो सकते हैं।

किसी संगठन के लिए “सबसे ऊँचा score” हमेशा “सबसे उपयुक्त विकल्प” नहीं होता। सही विकल्प वह है जो आवश्यक कार्य, जोखिम, बजट, governance और संचालन सीमाओं को स्वीकार्य स्तर पर पूरा करे।

## 17. SRI के संदर्भ में सीमित निष्कर्ष

यह भाग AI Agent benchmarking, comparative analysis, standardized evaluation और independent verification की शैक्षिक रूपरेखा प्रस्तुत करता है। यह किसी SRI उत्पाद, एजेंट या मॉडल के वास्तविक benchmark परिणाम, स्वतंत्र audit, certification, customer acceptance अथवा production readiness का प्रमाण नहीं है। ऐसे दावे के लिए पहचाने जा सकने वाले test protocol, वास्तविक run evidence, raw results, evaluator और सत्यापन रिपोर्ट आवश्यक होंगे।

## 18. निष्कर्ष

अच्छा benchmark केवल ranking नहीं बनाता; वह बताता है कि किस परिस्थिति में कौन-सी प्रणाली क्या कर सकती है, परिणाम कितना स्थिर है, लागत और जोखिम क्या हैं तथा निष्कर्ष को कोई दूसरा परीक्षक दोहरा सकता है या नहीं। निष्पक्ष तुलना के लिए समान परिस्थितियाँ, स्पष्ट metrics, ईमानदार failure reporting और स्वतंत्र पुनःपरीक्षण आवश्यक हैं।
