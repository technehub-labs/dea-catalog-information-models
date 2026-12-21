# Party-Relationship Information Model Corroboration — Tranche 1

**Review date:** 2026-12-21  
**Scope:** Candidate, Citizen, Customer, Employee, Member, Partner, Patient, Subscriber and Supplier  
**Purpose:** Corroborate the initial assessment against canonical Business Objects, Business Capabilities, referenced Business Processes and adjacent Business Objects before any model remediation is proposed.  
**Status:** Evidence review; no canonical model facts or admission rules are changed by this document.

## 1. Executive conclusion

The initial assessment's central finding is confirmed: eight models share a generic four-element pattern that does not express the distinguishing semantics in their respective Business Object definitions. Customer is more developed, but several of its concepts remain under-specified.

The corroboration pass also establishes an important evidence-quality limitation:

- The Business Capability records reviewed are canonical and active. They provide useful evidence about enterprise abilities and model boundaries.
- The Business Process records referenced by the nine Business Objects are verifiable, but the inspected records currently carry both `lifecycle_status: candidate` and `status: candidate`. They are therefore working context, not reviewed/canonical corroboration on which to base canonical model enrichment.
- The Business Object descriptions remain the strongest current canonical domain evidence for the nine model scopes. They establish the concepts and their stated distinctions, but generally do not establish detailed attribute, identifier, relationship, state or temporal semantics.
- Several adjacent Business Objects make the intended boundaries clearer, but their records do not currently assert typed relationships to the party records. Do not infer those relationships from prose alone.

**Decision:** Do not yet raise attribute-level remediation CRs. First obtain or promote the missing domain evidence and resolve the identified model-boundary questions with the relevant domain owners. The confirmed representation issues can be prepared as a shared remediation proposal once their normative treatment is agreed.

## 2. Normative basis reconfirmed

The review used the following repository and metamodel rules:

