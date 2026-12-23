# भाग 218 — Software Product Operations, Observability, Reliability, Incident Response एवं Patch Management

![सॉफ्टवेयर उत्पाद संचालन: उपयोगकर्ता संकेतों से निगरानी, घटना-प्रतिक्रिया, सुधार और सुरक्षित रखरखाव तक](../assets/diagrams/part-218-software-product-operations-observability-patch-management.svg)

## 1. Product Operations का अर्थ

Product Operations (उत्पाद संचालन) वह निरंतर व्यवस्था है जो किसी उत्पाद को जारी होने के बाद उपयोगकर्ताओं के लिए उपलब्ध, सुरक्षित, उपयोगी, समर्थित और सुधार योग्य बनाए रखती है। Development का प्रमुख काम उत्पाद बनाना और Release Engineering का काम नियंत्रित रूप से नया संस्करण जारी करना है; Operations का काम यह देखना है कि जारी उत्पाद वास्तविक वातावरण में कैसा चल रहा है, समस्या आने पर सेवा कैसे संभलेगी और समय के साथ उसका रखरखाव कैसे होगा।

इसे तीन जुड़े हुए चरणों में समझें:

- **Build:** आवश्यकता, डिजाइन, निर्माण और परीक्षण।
- **Release:** संस्करण, स्वीकृति, पैकेजिंग और नियंत्रित तैनाती।
- **Run and Improve:** निगरानी, सहायता, सुरक्षा अपडेट, घटना-प्रतिक्रिया और सुधार।

उत्पाद संचालन केवल सर्वर चालू रखने का नाम नहीं। इसमें ग्राहक अनुभव, लागत, सुरक्षा, डेटा, सहायता, क्षमता, विक्रेता-निर्भरता और अंततः उत्पाद को बंद करने की जिम्मेदारी भी आती है।

## 2. Monitoring और Observability में अंतर

**Monitoring (निगरानी)** पहले से पहचानी गई स्थितियों को मापती है: क्या सेवा उपलब्ध है, त्रुटियाँ बढ़ीं, प्रतिक्रिया धीमी हुई या संसाधन सीमा के पास पहुँचे?

**Observability (अवलोकनीयता)** उपलब्ध संकेतों के आधार पर ऐसी नई समस्या का कारण खोजने की क्षमता है जिसकी कल्पना पहले से न की गई हो। केवल dashboard होना पर्याप्त नहीं; application और infrastructure को उपयोगी telemetry उत्पन्न करनी चाहिए।

OpenTelemetry telemetry बनाने, एकत्र करने और निर्यात करने का vendor-neutral ढाँचा है। यह स्वयं पूरा storage या dashboard backend नहीं है। इसके मुख्य संकेत हैं:

1. **Metrics:** समय के साथ माप—जैसे request count, error rate, CPU उपयोग, queue depth।
2. **Logs:** समय-मुद्रित घटना-विवरण—जैसे login असफल, payment callback timeout या database connection error।
3. **Traces:** एक request का अनेक सेवाओं/घटकों से होकर गुजरने का मार्ग; इससे पता चलता है कि देरी किस चरण में हुई।
4. **Context/Baggage:** संबंधित संकेतों को request या operation के संदर्भ से जोड़ने वाली जानकारी।

हर संकेत में समय, सेवा/संस्करण और correlation identifier उपयोगी होते हैं। Logs में password, access token, निजी ग्राहक डेटा या payment secrets नहीं लिखने चाहिए। Retention, access और redaction नीति भी होनी चाहिए।

## 3. चार Golden Signals

Google SRE के प्रचलित चार संकेत उपयोगकर्ता-केंद्रित निगरानी का अच्छा आरंभ हैं:

| संकेत | सरल अर्थ | उदाहरण |
|---|---|---|
| Latency | काम पूरा होने में समय | API की p95 प्रतिक्रिया अवधि |
| Traffic | उपयोग की मात्रा | प्रति सेकंड requests |
| Errors | असफल अनुरोध/काम | HTTP 5xx या failed jobs |
| Saturation | संसाधन कितना भर चुका है | CPU, memory, connection pool या queue |

केवल औसत latency न देखें। p50, p95 और p99 जैसे percentile बताते हैं कि धीमे अनुभव का असर कितने उपयोगकर्ताओं पर पड़ रहा है। Traffic कम होना भी समस्या हो सकता है—कभी यह सामान्य कम उपयोग है, कभी सेवा तक पहुँच टूटने का संकेत।

## 4. SLI, SLO और SLA

ये तीन शब्द एक जैसे नहीं हैं:

