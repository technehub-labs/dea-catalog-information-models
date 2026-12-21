# Party-Relationship Information Model Assessment — Tranche 1

**Review scope:** Candidate, Citizen, Customer, Employee, Member, Partner, Patient, Subscriber and Supplier.  
**Assessment basis:** The canonical Business Object records, paired Information Model records and READMEs, model artefacts, the repository Foundations and Record Documentation Standards, the Information Model Quality Standard, and the metamodel InformationModel schema.  
**Review status:** Initial evidence-based assessment. No canonical model facts are changed by this document.

## 1. Executive findings

The nine records have valid catalogue identities, each points to the intended canonical Business Object, and each has a committed model artefact cited as repository-path evidence. The three CI workflows associated with the merged Gate 7 and quality-standard changes completed successfully. The record/artefact pairs therefore have a sound basic representation baseline.

That baseline is not equivalent to semantic adequacy.

Eight models — Candidate, Citizen, Employee, Member, Partner, Patient, Subscriber and Supplier — still use the same four-element template: a slug-derived identifier, a generic display name, a single-value `lifecycleState` fixed to `active`, and an `ecfClassification` structure. Their Business Object definitions describe materially different party concepts, but those differences are not expressed in the model artefacts. These are confirmed enrichment needs, not a prescription for any particular new field.

Customer is materially richer: it distinguishes person/organisation, contact points, segments, customer relationship status and external references, with two explicit constraints. It is a useful starting point, but its conceptual semantics still need refinement and corroboration.

No aggregate score is calculated. Scores below are dimension-by-dimension review judgements under the Information Model Quality Standard. They are provisional where the available Business Object record is the only domain evidence.

## 2. Normative and representation baseline

The following rules govern this assessment:

- An Information Model is a formal specification of information structure, semantics and constraints for a domain. The metamodel schema declares `model_form`, `model_scope` and typed `relationships`; it does not make ECF classification a mandatory domain attribute.
- The catalogue Foundations require verifiable evidence and canonical relationship targets. The Record Documentation Standard requires a committed model artefact bound to its Information Model record and a semantic provenance source.
- The artefact contract requires each attribute to carry a name, type, cardinality and one-sentence definition.
- The quality standard explicitly separates business information from catalogue identity, provenance, ECF classification, persistence structure and consumption context. It also prohibits inventing enrichment unsupported by evidence.

For all nine models reviewed, the artefact `represents` identifier agrees with the record's typed `represents` relationship and resolves to the corresponding canonical Business Object. The record cites the paired artefact, and the per-record README describes the same basic pairing. No `dea:structures` relationship is asserted; the READMEs defer it pending evidenced downstream Data Entity or Information Asset instances. This is correct restraint, not a defect.

## 3. Dimension scores

Scores use the 0–3 scale in the Quality Standard. A score of 1 indicates nominal coverage with material ambiguity or gaps; 2 indicates adequate coverage for the declared scope, with known limitations.

| Information Model | D1 Scope | D2 Coverage | D3 Semantics | D4 Relationships | D5 Constraints/state/time | D6 Evidence | D7 Traceability | Primary disposition |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Candidate | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |
| Citizen | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |
| Customer | 2 | 2 | 2 | 1 | 2 | 2 | 2 | Enrichment required |
| Employee | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |
| Member | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |
| Partner | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |
| Patient | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |
| Subscriber | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |
| Supplier | 2 | 1 | 1 | 1 | 1 | 1 | 2 | Enrichment required |

### Score rationale

- **D1 — Scope and business grounding (2 across the tranche):** Every model is grounded in a canonical Business Object and declares a Party & Relationship scope, or a Customer domain scope. The boundaries, exclusions and distinctions from adjacent party concepts are not yet made explicit in the models.
- **D2 — Domain information coverage:** The eight template models contain only generic identity, name, state and classification elements. They do not yet express the distinguishing information stated in their respective Business Object definitions. Customer has a broader and more meaningful starting set, but completeness against consumers and business processes is not established.
- **D3 — Attribute and element semantics:** The required syntactic elements are present. However, the eight template identifiers are mechanically derived from catalogue slugs and their claimed system-wide uniqueness is not evidenced; `name` is generic; `lifecycleState` has only the value `active`; and `ecfClassification` duplicates architectural classification context. Customer's types, cardinalities and definitions are more useful, but identity scope, contact-point structure, segment vocabulary, external-reference semantics and status transitions remain under-specified.
- **D4 — Relationships and reference semantics:** All records correctly assert `represents`. The model artefacts do not yet define the domain relationships needed to explain party roles, affiliations, employment, membership, partnership, supply, subscription or care contexts. This is a review gap, not authority to add relationship types without evidence. Customer's `contactPoints` and `externalRefs` elements also need their referenced structures and identity semantics defined.
- **D5 — Constraints, state and time:** The eight template models express a single `active` state and no domain constraints or temporal semantics. Customer has useful disjointness and identifier-retention constraints, but its status vocabulary and transition/history semantics are not specified.
- **D6 — Evidence and provenance:** The cited Business Object record is an admissible semantic source for the model's scope, and each artefact is committed and paired. The current evidence does not substantiate the detailed semantics of every attribute or proposed relationship; the corroboration claims should be strengthened with relevant process, capability and producing-system evidence before enrichment is canonicalised.
- **D7 — Cross-catalogue and implementation traceability (2 across the tranche):** The record, artefact and Business Object links agree. Downstream implementation/consumption traceability is correctly deferred where no evidenced target is asserted; stronger traceability is therefore not yet available.

