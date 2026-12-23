# भाग 214 — Vulnerability Management, Threat Intelligence एवं Continuous Security Assessment

![कमजोरी प्रबंधन का जीवनचक्र](../assets/diagrams/part-214-vulnerability-management-threat-intelligence-continuous-assessment.svg)

## 1. परिचय

किसी डिजिटल सिस्टम की सुरक्षा केवल एक बार जाँच करने या antivirus लगाने से सुनिश्चित नहीं होती। सॉफ्टवेयर, operating system, libraries, cloud settings और AI components में समय के साथ नई कमजोरियाँ सामने आती हैं। इसलिए संगठन को लगातार यह जानना पड़ता है कि कौन-सी संपत्ति कहाँ है, कौन-सी कमजोरी उस पर लागू होती है, उसका वास्तविक जोखिम कितना है और उसे ठीक करने का प्रमाण क्या है।

**Vulnerability Management** (कमजोरी प्रबंधन) कमजोरियों की पहचान, पुष्टि, प्राथमिकता, सुधार और पुनःजाँच की निरंतर प्रक्रिया है। **Threat Intelligence** (खतरा-सूचना) संभावित हमलावरों, उनके तरीकों और सक्रिय खतरों के बारे में संदर्भयुक्त जानकारी देती है। **Continuous Security Assessment** (निरंतर सुरक्षा मूल्यांकन) यह जाँचता है कि सुरक्षा नियंत्रण समय के साथ काम कर रहे हैं या नहीं।

