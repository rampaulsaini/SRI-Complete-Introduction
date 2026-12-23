# भाग 212 — AI Agent Data Backup, Disaster Recovery, Business Continuity एवं Resilience Engineering

![AI Agent Backup, Disaster Recovery और Business Continuity का प्रवाह-चित्र](../assets/diagrams/part-212-backup-disaster-recovery-business-continuity.svg)

## 1. Backup और Recovery का अर्थ

**Backup** डेटा, configuration या system state की अलग सुरक्षित प्रति है, जिसका उपयोग मूल सामग्री खोने, बिगड़ने या अनुपलब्ध होने पर किया जा सकता है।

**Recovery** वह प्रक्रिया है जिसमें backup या अन्य recovery source से डेटा, application और सेवा को उपयोग योग्य स्थिति में वापस लाया जाता है।

**Disaster Recovery (DR)** किसी गंभीर व्यवधान के बाद महत्वपूर्ण IT systems, डेटा और सेवाओं को पुनर्स्थापित करने की योजना और तकनीकी क्षमता है।

**Business Continuity (BC)** का दायरा व्यापक है। इसका उद्देश्य व्यवधान के दौरान भी आवश्यक व्यावसायिक कार्य जारी रखना या स्वीकार्य स्तर पर चलाना है। इसमें लोग, प्रक्रियाएँ, संचार, वैकल्पिक संचालन, आपूर्तिकर्ता और IT शामिल हैं।

**Resilience Engineering** ऐसी प्रणालियाँ और संचालन तैयार करने का अनुशासन है जो विफलता को सह सकें, प्रभाव सीमित रखें, शीघ्र पुनर्प्राप्त हों और अनुभव से बेहतर बनें।

साधारण शब्दों में: Backup प्रति बनाता है; Recovery उसे वापस लाती है; DR गंभीर तकनीकी विफलता से IT बहाल करता है; BC आवश्यक काम जारी रखता है; Resilience पूरे तंत्र को व्यवधान के सामने सक्षम बनाती है।

## 2. Backup होने और Recovery सफल होने में अंतर

Backup job का “Success” दिखना यह सिद्ध नहीं करता कि वास्तविक recovery संभव है। कारण हो सकते हैं:

- प्रति अधूरी, corrupt या unreadable हो।
- encryption key उपलब्ध न हो।
- restore credentials या provider account तक पहुँच न हो।
- database backup के साथ आवश्यक WAL/transaction logs न हों।
- application version और database schema में असंगति हो।
- DNS, secrets, certificates, network routes या identity services उपलब्ध न हों।
- backup उसी खाते या environment में हो जिसे हमलावर ने प्रभावित किया।
- restore के बाद data integrity या business workflow जाँचा न गया हो।

इसलिए दो अलग प्रमाण रखें: **Backup Evidence** (प्रति बनी और सुरक्षित है) और **Restore Evidence** (प्रति से उपयोग योग्य सेवा वापस आई)।

## 3. Business Impact Analysis (BIA)

**Business Impact Analysis** यह समझने की प्रक्रिया है कि कौन-सी सेवा बंद होने पर कितना प्रभाव पड़ेगा और कौन-सी क्षमता पहले वापस चाहिए।

प्रत्येक सेवा के लिए पहचानें:

- सेवा का नाम और उद्देश्य।
- उपयोगकर्ता और निर्भर विभाग।
- बंद होने का वित्तीय, कानूनी, सुरक्षा और प्रतिष्ठा प्रभाव।
- अधिकतम सहनीय व्यवधान।
- आवश्यक डेटा और dependencies।
- न्यूनतम स्वीकार्य सेवा स्तर।
- पुनर्प्राप्ति क्रम और जिम्मेदार व्यक्ति।
- वैकल्पिक manual प्रक्रिया।

