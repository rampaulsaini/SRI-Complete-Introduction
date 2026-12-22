# भाग 180 — AI Applications, Retrieval-Augmented Generation (RAG), Vector Databases एवं Enterprise Knowledge Systems
*(AI Applications, Retrieval-Augmented Generation, Vector Databases and Enterprise Knowledge Systems)*

![RAG और enterprise knowledge system का शैक्षिक चित्र](../assets/diagrams/part-180-rag-vector-databases-enterprise-knowledge.svg)

## भूमिका

भाग 179 में हमने देखा कि प्रशिक्षित AI मॉडल को API और serving व्यवस्था से उपयोगकर्ता तक कैसे पहुँचाया जाता है। लेकिन सामान्य भाषा मॉडल अपने प्रशिक्षण के बाद किसी संस्था के नए दस्तावेज़, नवीन नीतियाँ, आंतरिक प्रक्रियाएँ या निजी ज्ञान अपने आप नहीं जानता। उसे उपयोगी संस्थागत उत्तर देने के लिए नियंत्रित ज्ञान-स्रोतों से जोड़ना पड़ता है।

**Retrieval-Augmented Generation (RAG)** ऐसी वास्तुकला है जिसमें पहले प्रासंगिक सामग्री खोजी जाती है और फिर उस सामग्री को संदर्भ बनाकर भाषा मॉडल से उत्तर तैयार कराया जाता है। इस भाग में RAG, embeddings, vector databases, hybrid search, citations, access control और enterprise knowledge governance को समझेंगे।

यह सामान्य शैक्षिक व्याख्या है। यहाँ वर्णित प्रणाली किसी सक्रिय SRI knowledge base, vector database, RAG application या ग्राहक-सेवा का प्रमाण नहीं है।

## 1. AI application और knowledge system

AI application केवल model API का दूसरा नाम नहीं है। एक उपयोगी application में सामान्यतः ये घटक होते हैं:

1. उपयोगकर्ता interface;
2. application/backend logic;
3. identity, authentication और authorization;
4. model या model-serving endpoint;
5. आवश्यक data और knowledge sources;
6. retrieval/search layer;
7. output validation और safety controls;
8. monitoring, audit और support व्यवस्था।

**Knowledge system** वह व्यवस्थित स्रोत है जिसमें दस्तावेज़, records, policies, manuals, FAQs, product information या अन्य स्वीकृत संस्थागत ज्ञान रखा जाता है। इसकी गुणवत्ता, version और permissions खराब हों तो बेहतर model भी विश्वसनीय उत्तर नहीं दे पाएगा।

## 2. RAG क्या है?

RAG में दो मुख्य चरण होते हैं:

- **Retrieval:** उपयोगकर्ता के प्रश्न के लिए प्रासंगिक दस्तावेज़ या उनके अंश खोजे जाते हैं।
- **Generation:** खोजे गए अंशों को सीमित संदर्भ के रूप में model को दिया जाता है ताकि वह उत्तर तैयार करे।

एक सामान्य प्रवाह:

1. प्रश्न प्राप्त करना और उसका उद्देश्य समझना;
2. उपयोगकर्ता की पहचान और अनुमति जाँचना;
3. प्रश्न को search query या embedding में बदलना;
4. अधिकृत ज्ञान-स्रोत में प्रासंगिक अंश खोजना;
5. परिणामों को relevance और permissions के अनुसार छाँटना;
6. सीमित संदर्भ model को देना;
7. स्रोत-समर्थित उत्तर बनाना;
8. citations और उत्तर की संगति जाँचना;
9. परिणाम तथा आवश्यक audit metadata लौटाना।

RAG model को स्वतः सत्यवादी नहीं बनाता। गलत retrieval, पुराना दस्तावेज़, अस्पष्ट प्रश्न या गलत generation फिर भी गलत उत्तर दे सकते हैं।

## 3. Embedding क्या है?

**Embedding** किसी text, image या अन्य data को संख्यात्मक vector में दर्शाने की विधि है। समान अर्थ वाले अंश अक्सर embedding space में एक-दूसरे के निकट हो सकते हैं।

