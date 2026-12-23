# भाग 204 — AI Agent के लिए B2B ग्राहक-अर्जन, बाजार-अनुसंधान, खरीदार की पात्रता और नैतिक बिक्री-प्रक्रिया

![B2B खरीदार-अर्जन और पात्रता का प्रमाण-आधारित प्रवाह](../assets/diagrams/part-204-ai-agent-b2b-acquisition-qualification-funnel.svg)

## 1. इस भाग का उद्देश्य

B2B (Business-to-Business) बिक्री में एक संगठन दूसरे संगठन को उत्पाद, सॉफ्टवेयर, डिजिटल टूल या सेवा देता है। AI Agent का व्यावसायिक उपयोग तभी बनता है जब कोई वास्तविक संगठन समस्या पहचानता है, मौजूदा विकल्पों की तुलना करता है, खरीद प्रक्रिया पूरी करता है और समाधान को स्वीकार करता है।

इसलिए B2B ग्राहक-अर्जन का उद्देश्य अधिक से अधिक ईमेल, फोन नंबर या leads इकट्ठा करना नहीं है। उद्देश्य ऐसे संगठनों को पहचानना है जो पहले से समान श्रेणी के समाधान खरीदते या उपयोग करते हैं और जिनकी प्रमाणित आवश्यकता किसी वास्तविक, तैयार उत्पाद से मेल खाती है।

इस लेख में “lead” का अर्थ केवल संभावित संगठन/खरीदार है। Lead को ग्राहक, ऑर्डर, बिक्री या आय नहीं माना जाएगा।

## 2. B2B और B2C में अंतर

| पहलू | B2B | B2C |
|---|---|---|
| खरीदार | संगठन या संस्था | व्यक्ति/परिवार |
| निर्णय | कई भूमिकाएँ शामिल हो सकती हैं | अक्सर एक व्यक्ति/परिवार |
| खरीद प्रक्रिया | बजट, procurement, security, legal review | अपेक्षाकृत सरल हो सकती है |
| मूल्यांकन | workflow, integration, risk, ROI, support | उपयोगिता, कीमत, अनुभव |
| अनुबंध | purchase order, MSA, SLA, licence | checkout/consumer terms |
| बिक्री चक्र | प्रायः अधिक चरण | अक्सर कम चरण |

B2B में उपयोगकर्ता और भुगतान-अनुमोदक अलग हो सकते हैं। उदाहरण के लिए कर्मचारी किसी AI tool का उपयोग करना चाहता है, विभाग प्रमुख आवश्यकता की पुष्टि करता है, IT/security टीम जोखिम जाँचती है और procurement/finance खरीद को मंजूरी देता है।

## 3. खरीद समिति और Stakeholder Map

एक संगठन में संभावित भूमिकाएँ:

- **End User:** प्रतिदिन उत्पाद का उपयोग करने वाला व्यक्ति।
- **Champion:** संगठन के भीतर समाधान का समर्थक।
- **Technical Evaluator:** integration, architecture, performance और security जाँचता है।
- **Economic Buyer:** बजट या व्यावसायिक निर्णय का स्वामी।
- **Procurement:** vendor onboarding, purchase order और खरीद शर्तें संभालता है।
- **Legal / Privacy / Compliance:** अनुबंध, डेटा उपयोग, अधिकार और नियामकीय जोखिम जाँचता है।
- **Final Approver:** अंतिम स्वीकृति देने वाला अधिकृत व्यक्ति।

एक ही व्यक्ति कई भूमिकाएँ निभा सकता है; छोटी संस्था में निर्णयकर्ता सीधे मालिक हो सकता है। भूमिका का अनुमान पदनाम देखकर पक्का न करें—उसे बातचीत या सार्वजनिक procurement दस्तावेज़ से सत्यापित करें।

## 4. Ideal Customer Profile (ICP)

