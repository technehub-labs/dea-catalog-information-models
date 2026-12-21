# Information Model Portfolio Assessment Register

**Population baseline:** 74 canonical Information Model records and 74 paired model artefacts, as reported by the committed catalogue index at the time this register was established.  
**Assessment method:** [Information Model Quality Standard](MODEL-QUALITY-STANDARD.md).  
**Status:** Initial inventory and triage only; no model is declared semantically complete by this register.

## 1. How to read this register

The attribute inventory and preliminary profile are a mechanical screening of the current artefacts. They are **not** quality scores and do not determine whether a model is fit for purpose.

- **Template-minimal:** the artefact follows the recurring generated-identifier, `name`, `lifecycleState`, `ecfClassification` pattern. This is a high-priority review signal, not an automatic rejection.
- **Template with generic extension:** the recurring pattern is supplemented by one or more broad references/classifications such as `customerRef`, `resourceRefs`, `productRefs`, `counterpartyRef` or `supportsServices`. Their semantics and necessity require review.
- **Domain-specific starting point:** the current artefact contains recognisably domain-specific elements. This is a starting point for assessment, not a presumption of completeness.

The register intentionally does not prescribe missing attributes. Proposed enrichment must be grounded in the Business Object definition and supporting domain evidence.

## 2. Portfolio inventory

