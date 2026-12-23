# भाग 221 — Enterprise Architecture, Strategic Planning, Organizational Design एवं Performance Management Frameworks

![रणनीति से परिणाम तक: Enterprise Architecture, संगठन और Performance Management](../assets/diagrams/part-221-enterprise-architecture-strategy-organization-performance.svg)

## 1. परिचय: संगठन को एक जुड़ी हुई प्रणाली के रूप में देखना

किसी संगठन की रणनीति केवल vision statement या लक्ष्य-सूची नहीं है। उसे लोगों, निर्णय-अधिकार, प्रक्रियाओं, डेटा, software, infrastructure, धन और परिणामों में बदलना पड़ता है। यदि ये हिस्से अलग-अलग दिशाओं में काम करें तो दोहराव, अनावश्यक लागत, धीमी सेवा, जोखिम और असंगत निर्णय पैदा हो सकते हैं।

इसलिए चार अवधारणाओं को साथ समझना उपयोगी है:

- **Strategic Planning:** संगठन कहाँ पहुँचना चाहता है, क्यों और किस प्राथमिकता से?
- **Enterprise Architecture (EA):** व्यवसाय, सूचना, applications और technology किस तरह एक-दूसरे से जुड़े हैं?
- **Organizational Design:** काम, भूमिकाएँ, अधिकार और जवाबदेही कैसे व्यवस्थित हैं?
- **Performance Management:** प्रगति और परिणाम कैसे मापे, समझे और सुधारे जाते हैं?

इनका साझा उद्देश्य रणनीति और दैनिक काम के बीच स्पष्ट संबंध बनाना है। कोई framework अपनाने का अर्थ यह नहीं कि संगठन स्वतः सफल, कुशल या प्रमाणित हो गया।

## 2. Strategy: उद्देश्य, दिशा और चुनाव

रणनीति का आरंभ संगठन के उद्देश्य और संदर्भ को समझने से होता है:

1. **Mission:** संगठन किस उद्देश्य से अस्तित्व में है?
2. **Vision:** भविष्य में किस स्थिति तक पहुँचना चाहता है?
3. **Values:** निर्णय लेते समय कौन-से सिद्धांत महत्वपूर्ण हैं?
4. **Strategic themes:** किन व्यापक क्षेत्रों पर ध्यान देना है?
5. **Strategic objectives:** कौन-से परिणाम या क्षमताएँ विकसित करनी हैं?
6. **Initiatives:** उद्देश्य हासिल करने के लिए कौन-से सीमित, संसाधनयुक्त कार्यक्रम चलेंगे?

रणनीति में चुनाव शामिल है। हर अवसर को स्वीकार करना, हर उत्पाद बनाना या हर तकनीक अपनाना रणनीति नहीं है। संगठन को यह भी बताना चाहिए कि वह क्या नहीं करेगा, कौन-सी निर्भरताएँ स्वीकार नहीं करेगा और सीमित संसाधन कहाँ लगाएगा।

अच्छा objective परिणाम बताता है; केवल गतिविधि नहीं। “नई वेबसाइट बनाना” गतिविधि है। “ग्राहक को आवश्यक जानकारी ढूँढने में लगने वाला समय घटाना” परिणाम-केंद्रित उद्देश्य है। वेबसाइट उस उद्देश्य की एक संभावित पहल हो सकती है, लेकिन उसका प्रभाव मापना होगा।

## 3. Strategic Planning का व्यावहारिक चक्र

एक सरल रणनीतिक योजना में ये चरण शामिल हो सकते हैं:

- **Assessment:** वर्तमान स्थिति, ग्राहक/हितधारक, प्रतिस्पर्धी संदर्भ, क्षमताएँ, वित्त और जोखिम समझें।
- **Choices:** प्राथमिक ग्राहक, मूल्य प्रस्ताव, मुख्य क्षमताएँ और सीमाएँ तय करें।
- **Objectives:** स्पष्ट, मापने योग्य और समय-सीमित परिणाम लिखें।
- **Strategy Map:** उद्देश्यों के बीच संभावित कारण-परिणाम संबंध दिखाएँ।
- **Measures and Targets:** प्रगति मापने के संकेतक और लक्ष्य निर्धारित करें।
- **Initiatives and Resources:** काम, owner, लागत, समय और निर्भरता तय करें।
- **Execution Review:** वास्तविक परिणामों की तुलना लक्ष्य से करें।
- **Adaptation:** प्रमाण के आधार पर रणनीति, संसाधन या लक्ष्य संशोधित करें।