- **SLI (Service Level Indicator):** सेवा के व्यवहार का माप, जैसे सफल requests का अनुपात या response latency।
- **SLO (Service Level Objective):** चुने गए समय-काल में SLI का लक्ष्य, जैसे 30 दिनों में 99.9% वैध requests सफल।
- **SLA (Service Level Agreement):** ग्राहक के साथ अनुबंधित सेवा-प्रतिबद्धता, जिसमें शर्तें, अपवाद और संभावित remedy हो सकते हैं।

SLO को मापने योग्य और ग्राहक के वास्तविक अनुभव से जुड़ा होना चाहिए। उदाहरण के लिए, केवल server ping सफल होने से यह सिद्ध नहीं होता कि उपयोगकर्ता login, खोज या checkout पूरा कर सकता है। इसलिए synthetic journey या वास्तविक transaction success जैसे end-to-end संकेत भी उपयोगी हैं।

**Error budget** SLO के भीतर स्वीकार्य असफलता की मात्रा है। यदि 30 दिन का लक्ष्य 99.9% सफलता है, तो उस अवधि में 0.1% असफलता का बजट है। बजट तेजी से खर्च हो तो नई सुविधाओं की गति घटाकर reliability सुधार को प्राथमिकता दी जा सकती है। यह दंड नहीं, जोखिम और बदलाव की गति संतुलित करने का तरीका है।

## 5. Alert design: कम शोर, सही कार्रवाई

Alert का उद्देश्य किसी इंसान को तभी बाधित करना है जब जाँच या कार्रवाई की आवश्यकता हो। हर असामान्य metric पर page भेजना alert fatigue पैदा करता है; बहुत अधिक शोर में वास्तविक संकट छूट सकता है।

एक उपयोगी alert में होना चाहिए:

- **User impact:** कौन-सी सेवा/उपयोगकर्ता यात्रा प्रभावित है?
- **Severity:** तत्काल संकट, उच्च प्राथमिकता, या केवल सूचना?
- **Threshold और duration:** समस्या कितनी देर और किस सीमा तक बनी रहे?
- **Owner और route:** किस व्यक्ति/टीम को सूचना जाएगी?
- **Action link:** dashboard, logs, runbook और incident channel।
- **Deduplication/grouping:** एक ही घटना के सौहर alerts अलग-अलग न बनें।

जहाँ संभव हो, कारण के बजाय उपयोगकर्ता को दिखने वाले लक्षण पर alert करें—जैसे checkout success गिरना। Prometheus alerting rules शर्तें परिभाषित कर सकती हैं; Alertmanager alerts को group, silence, inhibit और route कर सकता है। Alert तभी उपयोगी है जब उसके बाद स्पष्ट अगला कदम हो।

## 6. Incident Management का जीवन-चक्र

Incident (घटना) वह व्यवधान है जिसका सेवा, सुरक्षा, डेटा या ग्राहक पर वास्तविक अथवा संभावित महत्वपूर्ण प्रभाव हो। सामान्य क्रम:

1. **Detect:** monitoring, ग्राहक रिपोर्ट या सुरक्षा सूचना से संकेत मिलना।
2. **Declare और classify:** घटना घोषित करना, प्रभाव और गंभीरता तय करना।
3. **Triage:** उपलब्ध तथ्य, प्रभावित सेवाएँ, शुरुआत का समय और संभावित दायरा पहचानना।
4. **Mitigate:** पहले प्रभाव रोकना—जैसे feature flag बंद करना, traffic सीमित करना या सुरक्षित fallback।
5. **Resolve:** मूल दोष ठीक करना और आवश्यक परीक्षण करना।
6. **Recover और verify:** सेवा बहाल होने के बाद end-to-end जाँच, डेटा अखंडता और backlog जाँचना।
7. **Communicate:** प्रभावित उपयोगकर्ताओं/हितधारकों को सत्यापित स्थिति और अगला update समय बताना।
8. **Review:** कारण, प्रतिक्रिया और सुधार कार्य दर्ज करना।

पहला लक्ष्य दोषी व्यक्ति खोजना नहीं, उपयोगकर्ता प्रभाव घटाना है। जाँच के दौरान अनुमान को तथ्य की तरह न लिखें; “पुष्ट”, “संभावित” और “अज्ञात” अलग रखें।

## 7. Incident roles और On-call

छोटी टीम में एक व्यक्ति कई जिम्मेदारियाँ निभा सकता है, पर भूमिकाएँ स्पष्ट होनी चाहिए:

- **Incident Commander:** प्राथमिकताएँ, निर्णय और समन्वय।
- **Operations/Technical Lead:** तकनीकी जाँच, mitigation और recovery।
- **Communications Lead:** आंतरिक/बाहरी स्थिति-संदेश।
- **Scribe:** समयरेखा, निर्णय, प्रमाण और कार्रवाई लिखना।
- **On-call responder:** निर्धारित समय में alert प्राप्त कर प्रारंभिक प्रतिक्रिया देना।

On-call व्यवस्था में उचित rotation, backup संपर्क, escalation समय, विश्राम और जिम्मेदारी की सीमा होनी चाहिए। ऐसी सेवा का वादा न करें जिसके लिए वास्तविक मानव coverage या वैकल्पिक प्रतिक्रिया व्यवस्था उपलब्ध न हो।

## 8. Blameless Postmortem: घटना से सीख

घटना के बाद लिखित समीक्षा (postmortem) का उद्देश्य व्यक्ति को दोष देना नहीं, प्रणाली की कमजोरियाँ पहचानना है। इसमें शामिल करें:

- घटना का सार, अवधि और प्रभावित उपयोगकर्ता/कार्य।
- प्रभाव का माप—उपलब्ध प्रमाण सहित।
- समयरेखा: detection, alert, निर्णय, mitigation, recovery।
- क्या हुआ और किन तकनीकी/संगठनात्मक स्थितियों ने योगदान दिया?
- समस्या पहले क्यों नहीं दिखी? Alert, test या runbook में क्या कमी थी?
- क्या प्रतिक्रिया प्रभावी रही और क्या कठिन था?
- सुधार कार्य, प्रत्येक का owner, due date और completion evidence।

“मानवीय भूल” अंतिम उत्तर नहीं है। पूछें कि प्रक्रिया, interface, प्रशिक्षण, permission, समीक्षा या safeguard ने गलती को संभव/प्रभावी क्यों बनाया। सुधार कार्यों को बाद में बंद करने का प्रमाण भी आवश्यक है।

## 9. Reliability और संचालन के माप

| माप | अर्थ |
|---|---|
| Availability | सेवा उपलब्ध रहने का अनुपात |
| MTTD | समस्या शुरू होने से पहचान तक औसत समय |
| MTTA | alert से स्वीकार/जाँच शुरू होने तक समय |
| MTTR | परिभाषित recovery अवधि तक औसत समय; इसकी गणना-परिभाषा स्पष्ट रखें |
| Change failure rate | बदलावों में incident/rollback कराने वाले बदलावों का अनुपात |
| Error-budget burn | SLO का बजट किस गति से खर्च हो रहा है |
| Support resolution time | सहायता अनुरोध हल होने का समय |

एक metric अकेले पूरी गुणवत्ता नहीं बताता। उदाहरण के लिए MTTR कम हो लेकिन बार-बार incident हों तो प्रणाली स्थिर नहीं कही जा सकती। समय-सीमा, denominator और गणना-विधि लिखना जरूरी है।

## 10. Patch Management और Vulnerability Remediation

Patch management का अर्थ केवल “Update” बटन दबाना नहीं। NIST SP 800-40 Rev. 4 इसे patches/updates की पहचान, प्राथमिकता, प्राप्ति, स्थापना और स्थापना की पुष्टि वाली संगठनात्मक प्रक्रिया के रूप में रखता है।

व्यावहारिक क्रम:

1. **Inventory:** OS, runtime, library, container image, firmware और SaaS dependencies की सूची।
2. **Advisory review:** vendor bulletin, CVE, प्रभावित versions और उपलब्ध fix पढ़ना।
3. **Risk ranking:** CVSS को संदर्भ सहित देखें—क्या exploit सक्रिय है, सेवा इंटरनेट पर खुली है, डेटा कितना संवेदनशील है, exploit की उपलब्धता क्या है?
4. **Plan:** owner, deadline, maintenance window और rollback/recovery योजना।
5. **Test:** compatibility, automated tests, staging और आवश्यक manual checks।
6. **Deploy:** क्रमिक rollout या सीमित दायरे में patch।
7. **Verify:** version, service health, vulnerability scan/advisory status और application behavior की पुष्टि।
8. **Record:** evidence, अपवाद, residual risk और अगली समीक्षा तारीख।

Patch install का log मिलना अपने आप remediation पूरा होने का प्रमाण नहीं। प्रभावित version वास्तव में बदलना चाहिए, सेवा स्वस्थ रहनी चाहिए और vulnerability की स्थिति फिर जाँची जानी चाहिए। Emergency patch में जोखिम कम करने के लिए शीघ्र कार्रवाई आवश्यक हो सकती है, लेकिन परीक्षण, approval, recovery और बाद की समीक्षा का रिकॉर्ड फिर भी रखें।