सभी प्रणालियों को समान प्राथमिकता देना संसाधनों का गलत उपयोग है। भुगतान रिकॉर्ड, ग्राहक delivery, authentication, public information site और internal analytics की प्राथमिकताएँ अलग हो सकती हैं।

## 4. RTO, RPO और MTD

तीन मापदंड recovery की योजना को स्पष्ट करते हैं।

**RTO — Recovery Time Objective:** व्यवधान शुरू होने से सेवा को वापस उपलब्ध कराने तक का अधिकतम लक्ष्य समय।

**RPO — Recovery Point Objective:** व्यवधान से पहले का वह अधिकतम डेटा-अंतर जिसे संगठन सहन कर सकता है। यदि अंतिम सफल recovery point चार घंटे पुराना है, तो उस अवधि के बदलाव खो सकते हैं।

**MTD — Maximum Tolerable Downtime:** वह कुल अधिकतम अवधि जिसके बाद व्यावसायिक प्रभाव अस्वीकार्य हो जाता है।

उदाहरण केवल समझाने के लिए:

| मापदंड | उदाहरण लक्ष्य |
|---|---|
| RTO | 4 घंटे |
| RPO | 30 मिनट |
| MTD | 8 घंटे |

इन उदाहरणों का अर्थ यह नहीं कि हर संस्था को यही लक्ष्य चुनना चाहिए। लक्ष्य BIA, जोखिम, लागत और तकनीकी क्षमता से निर्धारित होते हैं। RTO में restore, configuration, validation और सेवा पुनः खोलने का समय भी गिनें।

NIST SP 800-34 Rev. 1 में contingency planning, recovery और RTO/RPO अवधारणाओं का मार्गदर्शन है। [NIST — SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)

## 5. Backup के प्रकार

### Full Backup
पूरे चयनित dataset की प्रति। Restore सरल हो सकता है, पर storage और समय अधिक लग सकता है।

### Incremental Backup
पिछले backup के बाद बदले हुए data की प्रति। Storage कम, पर restore chain लंबी हो सकती है।

### Differential Backup
अंतिम full backup के बाद हुए बदलावों की प्रति। Restore में full और नवीनतम differential की आवश्यकता हो सकती है।

### Snapshot
किसी समय का storage/database state point-in-time रूप में दर्शाता है। Snapshot को स्वतंत्र, अलग failure domain में सुरक्षित backup समझना आवश्यक नहीं; provider-specific व्यवहार जाँचें।

### Continuous / Point-in-Time Recovery (PITR)
Base backup के साथ transaction logs या लगातार capture की मदद से किसी समय-बिंदु तक लौटना। उपलब्ध समय-सीमा, log retention और restore प्रक्रिया की पुष्टि करें।

### Configuration और Infrastructure Backup
सिर्फ data नहीं—source code, infrastructure-as-code, schema migrations, deployment manifests, DNS records, policy definitions और आवश्यक configuration भी सुरक्षित रखें। Secrets को repository में plaintext में न रखें; सुरक्षित secrets manager और key recovery plan बनाएं।

## 6. 3-2-1 और अधिक मजबूत Backup विचार

एक सामान्य backup सिद्धांत **3-2-1** है:

- डेटा की कम-से-कम 3 प्रतियाँ।
- 2 अलग प्रकार के storage/media या failure domains।
- 1 प्रति अलग स्थान पर।

आधुनिक threat model में इसे मजबूत करने के लिए:
- कम-से-कम एक प्रति offline या logically isolated रखें।
- backup account को production account से अलग सुरक्षा दें।
- immutable retention जहाँ उचित हो, लागू करें।
- backup credentials को production credentials से अलग रखें।
- restore access और key custody का परीक्षण करें।

केवल अलग region पर्याप्त नहीं यदि दोनों खातों पर एक ही compromised administrator का नियंत्रण हो। अलग location, identity boundary, encryption और deletion permissions भी महत्वपूर्ण हैं।

CISA की StopRansomware guidance offline, encrypted backups और नियमित restore testing की सिफारिश करती है। [CISA — StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)

