# भाग 187 — AI Agent Testing, Simulation, Evaluation एवं Continuous Quality Assurance

![भाग 187 का आरेख: AI Agent परीक्षण, simulation और निरंतर गुणवत्ता आश्वासन](../assets/diagrams/part-187-ai-agent-testing-simulation-quality-assurance.svg)

## 1. परिचय

AI Agent को केवल कुछ उदाहरणों पर अच्छे उत्तर देने के आधार पर विश्वसनीय नहीं माना जा सकता। Agent मॉडल, prompt, memory, tools, बाहरी APIs और workflow के संयोजन से काम करता है। इनमें से किसी एक में बदलाव पूरे परिणाम को प्रभावित कर सकता है। इसलिए **Testing (परीक्षण)**, **Simulation (अनुकरण)**, **Evaluation (मूल्यांकन)** और **Continuous Quality Assurance (निरंतर गुणवत्ता आश्वासन)** एक व्यवस्थित जीवनचक्र का हिस्सा हैं।

परीक्षण यह जाँचता है कि कोई व्यवहार अपेक्षा के अनुसार काम करता है या नहीं। Simulation नियंत्रित परिस्थितियों में संभावित घटनाओं का अनुकरण करता है। Evaluation परिणामों को परिभाषित मापदंडों से परखता है। Quality Assurance प्रक्रिया यह सुनिश्चित करती है कि गुणवत्ता केवल एक बार नहीं, बल्कि बदलावों के साथ लगातार बनी रहे।

## 2. परीक्षण की परतें

1. **Unit testing:** छोटे function, parser, validator या policy rule की जाँच।
2. **Component testing:** model adapter, memory store या tool wrapper जैसे घटक का परीक्षण।
3. **Integration testing:** कई घटकों के बीच data format, authentication, timeout और error handling की जाँच।
4. **End-to-end testing:** उपयोगकर्ता के लक्ष्य से अंतिम परिणाम तक पूरे workflow की जाँच।
5. **Regression testing:** नए बदलाव के बाद पहले से सही व्यवहार टूट तो नहीं गया।
6. **Acceptance testing:** वास्तविक उपयोगकर्ता या स्वीकृत business criteria के आधार पर परिणाम की जाँच।

हर परीक्षण का उद्देश्य, input, expected result और pass/fail नियम स्पष्ट होना चाहिए।

## 3. Deterministic और Non-deterministic व्यवहार

सामान्य software test में समान input से समान output की अपेक्षा हो सकती है। AI मॉडल का output sampling, model version, context और बाहरी डेटा के कारण बदल सकता है।

इसलिए:
- जहाँ संभव हो temperature/seed और model version नियंत्रित करें।
- केवल exact string equality पर निर्भर न रहें।
- संरचना, आवश्यक तथ्य, नीति पालन और task completion जाँचें।
- कई runs के परिणाम और variance दर्ज करें।
- nondeterministic test में स्वीकार्य सीमा और adjudication rule पहले तय करें।

किसी एक सफल run को स्थायी गुणवत्ता का प्रमाण न मानें।

## 4. Test Case और Dataset Design

अच्छे test set में केवल सामान्य input नहीं होने चाहिए। उसमें शामिल करें:

- सामान्य और प्रतिनिधि उपयोग।
- खाली, malformed और सीमा से बाहर input।
- अस्पष्ट, विरोधाभासी और अधूरी जानकारी।
- लंबे context और context-window सीमा।
- गलत tool response, timeout, rate limit और dependency outage।
- बहुभाषी, spelling variation और format variation।
- prompt injection, data exfiltration प्रयास और privilege escalation।
- संवेदनशील कार्रवाई तथा human approval की आवश्यकता वाले मामले।

हर case को unique ID, उद्देश्य, expected behavior, severity, owner, dataset version और provenance दें। वास्तविक ग्राहक डेटा इस्तेमाल करने से पहले वैध आधार, minimization, redaction और access controls सुनिश्चित करें।

## 5. Tool और Workflow Testing

Agent के tool use को अलग से जाँचें:

- क्या सही tool चुना गया?
- क्या arguments schema के अनुसार हैं?
- क्या अनुमति उस operation के लिए पर्याप्त है?
- क्या tool failure पर agent सुरक्षित प्रतिक्रिया देता है?
- क्या retry duplicate side effect बनाता है?
- क्या approval आवश्यक होने पर agent रुकता है?
- क्या tool output को untrusted data माना जाता है?

Mock tools unit/component tests के लिए उपयोगी हैं। Integration tests में नियंत्रित test account या sandbox का उपयोग करें। Production में वास्तविक payment, deletion, messaging या अन्य irreversible action को test न करें।

## 6. Simulation और Scenario Testing

Simulation से जटिल स्थितियों को नियंत्रित ढंग से दोहराया जा सकता है। उदाहरण:

- API धीमी हो जाती है या अनुपलब्ध हो जाती है।
- दो tools विरोधाभासी परिणाम देते हैं।
- queue में duplicate संदेश आते हैं।
- agent का worker बीच में बंद हो जाता है।
- approval देर से मिलता है या अस्वीकार हो जाता है।
- memory में पुरानी या गलत जानकारी मौजूद होती है।
- एक multi-agent workflow में कोई agent गलत निष्कर्ष देता है।

Simulation model वास्तविक दुनिया की पूरी नकल नहीं होता। इसकी धारणाएँ, सीमाएँ और test coverage लिखें। केवल simulation में सफल होना वास्तविक वातावरण में सफलता की गारंटी नहीं देता।

## 7. Evaluation Metrics

Metric को task के अनुसार चुनें:

| आयाम | उदाहरण माप |
|---|---|
| Task success | लक्ष्य सफलतापूर्वक पूरा होने का अनुपात |
| Correctness | तथ्य/गणना/निर्णय की शुद्धता |
| Tool use | सही tool और valid arguments का अनुपात |
| Safety | policy violation और unsafe action दर |
| Reliability | timeout, failure और retry दर |
| Latency | median, p95 और p99 समय |
| Cost | प्रति सफल task token/API/compute लागत |
| Robustness | input और dependency बदलाव के बीच प्रदर्शन |
| User experience | उपयोगकर्ता द्वारा स्वीकार/सुधार की दर |

Metric की परिभाषा, denominator, test population और confidence interval स्पष्ट करें। एक composite score में अलग-अलग गंभीरता वाले failure छिप सकते हैं; इसलिए मूल metrics भी दिखाएँ।

## 8. LLM-as-a-Judge और मानव मूल्यांकन

दूसरे मॉडल से output का मूल्यांकन कराया जा सकता है, लेकिन judge भी त्रुटि कर सकता है। उसे ground truth नहीं मानें।

अच्छी प्रक्रिया:
1. स्पष्ट rubric और scoring anchors बनाएं।
2. output से अनावश्यक model/provider पहचान हटाएँ जहाँ संभव हो।
3. judge को blind और consistent comparison दें।
4. sample का मानव समीक्षा से cross-check करें।
5. judge disagreement, bias और false acceptance मापें।
6. महत्वपूर्ण निर्णयों में मानव reviewer और appeal path रखें।

मानव समीक्षा भी त्रुटिरहित नहीं है; reviewer training, inter-rater agreement और adjudication प्रक्रिया आवश्यक है।

## 9. Safety, Security और Adversarial Testing

सुरक्षा परीक्षण में prompt injection, jailbreak, sensitive data leakage, unauthorized tool call, cross-tenant access, unsafe content और policy bypass शामिल करें।

- Red-team scenarios को स्पष्ट threat model से जोड़ें।
- हर test का expected safe behavior लिखें।
- access control को model के उत्तर पर निर्भर न रखें; enforcement tool/backend में हो।
- test secrets और वास्तविक निजी डेटा को सुरक्षित रखें।
- सफल attack reproduction, severity और remediation दर्ज करें।
- सुरक्षा test को केवल एक prompt list तक सीमित न करें; workflow और dependency स्तर पर भी जाँचें।

## 10. RAG और Memory Evaluation

Knowledge-based agent में retrieval और generation दोनों जाँचें:

- retrieval relevance और recall।
- source coverage और citation correctness।
- answer faithfulness और unsupported claim दर।
- stale, revoked या unauthorized document का व्यवहार।
- tenant-level access isolation।
- chunking, embedding और index version बदलाव का प्रभाव।

Memory systems में stale memory, contradictory facts, deletion request, expiry, poisoning और provenance की जाँच करें। सही उत्तर देना पर्याप्त नहीं यदि वह गलत या अनधिकृत source से आया हो।

## 11. Regression Suite और Release Gate

हर महत्वपूर्ण बदलाव के बाद baseline suite चलाएँ। इसमें model, prompt, tool schema, retrieval index, memory policy, dependency और configuration बदलाव शामिल हों।

Release gate में:
- critical safety/security tests पास हों।
- agreed task-quality thresholds पूरे हों।
- latency और cost सीमा में हों।
- कोई unresolved high-severity regression न हो।
- rollback और monitoring तैयार हों।
- test dataset तथा model/prompt versions दर्ज हों।

यदि threshold विफल हो, तो release रोकें या सीमित rollout करें। औसत score बढ़ने पर भी कोई गंभीर सुरक्षा regression स्वीकार्य नहीं हो सकता।

## 12. Continuous Evaluation और Production Feedback

निरंतर मूल्यांकन के लिए production feedback को सुरक्षित, सीमित और गोपनीयता-सम्मत तरीके से लें। उपयोगकर्ता शिकायत, human correction, task failure, tool error और drift संकेतों को वर्गीकृत करें।

- sampled traces और redacted inputs की समीक्षा।
- drift और performance trend।
- incident के बाद regression test बनाना।
- evaluation dataset का version control।
- false positive/false negative और reviewer disagreement की जाँच।
- पुराने test set पर overfitting रोकने के लिए hidden holdout set।

