# भाग 219 — Business Continuity, Disaster Recovery, Backup Strategy, Resilience एवं Risk Management

![व्यवसाय निरंतरता और आपदा पुनर्प्राप्ति: जोखिम पहचान से आवश्यक सेवाओं की बहाली और सीख तक](../assets/diagrams/part-219-business-continuity-disaster-recovery-risk-management.svg)

## 1. Business Continuity क्या है?

Business Continuity (व्यवसाय निरंतरता) संगठन की वह क्षमता है जिससे किसी व्यवधान के पहले, दौरान और बाद में उसके महत्वपूर्ण कार्य स्वीकार्य स्तर पर चलते रहें। व्यवधान प्राकृतिक आपदा, आग, बिजली/नेटवर्क बाधा, साइबर हमला, डेटा भ्रष्टाचार, आपूर्तिकर्ता विफलता, कर्मचारी अनुपलब्धता या किसी महत्वपूर्ण परिसर/सेवा के बंद होने से हो सकता है।

इसका उद्देश्य हर परिस्थिति में हर गतिविधि को सामान्य गति से चलाना नहीं है। उद्देश्य है:
- जीवन, सुरक्षा और आवश्यक सेवाओं को प्राथमिकता देना।
- महत्वपूर्ण कार्यों को उपलब्ध संसाधनों के अनुसार जारी रखना।
- नुकसान और रुकावट की अवधि सीमित करना।
- सुरक्षित और नियंत्रित तरीके से सामान्य संचालन बहाल करना।
- अनुभव से योजना, तकनीक और प्रशिक्षण सुधारना।

Business Continuity केवल IT विभाग की योजना नहीं। इसमें नेतृत्व, संचालन, कर्मचारी, ग्राहक सहायता, वित्त, कानूनी/अनुपालन, आपूर्तिकर्ता, संचार और तकनीकी टीमें शामिल होती हैं। FEMA की Continuity Guidance Circular भी आवश्यक कार्यों, जिम्मेदारियों, संसाधनों और अभ्यास को एक संयुक्त कार्यक्रम के रूप में देखने पर जोर देती है।

## 2. Business Continuity, Disaster Recovery और Incident Response

इन शब्दों के दायरे अलग हैं:

| व्यवस्था | मुख्य प्रश्न | प्रमुख काम |
|---|---|---|
| Incident Response | अभी क्या घटना हुई और प्रभाव कैसे रोकें? | पहचान, वर्गीकरण, नियंत्रण, जाँच, संचार |
| Disaster Recovery (DR) | प्रभावित तकनीक/डेटा कैसे बहाल करें? | सिस्टम, नेटवर्क, डेटाबेस और साइट की पुनर्प्राप्ति |
| Business Continuity (BC) | महत्वपूर्ण काम व्यवधान में कैसे जारी रहें? | वैकल्पिक प्रक्रिया, कर्मचारी, संसाधन और प्राथमिकताएँ |
| Crisis Management | नेतृत्व को कौन-से बड़े निर्णय लेने हैं? | नीति, संसाधन आवंटन, हितधारक और सार्वजनिक संदेश |

एक ransomware घटना Incident Response शुरू कर सकती है; संक्रमित सिस्टम का restore Disaster Recovery का भाग होगा; उस दौरान वैकल्पिक ग्राहक सहायता और manual order process Business Continuity का हिस्सा हो सकते हैं।

## 3. जोखिम प्रबंधन: खतरे, कमजोरी और प्रभाव

Risk (जोखिम) को केवल खतरे की सूची से नहीं समझा जा सकता। यह देखना पड़ता है कि कोई घटना कितनी संभव है, किन कमजोरियों का लाभ उठा सकती है और संगठन पर उसका क्या प्रभाव होगा।

