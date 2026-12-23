# भाग 205 — B2B Discovery, Requirements Elicitation, Solution Scoping एवं Proposal Engineering

![Discovery से requirements, scope और proposal तक का प्रवाह](../assets/diagrams/part-205-b2b-discovery-requirements-scope-proposal.svg)

## 1. इस भाग का उद्देश्य

पिछले भाग में हमने खरीदार की पात्रता और नैतिक ग्राहक-अर्जन समझा। अब प्रश्न है: जब कोई योग्य संगठन बातचीत के लिए तैयार हो, तब उसकी आवश्यकता को स्पष्ट काम, मापने योग्य परिणाम और सीमित प्रस्ताव में कैसे बदला जाए?

**Discovery** समस्या और संदर्भ समझने की प्रक्रिया है। **Requirements elicitation** संबंधित लोगों से जरूरतें, नियम और सीमाएँ व्यवस्थित रूप से जानना है। **Solution scoping** तय करता है कि प्रस्तावित कार्य में क्या शामिल होगा और क्या नहीं। **Proposal engineering** इन सबको ग्राहक द्वारा समीक्षा और स्वीकृति योग्य व्यावसायिक दस्तावेज़ में बदलता है।

इस प्रक्रिया में ग्राहक की कही हर बात को तुरंत feature request न मानें। पहले समझें कि वह किस परिणाम की कोशिश कर रहा है, अभी कैसे काम करता है और समस्या का प्रमाण क्या है। GOV.UK Service Manual भी discovery में उपयोगकर्ताओं, उनके मौजूदा तरीकों, समस्याओं और आवश्यक परिणामों को समझने तथा अप्रमाणित विचारों को assumptions मानकर जाँचने पर जोर देता है। [GOV.UK — Learning about users and their needs](https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs)।

## 2. Discovery से पहले तैयारी

किसी बैठक से पहले उपलब्ध प्रमाण पढ़ें और प्रश्न तैयार करें:

- संगठन और संबंधित विभाग का सत्यापित परिचय;
- खरीदार द्वारा बताए गए उपयोग-मामले का प्रारंभिक विवरण;
- वर्तमान उत्पाद/प्रक्रिया और उपलब्ध सार्वजनिक जानकारी;
- SRI के संबंधित मौजूदा उत्पाद का वास्तविक version, test report और सीमाएँ;
- ज्ञात technical, privacy, security, licensing और delivery constraints;
- बैठक का उद्देश्य, अपेक्षित प्रतिभागी और समय।

SRI के उत्पाद की क्षमता का अनुमान लगाकर ग्राहक को आश्वासन न दें। पहले वास्तविक artifact और परीक्षण रिकॉर्ड देखें। यदि कोई क्षमता जाँची नहीं गई है, उसे “अभी सत्यापित नहीं” कहें।

## 3. Discovery बैठक: समस्या को समझना

एक व्यवस्थित discovery बातचीत इन विषयों को कवर कर सकती है:

### 3.1 संदर्भ और परिणाम
- संगठन कौन-सा काम पूरा करना चाहता है?
- यह काम किस विभाग/भूमिका के लिए है?
- सही परिणाम कैसा दिखेगा?
- यह काम कितनी बार होता है और किन परिस्थितियों में?

### 3.2 वर्तमान प्रक्रिया
- आज यह काम कैसे किया जाता है?
- कौन-से software, vendor, spreadsheet या manual steps उपयोग होते हैं?
- प्रक्रिया में कौन-से hand-offs और approvals हैं?
- कहाँ देरी, त्रुटि, दोहराव या अतिरिक्त लागत आती है?

### 3.3 समस्या का प्रमाण
- समस्या कितनी बार हुई?
- क्या कोई उदाहरण, sample, log या माप उपलब्ध है?
- उसका असर समय, गुणवत्ता, जोखिम या खर्च पर कैसे मापा गया?
- क्या यह एक अपवाद है या नियमित समस्या?