CVSS severity उपयोगी संकेत है, पर अकेला निर्णय नहीं। सक्रिय exploitation, CISA KEV जैसी सूची, exposure, business impact और उपलब्ध mitigation भी देखें। जहाँ patch उपलब्ध नहीं, वहाँ अस्थायी नियंत्रण—जैसे service disable, network restriction या vulnerable feature बंद करना—और स्पष्ट risk acceptance आवश्यक हो सकती है।

## 11. Dependencies, SBOM और End-of-Life

किसी उत्पाद में केवल अपना code नहीं होता; libraries, operating system packages, base images, model runtimes और external APIs भी निर्भरता हैं।

- **Dependency inventory/SBOM:** कौन-सा component, कौन-सा version और कहाँ इस्तेमाल हो रहा है।
- **EOL/EOS:** vendor का समर्थन या security fixes समाप्त होने की तारीख।
- **Dependency update:** security और compatibility दोनों का परीक्षण।
- **Advisory monitoring:** नई vulnerability आने पर प्रभावित artifact खोजने की क्षमता।
- **Exception register:** यदि update रोका गया है तो कारण, owner, compensating control और समाप्ति तारीख।

GitHub Dependabot vulnerable dependencies के लिए security update pull requests बना सकता है; यह सुविधा स्वयं review, tests, merge approval या deployed environment की remediation की गारंटी नहीं देती।

## 12. Capacity, Performance और Cost Operations

Capacity management में CPU, memory, disk, database connections, queue depth, network, API rate limits और third-party quotas शामिल हैं। Saturation के लक्षण आने पर autoscaling हमेशा समाधान नहीं—database bottleneck, quota या लागत सीमा समस्या बनी रह सकती है।

उपयोगी अभ्यास:

- peak load और growth forecast का अनुमान।
- load/stress test और resource headroom।
- queue backlog तथा retry storm पर नियंत्रण।
- rate limit, timeout, circuit breaker और bounded retry।
- autoscaling limits और budget alerts।
- per-request/per-customer लागत का मापन, जहाँ उचित हो।

Reliability और cost का संतुलन चाहिए। असीमित retry या बिना सीमा scaling सेवा को और अस्थिर तथा महँगा बना सकती है।

## 13. Backup, Restore और Disaster Recovery

Backup तभी उपयोगी है जब उसे वापस restore किया जा सके। महत्वपूर्ण डेटा के लिए:

- backup frequency और retention तय करें।
- encryption तथा अलग access boundary रखें।
- immutable/offline copy पर विचार करें।
- database consistency और application files/configuration का संबंध समझें।
- नियमित restore drill करें।
- **RPO:** अधिकतम स्वीकार्य data loss की अवधि।
- **RTO:** सेवा बहाल करने का लक्ष्य समय।

Restore test में केवल “backup file मौजूद” नहीं, बल्कि application login, आवश्यक records, permissions और integrity भी जाँचें। Disaster recovery में dependency, DNS, secrets, keys, external providers और मानव निर्णय शामिल हैं।

## 14. Configuration, Access और Secrets

Configuration drift का अर्थ है कि वास्तविक environment स्वीकृत configuration से अलग हो गया। Infrastructure as Code, versioned configuration, review और drift detection इसे कम कर सकते हैं।

सुरक्षा के लिए least privilege, MFA, नियमित access review, अलग production credentials, secret rotation और audit trail रखें। Secrets को source code, public issue, logs या screenshots में न रखें। Emergency access का उपयोग दर्ज करें और बाद में उसकी समीक्षा करें।

## 15. Customer Support और Product Lifecycle

सहायता व्यवस्था में स्पष्ट support channel, ticket ID, severity, expected response window, known-issues page और escalation प्रक्रिया होनी चाहिए। ग्राहक को केवल पुष्ट स्थिति दें; अनुमानित समाधान-समय को गारंटी की तरह न लिखें।

उत्पाद जीवन-चक्र में तीन विकल्प हैं:

- **Maintain:** सुरक्षा, compatibility और support जारी रखना।
- **Deprecate:** उपयोगकर्ताओं को समय रहते सूचना देकर replacement की ओर ले जाना।
- **Retire:** सेवा बंद करने की तारीख, data export, deletion, retention, refund/contract obligations और अंतिम support सीमा स्पष्ट करना।

