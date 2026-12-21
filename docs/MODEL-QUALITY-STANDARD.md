# Information Model Quality Standard

**Status:** Assessment method for the canonical Information Model portfolio  
**Applies to:** All canonical and proposed Information Model records and their paired model artefacts  
**Normative boundary:** This standard guides semantic assessment. It does not override the OpenDEA metamodel, the catalogue schema, the Record Documentation Standard or the evidence/admission policy in [FOUNDATIONS.md](FOUNDATIONS.md).

## 1. Purpose

This standard defines how to assess whether an Information Model is a meaningful, sufficiently complete and well-represented specification of information for its declared scope.

It separates three assurance dimensions:

1. **Semantic quality** — whether the model expresses the information needed to describe the Business Object or declared domain.
2. **Representation integrity** — whether the catalogue record, model artefact, identifiers, attributes, relationships and metadata agree.
3. **Evidence and governance** — whether the model's semantics and canonical standing are supported by traceable evidence and accountable review.

Passing a structural validator is necessary but does not establish semantic quality. Conversely, a semantically promising model is not ready for canonical use if its record, artefact or evidence is incomplete.

## 2. Governing principles

### 2.1 Fit to scope, not field count

There is no universal minimum or target number of attributes. A model is assessed against its Business Object definition, declared scope, consumers, lifecycle and relevant domain evidence. A concise model can be complete for a narrow purpose; a large model can still omit essential semantics or contain irrelevant fields.

### 2.2 Business meaning before implementation

Model attributes describe information in the business or domain, not the incidental metadata of a catalogue, repository, application or generated identifier. Implementation-specific fields belong in an implementation model or schema only where that form and scope are explicitly declared.

### 2.3 Explicit form and level of abstraction

The declared `model_form` governs what is expected:

- **Conceptual:** meaningful concepts, their definitions, principal relationships and important business rules. It need not specify physical storage details.
- **Logical:** attributes, types, cardinalities, relationships and constraints at a technology-independent logical level.
- **Schema:** a formal, machine-usable structure with syntax, data types, required/optional properties and validation semantics appropriate to its target.
- **Ontology:** explicit classes, properties, axioms and semantic relationships in the ontology's chosen formalism.
- **Other:** a justified form with its own stated assessment basis.

Do not reject a conceptual model merely because it is not a physical schema. Do not accept a field list as a complete logical model merely because each field has a type.

### 2.4 No invented enrichment

Proposed attributes, relationships, enumerations and constraints must be supported by the canonical Business Object, relevant process/capability context, authoritative producing artefacts, source systems or other admissible evidence. Reviewers may record a candidate modelling concern, but must not silently turn an inference into a canonical fact.

### 2.5 Keep architectural concerns distinct

Do not conflate:
- the Business Object's business identity and definition;
- the Information Model's domain information semantics;
- the catalogue record's identity, provenance and governance metadata;
- ECF classification metadata;
- a Data Entity's persistence structure; or
- an Information Asset's consumption context.

A classification or catalogue field is not automatically a domain attribute.

## 3. Assessment dimensions

Score each applicable dimension from 0 to 3. Use **N/A** only with a short reason; do not use N/A to avoid examining a relevant concern.

| Dimension | 0 — absent or incorrect | 1 — nominal | 2 — adequate | 3 — strong |
|---|---|---|---|---|
| **D1. Scope and business grounding** | Scope is missing, incoherent or not grounded in the canonical Business Object/domain. | Name or scope is present but broad, ambiguous or largely copied from the Business Object. | Scope is bounded and its relationship to the Business Object is clear. | Scope, boundaries, purpose, exclusions and adjacent concepts are explicit and evidence-aligned. |
| **D2. Domain information coverage** | No meaningful domain information is specified, or the fields are unrelated. | Mostly generic identity/name/status/classification fields; material information areas are not addressed. | The model covers the principal information needed for its declared scope; known omissions are recorded. | Coverage is coherent across the concept's important information areas and consumer needs, with justified exclusions. |
| **D3. Attribute and element semantics** | Elements lack usable meaning or are misleading. | Some names/definitions exist, but types, cardinalities, definitions or identifier semantics are weak or inconsistent. | Each element has an unambiguous name, definition, type and cardinality appropriate to the form. | Semantics are precise, consistent, reusable and sufficiently qualified (units, code sets, identity scope, temporal meaning, nullability or value domain where relevant). |
| **D4. Relationships and reference semantics** | Important relationships are absent or incorrectly represented. | Generic references exist but their target, meaning, direction or cardinality is unclear. | Relevant relationships/references have defined meaning, target concept and cardinality; unsupported relationships are explicitly deferred. | Relationships distinguish association, composition, ownership, participation and external reference as appropriate, with lifecycle and integrity implications explained. |
| **D5. Constraints, state and time semantics** | Relevant invariants, lifecycle or temporal concerns are omitted or contradicted. | A generic status field or vague constraints are present without meaningful semantics. | Applicable business rules, allowed states, transitions, temporal aspects and invariants are defined; genuine N/A cases are justified. | Rules are precise, testable and traceable to evidence, including identity persistence, versioning, history, effective dates and cross-attribute conditions where relevant. |
| **D6. Evidence and provenance** | Sources are absent, unverifiable or do not support the model. | A source is named but the relationship between source and model semantics is weak. | Sources are verifiable and support the model's scope and key semantics; rationale is clear. | Attribute/relationship decisions and material constraints are traceable to authoritative sources, with provenance and limitations explicit. |
| **D7. Cross-catalogue and implementation traceability** | Record/artifact binding or canonical Business Object linkage is broken. | Basic binding exists but relationships, downstream references or implementation traceability are incomplete. | The artifact is correctly bound to the record and canonical Business Object; downstream relationships are asserted only when evidenced. | Traceability across Business Objects, Information Models, Data Entities, Information Assets and producing/consuming artefacts is coherent and independently verifiable. |

