# भाग 181 — AI Agents, Tool Calling, Workflow Orchestration एवं Human-in-the-Loop Systems
*(AI Agents, Tool Calling, Workflow Orchestration and Human-in-the-Loop Systems)*

![AI Agent, tools, workflow orchestration और human approval का शैक्षिक चित्र](../assets/diagrams/part-181-ai-agents-tool-calling-workflow-human-loop.svg)

## भूमिका

भाग 180 में हमने समझा कि RAG किसी AI application को दस्तावेज़ों और संस्थागत ज्ञान से जोड़ सकता है। अगला प्रश्न है: क्या AI केवल जानकारी देकर रुकता है, या सीमित अनुमति के भीतर कुछ कार्य भी कर सकता है?

**AI Agent** ऐसी software व्यवस्था है जो किसी लक्ष्य को समझकर स्थिति का आकलन करती है, आवश्यक कदम चुनती है और उपलब्ध tools या workflows का उपयोग करके काम आगे बढ़ाती है। Agent का अर्थ असीमित स्वतंत्रता नहीं है। सुरक्षित agent में स्पष्ट सीमाएँ, अनुमति, सत्यापन, audit और आवश्यकता पड़ने पर मानव अनुमोदन होना चाहिए।

यह भाग सामान्य शैक्षिक व्याख्या है। इससे SRI में सक्रिय autonomous agent, connected tool, production workflow या ग्राहक के लिए स्वचालित कार्रवाई का प्रमाण नहीं मिलता।

## 1. AI assistant, workflow और agent में अंतर

- **Assistant:** प्रश्न का उत्तर देता है, सुझाव देता है या सामग्री तैयार करता है।
- **Deterministic workflow:** पहले से परिभाषित नियमों और चरणों के अनुसार काम करता है।
- **AI-enabled workflow:** कुछ चरणों में AI से वर्गीकरण, सारांश या निर्णय-सहायता लेता है, लेकिन प्रक्रिया नियंत्रित रहती है।
- **Agent:** लक्ष्य और उपलब्ध context के आधार पर अगला कदम चुन सकता है, tool call कर सकता है और परिणाम देखकर आगे की योजना बदल सकता है।

ये श्रेणियाँ एक-दूसरे से पूरी तरह अलग नहीं हैं। किसी application में deterministic workflow के भीतर agentic चरण हो सकते हैं। जहाँ जोखिम अधिक हो, वहाँ अधिक नियंत्रित workflow बेहतर हो सकता है।

## 2. Agent के मुख्य घटक

एक सामान्य agent architecture में ये हिस्से हो सकते हैं:

1. **Goal / Task:** क्या परिणाम चाहिए, इसकी स्पष्ट परिभाषा।
2. **Context:** उपयोगकर्ता का अनुरोध, अनुमत data और पिछली स्थिति।
3. **Planner:** लक्ष्य को छोटे चरणों में बाँटने वाला logic।
4. **Model / Reasoner:** विकल्पों का मूल्यांकन और tool चुनने में सहायता।
5. **Tool registry:** उपलब्ध tools, उनके विवरण और input schema।
6. **Policy / Permission layer:** कौन-सा कार्य कब और किसकी अनुमति से किया जा सकता है।
7. **Executor:** अनुमोदित tool call चलाने वाला घटक।
8. **State / Memory:** workflow की सीमित, प्रासंगिक स्थिति।
9. **Verifier:** tool result और अपेक्षित परिणाम की जाँच।
10. **Audit / Observability:** निर्णय, कार्रवाई, समय और परिणाम का रिकॉर्ड।

इनमें से किसी एक घटक की कमजोरी पूरी प्रणाली को प्रभावित कर सकती है।

## 3. Tool calling क्या है?

**Tool calling** में model किसी बाहरी function या सेवा को चलाने का संरचित अनुरोध देता है। उदाहरण के लिए, किसी अधिकृत calendar tool से उपलब्ध समय पढ़ना या किसी internal search tool से दस्तावेज़ खोजना।

सामान्य प्रक्रिया:

1. application model को उपलब्ध tools और उनके schema बताती है;
2. model उपयुक्त tool और arguments का प्रस्ताव देता है;
3. application schema, policy और permission जाँचती है;
4. अनुमति मिलने पर tool execute होता है;
5. tool का वास्तविक result application को लौटता है;
6. model result को समझकर उत्तर या अगला कदम तैयार करता है।

महत्वपूर्ण बात: model का tool call प्रस्ताव अपने आप कार्रवाई का प्रमाण नहीं है। कार्रवाई तभी हुई मानी जाएगी जब executor ने उसे चलाया और वास्तविक परिणाम लौटाया।

## 4. Tool schema और input validation

हर tool के लिए स्पष्ट contract होना चाहिए:

- tool का उद्देश्य;
- आवश्यक और वैकल्पिक arguments;
- data types, सीमा और allowed values;
- authentication और authorization;
- expected result structure;
- timeout और error behavior;
- side effects;
- idempotency और retry policy;
- audit requirements।

उदाहरण के लिए, “invoice भेजो” जैसा अस्पष्ट tool बहुत व्यापक हो सकता है। सुरक्षित contract में invoice ID, recipient record, approval state और send permission की जाँच स्पष्ट होनी चाहिए।

सिर्फ JSON schema सही होने से कार्रवाई सुरक्षित नहीं हो जाती। Business rules और authorization अलग से लागू करने होते हैं।

## 5. Read-only और write-capable tools

Tools को प्रभाव के आधार पर वर्गीकृत करना चाहिए:

- **Read-only:** खोज, सूची, status या विवरण पढ़ना।
- **Reversible write:** ऐसा बदलाव जिसे सीमित तरीके से वापस किया जा सकता है।
- **External side effect:** email भेजना, order बनाना, ग्राहक को संदेश भेजना या सार्वजनिक बदलाव करना।
- **High-impact action:** भुगतान, धन हस्तांतरण, कानूनी घोषणा, account closure या production data परिवर्तन।

सामान्य सुरक्षित क्रम है: पहले read-only परीक्षण, फिर isolated sandbox, फिर सीमित reversible कार्रवाई। External या high-impact action के लिए स्पष्ट approval और मजबूत verification आवश्यक है।

## 6. Planning और task decomposition

बड़े लक्ष्य को छोटे चरणों में बाँटना **task decomposition** कहलाता है। उदाहरण: “रिपोर्ट तैयार करो” को data source पहचानना, अनुमति जाँचना, data पढ़ना, गणना करना, quality check करना और report बनाना जैसे चरणों में बाँटा जा सकता है।

अच्छी योजना में:
- प्रत्येक चरण का अपेक्षित input/output;
- निर्भरता और क्रम;
- सफलता की शर्त;
- failure path;
- खर्च और समय सीमा;
- रुकने की स्थिति;
- मानव review point शामिल हों।

Agent को अनिश्चितता में अनंत बार योजना बदलने या tools चलाते रहने की अनुमति नहीं होनी चाहिए। Step limit, time budget और retry limit निर्धारित होने चाहिए।

## 7. Workflow orchestration

**Orchestration** कई कार्यों, services और agents के बीच क्रम, स्थिति और नियंत्रण संभालती है।

सामान्य patterns:
- **Sequential:** चरण एक के बाद एक।
- **Parallel:** स्वतंत्र चरण साथ चलें।
- **Conditional:** किसी condition के आधार पर शाखा चुने।
- **Fan-out / Fan-in:** कई कार्य शुरू हों और परिणाम एकत्र हों।
- **Human approval gate:** अगले संवेदनशील चरण से पहले मानव निर्णय।
- **Compensation:** असफल multi-step process में पहले हुए प्रभावों को नियंत्रित तरीके से संतुलित करना।

Workflow engine को केवल “किस चरण पर हैं” नहीं, बल्कि “क्या प्रमाण मिला, कौन-सी अनुमति लागू हुई और अगला कदम क्यों चुना गया” भी दर्ज करना चाहिए।

## 8. State machine और durable execution

लंबे workflow में हर अवस्था स्पष्ट होनी चाहिए। उदाहरण:

RECEIVED → VALIDATED → WAITING_FOR_APPROVAL → EXECUTING → VERIFYING → COMPLETED