- **Threat/Hazard:** संभावित कारण—जैसे बाढ़, malware, बिजली कटना, supplier outage।
- **Vulnerability:** वह कमजोरी जो घटना को संभव या अधिक हानिकारक बनाती है।
- **Impact:** सेवा, ग्राहक, सुरक्षा, डेटा, वित्त, कानून और प्रतिष्ठा पर असर।
- **Likelihood:** घटना की संभावना या आवृत्ति का आकलन।
- **Risk:** संभावना और प्रभाव को साथ देखकर प्राथमिकता तय करना।

जोखिम रजिस्टर में जोखिम ID, घटना/कारण, प्रभावित कार्य, मौजूदा नियंत्रण, संभावना, प्रभाव, जोखिम स्तर, मालिक, उपचार, समयसीमा और शेष जोखिम दर्ज करें। संख्यात्मक स्कोर निर्णय में मदद करता है, लेकिन झूठी सटीकता नहीं बनना चाहिए। उच्च प्रभाव वाले दुर्लभ जोखिम भी गंभीर हो सकते हैं।

## 4. Business Impact Analysis (BIA)

Business Impact Analysis संगठन के कार्यों और उनकी विफलता के परिणामों का व्यवस्थित अध्ययन है। BIA का उद्देश्य यह तय करना है कि कौन-से कार्य कितने महत्वपूर्ण हैं और उन्हें कितनी जल्दी बहाल करना चाहिए।

हर महत्वपूर्ण कार्य के लिए पूछें:
1. यह कार्य किस ग्राहक, समुदाय या कानूनी दायित्व को पूरा करता है?
2. यह कितनी देर बंद रह सकता है?
3. रुकावट के 1 घंटे, 1 दिन, 1 सप्ताह बाद क्या प्रभाव होगा?
4. इसे चलाने के लिए कौन-से लोग, डेटा, सिस्टम, स्थान, उपकरण और suppliers चाहिए?
5. कोई manual या alternate तरीका उपलब्ध है?
6. किस बिंदु पर नुकसान अस्वीकार्य हो जाता है?

BIA के परिणाम में criticality, dependencies, न्यूनतम आवश्यक कर्मचारी/संसाधन, स्वीकार्य downtime, recovery priority और वैकल्पिक प्रक्रिया दर्ज करें। BIA को अनुमान से नहीं, कार्य-मालिकों और प्रभावित हितधारकों से सत्यापित करें।

## 5. MTD, RTO, RPO और WRT

चार अवधारणाएँ recovery योजना का आधार बनती हैं:

- **MTD (Maximum Tolerable Downtime):** कुल अधिकतम वह अवधि जिसके बाद कार्य का रुकना अस्वीकार्य हो जाता है।
- **RTO (Recovery Time Objective):** व्यवधान के बाद सेवा/सिस्टम को बहाल करने का लक्ष्य समय।
- **RPO (Recovery Point Objective):** अधिकतम स्वीकार्य डेटा-हानि की अवधि; यानी कितने पुराने बिंदु से डेटा लौटाना स्वीकार्य है।
- **WRT (Work Recovery Time):** सिस्टम वापस आने के बाद backlog, reconciliation और सामान्य काम पूरा करने में लगने वाला समय।

उदाहरण: किसी order service का RTO 4 घंटे और RPO 15 मिनट है। इसका अर्थ है कि योजना 4 घंटे के भीतर सेवा लौटाने और अधिकतम 15 मिनट पुराने डेटा-बिंदु तक recovery का लक्ष्य रखती है। यह वास्तविक क्षमता का प्रमाण नहीं—इसे अभ्यास में मापना होगा।

RTO सामान्यतः MTD से कम होना चाहिए, क्योंकि तकनीकी सेवा लौटने के बाद भी backlog और कार्य-सत्यापन का समय लगता है। अलग-अलग कार्यों के लिए अलग लक्ष्य हो सकते हैं; सभी systems को एक ही RTO देना व्यावहारिक नहीं।

## 6. Continuity Strategy: सेवा जारी रखने के विकल्प

संगठन व्यवधान के प्रकार और संसाधनों के अनुसार विकल्प चुन सकता है:

- **Manual workaround:** सीमित समय के लिए नियंत्रित कागजी/ऑफलाइन प्रक्रिया।
- **Alternate personnel:** cross-training और backup जिम्मेदार व्यक्ति।
- **Alternate site:** दूसरी कार्यस्थली या सुरक्षित remote work।
- **Alternate technology:** standby system, secondary network या alternate provider।
- **Reduced service mode:** केवल अत्यावश्यक सुविधाएँ चलाना।
- **Supplier substitution:** पहले से जाँचा हुआ वैकल्पिक supplier।
- **Prioritized backlog:** बहाली के बाद काम को जोखिम/समय के अनुसार क्रम देना।

हर विकल्प की सीमाएँ होंगी। Manual process में duplicate entries, privacy, reconciliation और approval की समस्या हो सकती है। Alternate supplier के पास समान सुरक्षा या गुणवत्ता न हो सकती है। इसलिए योजना में trigger, authority, steps, records और return-to-normal प्रक्रिया स्पष्ट होनी चाहिए।

## 7. Backup Strategy: प्रतियाँ बनाना ही पर्याप्त नहीं

Backup वह सुरक्षित प्रति है जिससे डेटा या सिस्टम को पुराने विश्वसनीय बिंदु पर लौटाया जा सके। Backup नीति में यह तय करें:
- कौन-सा data, configuration, code, identity metadata और business record शामिल है?
- कितनी बार backup होगा और retention कितनी होगी?
- backup कहाँ रखा जाएगा और किसकी पहुँच होगी?
- encryption, key custody और deletion कैसे होंगे?
- backup में malware या भ्रष्टाचार की जाँच कैसे होगी?
- restore test कितनी बार और किस evidence के साथ होगा?

### Backup के सामान्य प्रकार

- **Full backup:** चुने गए डेटा की पूरी प्रति।
- **Incremental backup:** पिछले backup के बाद बदले हुए हिस्से।
- **Differential backup:** आखिरी full backup के बाद हुए बदलाव।
- **Snapshot:** किसी समय का storage/system state; इसकी consistency और स्वतंत्रता platform पर निर्भर करती है।
- **Database-native backup/log backup:** database engine की consistency और point-in-time recovery क्षमता के अनुरूप।

Incremental या differential रणनीति storage और समय बचा सकती है, लेकिन restore chain अधिक जटिल हो सकती है। निर्णय में recovery speed और संचालन क्षमता दोनों देखें।

## 8. 3-2-1-1-0 सिद्धांत

एक प्रचलित backup अनुशासन है:
- डेटा की कम-से-कम **3 प्रतियाँ**।
- कम-से-कम **2 अलग प्रकार के storage/media**।
- कम-से-कम **1 प्रति अलग स्थान** पर।
- कम-से-कम **1 प्रति offline या immutable**—ताकि सामान्य admin credentials से उसे बदला/मिटाया न जा सके।
- **0 restore errors** का लक्ष्य—नियमित restore verification द्वारा।

यह उपयोगी design principle है, हर संगठन के लिए स्वतः लागू कानूनी मानक नहीं। केवल अलग cloud bucket होना पर्याप्त नहीं यदि वही credentials सभी प्रतियाँ मिटा सकते हैं। Backup credentials, encryption keys और administration boundary को production access से अलग रखें।

## 9. Restore Testing और Data Integrity

Restore test में यह प्रमाणित होना चाहिए कि backup से वास्तविक काम फिर चल सकता है। परीक्षण के स्तर:

1. **File-level restore:** चुनी गई फ़ाइल/रिकॉर्ड वापस लाना।
2. **Database restore:** database खोलना, schema और आवश्यक records जाँचना।
3. **Application restore:** application को restore किए गए data/configuration के साथ चलाना।
4. **Service-level exercise:** dependencies सहित उपयोगकर्ता की पूरी यात्रा जाँचना।
5. **Disaster exercise:** अलग environment/site में घोषित recovery प्रक्रिया चलाना।