## 7. Backup में क्या-क्या शामिल होना चाहिए?

AI Agent platform में backup scope केवल database तक सीमित नहीं होना चाहिए। एक dependency inventory बनाएं:

1. Primary relational database और transaction logs।
2. Object storage में user files, documents और generated artifacts।
3. Vector database, embeddings और index metadata—या पुनर्निर्माण के स्पष्ट स्रोत।
4. Agent configuration, prompts, workflow definitions और tool schemas।
5. Source code, build artifacts और versioned deployment manifests।
6. Authentication configuration, identity provider metadata और recovery administrators।
7. Encryption keys की सुरक्षित recovery व्यवस्था—key को backup data के साथ असुरक्षित रूप से न रखें।
8. DNS, certificates, network rules और service endpoints।
9. Audit logs, incident records और आवश्यक operational metadata।
10. Model/version references, evaluation datasets और approved model configuration।

हर वस्तु के लिए यह तय करें कि उसे backup करना है, पुनर्निर्मित करना है, provider से restore करना है या वह अस्थायी है। पुनर्निर्माण योग्य होने का दावा तभी करें जब build/test प्रक्रिया वास्तव में चलाकर देखी गई हो।

## 8. Database Recovery की विशेषताएँ

Database restore में केवल dump file पर्याप्त नहीं हो सकती। देखें:

- full backup और incremental/differential chain।
- transaction log/WAL continuity।
- consistency point और transaction boundaries।
- schema और migration version।
- extensions, roles और permissions।
- encoding, collation और database settings।
- point-in-time recovery window।
- restored data का row counts, constraints और application-level validation।

Restore को पहले isolated environment में करें। Production database पर परीक्षण के नाम पर restore न चलाएँ। Recovery के बाद application की read/write क्षमता, प्रमुख queries और महत्वपूर्ण business transactions जाँचें।

## 9. AI Agent और RAG सिस्टम की Recovery

AI Agent में सेवा बहाल करने के लिए कई परतें साथ काम करती हैं:

- Model endpoint या provider उपलब्ध हो।
- Agent orchestration और tool calling configuration सही हो।
- Credentials सुरक्षित रूप से उपलब्ध हों।
- Knowledge base source documents मौजूद हों।
- Embedding model और vector index version ज्ञात हों।
- Retrieval pipeline और permissions सही हों।
- Prompt, guardrails और policy version मिलें।
- Conversation/session state की recovery नीति स्पष्ट हो।

कुछ चीजें backup से लौटाई जा सकती हैं; कुछ को source से फिर बनाया जा सकता है। उदाहरण: vector index को मूल documents, chunking version और embedding model से पुनर्निर्मित किया जा सकता है—लेकिन यह तभी विश्वसनीय है जब वे सभी inputs और versions सुरक्षित हों।

Recovery के बाद केवल “agent responds” जाँचना पर्याप्त नहीं। गलत tenant का दस्तावेज़ तो नहीं दिख रहा, citations सही हैं, permissions लागू हैं, tool calls सुरक्षित हैं और पुराने deleted data का पुनःप्रवेश तो नहीं हुआ—यह भी जाँचें।

## 10. Disaster Recovery Strategies

AWS के आधिकारिक मार्गदर्शन में सामान्यतः चार रणनीतियाँ बताई गई हैं। लागत और संचालन जटिलता आम तौर पर नीचे की ओर बढ़ती है; वास्तविक RTO/RPO architecture और परीक्षण पर निर्भर है।

| रणनीति | सरल अर्थ | सामान्य trade-off |
|---|---|---|
| Backup and Restore | आपदा के बाद प्रति से environment बनाना | कम लागत, recovery धीमी हो सकती है |
| Pilot Light | मुख्य data/core components तैयार, बाकी आवश्यकता पर शुरू | मध्यम लागत और recovery समय |
| Warm Standby | छोटा लेकिन चलता हुआ recovery environment | तेज recovery, अधिक खर्च |
| Multi-site Active/Active | कई स्थानों पर साथ में सेवा चलाना | बहुत तेज failover, उच्च लागत/जटिलता |