योजना को स्थिर दस्तावेज़ न बनाएँ। बाजार, नियम, तकनीक, ग्राहक व्यवहार और संसाधन बदलते हैं। परिवर्तन होने पर यह दर्ज करें कि कौन-सी धारणा बदली, कौन-सा निर्णय बदला और उसका कारण क्या था।

## 4. Enterprise Architecture क्या है?

**Enterprise Architecture** संगठन के महत्वपूर्ण घटकों, उनके संबंधों और परिवर्तन के सिद्धांतों का व्यवस्थित चित्र है। यह केवल IT architecture नहीं है। इसका प्रश्न है: संगठन का business model, processes, data, applications और technology मिलकर कैसे काम करते हैं?

TOGAF जैसे architecture frameworks में सामान्यतः चार प्रमुख domains समझाए जाते हैं:

1. **Business Architecture:** रणनीति, संगठन, क्षमताएँ, सेवाएँ और मुख्य प्रक्रियाएँ।
2. **Data Architecture:** डेटा के प्रकार, संरचना, स्वामित्व, प्रवाह और प्रबंधन।
3. **Application Architecture:** software applications, उनके कार्य और आपसी interfaces।
4. **Technology Architecture:** infrastructure, networks, platforms, runtime और तकनीकी आधार।

Security, privacy, integration, governance और operations जैसे विषय इन domains में cross-cutting concerns हो सकते हैं। इन्हें केवल एक diagram के कोने में लिखना पर्याप्त नहीं; design और operations में लागू करना पड़ता है।

## 5. Business Architecture: उद्देश्य से क्षमता तक

Business Architecture संगठन की रणनीति को कार्य करने योग्य क्षमताओं और प्रक्रियाओं से जोड़ती है।

**Capability** वह क्षमता है जिससे संगठन कोई परिणाम दे सकता है। उदाहरण:

- ग्राहक की आवश्यकता समझना।
- उत्पाद की गुणवत्ता जाँचना।
- आदेश और भुगतान मिलान करना।
- सेवा उपलब्ध कराना और सहायता देना।
- कानूनी/अनुबंधीय दायित्व निभाना।

Capability map यह दिखा सकता है कि कौन-सी क्षमताएँ मौजूद हैं, कौन-सी आवश्यक हैं, कहाँ कमजोरी है और कौन-सी क्षमता किसी रणनीतिक उद्देश्य को सक्षम करती है।

Capability को किसी एक व्यक्ति या software के बराबर न समझें। इसके पीछे लोग, प्रक्रिया, सूचना, तकनीक, नियम और प्रबंधन सभी हो सकते हैं।

## 6. Value Stream और Process Architecture

**Value Stream** ग्राहक या हितधारक के लिए मूल्य बनने के चरणों का क्रम है। उदाहरण के रूप में किसी डिजिटल उत्पाद का प्रवाह:

आवश्यकता पहचान → उत्पाद चयन → खरीद/अनुमोदन → भुगतान पुष्टि → सुरक्षित वितरण → उपयोग/स्वीकृति → सहायता।

हर चरण के लिए यह स्पष्ट करें:

- Trigger क्या है?
- Input और output क्या हैं?
- जिम्मेदार भूमिका कौन है?
- निर्णय या approval कहाँ चाहिए?
- प्रतीक्षा और handoff कहाँ होते हैं?
- असफलता पर recovery क्या है?
- ग्राहक को कौन-सी स्थिति दिखाई जाती है?

Process map केवल तीरों वाला चित्र नहीं। उसमें exception path, ownership, data, control points और वास्तविक समय/प्रदर्शन के प्रमाण भी होने चाहिए।

## 7. Data Architecture और Information Governance

Data Architecture बताती है कि कौन-सा डेटा कहाँ बनता है, किसका स्रोत authoritative है, कौन उसका owner है और वह systems के बीच कैसे चलता है।

महत्वपूर्ण अवधारणाएँ:

- **Data domain:** ग्राहक, उत्पाद, भुगतान, inventory, कर्मचारी आदि।
- **System of Record:** किसी डेटा प्रकार का अधिकृत मुख्य रिकॉर्ड।
- **Data Owner:** डेटा की परिभाषा, उपयोग और गुणवत्ता के लिए जवाबदेह भूमिका।
- **Data Steward:** दैनिक गुणवत्ता और नियमों के पालन में सहायता।
- **Lineage:** डेटा कहाँ से आया और किन transformations से गुजरा।
- **Master Data:** साझा मुख्य पहचान/विवरण, जैसे product ID या customer ID।
- **Metadata:** डेटा के बारे में जानकारी—अर्थ, स्रोत, format, owner और नियम।

एक ही ग्राहक या उत्पाद की अलग-अलग systems में विरोधी पहचान हो तो reconciliation और authoritative source की नीति चाहिए। डेटा की प्रतिलिपि बनाना integration का विकल्प नहीं है।

## 8. Application Architecture और Integration

Application portfolio में प्रत्येक system का उद्देश्य, owner, users, data, interfaces, lifecycle और लागत दर्ज होनी चाहिए।

Integration patterns में शामिल हो सकते हैं:

- API के माध्यम से request/response।
- Event-driven संदेश और asynchronous processing।
- Scheduled batch exchange।
- File-based import/export।
- Shared database या controlled data access।

हर integration के लिए authentication, authorization, schema/version, retries, idempotency, error handling, monitoring और data protection की जाँच जरूरी है। “API connected” होने का अर्थ यह नहीं कि data सही, complete या समय पर है।

पुराने applications को बनाए रखने, बदलने, जोड़ने या बंद करने का निर्णय केवल उम्र देखकर न लें। Business criticality, security, supportability, migration risk और कुल लागत देखें।

## 9. Technology Architecture और Technology Standards

Technology Architecture में compute, storage, network, identity, operating systems, databases, runtime, deployment platform और observability शामिल हो सकते हैं।

Technology standards का उद्देश्य एकरूपता थोपना नहीं, बल्कि सुरक्षित और समर्थित विकल्पों का दायरा स्पष्ट करना है। किसी technology decision record में दर्ज करें:

- समस्या और आवश्यकताएँ।
- विकल्प और मूल्यांकन मानदंड।
- चयन और उसका कारण।
- लागत तथा संचालन प्रभाव।
- सुरक्षा/गोपनीयता जोखिम।
- vendor lock-in और exit path।
- migration तथा rollback योजना।
- निर्णय का owner और पुनरीक्षण तिथि।

Technology roadmap को business outcomes से जोड़ें। केवल नया platform खरीदना या नया framework लगाना अपने आप संगठनात्मक मूल्य नहीं बनाता।

## 10. Baseline, Target Architecture और Gap Analysis

Architecture परिवर्तन की शुरुआत वर्तमान स्थिति को समझने से होती है।

- **Baseline Architecture:** आज क्या मौजूद है?
- **Target Architecture:** उद्देश्य के अनुरूप भविष्य की वांछित स्थिति क्या है?
- **Gap Analysis:** दोनों के बीच कौन-सी क्षमता, प्रक्रिया, डेटा या तकनीक अनुपस्थित/कमजोर है?
- **Transition Architecture:** अंतिम लक्ष्य तक पहुँचने के बीच कौन-सी सुरक्षित अवस्थाएँ होंगी?

हर gap को initiative में बदलने से पहले उसका business value, urgency, cost, risk, dependency और owner समझें। एक साथ सभी systems बदलना अक्सर अधिक जोखिमपूर्ण होता है।

## 11. Architecture Principles और Governance

Architecture principles निर्णयों के लिए स्थिर मार्गदर्शन देते हैं। उदाहरण:

- ग्राहक डेटा का उपयोग केवल स्वीकृत उद्देश्य के लिए।
- हर critical data domain का स्पष्ट owner।
- privileged access न्यूनतम और समीक्षा योग्य।
- महत्वपूर्ण integration में versioning और error handling।
- production change के लिए परीक्षण, approval और rollback।
- vendor चयन में exit और data portability पर विचार।

Architecture review board या designated reviewers design exceptions, standards और बड़े परिवर्तन की समीक्षा कर सकते हैं। Review का उद्देश्य काम रोकना नहीं, बल्कि महत्वपूर्ण जोखिम समय पर सामने लाना है। छोटे बदलावों के लिए हल्की प्रक्रिया और उच्च-जोखिम बदलावों के लिए अधिक गहन समीक्षा उचित हो सकती है।