उदाहरण के लिए, “invoice का भुगतान कब देय है?” और “भुगतान की अंतिम तारीख क्या है?” शब्दों में अलग हैं, पर अर्थ में निकट हो सकते हैं। Semantic search ऐसे अर्थ-संबंधों को खोजने में मदद कर सकती है।

Embedding model चुनते समय भाषा-समर्थन, domain vocabulary, vector dimensions, model version, latency, लागत, license और privacy शर्तें जाँचनी चाहिए।

## 4. दस्तावेज़ ingestion और तैयारी

RAG की शुरुआत model prompt से नहीं, बल्कि स्रोत सामग्री को सही ढंग से ग्रहण करने से होती है।

- अनुमोदित स्रोतों की सूची बनाना;
- PDF, DOCX, HTML, CSV या अन्य प्रारूपों से text निकालना;
- tables, headings और metadata सुरक्षित रखना;
- OCR से निकले पाठ की त्रुटियाँ जाँचना;
- duplicate और obsolete दस्तावेज़ पहचानना;
- संवेदनशील या प्रतिबंधित सामग्री वर्गीकृत करना;
- owner, version, effective date और access group दर्ज करना;
- source checksum और ingestion timestamp रखना।

स्कैन किए हुए दस्तावेज़ में OCR की गलती किसी तारीख, राशि या clause को बदल सकती है। इसलिए महत्वपूर्ण तथ्यों को मूल दस्तावेज़ से मिलाना चाहिए।

## 5. Chunking — दस्तावेज़ को अंशों में बाँटना

लंबे दस्तावेज़ को छोटे भागों में बाँटना **chunking** कहलाता है। प्रत्येक chunk को अलग searchable unit बनाया जा सकता है।

Chunking की सामान्य रणनीतियाँ:

- निश्चित token या character सीमा;
- paragraph या heading के आधार पर;
- semantic boundary के आधार पर;
- tables और structured records के लिए अलग parsing;
- सीमित overlap ताकि आस-पास का संदर्भ न टूटे।

बहुत छोटे chunks संदर्भ खो सकते हैं; बहुत बड़े chunks retrieval को कम सटीक और prompt को महँगा बना सकते हैं। एक ही आकार सभी दस्तावेज़ों के लिए सर्वोत्तम नहीं होता।

हर chunk के साथ document ID, page/section, version, date, source URI और permissions जैसे metadata जोड़ना उपयोगी है।

## 6. Vector database और vector index

**Vector database** या vector-capable search system embeddings को संग्रहीत और similarity search के लिए index करता है। यह प्रश्न के vector के निकटतम vectors खोज सकता है।

महत्वपूर्ण अवधारणाएँ:

- **Vector:** संख्याओं का क्रम, जो embedding को दर्शाता है।
- **Distance/Similarity metric:** vectors की निकटता मापने का तरीका।
- **Index:** तेज खोज के लिए data structure।
- **Metadata filter:** विभाग, version, document type या permission के अनुसार परिणाम सीमित करना।
- **Namespace/collection:** अलग ज्ञान-संग्रहों को तार्किक रूप से अलग रखना।

Vector database अपने आप enterprise knowledge system नहीं बन जाता। Document lifecycle, authorization, audit, deletion, backup और source traceability भी आवश्यक हैं।

## 7. Similarity search के तरीके

सामान्य similarity measures में cosine similarity, dot product और Euclidean distance शामिल हैं। कौन-सा metric सही है, यह embedding model और index configuration पर निर्भर करता है।

Approximate Nearest Neighbor (ANN) तकनीक बड़े संग्रह में तेज परिणाम दे सकती है, लेकिन कभी-कभी exact nearest result से अलग परिणाम मिल सकते हैं। इसलिए speed और recall के बीच trade-off को वास्तविक dataset पर मापना चाहिए।

## 8. Keyword search और hybrid retrieval

Keyword search सटीक शब्द, product code, invoice number, policy ID या कानूनी clause खोजने में उपयोगी है। Vector search अर्थ-समानता पकड़ सकती है। दोनों को मिलाकर **hybrid retrieval** बनाया जा सकता है।