केवल backup job का “success” status restore क्षमता सिद्ध नहीं करता। Test में backup timestamp, restore start/end, इस्तेमाल किया गया recovery point, data integrity checks, application test और विफलताओं को दर्ज करें। Production data पर destructive परीक्षण न करें; सुरक्षित isolated environment उपयोग करें।

## 10. Disaster Recovery Architecture

DR architecture का चयन RTO/RPO, लागत, तकनीकी जटिलता और संचालन क्षमता के आधार पर होता है:

- **Backup and Restore:** सबसे कम जटिल; restore में अधिक समय लग सकता है।
- **Pilot Light:** न्यूनतम आवश्यक core components चालू, बाकी आवश्यकता पर बढ़ाए जाते हैं।
- **Warm Standby:** सीमित क्षमता वाला दूसरा environment तैयार।
- **Hot Standby / Active-Passive:** दूसरा environment जल्दी traffic लेने को तैयार।
- **Active-Active:** दो या अधिक locations साथ काम करें; अधिक जटिलता, data consistency और split-brain जोखिम।

कोई एक architecture हमेशा श्रेष्ठ नहीं। Active-Active का खर्च, testing और consistency complexity अधिक हो सकती है। Backup-and-restore सस्ता हो सकता है, पर बहुत कम RTO पूरा न करे। चयन से पहले dependencies, licensing, network, identity, DNS, certificates, secrets और provider quotas की जाँच करें।

## 11. Failover, Failback और Reconstitution

**Failover** का अर्थ प्राथमिक व्यवस्था विफल होने पर वैकल्पिक व्यवस्था पर काम स्थानांतरित करना है। **Failback** का अर्थ प्राथमिक व्यवस्था सुरक्षित होने के बाद नियंत्रित रूप से वापस जाना है। **Reconstitution** में संगठन सामान्य संचालन में लौटकर सभी जिम्मेदारियाँ, डेटा और नियंत्रण पुनः स्थापित करता है।

Failover से पहले:
- कौन निर्णय ले सकता है और किस trigger पर?
- क्या alternate environment का data पर्याप्त नया है?
- traffic/DNS कैसे बदलेगा?
- कौन-सी सेवाएँ पहले चालू होंगी?
- duplicate writes या split-brain कैसे रोकेंगे?

Failback से पहले primary environment की सुरक्षा, data reconciliation, capacity, monitoring और rollback विकल्प जाँचें। जल्दी वापस जाने की कोशिश में दो systems में अलग-अलग data लिखने का जोखिम हो सकता है।

## 12. Cyber Recovery और Ransomware

Cyber incident के बाद restore करने से पहले यह सुनिश्चित करना जरूरी है कि backup या recovery environment भी संक्रमित/समझौता किया हुआ न हो।

- incident response टीम से प्रभावित systems और credentials का दायरा जानें।
- compromised accounts, tokens और keys को revoke/rotate करें।
- restore source और backup integrity सत्यापित करें।
- clean environment में rebuild/restore करें।
- patching और hardening के बाद सीमित परीक्षण करें।
- business records, transactions और customer impact reconcile करें।
- कानूनी, नियामक और अनुबंधित notification दायित्वों की समीक्षा करें।

अपराधी से संपर्क या भुगतान का निर्णय केवल अधिकृत नेतृत्व और उचित कानूनी/सुरक्षा सलाह के आधार पर होना चाहिए। Backup से लौटना घटना का पूरा समाधान नहीं; प्रारंभिक प्रवेश-द्वार और persistence हटाने की पुष्टि भी जरूरी है।

## 13. Third-party और Supply-chain Continuity

किसी संगठन की सेवा cloud, DNS, payment gateway, email, identity provider, telecom, logistics, model API या software vendor पर निर्भर हो सकती है। Supplier risk में जाँचें:
- सेवा का महत्व और failure impact।
- vendor की recovery commitments और status communication।
- data location, export और deletion व्यवस्था।
- वैकल्पिक provider पर जाने की तकनीकी/अनुबंधीय बाधाएँ।
- rate limits, quota, account suspension और billing failure।
- subcontractor और shared infrastructure dependencies।

