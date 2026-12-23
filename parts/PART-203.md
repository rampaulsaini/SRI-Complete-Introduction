# भाग 203 — AI Agent Product Pricing, Cost Analysis, Value-Based Pricing एवं Sustainable Revenue Model

![लागत, ग्राहक-मूल्य और टिकाऊ मूल्य निर्धारण का प्रवाह](../assets/diagrams/part-203-ai-agent-pricing-cost-value-revenue.svg)

## 1. मूल्य, कीमत, लागत और आय में अंतर

व्यवसाय में चार शब्द अक्सर एक-दूसरे के स्थान पर बोल दिए जाते हैं, जबकि इनके अर्थ अलग हैं:

- **लागत (Cost):** उत्पाद बनाने, चलाने, वितरित करने और समर्थन देने में लगने वाले संसाधनों का आर्थिक मूल्य।
- **कीमत (Price):** वह राशि जो ग्राहक से उत्पाद/सेवा के बदले माँगी जाती है।
- **मूल्य (Value):** ग्राहक को मिलने वाला लाभ—जैसे समय की बचत, त्रुटि में कमी, बेहतर निर्णय या सुविधा।
- **आय/Revenue:** बिक्री या सेवा से अर्जित सकल रकम, जिसकी accounting recognition अनुबंध और लागू नियमों पर निर्भर करती है।
- **वास्तविक प्राप्त नकद (Cash received):** भुगतान माध्यम में वास्तव में प्राप्त और reconcile की गई रकम।
- **लाभ (Profit):** संबंधित अवधि की आय में से सभी लागू लागत और खर्च घटाने के बाद बची राशि।

सूची में कीमत लिख देने से revenue या cash receipt सिद्ध नहीं होती। Invoice बनने से भी भुगतान प्राप्त होना सिद्ध नहीं होता। इसलिए बिक्री, invoice, pending payment और settled receipt को अलग-अलग दर्ज करें।

## 2. Pricing का उद्देश्य

एक टिकाऊ pricing system को चार संतुलन बनाने होते हैं:

1. ग्राहक को स्पष्ट और उचित मूल्य मिले;
2. प्रत्यक्ष और अप्रत्यक्ष लागतें समझ में आएँ;
3. product maintenance, support और improvement के लिए पर्याप्त संसाधन रहें;
4. व्यवसाय के लिए जोखिम, refunds, taxes, platform fees और अनिश्चितता का हिसाब हो।

बहुत कम कीमत से नुकसान हो सकता है; बहुत अधिक कीमत बिना प्रमाणित value के ग्राहक को दूर कर सकती है। केवल competitor की कीमत copy करना भी पर्याप्त नहीं।

## 3. लागत की पूरी सूची

Product cost को केवल server bill या development hours तक सीमित न करें।

| लागत का प्रकार | उदाहरण |
|---|---|
| निर्माण लागत | design, coding, content, testing, QA |
| AI/API लागत | model tokens, embeddings, inference, external API |
| Hosting | compute, database, storage, bandwidth |
| Distribution | marketplace fee, payment processing, delivery |
| Support | onboarding, troubleshooting, customer communication |
| Maintenance | bug fixes, compatibility, security updates |
| Compliance | legal review, licenses, privacy/security work |
| Refund/chargeback | reversals, dispute handling |
| Sales/admin | approved marketing, bookkeeping, operations |
| Tax | लागू indirect/direct taxes और compliance |
| Contingency | अनिश्चित पर संभावित खर्च |

एक बार होने वाली development cost और हर ग्राहक/हर उपयोग के साथ बढ़ने वाली delivery cost को अलग रखें। साझा लागत को किसी एक उत्पाद पर मनमाने ढंग से पूरा न डालें।

## 4. Fixed, Variable और Semi-Variable Cost