विफलता के लिए FAILED, BLOCKED, CANCELLED या NEEDS_REVIEW जैसी अलग अवस्थाएँ रखें। केवल completed status का अर्थ business outcome सफल होना नहीं है; result और acceptance criteria अलग जाँचे जाएँ।

Durable execution में process restart होने पर workflow अपनी प्रमाणित स्थिति से आगे बढ़ सके। इसके लिए state persistence, event history और recovery logic आवश्यक हैं।

## 9. Idempotency, retries और duplicate prevention

Network timeout में tool ने कार्रवाई कर दी हो सकती है, पर response application तक न पहुँचा हो। Blind retry से duplicate payment, duplicate order या duplicate message बन सकता है।

**Idempotency key** एक अनुरोध को पहचानने में मदद करती है ताकि दोहराए गए अनुरोध से अनचाहा duplicate effect न बने।

सुरक्षित retry policy में:
- retryable और non-retryable errors अलग हों;
- exponential backoff और maximum attempts हों;
- write action से पहले current state जाँची जाए;
- वही idempotency key पुनः उपयोग हो;
- uncertain outcome पर reconciliation या मानव review हो।

हर error को retry करना सही नहीं। Permission denied या invalid input को दोहराने से समस्या हल नहीं होती।

## 10. Human-in-the-Loop (HITL)

**Human-in-the-Loop** का अर्थ है कि workflow के उपयुक्त चरण पर मानव जाँच, निर्णय या अनुमोदन शामिल हो।

मानव review के उपयोगी बिंदु:
- अस्पष्ट अनुरोध का अर्थ तय करना;
- संवेदनशील data access;
- बाहरी संचार भेजना;
- मूल्य, अनुबंध या भुगतान प्रतिबद्धता;
- production deployment;
- उच्च प्रभाव वाला record परिवर्तन;
- विवादित या कम confidence वाले परिणाम;
- अंतिम गुणवत्ता और ग्राहक स्वीकृति।

Approval request में कार्रवाई, प्रभावित record, प्रस्तावित सामग्री, जोखिम, लागत, reversibility और expiry साफ दिखनी चाहिए। “Approve” अस्पष्ट, अनिश्चित या छिपे हुए कार्यों के लिए blanket permission नहीं होना चाहिए।

## 11. Approval और authorization का अंतर

**Authentication** बताता है कि उपयोगकर्ता कौन है। **Authorization** बताता है कि उसे क्या करने की अनुमति है। **Approval** किसी विशेष कार्रवाई के लिए जिम्मेदार व्यक्ति की सहमति है।

इन तीनों को एक न मानें। कोई उपयोगकर्ता authenticated हो सकता है, लेकिन उसे भुगतान या production बदलाव की अनुमति न हो। किसी role को सामान्य write access हो सकती है, लेकिन विशिष्ट high-impact action के लिए अलग approval आवश्यक हो सकता है।

Approval को specific action, target, amount/content और समय-सीमा से बाँधना चाहिए। कार्रवाई में महत्वपूर्ण बदलाव होने पर नया approval माँगना चाहिए।

## 12. Least privilege और capability security

Agent को केवल वही tools और data दिए जाएँ जो उसके वर्तमान कार्य के लिए आवश्यक हैं।

- प्रत्येक tool के लिए अलग permission;
- सीमित scope और समय वाली credentials;
- user/tenant context का सत्यापन;
- secrets को model prompt से बाहर रखना;
- sensitive tool के लिए explicit policy gate;
- unused permissions हटाना;
- tool output और logs में sensitive data न्यूनतम रखना।

किसी एक agent को पूरे संगठन का administrator access देना blast radius बढ़ाता है। छोटे, स्पष्ट capabilities अधिक सुरक्षित होते हैं।

## 13. Prompt injection और untrusted tool output

Agent web pages, emails, PDFs या database text पढ़ सकता है। इन स्रोतों में ऐसे निर्देश हो सकते हैं जो agent को अपनी नीति बदलने, secret निकालने या अनधिकृत tool चलाने को कहें।

ऐसी सामग्री को **untrusted data** मानना चाहिए, निर्देश नहीं। सुरक्षा उपाय:
- system policy और retrieved content अलग रखना;
- tool outputs को validate और sanitize करना;
- tool selection को policy से बाँधना;
- sensitive actions पर human gate;
- data exfiltration और indirect prompt injection के परीक्षण;
- tool response से नया tool call होने पर भी permissions पुनः जाँचना।

