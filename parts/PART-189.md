# भाग 189 — AI Agent Governance, Risk Management, Compliance, Audit एवं Accountability Frameworks

![AI Agent Governance और जवाबदेही का आरेख](../assets/diagrams/part-189-ai-agent-governance-risk-audit-accountability.svg)

## 1. परिचय

AI Agent केवल उत्तर देने वाला software नहीं हो सकता। वह data पढ़ सकता है, tools चला सकता है, दूसरे systems से जुड़ सकता है और कुछ परिस्थितियों में वास्तविक कार्रवाई भी कर सकता है। इसलिए उसके उपयोग में तकनीकी गुणवत्ता के साथ अधिकार, जोखिम, जवाबदेही, निगरानी और नियमों का पालन भी आवश्यक है।

**AI Governance** उन नीतियों, भूमिकाओं, प्रक्रियाओं और नियंत्रणों का समूह है जिनसे तय होता है कि AI प्रणाली किस उद्देश्य से बनाई और उपयोग की जाएगी, कौन उसे अनुमति देगा, कौन निगरानी करेगा और गलती या नुकसान होने पर कौन उत्तरदायी होगा।

यह governance केवल दस्तावेज़ बनाना नहीं है। नीति को तकनीकी controls, operational evidence और नियमित समीक्षा में बदलना आवश्यक है।

## 2. Governance के मुख्य उद्देश्य

1. AI उपयोग का वैध और स्पष्ट उद्देश्य तय करना।
2. जोखिम के अनुपात में नियंत्रण लागू करना।
3. मानव और संस्थागत जवाबदेही बनाए रखना।
4. डेटा, गोपनीयता और सुरक्षा की रक्षा करना।
5. निर्णयों तथा महत्वपूर्ण कार्रवाइयों का audit योग्य रिकॉर्ड रखना।
6. प्रणाली के बदलाव, सीमाओं और प्रदर्शन की निगरानी करना।
7. शिकायत, घटना, सुधार और आवश्यकता पड़ने पर सेवा रोकने की प्रक्रिया बनाना।

## 3. Governance के प्रमुख घटक

| घटक | मूल प्रश्न |
|---|---|
| नीति | AI का उपयोग कहाँ स्वीकार्य है? |
| भूमिका और जवाबदेही | निर्णय, स्वीकृति और निगरानी कौन करेगा? |
| जोखिम प्रबंधन | क्या नुकसान हो सकता है और कितना गंभीर? |
| डेटा शासन | डेटा कहाँ से आया और किस उपयोग की अनुमति है? |
| सुरक्षा | कौन-से tools और संसाधन उपलब्ध हैं? |
| पारदर्शिता | उपयोगकर्ता को AI की भूमिका और सीमाएँ कैसे बताई जाएँगी? |
| Audit | निर्णय और कार्रवाई का प्रमाण कैसे मिलेगा? |
| सुधार | समस्या मिलने पर रोकथाम और सुधार कैसे होगा? |

## 4. AI Agent Lifecycle में Governance

Governance पूरे lifecycle में लागू होनी चाहिए:

- **उद्देश्य निर्धारण:** उपयोग-मामला, प्रभावित व्यक्ति और निषिद्ध उपयोग स्पष्ट करें।
- **डिज़ाइन:** data flow, permissions, human oversight और failure modes पर विचार करें।
- **विकास:** secure development, test evidence और documentation रखें।
- **परीक्षण:** गुणवत्ता, सुरक्षा, bias, privacy और misuse जाँचें।
- **स्वीकृति:** जोखिम के अनुरूप जिम्मेदार अधिकारी से अनुमति लें।
- **संचालन:** logs, incidents, access और performance की निगरानी करें।
- **परिवर्तन:** model, prompt, tools, data या policy बदलने पर पुनर्मूल्यांकन करें।
- **समापन:** access revoke, data retention और deletion नियम लागू करें।

एक बार की approval को हमेशा के लिए मान्य नहीं मानना चाहिए।

## 5. भूमिकाएँ और Accountability

जिम्मेदारी स्पष्ट न हो तो समस्या आने पर हर टीम दूसरे की ओर संकेत कर सकती है। इसलिए कम-से-कम इन भूमिकाओं को परिभाषित करें:

