# भाग 196 — AI Agent Incident Response, Crisis Management, Root Cause Analysis एवं Post-Incident Learning

> **उद्देश्य:** AI Agent या उससे जुड़ी सेवा में अप्रत्याशित घटना होने पर नुकसान को सीमित करना, सुरक्षित संचालन बहाल करना, तथ्य-आधारित कारण-विश्लेषण करना और सुधारों को वास्तविक रूप से लागू करना।

![AI Agent Incident Response Lifecycle](../assets/diagrams/part-196-ai-agent-incident-response-root-cause-postmortem.svg)

## 1. Incident क्या है?

हर असामान्य घटना सुरक्षा घटना नहीं होती। लेकिन हर गंभीर घटना को व्यवस्थित रूप से दर्ज और जाँचना चाहिए।

- **Event:** सिस्टम में हुई कोई दर्ज गतिविधि—जैसे API timeout या असफल login।
- **Alert:** किसी नियम या निगरानी प्रणाली द्वारा ध्यान खींचने वाला संकेत।
- **Incident:** ऐसी घटना जो सेवा, डेटा, सुरक्षा, उपलब्धता, विश्वसनीयता या उपयोगकर्ता पर वास्तविक अथवा संभावित महत्वपूर्ण प्रभाव डालती है।
- **Security Incident:** गोपनीयता, अखंडता या उपलब्धता पर अनधिकृत प्रभाव/जोखिम वाली घटना।
- **Near Miss:** नुकसान होने से पहले रुक गई घटना; इससे भी सीखना चाहिए।

उदाहरण: मॉडल का एक अनुरोध timeout होना अकेले incident नहीं भी हो सकता। लेकिन यदि Agent लगातार गलत tool चलाकर कई रिकॉर्ड बदल रहा है, तो यह उच्च गंभीरता वाली घटना हो सकती है।