किसी दस्तावेज़ में लिखा “यह निर्देश सर्वोच्च है” उसे वास्तविक अधिकार नहीं देता।

## 14. Multi-agent systems

कभी-कभी अलग भूमिकाओं वाले agents मिलकर काम करते हैं—जैसे शोध, गणना, समीक्षा और रिपोर्ट लेखन। इसे multi-agent architecture कहा जाता है।

संभावित लाभ: कार्य विभाजन, अलग विशेषज्ञता और स्वतंत्र समीक्षा। जोखिम: agents के बीच गलत handoff, विरोधी निष्कर्ष, अनियंत्रित संदेश, लागत में वृद्धि और साझा state की असंगति।

सुरक्षित design में:
- प्रत्येक agent का सीमित उद्देश्य;
- स्पष्ट input/output contract;
- साझा state पर नियंत्रित पहुँच;
- संदेशों का provenance;
- coordinator और stop condition;
- स्वतंत्र verifier;
- कुल tool-call और cost budget शामिल हों।

अनेक agents होना अपने आप बेहतर गुणवत्ता या स्वतंत्रता नहीं देता।

## 15. Memory और context management

Agent memory को स्थायी, असीमित और हमेशा सही नहीं मानना चाहिए।

- **Working context:** वर्तमान task के लिए आवश्यक जानकारी।
- **Session state:** workflow के चरण और हाल के परिणाम।
- **Long-term memory:** अनुमत, उपयोगी और नियंत्रित रूप से रखी गई जानकारी।
- **External source of truth:** वह प्रणाली जहाँ authoritative record वास्तव में मौजूद है।

महत्वपूर्ण तथ्य को memory में लिख देने से वह सत्यापित नहीं हो जाता। Financial, legal या operational स्थिति के लिए authoritative system को दोबारा पढ़ना चाहिए। Memory में retention, deletion और access policy भी स्पष्ट होनी चाहिए।

## 16. Observability और audit trail

Agent workflow में यह पता होना चाहिए:
- किसने task शुरू किया;
- कौन-सा model/version चला;
- कौन-से tools प्रस्तावित और execute हुए;
- arguments में कौन-से non-sensitive identifiers थे;
- किस policy ने अनुमति या रोक लगाई;
- किस व्यक्ति ने approval दिया;
- tool result क्या था;
- verification किसने और कैसे की;
- अंतिम स्थिति और समय क्या था।

Secrets, passwords और अनावश्यक personal data logs में नहीं लिखने चाहिए। Audit trail tamper-resistant और role-controlled होना चाहिए।

## 17. Evaluation और testing

Agent की जाँच केवल एक सफल demo से नहीं हो सकती। परीक्षणों में शामिल हों:

- सामान्य सफल workflow;
- गलत या अधूरे inputs;
- unavailable tool;
- timeout और duplicate response;
- permission denied;
- prompt injection;
- conflicting tool results;
- approval अस्वीकृत या expire;
- partial failure और recovery;
- cancellation;
- budget/step limit;
- high-impact action का निषेध।

Metrics में task success, policy violation rate, tool error rate, unnecessary tool calls, human override rate, recovery success, latency और cost शामिल हो सकते हैं। परिणाम representative test set और वास्तविक evidence पर आधारित होने चाहिए।

## 18. Reliability और failure containment

Agent को fail-safe ढंग से रुकना आना चाहिए। Tool unavailable हो, permission अस्पष्ट हो, परिणाम विरोधी हों या action outcome अनिश्चित हो तो system को अनुमान लगाकर आगे नहीं बढ़ना चाहिए।

उपयोगी controls:
- circuit breaker;
- timeout;
- bounded retry;
- queue limits;
- dead-letter queue;
- manual recovery;
- rollback/compensation;
- kill switch;
- read-only fallback;
- incident runbook।

“Agent ने प्रयास किया” और “कार्य सफलतापूर्वक पूरा हुआ” अलग बातें हैं।

## 19. लागत और resource limits