## 4. Confirmed findings and model-specific questions

### 4.1 Findings applying to the eight template models

The following apply to Candidate, Citizen, Employee, Member, Partner, Patient, Subscriber and Supplier:

1. **ECF classification is represented as domain information.** The `ecfClassification` attribute reproduces ECF domain/stage/object-class metadata. Under the Quality Standard, this is architectural classification metadata unless the Business Object definition establishes it as information intrinsic to the party. No such basis appears in the reviewed Business Object definitions. It should not be retained as a domain attribute by default.
2. **The identifier semantics are unsupported.** The identifiers are derived from the catalogue slug (for example, `employeephbzymId`) while the definitions claim system-wide uniqueness. The reviewed evidence does not establish an enterprise identifier namespace, issuing authority, uniqueness scope, persistence or reuse policy. These must be established before the identifier is treated as a domain identifier.
3. **The state model is nominal.** `enum: active` is a one-value enumeration. It repeats the current state of the Business Object record rather than specifying the lifecycle of the represented party concept. It does not establish valid states, transitions, effective dates or historical treatment.
4. **The generic name field is not domain-qualified.** The artefact calls it a display name or label. It does not establish what is being named, whether person and organisation forms differ, whether legal/trading/preferred names apply, or whether names are multilingual or temporally versioned.
5. **The models do not express the distinctions in their Business Object definitions.** The next review must establish which information concepts are required for each declared scope. It must not copy every phrase from the Business Object description into a field.

### 4.2 Candidate

The Business Object defines Candidate as a prospective party under evaluation before conversion into Customer, Supplier, Member or Partner, or rejection. It is stage-native to `conceive`, with acquisition and qualification processes acting on it. The current model records only a fixed `active` state and generic party fields.

**Questions requiring corroboration:** What candidate identity is assigned before conversion? What qualification/outcome information is intrinsic to Candidate versus held by a separate application, assessment or relationship record? What is the authoritative distinction between conversion and rejection, and how is history retained? These are questions, not proposed attributes.

### 4.3 Citizen

The Business Object defines Citizen as an individual in the jurisdiction served and identifies public-sector service intake, case and benefit processes as relevant context. The current model does not express any citizen-specific information or distinguish the Citizen concept from other individual-party concepts.

**Questions requiring corroboration:** Which jurisdictional identity and eligibility concepts are in scope, and which belong to separate case, benefit or credential objects? What lawful identity and privacy constraints apply? No sensitive personal attributes should be added without a defined business purpose and authoritative evidence.

### 4.4 Customer

The model already includes person/organisation party type, contact points, segments, customer relationship status and external references. Its constraints establish disjoint party type and identifier retention/non-reuse.

**Questions requiring corroboration:** What is the authoritative customer identifier namespace and does it apply to both persons and organisations? Are contact points typed, purpose-qualified, verified and time-bounded? Which segment taxonomy is governed elsewhere? How does Customer relate to Subscriber, payer, account, contract and service recipient without conflating these roles? Are status transitions and suspension/closure rules grounded in the customer lifecycle process? The current artefact's `chain_position: party` and the per-record README's `party-lifecycle` label should be normalised only after the repository's intended chain vocabulary is confirmed.

### 4.5 Employee

The Business Object defines Employee as an individual engaged under an employment relationship and cites hiring, payroll, time and development processes and workforce-management capability.

**Questions requiring corroboration:** Which information describes the Employee party itself, and which belongs to the Employment Relationship, Position, Assignment, Compensation or other separately governed concepts? How should employment history, concurrent engagements and termination be represented without making Employee lifecycle identical to one employment contract?

### 4.6 Member