## 12. Organizational Design: काम और अधिकार कैसे बाँटें

Organizational Design में संगठन की संरचना, भूमिकाएँ, निर्णय-अधिकार, कौशल और सहयोग के तरीके शामिल हैं।

संरचना के सामान्य रूप:

- **Functional:** विशेषज्ञता के आधार पर विभाग—जैसे Finance, Operations, Technology।
- **Product/Business Unit:** उत्पाद या सेवा के आधार पर जिम्मेदारी।
- **Geographic:** क्षेत्र/देश के आधार पर संरचना।
- **Matrix:** कर्मचारी या संसाधन एक से अधिक reporting/coordination संबंधों में काम करते हैं।
- **Process/Value-stream oriented:** ग्राहक परिणाम देने वाले end-to-end प्रवाह के आधार पर जिम्मेदारी।

कोई एक संरचना हर संगठन के लिए सर्वोत्तम नहीं। आकार, विविधता, नियामकीय संदर्भ, निर्णय की गति और सहयोग की आवश्यकता के अनुसार चुनाव करें।

## 13. Role Clarity, Decision Rights और Accountability

Job title अकेला जिम्मेदारी स्पष्ट नहीं करता। हर महत्वपूर्ण प्रक्रिया के लिए लिखें:

- **Accountable:** अंतिम परिणाम के लिए कौन जवाबदेह है?
- **Responsible:** कार्य कौन करता है?
- **Consulted:** निर्णय से पहले किससे सलाह लेनी है?
- **Informed:** निर्णय/परिणाम की सूचना किसे देनी है?

RACI एक लोकप्रिय responsibility-mapping तरीका है। हर गतिविधि में कई Responsible हो सकते हैं, लेकिन सामान्यतः एक स्पष्ट Accountable owner रखना उपयोगी है। वास्तविक अधिकार, उपलब्ध क्षमता और escalation path भी दर्ज करें।

Decision-rights matrix में सीमा, approval authority, evidence requirement और exception route स्पष्ट करें। यदि जिम्मेदारी दी गई है पर अधिकार/संसाधन नहीं, तो accountability अन्यायपूर्ण और अव्यावहारिक बन सकती है।

## 14. Operating Model: रणनीति को रोजमर्रा के काम में बदलना

Operating Model बताता है कि संगठन मूल्य कैसे बनाता और वितरित करता है। इसमें शामिल हैं:

- ग्राहक/हितधारक और value proposition।
- products/services और delivery channels।
- मुख्य processes और service ownership।
- people, skills और organizational structure।
- technology, data और suppliers।
- governance, controls और performance reviews।
- लागत, funding और आर्थिक मॉडल।

Operating Model को केवल संगठन चार्ट न समझें। एक ही संगठन में ग्राहक अनुभव, backstage process, data और technology का मेल वास्तविक delivery तय करता है।

## 15. Balanced Scorecard: चार दृष्टिकोण

Balanced Scorecard (BSC) रणनीति को कई दृष्टिकोणों से मापने का तरीका है। सामान्यतः चार perspectives उपयोग किए जाते हैं:

1. **Financial / Stewardship:** आय, लागत, cash, संसाधनों का उपयोग और वित्तीय स्थिरता।
2. **Customer / Stakeholder:** ग्राहक अनुभव, भरोसा, गुणवत्ता, उपयोग और हितधारक परिणाम।
3. **Internal Process:** गुणवत्ता, cycle time, error rate, delivery reliability और प्रक्रिया-प्रदर्शन।
4. **Organizational Capacity / Learning:** कौशल, संस्कृति, तकनीक, ज्ञान, नेतृत्व और सुधार क्षमता।

हर संगठन इन perspectives को अपने संदर्भ के अनुसार नाम दे या अनुकूलित कर सकता है। सार्वजनिक या गैर-लाभकारी संस्था में वित्तीय परिणाम साधन हो सकते हैं, अंतिम उद्देश्य नहीं।

Balanced Scorecard का महत्व यह है कि वित्तीय माप के साथ गैर-वित्तीय drivers भी दिखते हैं। पर मापों की संख्या बढ़ाना अपने आप बेहतर प्रबंधन नहीं बनाता।

## 16. Strategy Map: कारण और परिणाम की परिकल्पना

Strategy Map रणनीतिक उद्देश्यों के बीच संभावित cause-and-effect संबंधों को चित्रित करता है। उदाहरण:

कौशल और उपकरण बेहतर → प्रक्रिया अधिक विश्वसनीय → ग्राहक को बेहतर अनुभव → टिकाऊ वित्तीय परिणाम।

यह संबंध एक परिकल्पना है, स्वतः सिद्ध वैज्ञानिक कारण नहीं। वास्तविक डेटा से जाँचना चाहिए कि कौशल निवेश ने प्रक्रिया सुधारी या नहीं, प्रक्रिया सुधार ने ग्राहक अनुभव बदला या नहीं और उसका वित्तीय असर क्या हुआ।

हर objective के साथ owner, measure, target, initiative और review period जोड़ें। यदि कोई पहल उद्देश्य से जुड़ नहीं रही, तो उसकी प्राथमिकता फिर से जाँचें।

## 17. KPI, KRI, OKR और Leading/Lagging Indicators

**KPI (Key Performance Indicator):** किसी महत्वपूर्ण परिणाम या प्रक्रिया के प्रदर्शन का माप।

**KRI (Key Risk Indicator):** जोखिम बढ़ने, सीमा पार होने या नियंत्रण कमजोर होने का संकेत।

**OKR (Objectives and Key Results):** एक स्पष्ट Objective और कुछ मापने योग्य Key Results के माध्यम से प्राथमिकता तथा परिणाम पर ध्यान केंद्रित करने की पद्धति।

**Leading indicator:** भविष्य के परिणाम की दिशा बताने वाला अग्रिम संकेत—जैसे प्रशिक्षण/quality checks का समय पर होना।

**Lagging indicator:** हो चुके परिणाम का माप—जैसे पिछले महीने की defect rate या settled revenue।

किसी metric की परिभाषा में formula, unit, population, time window, source, owner, target, threshold और exclusions लिखें। denominator बदले बिना प्रतिशत की तुलना करें। डेटा अनुपलब्ध हो तो अनुमान को वास्तविक माप की तरह न दिखाएँ।

## 18. Performance Review और Corrective Action

Performance review में केवल लक्ष्य बनाम वास्तविक संख्या न देखें। पूछें:

1. लक्ष्य और उसकी परिभाषा क्या थी?
2. डेटा स्रोत कितना विश्वसनीय और पूरा है?
3. अंतर कितना है और किस अवधि में हुआ?
4. कौन-सी धारणा गलत निकली?
5. मूल कारण क्या है—कौशल, प्रक्रिया, तकनीक, मांग या निर्भरता?
6. कौन-सा corrective action उचित है?
7. किस owner और due date के साथ?
8. सुधार प्रभावी हुआ या नहीं, इसे कैसे मापेंगे?

Red/Amber/Green dashboard उपयोगी हो सकता है, लेकिन रंग के साथ वास्तविक संख्या, सीमा और प्रमाण भी दिखाएँ। लक्ष्य हासिल न होने पर metric बदलकर सफलता घोषित न करें।

## 19. Portfolio, Product और Project Prioritization

संगठन के पास सामान्यतः अपेक्षा से अधिक प्रस्ताव, परियोजनाएँ और तकनीकी बदलाव होते हैं। Portfolio management में सभी पहलों की तुलना समान मानदंड से करें:

- रणनीतिक योगदान।
- ग्राहक/हितधारक मूल्य।
- अपेक्षित लाभ और प्रमाण की गुणवत्ता।
- लागत, क्षमता और cash requirement।
- जोखिम और कानूनी दायित्व।
- तकनीकी/व्यवसायिक निर्भरता।
- समय-सीमा और अवसर लागत।
- रोकने या वापस लौटने की क्षमता।

**Project** अस्थायी प्रयास है; **product** निरंतर विकसित और संचालित होने वाली पेशकश हो सकती है; **portfolio** कई products/projects का समुच्चय है। Project पूरा होना business benefit मिलने का प्रमाण नहीं। लाभ प्राप्ति की समीक्षा अलग से होनी चाहिए।

## 20. Architecture Roadmap और Change Sequencing

Roadmap में वर्तमान से लक्ष्य तक के प्रमुख परिवर्तन क्रमबद्ध होते हैं। हर चरण में:

- अपेक्षित capability और outcome।
- deliverables तथा acceptance criteria।
- owner और resources।
- dependencies और assumptions।
- security/privacy review।
- migration, testing और rollback।
- operational handover।
- benefits measurement।

