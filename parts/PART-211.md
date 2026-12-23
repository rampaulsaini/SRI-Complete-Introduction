# भाग 211 — AI Agent Data Lifecycle Management, Data Retention, Archival, Deletion एवं Secure Data Disposal

![AI Agent Data Lifecycle: निर्माण से सुरक्षित निपटान तक](../assets/diagrams/part-211-data-lifecycle-retention-archival-deletion.svg)

## 1. Data Lifecycle क्या है?

**Data Lifecycle (डेटा जीवनचक्र)** किसी डेटा के बनने या प्राप्त होने से लेकर उसके उपयोग, रखरखाव, संग्रहण, archive, deletion और अंतिम निपटान तक की पूरी यात्रा है। डेटा को केवल जमा कर लेना प्रबंधन नहीं है। हर डेटा के लिए यह स्पष्ट होना चाहिए:

- इसे किस उद्देश्य से लिया या बनाया गया?
- इसका जिम्मेदार मालिक कौन है?
- इसे कहाँ और किन प्रतियों में रखा गया है?
- किसे और किस उद्देश्य से उपयोग की अनुमति है?
- कितने समय तक रखना आवश्यक है?
- कब archive, delete या sanitize करना है?
- कार्रवाई पूरी हुई या नहीं—इसका प्रमाण कहाँ है?

एक सुव्यवस्थित lifecycle डेटा की उपयोगिता बनाए रखता है, अनावश्यक जोखिम और लागत कम करता है और संगठन को यह बताने में सक्षम बनाता है कि किसी रिकॉर्ड के साथ क्या हुआ।

## 2. जीवनचक्र के सामान्य चरण

1. **Create / Collect:** डेटा बनाना या अधिकृत स्रोत से प्राप्त करना।
2. **Classify:** संवेदनशीलता, उद्देश्य और जोखिम के आधार पर वर्गीकृत करना।
3. **Use / Process:** स्वीकृत उद्देश्य के लिए पढ़ना, बदलना या साझा करना।
4. **Store / Maintain:** सुरक्षा, versioning, backup और गुणवत्ता बनाए रखना।
5. **Review:** उद्देश्य, उपयोगिता, retention और अनुमति की समय-समय पर समीक्षा।
6. **Archive:** कम उपयोग वाले परंतु अभी आवश्यक रिकॉर्ड को नियंत्रित दीर्घकालीन भंडारण में रखना।
7. **Delete:** सक्रिय प्रणालियों और निर्धारित प्रतियों से हटाना।
8. **Sanitize / Dispose:** storage media या उपकरण से डेटा पुनः प्राप्त करना व्यावहारिक रूप से असंभव बनाने की उपयुक्त प्रक्रिया अपनाना।
9. **Evidence / Audit:** निर्णय, अनुमति, निष्पादन और अपवाद का प्रमाण सुरक्षित रखना।

हर डेटा हर चरण से एक ही क्रम में नहीं गुजरेगा। कुछ अस्थायी डेटा अल्पकालिक होगा; कुछ रिकॉर्ड को निर्धारित अवधि तक रखना होगा; कुछ पर legal hold लागू हो सकता है।

## 3. Data Inventory और Ownership

Retention policy बनाने से पहले यह पता होना चाहिए कि डेटा कहाँ है। **Data Inventory** में कम-से-कम ये विवरण रखें:

| विवरण | उदाहरण |
|---|---|
| Dataset / Record ID | customer-orders-v3 |
| स्रोत | Billing application |
| उद्देश्य | ऑर्डर और भुगतान मिलान |
| Data Owner | संबंधित व्यावसायिक विभाग |
| वर्गीकरण | Confidential |
| स्थान | Production DB, object storage |
| प्रतियाँ | backup, replica, cache, export |
| Retention trigger | अनुबंध समाप्ति / रिकॉर्ड निर्माण |
| Retention अवधि | स्वीकृत नीति से निर्धारित |
| Deletion owner | अधिकृत system owner |
| अपवाद | legal hold / investigation |
| प्रमाण | deletion job ID, audit event |