ICP का अर्थ है आदर्श ग्राहक संगठन का प्रमाण-आधारित विवरण। यह किसी व्यक्ति की निजी पहचान नहीं, बल्कि संगठन और उसके उपयोग-मामले का fit है।

एक उपयोगी ICP में ये बातें हों:

1. उद्योग/कार्य-क्षेत्र और संबंधित विभाग;
2. वह workflow जिसमें उत्पाद उपयोग हो सकता है;
3. संगठन पहले से किस प्रकार का comparable tool/service खरीदता है;
4. समस्या की आवृत्ति और प्रभाव;
5. आवश्यक integrations और तकनीकी वातावरण;
6. सुरक्षा, गोपनीयता और procurement की शर्तें;
7. खरीद बजट या स्वीकृत खरीद प्रक्रिया का प्रमाण;
8. अपेक्षित delivery/support क्षमता;
9. ऐसा mismatch जो ग्राहक को अनुपयुक्त बनाता हो।

**उदाहरण:** यदि SRI का कोई वास्तविक, परीक्षणित document-processing tool उपलब्ध हो, तो संभावित ICP ऐसे संगठन हो सकते हैं जो पहले से document workflow software खरीदते हैं और जिनके पास ऐसा कार्य है जिसे वह tool प्रमाणित रूप से संभालता है। यह केवल उदाहरण है; किसी वास्तविक SRI tool की क्षमता या बाजार-माँग का दावा नहीं।