Hybrid pipeline में:
- keyword/BM25 परिणाम;
- vector similarity परिणाम;
- metadata filters;
- rank fusion या reranking;
- final top-k context selection।

विशेष पहचान संख्या, तारीख, SKU और कानूनी उद्धरणों के लिए केवल semantic similarity पर निर्भर नहीं होना चाहिए।

## 9. Reranking और context selection

प्रारंभिक retrieval कई संभावित अंश लौटा सकता है। **Reranker** प्रश्न और प्रत्येक अंश के संबंध का अधिक सूक्ष्म मूल्यांकन करके क्रम बदल सकता है।

अंतिम context चुनते समय relevance, source authority, recency, duplication, token budget और permissions सभी देखे जाने चाहिए। अधिक अंश देना हमेशा बेहतर नहीं होता; अप्रासंगिक सामग्री model को भ्रमित कर सकती है।

## 10. Prompt construction और grounded generation

Retrieved passages को prompt में स्पष्ट सीमाओं के साथ शामिल करना चाहिए। Model को बताया जा सकता है कि:
- दिए गए स्रोतों को प्राथमिकता दे;
- स्रोत में उत्तर न हो तो अनिश्चितता बताए;
- स्रोत से बाहर का तथ्य न गढ़े;
- विरोधी दस्तावेज़ मिलने पर विरोध स्पष्ट करे;
- प्रत्येक महत्वपूर्ण दावे के साथ source reference दे।

Prompt निर्देश सुरक्षा नियंत्रण का विकल्प नहीं हैं। Retrieved content में दुर्भावनापूर्ण या भ्रामक निर्देश हो सकते हैं; उन्हें अविश्वसनीय data मानना चाहिए, system instruction नहीं।

## 11. Citations और source traceability

विश्वसनीय enterprise answer में यह पता चलना चाहिए कि कौन-सा कथन किस दस्तावेज़, page, section या record पर आधारित है।

Citation validation में जाँचें:
1. source वास्तव में मौजूद है;
2. source उपयोगकर्ता के लिए अधिकृत है;
3. उद्धृत अंश कथन का समर्थन करता है;
4. page/section locator सही है;
5. document version और effective date स्पष्ट हैं।

केवल citation link दिखना पर्याप्त नहीं; citation का वास्तविक समर्थन भी जाँचना होगा। गलत citation, सही दिखने वाले उत्तर को भी अविश्वसनीय बना सकता है।

## 12. Enterprise permissions और multi-tenancy

संस्थागत ज्ञान में अलग-अलग उपयोगकर्ताओं के अधिकार अलग होते हैं। Retrieval के दौरान permission लागू करना आवश्यक है, केवल उत्तर बनने के बाद नहीं।

- role-based या attribute-based access control;
- department, project या tenant isolation;
- document-level और chunk-level permissions;
- revocation और access expiry;
- least-privilege service accounts;
- audit logs और periodic access review।

यदि retrieval layer किसी उपयोगकर्ता को ऐसा document दे देती है जिसे वह देख नहीं सकता, तो बाद में prompt में “गोपनीयता रखें” लिखना पर्याप्त सुरक्षा नहीं है।

## 13. Privacy, data residency और retention

Knowledge system में व्यक्तिगत, व्यावसायिक या संविदात्मक रूप से गोपनीय सामग्री हो सकती है। लागू नीति और कानून के अनुसार data minimization, encryption, retention, deletion, residency और vendor processing शर्तें जाँचना आवश्यक है।

Embedding को भी संवेदनशील data का प्रतिनिधित्व मानकर नियंत्रित करना चाहिए। यह मान लेना सुरक्षित नहीं कि vector में बदलने से मूल सामग्री की गोपनीयता समाप्त हो जाती है।

## 14. RAG और hallucination

RAG hallucination को कम करने में मदद कर सकता है, पर समाप्त नहीं करता। सामान्य विफलताएँ:

- गलत या अप्रासंगिक chunk मिला;
- जरूरी दस्तावेज़ index में नहीं था;
- पुराना version चुना गया;
- table या OCR parsing गलत हुई;
- model ने स्रोत से आगे बढ़कर दावा किया;
- citation गलत passage से जुड़ गया;
- source में परस्पर विरोधी जानकारी थी।