| Information Model | Canonical Business Object | Model artefact | Attribute count | Current attribute inventory | Initial screening profile | Assessment |
|---|---|---|---:|---|---|---|
| `dea:information-model-application-eewde8` | `objects:object-application-eewde8` | [`models/application-eewde8.yaml`](../models/application-eewde8.yaml) | 4 | `applicationeewde8Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-asset-w887xr` | `objects:object-asset-w887xr` | [`models/asset-w887xr.yaml`](../models/asset-w887xr.yaml) | 4 | `assetw887xrId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-audit-finding-jd44zy` | `objects:object-audit-finding-jd44zy` | [`models/audit-finding-jd44zy.yaml`](../models/audit-finding-jd44zy.yaml) | 4 | `auditfindingjd44zyId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-benefit-entitlement-yx4ckm` | `objects:object-benefit-entitlement-yx4ckm` | [`models/benefit-entitlement-yx4ckm.yaml`](../models/benefit-entitlement-yx4ckm.yaml) | 4 | `benefitentitlementyx4ckmId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-bill-of-material-9skzte` | `objects:object-bill-of-material-9skzte` | [`models/bill-of-material-9skzte.yaml`](../models/bill-of-material-9skzte.yaml) | 5 | `billofmaterial9skzteId`, `name`, `lifecycleState`, `ecfClassification`, `supportsServices` | Template with generic extension | Not assessed |
| `dea:information-model-budget-h77u8h` | `objects:object-budget-h77u8h` | [`models/budget-h77u8h.yaml`](../models/budget-h77u8h.yaml) | 4 | `budgeth77u8hId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-business-case-et8p4e` | `objects:object-business-case-et8p4e` | [`models/business-case-et8p4e.yaml`](../models/business-case-et8p4e.yaml) | 4 | `businesscaseet8p4eId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-candidate-party-s8q2mk` | `objects:object-candidate-party-s8q2mk` | [`models/candidate-party-s8q2mk.yaml`](../models/candidate-party-s8q2mk.yaml) | 4 | `candidatepartys8q2mkId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-care-encounter-8enzdc` | `objects:object-care-encounter-8enzdc` | [`models/care-encounter-8enzdc.yaml`](../models/care-encounter-8enzdc.yaml) | 6 | `careencounter8enzdcId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-citizen-2xqsse` | `objects:object-citizen-2xqsse` | [`models/citizen-2xqsse.yaml`](../models/citizen-2xqsse.yaml) | 4 | `citizen2xqsseId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-configuration-item-tsn3ex` | `objects:object-configuration-item-tsn3ex` | [`models/configuration-item-tsn3ex.yaml`](../models/configuration-item-tsn3ex.yaml) | 4 | `configurationitemtsn3exId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-consent-record-gacq7d` | `objects:object-consent-record-gacq7d` | [`models/consent-record-gacq7d.yaml`](../models/consent-record-gacq7d.yaml) | 5 | `consentrecordgacq7dId`, `name`, `lifecycleState`, `ecfClassification`, `counterpartyRef` | Template with generic extension | Not assessed |
| `dea:information-model-contract-w24y9z` | `objects:object-contract-w24y9z` | [`models/contract-w24y9z.yaml`](../models/contract-w24y9z.yaml) | 5 | `contractw24y9zId`, `name`, `lifecycleState`, `ecfClassification`, `counterpartyRef` | Template with generic extension | Not assessed |
| `dea:information-model-course-section-j4fdpq` | `objects:object-course-section-j4fdpq` | [`models/course-section-j4fdpq.yaml`](../models/course-section-j4fdpq.yaml) | 6 | `coursesectionj4fdpqId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-coverage-area-vf8sfv` | `objects:object-coverage-area-vf8sfv` | [`models/coverage-area-vf8sfv.yaml`](../models/coverage-area-vf8sfv.yaml) | 5 | `coverageareavf8sfvId`, `name`, `lifecycleState`, `ecfClassification`, `supportsServices` | Template with generic extension | Not assessed |
| `dea:information-model-credit-note-k6nktp` | `objects:object-credit-note-k6nktp` | [`models/credit-note-k6nktp.yaml`](../models/credit-note-k6nktp.yaml) | 4 | `creditnotek6nktpId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-customer` | `objects:object-customer-2qvphc` | [`models/customer.yaml`](../models/customer.yaml) | 7 | `customerId`, `partyType`, `name`, `contactPoints`, `segments`, `status`, `externalRefs` | Domain-specific starting point | Enrichment required |
| `dea:information-model-deposit-account-u6hdbe` | `objects:object-deposit-account-u6hdbe` | [`models/deposit-account-u6hdbe.yaml`](../models/deposit-account-u6hdbe.yaml) | 4 | `depositaccountu6hdbeId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-education-program-n6mp9m` | `objects:object-education-program-n6mp9m` | [`models/education-program-n6mp9m.yaml`](../models/education-program-n6mp9m.yaml) | 5 | `educationprogramn6mp9mId`, `name`, `lifecycleState`, `ecfClassification`, `productRefs` | Template with generic extension | Not assessed |
| `dea:information-model-employee-phbzym` | `objects:object-employee-phbzym` | [`models/employee-phbzym.yaml`](../models/employee-phbzym.yaml) | 4 | `employeephbzymId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-environment-npd5vt` | `objects:object-environment-npd5vt` | [`models/environment-npd5vt.yaml`](../models/environment-npd5vt.yaml) | 4 | `environmentnpd5vtId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-feature-flag-p5gzf7` | `objects:object-feature-flag-p5gzf7` | [`models/feature-flag-p5gzf7.yaml`](../models/feature-flag-p5gzf7.yaml) | 4 | `featureflagp5gzf7Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-forecast-um3az3` | `objects:object-forecast-um3az3` | [`models/forecast-um3az3.yaml`](../models/forecast-um3az3.yaml) | 4 | `forecastum3az3Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-goal-h2zfhv` | `objects:object-goal-h2zfhv` | [`models/goal-h2zfhv.yaml`](../models/goal-h2zfhv.yaml) | 4 | `goalh2zfhvId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-grant-nhdwg9` | `objects:object-grant-nhdwg9` | [`models/grant-nhdwg9.yaml`](../models/grant-nhdwg9.yaml) | 4 | `grantnhdwg9Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-improvement-proposal-cwcz6m` | `objects:object-improvement-proposal-cwcz6m` | [`models/improvement-proposal-cwcz6m.yaml`](../models/improvement-proposal-cwcz6m.yaml) | 4 | `improvementproposalcwcz6mId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-incident-wudf9s` | `objects:object-incident-wudf9s` | [`models/incident-wudf9s.yaml`](../models/incident-wudf9s.yaml) | 4 | `incidentwudf9sId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-insurance-claim-g5mag3` | `objects:object-insurance-claim-g5mag3` | [`models/insurance-claim-g5mag3.yaml`](../models/insurance-claim-g5mag3.yaml) | 6 | `insuranceclaimg5mag3Id`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-interconnect-agreement-dvq2ce` | `objects:object-interconnect-agreement-dvq2ce` | [`models/interconnect-agreement-dvq2ce.yaml`](../models/interconnect-agreement-dvq2ce.yaml) | 5 | `interconnectagreementdvq2ceId`, `name`, `lifecycleState`, `ecfClassification`, `counterpartyRef` | Template with generic extension | Not assessed |
| `dea:information-model-invoice` | `objects:object-invoice-z3fwgb` | [`models/invoice.yaml`](../models/invoice.yaml) | 8 | `invoiceId`, `issuedDate`, `dueDate`, `accountRef`, `lineItems`, `totalAmount`, `currency`, `status` | Domain-specific starting point | Not assessed |
| `dea:information-model-journal-entry-khck7r` | `objects:object-journal-entry-khck7r` | [`models/journal-entry-khck7r.yaml`](../models/journal-entry-khck7r.yaml) | 4 | `journalentrykhck7rId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-lessons-learned-pvcj26` | `objects:object-lessons-learned-pvcj26` | [`models/lessons-learned-pvcj26.yaml`](../models/lessons-learned-pvcj26.yaml) | 4 | `lessonslearnedpvcj26Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-license-na3j53` | `objects:object-license-na3j53` | [`models/license-na3j53.yaml`](../models/license-na3j53.yaml) | 5 | `licensena3j53Id`, `name`, `lifecycleState`, `ecfClassification`, `counterpartyRef` | Template with generic extension | Not assessed |
| `dea:information-model-loan-byjy28` | `objects:object-loan-byjy28` | [`models/loan-byjy28.yaml`](../models/loan-byjy28.yaml) | 4 | `loanbyjy28Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-manufacturing-lot-pkbqev` | `objects:object-manufacturing-lot-pkbqev` | [`models/manufacturing-lot-pkbqev.yaml`](../models/manufacturing-lot-pkbqev.yaml) | 5 | `manufacturinglotpkbqevId`, `name`, `lifecycleState`, `ecfClassification`, `supportsServices` | Template with generic extension | Not assessed |
| `dea:information-model-member-vbxqke` | `objects:object-member-vbxqke` | [`models/member-vbxqke.yaml`](../models/member-vbxqke.yaml) | 4 | `membervbxqkeId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-network-asset-wee4fw` | `objects:object-network-asset-wee4fw` | [`models/network-asset-wee4fw.yaml`](../models/network-asset-wee4fw.yaml) | 5 | `networkassetwee4fwId`, `name`, `lifecycleState`, `ecfClassification`, `supportsServices` | Template with generic extension | Not assessed |
| `dea:information-model-offboarding-plan-djz4md` | `objects:object-offboarding-plan-djz4md` | [`models/offboarding-plan-djz4md.yaml`](../models/offboarding-plan-djz4md.yaml) | 4 | `offboardingplandjz4mdId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-onboarding-program-mrun5r` | `objects:object-onboarding-program-mrun5r` | [`models/onboarding-program-mrun5r.yaml`](../models/onboarding-program-mrun5r.yaml) | 4 | `onboardingprogrammrun5rId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-order` | `objects:object-order-bpy4g4` | [`models/order.yaml`](../models/order.yaml) | 7 | `orderId`, `orderDate`, `customerRef`, `orderLines`, `status`, `requestedFulfilmentDate`, `totalValue` | Domain-specific starting point | Not assessed |
| `dea:information-model-partner-cfhqx9` | `objects:object-partner-cfhqx9` | [`models/partner-cfhqx9.yaml`](../models/partner-cfhqx9.yaml) | 4 | `partnercfhqx9Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-party-credential-kaqfq8` | `objects:object-party-credential-kaqfq8` | [`models/party-credential-kaqfq8.yaml`](../models/party-credential-kaqfq8.yaml) | 4 | `partycredentialkaqfq8Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-patient-w8ry62` | `objects:object-patient-w8ry62` | [`models/patient-w8ry62.yaml`](../models/patient-w8ry62.yaml) | 4 | `patientw8ry62Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-payment-kgsvrg` | `objects:object-payment-kgsvrg` | [`models/payment-kgsvrg.yaml`](../models/payment-kgsvrg.yaml) | 4 | `paymentkgsvrgId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-performance-review-k3k7n6` | `objects:object-performance-review-k3k7n6` | [`models/performance-review-k3k7n6.yaml`](../models/performance-review-k3k7n6.yaml) | 4 | `performancereviewk3k7n6Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-policy-nd2t4y` | `objects:object-policy-nd2t4y` | [`models/policy-nd2t4y.yaml`](../models/policy-nd2t4y.yaml) | 5 | `policynd2t4yId`, `name`, `lifecycleState`, `ecfClassification`, `counterpartyRef` | Template with generic extension | Not assessed |
| `dea:information-model-prepaid-balance-k65673` | `objects:object-prepaid-balance-k65673` | [`models/prepaid-balance-k65673.yaml`](../models/prepaid-balance-k65673.yaml) | 4 | `prepaidbalancek65673Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-price-list-4bk48j` | `objects:object-price-list-4bk48j` | [`models/price-list-4bk48j.yaml`](../models/price-list-4bk48j.yaml) | 5 | `pricelist4bk48jId`, `name`, `lifecycleState`, `ecfClassification`, `productRefs` | Template with generic extension | Not assessed |
| `dea:information-model-product-dkf9gb` | `objects:object-product-dkf9gb` | [`models/product-dkf9gb.yaml`](../models/product-dkf9gb.yaml) | 5 | `productdkf9gbId`, `name`, `lifecycleState`, `ecfClassification`, `productRefs` | Template with generic extension | Not assessed |
| `dea:information-model-production-machine-j5z9kv` | `objects:object-production-machine-j5z9kv` | [`models/production-machine-j5z9kv.yaml`](../models/production-machine-j5z9kv.yaml) | 5 | `productionmachinej5z9kvId`, `name`, `lifecycleState`, `ecfClassification`, `supportsServices` | Template with generic extension | Not assessed |
| `dea:information-model-project-5hgzd3` | `objects:object-project-5hgzd3` | [`models/project-5hgzd3.yaml`](../models/project-5hgzd3.yaml) | 4 | `project5hgzd3Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-public-case-ae4yg8` | `objects:object-public-case-ae4yg8` | [`models/public-case-ae4yg8.yaml`](../models/public-case-ae4yg8.yaml) | 6 | `publiccaseae4yg8Id`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-purchase-order-qf4tfa` | `objects:object-purchase-order-qf4tfa` | [`models/purchase-order-qf4tfa.yaml`](../models/purchase-order-qf4tfa.yaml) | 6 | `purchaseorderqf4tfaId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-quote-gnngfe` | `objects:object-quote-gnngfe` | [`models/quote-gnngfe.yaml`](../models/quote-gnngfe.yaml) | 6 | `quotegnngfeId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-release-candidate-wed4tk` | `objects:object-release-candidate-wed4tk` | [`models/release-candidate-wed4tk.yaml`](../models/release-candidate-wed4tk.yaml) | 4 | `releasecandidatewed4tkId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-requirement-9ukadu` | `objects:object-requirement-9ukadu` | [`models/requirement-9ukadu.yaml`](../models/requirement-9ukadu.yaml) | 6 | `requirement9ukaduId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-retail-store-6kzkfj` | `objects:object-retail-store-6kzkfj` | [`models/retail-store-6kzkfj.yaml`](../models/retail-store-6kzkfj.yaml) | 5 | `retailstore6kzkfjId`, `name`, `lifecycleState`, `ecfClassification`, `supportsServices` | Template with generic extension | Not assessed |
| `dea:information-model-return-uwz79t` | `objects:object-return-uwz79t` | [`models/return-uwz79t.yaml`](../models/return-uwz79t.yaml) | 6 | `returnuwz79tId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-service-instance-j5uxmb` | `objects:object-service-instance-j5uxmb` | [`models/service-instance-j5uxmb.yaml`](../models/service-instance-j5uxmb.yaml) | 6 | `serviceinstancej5uxmbId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-service-number-6axyb2` | `objects:object-service-number-6axyb2` | [`models/service-number-6axyb2.yaml`](../models/service-number-6axyb2.yaml) | 5 | `servicenumber6axyb2Id`, `name`, `lifecycleState`, `ecfClassification`, `supportsServices` | Template with generic extension | Not assessed |
| `dea:information-model-service-q8w4ce` | `objects:object-service-q8w4ce` | [`models/service-q8w4ce.yaml`](../models/service-q8w4ce.yaml) | 5 | `serviceq8w4ceId`, `name`, `lifecycleState`, `ecfClassification`, `productRefs` | Template with generic extension | Not assessed |
| `dea:information-model-shipment-mb7wgn` | `objects:object-shipment-mb7wgn` | [`models/shipment-mb7wgn.yaml`](../models/shipment-mb7wgn.yaml) | 6 | `shipmentmb7wgnId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-sim-profile-ja8k4x` | `objects:object-sim-profile-ja8k4x` | [`models/sim-profile-ja8k4x.yaml`](../models/sim-profile-ja8k4x.yaml) | 4 | `simprofileja8k4xId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-stock-keeping-unit-x6rq8r` | `objects:object-stock-keeping-unit-x6rq8r` | [`models/stock-keeping-unit-x6rq8r.yaml`](../models/stock-keeping-unit-x6rq8r.yaml) | 5 | `stockkeepingunitx6rq8rId`, `name`, `lifecycleState`, `ecfClassification`, `productRefs` | Template with generic extension | Not assessed |
| `dea:information-model-subscriber-muj94k` | `objects:object-subscriber-muj94k` | [`models/subscriber-muj94k.yaml`](../models/subscriber-muj94k.yaml) | 4 | `subscribermuj94kId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-subscription-3v98yb` | `objects:object-subscription-3v98yb` | [`models/subscription-3v98yb.yaml`](../models/subscription-3v98yb.yaml) | 5 | `subscription3v98ybId`, `name`, `lifecycleState`, `ecfClassification`, `productRefs` | Template with generic extension | Not assessed |
| `dea:information-model-sunset-plan-34225t` | `objects:object-sunset-plan-34225t` | [`models/sunset-plan-34225t.yaml`](../models/sunset-plan-34225t.yaml) | 4 | `sunsetplan34225tId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-supplier-g7m7fu` | `objects:object-supplier-g7m7fu` | [`models/supplier-g7m7fu.yaml`](../models/supplier-g7m7fu.yaml) | 4 | `supplierg7m7fuId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Enrichment required |
| `dea:information-model-tariff-plan-ah5q9f` | `objects:object-tariff-plan-ah5q9f` | [`models/tariff-plan-ah5q9f.yaml`](../models/tariff-plan-ah5q9f.yaml) | 5 | `tariffplanah5q9fId`, `name`, `lifecycleState`, `ecfClassification`, `productRefs` | Template with generic extension | Not assessed |
| `dea:information-model-tax-record-zwqfpa` | `objects:object-tax-record-zwqfpa` | [`models/tax-record-zwqfpa.yaml`](../models/tax-record-zwqfpa.yaml) | 4 | `taxrecordzwqfpaId`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-ticket-2cudww` | `objects:object-ticket-2cudww` | [`models/ticket-2cudww.yaml`](../models/ticket-2cudww.yaml) | 6 | `ticket2cudwwId`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |
| `dea:information-model-training-program-r8fpt3` | `objects:object-training-program-r8fpt3` | [`models/training-program-r8fpt3.yaml`](../models/training-program-r8fpt3.yaml) | 4 | `trainingprogramr8fpt3Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-transformation-plan-mpsz65` | `objects:object-transformation-plan-mpsz65` | [`models/transformation-plan-mpsz65.yaml`](../models/transformation-plan-mpsz65.yaml) | 4 | `transformationplanmpsz65Id`, `name`, `lifecycleState`, `ecfClassification` | Template-minimal | Not assessed |
| `dea:information-model-usage-record-nax3b6` | `objects:object-usage-record-nax3b6` | [`models/usage-record-nax3b6.yaml`](../models/usage-record-nax3b6.yaml) | 6 | `usagerecordnax3b6Id`, `name`, `lifecycleState`, `ecfClassification`, `customerRef`, `resourceRefs` | Template with generic extension | Not assessed |

