# Information Models

*(OpenDEA catalogue: `dea-catalog-information-models`)*

An Information Model formally specifies the information needed to describe a domain: its concepts, attributes, meanings, relationships and constraints. It provides the semantic and structural blueprint from which enterprise data structures can be designed and against which information can be interpreted consistently.

An Information Model connects business meaning to the information structures and information products used by the enterprise. It is not itself a business object, a database table, a data product or an information asset.

| Catalogue identity | Value |
|---|---|
| Entity | `dea:InformationModel` (`IM`) |
| OpenDEAM allocation | `dea:entity-information-model` |
| Architecture layer | L4 — Information & Knowledge |
| Root model | [OpenDEAM](https://github.com/technehub-labs/dea-architecture-framework) |
| Normative entity definition | [dea-metamodel](https://github.com/technehub-labs/dea-metamodel) |
| Catalogue owner | TechNeHub Labs |

[View Information Model in the Metamodel Explorer](https://technehub-labs.github.io/metamodel/?entity=IM) · [Browse the canonical catalogue index](./CATALOG.yaml)

---

## 1. Why Information Models matter

An enterprise needs a consistent way to describe the information associated with the things it recognises, manages and acts upon.

A customer, for example, may be represented in a CRM platform, a billing system, a service-management application, a data warehouse and an analytics product. Each system may hold different fields, identifiers and representations. Without a shared information specification, it becomes difficult to establish whether those representations describe the same business concept, what their attributes mean, or which constraints should be preserved when information is exchanged or transformed.

An Information Model addresses this problem by specifying the information independently of any one implementation.

It gives business and technical stakeholders a common reference for:

- **Meaning:** what each information element represents in the business domain.
- **Structure:** which attributes and relationships make up the model.
- **Constraints:** what is required, optional, repeatable, mutually exclusive or otherwise restricted.
- **Consistency:** how different systems and teams can interpret the same information.
- **Traceability:** which business concept the model represents and what evidence supports it.
- **Realisation:** how persistent data structures and downstream information forms can be shaped by the model.

The model is therefore an architectural specification, not simply a list of database fields.

## 2. What an Information Model is

An Information Model is a formal model of information for a defined scope. It specifies the structure, semantics and constraints of that information.

Consider a Customer Information Model. The business recognises a Customer as a party with which the enterprise has a customer relationship. The Information Model specifies what information is needed to describe that customer, without assuming that the information must be stored in a particular CRM table or application.

A model might specify:

| Attribute | Meaning | Cardinality |
|---|---|---:|
| `customerId` | Enterprise-wide customer identifier | 1..1 |
| `partyType` | Person or organisation | 1..1 |
| `name` | Primary customer name | 1..1 |
| `contactPoints` | Reachable contact channels | 0..* |
| `segments` | Commercial or behavioural segments | 0..* |
| `status` | State of the customer relationship | 1..1 |
| `externalRefs` | Identifiers in external or legacy systems | 0..* |

The model can also specify constraints. For example, a customer is either a person or an organisation, not both; a suspended or closed customer retains its identifier and history.

This specification can guide different implementations while preserving a common understanding of the information.

### What it is not

| Related concept | What it represents | How it differs from an Information Model |
|---|---|---|
| [Business Object](https://github.com/technehub-labs/dea-catalog-business-objects) | A business-recognised thing or concept, such as Customer or Order | Establishes the business concept; the Information Model specifies its information structure. |
| [Data Entity](https://github.com/technehub-labs/dea-catalog-data-entities) | A persistent data structure, such as a table, document or graph node | Represents a persistence or structural realisation; it is not the model specification. |
| [Information Asset](https://github.com/technehub-labs/dea-catalog-information-assets) | Information contextualised and given form for a consuming purpose | Represents information as a consumable asset, rather than the specification that shapes it. |
| Information Class | A sensitivity or regulatory classification | Classifies information; it does not define the information's structure. |
| Application or system | A technology implementation | May implement, store, transform or consume information specified by a model. |

These are distinct architectural concerns. They must not be collapsed into a single generic notion of data.

## 3. Position in OpenDEA

Information Models occupy the L4 Information & Knowledge layer. They provide the formal information specification between business meaning and the information structures and assets realised across the enterprise.

The following is a conceptual orientation of the directly relevant entities. The labelled relationships are the model's intended semantic connections; the diagram is not a claim that every possible downstream instance already exists.

```mermaid
flowchart TB
    BO["Business Object\nBusiness concept and identity"]
    IM["Information Model\nInformation meaning, structure\nand constraints"]
    DE["Data Entity\nPersistent data structure"]
    IA["Information Asset\nContextualised, consumable information"]

    IM -->|"represents"| BO
    IM -->|"structures"| DE
    IM -->|"structures, where asserted"| IA

    style IM fill:#dceeff,stroke:#2563eb,stroke-width:2px
    style BO fill:#f3f4f6,stroke:#64748b
    style DE fill:#f3f4f6,stroke:#64748b
    style IA fill:#f3f4f6,stroke:#64748b
```

### The cardinal relationship: Information Model and Business Object

The central business-facing relationship is that an Information Model **represents** a canonical Business Object.

- The Business Object identifies the business concept that the enterprise recognises.
- The Information Model specifies the information structure and semantics for that concept.
- The model does not replace, redefine or become the Business Object.
- A model's `represents` reference must resolve to an existing canonical Business Object identifier.

For example, the Customer Information Model represents the canonical Customer Business Object (`objects:object-customer-2qvphc`). It specifies the information structure of that business concept.

This is the essential connection that grounds an Information Model in the enterprise's business vocabulary rather than allowing disconnected, locally invented data definitions.

### Relationship to Data Entities

A Data Entity describes a persistent data structure. An Information Model can provide the specification that shapes such a structure.

For example, a Customer Information Model may inform a customer table, a customer document, or a graph representation. Those implementations can differ while remaining traceable to the same information specification.

The existence of a model does not imply that a corresponding Data Entity has already been created. The relationship is asserted when a canonical downstream entity exists and the relationship is evidenced.

### Relationship to Information Assets

An Information Asset describes information in a contextualised form for a consuming purpose. An Information Model can provide the structural and semantic specification used in producing or shaping that information.

For example, customer information may contribute to a customer profile, a customer analytics dataset or a customer-service report. The asset's consumption purpose and context distinguish it from the model that specifies the underlying information.

Again, this is not an assumption that every Information Model already has an Information Asset downstream. The relationship is recorded when supported by a canonical target and evidence.

### Architectural boundaries

The Information Model catalogue owns Information Model records. It does not own:

- Business Object definitions — see [dea-catalog-business-objects](https://github.com/technehub-labs/dea-catalog-business-objects).
- Persistent data structure records — see [dea-catalog-data-entities](https://github.com/technehub-labs/dea-catalog-data-entities).
- Consumption-oriented information records — see [dea-catalog-information-assets](https://github.com/technehub-labs/dea-catalog-information-assets).
- Normative entity semantics — see [dea-metamodel](https://github.com/technehub-labs/dea-metamodel).
- Entity allocation and architecture positioning — see [dea-architecture-framework](https://github.com/technehub-labs/dea-architecture-framework).

The Information Class is a separate classification concern. It should not be presented as a structural component of an Information Model.

## 4. Model forms and scope

An Information Model may take different forms depending on the purpose and maturity of the specification.

| Model form | Purpose | Illustrative use |
|---|---|---|
| `conceptual` | Defines the important information concepts and their meaning | Customer information concepts and their business relationships |
| `logical` | Specifies information elements and their logical structure independently of a particular physical implementation | Customer attributes, types, cardinalities and constraints |
| `schema` | Provides a formal structural representation suitable for validation or exchange | An API payload or message schema |
| `ontology` | Formalises concepts, classes, properties and semantic relationships | A domain ontology |
| `other` | Records a justified model form not covered above | A specialised formal modelling representation |

The model form must describe the actual artefact. A diagram, a data extract, a database instance or a list of fields is not automatically an Information Model.

The model scope must also be explicit. A model should have a coherent domain boundary and a clear relationship to the business concept or concepts it represents.

## 5. How a model is represented in this catalogue

Each canonical Information Model has two complementary parts.

1. **The catalogue record** establishes identity, description, model form, scope, evidence, provenance, governance and typed relationships.
2. **The model artefact** contains the actual model specification: its attributes, definitions, types, cardinalities, constraints and sources.

The record and artefact are a bound pair. A record that merely names a model without providing the model content does not satisfy the catalogue's model-artifact contract.

### Repository representation

```text
dea-catalog-information-models/
├── entities/v1-alpha/
│   └── <canonical-model-id>/
│       ├── <canonical-model-id>.yaml
│       └── README.md
├── models/
│   └── <model-slug>.yaml
├── docs/
│   ├── FOUNDATIONS.md
│   └── RECORD-STANDARD.md
├── schemas/
├── scripts/
├── reconciliation/
├── dependencies.yaml
├── metamodel-pointer.yaml
└── CATALOG.yaml
```

The entity record and model artefact are deliberately separate:

- `entities/v1-alpha/` contains the governed catalogue record and its documentation.
- `models/` contains the canonical model content.
- `CATALOG.yaml` is the generated catalogue index; it must not be hand-edited.
- `schemas/` and `scripts/` define and validate the catalogue's technical contract.
- `docs/` documents the admission, evidence and record standards.

### Example: Customer Information Model

The canonical record is:

[`entities/v1-alpha/dea:information-model-customer/`](./entities/v1-alpha/dea:information-model-customer/)

Its corresponding model artefact is:

[`models/customer.yaml`](./models/customer.yaml)

The artefact identifies the canonical Customer Business Object, declares the conceptual model form and Customer domain scope, and specifies attributes and constraints. The record cites both the canonical Business Object as the semantic provenance source and the committed model artefact as repository evidence.

This example illustrates the expected relationship between business meaning, model content and catalogue governance.

## 6. What qualifies as a candidate Information Model?

A candidate must be a model, not merely a subject, a business object, a data source or a proposed information requirement.

A candidate is suitable for admission when it satisfies the following tests.

### 6.1 It has a genuine modelling purpose

It must formally specify information for a defined domain. It should identify the information concepts or elements, explain their meanings and define relevant structure, semantics or constraints.

A record that merely says a system contains customer data is not sufficient.

### 6.2 It has a defined scope and model form

The candidate must declare:

- A meaningful model name and description.
- A bounded model scope.
- A truthful `model_form`: `conceptual`, `logical`, `schema`, `ontology` or `other`.

### 6.3 It has a canonical business grounding

Under the current model-artifact contract, the artefact's `represents` field must identify an existing canonical Business Object.

The model must not invent a local substitute identifier for a Business Object that has not been admitted to its owning catalogue.

### 6.4 It has verifiable evidence

At least one evidence source must be verifiable at admission. The accepted source kinds are:

| Evidence kind | What it establishes |
|---|---|
| `system-of-record` | The authoritative record that provides the model's semantic basis, such as a canonical Business Object |
| `repository-path` | A committed, inspectable artefact or producing repository location |
| `published-document` | An identifiable published source that supports the model's provenance |

Evidence must support the actual candidate. A reference that cannot be inspected or does not substantiate the model is not adequate.

### 6.5 It contains the canonical model artefact

The model content must be committed in this repository under `models/<slug>.yaml` and bound to its canonical Information Model record.

The artefact contract requires:

- Its model slug, record identifier, title and model form.
- Its model scope.
- A canonical Business Object identifier in `represents`.
- Attributes with a name, type, cardinality and one-sentence definition.
- Any applicable constraints.
- Source references using the accepted evidence kinds.

A diagram or externally hosted illustration can support understanding, but it cannot replace the committed, reviewable model artefact.

## 7. Candidate evidence and canonical admission route

The catalogue uses an evidence-led progression:

```mermaid
flowchart TD
    A["Candidate identified"] --> B["Candidate CR and model scope"]
    B --> C["Verify provenance source"]
    C --> D["Author canonical model artefact"]
    D --> E["Bind artefact to Information Model record"]
    E --> F["Corroborate against canonical Business Object"]
    F --> G["Review model semantics, scope and constraints"]
    G --> H["Canonical admission"]
    H --> I["Generate catalogue index and validate"]

    style H fill:#dcfce7,stroke:#15803d,stroke-width:2px
```

The provenance ladder recorded on the entity is:

| Stage | Meaning | Expected basis |
|---|---|---|
| Candidate | A plausible model has been identified and proposed | Candidate CR, scope and initial source |
| Corroborated | Its semantics have been checked against the relevant internal business evidence | Canonical Business Object and relevant model-chain neighbours |
| Reviewed | The model, artefact, evidence and relationships have undergone review | Documented review and resolved findings |
| Canonical | The candidate has satisfied the admission requirements and is accepted as a governed catalogue entity | Recorded canonical passage, governance and validation |

The dates and authorship-bearing actors for each passage are recorded in `provenance.ladder_passage`. Canonical status must not be inferred from the existence of a file or a successful local draft.

### Evidence-input routes

The catalogue uses three evidence-input channels.

**1. Author-in-repository — primary route**

A model is authored directly in this repository, particularly for the canonical Business Object population. The authoring change request establishes the candidate and its model artefact. The canonical Business Object record provides the semantic authority, and the model asserts `represents` to that canonical identifier.

**2. Internal chain corroboration**

The model is checked against the canonical Business Object definition and relevant neighbouring models along the enterprise chain:

```text
Agreement → Offering → Product → Service → Resource → Entity
```

The model records its chain position where applicable. Related models should be reviewed together where their semantics depend on one another.

External published authorities may be cited as descriptive references, but they do not replace the internal corroboration basis for this route.

**3. Opportunistic artefact harvest**

Existing model-shaped artefacts may be discovered in other repositories or systems. Examples include:

- API and integration payload schemas.
- Database or persistence schemas.
- Domain ontologies.
- Other formally maintained information specifications.

These are candidate inputs, not automatic admissions. They must be inspected, given an explicit model scope and form, grounded in the canonical business vocabulary, and brought into the catalogue's committed artefact and evidence contract.

### What does not qualify on its own?

The following are insufficient without a formal model and its supporting evidence:

- A business concept or Business Object name alone.
- A spreadsheet or data extract with no defined semantics or constraints.
- A database table name without a documented information specification.
- An architecture diagram without a committed model artefact.
- A proposed field list without definitions, types and cardinalities.
- An external standard cited without demonstrating how the candidate model is grounded in the enterprise's canonical business concepts.
- A relationship assertion to a non-existent or non-canonical target.

The admission principle is straightforward: **no canonical Information Model without a verifiable provenance source and a committed, reviewable model artefact.**

## 8. Governance and relationship discipline

Every record must have a clear description, evidence, rationale, provenance history and governance information.

Relationship instances are asserted only against canonical target identifiers that exist. The catalogue does not create substitute identifiers or silently resolve missing targets. Where a relationship is not yet supportable, it remains deferred rather than being fabricated.

The model-artifact contract and record documentation requirements are defined in:

- [Foundations](./docs/FOUNDATIONS.md)
- [Record Documentation Standard](./docs/RECORD-STANDARD.md)

These documents provide the operational rules. This README explains their architectural and business meaning.

## 9. How to use the catalogue

### Business owners and domain specialists

Use the catalogue to understand which information must be represented for a business concept, the meaning of its attributes, and the constraints that should be preserved across business operations and systems.

When proposing a model, start with the business concept and its canonical Business Object record. Work with the relevant domain and information architects to establish scope and evidence.

### Enterprise and information architects

Use the catalogue to trace business concepts to their information specifications and to understand how those specifications support downstream Data Entities and Information Assets.

Use canonical identifiers and typed relationships rather than relying on matching names.

### Data architects and engineers

Use the model artefacts as governed specifications for data structure design, schema development, integration contracts, validation and information transformation.

Do not assume that a conceptual model is already a physical schema. Respect the declared model form and translate it into implementation structures deliberately.

### Data governance and assurance

Use the record's evidence, provenance, model scope, constraints and governance fields to establish why the model exists, what it represents and how it achieved canonical status.

## 10. Model quality and portfolio assessment

The catalogue's structural validation is necessary but does not establish that each model is semantically complete or fit for its declared purpose. The [Information Model Quality Standard](./docs/MODEL-QUALITY-STANDARD.md) defines the assessment dimensions, representation checks and review outcomes. The [Portfolio Assessment Register](./docs/MODEL-ASSESSMENT-REGISTER.md) inventories all 74 canonical models and records their review status. Attribute counts are triage signals only; model quality is assessed against business scope and evidence, not a fixed field count.

## 10. Catalogue inventory and technical controls

The generated [CATALOG.yaml](./CATALOG.yaml) is the machine-readable catalogue index. At the current committed index, the catalogue reports **74 canonical Information Models**. The index, rather than a manually maintained count in this README, is authoritative for current population and record paths.

The repository includes:

- A metamodel pointer and upstream dependency manifest.
- Projected entity and relationship schemas.
- Canonical entity records and per-record documentation.
- Committed model artefacts.
- Evidence and authorship reconciliation controls.
- Model-artifact contract and record-to-artifact binding validation.
- Catalogue index generation and strict freshness validation.
- CI workflows for catalogue, model-artifact, allocation and authorship validation.

### Local validation

Run the repository checks from its root:

```bash
python3 scripts/check_parse.py
python3 scripts/check_pointer.py
python3 scripts/check_record_posture.py
python3 scripts/regenerate_catalog.py --schema catalog-index-schema/catalog-index-schema.json
python3 scripts/check_catalog_index.py --strict --schema catalog-index-schema/catalog-index-schema.json
python3 scripts/check_schema.py
python3 scripts/check_record_documentation.py
python3 scripts/check_model_artifact.py
python3 scripts/check_authorship.py --strict
```

Consult the repository's contribution guidance before proposing changes. Canonical records and model artefacts are changed through reviewed change requests; the generated catalogue index is updated as part of the same change.

---

## 11. Further reference

| Resource | Purpose |
|---|---|
| [OpenDEA Metamodel](https://github.com/technehub-labs/dea-metamodel) | Normative Information Model semantics and relationship contracts |
| [OpenDEAM Architecture Framework](https://github.com/technehub-labs/dea-architecture-framework) | Entity allocation and architecture positioning |
| [Business Object catalogue](https://github.com/technehub-labs/dea-catalog-business-objects) | Canonical business concepts represented by models |
| [Data Entity catalogue](https://github.com/technehub-labs/dea-catalog-data-entities) | Persistent data structures shaped by information specifications |
| [Information Asset catalogue](https://github.com/technehub-labs/dea-catalog-information-assets) | Contextualised information for consumption |
| [Foundations](./docs/FOUNDATIONS.md) | Scope, admission, evidence and cross-catalogue policy |
| [Record Documentation Standard](./docs/RECORD-STANDARD.md) | Record and model-artifact requirements |
| [Contributing](./CONTRIBUTING.md) | Change and contribution procedure |