- **Fixed cost:** निश्चित अवधि में बिक्री/उपयोग बदलने पर तुरंत नहीं बदलती; उदाहरण: निश्चित monthly subscription या rent।
- **Variable cost:** हर order या usage के साथ बदलती; उदाहरण: payment fee, प्रति-request API खर्च, प्रति-delivery support।
- **Semi-variable cost:** एक सीमा तक स्थिर, उसके बाद उपयोग के साथ बढ़ती; उदाहरण: hosting tier या minimum commitment के बाद compute।

यदि कोई service minimum monthly fee लेती है और अतिरिक्त usage पर अलग शुल्क जोड़ती है, तो दोनों हिस्सों को अलग दर्ज करें।

## 5. प्रति-इकाई लागत (Unit Economics)

एक unit का अर्थ product के अनुसार अलग हो सकता है:
- एक बार खरीदा गया software license;
- एक monthly active account;
- 1,000 AI requests;
- एक completed customer workflow;
- एक delivered report;
- एक support package।

Formula:

`Unit Cost = Direct Variable Cost per Unit + Allocated Fixed Cost per Unit`

Fixed cost allocation के लिए वास्तविक और यथार्थवादी volume assumption चाहिए। यदि महीने में 100 units बेचने की योजना है लेकिन केवल 5 बिकते हैं, तो प्रति-unit fixed cost बहुत अलग होगी।

## 6. AI Agent की Usage-Based Cost

AI Agent के लिए प्रत्येक customer workflow की लागत में यह शामिल हो सकता है:

- input और output tokens;
- model/provider के अलग-अलग rates;
- embedding और vector search;
- reranking या external tools;
- API calls और retries;
- storage, compute और network;
- human review और escalation;
- failed requests और abuse controls।

एक अनुमानात्मक formula:

`AI Cost per Task = Model Cost + Tool/API Cost + Retrieval Cost + Infrastructure Cost + Human Review Cost`

Model pricing और token consumption समय के साथ बदल सकते हैं। इसलिए rate card, model/version, usage unit और मापन तिथि रिकॉर्ड करें। अनुमान को वास्तविक bill या usage log के रूप में प्रस्तुत न करें।

## 7. Cost-Based Pricing

Cost-based pricing में लागत के ऊपर markup जोड़ा जाता है।

`Price = Unit Cost × (1 + Markup Rate)`

उदाहरण: यदि किसी काल्पनिक package की कुल अनुमानित unit cost ₹400 है और markup 50% है:

`₹400 × 1.50 = ₹600`

इसका अर्थ 50% profit margin नहीं है। ₹200 markup, ₹600 बिक्री मूल्य का 33.33% margin है, जबकि ₹400 cost पर 50% markup है।