## 4. Mandatory representation checks

These are pass/fail checks, not quality scores:

1. The canonical record identifier and type are valid and resolve to one record.
2. The paired artefact exists at `models/<slug>.yaml` and names that record.
3. The artefact's `represents` value identifies an existing canonical Business Object.
4. The record's typed `represents` relationship, where required by the metamodel and catalogue contract, agrees with the artefact's target.
5. The record cites the committed artefact as repository-path evidence; the artefact cites its semantic provenance.
6. Each attribute has the required name, type, cardinality and one-sentence definition for the current artefact contract.
7. Constraint and relationship targets use valid canonical identifiers; unresolved targets are deferred, not locally fabricated.
8. Model form, scope, chain metadata and other declared properties use the repository's agreed vocabulary and representation.
9. The record README, record fields and artefact do not contradict one another.
10. The generated catalogue index is fresh and all applicable validators pass.

A successful structural gate proves only the checks implemented by that gate. Semantic dimensions D1–D7 still require review.

## 5. Specific modelling guidance

### 5.1 Identifiers

An identifier attribute must describe a domain identifier, not reproduce a generated catalogue slug. Review:
- issuing authority and namespace;
- uniqueness scope (global, enterprise, party, system or domain);
- stability and reuse policy;
- whether the identifier is natural, assigned or externally supplied;
- whether multiple identifiers or aliases are valid.

The catalogue record ID is not automatically a business identifier.

### 5.2 Names and descriptions

A `name` attribute is justified only where the domain concept genuinely has a meaningful name. Define what is named (legal name, display name, trading name, product name, etc.), whether it is singular or multilingual, and whether it is mutable. Do not use a generic `name` field as a substitute for domain description.

### 5.3 Lifecycle and state

Distinguish the lifecycle of the catalogue record/model from the lifecycle of the business object or relationship being modelled. A domain status attribute should identify whose state it represents, its valid states, transition rules and whether terminal states retain history. Do not use a single `active` value as a nominal placeholder for an unspecified lifecycle.

### 5.4 Classification

ECF classification, catalogue taxonomy and governance classifications remain metadata unless the Business Object's domain definition establishes that a classification is itself part of the domain information. Do not copy `ecfClassification` into every model by default.

### 5.5 References and relationships

A field such as `customerRef`, `productRefs` or `resourceRefs` needs a semantic target, cardinality, identity scheme and relationship meaning. Determine whether it is an identifier reference, an association, a composition or a relationship that belongs in a separate relationship model. A plural suffix alone does not establish cardinality semantics.

### 5.6 Constraints

Constraints should express actual invariants or validation rules, not generic statements. Examples include mutually exclusive values, conditional requiredness, value ranges, identity retention, date ordering, balance equations and valid state transitions. Include only those supported by evidence and appropriate to the declared model form.

## 6. Review outcomes

Do not collapse the assessment into a single aggregate score. Record dimension scores and a disposition:

| Disposition | Use when | Action |
|---|---|---|
| **Fit for declared purpose** | Mandatory representation checks pass; relevant dimensions are at least adequate; no material unsupported assumptions remain. | Retain and record review evidence. |
| **Enrichment required** | The model is correctly grounded but has material coverage, semantic, relationship or constraint gaps. | Prepare an evidence-backed enrichment CR. |
| **Rework required** | Scope, abstraction, business grounding or model structure is materially defective. | Revisit the model design before adding detail. |
| **Evidence hold** | Material semantics or canonical status cannot be supported by verifiable evidence. | Keep the concern explicit; obtain evidence before admission or reliance. |
| **Representation defect** | Mandatory record/artefact/identifier/relationship checks fail. | Correct the representation before semantic approval. |

A model can have more than one finding. Record the primary disposition and list secondary defects.

## 7. Assessment record template

For each model, capture:

- Canonical Information Model ID and name.
- Canonical Business Object ID and name.
- Model form and scope.
- Current attribute inventory and constraints.
- Evidence reviewed (Business Object record, process/capability context, source system, published source, producing artefact).
- D1–D7 scores with short evidence-based rationale.
- Mandatory representation checks and results.
- Missing or ambiguous information, with impact.
- Proposed change (if any), source/evidence, and whether it is confirmed or only a candidate question.
- Primary disposition, reviewer, review date and follow-up CR/reference.

## 8. Portfolio assessment sequence

1. Verify each Information Model record, paired artefact and canonical Business Object.
2. Review the Business Object definition and its direct relationships before judging attribute coverage.
3. Classify the model's form and intended scope; do not compare unlike forms as if they were schemas.
4. Assess the existing content before proposing additions.
5. Use relevant domain processes, capabilities, service/resource/product chains and authoritative producing artefacts as corroboration.
6. Record evidence-backed gaps and distinguish them from questions requiring domain-owner input.
7. Review related models together where shared concepts or chain semantics require consistency.
8. Raise focused CRs for corrections and enrichment; preserve the evidence and rationale.
9. Re-run structural validation and conduct semantic review after changes.

## 9. Relationship to existing catalogue policy

This standard supplements, and does not silently change:
- [Foundations](FOUNDATIONS.md), including the evidence ladder and evidence-input routes;
- [Record Documentation Standard](RECORD-STANDARD.md), including the two-part record/artifact evidence contract;
- the normative OpenDEA metamodel and its relationship-instance contract.

Any change to canonical admission rules, required fields, relationship semantics or controlled vocabularies must be made through an explicit change request and aligned to the metamodel. This document does not retroactively revoke canonical records; it provides a disciplined way to assess their quality and determine appropriate remediation.