Contract में SLA लिखा होना वास्तविक recovery क्षमता का प्रमाण नहीं। Vendor outage के लिए internal workaround और customer communication भी तैयार रखें। महत्वपूर्ण provider के लिए exit plan और periodic dependency review करें।

## 14. Crisis Governance और संचार

संकट के समय निर्णय अधिकार स्पष्ट होने चाहिए। Crisis lead, technical recovery lead, business function owners, communications lead और scribe की भूमिकाएँ निर्धारित करें। एक व्यक्ति कई भूमिकाएँ निभा सकता है, लेकिन निर्णय और जिम्मेदारी अस्पष्ट नहीं होनी चाहिए।

संचार संदेश में:
- क्या पुष्ट है और क्या अभी जाँचा जा रहा है?
- कौन-सी सेवा/क्षेत्र प्रभावित है?
- ग्राहक को अभी क्या करना चाहिए?
- अगला update कब मिलेगा?
- डेटा/सुरक्षा प्रभाव के बारे में क्या सत्यापित है?

अनुमानित कारण, अपुष्ट समय या असत्यापित “सब सुरक्षित है” संदेश न दें। अलग-अलग हितधारकों—कर्मचारी, ग्राहक, supplier, regulator और सार्वजनिक समुदाय—के लिए संपर्क और approval path पहले से तैयार रखें।

## 15. प्रशिक्षण, Exercise और Plan Validation

योजना तभी उपयोगी है जब लोग उसे समझते और चला सकते हों। अभ्यास के कुछ रूप:

- **Tabletop exercise:** परिदृश्य पर चर्चा और निर्णय अभ्यास।
- **Walkthrough:** runbook के चरणों को पढ़कर dependencies जाँचना।
- **Simulation:** सीमित test environment में तकनीकी प्रक्रिया चलाना।
- **Restore drill:** backup से वास्तविक restore और validation।
- **Failover test:** वैकल्पिक व्यवस्था पर नियंत्रित स्थानांतरण।
- **Full exercise:** कई विभागों/साझेदारों के साथ व्यापक अभ्यास।

हर अभ्यास के बाद लक्ष्य बनाम वास्तविक समय, असफल चरण, missing access, outdated contacts, data gap और सुधार owner दर्ज करें। केवल बैठक कर लेना DR test नहीं है। अभ्यास को सुरक्षित दायरे में करें; production में बिना अनुमति जोखिमपूर्ण failover न चलाएँ।

## 16. Resilience Engineering: विफलता सहने और उससे सीखने की क्षमता

Resilience का अर्थ यह नहीं कि विफलता कभी नहीं होगी। इसका अर्थ है कि प्रणाली:
- व्यवधान को पहचान सके।
- प्रभाव को सीमित कर सके।
- आवश्यक क्षमता बनाए रखे।
- सुरक्षित रूप से बहाल हो सके।
- घटना के बाद सीखकर कमजोरियाँ घटाए।

उपायों में redundancy, graceful degradation, queueing, circuit breakers, rate limits, isolation boundaries, tested backups, alternate communication और trained staff शामिल हो सकते हैं। Redundancy तभी उपयोगी है जब दोनों copies एक ही failure domain या credentials पर निर्भर न हों।

## 17. AI Agent और Data/Model Systems की Continuity

AI-आधारित सेवा के लिए केवल application database का backup पर्याप्त नहीं हो सकता। Recovery inventory में देखें:
- model/provider और supported model versions।
- prompts, system instructions और evaluation datasets के versioned copies।
- vector index, source documents और ingestion pipeline।
- tool credentials, permissions, allowlists और audit logs।
- conversation/session state और आवश्यक business records।
- external API quota, model endpoint और region dependency।
- human escalation और safe fallback प्रक्रिया।

