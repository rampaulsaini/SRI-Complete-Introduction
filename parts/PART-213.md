# भाग 213 — AI Agent Incident Response, Cyber Crisis Management, Threat Detection एवं Post-Incident Forensics

![AI Agent Incident Response और Digital Forensics का प्रवाह-चित्र](../assets/diagrams/part-213-incident-response-threat-detection-forensics.svg)

## 1. Cybersecurity Incident क्या है?

**Security Event** कोई ऐसी देखी गई गतिविधि या स्थिति है जिसका सुरक्षा से संबंध हो सकता है। हर event हमला नहीं होता। उदाहरण: login failure, unusual API request, permission change या service error।

**Security Incident** ऐसी घटना है जिसमें गोपनीयता, अखंडता, उपलब्धता, प्रामाणिकता या संगठन की सुरक्षा नीति पर वास्तविक या संभावित प्रतिकूल प्रभाव पड़ा हो और जिसके लिए संगठित प्रतिक्रिया आवश्यक हो।

उदाहरण:
- किसी खाते या API key का अनधिकृत उपयोग।
- ग्राहक डेटा का अनधिकृत खुलासा।
- Agent द्वारा बिना उचित अनुमति के tool action।
- Prompt injection के कारण संरक्षित जानकारी का खुलना।
- Model, dataset या retrieval index में दुर्भावनापूर्ण बदलाव।
- Supply-chain dependency या build artifact में compromise।
- Ransomware, service disruption या उपलब्धता पर हमला।

किसी संकेत को बिना जाँच “confirmed breach” कहना गलत है। घटना की स्थिति प्रमाण और जाँच के अनुसार बतानी चाहिए।

## 2. Incident Response का उद्देश्य

Incident Response (IR) का लक्ष्य केवल हमलावर को रोकना नहीं है। इसका उद्देश्य है:

1. मनुष्यों, ग्राहकों और महत्वपूर्ण सेवाओं को सुरक्षित रखना।
2. घटना की पुष्टि और दायरा निर्धारित करना।
3. प्रभाव को सीमित करना।
4. प्रमाण और आवश्यक logs सुरक्षित रखना।
5. मूल कारण और प्रभावित assets पहचानना।
6. सुरक्षित तरीके से threat हटाना और सेवा बहाल करना।
7. आवश्यक संचार/रिपोर्टिंग करना।
8. सीख को controls, training और architecture में शामिल करना।

NIST SP 800-61 Rev. 3 (अप्रैल 2025) incident response को पूरे cybersecurity risk management से जोड़ता है और NIST CSF 2.0 के Govern, Identify, Protect, Detect, Respond और Recover Functions के माध्यम से इसे समझाता है। यह Rev. 2 का स्थान ले चुका है। [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)।

## 3. Incident Lifecycle और CSF 2.0

एक व्यावहारिक lifecycle:

- **Govern:** नीति, authority, जिम्मेदारी और निर्णय-अधिकार।
- **Identify:** assets, dependencies, data और जोखिम की जानकारी।
- **Protect:** access control, hardening, backup और safeguards।
- **Detect:** संकेतों का संग्रह, विश्लेषण और incident की पहचान।
- **Respond:** containment, investigation, eradication और communication।
- **Recover:** सुरक्षित restore, validation और सेवा की वापसी।
- **Improve:** lessons learned और नियंत्रणों में सुधार।

पहले तीन Functions तैयारी और जोखिम घटाने में सहायता करते हैं। Detect, Respond और Recover घटना के दौरान तथा उसके बाद सक्रिय होते हैं। यह कोई कठोर एक-दिशीय सीढ़ी नहीं; नई जानकारी आने पर चरण दोबारा चल सकते हैं।

## 4. AI Agent के विशेष खतरे

AI Agent पारंपरिक software, model, data और बाहरी tools को जोड़ सकता है। इसलिए incident surface भी व्यापक होता है।

### प्रमुख जोखिम श्रेणियाँ