सिर्फ primary database की सूची पर्याप्त नहीं। Export files, email attachments, analytics tables, logs, search indexes, vector databases, developer copies और third-party processors भी सूची में आने चाहिए।

## 4. Retention Policy: कितने समय तक रखना है?

**Data Retention** वह स्वीकृत अवधि है जिसके दौरान किसी रिकॉर्ड को किसी निश्चित उद्देश्य या दायित्व के लिए रखा जाता है। अवधि मनमाने अनुमान से नहीं तय करनी चाहिए।

नीति तय करते समय देखें:

- व्यावसायिक आवश्यकता और उपयोग का उद्देश्य।
- लागू कानून, नियामक और अनुबंधीय दायित्व।
- विवाद, जांच और legal hold।
- ग्राहक/डेटा विषय के अधिकार और वैध deletion request।
- सुरक्षा जोखिम और संवेदनशीलता।
- backup तथा recovery की तकनीकी सीमाएँ।
- न्यूनतम आवश्यक अवधि और लागत।

Retention schedule में अवधि के साथ **trigger** भी लिखें। उदाहरण: “खाता बंद होने के बाद” और “रिकॉर्ड बनने की तारीख से” दो अलग गणनाएँ हैं। अस्पष्ट trigger से गलत समय पर deletion हो सकता है।

हर record class के लिए लिखें:
- retention rule ID और संस्करण।
- आरंभ तिथि/trigger।
- अवधि और समाप्ति गणना।
- लागू अपवाद और hold।
- archive या deletion destination।
- owner और approver।
- अगली policy review date।

यह लेख किसी देश या क्षेत्र के लिए कानूनी retention अवधि निर्धारित नहीं करता। संस्था को अपने लागू कानून, अनुबंध और पेशेवर सलाह के अनुसार नीति बनानी चाहिए।

## 5. Retention, Backup, Versioning और Legal Hold अलग हैं

इन शब्दों को एक-दूसरे का विकल्प न समझें:

- **Retention:** रिकॉर्ड को नीति के अनुसार कितने समय तक रखना है।
- **Backup:** खोए या क्षतिग्रस्त डेटा को पुनर्स्थापित करने की प्रति।
- **Versioning:** पुराने संस्करणों को अलग पहचान के साथ सुरक्षित रखना।
- **Archive:** कम बार उपयोग होने वाले रिकॉर्ड का नियंत्रित दीर्घकालीन भंडारण।
- **Soft delete:** हटाए गए डेटा को सीमित समय तक पुनर्स्थापना योग्य स्थिति में रखना।
- **Legal hold:** विवाद/जांच आदि के कारण सामान्य deletion रोकना।
- **Immutable/WORM storage:** निर्धारित अवधि में वस्तु को बदलने या हटाने से रोकना।

Backup को permanent archive न मानें। Archive को अपने आप backup न मानें। Versioning और soft delete से अनजाने deletion से वापसी मिल सकती है, लेकिन वे deletion request के बाद प्रतियों को हटाने की आवश्यकता भी जटिल बना सकते हैं।

## 6. Archival: सक्रिय डेटा से नियंत्रित दीर्घकालीन संग्रह तक

**Archival** का उद्देश्य कम उपयोग वाले लेकिन अभी आवश्यक रिकॉर्ड को इस तरह रखना है कि उनका संरक्षण, खोज, पढ़ना और अधिकृत पुनर्प्राप्ति संभव हो।

Archive design में तय करें:

- किस स्थिति में डेटा archive होगा?
- कौन-सा format भविष्य में पढ़ा जा सकेगा?
- metadata, index और context साथ रखे जाएँगे?
- encryption keys और access अधिकार कैसे संभालेंगे?
- retrieval में कितना समय और खर्च स्वीकार्य है?
- integrity कैसे जाँची जाएगी?
- archive की retention समाप्त होने पर क्या होगा?

केवल storage class को “Archive” नाम दे देने से रिकॉर्ड का संरक्षण पूरा नहीं होता। file format, encryption key, metadata, catalog और restore प्रक्रिया भी जीवित रहनी चाहिए।