### 3.4 खरीद और निर्णय प्रक्रिया
- उपयोगकर्ता, technical reviewer, budget owner और approver कौन हैं?
- क्या procurement, legal, security या privacy review चाहिए?
- मूल्यांकन और निर्णय की अनुमानित तारीख क्या है?
- क्या कोई स्वीकृत budget या खरीद प्रक्रिया है?

### 3.5 समाधान की शर्तें
- आवश्यक output, format और भाषा क्या है?
- कौन-से systems से integration चाहिए?
- data कहाँ रहेगा और कौन access करेगा?
- किन परिस्थितियों में समाधान स्वीकार नहीं होगा?

सिर्फ feature पूछने के बजाय काम का उद्देश्य समझें। GOV.UK guidance user needs को वास्तविक उपयोगकर्ता प्रमाण पर आधारित रखने और जरूरत को किसी पहले से चुने हुए solution से अलग लिखने की सलाह देती है। [GOV.UK — Understand user needs](https://www.gov.uk/service-manual/service-standard/point-1-understand-user-needs)।

## 4. आवश्यकता लिखने की विधि

उपयोगकर्ता की जरूरत को सरल वाक्य में लिखें:

**“जब [परिस्थिति] हो, [भूमिका] को [काम] करना है, ताकि [वांछित परिणाम] प्राप्त हो।”**

उदाहरण (काल्पनिक):
“जब वित्त टीम महीने के अंत में supplier invoices जाँचती है, उसे दस्तावेज़ों से निर्धारित fields निकालकर review queue में देखना है, ताकि manual sorting कम हो।”

यह वाक्य समस्या और परिणाम बताता है; यह अभी किसी खास AI model या तकनीक को अनिवार्य नहीं बनाता।

### आवश्यकता के प्रकार

1. **Business requirement:** संगठन किस व्यावसायिक परिणाम की अपेक्षा करता है?
2. **User requirement:** उपयोगकर्ता को कौन-सा काम करना है?
3. **Functional requirement:** प्रणाली को कौन-सा व्यवहार करना चाहिए?
4. **Non-functional requirement:** performance, reliability, accessibility, security या usability का अपेक्षित स्तर क्या है?
5. **Data requirement:** input, output, schema, retention और data quality की शर्तें क्या हैं?
6. **Integration requirement:** कौन-सा system, API, identity provider या file format जुड़ना चाहिए?
7. **Operational requirement:** monitoring, support, backup, recovery और maintenance की क्या जरूरत है?
8. **Compliance / contractual requirement:** कौन-से लागू नियम, contract clauses या customer policies पूरी करनी हैं?

हर requirement के साथ source, owner, priority, verification method और status रखें।

## 5. Requirement को testable बनाना

अस्पष्ट वाक्य: “सिस्टम तेज होना चाहिए।”

जाँचने योग्य वाक्य: “स्वीकृत test dataset और निर्दिष्ट environment में 95% valid requests का response 4 seconds या कम होना चाहिए।” यह केवल उदाहरण है—वास्तविक threshold ग्राहक की आवश्यकता, baseline और परीक्षण से तय होगा।

अस्पष्ट वाक्य: “AI सही परिणाम दे।”

जाँचने योग्य वाक्य: “ग्राहक द्वारा स्वीकृत representative test set पर निर्धारित fields की extraction accuracy agreed threshold से कम नहीं होगी; evaluation method, excluded cases और human review path पहले लिखे जाएँगे।”

ध्यान दें:
- माप की इकाई लिखें;
- test environment और dataset तय करें;
- edge cases और failure handling लिखें;
- pass/fail सीमा पहले तय करें;
- किस पक्ष की जिम्मेदारी है, दर्ज करें;
- acceptance evidence का प्रकार तय करें।

AI systems में परिणाम probabilistic हो सकते हैं। इसलिए हर output की पूर्ण शुद्धता का अवास्तविक वादा न करें। जहाँ आवश्यक हो, confidence threshold, human review, escalation और unsafe/unknown output का व्यवहार परिभाषित करें।

## 6. प्राथमिकता तय करना

हर आवश्यकता समान महत्त्व की नहीं होती। एक सरल प्राथमिकता मॉडल:

- **Must:** इसके बिना मूल उपयोग-मामला स्वीकार्य नहीं।
- **Should:** महत्त्वपूर्ण, लेकिन सीमित अस्थायी workaround संभव।
- **Could:** उपयोगी सुधार, यदि समय/लागत अनुमति दें।
- **Out of scope:** इस प्रस्ताव या संस्करण में शामिल नहीं।

प्राथमिकता का कारण लिखें—व्यावसायिक प्रभाव, जोखिम, उपयोगकर्ता आवश्यकता, कानूनी बाध्यता या निर्भरता। केवल सबसे ऊँची आवाज़ वाले stakeholder की इच्छा को प्राथमिकता न बनाएं।

## 7. Solution Scoping: सीमा स्पष्ट करना

Scope document में कम-से-कम यह लिखें:

### Included
- कौन-सा product/service और version;
- कौन-से features, workflows और outputs;
- कितने users, records, files या usage volume;
- कौन-सा deployment/hosting model;
- कौन-सी integrations;
- testing और documentation;
- training/onboarding;
- support की अवधि और channel।

### Excluded
- वे features जो इस version में नहीं हैं;
- अनिर्धारित custom integrations;
- ग्राहक के third-party systems की मरम्मत;
- data cleaning या migration, यदि स्पष्ट रूप से शामिल न हो;
- अनलिमिटेड usage या अनिश्चित support;
- ऐसी certifications या compliance guarantees जो उपलब्ध नहीं हैं।

### Assumptions
- ग्राहक आवश्यक data और access समय पर देगा;
- sample data उपयोग की अनुमति है;
- third-party API उपलब्ध और वैध रहेगा;
- customer approver तय समय में feedback देगा।

Assumption को तथ्य न मानें। ग्राहक की लिखित पुष्टि न मिले तो उसे “pending confirmation” रखें।

### Dependencies
- customer environment और credentials;
- vendor/API access;
- security review;
- data format;
- procurement approval;
- test users और representative sample data।

## 8. Acceptance Criteria और Definition of Done

Acceptance criteria बताते हैं कि ग्राहक किस प्रमाण के आधार पर deliverable स्वीकार करेगा। प्रत्येक requirement को एक या अधिक test cases से जोड़ें।

उदाहरण:
- Given: स्वीकृत CSV schema वाली test file उपलब्ध है।
- When: उपयोगकर्ता file को निर्धारित workflow में submit करता है।
- Then: system निर्धारित fields निकालकर preview दिखाता है और validation errors अलग बताता है।

एक अच्छे acceptance criterion में:
1. प्रारंभिक स्थिति (Given);
2. क्रिया (When);
3. अपेक्षित परिणाम (Then);
4. pass/fail नियम;
5. test data और environment;
6. evidence artifact;
7. reviewer/approver;
8. review window और rejection process शामिल हों।

**Definition of Done** टीम की आंतरिक पूर्णता शर्तें हैं—जैसे code review, automated tests, security checks और documentation। **Customer Acceptance** ग्राहक के agreed criteria पर deliverable स्वीकार करने का रिकॉर्ड है। दोनों एक नहीं हैं।

GOV.UK की user story guidance में user, need और goal के साथ acceptance criteria को जाँच सूची की तरह उपयोग करने की बात है। [GOV.UK — Writing user stories](https://www.gov.uk/service-manual/agile-delivery/writing-user-stories)।

## 9. Requirement Traceability Matrix

एक requirement को उसके स्रोत से लेकर test और acceptance तक जोड़ें:

| ID | आवश्यकता | स्रोत/मालिक | समाधान घटक | परीक्षण | प्रमाण | स्थिति |
|---|---|---|---|---|---|---|
| REQ-01 | निर्धारित fields निकालना | ग्राहक workflow owner | Extraction module | TEST-01 | Test report | Draft |
| REQ-02 | Invalid file पर error दिखाना | User interview | Validation layer | TEST-02 | Screenshot/log | Draft |
| REQ-03 | Reviewer approval | Compliance stakeholder | Review queue | TEST-03 | Approval record | Unknown |

हर ID स्थिर रखें। Requirement बदलने पर उसका नया version, कारण, प्रभाव और approval दर्ज करें। इससे पता चलता है कि कोई आवश्यकता छूट गई या ऐसा feature बन गया जिसकी माँग/स्वीकृति नहीं थी। UK Government Functional Standard में two-way traceability को requirement से solution तक और solution से वापस requirement तक संबंध के रूप में परिभाषित किया गया है। [GovS 005 — Digital](https://assets.publishing.service.gov.uk/media/6ac79c84e8ef5609e7c933b4/GovS005_Digital_v2.2_2026.pdf)。

## 10. Risk, Security और Data Review

AI/Software proposal में इन प्रश्नों को scope के भीतर रखें:
- क्या personal, confidential या regulated data उपयोग होगा?
- data processing का उद्देश्य और अधिकार क्या है?
- data कहाँ store/process होगा?
- third-party model/API को क्या भेजा जाएगा?
- access control, encryption और logging की जरूरत क्या है?
- retention और deletion कैसे होंगे?
- prompt injection, data leakage, misuse या inaccurate output का जोखिम क्या है?
- human oversight और escalation कहाँ जरूरी है?
- backup, recovery और incident response किसकी जिम्मेदारी है?

जो सुरक्षा नियंत्रण वास्तव में लागू और परीक्षणित नहीं हैं, उन्हें “included” न लिखें। आवश्यक सुरक्षा समीक्षा लंबित हो तो proposal को conditional या blocked रखें।

## 11. Proposal Engineering: प्रस्ताव की संरचना

एक पेशेवर प्रस्ताव में:

1. **Cover / Version:** प्रस्ताव ID, तारीख, version, expiry और पक्षों के नाम।
2. **Executive Summary:** ग्राहक की समस्या और प्रस्तावित परिणाम।
3. **Current-State Understanding:** discovery से निकले सत्यापित तथ्य।
4. **Proposed Solution:** उत्पाद/सेवा का सही नाम, version और सीमाएँ।
5. **Requirements Mapping:** कौन-सी आवश्यकता कैसे पूरी होगी।
6. **Deliverables:** अंतिम files, access, reports, configuration या सेवा।
7. **Scope and Exclusions:** शामिल और बाहर की वस्तुएँ।
8. **Implementation Plan:** चरण, milestones और dependencies।
9. **Testing and Acceptance:** test cases, thresholds और approval path।
10. **Security and Data:** processing, storage, access और risk assumptions।
11. **Responsibilities:** SRI और ग्राहक के कार्य।
12. **Commercial Terms:** अधिकृत कीमत, taxes, payment schedule और validity।
13. **Licence / IP:** ownership, usage rights और third-party components।
14. **Support / SLA:** support hours, channels, response targets और exclusions।
15. **Change Control:** बदलाव कैसे माँगा, मूल्यांकित और स्वीकृत होगा।
16. **Approval:** अधिकृत हस्ताक्षर/PO/लिखित स्वीकृति का तरीका।

प्रस्ताव को version-controlled रखें। ग्राहक को भेजे गए प्रस्ताव और आंतरिक draft को एक जैसा मानकर न चलें।

## 12. Change Control: Scope Creep से सुरक्षा

बैठक के बाद “एक छोटा बदलाव” भी समय, लागत, जोखिम या testing बदल सकता है। हर बदलाव के लिए:
- Change Request ID;
- बदलाव का विवरण और कारण;
- प्रभावित requirements और deliverables;
- समय/लागत/security/privacy पर प्रभाव;
- नया acceptance test;
- ग्राहक का अधिकृत approval;
- revised proposal/version दर्ज करें।

लिखित स्वीकृति से पहले अतिरिक्त काम को मौजूदा scope में शामिल न मानें। मौखिक चर्चा को change approval न समझें।

## 13. काल्पनिक worked example

मान लें एक खरीदार supplier invoices की manual sorting कम करना चाहता है। Discovery में पता चलता है कि उसे केवल invoice number, date, supplier name और total निकालने हैं; परंतु हर invoice पर human review अनिवार्य है।

प्रारंभिक scope:
- ग्राहक द्वारा स्वीकृत sample files;
- निर्धारित fields का extraction;
- review queue में confidence/validation संकेत;
- invalid files के लिए error report;
- test report और उपयोग निर्देश।

Out of scope:
- automatic payment;
- accounting system integration;
- tax/legal correctness का निर्णय;
- बिना अलग परीक्षण के सभी भाषाओं/फॉर्मेट की गारंटी।

Acceptance test:
- दोनों पक्ष representative test set और expected values तय करें;
- field-wise accuracy की गणना करें;
- missing/ambiguous values का व्यवहार जाँचें;
- human reviewer approval का रिकॉर्ड देखें;
- pass/fail threshold प्रस्ताव में लिखें।

यह काल्पनिक उदाहरण है। यह किसी SRI product की मौजूदा capability या किसी वास्तविक खरीदार की माँग का प्रमाण नहीं है।

## 14. Proposal Gate: कब प्रस्ताव रोकना चाहिए?

प्रस्ताव जारी न करें यदि:
- समस्या और उपयोग-मामला अस्पष्ट है;
- उत्पाद का संबंधित कार्य परीक्षणित नहीं;
- ownership/licensing अधिकार अनिश्चित हैं;
- ग्राहक का data/security requirement पूरा नहीं हो सकता;
- delivery capacity उपलब्ध नहीं;
- acceptance criteria पर सहमति नहीं;
- price/cost approval नहीं;
- खरीदकर्ता या स्वीकृति मार्ग अस्पष्ट है;
- कानूनी या procurement blocker लंबित है।

स्थिति को साफ लिखें: **READY**, **CONDITIONAL**, **BLOCKED** या **NOT VERIFIED**। अनिश्चितता को छिपाकर निश्चित वादा न करें।

## 15. SRI के लिए लागू सिद्धांत

SRI के मौजूदा उत्पाद/टूल/AI सेवा को किसी खरीदार के सामने रखने से पहले:
- वास्तविक artifact और version पहचानें;
- test evidence और ज्ञात सीमाएँ संलग्न करें;
- ग्राहक आवश्यकता से requirement mapping बनाएँ;
- scope और exclusions स्पष्ट करें;
- rights, security, data और support जाँचें;
- acceptance criteria पहले से तय करें;
- अधिकृत प्रस्ताव और कीमत के बिना commercial commitment न करें।

इस भाग का लेखन किसी वास्तविक SRI discovery meeting, ग्राहक requirement, प्रस्ताव, स्वीकृति, contract, payment या income को प्रमाणित नहीं करता। ये अलग-अलग रिकॉर्ड और प्रमाण माँगते हैं।

## 16. निष्कर्ष

एक विश्वसनीय प्रस्ताव अनुमान से नहीं बनता। उसका आधार है:

**ग्राहक का संदर्भ → प्रमाणित समस्या → उपयोगकर्ता आवश्यकता → testable requirements → priority → scope → acceptance criteria → risk review → commercial proposal → written approval → controlled delivery।**

यदि requirement अस्पष्ट है, तो पहले प्रश्न पूछें। यदि क्षमता प्रमाणित नहीं है, तो परीक्षण करें। यदि scope बदला है, तो version और approval अपडेट करें। यदि acceptance प्रमाण नहीं है, तो ग्राहक-स्वीकृति का दावा न करें।

## सार्वजनिक संदर्भ

1. [GOV.UK — Learning about users and their needs](https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs)
2. [GOV.UK — Understand user needs](https://www.gov.uk/service-manual/service-standard/point-1-understand-user-needs)
3. [GOV.UK — Writing user stories and acceptance criteria](https://www.gov.uk/service-manual/agile-delivery/writing-user-stories)
4. [UK Government Functional Standard GovS 005 — Digital](https://assets.publishing.service.gov.uk/media/6ac79c84e8ef5609e7c933b4/GovS005_Digital_v2.2_2026.pdf)

---
**श्रृंखला स्थिति:** भाग 205 नया हिंदी शैक्षिक लेख है; इसे किसी पुराने संवाद का शब्दशः recovered transcript नहीं कहा जा रहा।