ICP को अनुमान से स्थायी न बनाएं। ग्राहक साक्षात्कार, सार्वजनिक खरीद रिकॉर्ड, product documentation, उपयोगकर्ता प्रतिक्रिया और वास्तविक conversion evidence के आधार पर संशोधित करें। [Close — Ideal Customer Profile Kit](https://close.com/resources-and-guides/ideal-customer-profile-templates)

## 5. TAM, SAM और SOM

- **TAM (Total Addressable Market):** यदि पूरा संबंधित बाजार उपलब्ध हो, तो कुल संभावित बाजार।
- **SAM (Serviceable Available Market):** वह हिस्सा जिसे उत्पाद की भाषा, भूगोल, तकनीक, नियम और delivery क्षमता के भीतर सेवा दी जा सकती है।
- **SOM (Serviceable Obtainable Market):** वास्तविक संसाधन, बिक्री क्षमता, प्रतिस्पर्धा और खरीद चक्र को देखते हुए सीमित अवधि में प्राप्त किया जा सकने वाला हिस्सा।

इन तीनों को मनमाने बड़े आँकड़ों से न भरें। गणना में स्रोत, तारीख, इकाई, मान्यताएँ और uncertainty लिखें। “सभी कंपनियाँ” ग्राहक बाजार नहीं है। एक छोटे, परिभाषित segment से शुरुआत करना अधिक जाँचने योग्य है।

## 6. बाजार-अनुसंधान: वास्तविक खरीद का प्रमाण कहाँ मिलेगा?

अच्छे market research में कम-से-कम चार प्रकार के प्रमाण अलग रखें:

### 6.1 सार्वजनिक बाजार प्रमाण
- संगठनों की official product/vendor pages;
- प्रकाशित procurement notices, tenders और RFPs;
- सार्वजनिक annual reports और technology strategy;
- product comparison pages और published pricing;
- सरकारी/उद्योग रिपोर्टें;
- सार्वजनिक case studies, जहाँ दावे और उनकी सीमाएँ स्पष्ट हों।

### 6.2 खरीदार की प्रत्यक्ष आवाज
- स्वीकृति मिलने पर discovery interview;
- वर्तमान workflow और मौजूदा समाधान पर चर्चा;
- ग्राहक द्वारा बताई गई बाधाएँ;
- उपयोगकर्ता feedback और pilot evaluation;
- अस्वीकृति के कारण।

### 6.3 प्रतिस्पर्धी विकल्प
समान scope की तुलना करें: feature, usage limit, security, hosting, onboarding, integration, support, licence, contract term और कुल लागत। अलग-अलग scope वाले products की headline price की तुलना भ्रामक हो सकती है।

### 6.4 खरीद की तत्परता
किसी सार्वजनिक RFP या खरीद सूचना से उस समय की आवश्यकता का संकेत मिल सकता है, लेकिन वह SRI को आमंत्रण, पात्रता, बजट उपलब्धता या खरीद की गारंटी नहीं देता। हर स्रोत के साथ “क्या सिद्ध होता है” और “क्या सिद्ध नहीं होता” लिखें।

## 7. Buyer Problem Validation

किसी संभावित ग्राहक को उत्पाद दिखाने से पहले समस्या समझें:

- वर्तमान workflow क्या है?
- यह काम कौन करता है और कितनी बार?
- अभी कौन-सा software, vendor या manual process उपयोग होता है?
- मौजूदा समाधान में वास्तविक कठिनाई क्या है?
- उस कठिनाई का समय, लागत, त्रुटि या जोखिम पर क्या प्रभाव है?
- क्या संगठन ने इसे खरीद/बदलाव की प्राथमिकता माना है?
- बदलाव न करने का परिणाम क्या है?
- समाधान के सफल होने का मापदंड क्या होगा?

“क्या आपको AI चाहिए?” कमजोर प्रश्न है। “इस प्रक्रिया में अभी कौन-सा चरण सबसे अधिक समय या पुनःकार्य लेता है?” अधिक उपयोगी प्रश्न है।

किसी अनुमानित लाभ को quantified ROI न कहें। Baseline, measurement method और ग्राहक की पुष्टि के बिना लाभ “अभी मापा नहीं गया” रहेगा।

## 8. Buyer Qualification: कौन-सा lead वास्तव में योग्य है?

योग्यता-जाँच का एक व्यावहारिक ढाँचा:

| कसौटी | प्रमाण का प्रश्न | स्थिति |
|---|---|---|
| Need | क्या स्पष्ट, वर्तमान समस्या है? | Verified / Unknown |
| Product fit | क्या मौजूदा उत्पाद उस काम को वास्तव में करता है? | Pass / Gap |
| Authority | क्या संपर्क निर्णय-प्रक्रिया समझता/प्रभावित करता है? | Verified / Unknown |
| Budget | क्या बजट या स्वीकृत खरीद मार्ग है? | Verified / Unknown |
| Timing | खरीद/मूल्यांकन की वास्तविक समय-सीमा क्या है? | Dated / Unknown |
| Technical fit | Integration और environment संभव हैं? | Pass / Review |
| Security | डेटा और सुरक्षा शर्तें पूरी हो सकती हैं? | Pass / Blocked |
| Procurement | vendor onboarding और contract path ज्ञात है? | Known / Unknown |
| Delivery | SRI समय, क्षमता और support दे सकता है? | Verified / Not ready |

यदि Need, Product fit या delivery readiness में गंभीर mismatch हो तो lead को आगे धकेलने के बजाय रोकें। बजट अज्ञात है तो उसे शून्य न लिखें; UNKNOWN लिखें।

Close की qualification guidance भी संगठन-फिट, उपयोग-मामले, निर्णय-प्रक्रिया और आवश्यकता पर प्रश्न पूछने को प्रोत्साहित करती है। [Close — B2B Qualifying Questions](https://resource-downloads.close.com/resources/b2b-qualifying-questions.pdf)

## 9. बिक्री प्रक्रिया के स्पष्ट चरण

हर संगठन को एक नियंत्रित stage से दूसरे stage में प्रमाण के आधार पर ले जाएँ:

1. **Target account:** संगठन का नाम और सार्वजनिक स्रोत मिला।
2. **Evidence captured:** comparable purchase/use या स्पष्ट workflow का स्रोत दर्ज।
3. **Fit reviewed:** ICP और product fit की समीक्षा।
4. **Qualified:** Need, authority, timing और अन्य आवश्यक शर्तों की पुष्टि।
5. **Discovery:** ग्राहक की अनुमति/स्वीकृति से समस्या और आवश्यकताएँ समझीं।
6. **Scope defined:** deliverables, exclusions, integration और acceptance criteria स्पष्ट।
7. **Proposal issued:** अधिकृत प्रस्ताव और version दर्ज।
8. **Approval / PO:** ग्राहक की औपचारिक स्वीकृति या purchase order।
9. **Invoice / Payment:** invoice और भुगतान की स्थिति।
10. **Settlement reconciled:** बैंक/platform record से प्राप्ति का मिलान।
11. **Delivery:** स्वीकृत version और manifest के अनुसार deliver किया।
12. **Acceptance:** ग्राहक ने निर्धारित मानदंड के अनुसार स्वीकार किया।
13. **Support / Renewal:** सहायता, feedback और renewal की वास्तविक स्थिति।

किसी चरण को केवल CRM में status बदलकर पूरा न मानें। प्रत्येक transition के पीछे dated evidence होना चाहिए।

## 10. नैतिक और वैध ग्राहक संपर्क

संपर्क का माध्यम, प्राप्तकर्ता, उद्देश्य और अनुमति महत्वपूर्ण हैं। सार्वजनिक रूप से उपलब्ध ईमेल पता या फोन नंबर अपने आप हर प्रकार के प्रचार संदेश की अनुमति नहीं बन जाता।

भारत में TRAI की TCCCPR व्यवस्था commercial calls/SMS, registered sender, headers, content templates और consent/preferences से संबंधित आवश्यकताएँ बताती है। TRAI के sender guidance के अनुसार commercial communication भेजने से पहले लागू sender registration और अन्य regulatory requirements पूरी करनी होती हैं। इसलिए सामान्य व्यक्तिगत मोबाइल नंबर से प्रचार SMS/कॉल भेजने को सुरक्षित विकल्प न मानें। [TRAI — Advice to Senders](https://www.trai.gov.in/advice-to-senders) · [TRAI — TCCCPR 2018](https://www.trai.gov.in/tcccpr)

व्यक्तिगत डेटा के उपयोग में उद्देश्य, न्यूनतम आवश्यक डेटा, स्पष्ट सूचना, वैध आधार, सुरक्षा और लागू नियमों का परीक्षण करें। DPDP Act, 2023 में consent के लिए free, specific, informed, unconditional और unambiguous जैसे मानदंड दिए गए हैं; अधिनियम/नियमों का लागू होना और commencement provisions अलग से जाँचना आवश्यक है। यह लेख कानूनी राय नहीं है। [MeitY — Digital Personal Data Protection Act, 2023](https://www.meity.gov.in/static/uploads/2024/02/Digital-Personal-Data-Protection-Act-2023.pdf)

व्यावहारिक नैतिक नियम:
- पहचान और संगठन का परिचय सही दें;
- संदेश प्रासंगिक, सीमित और सत्य हो;
- झूठे ग्राहक, नकली testimonial, fabricated ROI या भ्रामक urgency न दिखाएँ;
- opt-out/संपर्क रोकने के अनुरोध का सम्मान करें;
- निजी या संवेदनशील डेटा scrape/खरीद/प्रसारित न करें;
- असंबंधित bulk messaging, repeated calls या spam न करें;
- ग्राहक की जानकारी केवल घोषित और अधिकृत उद्देश्य से रखें;
- AI-generated संदेश की तथ्य-जाँच करें;
- लागू कानून, channel policy और संगठन की अनुमति की पुष्टि के बिना अभियान न चलाएँ।

## 11. Discovery Call की संरचना

यदि खरीदार स्वयं बातचीत के लिए सहमत है, तो discovery को व्यवस्थित रखें:

1. उद्देश्य और समय की पुष्टि;
2. संगठन और संबंधित workflow की समझ;
3. वर्तमान समाधान और उसकी सीमाएँ;
4. समस्या की आवृत्ति/प्रभाव;
5. आवश्यक functional और technical requirements;
6. data/security/privacy constraints;
7. stakeholders और approval path;
8. budget और timing—यदि साझा करना उचित हो;
9. success/acceptance criteria;
10. अगला कदम, जिम्मेदार व्यक्ति और तारीख।

Meeting notes में तथ्य, ग्राहक के कथन, आपकी व्याख्या और अभी अज्ञात बातें अलग-अलग लिखें। रिकॉर्डिंग तभी करें जब आवश्यक अनुमति और लागू नियमों का पालन हो।

## 12. प्रस्ताव (Proposal) में क्या होना चाहिए?

एक स्पष्ट प्रस्ताव में शामिल हों:
- ग्राहक और विक्रेता की सही पहचान;
- product/service ID और version;
- समस्या और प्रस्तावित उपयोग-मामला;
- deliverables और file/service format;
- scope तथा exclusions;
- dependencies, customer responsibilities और access requirements;
- implementation और delivery timeline;
- test plan और acceptance criteria;
- data processing, security और privacy विवरण;
- licence/ownership/usage rights;
- support window और SLA—केवल वही जो वास्तव में दिया जा सकता है;
- itemized price, tax treatment और payment terms;
- refund/cancellation और change-control नियम;
- proposal version, issue date और expiry;
- अधिकृत approval record।

किसी certification, insurance, compliance status या uptime guarantee का दावा तभी करें जब वह वास्तविक और सत्यापित हो।

## 13. B2B Funnel Metrics

मापने योग्य संकेतक:

- Target accounts की संख्या;
- evidence-backed accounts;
- qualified accounts;
- discovery acceptance और completion;
- proposal count और proposal value;
- approval rate;
- order count;
- invoice collection rate;
- settlement delay;
- delivery completion;
- acceptance rate;
- refund/dispute rate;
- repeat purchase/renewal;
- acquisition cost और delivery contribution।

सरल conversion सूत्र:

Stage Conversion = अगले चरण तक पहुँचे रिकॉर्ड ÷ पिछले चरण के कुल योग्य रिकॉर्ड × 100

हर metric में अवधि और denominator स्पष्ट रखें। 100 संपर्क और 0 qualified buyer को सफलता नहीं कहा जा सकता। Proposal value, approved order value और settled cash अलग-अलग हैं।

## 14. CRM में न्यूनतम डेटा संरचना

| फ़ील्ड | उद्देश्य |
|---|---|
| Account ID | संगठन की स्थिर पहचान |
| Organization | सत्यापित नाम |
| Source URL / source date | सार्वजनिक प्रमाण |
| Comparable purchase evidence | मौजूदा खरीद/उपयोग का संकेत |
| Product ID / version | किस वास्तविक SRI उत्पाद से मेल |
| ICP fit | fit और mismatch |
| Stakeholders | भूमिका, केवल आवश्यक व्यावसायिक विवरण |
| Need evidence | ग्राहक की पुष्टि/दस्तावेज़ |
| Authority / budget / timing | verified या unknown |
| Contact permission | channel, basis, date, scope |
| Stage | वर्तमान बिक्री चरण |
| Next action / owner / date | जवाबदेही |
| Proposal / PO / invoice IDs | वाणिज्यिक रिकॉर्ड |
| Payment / settlement evidence | वास्तविक प्राप्ति |
| Delivery / acceptance evidence | ग्राहक परिणाम |
| Risk / blocker | security, legal, product gap आदि |

व्यक्तिगत डेटा को न्यूनतम रखें और access control/retention policy अपनाएँ। सार्वजनिक CRM में निजी बैंक विवरण, credentials या अनावश्यक संवेदनशील जानकारी न रखें।

## 15. एक काल्पनिक उदाहरण

मान लें एक संस्था पहले से document workflow software खरीदती है। सार्वजनिक procurement notice में document classification की आवश्यकता दिखती है। यह **बाजार संकेत** है, SRI की बिक्री नहीं।

अगले चरण:
- SRI के किसी वास्तविक document tool की capability और test report जाँची जाए;
- संस्था के use case से fit/mismatch का आकलन हो;
- संपर्क के वैध माध्यम और अनुमति की पुष्टि हो;
- सहमति से discovery हो;
- security और data requirements की समीक्षा हो;
- scope, acceptance criteria और price approval के बाद प्रस्ताव बने;
- PO, invoice और payment evidence अलग दर्ज हों;
- settlement reconcile होने पर ही प्राप्ति दर्ज हो;
- delivery और acceptance के बाद support शुरू हो।

यदि tool आवश्यक accuracy, data handling या integration पूरा नहीं करता, तो प्रस्ताव रोकना उचित है। यह उदाहरण काल्पनिक है और किसी वास्तविक buyer या SRI product capability का प्रमाण नहीं।

## 16. SRI के लिए उपयोग की सीमा

इस श्रृंखला का व्यावसायिक उपयोग केवल SRI के अपने मौजूदा digital products, tools और AI services के लिए होना चाहिए—ऐसे संगठनों पर ध्यान देकर जो पहले से समान समाधान खरीदते या उपयोग करते हैं। सामान्य नौकरी, freelance gig या ग्राहक का नया व्यवसाय शुरू करवाना इस प्रक्रिया का लक्ष्य नहीं है।

हर SRI item के लिए पहले ये प्रमाण चाहिए:
- वास्तविक अंतिम artifact या चलने योग्य सेवा;
- reproducible functional test और limitations;
- ownership/licence/third-party rights review;
- security/privacy और deployment requirements;
- package, documentation और support;
- delivery capacity और acceptance criteria;
- अधिकृत pricing/contract;
- वैध payment route और settlement evidence।

**वर्तमान प्रमाण-सीमा:** यह लेख SRI के किसी वास्तविक ICP, खरीदार की माँग, qualified lead, संपर्क-अनुमति, proposal, contract, बिक्री, भुगतान या settled income को प्रमाणित नहीं करता। ये सभी अलग-अलग सत्यापन योग्य तथ्य हैं। जहाँ प्रमाण नहीं है, स्थिति NOT VERIFIED / UNKNOWN / NOT YET MEASURABLE रखें।

## 17. निष्कर्ष

विश्वसनीय B2B ग्राहक-अर्जन का क्रम है:

**बाजार प्रमाण → संगठन-फिट → समस्या सत्यापन → खरीदार-पात्रता → नैतिक संपर्क → discovery → scope → प्रस्ताव → औपचारिक स्वीकृति → भुगतान/settlement → delivery → acceptance → support।**

Lead संख्या केवल गतिविधि है। योग्य खरीदार प्रमाण है। ऑर्डर वाणिज्यिक प्रतिबद्धता है। बैंक/platform से मिलान की गई प्राप्ति ही settled cash का प्रमाण है। सफल बिक्री के बाद भी वास्तविक ग्राहक स्वीकार्यता और टिकाऊ delivery अलग से जाँची जानी चाहिए।

## सार्वजनिक संदर्भ

1. [Close — Ideal Customer Profile Kit](https://close.com/resources-and-guides/ideal-customer-profile-templates)
2. [Close — B2B Qualifying Questions](https://resource-downloads.close.com/resources/b2b-qualifying-questions.pdf)
3. [LinkedIn Sales Solutions — Buyer Intent](https://business.linkedin.com/sell/resources/sales-terms/buyer-intent)
4. [TRAI — Advice to Senders](https://www.trai.gov.in/advice-to-senders)
5. [TRAI — TCCCPR 2018](https://www.trai.gov.in/tcccpr)
6. [MeitY — Digital Personal Data Protection Act, 2023](https://www.meity.gov.in/static/uploads/2024/02/Digital-Personal-Data-Protection-Act-2023.pdf)

---
**श्रृंखला स्थिति:** भाग 204 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