1. **Prompt Injection:** बाहरी सामग्री Agent को अनुचित निर्देश देने की कोशिश करे।
2. **Sensitive Data Exposure:** Agent के उत्तर, logs या context में निजी/गोपनीय जानकारी आ जाए।
3. **Excessive Agency:** Agent के पास आवश्यकता से अधिक tool permissions हों।
4. **Tool Misuse:** Agent गलत recipient, record या action पर काम करे।
5. **Identity/Credential Compromise:** API key, service account या session का दुरुपयोग।
6. **Data/Knowledge Poisoning:** source document, training/evaluation data या retrieval content दूषित हो।
7. **Model/Dependency Supply Chain:** compromised package, model artifact या third-party service।
8. **Cross-Tenant Leakage:** एक ग्राहक/tenant का डेटा दूसरे को उपलब्ध हो।
9. **Availability Abuse:** अत्यधिक requests, resource exhaustion या provider outage।
10. **Unsafe Output/Action:** गलत या हानिकारक output से वास्तविक दुनिया में प्रभाव।

OWASP Top 10 for LLM Applications जैसे संसाधन AI-विशिष्ट जोखिम समझने में उपयोगी हैं; उन्हें संपूर्ण incident plan का विकल्प न मानें। [OWASP GenAI Security Project](https://genai.owasp.org/)।

## 5. Threat Detection: कौन-से संकेत देखें?

Detection के लिए केवल एक alert पर निर्भर न रहें। कई संकेतों को समय, पहचान और asset के संदर्भ में जोड़ें।

| क्षेत्र | संभावित संकेत |
|---|---|
| Identity | असामान्य login, privilege change, नया service principal |
| API | request volume या error pattern में अचानक बदलाव |
| Agent tools | अपेक्षित workflow से अलग tool invocation |
| Data access | असामान्य मात्रा में read/export या unusual tenant access |
| RAG | स्रोत से असंगत content, अचानक index changes |
| Model | model/version में अनधिकृत बदलाव |
| Infrastructure | नए workloads, unknown network destinations |
| Secrets | key usage anomaly या secret rotation alert |
| Availability | latency, queue backlog, error rate में वृद्धि |
| Audit | logging बंद होना, event gaps या clock drift |

ये संकेत जाँच शुरू करने के कारण हैं; अकेले किसी व्यक्ति या system को दोषी सिद्ध नहीं करते।

## 6. Logging और Telemetry की तैयारी

Incident के समय logs उपलब्ध न हों तो दायरा और समय-क्रम समझना कठिन हो जाता है। पहले से यह सुनिश्चित करें:

- Authentication और authorization events।
- User/service identity और tenant context।
- Agent session/run ID।
- Tool name, action type और अनुमति का निर्णय।
- Model/provider/version और prompt/template version के सुरक्षित references।
- Data source/document IDs और retrieval metadata।
- API gateway, application, database और cloud audit logs।
- Deployment, configuration और secret rotation events।
- Security alerts और incident timestamps।

**Data minimization:** logs में अनावश्यक passwords, access tokens, private keys, पूरा sensitive prompt या ग्राहक सामग्री न रखें। Redaction, access control, retention और encryption तय करें। Logs में जो सामग्री आवश्यक रूप से रखनी हो, उसके लिए अलग सुरक्षा स्तर निर्धारित करें।

## 7. Incident Severity और Priority

Severity तय करने के लिए कम-से-कम इन कारकों का मूल्यांकन करें:

- Confidentiality: क्या डेटा अनधिकृत व्यक्ति तक पहुँचा?
- Integrity: क्या रिकॉर्ड, model, configuration या output बदला?
- Availability: क्या सेवा बाधित हुई?
- Scope: कितने users, tenants, systems या records प्रभावित हैं?
- Privilege: क्या administrator या privileged credential शामिल है?
- Safety: क्या वास्तविक व्यक्ति/प्रक्रिया को नुकसान का जोखिम है?
- Recoverability: क्या साफ recovery point उपलब्ध है?
- Legal/contractual duties: क्या सूचना/रिपोर्टिंग की समय-सीमा लागू हो सकती है?

एक उदाहरणात्मक वर्गीकरण:

- **P1 Critical:** सक्रिय व्यापक compromise, गंभीर data exposure या महत्वपूर्ण service/safety प्रभाव।
- **P2 High:** सीमित पर महत्वपूर्ण unauthorized access या integrity impact।
- **P3 Medium:** संदिग्ध activity, सीमित scope, containment संभव।
- **P4 Low:** सामान्य anomaly या policy violation, तत्काल व्यापक प्रभाव का प्रमाण नहीं।

हर संस्था अपने context के अनुसार criteria और escalation time तय करे। Severity केवल alert की संख्या से निर्धारित न करें।

## 8. Incident Command और जिम्मेदारियाँ

एक स्पष्ट incident command structure भ्रम और विरोधी कार्रवाई कम करती है।

| भूमिका | जिम्मेदारी |
|---|---|
| Incident Commander | प्राथमिकता, समन्वय और स्थिति-निर्णय |
| Security Lead | containment और security investigation |
| System/Service Owner | तकनीकी dependency और recovery |
| Forensics Lead | प्रमाण संग्रह और chain of custody |
| Privacy/Legal Contact | दायित्व, notification और preservation advice |
| Business Owner | व्यावसायिक प्रभाव और सेवा प्राथमिकता |
| Communications Lead | आंतरिक/बाहरी संदेश |
| Scribe/Recorder | timeline, decisions और action log |

छोटी टीम में एक व्यक्ति कई भूमिकाएँ निभा सकता है, लेकिन high-impact निर्णय, evidence handling और independent review की जिम्मेदारी स्पष्ट होनी चाहिए। NIST SP 800-61 Rev. 3 नेतृत्व, incident handlers और third-party सहयोग की भूमिकाओं पर बल देता है।

## 9. पहले कदम: सुरक्षित प्रारंभिक प्रतिक्रिया

जब कोई संभावित गंभीर incident दिखे:

1. मानव सुरक्षा और महत्वपूर्ण संचालन की स्थिति देखें।
2. Incident ID बनाएं और प्रारंभिक समय दर्ज करें।
3. संकेत की पुष्टि के लिए उपलब्ध भरोसेमंद स्रोत देखें।
4. प्रभावित assets, identities और tenants का प्रारंभिक दायरा तय करें।
5. authorized incident commander और आवश्यक responders को सूचित करें।
6. साक्ष्य नष्ट किए बिना नुकसान सीमित करने के विकल्प चुनें।
7. secrets/credentials के compromise पर approved rotation/revocation प्रक्रिया अपनाएँ।
8. महत्वपूर्ण logs और volatile evidence को सुरक्षित तरीके से संरक्षित करें।
9. incident channel और decision log स्थापित करें।
10. बिना authority के systems wipe, reimage या destructive cleanup न करें।

Containment की प्राथमिकता वास्तविक जोखिम पर निर्भर है। कुछ मामलों में account/session रोकना उचित होगा; अन्य मामलों में पहले volatile evidence या safety impact सुरक्षित करना आवश्यक हो सकता है। यह निर्णय trained responders और अधिकार-प्राप्त owner लें।

## 10. Containment: प्रभाव सीमित करना

Containment का अर्थ incident को आगे फैलने या अधिक नुकसान करने से रोकना है।

संभावित नियंत्रण:
- प्रभावित account/session को disable या revoke करना।
- compromised credential को सुरक्षित प्रक्रिया से rotate करना।
- संदिग्ध workload या integration को isolate करना।
- Agent के high-risk tools को अस्थायी रूप से रोकना।
- प्रभावित tenant या data route पर access सीमित करना।
- suspicious deployment को रोकना या approved rollback करना।
- बाहरी provider के साथ incident coordination करना।

किसी सेवा को बंद करने से पहले business impact, safety, evidence और authority देखें। Containment का प्रत्येक निर्णय—किसने, कब, क्यों और किस scope में—लॉग करें।

## 11. Eradication और Root Cause Analysis

Containment के बाद मूल कारण और persistence की जाँच करें। केवल दिखाई देने वाला symptom हटाना पर्याप्त नहीं।

जाँच के विषय:
- compromised identity या access path।
- vulnerable application/dependency।
- unsafe permission boundary।
- exposed secret या configuration error।
- malicious/unauthorized code या artifact।
- poisoned document, dataset या index entry।
- third-party service या supplier issue।
- monitoring/control gap।

Eradication में approved patch, credential revocation, malicious artifact removal, configuration correction या clean rebuild शामिल हो सकते हैं। बदलाव से पहले आवश्यक evidence सुरक्षित करें और change control अपनाएँ।

## 12. Digital Forensics क्या है?

**Digital Forensics** डिजिटल प्रणालियों से प्राप्त जानकारी का व्यवस्थित संरक्षण, परीक्षण, विश्लेषण और रिपोर्टिंग है, ताकि घटना का समय-क्रम, प्रभाव और संभावित कारण समझा जा सके।

NIST SP 800-86 कंप्यूटर और नेटवर्क forensic techniques को incident response से जोड़ता है। यह IT दृष्टिकोण से मार्गदर्शन देता है; इसे हर मामले के लिए पूर्ण कानूनी प्रक्रिया या legal advice न समझें। [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final)

Forensic analysis में शामिल हो सकते हैं:
- host/system logs।
- cloud audit events।
- network flow और gateway records।
- application/database events।
- endpoint security telemetry।
- deployment और source-control history।
- relevant file metadata और hashes।
- identity provider और access logs।

कौन-सा data एकत्र करना वैध और उचित है, यह अधिकार, privacy, contract और लागू कानून के अनुसार तय करें।

## 13. Evidence Preservation और Chain of Custody

**Chain of Custody** प्रमाण के संग्रह से लेकर transfer, storage, examination और अंतिम disposition तक उसकी देखभाल का दस्तावेज़ी क्रम है।

हर evidence item के लिए दर्ज करें:
- Evidence ID और incident ID।
- स्रोत system/device/account।
- किसने और किस अधिकार से संग्रह किया।
- संग्रह का timestamp और time zone।
- collection method और tool/version।
- मूल file/object का hash जहाँ लागू हो।
- copy/transfer का रिकॉर्ड।
- किसने access किया और कब।
- storage location और access controls।
- analysis notes और derived copies।
- limitations, missing logs और integrity concerns।

मूल प्रमाण को यथासंभव अपरिवर्तित रखें; विश्लेषण के लिए नियंत्रित working copy बनाएं। Hash मिलान integrity में बदलाव का संकेत पकड़ सकता है, पर वह अकेले source authenticity या collection की वैधता सिद्ध नहीं करता।

## 14. Timeline और Event Correlation

एक भरोसेमंद timeline में अलग systems के समय को एक साथ समझना होता है।

- सभी timestamps को मूल रूप में सुरक्षित रखें।
- time zone और clock synchronization स्थिति लिखें।
- clock drift या delayed log delivery दर्ज करें।
- event source और confidence level दिखाएँ।
- confirmed facts और hypotheses अलग रखें।
- sequence gaps को अनुमान से न भरें।

उदाहरण:

| समय | घटना | स्रोत | स्थिति |
|---|---|---|---|
| 10:02 UTC | unusual login alert | Identity log | Observed |
| 10:05 UTC | privileged access change | Cloud audit | Confirmed event |
| 10:08 UTC | agent tool blocked | Agent trace | Observed |
| 10:20 UTC | token revoked | Response log | Action completed |

यह केवल format का उदाहरण है, वास्तविक incident record नहीं।

## 15. AI Agent Incident Forensics

AI Agent की जाँच में सामान्य IT evidence के अतिरिक्त यह जानकारी उपयोगी हो सकती है:

- conversation/session/run identifier।
- prompt/template और system policy का version।
- model provider और model version।
- retrieved document IDs, chunk IDs और source version।
- tool call request/response metadata।
- tool authorization decision और scope।
- human approval/denial event।
- output delivery destination और recipient metadata।
- safety filter/guardrail decision।
- agent memory/state version।
- tenant boundary और user identity context।

Sensitive prompt या पूरा customer payload संग्रह करने से पहले privacy और minimization देखें। जहाँ संभव हो, content के स्थान पर सुरक्षित identifiers, redacted excerpts और hashes उपयोग करें।

## 16. Prompt Injection और Tool Misuse की जाँच

जाँच के लिए प्रश्न:
- क्या Agent ने untrusted document या web content को निर्देश की तरह माना?
- क्या system/developer policy और user data के बीच सीमा स्पष्ट थी?
- क्या tool action के लिए authorization मौजूद था?
- क्या human approval आवश्यक था और दर्ज हुआ?
- क्या Agent ने expected scope से बाहर डेटा पढ़ा या भेजा?
- क्या action reversible था?
- क्या output ने sensitive data उजागर किया?
- क्या retrieval source बदला या दूषित था?

जाँच का उद्देश्य सुरक्षित व्यवहार और control failure समझना है। Untrusted input को निष्पादित न करें और incident evidence में मौजूद malicious instructions को operational command न मानें।

## 17. Communication और Crisis Management

Incident के दौरान अलग audiences को अलग, सत्यापित जानकारी चाहिए:

- नेतृत्व: severity, business impact, decisions needed।
- तकनीकी टीम: affected assets, containment actions, owners।
- कर्मचारी: सुरक्षित व्यवहार और approved instructions।
- ग्राहक: प्रभावित सेवा, ज्ञात प्रभाव, सुरक्षित next steps।
- provider/partner: incident reference, affected service और coordination।
- regulators/authorities: जहाँ लागू हो, निर्धारित प्रक्रिया और समय-सीमा के अनुसार।

संचार में:
- confirmed facts और unknowns अलग लिखें।
- अनुमानित कारण को निष्कर्ष न बताएं।
- प्रभावित लोगों को दोष न दें।
- अनावश्यक sensitive technical details सार्वजनिक न करें।
- एक अधिकृत spokesperson और update cadence तय करें।
- legal/privacy review जहाँ आवश्यक हो, लें।

## 18. Recovery और सेवा पुनः खोलना

Recovery से पहले जाँचें:
- compromise का मूल कारण हटाया गया?
- credentials और access policies ठीक हैं?
- clean backup/recovery point उपयोग हो रहा है?
- logs और monitoring सक्रिय हैं?
- data integrity और tenant isolation जाँची गई?
- AI model, prompt, tools और retrieval sources की versions स्वीकृत हैं?
- deleted/poisoned data अनजाने में restore नहीं हुआ?
- business owner ने प्रमुख workflows स्वीकार किए?

सेवा को चरणबद्ध खोलें। पहले सीमित internal validation, फिर controlled traffic, फिर सामान्य संचालन। Rollback और stop criteria तैयार रखें।

## 19. Post-Incident Review और Lessons Learned

घटना बंद होने के बाद दोषारोपण के बजाय प्रणालीगत सीख पर ध्यान दें।

Review में:
1. क्या हुआ और क्या प्रभाव पड़ा?
2. Detection में कितना समय लगा?
3. Containment में कितना समय लगा?
4. कौन-से controls काम आए?
5. कहाँ gaps या unclear authority थे?
6. कौन-सा data/evidence उपलब्ध नहीं था?
7. recovery लक्ष्य पूरे हुए?
8. ग्राहक/व्यावसायिक संचार प्रभावी था?
9. कौन-से सुधार आवश्यक हैं?
10. सुधार का owner, due date और verification क्या है?

Root Cause Analysis में “किसने गलती की?” से आगे बढ़कर यह पूछें कि सिस्टम ने गलती को संभव क्यों बनाया और रोकथाम/पहचान में क्या कमी थी।

## 20. Incident Metrics

उपयोगी माप:
- MTTD — Mean Time to Detect।
- MTTA — Mean Time to Acknowledge।
- MTTC — Mean Time to Contain।
- MTTR — Mean Time to Recover/Resolve; इसकी परिभाषा स्पष्ट लिखें।
- incidents by severity/type।
- false positive और missed detection review।
- evidence completeness rate।
- playbook test success।
- overdue remediation count।
- repeat incident rate।
- customer impact duration।

Metric को अकेले performance target न बनाएं। उदाहरण के लिए कम MTTR के लिए जल्दबाज़ी में service restore करने से सुरक्षा जोखिम बढ़ सकता है। Quality और evidence के साथ metric समझें।

## 21. व्यावहारिक Incident Response Checklist

- [ ] Incident response policy और authority approved।
- [ ] Critical assets, identities और dependencies सूचीबद्ध।
- [ ] 24×7/व्यवहार्य escalation contacts उपलब्ध।
- [ ] Severity और declaration criteria स्पष्ट।
- [ ] Logs, clock sync और retention की जाँच।
- [ ] AI Agent tool calls और approvals का audit।
- [ ] Secrets revoke/rotate करने की सुरक्षित प्रक्रिया।
- [ ] Containment और clean recovery runbooks।
- [ ] Evidence ID, hashing और chain-of-custody template।
- [ ] Privacy/legal escalation path।
- [ ] Customer/partner communication templates।
- [ ] Forensic collection और access controls।
- [ ] Tabletop तथा technical exercises।
- [ ] Post-incident actions के owner और due dates।
- [ ] Lessons learned के बाद controls का पुनः परीक्षण।

## 22. SRI के संदर्भ में प्रमाण-सीमा

यह भाग Incident Response, cyber crisis management, threat detection और digital forensics का शैक्षिक ढाँचा है। इससे यह सिद्ध नहीं होता कि SRI के किसी repository, website, database, cloud account, AI Agent या integration पर कोई सुरक्षा incident हुआ है या नहीं हुआ है; न ही इससे SOC, SIEM, incident response team, forensic readiness, evidence custody या compliance की वास्तविक स्थिति सिद्ध होती है।

किसी वास्तविक SRI स्थिति का निष्कर्ष देने के लिए संबंधित provider audit logs, GitHub activity, deployment history, identity events, security alerts, incident register, evidence records और authorized investigation की आवश्यकता होगी। जिन स्रोतों की जाँच नहीं हुई, उनकी स्थिति **NOT VERIFIED** रहेगी। केवल alert न दिखना “कोई incident नहीं हुआ” का प्रमाण नहीं है।

यह लेख कानूनी सलाह, forensic certification, security audit या वास्तविक incident closure का प्रमाण नहीं है।

## 23. निष्कर्ष

अच्छी incident response क्षमता घटना से पहले तैयार होती है: assets की पहचान, अधिकारों की स्पष्टता, सुरक्षित logs, परीक्षण किए गए playbooks और प्रशिक्षित जिम्मेदारियों से। घटना के समय प्राथमिकता नुकसान सीमित करना और प्रमाण सुरक्षित रखना है। उसके बाद नियंत्रित eradication, सुरक्षित recovery और स्वतंत्र validation आवश्यक हैं। अंत में सीखी गई बातों को वास्तविक controls में बदलना ही cyber resilience को मजबूत करता है।

## आधिकारिक संदर्भ

1. [NIST SP 800-61 Rev. 3 — Incident Response Recommendations and Considerations for Cybersecurity Risk Management (April 2025)](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
2. [NIST CSRC — Incident Response Project](https://csrc.nist.gov/projects/incident-response)
3. [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)
4. [NIST SP 800-171 Rev. 3 — Incident Handling Controls](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/800-171r3/NIST.SP.800-171r3.html)
5. [OWASP GenAI Security Project](https://genai.owasp.org/)