Google Cloud Storage का Object Lifecycle Management नियमों के आधार पर objects को अलग storage class में बदल सकता है या deletion action कर सकता है। नियम bucket के वर्तमान और भविष्य के objects पर लागू हो सकते हैं; इसलिए production पर लागू करने से पहले test bucket में व्यवहार जाँचना चाहिए। [Google Cloud — Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle) · [Lifecycle configuration examples](https://docs.cloud.google.com/storage/docs/lifecycle-configurations)

## 7. Archive Integrity और Retrieval Test

Archive में डेटा रखा है—यह पर्याप्त प्रमाण नहीं। समय-समय पर जाँचें:

1. object/record मौजूद है?
2. checksum या hash अपेक्षित मान से मेल खाता है?
3. encryption key उपलब्ध और अधिकृत है?
4. metadata और catalog record मौजूद हैं?
5. file format पढ़ा जा सकता है?
6. restore प्रक्रिया काम करती है?
7. restored copy अपेक्षित उपयोगकर्ता को ही मिलती है?
8. restore और access का audit record बनता है?

**Checksum** डेटा के bytes पर गणना किया गया मान है। वह अनपेक्षित बदलाव पकड़ने में मदद करता है, लेकिन अपने आप यह प्रमाणित नहीं करता कि मूल डेटा सत्य था या अधिकृत स्रोत से आया था।

## 8. Deletion के अलग-अलग स्तर

Deletion को स्पष्ट परतों में समझें:

- **Logical deletion:** रिकॉर्ड को सामान्य उपयोग से छिपाना या deleted flag लगाना।
- **Application deletion:** एप्लिकेशन के सामान्य read path से रिकॉर्ड हटाना।
- **Primary-store deletion:** मुख्य database/object से हटाना।
- **Replica/derived deletion:** replicas, materialized views, analytics tables और derived datasets में हटाना।
- **Cache/index deletion:** caches, search indexes और vector stores से हटाना।
- **Backup expiry/rotation:** backup lifecycle के अनुसार प्रतियाँ समाप्त करना या restore के बाद deletion फिर लागू करना।
- **Media sanitization:** storage media पर मौजूद डेटा को जोखिम के अनुरूप sanitize करना।

Logical deletion का अर्थ physical या permanent deletion नहीं। “Delete” बटन दबाने के बाद डेटा backup, logs या index में मौजूद रह सकता है। इसलिए उपयोगकर्ता को बताई गई deletion स्थिति तकनीकी रूप से सटीक होनी चाहिए।

## 9. Deletion Propagation: सभी प्रतियों तक प्रभाव पहुँचाना

एक रिकॉर्ड कई प्रणालियों में प्रतिलिपित हो सकता है। उदाहरण के लिए ग्राहक का दस्तावेज़:

- मूल object storage में।
- database metadata में।
- OCR text store में।
- analytics warehouse में।
- vector database में।
- CDN/cache में।
- backup में।
- बाहरी processor में।

Deletion workflow को record ID, tenant ID, source version और संबंधित derivative IDs के आधार पर सभी ज्ञात स्थानों तक पहुँचना चाहिए।

उपयुक्त नियंत्रण:
- deletion request को unique ID दें।
- प्रभावित stores की inventory/lineage निकालें।
- प्रत्येक destination को deletion event भेजें।
- सफल, लंबित और असफल परिणाम अलग रखें।
- retry और dead-letter queue रखें।
- पूर्णता का reconciliation करें।
- backup के लिए expiry या restore-time deletion नीति लागू करें।
- third-party processor से आवश्यक पुष्टि लें।

यदि किसी प्रति को तत्काल हटाना संभव नहीं, तो उस सीमा, retention कारण, सुरक्षा नियंत्रण और अंतिम हटाने की तारीख को ईमानदारी से दर्ज करें।

## 10. AI Agent, RAG और Derived Data की Deletion

AI systems में deletion सिर्फ मूल दस्तावेज़ हटाने से पूरी नहीं होती। स्रोत से बने derivatives की सूची आवश्यक है:

1. Extracted text और OCR output।
2. Chunks और chunk metadata।
3. Embeddings और vector index entries।
4. Search index और caches।
5. Generated summaries या derived files।
6. Agent conversation/context stores जहाँ वही डेटा रखा गया हो।
7. Evaluation datasets और analytics copies।
8. Training/fine-tuning datasets, यदि लागू हों।

हर derivative के साथ source ID, source version, tenant, creation time और processing version रखना deletion propagation को संभव बनाता है।

**महत्त्वपूर्ण:** किसी सामान्य RAG index से document हटाना और किसी model के trained weights से जानकारी हटाना अलग तकनीकी समस्याएँ हैं। Model unlearning या retraining की आवश्यकता उपयोग, जोखिम, अनुबंध और लागू नियमों के अनुसार अलग से आंकी जाती है। बिना परीक्षण यह दावा न करें कि “मॉडल ने डेटा भूल दिया।”

## 11. Soft Delete, Versioning और Immutable Retention

क्लाउड storage में deletion अक्सर कई अवस्थाओं से गुजरती है:

- live object।
- noncurrent/versioned object।
- soft-deleted object।
- retention-locked object।
- permanent deletion के लिए पात्र object।

Google Cloud Storage के दस्तावेज़ के अनुसार soft delete हटाए गए objects को निर्धारित अवधि तक पुनर्स्थापना योग्य रखता है; दस्तावेज़ में default सात दिन और configurable अवधि का वर्णन है। Object Lifecycle Management की delete action और soft delete का व्यवहार अलग-अलग समझना जरूरी है। [Google Cloud — Soft Delete](https://docs.cloud.google.com/storage/docs/soft-delete) · [Object Versioning](https://docs.cloud.google.com/storage/docs/object-versioning)

AWS S3 Object Lock किसी object version पर retention period या legal hold लागू कर सकता है। यह WORM मॉडल का उपयोग करता है और versioning पर निर्भर है। किसी एक protected version का lock दूसरे नए version पर अपने आप लागू नहीं होता; policy design में यह बात जाँचना आवश्यक है। [AWS S3 — Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

ऐसी सुविधाएँ डेटा को अनधिकृत बदलाव से बचाती हैं, लेकिन वैध deletion request या retention expiry की योजना का स्थान नहीं लेतीं। Immutable lock लगाने से पहले सही retention schedule और legal review आवश्यक है।

## 12. Secure Data Disposal और Media Sanitization

**Media Sanitization** का अर्थ है storage medium पर लक्षित डेटा तक पहुँच को निर्धारित प्रयास-स्तर के लिए अव्यावहारिक बनाना। NIST SP 800-88 Rev. 2 (सितंबर 2025) इस विषय पर वर्तमान मार्गदर्शन देता है और संगठन को संवेदनशीलता के अनुरूप sanitization program बनाने में सहायता करता है। [NIST SP 800-88 Rev. 2](https://csrc.nist.gov/pubs/sp/800/88/r2/final)

माध्यम और परिस्थिति के अनुसार सामान्य विकल्प:

- **Clear:** सामान्य उपयोगकर्ता-स्तर के पुनर्प्राप्ति तरीकों को रोकने के लिए उपयुक्त overwrite या reset प्रक्रिया।
- **Purge:** अधिक मजबूत तकनीक, जैसे समर्थित cryptographic erase या device-specific sanitize command।
- **Destroy:** माध्यम को भौतिक रूप से नष्ट करना, जब जोखिम/नीति के अनुसार आवश्यक हो।

कौन-सी विधि उपयुक्त है, यह media type, firmware, encryption, sensitivity और threat model पर निर्भर है। एक ही overwrite तरीका हर HDD, SSD, flash drive, mobile device या cloud environment पर समान प्रभाव नहीं देता। Device manufacturer guidance और सत्यापित प्रक्रिया का पालन करें।

Cloud में ग्राहक सामान्यतः underlying physical drive स्वयं sanitize नहीं करता। वहाँ provider की deletion, key management, tenant isolation और contractual disposal controls को समझना चाहिए; जहाँ आवश्यक हो provider assurance/evidence लें।

## 13. Cryptographic Erasure की सीमाएँ

**Cryptographic Erasure** में डेटा को decrypt करने वाली encryption key को इस तरह नष्ट/अप्राप्य किया जाता है कि ciphertext उपयोग योग्य न रहे।

यह तभी प्रभावी हो सकती है जब:
- सभी relevant copies वास्तव में encrypted हों।
- हर copy की key और key hierarchy ज्ञात हो।
- कोई plaintext export या unencrypted cache न हो।
- key की अन्य प्रतियाँ/escrow/backup policy समझी गई हो।
- key destruction प्रमाणित हो।
- system design और cryptographic implementation उपयुक्त हों।

केवल application में key का reference मिटा देना cryptographic erasure का प्रमाण नहीं। Key backup, replica, logs और exported plaintext की जाँच जरूरी है।

## 14. Deletion Request Workflow

एक नियंत्रित workflow इस प्रकार हो सकता है:

1. Request प्राप्त करें और unique case ID दें।
2. requester की पहचान और अधिकार जाँचें।
3. संबंधित व्यक्ति/tenant/record की पहचान स्पष्ट करें।
4. उद्देश्य, दायरा, लागू नीति और अपवाद जाँचें।
5. legal hold या mandatory retention की स्थिति जाँचें।
6. अधिकृत approval प्राप्त करें।
7. प्रभावित systems और derivatives की सूची बनाएँ।
8. deletion jobs चलाएँ और प्रत्येक परिणाम दर्ज करें।
9. failure पर retry/escalate करें; silently success न दिखाएँ।
10. backups/third parties की नीति के अनुसार कार्रवाई करें।
11. reconciliation और evidence review करें।
12. अनुमत सीमा में requester को सटीक completion status दें।

संभव statuses:
- **Received:** अनुरोध प्राप्त।
- **Identity Pending:** पहचान/अधिकार जाँच लंबित।
- **Scope Review:** प्रभावित डेटा की पहचान जारी।
- **On Hold:** वैध retention/hold कारण से कार्रवाई रुकी।
- **In Progress:** हटाने की कार्रवाई जारी।
- **Partially Completed:** कुछ stores में पूरा, कुछ लंबित।
- **Completed:** परिभाषित scope और policy के अनुसार पुष्टि।
- **Unable to Verify:** उपलब्ध प्रमाण से पूर्णता सिद्ध नहीं।

## 15. Backup और Disaster Recovery में Deletion

Backups का उद्देश्य recovery है, इसलिए वे कुछ समय तक पुराना डेटा रख सकते हैं। Deletion policy को backup lifecycle के साथ स्पष्ट रूप से जोड़ें।

विकल्प:
- backup retention अवधि समाप्त होने पर backup expire हो।
- restore के बाद deletion ledger/event दोबारा लागू हो।
- deleted records की सूची सुरक्षित और सीमित रूप से रखी जाए ताकि restored copies से पुनः हटाया जा सके।
- immutable backup के लिए retention expiry और exception policy दर्ज हो।
- restore drills में deletion propagation भी जाँची जाए।

Backup में डेटा मौजूद होने की बात छिपाएँ नहीं। जहाँ तत्काल purge संभव नहीं, वहाँ अवधि और safeguards को स्पष्ट रूप से परिभाषित करें।

## 16. Audit Evidence और Certificate of Disposal

हर archive/deletion/disposal कार्रवाई के लिए प्रमाण-पैक बनाएं:

| प्रमाण | आवश्यक विवरण |
|---|---|
| Request ID | अद्वितीय case/reference |
| Record scope | कौन-से records और versions |
| Authority | policy, approval या legal basis |
| Inventory | ज्ञात stores, replicas, derivatives |
| Action | archive/delete/sanitize विधि |
| Execution | job ID, timestamp, system |
| Result | success, failure, pending, exception |
| Reconciliation | प्रभावित stores का मिलान |
| Media details | device/media ID जहाँ लागू |
| Verification | test/inspection/attestation |
| Operator | जिम्मेदार व्यक्ति/सेवा |
| Reviewer | स्वतंत्र समीक्षा जहाँ आवश्यक |
| Exceptions | backup/hold/third-party सीमा |

**Certificate of Disposal** तभी जारी करें जब प्रमाण उसकी भाषा को समर्थन देता हो। यदि केवल primary database से रिकॉर्ड हटाया गया है, तो “सभी प्रतियों का स्थायी विनाश” लिखना गलत होगा।

## 17. संचालन जोखिम और सामान्य गलतियाँ

- retention अवधि बिना owner या trigger के तय करना।
- backup को archive समझ लेना।
- logical delete को permanent delete बताना।
- versioned objects और soft-deleted copies भूल जाना।
- vector index, cache और analytics derivatives न हटाना।
- legal hold जाँचे बिना data delete करना।
- immutable retention बिना policy review के लगाना।
- sanitization के बाद verification evidence न रखना।
- deletion failure को log किए बिना success दिखाना।
- restore test में deletion ledger दोबारा लागू न करना।
- key backup या plaintext export को अनदेखा करना।

## 18. व्यावहारिक Lifecycle Checklist

- [ ] Data inventory और owner उपलब्ध।
- [ ] उद्देश्य और classification दर्ज।
- [ ] Retention rule, trigger और approver स्पष्ट।
- [ ] Legal hold और exception प्रक्रिया परिभाषित।
- [ ] Active, archive, backup और derivative copies सूचीबद्ध।
- [ ] Archive format, metadata और retrieval test उपलब्ध।
- [ ] Checksums/integrity checks की योजना।
- [ ] Deletion request identity और scope validation।
- [ ] Database, replicas, cache, indexes और AI derivatives शामिल।
- [ ] Backup expiry/restore-time deletion नीति।
- [ ] Third-party processor deletion/attestation प्रक्रिया।
- [ ] Media sanitization method जोखिम के अनुरूप।
- [ ] Completion status evidence से मेल खाता है।
- [ ] Periodic review और audit trail उपलब्ध।

## 19. SRI के संदर्भ में प्रमाण-सीमा

यह भाग data lifecycle, retention, archival, deletion और secure disposal का शैक्षिक ढाँचा है। इससे यह सिद्ध नहीं होता कि SRI के किसी repository, database, cloud storage, AI index, backup या उपकरण पर ये नीतियाँ लागू हैं, कोई deletion request पूरी हुई है या कोई media sanitize किया गया है।

SRI के किसी वास्तविक डेटा-भंडार के बारे में स्थिति बताने के लिए inventory, retention policy, access controls, provider settings, deletion logs, backup expiry, derivative mapping और सत्यापन प्रमाण देखना होगा। जब तक प्रमाण उपलब्ध न हो, स्थिति को **NOT VERIFIED** या **NOT YET MEASURABLE** कहना चाहिए—“सभी डेटा सुरक्षित रूप से हटाया गया” नहीं।

इस लेख की उपस्थिति किसी प्रमाणपत्र, कानूनी अनुपालन, उत्पाद बिक्री-तैयारी या वास्तविक आय का प्रमाण नहीं है।

## 20. निष्कर्ष

जिम्मेदार डेटा प्रबंधन का अर्थ केवल अधिक डेटा बचाकर रखना नहीं, बल्कि सही डेटा को सही उद्देश्य और सही अवधि तक सुरक्षित रखना है। Archive को पुनर्प्राप्त किया जा सके, deletion सभी ज्ञात प्रतियों तक पहुँचे, media का निपटान जोखिम के अनुसार हो और हर दावे के पीछे जाँच योग्य प्रमाण रहे। यही भरोसेमंद AI Agent और टिकाऊ data operations की आधारशिला है।

## आधिकारिक संदर्भ

1. [NIST SP 800-88 Rev. 2 — Guidelines for Media Sanitization (September 2025)](https://csrc.nist.gov/pubs/sp/800/88/r2/final)
2. [Google Cloud — Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
3. [Google Cloud — Soft Delete](https://docs.cloud.google.com/storage/docs/soft-delete)
4. [Google Cloud — Object Versioning](https://docs.cloud.google.com/storage/docs/object-versioning)
5. [Google Cloud — Object Retention Lock](https://docs.cloud.google.com/storage/docs/object-lock)
6. [AWS — Locking Objects with S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
7. [AWS — Configuring S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html)