The Business Object defines Member as an individual or entity holding membership with rights and obligations beyond a commercial relationship. The current model does not express membership status, affiliation or the distinction between a member party and the membership relationship.

**Questions requiring corroboration:** Is membership itself a separate Business Object/relationship with its own term, class, rights, obligations, renewal and lapse history? Can a member be an individual or organisation, and what evidence governs that distinction? Do not encode membership terms directly into the Member party model unless the owning model boundary supports it.

### 4.7 Partner

The Business Object defines Partner as an external party collaborating in a joint-value arrangement that is neither purely demand-side nor purely supply-side.

**Questions requiring corroboration:** Which information belongs to the Partner party and which belongs to a Partnership/Agreement/Joint Arrangement? How are partner roles, scope, responsibilities, validity periods and joint-operation context represented across canonical objects? The current model does not support this distinction.

### 4.8 Patient

The Business Object defines Patient as an individual receiving care, with admission, treatment and discharge processes and care-delivery/customer-management capabilities acting on it.

**Questions requiring corroboration:** Which patient identity and administrative information is in scope, versus clinical/health records, care encounters, consent, coverage or episode-of-care objects? What is the relationship between Patient and Customer where both concepts occur? Clinical and other sensitive information must not be inferred into the party model merely because the Patient concept is healthcare-related.

### 4.9 Subscriber

The Business Object defines Subscriber as the party holding an active service subscription, explicitly distinct from the commercial Customer who may be the payer. Subscription, activation, usage and retention processes act on it; service instances and usage records attach to it.

**Questions requiring corroboration:** What distinguishes Subscriber identity from Customer identity, and can one party hold multiple subscriptions or act as subscriber for another? Which information belongs to Subscription, Service Instance, Usage Record or Billing Account rather than Subscriber? How are subscriber lifecycle and subscription lifecycle kept distinct?

### 4.10 Supplier

The Business Object defines Supplier as an external party supplying goods or services, with sourcing, procurement and payment processes and supplier-management capabilities acting on it.

**Questions requiring corroboration:** Which information is intrinsic to the supplier party versus supplier qualification, onboarding, procurement relationship, payment arrangement, tax identity or performance records? Can one legal party act as both Supplier and Customer or Partner, and where is that role combination represented?

## 5. Cross-model consistency observations

- The eight template models share the same generic four-element pattern despite materially different Business Object definitions. This indicates template propagation rather than domain-specific modelling.
- Customer is more developed, but its information structures should not be treated as a universal Party superclass or copied to every party subtype without an explicit metamodel and Business Object basis.
- Candidate's `conceive` stage differs from the other eight records' `operate` classification. The ECF stage is classification metadata and should not be conflated with a party's own lifecycle state.
- The Business Object records cite different process and capability contexts. Those references are useful corroboration inputs; they do not themselves establish that each referenced process/capability relationship belongs as an attribute or relationship in the Information Model.
- No downstream `structures` assertions are proposed in this review.

## 6. Remediation sequence

1. **Resolve shared modelling policy first:** establish whether the eight slug-derived identifier fields are actual domain identifiers or placeholders; remove ECF classification from the domain attribute set unless a domain basis is evidenced; distinguish catalogue/ECF state from party lifecycle.
2. **Corroborate each concept:** inspect the referenced processes and capabilities and any authoritative producing artefacts. Record which semantics are supported and which remain open questions.
3. **Review party-role boundaries:** explicitly compare Customer, Subscriber, Supplier, Partner, Member and Employee with their associated relationship/contract concepts. Avoid duplicating those concepts inside the party model.
4. **Refine Customer as the richer comparison case:** validate its contact, segment, external-reference and lifecycle semantics before using it as a pattern.
5. **Prepare focused canonical change requests:** only after evidence and model boundaries are agreed. Update the paired artefact, record/README where necessary, preserve provenance, regenerate `CATALOG.yaml`, and run all gates.

## 7. Boundary item: Party Credential

Party Credential remains outside this first nine-model assessment. Its Business Object classification is `technology-control` and its ECF stage is `activate`, unlike the nine Party-Relationship Business Objects reviewed here. It should receive a separate boundary assessment to determine whether it is an identity/credential control object associated with a party, rather than a party profile. Do not fold it into the party model family by name alone.

## 8. Assessment conclusion

All nine models are correctly grounded at the catalogue-record level, but eight remain generic templates and Customer is only a partial domain model. All nine receive **Enrichment required** as the primary disposition. This is a semantic-quality finding, not a rejection of their canonical standing and not a change to admission policy.

No new attributes, relationship types, state values or constraints are authorised by this assessment. The next implementation work must be evidence-led and domain-boundary aware.