NIST SP 800-40 Rev. 4 patch management को पहचानने, प्राथमिकता देने, patch प्राप्त करने, स्थापित करने और स्थापना सत्यापित करने की संगठन-व्यापी प्रक्रिया बताता है। NIST SP 800-53 के RA-5, SI-2 और CA-7 जैसे नियंत्रण vulnerability monitoring, flaw remediation और निरंतर निगरानी के लिए उपयोगी संदर्भ देते हैं। [NIST SP 800-40 Rev. 4](https://csrc.nist.gov/pubs/sp/800/40/r4/final) · [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)

## 2. आवश्यक शब्दों का अंतर

- **Vulnerability (कमजोरी):** software, hardware, configuration या प्रक्रिया में ऐसा दोष जिसका दुरुपयोग सुरक्षा को प्रभावित कर सकता है।
- **Threat (खतरा):** ऐसी परिस्थिति, घटना या विरोधी क्षमता जो किसी संपत्ति को नुकसान पहुँचा सकती है।
- **Risk (जोखिम):** किसी खतरे के कारण नुकसान होने की संभावना और उसके प्रभाव का संदर्भ सहित आकलन।
- **Exposure (उजागर होना):** कोई संपत्ति या सेवा ऐसे नेटवर्क, उपयोगकर्ता या परिस्थिति के संपर्क में होना जहाँ जोखिम उत्पन्न हो सकता है।
- **Exploit (दुरुपयोग तकनीक):** कमजोरी का लाभ उठाने वाला code, तरीका या प्रक्रिया।
- **Incident (सुरक्षा घटना):** ऐसी वास्तविक घटना जिसमें सुरक्षा, उपलब्धता, गोपनीयता या अखंडता प्रभावित हुई हो या प्रभावित होने का विश्वसनीय संकेत हो।

कमजोरी मिलना अपने आप यह साबित नहीं करता कि उसका दुरुपयोग हुआ है। इसी तरह, scan में कोई कमजोरी न मिलना यह साबित नहीं करता कि सिस्टम पूरी तरह सुरक्षित है।

## 3. संपत्तियों और attack surface की सूची

जो संपत्ति सूची में नहीं है, उसकी सुरक्षा जाँचना कठिन है। एक उपयोगी inventory में यह जानकारी होनी चाहिए:

1. संपत्ति का नाम, मालिक और जिम्मेदार टीम।
2. सेवा का उद्देश्य, business criticality और data classification।
3. hostname, domain, IP, cloud account/project और environment।
4. operating system, application, firmware और version।
5. सीधे तथा अप्रत्यक्ष software dependencies।
6. Internet exposure, authentication boundary और privileged access।
7. vendor/support स्थिति, end-of-life तिथि और backup/restore निर्भरता।
8. अंतिम inventory update और evidence source।

**Attack surface** में Internet-facing endpoints, APIs, admin panels, identity providers, remote access, storage buckets, network paths, build systems, CI/CD runners, third-party services और human workflows शामिल हो सकते हैं।

Software Bill of Materials (SBOM) किसी software product में शामिल components और dependencies की सूची देता है। SBOM उपयोगी है, लेकिन अकेले यह साबित नहीं करता कि component सुरक्षित है या सूची पूर्ण है। Version, package source, build provenance और runtime में वास्तव में उपयोग हो रहे component की पुष्टि भी आवश्यक है।

## 4. कमजोरियाँ कहाँ से मिलती हैं?

- authenticated और unauthenticated vulnerability scans;
- vendor security advisories और operating-system/package bulletins;
- source-code review, static analysis और software composition analysis;
- authorized penetration tests और configuration assessments;
- cloud security posture तथा infrastructure-as-code review;
- container image और base-image scanning;
- bug bounty या जिम्मेदार vulnerability disclosure reports;
- logs, incident investigations और threat-intelligence alerts;
- model, plugin, AI framework तथा vector database dependencies के advisories।

Scanner का परिणाम अंतिम सत्य नहीं है। हर finding को प्रभावित asset, software version, configuration और लागू होने की शर्तों से मिलाकर सत्यापित करना चाहिए।

## 5. CVE, CVSS, KEV और EPSS

**CVE** सार्वजनिक रूप से पहचानी गई vulnerability के लिए एक मानकीकृत पहचान संख्या है। CVE ID समस्या की पहचान करता है; वह अपने आप यह नहीं बताता कि आपके सिस्टम पर जोखिम कितना है।

**CVSS v4.0** तकनीकी गंभीरता को साझा भाषा में व्यक्त करने का framework है। इसमें Base, Threat, Environmental और Supplemental metric groups हैं। केवल Base score को स्थानीय जोखिम का पूरा माप न समझें। FIRST का specification score के साथ vector string देने की अपेक्षा करता है, ताकि गणना के आधार समझे जा सकें। [FIRST CVSS v4.0 Specification](https://www.first.org/cvss/specification-document)

**CISA KEV Catalog** उन कमजोरियों की सूची है जिनके वास्तविक दुनिया में दुरुपयोग के प्रमाण उपलब्ध हैं। KEV में होना remediation को प्राथमिकता देने का मजबूत संकेत है, लेकिन asset पर लागू होने और exposure की पुष्टि फिर भी करनी चाहिए। [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

**EPSS** किसी प्रकाशित CVE के अगले 30 दिनों में वास्तविक दुनिया में exploit होने की संभावना का अनुमान देता है। यह नुकसान की मात्रा या आपके environment का जोखिम नहीं बताता। FIRST स्पष्ट करता है कि EPSS को CVSS से गुणा करके risk score बनाना उचित नहीं है। KEV ऐतिहासिक पुष्टि का संकेत है; EPSS संभावित निकट-भविष्य का अनुमान है। दोनों अलग प्रश्नों का उत्तर देते हैं। [FIRST EPSS FAQ](https://www.first.org/epss/faq) · [Using EPSS](https://www.first.org/epss/using-epss)

### जोखिम प्राथमिकता के मुख्य प्रश्न

- क्या प्रभावित version वास्तव में मौजूद है?
- क्या component सक्रिय है और attacker तक पहुँच योग्य है?
- क्या कमजोरी के लिए authentication या विशेष परिस्थिति चाहिए?
- क्या KEV में सूचीबद्ध है या exploit code उपलब्ध है?
- क्या संपत्ति संवेदनशील data या महत्वपूर्ण सेवाएँ संभालती है?
- क्या network segmentation, access restriction या अन्य compensating control जोखिम घटाते हैं?
- सुधार करने से outage या data corruption का नया जोखिम तो नहीं बनेगा?

इसलिए **severity ≠ risk**। समान CVSS score वाली दो कमजोरियों का वास्तविक जोखिम अलग हो सकता है।

## 6. जोखिम-आधारित remediation और समय-सीमा

संगठन अपनी क्षमता, कानूनी दायित्व, सेवा-महत्त्व और जोखिम-सहनशीलता के अनुसार remediation policy निर्धारित करता है। सभी संस्थाओं के लिए एक ही समय-सीमा लागू नहीं होती।

एक उदाहरणात्मक वर्गीकरण:

| प्राथमिकता | सामान्य संकेत | अपेक्षित प्रबंधन |
|---|---|---|
| आपातकालीन | सक्रिय दुरुपयोग, Internet-facing critical asset, गंभीर प्रभाव | तत्काल owner escalation, अस्थायी containment और शीघ्र सुरक्षित सुधार |
| उच्च | गंभीर कमजोरी, reachable asset या संवेदनशील data | निर्धारित छोटी remediation अवधि और नियमित निगरानी |
| मध्यम | सीमित exposure या नियंत्रित परिस्थितियाँ | नियोजित release में सुधार और सत्यापन |
| निम्न | कम प्रभाव, कठिन शोषण या मजबूत नियंत्रण | backlog, समयबद्ध समीक्षा और निगरानी |

यह उदाहरण policy नहीं है। वास्तविक संगठन को स्पष्ट SLA, clock-start नियम, exception approval और escalation path लिखित रूप में तय करने चाहिए। SLA का अर्थ केवल ticket बंद करना नहीं; सुधार के बाद verification भी आवश्यक है।

## 7. Patch Management का पूरा चक्र

NIST SP 800-40 Rev. 4 patch management को preventive maintenance के रूप में देखता है। सामान्य प्रक्रिया:

1. **Intake:** advisory, CVE या scan finding प्राप्त करें।
2. **Applicability:** asset, version और प्रभावित configuration की पुष्टि करें।
3. **Prioritization:** exploitability, exposure, impact और business criticality देखें।
4. **Acquire:** vendor या trusted source से patch लें; authenticity और signature जाँचें।
5. **Test:** staging या test environment में compatibility, security और side effects जाँचें।
6. **Approve:** change owner और आवश्यक approver से अनुमति लें।
7. **Deploy:** maintenance window या चरणबद्ध rollout में लागू करें।
8. **Verify:** installed version, configuration और vulnerability rescan से परिणाम जाँचें।
9. **Rollback/Recover:** failure पर पूर्व-निर्धारित recovery प्रक्रिया अपनाएँ।
10. **Close:** evidence, timestamps, affected assets और residual risk दर्ज करें।

### Emergency और planned patch

सक्रिय दुरुपयोग या अत्यधिक जोखिम पर emergency change आवश्यक हो सकता है। फिर भी जहाँ संभव हो, सुरक्षित परीक्षण, backup, rollback योजना और accountable approval रखें। सामान्य patch को पहले सीमित canary group पर लागू करके परिणाम देखें; फिर क्रमशः व्यापक deployment करें।

Patch उपलब्ध न हो तो exposure घटाएँ—जैसे vulnerable service बंद करना, access सीमित करना, network segmentation या WAF rule लगाना। इसे स्थायी सुधार न मानें; compensating control का owner, evidence और expiry/review date दर्ज करें।

## 8. किन परतों की जाँच करें?

Vulnerability management केवल laptop या server updates तक सीमित नहीं है:

- operating systems, firmware और network appliances;
- application frameworks, package managers और libraries;
- containers, base images, orchestration platforms;
- APIs, web servers, databases और message brokers;
- cloud IAM, storage permissions, network rules और managed services;
- infrastructure-as-code, CI/CD pipeline और build runners;
- secrets management, signing keys और artifact repositories;
- AI model runtimes, inference servers और model-serving dependencies;
- RAG ingestion, vector database, connectors और document parsers;
- agent tools, tool schemas, plugins और permission policies।

AI मॉडल का version बदलना, dependency drift या tool permission का अनपेक्षित विस्तार भी सुरक्षा पुनर्मूल्यांकन की वजह हो सकता है।

## 9. Software supply chain और SBOM

Software supply chain में source code, libraries, build tools, CI/CD, artifact registry, signing, vendor और deployment शामिल हैं। जोखिम घटाने के लिए:

- dependencies को जहाँ उचित हो version/hash से pin करें;
- trusted repositories और package namespaces का उपयोग करें;
- lockfiles तथा SBOM को release के साथ सुरक्षित रखें;
- signatures और provenance attestations सत्यापित करें;
- build credentials को सीमित और अल्पकालिक रखें;
- secrets को source code और logs में न रखें;
- dependency updates को परीक्षण के साथ लागू करें;
- abandoned या unsupported packages के लिए replacement plan बनाएँ।

SBOM एक inventory है, सुरक्षा प्रमाणपत्र नहीं। गलत, पुरानी या अधूरी SBOM से झूठा भरोसा पैदा हो सकता है।

## 10. Threat Intelligence का जीवनचक्र

Threat intelligence केवल IOC की सूची नहीं है। इसे निर्णय में बदलना होता है:

1. **Direction:** कौन-से assets, sectors और threats महत्त्वपूर्ण हैं?
2. **Collection:** advisories, KEV, vendor reports, trusted feeds और internal telemetry जुटाएँ।
3. **Processing:** duplicate हटाएँ, format normalize करें और source quality जाँचें।
4. **Analysis:** context, confidence, relevance, timeframe और संभावित प्रभाव समझें।
5. **Dissemination:** सही सूचना सही owner तक actionable रूप में पहुँचाएँ।
6. **Feedback:** कार्रवाई का परिणाम और intelligence की उपयोगिता मापें।

**IOC (Indicator of Compromise)** जैसे malicious domain, hash या IP किसी गतिविधि का संकेत हो सकते हैं। **TTP (Tactics, Techniques and Procedures)** हमलावर के उद्देश्य और काम करने के तरीके बताते हैं। IOC जल्दी बदल सकते हैं; TTP अक्सर व्यापक व्यवहार समझने में मदद करते हैं।

किसी feed में IP दिखने मात्र से उसे बिना संदर्भ block न करें। साझा hosting, CDN या वैध सेवा भी false positive बन सकती है। स्रोत, समय, confidence, observed context और business impact जाँचें।

## 11. Continuous Security Assessment

निरंतर मूल्यांकन का अर्थ हर क्षण intrusive scan चलाना नहीं है। इसका अर्थ है जोखिम के अनुरूप नियमित और घटना-आधारित जाँच:

- authenticated vulnerability scans;
- cloud configuration और IAM review;
- asset तथा dependency inventory reconciliation;
- configuration drift detection;
- endpoint, network, application और identity logs;
- runtime alerts और suspicious behavior analysis;
- exposed attack paths और privilege relationships की समीक्षा;
- patch verification और exception expiry review;
- authorized penetration testing;
- tabletop exercises और incident response drills।

Scan frequency संपत्ति की criticality, बदलाव की गति, exposure और संगठन की monitoring strategy से तय होनी चाहिए। उत्पादन प्रणाली पर परीक्षण से पहले scope, अनुमति, समय और संभावित प्रभाव स्पष्ट हों।

## 12. False positives और remediation evidence

हर finding का जीवनचक्र रिकॉर्ड होना चाहिए:

- unique finding ID और CVE (यदि उपलब्ध);
- asset ID, owner और प्रभावित version;
- scanner/tool, scan date और detection evidence;
- applicability का निष्कर्ष और validation method;
- CVSS vector, KEV/EPSS signal और स्थानीय risk rationale;
- priority, due date और assigned owner;
- patch/change reference और approval;
- before/after version या configuration;
- rescan/test result और closure approver;
- exception का कारण, approver, expiry और review date।

यदि finding false positive है, तो केवल status बदलना पर्याप्त नहीं। ऐसा तकनीकी प्रमाण रखें जिससे दूसरा reviewer निर्णय दोहरा सके। Risk acceptance स्थायी छूट नहीं है; उसकी समय-सीमा और पुनरीक्षण आवश्यक है।

## 13. AI Agent के लिए विशेष सुरक्षा जाँच

AI Agent में पारंपरिक software कमजोरियों के साथ व्यवहार-आधारित जोखिम भी होते हैं:

1. **Prompt injection:** बाहरी दस्तावेज़ या संदेश agent के निर्देशों को प्रभावित कर सकते हैं।
2. **Tool authorization:** agent को केवल आवश्यक tool और न्यूनतम अधिकार मिलें।
3. **Tenant isolation:** एक ग्राहक का data दूसरे ग्राहक को उपलब्ध न हो।
4. **Data leakage:** prompt, logs, retrieval results और outputs में संवेदनशील data की जाँच करें।
5. **RAG poisoning:** ज्ञान-स्रोत में दुर्भावनापूर्ण या गलत सामग्री आने पर detection और provenance जाँचें।
6. **Model/dependency drift:** model, tokenizer, framework और package versions track करें।
7. **Output/action validation:** बाहरी कार्रवाई से पहले schema, policy और आवश्यक human approval लागू करें।
8. **Secrets and identity:** API keys, service accounts और tokens का scope, storage और rotation जाँचें।

AI सुरक्षा परीक्षण में केवल “सही उत्तर आया” देखना पर्याप्त नहीं। unauthorized tool call, cross-tenant access, hidden instruction, data exfiltration और unsafe action के नकारात्मक परीक्षण भी करें।

## 14. मापन और रिपोर्ट

उपयोगी metrics:

- कुल ज्ञात assets बनाम scan-covered assets;
- KEV में मौजूद और वास्तव में प्रभावित assets;
- खुली कमजोरियों की आयु (remediation age);
- risk priority के अनुसार SLA compliance;
- patch deployment success और rollback rate;
- बार-बार मिलने वाली कमजोरियाँ;
- false-positive और re-opened finding दर;
- unsupported/end-of-life assets;
- expired exceptions और overdue risk acceptances;
- AI-specific security test pass/fail तथा unresolved findings।

केवल “कितनी कमजोरियाँ बंद हुईं” मापना भ्रामक हो सकता है। बेहतर माप यह है कि critical exposure कितना घटा, coverage कितनी विश्वसनीय है और सुधार सत्यापित हुआ या नहीं।

## 15. जिम्मेदारी का स्पष्ट विभाजन

| भूमिका | मुख्य उत्तरदायित्व |
|---|---|
| Asset owner | संपत्ति की जानकारी, criticality और remediation निर्णय |
| Security team | scan, triage, risk analysis और threat intelligence |
| Engineering/IT | patch, configuration change और technical evidence |
| Change approver | release risk, window और rollback review |
| Risk owner | residual risk और exception की स्वीकृति |
| Auditor/reviewer | evidence, policy और closure की स्वतंत्र समीक्षा |

छोटी टीम में एक व्यक्ति कई भूमिकाएँ निभा सकता है, लेकिन approval और verification का रिकॉर्ड अलग-अलग स्पष्ट रहना चाहिए।

## 16. व्यावहारिक कार्यप्रवाह का उदाहरण

मान लें किसी public API में प्रयुक्त library के लिए नई vulnerability advisory आती है:

1. advisory में प्रभावित package और version पढ़ें।
2. SBOM तथा package lockfile से पता करें कि API में वह version है या नहीं।
3. runtime और deployment inventory से पुष्टि करें कि component सक्रिय है या नहीं।
4. CVSS, KEV, EPSS और vendor guidance को संदर्भ के रूप में देखें।
5. API की Internet exposure, data sensitivity और संभावित प्रभाव का आकलन करें।
6. owner को finding दें और remediation deadline तय करें।
7. patch को staging में test करें; आवश्यक approval लें।
8. सुरक्षित rollout करें और version/health checks करें।
9. vulnerability scan या उपयुक्त test से सुधार सत्यापित करें।
10. evidence सुरक्षित करके finding बंद करें; यदि patch संभव नहीं तो सीमित compensating control और expiry वाला exception दर्ज करें।

## 17. त्वरित जाँच सूची

- [ ] क्या सभी महत्वपूर्ण assets और owners की सूची उपलब्ध है?
- [ ] क्या software versions और dependencies ज्ञात हैं?
- [ ] क्या scan coverage और scan credentials उपयुक्त हैं?
- [ ] क्या findings को manually/technically validate किया जाता है?
- [ ] क्या KEV और threat intelligence से प्राथमिकता सुधारी जाती है?
- [ ] क्या स्थानीय risk और remediation SLA लिखित हैं?
- [ ] क्या patch test, approval, rollout और rollback प्रक्रिया है?
- [ ] क्या patch के बाद verification evidence सुरक्षित है?
- [ ] क्या exceptions की expiry और समीक्षा होती है?
- [ ] क्या AI Agent के tool, data और tenant boundaries भी जाँचे जाते हैं?
- [ ] क्या metrics वास्तविक risk reduction दिखाते हैं?

## 18. SRI के संदर्भ में प्रमाण की सीमा

यह भाग सामान्य शैक्षिक मार्गदर्शन है। इसमें वर्णित NIST, CISA और FIRST frameworks किसी संगठन के लिए संदर्भ हैं। इस लेख का GitHub में उपलब्ध होना यह प्रमाणित नहीं करता कि SRI के किसी repository, website, cloud account, product या AI service पर vulnerability scan किया गया है, patch लगाया गया है, KEV exposure जाँचा गया है, continuous monitoring सक्रिय है या कोई security control प्रभावी है।

SRI की वास्तविक स्थिति बताने के लिए अलग-अलग assets की अनुमति-प्राप्त जाँच, तारीख सहित raw evidence, finding validation, remediation record और स्वतंत्र पुनःपरीक्षण आवश्यक होंगे। जहाँ प्रमाण उपलब्ध नहीं है, स्थिति **NOT VERIFIED** मानी जाएगी—न कि सुरक्षित या असुरक्षित होने का अनुमान।

## संदर्भ

1. NIST, [SP 800-40 Rev. 4 — Guide to Enterprise Patch Management Planning](https://csrc.nist.gov/pubs/sp/800/40/r4/final).
2. NIST, [SP 800-53 Rev. 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), विशेषकर RA-5, SI-2 और CA-7.
3. CISA, [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).
4. FIRST, [CVSS v4.0 Specification](https://www.first.org/cvss/specification-document).
5. FIRST, [EPSS FAQ](https://www.first.org/epss/faq) और [Using EPSS](https://www.first.org/epss/using-epss).

---
**संरक्षण प्रकार:** नया शैक्षिक लेख; यह किसी पूर्व भाग का शब्दशः पुनर्प्राप्त मूल पाठ नहीं है।