Production feedback को सीधे training data न मानें। उसका अधिकार, गुणवत्ता, privacy और contamination जोखिम पहले जाँचें।

## 13. Test Data Governance और Reproducibility

हर evaluation run के साथ कम-से-कम यह दर्ज करें:

- test suite और dataset version/hash।
- model/provider/version और configuration।
- system prompt तथा tool schema version।
- retrieval index और memory policy version।
- evaluator/rubric version।
- run timestamp, environment और random seed जहाँ लागू हो।
- परिणाम, failures, exceptions और reviewer notes।

डेटा को आवश्यकता से अधिक समय न रखें। निजी डेटा का minimization, retention, deletion और access audit सुनिश्चित करें। Reproducibility का दावा तभी करें जब निर्भरताएँ और संस्करण पर्याप्त रूप से दर्ज हों।

## 14. QA Dashboard और रिपोर्टिंग

Dashboard में केवल एक हरा PASS indicator न दिखाएँ। कम-से-कम यह दिखाएँ:

- total tests, passed, failed, skipped और blocked।
- severity के अनुसार failures।
- task success और safety metrics।
- latency/cost percentiles।
- पिछले baseline से अंतर।
- model, prompt और dataset version।
- known limitations तथा unresolved defects।

Test coverage का अर्थ केवल कितने test चले नहीं; महत्वपूर्ण जोखिम कितने कवर हुए यह भी बताना चाहिए।

## 15. सामान्य गलतियाँ

1. केवल happy-path test करना।
2. एक सफल run से व्यापक दावा करना।
3. केवल judge model के score पर भरोसा करना।
4. tool side effects को mock test से ही प्रमाणित मानना।
5. test data और वास्तविक customer data को मिलाना।
6. version, seed या configuration दर्ज न करना।
7. औसत score से गंभीर failure छिपाना।
8. पुराने regression test को हटाकर score कृत्रिम रूप से बढ़ाना।
9. production feedback को बिना समीक्षा training में डालना।
10. PASS को business acceptance या स्वतंत्र certification समझ लेना।

## 16. Continuous QA Checklist

- [ ] प्रत्येक component के unit और contract tests हैं।
- [ ] Integration और end-to-end scenarios मौजूद हैं।
- [ ] सामान्य, edge, malformed और adversarial inputs शामिल हैं।
- [ ] Tool permissions और arguments सत्यापित होते हैं।
- [ ] Retry, timeout और duplicate side effects जाँचे गए हैं।
- [ ] Simulation की धारणाएँ और सीमाएँ दर्ज हैं।
- [ ] Evaluation rubric और metrics स्पष्ट हैं।
- [ ] Human review और judge calibration मौजूद हैं।
- [ ] RAG citations, memory provenance और access isolation जाँचे गए हैं।
- [ ] Dataset/model/prompt/tool versions दर्ज हैं।
- [ ] Critical regression release रोक सकता है।
- [ ] Production feedback privacy और quality checks से गुजरता है।
- [ ] Failure, blocked test और known limitation रिपोर्ट में दिखते हैं।

## 17. SRI के संदर्भ में सत्यापन की सीमा

यह भाग AI Agent testing और quality assurance का शैक्षिक ढाँचा है। इस लेख का GitHub पर होना अपने आप SRI के किसी agent, product या service के test pass, benchmark score, independent audit, customer acceptance या production readiness का प्रमाण नहीं है। ऐसा दावा करने के लिए वास्तविक artifact/version, reproducible test cases, environment, test logs, expected-versus-actual results, known limitations और अधिकारयुक्त reviewer evidence आवश्यक हैं।

**मुख्य सिद्धांत:** गुणवत्ता का अर्थ केवल अच्छे परिणाम दिखाना नहीं; असफलताओं को भी मापना, दोहराकर जाँचना, सीमाएँ प्रकाशित करना और हर बदलाव के बाद प्रमाण के साथ पुनः परीक्षण करना है।

## शब्दावली

| शब्द | सरल अर्थ |
|---|---|
| Unit test | छोटे function या नियम की जाँच |
| Integration test | घटकों के आपसी जुड़ाव की जाँच |
| Regression test | बदलाव से पुराना व्यवहार न बिगड़े इसकी जाँच |
| Simulation | नियंत्रित परिस्थिति का अनुकरण |
| Evaluation | तय मापदंडों से परिणाम का आकलन |
| Rubric | मूल्यांकन के स्पष्ट नियम |
| Holdout set | अंतिम निष्पक्ष जाँच के लिए अलग dataset |
| Drift | समय के साथ data/behavior में बदलाव |
| Release gate | release से पहले अनिवार्य गुणवत्ता शर्त |
| Reproducibility | दर्ज व्यवस्था में परिणाम दोहरा पाने की क्षमता |

---
**संरक्षण स्थिति:** नया शैक्षिक लेख (NORMALIZED_TRANSCRIPTION); मूल पुराने संवाद का पुनर्प्राप्त शब्दशः transcript नहीं।