इन रणनीतियों को केवल नाम से नहीं चुनें। AWS भी DR रणनीति को RTO/RPO लक्ष्यों से जोड़ता है और नियमित परीक्षण पर जोर देता है। [AWS — Disaster Recovery Options](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) · [AWS — Define Recovery Objectives](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/business-continuity-plan-bcp.html)

## 11. Failover और Failback

**Failover** में primary service विफल होने पर traffic या workload को recovery environment की ओर ले जाया जाता है।

**Failback** में प्राथमिक environment ठीक होने पर सेवा को नियंत्रित ढंग से वापस वहाँ ले जाया जाता है।

दोनों के लिए:
- निर्णय लेने का अधिकार और activation criteria स्पष्ट हों।
- DNS/cache propagation समय का अनुमान हो।
- data replication lag जाँचा जाए।
- split-brain से बचें—दोनों sites एक ही समय पर विरोधी writes न स्वीकारें।
- recovery site पर secrets, access policies और capacity जाँची जाए।
- failback से पहले data reconciliation और backup लें।
- ग्राहक/कर्मचारी संचार और status updates तैयार हों।

स्वचालित failover हमेशा सुरक्षित नहीं। गलत health check या network partition false failover करा सकता है। संवेदनशील प्रणालियों में मानव approval और स्पष्ट fencing controls आवश्यक हो सकते हैं।

## 12. Business Continuity Plan (BCP)

BCP में तकनीकी recovery से आगे की व्यवस्था शामिल है:

- कौन-सी सेवाएँ पहले जारी रहेंगी?
- कर्मचारी और जिम्मेदार लोग कैसे संपर्क करेंगे?
- यदि मुख्य कार्यालय/नेटवर्क बंद हो तो वैकल्पिक काम कैसे होगा?
- ग्राहक को स्थिति कौन बताएगा?
- suppliers या cloud provider unavailable हों तो विकल्प क्या हैं?
- manual workarounds कितनी देर तक सुरक्षित हैं?
- भुगतान, customer support और delivery की प्राथमिकता क्या होगी?
- कब normal operations घोषित किए जाएँगे?

Manual workaround के लिए भी data protection, approval और reconciliation आवश्यक है। अस्थायी spreadsheet या offline register बाद में authoritative records में नियंत्रित तरीके से वापस मिलाए जाएँ।

## 13. Incident के समय Recovery Runbook

एक उपयोगी runbook क्रमबद्ध और स्पष्ट होना चाहिए:

1. **Detect:** outage/security incident का संकेत और प्रभावित सेवाएँ पहचानें।
2. **Declare:** incident commander/authorized owner तय करे कि DR activate करना है या नहीं।
3. **Contain:** compromised account, network या workload को अलग करें।
4. **Assess:** data integrity, backup integrity और संभावित attacker persistence जाँचें।
5. **Select recovery point:** सबसे नया भरोसेमंद, साफ recovery point चुनें—सिर्फ सबसे नया नहीं।
6. **Prepare clean environment:** सुरक्षित credentials, patched systems और isolated network।
7. **Restore:** database, files, configuration और dependencies क्रम से लौटाएँ।
8. **Validate:** security, data consistency और business workflows जाँचें।
9. **Resume:** अधिकृत व्यक्ति सेवा को चरणबद्ध खोलें।
10. **Monitor:** errors, access anomalies, latency और data drift देखें।
11. **Reconcile:** recovery अवधि में हुए वैध transactions का मिलान करें।
12. **Learn:** incident review, root cause और सुधार कार्य दर्ज करें।

यदि ransomware का संदेह है, तो संक्रमित environment में सीधे backup restore करना पुनः संक्रमण का जोखिम पैदा कर सकता है। पहले containment और clean recovery environment सुनिश्चित करें।