व्यवस्था को “मुझे पर्याप्त प्रमाण नहीं मिला” कहने की क्षमता देनी चाहिए। हर प्रश्न का उत्तर देना आवश्यक नहीं है।

## 15. Evaluation — RAG की गुणवत्ता कैसे मापें?

RAG evaluation में retrieval और generation दोनों अलग-अलग जाँचे जाते हैं।

**Retrieval metrics:**
- Recall@k — आवश्यक स्रोत top-k में कितनी बार मिला;
- Precision@k — top-k में कितने परिणाम प्रासंगिक थे;
- MRR या nDCG — सही परिणाम कितनी ऊपर रैंक हुआ।

**Answer metrics:**
- factual correctness;
- groundedness/faithfulness;
- citation precision और recall;
- completeness;
- abstention quality;
- harmful disclosure rate;
- latency और cost।

एक परीक्षण-संग्रह में सामान्य प्रश्न, कठिन प्रश्न, अस्पष्ट प्रश्न, कोई उत्तर न होने वाले प्रश्न, विरोधी स्रोत, पुराने version और permission-boundary cases शामिल होने चाहिए। केवल कुछ अच्छे demo उत्तर production readiness सिद्ध नहीं करते।

## 16. सुरक्षा: prompt injection और data exfiltration

दस्तावेज़ या वेब पृष्ठ में ऐसे निर्देश हो सकते हैं जो model को गोपनीय जानकारी निकालने या नियम बदलने को कहें। इसे prompt injection कहा जा सकता है।

नियंत्रणों में शामिल हैं:
- retrieved text को untrusted data मानना;
- system/developer निर्देशों से source content अलग रखना;
- tool permissions न्यूनतम रखना;
- sensitive data के लिए output checks;
- cross-tenant isolation tests;
- indirect prompt injection test cases;
- secrets को prompt और logs से बाहर रखना।

सिर्फ prompt wording से सुरक्षा सुनिश्चित नहीं होती; architecture और permission enforcement आवश्यक हैं।

## 17. Freshness और document lifecycle

Enterprise knowledge समय के साथ बदलता है। नीति, मूल्य, अनुबंध या प्रक्रिया बदलने पर पुराने chunks को हटाना या supersede करना चाहिए।

एक नियंत्रित lifecycle में:
1. source owner नया version जारी करे;
2. ingestion pipeline परिवर्तन पहचाने;
3. पुराने chunks को निष्क्रिय/हटाए;
4. नए chunks और embeddings बनाए;
5. metadata तथा permissions लागू करे;
6. index consistency जाँचे;
7. rollback और audit record रखे।

Deletion request आने पर source store, derived chunks, vector index, cache और backups की नीति भी स्पष्ट होनी चाहिए।

## 18. Caching और performance

Query embedding, retrieval result या सुरक्षित उत्तर को cache करने से latency और खर्च घट सकते हैं। पर cache key में tenant, user permissions, document version और relevant filters का ध्यान न रखा जाए तो निजी data गलत उपयोगकर्ता को मिल सकता है।

Performance मापन में end-to-end latency के साथ ingestion delay, retrieval time, reranking time, model generation time और queue wait अलग-अलग देखें।

## 19. लागत और capacity planning

कुल लागत केवल model token शुल्क नहीं है। इसमें document parsing, OCR, embedding generation, vector storage, index operations, reranking, model inference, logging, backup और support शामिल हो सकते हैं।

लागत अनुमान के लिए प्रश्नों की संख्या, औसत context size, update frequency, retention अवधि, concurrency और अपेक्षित response time का अनुमान चाहिए। वास्तविक उपयोग के बिना अनुमान को प्रमाणित खर्च नहीं कहना चाहिए।

## 20. Architecture के विकल्प

- **Managed search + model API:** शीघ्र शुरुआत, पर vendor और data-processing शर्तों की जाँच आवश्यक।
- **Self-hosted vector store:** अधिक नियंत्रण, पर संचालन, patching, backup और scaling की जिम्मेदारी।
- **Hybrid search platform:** keyword और vector retrieval का संयुक्त उपयोग।
- **Structured database + search:** जहाँ जानकारी tables और records में है, वहाँ SQL/filtering अधिक सटीक हो सकती है।
- **Knowledge graph:** entities और उनके संबंध महत्वपूर्ण हों तो graph representation उपयोगी हो सकता है।