- **System owner:** प्रणाली और उसके परिणामों के लिए संस्थागत स्वामी।
- **Business/use-case owner:** उद्देश्य, स्वीकार्य परिणाम और उपयोग-सीमा तय करता है।
- **Developer/operator:** निर्माण, configuration और संचालन करता है।
- **Risk/compliance reviewer:** जोखिम तथा लागू आवश्यकताओं की समीक्षा करता है।
- **Security/privacy reviewer:** सुरक्षा और डेटा-सुरक्षा controls जाँचता है।
- **Human approver:** उच्च प्रभाव वाली कार्रवाई को स्वीकृति या अस्वीकृति देता है।
- **Auditor:** प्रमाण और नियंत्रणों की स्वतंत्र या आंतरिक जाँच करता है।
- **Affected user:** शिकायत, correction या appeal के लिए उपयुक्त मार्ग प्राप्त करता है।

एक ही व्यक्ति कई भूमिकाएँ निभा सकता है, लेकिन जहाँ हित-संघर्ष या उच्च जोखिम हो वहाँ स्वतंत्र समीक्षा आवश्यक हो सकती है।

## 6. Risk Management का चक्र

जोखिम प्रबंधन एक निरंतर प्रक्रिया है:

1. संदर्भ और assets पहचानें।
2. संभावित खतरे और गलत उपयोग सूचीबद्ध करें।
3. नुकसान की संभावना और गंभीरता का अनुमान लगाएँ।
4. मौजूदा controls की प्रभावशीलता जाँचें।
5. जोखिम स्वीकारें, घटाएँ, स्थानांतरित करें या उपयोग रोकें।
6. residual risk और निर्णय दर्ज करें।
7. बदलाव या नई घटना पर पुनर्मूल्यांकन करें।

जोखिम का सरल गुणात्मक आकलन low, medium, high या critical हो सकता है। परिभाषाएँ पहले तय करें; अलग टीमों के अस्पष्ट labels पर निर्भर न रहें।

## 7. Risk Register

एक उपयोगी risk register में निम्न fields हो सकते हैं:

| Field | अर्थ |
|---|---|
| Risk ID | अद्वितीय पहचान |
| Scenario | विफलता या नुकसान की स्थिति |
| Cause | संभावित कारण |
| Impact | प्रभावित व्यक्ति, सेवा या asset |
| Likelihood | होने की संभावना |
| Severity | प्रभाव की गंभीरता |
| Existing controls | वर्तमान सुरक्षा उपाय |
| Owner | जिम्मेदार भूमिका |
| Treatment | प्रस्तावित कार्रवाई |
| Residual risk | नियंत्रण के बाद शेष जोखिम |
| Review date | अगली समीक्षा |

जोखिम को केवल रंगीन matrix में न छोड़ें। उसके साथ प्रमाण, owner और due date भी होने चाहिए।

## 8. AI Agent के विशिष्ट जोखिम

- **Prompt injection:** निर्देशों या retrieved content के जरिए एजेंट को अनुचित कार्रवाई की ओर मोड़ना।
- **Unauthorized tool use:** जरूरत से अधिक अधिकार या गलत tool execution।
- **Hallucination:** गलत जानकारी को विश्वासपूर्वक प्रस्तुत करना।
- **Automation bias:** मानव द्वारा AI output को बिना जाँच स्वीकार करना।
- **Data leakage:** निजी या प्रतिबंधित डेटा का अनधिकृत खुलासा।
- **Bias और unfair outcomes:** कुछ समूहों पर असमान प्रभाव।
- **Goal misalignment:** मापे जा रहे लक्ष्य और वास्तविक संस्थागत उद्देश्य में अंतर।
- **Excessive autonomy:** ऐसी कार्रवाई जिसे मानव स्वीकृति चाहिए थी।
- **Supply-chain risk:** model, library, plugin या third-party provider की कमजोरी।
- **Silent drift:** समय के साथ डेटा या व्यवहार में ऐसा बदलाव जो परिणाम बिगाड़ दे।

हर जोखिम के लिए prevention, detection, response और recovery controls पर विचार करें।

## 9. जोखिम के अनुसार Autonomy और Human Oversight

हर कार्य को समान स्वायत्तता देना उचित नहीं। एक व्यावहारिक स्तर-विभाजन:

| स्तर | एजेंट की भूमिका | नियंत्रण |
|---|---|---|
| A0 | केवल जानकारी दिखाए | मानव निर्णय ले |
| A1 | सुझाव या draft बनाए | मानव समीक्षा करे |
| A2 | सीमित, reversible कार्रवाई करे | स्पष्ट अनुमति और audit |
| A3 | निर्धारित दायरे में workflow चलाए | सीमाएँ, monitoring और escalation |
| A4 | उच्च प्रभाव वाली कार्रवाई | सामान्यतः विशेष मानव स्वीकृति या निषेध |

यह illustrative model है, सार्वभौमिक कानूनी वर्गीकरण नहीं। वास्तविक स्तर कार्य, क्षेत्र, नुकसान और लागू नियमों पर निर्भर करेगा।

## 10. Policy को Technical Controls में बदलना