Roadmap को तारीखों का सुंदर चित्र न बनाएँ। यदि dependency, owner या capacity स्पष्ट नहीं तो तारीख केवल अनुमान है। बड़े बदलावों को छोटे, सत्यापित चरणों में बाँटना जोखिम कम कर सकता है।

## 21. Architecture और Performance में Common Failure Modes

- Strategy को slogans तक सीमित करना।
- हर समस्या का उत्तर नया software मान लेना।
- Baseline जाने बिना target architecture बनाना।
- पुराने systems और manual workarounds को छिपाना।
- Capability को application की सूची समझ लेना।
- Ownership अस्पष्ट रखना।
- बहुत सारे KPIs बनाकर वास्तविक प्राथमिकता खो देना।
- केवल output गिनना, outcome नहीं।
- Dashboard के रंग को प्रमाण मान लेना।
- Architecture review को केवल paperwork बनाना।
- लागत और operational support को project budget से बाहर रखना।
- लक्ष्य बदलकर असफलता को छिपाना।

## 22. व्यावहारिक Registers और Templates

| रजिस्टर/दस्तावेज़ | न्यूनतम उपयोग |
|---|---|
| Strategy Register | mission, themes, objectives, owner, target |
| Capability Map | वर्तमान/आवश्यक क्षमताएँ और gaps |
| Process Inventory | प्रक्रिया, owner, input/output, control |
| Data Catalog | data domain, source, owner, classification |
| Application Inventory | system, purpose, owner, lifecycle, cost |
| Technology Standards | स्वीकृत विकल्प और exceptions |
| Architecture Decision Record | विकल्प, निर्णय, कारण, जोखिम |
| Organization/RACI Map | भूमिका, अधिकार, accountability |
| Balanced Scorecard | objectives, measures, targets, initiatives |
| KPI Dictionary | formula, source, frequency, owner |
| Initiative Portfolio | value, cost, dependency, risk, status |
| Benefits Register | अपेक्षित और सत्यापित लाभ |

इन records में तारीख, version, owner और evidence location रखें। सार्वजनिक उदाहरणों में वास्तविक credentials, निजी ग्राहक डेटा या संवेदनशील architecture details न डालें।

## 23. SRI संदर्भ में प्रमाण की सीमा

यह लेख Enterprise Architecture, रणनीतिक योजना, संगठनात्मक संरचना और performance management के सिद्धांत समझाता है। इससे यह प्रमाणित नहीं होता कि SRI के पास स्वीकृत enterprise architecture baseline/target, पूर्ण capability map, validated data lineage, application portfolio, formal operating model, approved organization chart, Balanced Scorecard, audited KPI system या लाभ-प्राप्ति प्रमाण मौजूद हैं।

SRI की किसी वास्तविक क्षमता या परिणाम का दावा करने के लिए संबंधित artifact, owner, version, परीक्षण, समय-सीमा और स्वतंत्र/विश्वसनीय evidence आवश्यक होगा। जहाँ प्रमाण उपलब्ध नहीं, स्थिति **NOT VERIFIED**, **ACCESS BLOCKED** या **NOT YET MEASURABLE** होनी चाहिए। लक्ष्य, योजना या catalog count को परिणाम या settled income न मानें।

यह नया शैक्षिक लेख है; किसी पुराने भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं।

## संदर्भ

1. The Open Group, [Understanding the TOGAF Standard](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) — Enterprise Architecture framework और tailoring।
2. Balanced Scorecard Institute, [Balanced Scorecard Basics](https://balancedscorecard.org/bsc-basics-/) — रणनीति, objectives, measures, targets और initiatives।
3. Balanced Scorecard Institute, [Four Perspectives of the Balanced Scorecard](https://balancedscorecard.org/bsc-basics/articles-videos/the-four-perspectives-of-the-balanced-scorecard/) — Financial, Customer/Stakeholder, Internal Process और Organizational Capacity।
4. Balanced Scorecard Institute, [About Strategy Mapping](https://balancedscorecard.org/bsc-basics/what-is-a-strategy-map/) — उद्देश्यों के संभावित कारण-परिणाम संबंध।
5. The Open Group, [TOGAF Standard](https://www.opengroup.org/togaf) — आधिकारिक मानक-सूचना और framework resources।