हर समस्या के लिए vector database जरूरी नहीं। यदि प्रश्न का उत्तर साधारण SQL query या deterministic lookup से मिल सकता है, तो वही अधिक सरल और भरोसेमंद हो सकता है।

## 21. Monitoring और incident response

निरंतर निगरानी में retrieval miss rate, citation failures, stale document rate, permission denials, latency, token use, error rate और user feedback शामिल हो सकते हैं।

Incident के उदाहरण:
- गलत version के कारण पुरानी नीति का उत्तर;
- access-control filter विफल;
- index update अधूरा;
- source links टूटना;
- model या embedding version बदलने से quality गिरना।

हर घटना के लिए प्रभाव-सीमा, root cause, rollback, data correction और पुनःपरीक्षण दर्ज होना चाहिए।

## 22. Implementation से पहले readiness checklist

- [ ] Knowledge source owner और अनुमोदित स्रोत सूची तय है।
- [ ] Document versions, dates और permissions उपलब्ध हैं।
- [ ] Parsing/OCR गुणवत्ता के नमूने जाँचे गए हैं।
- [ ] Chunking और embedding strategy dataset पर परखी गई है।
- [ ] Keyword और vector retrieval की तुलना की गई है।
- [ ] Unauthorized access और tenant isolation tests पास हैं।
- [ ] Citation support और abstention का परीक्षण हुआ है।
- [ ] Prompt injection और data leakage परीक्षण हुए हैं।
- [ ] Freshness, deletion, backup और rollback प्रक्रिया लिखी है।
- [ ] वास्तविक लागत, latency और support क्षमता मापी गई है।
- [ ] मानव समीक्षा और incident ownership निर्धारित है।

## 23. शब्दावली

| शब्द | सरल अर्थ |
|---|---|
| RAG | खोजे गए स्रोतों के संदर्भ से AI उत्तर बनाना |
| Embedding | सामग्री का संख्यात्मक vector रूप |
| Chunk | दस्तावेज़ का छोटा searchable अंश |
| Vector database | vectors का संग्रह और similarity search |
| Hybrid search | keyword और semantic search का संयोजन |
| Reranking | खोज परिणामों को बेहतर क्रम देना |
| Groundedness | उत्तर का उपलब्ध स्रोतों से समर्थित होना |
| Recall@k | आवश्यक परिणाम top-k में मिलने की दर |
| Prompt injection | input सामग्री से model के निर्देश प्रभावित करने का प्रयास |
| Tenant isolation | अलग ग्राहकों/विभागों के data को अलग रखना |
| Freshness | ज्ञान-स्रोत का वर्तमान और अद्यतन होना |
| Abstention | पर्याप्त प्रमाण न होने पर उत्तर रोकना |

## निष्कर्ष

RAG और vector search AI application को संस्थागत दस्तावेज़ों से जोड़ सकते हैं, लेकिन भरोसेमंद enterprise knowledge system बनाने के लिए सही स्रोत, document lifecycle, permissions, citations, evaluation, privacy, monitoring और मानव जवाबदेही एक साथ चाहिए। Vector database केवल एक घटक है—पूरी समाधान-व्यवस्था नहीं।

**SRI-संबंधी सीमा:** यह भाग शैक्षिक सामग्री है। इससे SRI में सक्रिय RAG pipeline, vector database, enterprise knowledge portal, ग्राहक उपयोग, स्वतंत्र परीक्षण, certification या production readiness स्थापित नहीं होती।

## अगले भाग की झलक — भाग 181

**AI Agents, Tool Calling, Workflow Orchestration एवं Human-in-the-Loop Systems** — इसमें समझेंगे कि AI application बाहरी tools और नियंत्रित workflows से कैसे जुड़ता है, तथा अनुमति, सत्यापन और मानव अनुमोदन कहाँ आवश्यक हैं।