Model provider outage पर fallback model गुणवत्ता, privacy, cost और tool permissions के लिहाज से पहले जाँचा हुआ होना चाहिए। पुराने index से उत्तर देना गलत या पुरानी जानकारी दे सकता है; इसलिए data freshness और source lineage की जाँच भी recovery test का हिस्सा है।

## 18. Continuity Metrics और Evidence Register

उपयोगी माप:
- BIA coverage: कितने महत्वपूर्ण कार्यों का प्रभाव आकलन पूरा हुआ।
- RTO/RPO attainment: अभ्यास/घटना में लक्ष्य पूरा हुआ या नहीं।
- Restore success rate: कितने restore tests सफल हुए।
- Backup coverage और age: जरूरी डेटा का कितना हिस्सा सुरक्षित है और प्रति कितनी पुरानी है।
- Recovery time: वास्तविक शुरुआत से verified service तक लगा समय।
- Exercise action closure: कितने सुधार कार्य समय पर बंद हुए।
- Supplier dependency coverage: कितनी महत्वपूर्ण निर्भरताओं की वैकल्पिक योजना है।

हर प्रमाण में तारीख, environment, scope, owner, test method, परिणाम, सीमा और reviewer दर्ज करें। “Backup configured” और “restore tested” दो अलग स्थितियाँ हैं। “Plan written” और “exercise passed” भी अलग हैं।

## 19. एक व्यावहारिक उदाहरण

मान लें किसी संस्था का मुख्य database उपलब्ध नहीं है। पहले incident commander घटना घोषित करता है और प्रभावित customer journeys पहचानता है। Business owner तय करता है कि कौन-सी सेवाएँ पहले लौटनी चाहिए। DR lead clean recovery environment चुनता है, backup timestamp और integrity जाँचता है, database restore करता है और application team login तथा order lookup जाँचती है। वित्त/operations टीम आखिरी सुरक्षित recovery point के बाद के pending transactions reconcile करती है। Communications lead ग्राहकों को पुष्ट स्थिति बताता है। सेवा स्थिर होने के बाद post-incident review में backup frequency, access separation और restore drill की कमियाँ सुधारी जाती हैं।

यह केवल उदाहरण है; किसी वास्तविक SRI outage, backup या recovery घटना का वर्णन नहीं।

## 20. प्रमाण की सीमा और जिम्मेदार दावा

किसी संगठन को Business Continuity या DR-ready कहने के लिए केवल policy PDF या cloud backup setting पर्याप्त नहीं। वास्तविक प्रमाण में स्वीकृत BIA, critical-function owners, dependency map, RTO/RPO approval, सुरक्षित backup configuration, restore test, failover/failback exercise, contact tree, supplier arrangements, training और सुधार कार्यों का बंद होना शामिल हो सकता है।

इस लेख और इसके SVG का GitHub पर होना यह सिद्ध नहीं करता कि SRI ने कोई BIA पूरा किया है, RTO/RPO लक्ष्य स्वीकृत किए हैं, immutable/offline backups बनाए हैं, restore drill या failover test किया है, DR site तैयार की है अथवा continuity capability सत्यापित की है। वास्तविक स्थिति को प्रमाण के अनुसार **VERIFIED**, **NOT VERIFIED**, **ACCESS BLOCKED** या **NOT YET MEASURABLE** लिखना चाहिए। यह नया शैक्षिक लेख है, किसी पूर्व भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं।

## संदर्भ

1. NIST, [SP 800-34 Rev. 1 — Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final), विशेषकर BIA, MTD, RTO और RPO।
2. FEMA, [Continuity Guidance Circular (2024 update)](https://www.fema.gov/sites/default/files/documents/fema_continuity-guidance-circular_082024.pdf) और [Continuity Resource Toolkit](https://www.fema.gov/emergency-managers/national-preparedness/continuity/toolkit)।
3. NIST, [Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) और [SP 800-61 Rev. 3 — Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)।
4. CISA, [#StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)।
5. NIST, [Contingency Planning Topic](https://csrc.nist.gov/Topics/Security-and-Privacy/security-programs-and-operations/contingency-planning)।