## 3. Party-Relationship tranche 1

The initial evidence-based review of Candidate, Citizen, Customer, Employee, Member, Partner, Patient, Subscriber and Supplier is recorded in [Party-Relationship Tranche 1 Assessment](assessments/PARTY-RELATIONSHIP-TRANCHE-1.md). All nine are marked **Enrichment required**; this does not revoke canonical status or authorise unsupported additions. The assessment records D1–D7 scores, confirmed findings and open corroboration questions.

## 4. Assessment status vocabulary

Use one of the following status values after review:

- `Not assessed` — no substantive review has been completed.
- `In review` — evidence and semantics are being assessed.
- `Fit for declared purpose` — mandatory representation checks pass and relevant quality dimensions are adequate.
- `Enrichment required` — grounded model, material semantic gaps.
- `Rework required` — material scope, grounding or design defect.
- `Evidence hold` — evidence is insufficient to support material semantics or canonical reliance.
- `Representation defect` — mandatory record/artefact/relationship integrity checks fail.

## 5. Required review evidence

For each row, the review must examine at least:

1. The canonical Business Object record and its direct relationships.
2. The Information Model record and its per-record README.
3. The paired model artefact, including definitions, types, cardinalities and constraints.
4. The model's provenance sources and evidence rationale.
5. Relevant domain processes, capabilities, chain neighbours or producing artefacts where they materially inform the model.
6. Any existing Data Entity or Information Asset references, without inventing downstream targets.

Record the D1–D7 scores and rationale in the assessment notes or a linked review artifact. Keep unresolved questions distinct from confirmed defects.

## 6. Priority and sequencing

The first review tranche should start with the template-minimal models, then assess template-with-extension models, then conduct a deeper review of the richer Customer, Order and Invoice models. This ordering is a triage heuristic only; a domain-critical model may be brought forward where its operational importance or evidence availability warrants it.

Related models should be reviewed as a domain group where they share parties, products, services, resources, agreements, financial transactions or lifecycle concepts. Do not enrich a single model in isolation if the change affects shared semantics.

## 7. Change control

This register is an assessment aid, not a second catalogue index. Do not hand-edit canonical model facts here as a substitute for updating their source record and artefact. Once a finding is accepted, implement it through a focused change request in the owning catalogue, preserve provenance, regenerate the catalogue index and run all relevant validation.