Cost-based pricing एक उपयोगी शुरुआती floor दे सकती है, लेकिन customer demand, perceived value और competition की जाँच फिर भी जरूरी है। [Stripe — Cost-Based and Value-Based Pricing](https://stripe.com/resources/more/cost-based-and-value-based-pricing)

## 8. Markup और Margin में अंतर

- **Markup** = (Price − Cost) ÷ Cost
- **Gross Margin** = (Price − Cost) ÷ Price

उदाहरण: Cost ₹800, Price ₹1,000:

- Gross profit = ₹200
- Markup = 25%
- Gross margin = 20%

दोनों percentages अलग denominator से निकलते हैं। Pricing sheet में यह स्पष्ट लिखें कि लक्ष्य markup है या margin।

## 9. Contribution Margin

Contribution margin बताता है कि variable cost निकालने के बाद fixed cost और profit के लिए कितना बचता है।

`Contribution per Unit = Selling Price − Variable Cost per Unit`

`Contribution Margin % = Contribution per Unit ÷ Selling Price × 100`

उदाहरण: काल्पनिक selling price ₹1,000 और variable cost ₹250:

- Contribution per unit = ₹750
- Contribution margin = 75%

यह अभी net profit नहीं है। इससे fixed cost, salaries, taxes, overhead और अन्य खर्च अभी घटाने बाकी हो सकते हैं। SBA break-even guidance इसी price और variable cost के अंतर को contribution margin से जोड़ती है। [U.S. SBA — Break-even Point](https://www.sba.gov/business-guide/plan-your-business/calculate-your-startup-costs/break-even-point)

## 10. Break-Even Analysis

Break-even वह बिंदु है जहाँ कुल revenue और कुल cost बराबर हो जाते हैं—न लाभ, न हानि।

`Break-even Units = Fixed Costs ÷ (Price per Unit − Variable Cost per Unit)`

उदाहरण (केवल गणना समझाने के लिए):
- मासिक fixed costs = ₹30,000
- प्रति unit price = ₹1,000
- प्रति unit variable cost = ₹250
- contribution = ₹750

`₹30,000 ÷ ₹750 = 40 units`

इस उदाहरण में 40 units पर अनुमानित break-even होगा, यदि सभी assumptions सही हों और उसी अवधि से संबंधित हों। वास्तविक व्यवसाय में taxes, mixed products, refunds, capacity limits और semi-variable costs भी शामिल करने पड़ सकते हैं। SBA भी बताता है कि break-even calculation अनुमान है, वास्तविक accounting result नहीं। [SBA Break-even Analysis](https://www.sba.gov/business-guide/plan-your-business/calculate-your-startup-costs/break-even-point)

## 11. Value-Based Pricing

Value-based pricing ग्राहक को मिलने वाले वास्तविक लाभ से शुरू होती है, न कि केवल supplier की लागत से।

ग्राहक के लाभ का उदाहरण:
- समय की बचत;
- manual work या repeated errors में कमी;
- faster turnaround;
- बेहतर visibility या reporting;
- workflow consolidation;
- risk reduction;
- अधिक सुविधाजनक उपयोग।

Value का अनुमान लगाने के लिए customer workflow, baseline, measured outcome और customer feedback चाहिए। केवल “हमारा AI आपका समय बचाता है” कहने से quantified value सिद्ध नहीं होती।

Stripe की pricing guidance cost-based approach को provider cost से और value-based approach को customer outcome से जोड़ती है। दोनों का उपयोग साथ किया जा सकता है—cost floor और value ceiling की तरह। [Stripe — Cost-Based and Value-Based Pricing](https://stripe.com/resources/more/cost-based-and-value-based-pricing)

## 12. Customer Value का मापन

एक सरल ढाँचा:

`Customer Net Value = Measured Customer Benefit − Customer's Total Cost`

Customer's Total Cost में product price के साथ onboarding, training, integration, migration, usage charges और internal staff time भी हो सकता है।

उदाहरण:
यदि किसी संगठन का मापा गया मासिक लाभ ₹20,000 है और product, onboarding तथा internal operation का कुल खर्च ₹8,000 है, तो अनुमानित net value ₹12,000 होगी। यह उदाहरण वास्तविक customer evidence नहीं है।

यदि baseline या मापन उपलब्ध नहीं है, तो लाभ को “अभी मापा नहीं गया” कहें; काल्पनिक ROI न दिखाएँ।

## 13. Competitor-Based Pricing

Comparable alternatives की कीमतें बाजार संदर्भ देती हैं, पर उनकी तुलना समान scope पर होनी चाहिए।

तुलना में देखें:
- feature और usage limits;
- seats/accounts या API volume;
- implementation और onboarding;
- support response commitments;
- data hosting और security;
- contract term;
- taxes और platform fees;
- included/excluded services।

सिर्फ competitor का headline price देखना भ्रामक हो सकता है। Public list price, negotiated enterprise price और वास्तविक customer invoice अलग हो सकते हैं।

## 14. Pricing Models

| मॉडल | भुगतान आधार | उपयुक्त संदर्भ |
|---|---|---|
| One-time license | एक बार | standalone digital product |
| Subscription | मासिक/वार्षिक | लगातार उपलब्ध सेवा |
| Usage-based | requests, tokens, seats या volume | उपयोग बदलता हो |
| Tiered | Basic/Pro/Enterprise | अलग-अलग customer needs |
| Per-seat | प्रत्येक user | team software |
| Per-workflow | completed task | स्पष्ट task unit |
| Service package | defined deliverable/scope | सीमित मानव सहायता वाला कार्य |

हर model में billing unit, included allowance, overage, renewal, cancellation और refund terms स्पष्ट करें। SaaS pricing में cost, customer value और market research को साथ देखने की सलाह दी जाती है। [Stripe — SaaS Pricing Models](https://stripe.com/resources/more/saas-pricing-models-101)

## 15. AI Agent के लिए Usage Limits और Fair Use

AI Agent में unlimited usage का दावा जोखिमपूर्ण हो सकता है, क्योंकि model और infrastructure cost usage के साथ बढ़ सकते हैं।

नीति में स्पष्ट करें:
- included requests या usage credits;
- maximum input/output size;
- rate limits;
- concurrency;
- supported model/provider;
- failed request का billing व्यवहार;
- retry और timeout;
- overage rate या hard stop;
- abuse prevention;
- fair-use और suspension conditions।

Customer को ऐसी सीमा न बेचें जिसे system enforce या measure नहीं कर सकता।

## 16. Gross Revenue से Net Receipt तक

हर order के लिए वित्तीय प्रवाह अलग दर्ज करें:

1. Quoted amount;
2. Customer-approved amount;
3. Invoice amount;
4. Gross payment received;
5. Payment gateway/platform fee;
6. Tax withheld/collected, जहाँ लागू;
7. Refunds और chargebacks;
8. Net settlement received;
9. Direct fulfilment cost;
10. Contribution और बाद में allocated overhead।

उदाहरण:
- Customer payment received: ₹1,000
- Platform fee: ₹30
- Refund: ₹0
- Net settlement: ₹970

यह ₹970 भी net profit नहीं है; product delivery और अन्य लागतें अभी घटानी हैं। Accounting treatment और tax liability के लिए लागू भारतीय नियमों और qualified accountant की सलाह आवश्यक हो सकती है।

## 17. Revenue Recognition और Cash Collection

किसी order की स्थिति को निम्न अलग-अलग अवस्थाओं में रखें:

- Lead / enquiry;
- Quote issued;
- Quote approved;
- Order confirmed;
- Invoice issued;
- Payment pending;
- Payment received;
- Settlement reconciled;
- Delivery completed;
- Customer accepted;
- Refund / dispute / chargeback।

Advance payment, subscription, milestone और service contract में accounting recognition अलग हो सकती है। Cash received और recognized revenue हमेशा एक ही समय या समान राशि नहीं होते।

**व्यावहारिक नियम:** बैंक/platform settlement evidence के बिना रकम को settled cash न मानें। “Unknown” को zero न लिखें।

## 18. Pricing Sensitivity और Scenario Analysis

एक ही forecast पर निर्भर न रहें। कम-से-कम तीन scenarios बनाएँ:

- **Conservative:** कम orders, अधिक support cost, धीमा collection;
- **Base:** उपलब्ध evidence के आधार पर यथार्थवादी assumptions;
- **Upside:** अधिक demand या बेहतर efficiency, लेकिन इसे guarantee न मानें।

हर scenario में price, units, variable cost, fixed cost, fees, refunds और collection delay बदलकर देखें। यदि थोड़ी-सी cost वृद्धि से contribution negative हो जाता है, तो pricing model कमजोर है।

## 19. Sustainable Revenue Model

टिकाऊ आय का अर्थ केवल पहली बिक्री नहीं है। इसमें शामिल हैं:

- repeatable customer acquisition;
- predictable fulfilment cost;
- product maintenance reserve;
- customer support capacity;
- renewal/retention, यदि subscription हो;
- security and compliance upkeep;
- refunds/dispute handling;
- cash-flow planning;
- product improvement और end-of-life policy।

Recurring revenue तभी टिकाऊ है जब सेवा लगातार deliver की जा सके और renewal के समय ग्राहक को मूल्य मिलता रहे। केवल subscription बना देने से recurring income सिद्ध नहीं होती।

## 20. Pricing Governance और Approval

Pricing change नियंत्रित प्रक्रिया से हो:

1. लागत और usage data इकट्ठा करें;
2. customer value और comparable market scope जाँचें;
3. tax, platform fees और refund assumptions स्पष्ट करें;
4. proposed price और validity तय करें;
5. authorized approval दर्ज करें;
6. effective date और version record करें;
7. public listing/checkout को केवल अधिकृत स्वीकृति के बाद बदलें;
8. पुराने customers और renewals के प्रभाव को दर्ज करें।

Price version को product version और contract version से अलग पहचानें। किसी पुराने order पर बाद की price लागू न करें, जब तक अनुबंध अनुमति न देता हो।

## 21. Pricing Record का नमूना

| Field | क्या दर्ज होगा |
|---|---|
| Product ID | स्थिर पहचान |
| Product version | वास्तविक deliverable version |
| Pricing version | मूल्य सूची का version |
| Billing unit | license / month / request / task |
| List price | प्रकाशित कीमत |
| Approved price | अधिकृत ग्राहक मूल्य |
| Currency | INR आदि |
| Fixed cost allocation | अवधि और पद्धति |
| Variable cost | प्रति unit |
| Platform fee | वास्तविक/अनुमान अलग |
| Tax treatment | verified / pending review |
| Refund assumption | नीति और अनुमान |
| Customer value evidence | measured / estimated / unknown |
| Effective date | लागू तिथि |
| Approval evidence | निर्णय का रिकॉर्ड |
| Collection status | pending / received / reconciled |

## 22. SRI के लिए व्यावहारिक उपयोग

SRI के प्रत्येक वास्तविक मौजूदा product/tool/service के लिए पहले artifact और delivery cost पहचानें। फिर निम्न evidence जुटाएँ:

- वास्तविक product version और tested capability;
- प्रति order/usage API, hosting और fulfilment cost;
- license और third-party fees;
- support/maintenance effort;
- comparable alternatives और scope;
- customer outcome का प्रमाण;
- अधिकृत price approval;
- payment route, fee और settlement reconciliation।

Catalog entry या अनुमानित price को income न मानें। कोई भी SRI price प्रकाशित या लागू करने से पहले वास्तविक लागत, rights, delivery readiness और आवश्यक approval होना चाहिए।

यह लेख SRI की किसी वस्तु की वास्तविक कीमत निर्धारित नहीं करता और न ही किसी बिक्री या आय का दावा करता है। जहाँ लागत या market evidence उपलब्ध नहीं, वहाँ स्थिति NOT MEASURED / NOT VERIFIED रखनी चाहिए।

## 23. निष्कर्ष

मजबूत pricing का क्रम है:

**वास्तविक लागत → प्रति-इकाई economics → contribution margin → break-even → customer value → market comparison → approved price → actual collection → net settlement → sustainable profit।**

किसी उत्पाद की सही कीमत वह नहीं जो केवल spreadsheet में अच्छी दिखे; वह कीमत है जो ग्राहक के लिए उचित, supplier के लिए टिकाऊ, प्रमाण से समर्थित और वास्तविक delivery के अनुरूप हो।

## सार्वजनिक संदर्भ

1. [U.S. Small Business Administration — Break-even Point](https://www.sba.gov/business-guide/plan-your-business/calculate-your-startup-costs/break-even-point)
2. [Stripe — Cost-Based and Value-Based Pricing](https://stripe.com/resources/more/cost-based-and-value-based-pricing)
3. [Stripe — SaaS Pricing Models](https://stripe.com/resources/more/saas-pricing-models-101)
4. [NIST — AI Risk Management Framework 1.0](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
5. [NIST — AI RMF Measure Playbook](https://airc.nist.gov/airmf-resources/playbook/measure/)

---
**श्रृंखला स्थिति:** भाग 203 नया हिंदी शैक्षिक लेख है; इसे पुराने मूल संवाद का शब्दशः पुनर्प्राप्त पाठ नहीं कहा जा रहा।