नीति तभी प्रभावी होती है जब उसे लागू करने योग्य नियंत्रणों में बदला जाए:

- Role-Based या Attribute-Based Access Control।
- Least privilege और समय-सीमित permissions।
- Tool allowlists और input validation।
- मानव approval gates।
- खर्च, समय और action limits।
- सुरक्षित secrets handling और credential rotation।
- अलग tenant और environment boundaries।
- immutable या tamper-evident audit records जहाँ उपयुक्त हों।
- emergency stop और access revocation।
- नियमित access review और control testing।

“नीति के अनुसार काम करें” जैसा prompt अकेला सुरक्षा नियंत्रण नहीं है। महत्वपूर्ण सीमाएँ enforcement layer पर लागू होनी चाहिए।

## 11. Compliance और लागू नियम

Compliance का अर्थ किसी लागू कानून, regulation, contract, sector standard या internal policy की आवश्यकताओं को पूरा करना है। कौन-से नियम लागू होंगे, यह देश, उद्योग, डेटा, उपयोगकर्ता और उपयोग-मामले पर निर्भर करता है।

संस्थाओं को:

1. लागू jurisdiction और regulator पहचानना चाहिए।
2. legal applicability की सक्षम विशेषज्ञ से पुष्टि करनी चाहिए।
3. आवश्यकताओं को controls और evidence से map करना चाहिए।
4. vendor तथा third-party obligations जाँचनी चाहिए।
5. records, retention और reporting obligations समझनी चाहिए।
6. बदलावों की निगरानी करनी चाहिए।

किसी framework का उपयोग अपने आप कानूनी अनुपालन या certification सिद्ध नहीं करता।

## 12. उपयोगी Governance Frameworks

### NIST AI Risk Management Framework

NIST AI RMF का प्रमुख ढाँचा Govern, Map, Measure और Manage कार्यों पर आधारित है। यह AI जोखिम को संगठन के व्यापक जोखिम प्रबंधन से जोड़ने में सहायता करता है।

### ISO/IEC 42001

यह AI management system के लिए संगठनात्मक प्रबंधन-प्रणाली मानक है। इसका उपयोग नीति, जिम्मेदारी, प्रक्रिया और continual improvement को व्यवस्थित करने में हो सकता है। मानक का उल्लेख certification प्राप्त होने का प्रमाण नहीं है।

### OECD AI Principles

ये मानव-केंद्रित, भरोसेमंद AI के लिए उच्च-स्तरीय सिद्धांत देते हैं, जैसे मानवाधिकार, पारदर्शिता, मजबूती, सुरक्षा और जवाबदेही।

### अन्य नियंत्रण ढाँचे

Privacy, cybersecurity, internal audit और sector-specific standards भी लागू हो सकते हैं। सही framework का चयन वास्तविक जोखिम और कानूनी संदर्भ के आधार पर होना चाहिए।

## 13. Audit Trail और Evidence

Audit trail में केवल यह दर्ज करना पर्याप्त नहीं कि “एजेंट ने काम किया।” रिकॉर्ड में आवश्यकतानुसार यह शामिल हो:

- कौन-सा user या service identity सक्रिय था।
- किस model, version और configuration का उपयोग हुआ।
- कौन-सा task या request ID था।
- कौन-से tools invoke हुए और किस permission के तहत।
- कौन-सी approval मिली या अस्वीकृत हुई।
- input/output का सुरक्षित reference या checksum।
- कौन-सा परिणाम और side effect हुआ।
- समय, error और retry जानकारी।
- किसने record देखा या बदला।

Sensitive prompts, credentials और personal data को अनावश्यक रूप से logs में न रखें। Audit records तक पहुँच भी नियंत्रित होनी चाहिए।

## 14. Transparency, Explainability और User Communication

उपयोगकर्ता को जहाँ आवश्यक हो, यह स्पष्ट होना चाहिए कि AI शामिल है, उसका काम क्या है और उसकी सीमाएँ क्या हैं। उच्च प्रभाव वाले निर्णयों में केवल fluent explanation पर्याप्त नहीं हो सकती।

उपयुक्त transparency में शामिल हैं:

- AI की भूमिका और उपयोग का उद्देश्य।
- उपलब्ध data की सीमा और संभावित त्रुटियाँ।
- मानव समीक्षा कहाँ होती है।
- निर्णय चुनौती देने या correction माँगने का तरीका।
- सहायता और शिकायत संपर्क।
- automated action का परिणाम और relevant evidence।

Explainability को वास्तविक कारणों और उपलब्ध प्रमाण से जोड़ें; बाद में गढ़ी गई व्याख्या को निर्णय का प्रमाण न मानें।