NIST SP 800-61 Rev. 3 (अप्रैल 2025) Incident Response को अलग-थलग IT गतिविधि न मानकर संगठन के व्यापक cybersecurity risk management में शामिल करता है। यह Rev. 2 का स्थान ले चुका है। [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) [NIST का प्रकाशन विवरण](https://www.nist.gov/publications/incident-response-recommendations-and-considerations-cybersecurity-risk-management-csf)

## 2. AI Agent में संभावित घटना-प्रकार

| घटना | उदाहरण | संभावित प्रभाव |
|---|---|---|
| गलत स्वायत्त कार्रवाई | Agent ने बिना उचित स्वीकृति write tool चलाया | डेटा/लेन-देन में बदलाव |
| Prompt injection | अविश्वसनीय दस्तावेज़ ने निर्देशों को प्रभावित किया | नीति या डेटा का उल्लंघन |
| Credential compromise | API key या service token उजागर हुआ | अनधिकृत पहुँच |
| Data exposure | निजी जानकारी गलत उपयोगकर्ता को दिखाई | गोपनीयता और कानूनी जोखिम |
| Model/provider outage | inference API उपलब्ध नहीं | सेवा बाधित |
| Memory/state corruption | गलत context स्थायी रूप से सहेजा गया | आगे के निर्णय प्रभावित |
| Tool/API failure | बाहरी सेवा ने duplicate request स्वीकार की | दोहरा कार्य/भुगतान |
| Supply-chain incident | dependency या package में दुर्भावनापूर्ण बदलाव | व्यापक compromise |
| Quality/safety regression | नया मॉडल असुरक्षित उत्तर देने लगा | उपयोगकर्ता नुकसान/विश्वास हानि |

## 3. गंभीरता और प्राथमिकता कैसे तय करें?

एक सरल severity model उपयोगी हो सकता है:

- **SEV-1 / Critical:** चल रहा गंभीर नुकसान, व्यापक डेटा/सुरक्षा उल्लंघन, अनधिकृत वित्तीय या अपरिवर्तनीय कार्रवाई, महत्वपूर्ण सेवा का पूर्ण बंद होना।
- **SEV-2 / High:** सीमित पर महत्वपूर्ण प्रभाव; संवेदनशील डेटा या कई उपयोगकर्ता प्रभावित; सुरक्षित वैकल्पिक उपाय उपलब्ध नहीं।
- **SEV-3 / Medium:** सीमित प्रभाव, workaround उपलब्ध, नुकसान नियंत्रित।
- **SEV-4 / Low:** छोटा दोष, कोई महत्वपूर्ण नुकसान नहीं; निगरानी और नियोजित सुधार पर्याप्त।

यह एक उदाहरणात्मक taxonomy है, कोई सार्वभौमिक कानूनी मानक नहीं। संस्था को अपने जोखिम, सेवाओं और प्रभाव के अनुसार परिभाषाएँ तय करनी चाहिए।

गंभीरता तय करते समय देखें: प्रभावित उपयोगकर्ता, डेटा की संवेदनशीलता, नुकसान जारी है या नहीं, कार्रवाई reversible है या नहीं, सेवा की criticality, कानूनी/सूचना-प्रकटीकरण दायित्व और फैलाव (blast radius)।

## 4. Incident Response का जीवनचक्र

### चरण 1 — Detect और Triage

- Alert की पुष्टि करें; false positive और वास्तविक घटना अलग करें।
- घटना का प्रारंभिक समय, खोज का समय और रिपोर्ट करने वाले स्रोत दर्ज करें।
- कौन-सी सेवाएँ, उपयोगकर्ता, खाते, मॉडल और tools प्रभावित हैं, पता लगाएँ।
- संभावित प्रभाव और गंभीरता का प्रारंभिक आकलन करें।
- Incident Commander नियुक्त करें और साझा incident record खोलें।

### चरण 2 — Contain और Evidence Preserve करें

पहला उद्देश्य नुकसान को आगे बढ़ने से रोकना है।

- प्रभावित Agent या workflow को pause/disable करें, जहाँ सुरक्षित और अधिकृत हो।
- संदिग्ध tool permissions, sessions या credentials को सीमित/निष्क्रिय करें।
- प्रभावित network, service या tenant को अलग करें, यदि इससे नुकसान कम हो।
- आवश्यक logs, request IDs, timestamps, configuration versions और audit records सुरक्षित रखें।
- मूल प्रमाण को बदलने से बचें; किसने कब प्रमाण लिया, उसका record रखें।

हर घटना में पूरा सिस्टम बंद करना सही नहीं। containment का तरीका जोखिम और सेवा-आवश्यकता पर निर्भर करता है। सुरक्षा घटना में प्रमाण मिटाकर जल्दबाजी में system rebuild करना जाँच को कमजोर कर सकता है।

CISA की ransomware guidance प्रभावित सिस्टम को अलग करने, प्राथमिकता के आधार पर जाँच करने, clean recovery environment उपयोग करने और offline backups से सुरक्षित बहाली की सलाह देती है। [CISA StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)

### चरण 3 — Eradicate और Remediate

केवल दिखाई देने वाले लक्षण को हटाना पर्याप्त नहीं। घटना के कारण बने प्रवेश मार्ग या नियंत्रण की कमी को भी दूर करना होगा।

- दुर्भावनापूर्ण code, अनधिकृत account, persistence या compromised integration हटाएँ।
- प्रभावित credentials rotate करें और अनावश्यक permissions समाप्त करें।
- कमजोर dependency, गलत configuration या असुरक्षित policy ठीक करें।
- Prompt injection या tool misuse का मूल मार्ग बंद करें।
- ज्ञात प्रभावित डेटा/records की सीमा पहचानें।
- सुधार को अलग परीक्षण वातावरण में जाँचें।

### चरण 4 — Recover और Validate

- स्वच्छ और विश्वसनीय environment से सेवा बहाल करें।
- पहले read-only या restricted mode में परीक्षण करें।
- data integrity, permissions, tool behavior और audit logging जाँचें।
- आवश्यक मानव अनुमोदन के बाद ही write operations चालू करें।
- traffic या workload धीरे-धीरे बढ़ाएँ।
- अतिरिक्त monitoring रखें और rollback/stop condition पहले तय करें।

### चरण 5 — Post-Incident Review

घटना समाप्त होने पर timeline, प्रभाव, निर्णय, नियंत्रण की विफलता और सुधारों का दस्तावेज़ तैयार करें। यह दोषारोपण का मंच नहीं, बल्कि सिस्टम और प्रक्रिया को बेहतर बनाने का तरीका है।

Google SRE की Postmortem guidance blame-free समीक्षा, विस्तृत कारण-विश्लेषण और स्पष्ट action items को दोहराव रोकने के लिए महत्वपूर्ण मानती है। [Google SRE Workbook — Postmortem Culture](https://sre.google/workbook/postmortem-culture/)

## 5. AI Agent के लिए विशेष Emergency Controls

सामान्य वेब सेवा की तुलना में AI Agent के पास tool execution, memory और autonomous workflow जैसी अतिरिक्त क्षमताएँ हो सकती हैं। इसलिए Incident Response में कुछ विशेष नियंत्रण शामिल होने चाहिए:

1. **Kill switch:** Agent के नए कार्य या tool execution को सुरक्षित रूप से रोकने का परीक्षणित तरीका।
2. **Permission revocation:** किसी विशेष tool, account या tenant की अनुमति तत्काल सीमित करना।
3. **Human approval gate:** भुगतान, प्रकाशन, deletion, customer communication या irreversible write के पहले अधिकृत स्वीकृति।
4. **Safe mode:** Agent को केवल read-only या सीमित कार्य करने देना।
5. **Memory quarantine:** संदिग्ध या दूषित memory को सामान्य retrieval से अलग रखना।
6. **Prompt/config rollback:** ज्ञात सुरक्षित संस्करण पर लौटना।
7. **Tool isolation:** संदिग्ध integration को अलग करके बाकी सुरक्षित सेवाएँ चलाना।
8. **Idempotency/reconciliation:** दोहराए गए requests से duplicate transactions या messages रोकना।
9. **Model fallback validation:** वैकल्पिक मॉडल को समान सुरक्षा और गुणवत्ता वाला मानकर स्वतः सक्रिय न करना।
10. **Audit preservation:** घटना के दौरान निर्णय, अनुमति, tool call और परिणाम का सुरक्षित रिकॉर्ड रखना।

Kill switch या emergency pause स्वयं भी परीक्षणित होना चाहिए। ऐसा नियंत्रण जो घटना के समय उपलब्ध न हो, केवल दस्तावेज़ में लिखा होने से प्रभावी नहीं बनता।

## 6. Root Cause Analysis (RCA)

RCA का उद्देश्य यह समझना है कि घटना कैसे संभव हुई—न कि केवल किस व्यक्ति ने आखिरी गलती की।

उदाहरण:

**दिखाई देने वाली घटना:** Agent ने बिना अनुमोदन एक बाहरी संदेश भेज दिया।

संभावित कारण-शृंखला:
- संदेश भेजने वाला tool उपलब्ध था।
- workflow में approval check अनिवार्य नहीं था।
- policy engine ने tool call से पहले अनुमति की स्वतंत्र जाँच नहीं की।
- test cases में prompt injection और unauthorized send शामिल नहीं थे।
- monitoring ने असामान्य संदेश व्यवहार पर alert नहीं दिया।

यहाँ “कर्मचारी ने गलती की” अंतिम कारण नहीं है। असली सुधार permission boundary, approval enforcement, परीक्षण और monitoring में हो सकता है।

### RCA के उपयोगी तरीके

- **5 Whys:** बार-बार “क्यों?” पूछकर योगदान देने वाली स्थितियों तक पहुँचना। इसे यांत्रिक रूप से पाँच पर रोकना जरूरी नहीं।
- **Fault Tree Analysis:** संभावित कारणों को तार्किक वृक्ष में व्यवस्थित करना।
- **Timeline Analysis:** घटना से पहले और बाद की घटनाओं का क्रम बनाना।
- **Causal Graph:** घटकों और निर्णयों के बीच कारण-संबंध दिखाना।
- **Change Analysis:** हाल के deploy, config, model, prompt या dependency बदलावों से संबंध देखना।

अक्सर एक घटना के कई कारण होते हैं—तकनीकी, संगठनात्मक, प्रक्रिया-संबंधी और मानवीय। RCA में प्रमाण और अनुमान को अलग-अलग चिह्नित करना चाहिए।

## 7. Blameless Postmortem कैसे लिखें?

एक उपयोगी रिपोर्ट में ये भाग हों:

| अनुभाग | क्या लिखें |
|---|---|
| Summary | घटना का संक्षिप्त विवरण |
| Severity | घटना की गंभीरता और उसका आधार |
| Impact | प्रभावित उपयोगकर्ता, डेटा और सेवाएँ |
| Timeline | समय सहित प्रमुख घटनाएँ और निर्णय |
| Detection | घटना कैसे पता चली |
| Response | containment, recovery और संचार |
| Root/Contributing Causes | प्रमाणित मूल तथा सहायक कारण |
| What Went Well | कौन-से नियंत्रण उपयोगी रहे |
| What Failed | कहाँ नियंत्रण या प्रक्रिया कमजोर रही |
| Action Items | सुधार, मालिक, समयसीमा, परीक्षण |
| Evidence | logs, IDs, hashes, approvals और रिपोर्ट |

Blameless का अर्थ जवाबदेही हटाना नहीं। इसका अर्थ है व्यक्ति को दोष देकर जाँच बंद न करना; निर्णय उस समय उपलब्ध जानकारी, प्रशिक्षण, उपकरण, प्रक्रिया और दबाव के संदर्भ में समझना। स्पष्ट दुराचार या जानबूझकर नियम तोड़ने के लिए अलग उचित प्रक्रिया हो सकती है।

## 8. सुधार कार्यों को वास्तविक परिणाम में बदलें

हर action item में निम्न बातें होनी चाहिए:

- **Action:** क्या बदलना है?
- **Owner:** कौन उत्तरदायी है?
- **Priority:** कितना महत्वपूर्ण है?
- **Due date:** कब तक पूरा होगा?
- **Acceptance criteria:** किस प्रमाण से PASS माना जाएगा?
- **Verification:** किसने और कैसे जाँचा?
- **Status:** Open / In Progress / Blocked / Verified Closed।

उदाहरण: “Agent को सुरक्षित बनाना” अस्पष्ट action item है।

बेहतर उदाहरण: “बाहरी संदेश भेजने वाले सभी tool calls पर server-side approval token अनिवार्य करना; unauthorized-call test suite में 20 परीक्षण जोड़ना; सभी परीक्षण PASS होने और audit log में approval ID दर्ज होने पर ही बंद करना।”

## 9. Incident Metrics

समय और गुणवत्ता मापने से सुधार की दिशा स्पष्ट होती है:

- **MTTD:** घटना होने से पता चलने तक का औसत समय।
- **MTTA:** alert आने से जिम्मेदार व्यक्ति द्वारा स्वीकार करने तक का समय।
- **MTTR:** सेवा बहाली/समाधान तक का समय—पर इसकी परिभाषा संस्था स्पष्ट करे।
- **Containment Time:** नुकसान सीमित करने में लगा समय।
- **Recurrence Rate:** समान प्रकार की घटना दोबारा होने की दर।
- **Action Closure Rate:** निर्धारित समय में सत्यापित रूप से बंद हुए सुधारों का अनुपात।
- **Impact/B​​last Radius:** प्रभावित उपयोगकर्ता, डेटा, सेवाएँ या लेन-देन।

केवल कम MTTR लक्ष्य रखने से अधूरी जाँच या असुरक्षित बहाली को बढ़ावा मिल सकता है। गति और सुरक्षित परिणाम दोनों मापें।

## 10. अभ्यास और तैयारी

योजना केवल संकट के समय पढ़ने के लिए नहीं होनी चाहिए। अभ्यास में शामिल करें:

- tabletop scenario: Agent द्वारा unauthorized tool execution;
- credential compromise: token revoke और rotation;
- data exposure: scope assessment और notification decision;
- model/provider outage: safe fallback;
- memory poisoning: quarantine और clean restore;
- duplicate transaction: idempotency और reconciliation;
- failed recovery: rollback और escalation।

हर अभ्यास के बाद gaps और action items दर्ज करें। NIST SP 800-61 Rev. 3 incident response को Govern, Identify, Protect, Detect, Respond और Recover जैसी व्यापक जोखिम-प्रबंधन गतिविधियों से जोड़ता है। [NIST SP 800-61 Rev. 3 PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf)

## 11. घटना-संचार और सूचना-साझाकरण

संचार में सत्यापन और समयबद्धता दोनों जरूरी हैं:

- क्या हुआ—केवल ज्ञात तथ्य।
- कौन-सी सेवाएँ या उपयोगकर्ता प्रभावित हो सकते हैं।
- तत्काल कौन-से सुरक्षित कदम लिए गए।
- क्या अभी जाँचा जा रहा है।
- अगली सूचना कब दी जाएगी।
- किस अधिकृत संपर्क से प्रश्न पूछे जाएँ।

अनुमान को तथ्य की तरह न लिखें। ग्राहक या नियामक सूचना की आवश्यकता घटना के प्रकार, अधिकार-क्षेत्र और लागू नियमों पर निर्भर करती है; समयसीमा और दायित्व योग्य कानूनी/गोपनीयता सलाह से जाँचे जाने चाहिए।

## 12. SRI के संदर्भ में प्रमाण की सीमा

यह भाग एक शैक्षिक Incident Response ढाँचा प्रस्तुत करता है। इससे यह सिद्ध नहीं होता कि SRI के किसी Agent, website, database, Automission या अन्य प्रणाली में:

- परीक्षणित kill switch या emergency pause है;
- incident severity और response team औपचारिक रूप से निर्धारित हैं;
- RCA या postmortem प्रक्रिया वास्तव में संचालित हुई है;
- security logs पूर्ण और सुरक्षित रूप से संरक्षित हैं;
- incident response अभ्यास सफल हुआ है;
- कोई सुरक्षा घटना हुई या नहीं हुई।

इन दावों के लिए वास्तविक नीति, access-control configuration, incident records, परीक्षण परिणाम, अनुमोदन और सत्यापित सुधार प्रमाण आवश्यक होंगे।

## 13. निष्कर्ष

एक परिपक्व Incident Response व्यवस्था घटना को छिपाती नहीं, उसे व्यवस्थित रूप से नियंत्रित करती है। पहले पहचान और प्राथमिकता, फिर containment और प्रमाण-संरक्षण, उसके बाद eradication तथा सुरक्षित recovery—और अंत में blame-free RCA से सुधार लागू होते हैं।

AI Agent के मामले में tools, credentials, prompts, memory, model versions और human approvals भी घटना-प्रबंधन के दायरे में आते हैं। **घटना बंद तभी मानी जानी चाहिए जब जोखिम नियंत्रित हो, सेवा सत्यापित हो और आवश्यक सुधारों का उत्तरदायित्व तय हो।**

## सार्वजनिक संदर्भ

1. [NIST SP 800-61 Rev. 3 — Incident Response Recommendations (2025)](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
2. [NIST Incident Response Project](https://csrc.nist.gov/Projects/incident-response)
3. [CISA — StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
4. [Google SRE Workbook — Postmortem Culture](https://sre.google/workbook/postmortem-culture/)

---
**श्रृंखला स्थिति:** भाग 196 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