1. [Foundations](../FOUNDATIONS.md) require verifiable evidence, canonical relationship targets and an evidence ladder of candidate → corroborated → reviewed → canonical. Cross-catalogue references are asserted only against canonical targets.
2. [Record Documentation Standard](../RECORD-STANDARD.md) requires a record/artifact pair, semantic provenance and a committed artifact. The artifact contract requires each attribute to carry a name, type, cardinality and one-sentence definition.
3. [Information Model Quality Standard](../MODEL-QUALITY-STANDARD.md) assesses fit to declared scope, not field count; distinguishes domain information from catalogue identity, provenance and ECF metadata; and prohibits invented enrichment.
4. The normative [InformationModel JSON Schema](https://github.com/technehub-labs/dea-metamodel/blob/main/schemas/entities/information-model.json) requires only `id`, `name`, `type` and `version` at the base schema level. It provides optional `model_form`, `model_scope` and typed `relationships`. It does not require ECF classification as an Information Model domain attribute.

All nine current artifacts declare `model_form: conceptual`. Their assessment must therefore focus on meaningful concepts, principal relationships and important business rules at conceptual level; it must not demand physical storage design or schema-level detail merely because the artifact includes typed attribute entries.

## 3. Cross-cutting findings

### 3.1 The repeated identifier is a catalogue-derived value, not an evidenced business identifier

Eight artifacts use identifiers constructed from their catalogue slug, for example `employeephbzymId`, and describe them as system-wide unique. The reviewed Business Object and Capability evidence does not establish an issuing authority, identifier namespace, uniqueness scope, persistence, reuse policy or identity resolution rules.

The current claim of system-wide uniqueness is therefore unsupported. The catalogue identifier must not be treated as the domain identifier by default. The correct domain treatment remains open until authoritative source-system or domain-owner evidence establishes whether the concept has its own identifier, multiple identifiers, or relies on a shared Party identity.

Customer's `customerId` is not slug-derived, but its definition also claims system-wide uniqueness without identifying its authority, namespace or scope. The Customer model's non-reuse constraint is a useful existing rule, but it does not by itself establish the identifier scheme.

### 3.2 ECF classification is architectural metadata, not established party information

The eight template artifacts include `ecfClassification`, duplicating ECF domain, stage and object-class context. The Information Model quality standard explicitly separates ECF classification from domain information, and neither the reviewed Business Object definitions nor the relevant Capability definitions establish this classification as information intrinsic to a party.

This is a confirmed model-content concern. The classification should not be retained as a domain attribute by default. Any removal should be handled as a controlled artifact correction, preserving ECF classification in its proper catalogue/metamodel location rather than discarding it.

### 3.3 The single-value state is not a domain lifecycle model

The eight template artifacts define `lifecycleState` as `enum: active`, with the definition referring back to the canonical Business Object's current state history. The Business Object records themselves use `current_state: active` and `lifecycle_status: active`; these are record-level facts, not evidence of the lifecycle of a Candidate, Citizen, Employee, Member, Partner, Patient, Subscriber or Supplier as a domain concept.

The Candidate's ECF stage is `conceive`, while the other eight are classified at `operate`; ECF stage must not be converted into a party lifecycle state. The process records also describe different relationship lifecycles, but those process records are currently candidate.

No domain state vocabulary, transitions, effective-time rules or history policy can yet be canonicalised for the eight template models.

### 3.4 Generic `name` remains under-defined

The eight template models describe `name` as a display name or label. The reviewed evidence does not establish what is being named, how person and organisation forms differ, whether legal/trading/preferred names are in scope, or how multilingual and temporal name variation should be handled.

Customer's `name` is mandatory and described as its primary display name, but the same qualification questions remain. Do not infer a universal Party name structure from Customer.

### 3.5 Conceptual scope and relationship modelling

The eight template models declare `model_scope: Party & Relationship domain`, although each represents a distinct party concept. This is a broad portfolio context rather than a clearly expressed concept boundary. Customer uses `Customer domain`. The scope wording should be reviewed for consistency, but must not be changed until the intended meaning of `model_scope` and the repository's chain-position vocabulary are confirmed.

The reviewed adjacent Business Object records generally have no typed relationships declared. Their descriptions can reveal boundary questions, but do not authorize new `relationships` entries by themselves.

## 4. Capability corroboration

The following canonical, active capabilities were inspected:

| Capability | Relevant definition/boundary | What it supports | What it does not establish |
|---|---|---|---|
| Customer Management (`capabilities:capability-customer-management-f3n8wb`) | Establishes, develops and ends relationships with those the enterprise serves. Its specialization boundary names subscriber, citizen, member and patient as forms of who the customer is. | Confirms a shared relationship-management ability can act across these party specializations. | Does not define a universal Party information structure, common attributes, identifier scheme or lifecycle. |
| Workforce Management (`capabilities:capability-workforce-management-9e8d8s`) | Acquires, develops, deploys and releases the enterprise workforce, including human and artificial agents. | Supports Employee's workforce context and the acquire/develop/deploy/release capability boundary. | Does not define Employee versus Employment Relationship, Position, Assignment or Compensation information. |
| Partner Management (`capabilities:capability-partner-management-cp3vdb`) | Establishes and maintains relationships with peer-cooperation entities; distinguishes a partnership agreement as an artifact. | Supports Partner as a peer relationship party and clarifies the agreement boundary. | Does not define partner-role, joint-arrangement, agreement or validity-period attributes. |
| Supplier Management (`capabilities:capability-supplier-management-d6fuj4`) | Establishes, maintains and ends supplier relationships; distinguishes sourcing/procurement execution. | Supports Supplier as a party in a managed supply relationship. | Does not define qualification, tax identity, payment arrangement or performance information. |
| Sourcing and Procurement (`capabilities:capability-sourcing-and-procurement-esucp4`) | Acquires goods and services; explicitly distinguishes supplier relationship management. | Supports the boundary between Supplier and acquisition execution. | Does not define the Supplier party model. |
| Subscription and Service Management (`capabilities:capability-subscription-and-service-management-p3n8rt`) | Manages subscriber and service-instance lifecycle from order through activation, change, suspension and retirement. Its `business_object` is Subscriber. | Provides stronger canonical capability context for Subscriber and the separate Service Instance concept. | It is not currently listed in the Subscriber Business Object's `capabilities_consumed`; that cross-catalogue binding must not be silently assumed or backfilled by this assessment. |

The capability records are useful corroboration of enterprise abilities and boundaries. They are not a substitute for evidence of the information held by each party concept.

## 5. Process evidence quality and coverage

The process identifiers referenced by the nine Business Objects were resolved in `dea-catalog-business-processes`. Every inspected referenced process currently has `lifecycle_status: candidate` and `status: candidate`, even where an owner is shown as confirmed. Under the Foundations evidence ladder, these records are not yet reviewed/canonical process evidence.

| Business Object | Referenced process records inspected | Evidence assessment |
|---|---|---|
| Candidate | Develop Customer Strategy; Develop Market Intelligence | Candidate-stage records concern customer/market strategy and demand framing. They do not substantiate candidate qualification, conversion/rejection outcomes or candidate identity semantics. |
| Citizen | No `processes_involved` reference on the Citizen record | The description mentions service intake, case and benefit processes, but those links are not asserted on the Citizen record. |
| Customer | Manage Customer Relationship; Develop Customer Strategy | The lifecycle narrative is useful context, but the process records remain candidate. They do not settle customer identifier, contact-point, segment or status semantics. |
| Employee | Operate Payroll and Benefits; Execute Payroll | These are candidate process records. They establish payroll context, not the boundary between Employee and Employment Relationship, Position or Assignment. |
| Member | Operate Customer Retention Programs | Candidate-stage customer-retention process; it does not substantiate membership rights, obligations, term, renewal or lapse semantics. |
| Partner | No `processes_involved` reference on the Partner record | The description refers to partner lifecycle and joint-operation processes, but does not bind them to canonical process IDs. |
| Patient | Operate Service Delivery | Candidate-stage process with a broad service-delivery scope. It does not substantiate clinical/patient-administration information semantics. |
| Subscriber | Manage Customer Relationship; Onboard Regulated Party Relationship | Both process records are candidate. Neither resolves subscriber versus subscription lifecycle or subscriber versus payer identity. |
| Supplier | Operate Procurement Cycle; Run Accounts Payable | Both process records are candidate. They provide acquisition/payment context, but not supplier qualification, supplier identity, tax or performance semantics. |

**Required evidence action:** have the relevant Business Process Owners review and progress the material process records through the process catalogue's governance/evidence ladder before relying on them as corroboration. Where a Business Object description asserts process context but has no canonical process relationship, resolve that gap through its own governed change path.

## 6. Model-specific corroboration and open boundaries

### Candidate

- **Canonical evidence:** Candidate is a prospective party before conversion into Customer, Supplier, Member or Partner, or rejection; it is stage-native to `conceive`.
- **Capability:** Customer Management is linked, but its general relationship-management definition does not define candidate qualification.
- **Process limitation:** the two linked process records are customer strategy and market intelligence, both candidate; neither is a qualification/conversion process.
- **Open boundary:** Candidate identity before conversion; qualification evidence and outcome ownership; conversion/rejection history; whether the resulting party identity is retained or linked. No candidate-specific attribute is approved by this finding.

### Citizen

- **Canonical evidence:** Citizen is an individual in the jurisdiction served and is described as the public-sector counterpart of Customer.
- **Capability:** Customer Management's specialization boundary includes Citizen as a party form, but no jurisdictional identity or eligibility semantics are defined.
- **Process limitation:** no process IDs are linked from the Citizen record. Case and Benefit are separate Business Objects with their own process/capability context.
- **Open boundary:** distinguish jurisdictional/citizenship status from service eligibility, case participation and benefit entitlement. Any sensitive personal information requires a defined purpose and authoritative evidence.

### Customer

- **Canonical evidence:** Customer is an external party buying or consuming enterprise products/services; acquisition, retention and relationship-management processes create/update it.
- **Capability:** Customer Management directly owns the broad relationship-management ability.
- **Process limitation:** Manage Customer Relationship and Develop Customer Strategy are candidate records.
- **Adjacent concepts:** Subscriber is explicitly distinct from the commercial Customer who may be payer. Subscription is an offering arrangement; Service Instance is a running subscription of one service to one subscriber. These records currently do not declare typed relationships to Customer.
- **Open boundary:** identifier namespace/scope; person/organisation naming; contact-point type, purpose, verification and temporal semantics; segment vocabulary authority; status transitions/history; Customer versus Subscriber, payer, account, contract and service recipient. The existing `chain_position: party` versus README `party-lifecycle` wording remains a vocabulary decision, not an attribute issue.

### Employee

- **Canonical evidence:** Employee is an individual engaged under an employment relationship; the description cites hiring, payroll, time and development.
- **Capability:** Workforce Management defines the ability to acquire, develop, deploy and release the workforce.
- **Process limitation:** payroll-related process records are candidate.
- **Open boundary:** separate Employee party identity from the Employment Relationship and from Position, Assignment and Compensation. The reviewed sources do not establish those structures or whether concurrent engagements are in scope.

### Member

- **Canonical evidence:** Member may be an individual or entity holding membership with rights and obligations beyond a commercial relationship.
- **Capability:** Customer Management names Member as a specialization of the party served.
- **Process limitation:** the linked retention process is candidate and is not membership-specific.
- **Open boundary:** determine whether Membership is a distinct relationship/object with its own class, term, rights, obligations, renewal and lapse history. Do not place membership terms in the Member party model without an explicit ownership decision.

### Partner

- **Canonical evidence:** Partner is an external party collaborating in a joint-value arrangement, neither purely demand-side nor purely supply-side.
- **Capability:** Partner Management is canonical and active; it distinguishes partner relationship management from the partnership agreement artifact and supplier/customer management.
- **Process limitation:** no process IDs are linked from the Partner record.
- **Adjacent concept:** Interconnect Agreement is a telecom-specific partner contract, but the reviewed Business Object records do not declare a typed Partner-to-Agreement relationship.
- **Open boundary:** distinguish Partner party identity from Partnership/Agreement/Joint Arrangement, and establish where partner roles, responsibilities, scope and validity periods are governed.

### Patient

- **Canonical evidence:** Patient is an individual receiving care; the Business Object description names admission, treatment and discharge.
- **Capability:** Customer Management is linked. The inspected capability set did not provide a distinct canonical care-delivery capability record for this review.
- **Process limitation:** the linked Operate Service Delivery process is candidate and broad; it is not clinical process corroboration.
- **Adjacent concept:** Treatment is defined as a clinical interaction between a care provider and Patient. The Treatment record does not declare a typed relationship to Patient.
- **Open boundary:** distinguish patient identity/administration from Treatment/Care Encounter, clinical records, consent, coverage and episode-of-care concepts. Do not infer clinical or other sensitive data into the party model.

### Subscriber

- **Canonical evidence:** Subscriber is the party holding a service subscription and is explicitly distinguished from the commercial Customer who may be payer.
- **Capabilities:** Customer Management is linked on the Subscriber Business Object. Subscription and Service Management is a canonical, active capability whose `business_object` is Subscriber and whose scope covers subscriber and service-instance lifecycle, but it is not currently linked from the Subscriber record.
- **Adjacent concepts:** Subscription and Service Instance are separate canonical Business Objects. Service Instance is defined as one service running for one subscriber; Subscription describes the offering arrangement and recurring term. The reviewed records do not declare typed relationships among these objects.
- **Process limitation:** the linked customer relationship and regulated onboarding process records are candidate.
- **Open boundary:** distinguish Subscriber party identity from Subscription, Service Instance, Usage Record and Billing Account; determine whether a party can hold multiple subscriptions or subscribe on another party's behalf; keep party lifecycle separate from subscription/service lifecycle.

### Supplier

- **Canonical evidence:** Supplier is an external party supplying goods or services.
- **Capabilities:** Supplier Management and Sourcing and Procurement are canonical and active, with an explicit boundary between managing the supplier relationship and executing acquisition.
- **Process limitation:** Operate Procurement Cycle and Run Accounts Payable are candidate records.
- **Adjacent concepts:** Purchase Order is a commitment to a supplier; Invoice and Payment are separate financial objects. The reviewed records do not declare typed Supplier-to-Purchase-Order or Supplier-to-payment relationships.
- **Open boundary:** distinguish Supplier party information from qualification/onboarding, procurement relationship, purchase commitments, payment arrangements, tax identity and performance. Determine how one legal party's multiple roles are represented without duplicating party identity.

## 7. Recommended evidence and decision sequence

The following actions are required before canonical model changes:

1. **Process evidence:** obtain Business Process Owner review for the process records above; promote only those that meet the process catalogue's own criteria. Resolve missing process links on Citizen and Partner through the appropriate Business Object governance path.
2. **Subscriber capability binding:** assess whether the canonical Subscription and Service Management capability should be added to the Subscriber Business Object's `capabilities_consumed`. This is a separate cross-catalogue assertion and requires its own evidence and CR; this document does not make the assertion.
3. **Party identity decision:** determine whether these concepts share a canonical Party identity/identifier model, have role-specific identifiers, or use a combination. Establish namespace, issuer, uniqueness scope, persistence and reuse rules before changing any identifier attribute.
4. **Party versus relationship boundaries:** obtain domain-owner decisions for Employment Relationship, Membership, Partnership, Subscription and regulated party relationship ownership. Do not create new Business Objects or relationship types solely from the questions in this assessment.
5. **Conceptual model content:** after the above decisions, define the minimum meaningful concepts, principal relationships and business rules for each declared scope. Keep implementation-specific details out of conceptual models.
6. **Shared template correction:** prepare a focused change proposal for the unsupported slug-derived identifiers, duplicated ECF classification, nominal one-value lifecycle and generic name definition. Confirm whether these should be removed, redefined or replaced only after the Party identity decision and model-level evidence are available.
7. **Customer deep review:** independently validate the Customer model's party type, contact points, segments, external references, identifier rule and relationship status against authoritative domain and producing-system evidence.
8. **Party Credential boundary:** review Party Credential separately. Its Business Object is classified as `technology-control` and ECF stage `activate`; it is not a tenth party-profile model.

## 8. Change-control boundary

This corroboration record:

- does not change any Business Object, Business Capability, Business Process or Information Model record;
- does not change any model artifact, record README, relationship assertion, controlled vocabulary or admission rule;
- does not treat candidate process records as canonical evidence;
- does not prescribe new attributes, relationships, enumerations or constraints;
- does not alter canonical standing or the dispositions recorded in the tranche assessment.

Any accepted correction or enrichment must be submitted as a focused CR with source evidence, owner decision, record/artifact pairing, index regeneration and all applicable validation gates.