## 14. Restore Testing और DR Exercises

Backup का प्रमाण तभी मजबूत होता है जब restore का परीक्षण किया गया हो।

परीक्षण के प्रकार:
- **File-level restore:** चुनी हुई file वापस लाना।
- **Database restore:** अलग environment में DB restore और integrity checks।
- **Application recovery:** application, configuration और dependencies के साथ सेवा चालू करना।
- **Tabletop exercise:** टीम काल्पनिक incident पर निर्णय और संचार का अभ्यास करती है।
- **Partial failover drill:** सीमित workload को recovery environment में ले जाना।
- **Full DR exercise:** स्वीकृत योजना के अनुसार पूरे critical workflow की recovery।

हर परीक्षण में लिखें:
- तारीख और test ID।
- scope और environment।
- चुना recovery point।
- start/end timestamps।
- वास्तविक RTO और RPO।
- validation results।
- failed steps और blockers।
- data loss या mismatch।
- सुधार कार्य, owner और due date।
- reviewer और evidence location।

परीक्षण को वास्तविक उपयोगकर्ता डेटा या production traffic पर चलाने से पहले जोखिम, अनुमति और rollback योजना आवश्यक है।

## 15. Resilience: Backup से आगे

Resilience केवल disaster के बाद restore करना नहीं। इसमें विफलता की संभावना और प्रभाव कम करने के उपाय भी हैं:

- single point of failure कम करना।
- health monitoring और alerting।
- dependency timeout, retry और circuit breaker।
- queue-based buffering और idempotent processing।
- rate limiting और graceful degradation।
- capacity planning और autoscaling।
- multi-zone deployment जहाँ आवश्यकता हो।
- secure configuration और least privilege।
- tested rollback और deployment recovery।
- supplier/provider dependency mapping।

उदाहरण: यदि AI model provider अस्थायी रूप से unavailable हो, तो system उपयोगकर्ता को स्पष्ट unavailable status दे सकता है, queued task सुरक्षित रख सकता है या स्वीकृत fallback model पर जा सकता है। लेकिन fallback में privacy, quality, cost और permission समान हैं—यह मान लेना गलत है; अलग परीक्षण आवश्यक है।

## 16. Backup Security और Ransomware Protection

Backup attacker के लिए मूल्यवान लक्ष्य है। इसलिए:

- encryption at rest और in transit।
- अलग backup identity/account।
- MFA और least privilege।
- immutable retention जहाँ उपयुक्त हो।
- offline या isolated copies।
- backup deletion पर alert।
- key recovery का नियंत्रित अभ्यास।
- backup software और agents का patching।
- restore environment की malware scanning।
- access logs और periodic access review।