किसी उत्पाद को चुपचाप बंद करना या डेटा तक पहुँच अचानक रोकना ग्राहक और कानूनी जोखिम पैदा कर सकता है।

## 16. AI Agent के लिए Production Operations

AI Agent की reliability केवल API uptime नहीं है। संचालन में इन बातों को भी मापें:

- model/provider/version और prompt/template version।
- evaluation set पर regression और quality drift।
- hallucination या policy failure के संकेत; मानव समीक्षा और escalation।
- tool-call success, timeout, permission denial और unintended action।
- latency, token usage और प्रति task लागत।
- retrieval freshness, index update और source citation quality।
- model/provider बदलाव के बाद shadow/canary evaluation।
- fallback model या safe mode की सीमा।
- data drift, privacy leakage और sensitive output की जाँच।

Prompt या model बदलना भी release/change है। पहले से परिभाषित evaluation के बिना “नया मॉडल बेहतर है” निष्कर्ष न निकालें। जोखिमपूर्ण कार्रवाई पर human approval और सीमित tool permissions रखें।

## 17. संचालन Dashboard और नियमित समीक्षा

एक उपयोगी dashboard में कम-से-कम सेवा-वार availability/SLI, latency percentiles, traffic, errors, saturation, active incidents, SLO/error budget, patch backlog, dependency advisories, backup/restore status, support backlog और operating cost दिख सकते हैं।

**दैनिक समीक्षा**
- क्या user-facing service और प्रमुख journeys काम कर रही हैं?
- नए critical alerts, incidents या security advisories?
- Backup job सफल हुआ? केवल job status नहीं, restore evidence कब जाँचा?
- कोई बढ़ता queue, खर्च या capacity risk?

**साप्ताहिक समीक्षा**
- incident trends और खुले postmortem actions।
- patch/dependency backlog और overdue exceptions।
- support tickets, repeated complaints और known issues।
- SLO/error-budget trend और recent changes।

**मासिक/त्रैमासिक समीक्षा**
- restore/disaster recovery drill।
- access और secret review।
- capacity/cost forecast।
- EOL components और product retirement risk।
- alert/runbook/on-call अभ्यास तथा operational ownership।

यह checklist तभी प्रभावी है जब हर item का owner, समय, परिणाम और प्रमाण दर्ज हो।

## 18. व्यावहारिक उदाहरण: भुगतान सेवा धीमी हो गई

मान लें ग्राहक checkout पूरा नहीं कर पा रहे। Dashboard में checkout success गिरा, p95 latency बढ़ी और payment provider timeout बढ़े। Incident commander घटना घोषित करता है; technical lead trace से पता लगाता है कि अनुरोध बाहरी provider पर अटक रहे हैं। टीम सीमित retry, timeout और सुरक्षित fallback लागू करती है; communications lead ग्राहक स्थिति बताता है। सेवा लौटने पर failed/pending transactions reconcile किए जाते हैं। Postmortem में provider dependency, alert delay, retry amplification और सुधार कार्य दर्ज होते हैं।

यह केवल काल्पनिक उदाहरण है—किसी वास्तविक SRI payment system या incident का वर्णन नहीं।

## 19. प्रमाण और दावों की सीमा

किसी उत्पाद को “operationally ready” कहने से पहले कम-से-कम service inventory, owner, SLI/SLO, alert test, runbook, incident record, patch evidence, dependency inventory, backup restore test, access review, support process और recovery exercise के वास्तविक प्रमाण चाहिए।

इस लेख और इसके SVG का GitHub पर होना यह सिद्ध नहीं करता कि SRI के पास वास्तविक observability stack, uptime, on-call coverage, incident response, patch compliance, vulnerability remediation, tested backups, disaster recovery, customer support या operational readiness मौजूद है। इनका दर्जा प्रमाण के आधार पर अलग-अलग **VERIFIED**, **NOT VERIFIED**, **ACCESS BLOCKED** या **NOT YET MEASURABLE** होना चाहिए। यह नया शैक्षिक लेख है, किसी पुराने भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं है।

## संदर्भ

1. Google SRE, [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) और [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)।
2. OpenTelemetry, [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/) और [Signals](https://opentelemetry.io/docs/concepts/signals/)।
3. Prometheus, [Alerting practices](https://prometheus.io/docs/practices/alerting/), [Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) और [Alerting overview](https://prometheus.io/docs/alerting/latest/overview/)।
4. NIST, [SP 800-40 Rev. 4 — Guide to Enterprise Patch Management Planning](https://csrc.nist.gov/pubs/sp/800/40/r4/final)।
5. GitHub Docs, [Dependabot security updates](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-security-updates)।