## 15. Privacy और Data Governance

AI Agent के data lifecycle को नियंत्रित करें:

- वैध और घोषित उद्देश्य।
- न्यूनतम आवश्यक data।
- data provenance और quality।
- access तथा sharing permissions।
- retention और deletion schedule।
- cross-border transfer और vendor handling।
- sensitive data के लिए उपयुक्त safeguards।
- data subject requests और incident response।

Model provider या plugin से जुड़े data flows को भी जाँचें। “हमारा prompt private है” जैसे अप्रमाणित दावे न करें।

## 16. Incident Management और Accountability

घटना होने पर प्रक्रिया में शामिल होना चाहिए:

1. घटना की पहचान और severity classification।
2. प्रभावित प्रणाली या tool को सुरक्षित रूप से सीमित करना।
3. आवश्यक होने पर agent को रोकना और credentials revoke करना।
4. evidence सुरक्षित रखना।
5. प्रभावित पक्षों और जिम्मेदार अधिकारियों को सूचित करना, जहाँ आवश्यक हो।
6. root-cause analysis करना।
7. सुधारात्मक और निवारक कार्रवाई तय करना।
8. recovery के बाद नियंत्रित पुनःआरंभ करना।
9. incident register और lessons learned अपडेट करना।

जवाबदेही का अर्थ केवल किसी व्यक्ति को दोष देना नहीं; इसका अर्थ निर्णय, नियंत्रण और सुधार की स्पष्ट जिम्मेदारी है।

## 17. Vendor और Third-Party Governance

बाहरी model, hosting, data, plugin या tool provider के लिए जाँचें:

- सेवा और data processing terms।
- security तथा privacy controls।
- data retention और deletion।
- model/version change notifications।
- availability और incident communication।
- subcontractors और supply chain।
- audit evidence और assurance reports।
- exit plan तथा provider बदलने की क्षमता।

Third-party assurance उपयोगी evidence है, लेकिन वह आपके अपने उपयोग-मामले की जिम्मेदारी समाप्त नहीं करता।

## 18. Governance KPIs और Control Effectiveness

संभावित माप:

- overdue high-risk items।
- access review completion।
- unauthorized action attempts और confirmed violations।
- human approval bypass की घटनाएँ।
- audit log coverage और integrity failures।
- incident response time।
- unresolved complaints और correction time।
- model/tool change के बाद पुनर्मूल्यांकन।
- vendor review completion।
- control test pass/fail और remediation ageing।

Metric को केवल अच्छा दिखाने के लिए optimize न करें। उदाहरण के लिए, कम incident count का अर्थ बेहतर सुरक्षा भी हो सकता है और कमजोर detection भी।

## 19. Governance Implementation Roadmap

**चरण 1 — Inventory:** सभी AI systems, models, tools, owners और data flows की सूची।

**चरण 2 — Classification:** उद्देश्य, प्रभावित पक्ष और जोखिम के अनुसार वर्गीकरण।

**चरण 3 — Controls:** access, human approval, testing, logging और incident response लागू करना।

**चरण 4 — Evidence:** risk register, approvals, test reports, audit records और vendor reviews बनाए रखना।

**चरण 5 — Independent review:** चुने हुए controls और दावों का स्वतंत्र परीक्षण।

**चरण 6 — Improvement:** incidents, feedback, regulatory changes और system updates के अनुसार सुधार।

छोटे संगठन में इसे सीमित दायरे से शुरू किया जा सकता है, लेकिन जिम्मेदारी और evidence को छोड़ा नहीं जाना चाहिए।

## 20. SRI के संदर्भ में प्रमाण की सीमा

यह भाग AI Agent Governance, risk management, compliance, audit और accountability की शैक्षिक रूपरेखा है। यह SRI में किसी governance committee, certified AI management system, कानूनी compliance, independent audit, operational risk register या लागू production controls के अस्तित्व का प्रमाण नहीं है। ऐसे दावों के लिए वास्तविक policies, owners, approvals, control tests, audit evidence और जहाँ आवश्यक हो स्वतंत्र प्रमाणन उपलब्ध होना चाहिए।

## 21. निष्कर्ष

विश्वसनीय AI Governance का आधार स्पष्ट उद्देश्य, जोखिम के अनुपात में अधिकार, वास्तविक मानव जवाबदेही, सुरक्षित तकनीकी नियंत्रण, प्रमाण-आधारित audit और निरंतर सुधार है। केवल नीति-पत्र, benchmark score या certification का नाम पर्याप्त नहीं। संस्थान को यह दिखाना होगा कि नियंत्रण व्यवहार में लागू हैं और उनके परिणाम जाँचे जा सकते हैं।