CISA विशेष रूप से offline encrypted backups और नियमित उपलब्धता/अखंडता परीक्षण पर जोर देता है। [CISA StopRansomware Guide](https://www.cisa.gov/sites/default/files/2025-03/StopRansomware-Guide%20508.pdf)

## 17. Recovery में डेटा की विश्वसनीयता

Recovery के बाद यह जाँचना आवश्यक है कि डेटा:
- सही समय-बिंदु का है।
- बीच के transactions के कारण inconsistent नहीं।
- duplicate या missing records से मुक्त है।
- सही tenant और user से संबंधित है।
- access permissions और retention rules का पालन करता है।
- deleted records को अनजाने में वापस नहीं लाता।
- audit trail और sequence numbers में gap नहीं छोड़ता।

Recovery सफल होने के बाद भी कुछ transactions manually reconcile करने पड़ सकते हैं। “Server चालू” होना “व्यवसाय सामान्य” होने के समान नहीं है।

## 18. RACI और जिम्मेदारी

| भूमिका | मुख्य जिम्मेदारी |
|---|---|
| Business Owner | सेवा प्राथमिकता, MTD और स्वीकार्य प्रभाव |
| System Owner | architecture, RTO/RPO और recovery plan |
| Database/Platform Team | backup, restore और integrity |
| Security Lead | containment, clean recovery और access |
| Incident Commander | DR activation और समन्वय |
| Communications Owner | उपयोगकर्ता/ग्राहक स्थिति-संदेश |
| Independent Reviewer | परीक्षण प्रमाण और सुधारों की समीक्षा |

छोटी टीम में एक व्यक्ति कई भूमिकाएँ निभा सकता है, लेकिन approval और verification को जहाँ संभव हो अलग रखना बेहतर है।

## 19. व्यावहारिक Backup एवं Recovery Checklist

- [ ] Critical services और dependencies की inventory।
- [ ] BIA और recovery priority दर्ज।
- [ ] प्रत्येक सेवा का RTO, RPO और MTD स्वीकृत।
- [ ] Database, object storage, code और configuration scope स्पष्ट।
- [ ] Backup frequency और retention नीति दर्ज।
- [ ] Offline/isolated copy और अलग credentials।
- [ ] Encryption keys की recovery प्रक्रिया सुरक्षित।
- [ ] Backup success/failure monitoring।
- [ ] नियमित file, database और application restore tests।
- [ ] DR runbook, contacts और escalation path।
- [ ] Clean recovery environment और incident containment।
- [ ] Failover/failback में split-brain नियंत्रण।
- [ ] AI/RAG source, index और model version mapping।
- [ ] Restore के बाद security और business validation।
- [ ] Test evidence, actual RTO/RPO और remediation log।
- [ ] BCP के manual विकल्प और customer communication।
- [ ] समय-समय पर plan review और अभ्यास।

## 20. SRI के संदर्भ में प्रमाण-सीमा

यह भाग backup, DR, BCP और resilience engineering का शैक्षिक ढाँचा है। इससे यह सिद्ध नहीं होता कि SRI की किसी website, GitHub repository, database, Neon/Render service, storage bucket या AI workflow का backup चालू है, backup सफल है, restore परीक्षण हुआ है या कोई DR environment तैयार है।

किसी वास्तविक SRI system के लिए प्रमाण हेतु कम-से-कम यह देखना होगा: provider backup configuration, retention settings, backup job history, access boundary, encryption/key recovery, अलग failure-domain copy, restore test report, actual RTO/RPO और business workflow validation। प्रमाण न हो तो स्थिति **NOT VERIFIED** या **NOT YET MEASURABLE** रहेगी।

यह शैक्षिक लेख production deployment, customer service availability, certification, compliance या वास्तविक आय का प्रमाण नहीं है।

## 21. निष्कर्ष

विश्वसनीय प्रणाली वह नहीं जिसमें कभी विफलता न हो; विश्वसनीय प्रणाली वह है जो विफलता को पहचान सके, प्रभाव सीमित करे, साफ और सत्यापित recovery point से वापस आए और अपने अनुभव से बेहतर बने। Backup तभी उपयोगी है जब restore संभव हो; DR तभी सफल है जब व्यवसाय की आवश्यक सेवा सुरक्षित रूप से लौटे; और resilience तभी वास्तविक है जब उसका परीक्षण प्रमाण उपलब्ध हो।

## आधिकारिक संदर्भ

1. [NIST SP 800-34 Rev. 1 — Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
2. [CISA — StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
3. [CISA — StopRansomware Guide PDF (2025)](https://www.cisa.gov/sites/default/files/2025-03/StopRansomware-Guide%20508.pdf)
4. [AWS — Disaster Recovery Options in the Cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
5. [AWS — Business Continuity Plan and Recovery Objectives](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/business-continuity-plan-bcp.html)
6. [AWS Well-Architected — Disaster Recovery Planning](https://wa.aws.amazon.com/wellarchitected/2020-07-02T19-33-23/wat.question.REL_13.en.html)