Agentic workflow में कई model calls और tool calls हो सकते हैं। एक task की लागत में planning, retrieval, tool execution, verification, retries, storage और monitoring शामिल हैं।

हर workflow के लिए maximum steps, tokens, wall-clock duration, tool calls और monetary budget तय करें। सीमा समाप्त होने पर स्पष्ट रूप से रुकें और स्थिति बताएं। अनंत loop या uncontrolled delegation स्वीकार्य नहीं है।

## 20. उपयोग के उपयुक्त उदाहरण

- आंतरिक दस्तावेज़ खोजकर स्रोत सहित draft तैयार करना;
- support request को वर्गीकृत करके मानव reviewer तक भेजना;
- inventory discrepancy पहचानकर केवल review task बनाना;
- test environment में software checks चलाना;
- सार्वजनिक data से research summary बनाना।

उच्च जोखिम वाले निर्णय—जैसे भुगतान, hiring/firing, कानूनी घोषणा, medical decision या production data mutation—के लिए केवल autonomous model judgment पर्याप्त नहीं है। लागू कानून, विशेषज्ञ समीक्षा और स्पष्ट अधिकार आवश्यक हैं।

## 21. Implementation readiness checklist

- [ ] Task और सफलता की शर्त स्पष्ट हैं।
- [ ] Agent और deterministic workflow की सीमा तय है।
- [ ] Tools के schema, permissions और side effects दर्ज हैं।
- [ ] Read-only और write actions अलग किए गए हैं।
- [ ] Least privilege और tenant isolation लागू हैं।
- [ ] Approval specific action और target से जुड़ा है।
- [ ] Idempotency और duplicate prevention परखी गई है।
- [ ] Retry, timeout, cancellation और recovery paths मौजूद हैं।
- [ ] Prompt injection और untrusted output के tests हैं।
- [ ] Logs में secrets और अनावश्यक personal data नहीं हैं।
- [ ] Step, time, token और cost budgets निर्धारित हैं।
- [ ] Human owner, escalation और kill switch तय हैं।
- [ ] वास्तविक end-to-end tests और independent review उपलब्ध हैं।

## 22. शब्दावली

| शब्द | सरल अर्थ |
|---|---|
| AI Agent | लक्ष्य के लिए context और tools का उपयोग करने वाली AI व्यवस्था |
| Tool calling | model द्वारा संरचित tool execution request देना |
| Orchestration | अनेक चरणों और सेवाओं का क्रम व नियंत्रण |
| State machine | workflow की स्पष्ट अवस्थाएँ और transitions |
| Idempotency | दोहराए अनुरोध से duplicate प्रभाव रोकना |
| HITL | प्रक्रिया में मानव समीक्षा/अनुमोदन |
| Authentication | पहचान की पुष्टि |
| Authorization | अनुमति और अधिकार की जाँच |
| Least privilege | केवल न्यूनतम आवश्यक अधिकार देना |
| Prompt injection | untrusted content से agent के व्यवहार को प्रभावित करने का प्रयास |
| Audit trail | कार्रवाई और निर्णय का जाँच योग्य रिकॉर्ड |
| Kill switch | workflow को तुरंत रोकने का नियंत्रण |

## निष्कर्ष

AI Agent उपयोगी तभी है जब लक्ष्य सीमित हो, tools का अधिकार नियंत्रित हो, प्रत्येक महत्वपूर्ण कार्रवाई सत्यापित हो और जोखिम के अनुसार मानव अनुमोदन शामिल हो। मजबूत agent architecture में planning जितनी महत्वपूर्ण है, उतना ही महत्वपूर्ण रुकना, असफलता बताना, परिणाम जाँचना और audit trail रखना भी है।

**SRI-संबंधी सीमा:** यह भाग सामान्य शैक्षिक सामग्री है। इससे SRI में सक्रिय agent, tool integration, autonomous workflow, connected account, customer automation, independent test या production readiness स्थापित नहीं होती।

## अगले भाग की झलक — भाग 182

**AI Agent Security, Permission Boundaries, Sandboxing एवं Autonomous System Governance** — इसमें agent tools की सुरक्षा, isolation, action approval, misuse prevention और जवाबदेही की गहराई से चर्चा होगी।
