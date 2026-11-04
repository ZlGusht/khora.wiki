## 1. Overview
 
- **System name:** Company brain (khora for organizations)
- **Purpose:** Holds an organization's work, knowledge, relations and resources as one living model, so that people and AI agents can run any company process with complete, current context. It is an ERP and CRM in the khora format: one shared model that every department and every project extends, instead of one tool per department.
- **Scope:**
  - **In:**
    - **The company khora:**
      - Organization: parties, teams, roles, positions, capabilities, capacity.
      - Direction: strategy, company goals, plans, policies.
      - Portfolio: the company's projects, and the people and budget allocated to them.
      - Work outside projects: operations, sales, administration.
      - Processes, held as prescribed models that projects and departments instantiate, and as observed runs.
      - Decisions and their rationale.
      - Knowledge and intelligence.
      - Relations and the professional network (CRM).
      - Opportunities of any kind: customers, partners, hires, investors, grants.
      - Department packs: commercial, operations, finance, people, legal.
      - External models: competitors, markets, institutions, regulation, technologies.
      - Metrics and performance.
    - **Project khoras:**
      - A khora used solely for a single project, shared by one or several organizations.
      - Holds the project's own work, decisions, knowledge, risks and sources.
      - Interoperates with the company khora of each participating organization.
  - **Out:**
    - Being the system of record in the first release. The brain is an overlay on existing tools.
    - Statutory accounting, payroll execution and legal filings.
    - Domain systems the company operates in. Those are content hosted alongside it.
    - Agent workflows. These are specified later.
    - Interoperation with principals' own khoras. This comes later.
- **Stakeholders:**
  - Management and founders.
  - Employees in every department.
  - AI agents working for the company.
  - Project collaborators, including people from other organizations working in a project khora.
  - External parties (customers, partners, investors, institutions) as modeled entities, not users.
- **Success criteria:**
  - The company runs its work through the system.
  - Any question about the company's or a project's state can be answered, traced to evidence.
  - People and agents get the context they need without hand-fed briefs.
  - Departments and projects see across each other without integration work.
  - A new department, process, project or domain is added without changing the core.
## 2. Context and boundaries
 
| Element | Description | Source / destination |
| --- | --- | --- |
| Inputs | Work artifacts: code, documents, tasks, designs | Work tools, pointed to by proxies |
| Inputs | Communications: email, chat, meetings, calendar | Communication tools, pointed to by proxies |
| Inputs | Business records: CRM, accounting, banking, HR, contracts | Business systems, pointed to by proxies |
| Inputs | External information: web, registries, filings, news, research | External sources, pointed to by proxies |
| Inputs | Work done inside khora | khora |
| Inputs | Declared intents: goals, requirements, plans, commitments, policies | People |
| Inputs | What project khoras share: work state, effort, decisions, knowledge, risks | Project khoras |
| Outputs | Representations: work state, views, dashboards, briefs, plans | People |
| Outputs | Scoped context for a task, entity or question | People and AI agents |
| Outputs | Actions written back | Source tools |
| Outputs | Alerts: contradictions, staleness, drift, risks | Owners |
| Outputs | What the company grants projects: ontology, process models, policies, people, budget, context | Project khoras |
| External interfaces | Source tools | Proxy sync |
| External interfaces | AI agents | khora API |
| External interfaces | Project khoras | khora interoperability |
| External interfaces | Principals' khoras (later) | khora interoperability |
 
The system boundary is:
- **Inside:** the company khora and the project khoras, each with its own model, proxies, claims and beliefs, decisions, processes, and work and relation state.
- **Outside:** the content that proxies point to, anything a project khora does not share with this company, and the execution of legal, statutory and payment acts.
## 3. Requirements
 
| ID | Type | Requirement | Priority | Verification |
| --- | --- | --- | --- | --- |
| R1 | Functional | The system shall hold a core organization ontology that departments and projects extend without modifying. | Must | Inspection: packs and projects add entities and relations only |
| R2 | Functional | The system shall align its core and department ontologies with established ontologies wherever one exists. | Should | Inspection of alignment mappings |
| R3 | Functional | The system shall let any entity be a proxy that points to where its content is and stays in sync with it. | Must | Test: a source change is reflected after sync |
| R4 | Functional | The system shall extract entities and claims from the content proxies point to, with source and confidence, and flag what doesn't map. | Must | Inspection of extraction reports |
| R5 | Functional | The system shall model work as goals, requirements, work items and definitions of done, linked to each other and nestable at any depth, in the company and in projects alike. | Must | Inspection |
| R6 | Functional | The system shall infer the state of work (what, who, toward which goal, how close to done) from evidence and match it against declared work. | Must | Test: inferred work state against a labelled period |
| R7 | Functional | The system shall support distributing work by capability, capacity and dependencies across all projects and company work, and give an overview at any level, from a work item to the whole portfolio. | Must | Test on a sample portfolio |
| R8 | Functional | The system shall hold processes as prescribed models that projects and departments instantiate, record their observed runs, and show the drift between them. | Must | Test on a known process |
| R9 | Functional | The system shall record decisions with options, evidence, decider, rationale and what they supersede. | Must | Inspection |
| R10 | Functional | The system shall hold knowledge as claims and beliefs with uncertainty and age, and surface contradictions and staleness. | Must | Test: conflicting sources raise a contradiction |
| R11 | Functional | The system shall model relationships between parties, inferred from interactions, with context, strength and recency. | Must | Test against known relationships |
| R12 | Functional | The system shall model opportunities of any kind, with estimated fit and value and paths to reach them. | Should | Inspection |
| R13 | Functional | The system shall model external entities (competitors, markets, institutions, regulation) as beliefs with evidence. | Should | Inspection |
| R14 | Functional | The system shall cover commercial, operations, finance, people and legal records as department packs over the core. | Should | Inspection per pack |
| R15 | Functional | The system shall define metrics as computations over the model, rolling up from projects to the company. | Should | Test: metrics recompute from source entities |
| R16 | Functional | The system shall give people and agents scoped context for any task, entity or question. | Must | Test: context matches scope and covers what the task needs |
| R17 | Functional | The system shall expose company and project actions to people and agents as governed actions. | Must | Test: a principal can do only what its scope grants |
| R18 | Functional | The system shall write actions back to source tools where they are the system of record. | Should | Round-trip test per tool |
| R19 | Functional | The system shall hold a project in the same shape whether it is a scope inside the company khora or its own project khora. | Must | Inspection |
| R20 | Functional | The system shall let a project move from a scope in the company khora to its own project khora without loss. | Should | Test: split a project; its work, history and links are intact |
| R21 | Functional | The system shall interoperate with project khoras: what a project shares appears in the company khora, and what the company grants is available in the project. | Should | Test: project work shows in the portfolio overview; a scope change on either side takes effect |
| R22 | Functional | The system shall let a project khora link to several company khoras, each seeing only what is shared with it. | Should | Test with two organizations on one project |
| R23 | Reliability | Any past state of the company or a project is reconstructable from the action log. | Must | Log replay |
| R24 | Security | Access is scope-based per department, project, role and party. | Must | Access tests |
 
Each requirement is atomic, testable, and traceable to a stakeholder need.
 
## 4. Architecture
 
- **Components:**
  - **Source connectors:** keep proxies synced with the sources they point to.
  - **Extractor:** reads content through proxies and adds entities and claims to the model.
  - **Organization model:** the core ontology and department packs.
  - **Work model:** goals, requirements, work items and definitions of done, inferred and declared, and their drift; in projects and in the company.
  - **Portfolio:** the company's projects, with allocation of people and budget and roll-up of their state.
  - **Process model:** prescribed process models and observed runs.
  - **Knowledge base:** claims, beliefs, decisions and external models.
  - **Network model:** parties, relationships, opportunities.
  - **Metrics:** computations over the model.
  - **Representations:** views for people.
  - **Context service:** scoped context for people and agents.
  - **Action layer:** governed actions, with write-back to sources.
  - **Project link:** carries what a project khora shares into the company khora, and what the company grants into the project khora.
- **Interactions:**
```mermaid
flowchart LR
  S[Source tools]
  C[Source connectors] -- sync proxies --> O
  O[(Company khora: core + packs + proxies)] -. proxies point to .-> S
  O --> X[Extractor] --> O
  K[Work in khora] --> O
  D[Declared intents] --> O
  PK[Project khoras] -- shared work, effort, decisions, knowledge --> L[Project link] --> O
  O -- ontology, process models, policies, people, budget --> L --> PK
  O --> W[Work model]
  O --> PF[Portfolio]
  O --> P[Process model]
  O --> B[Knowledge base]
  O --> N[Network model]
  O --> M[Metrics]
  W & PF & P & B & N & M --> R[Representations] --> U[People]
  W & PF & P & B & N --> CS[Context service]
  CS --> U
  CS --> A[Agents]
  U & A --> AL[Action layer] --> O
  AL -- write-back --> S
```
 
- **Company and project khoras:**
  - **Rule:** what exists because of the project and ends with it belongs to the project. What persists across projects, or is about the company itself, belongs to the company.
  - **Belongs to the project:**
    - The project's goals, requirements, work items, definitions of done, deliverables, milestones and dependencies.
    - Project roles and assignments. Participants are referenced from their organizations' khoras, not copied.
    - Process runs of the project.
    - Decisions made within the project.
    - Knowledge produced in the project.
    - Project risks.
    - The project's sources (repositories, documents, channels) as proxies.
    - Project-level metrics.
  - **Belongs to the company:**
    - People, teams, positions, capabilities and capacity.
    - Strategy, company goals and policies.
    - The portfolio: projects as entities, either scopes or links to project khoras, with allocated people and budget.
    - Prescribed process models.
    - Relationships, network and opportunities. A project may originate from an opportunity or a deal.
    - Department records: contracts, invoices, budgets, hiring and so on. A contract covering a project's deliverables belongs to the company; the deliverables belong to the project.
    - External models.
    - Company-wide knowledge and decisions.
    - Metrics across the company and portfolio.
  - **Across the link:**
    - Project goals link to the company goals they serve.
    - Assignments draw on company capacity; effort and cost flow back to the portfolio and finance.
    - People, parties and opportunities the project discovers are proposed to the company's network.
    - Knowledge and decisions the project shares stay owned by the project, and the company references them with provenance.
  - **Shared projects:** a project khora with several organizations belongs to none of them alone. Each organization's company khora links to it and sees only what is shared with it.
- **Data:**
  - **Core:** Party (person, team, organization, agent), Role, Responsibility.
  - **Direction:** Strategy, Plan, Policy.
  - **Work:**
    - Project: a scope in the company khora, or a link to a project khora.
    - Goal.
    - Requirement.
    - WorkItem (nestable).
    - DefinitionOfDone.
    - Deliverable, Milestone.
    - Assignment, Dependency, Commitment.
  - **Processes:** Process, ProcessRun.
  - **Knowledge:** Claim, Belief, Concept, Decision.
  - **Relations:** Relationship, Interaction, Opportunity.
  - **Department packs (examples):**
    - Commercial: Product, Offer, Deal, Customer, Campaign.
    - Operations: Resource, Asset, Supplier, Order.
    - Finance: Account, Transaction, Budget, Invoice.
    - People: Position, Candidate, Capability, Review.
    - Legal: Contract, Obligation, Risk.
  - **External:** Competitor, Market, Institution, Regulation, Technology.
  - **Metric.**
  - **Where they live:**
    - Any entity can be a proxy, pointing to where its content is. Documents, messages and records enter this way.
    - Intents, requirements, decisions and process models are internal.
    - Claims, beliefs, work state, relationship strength and metrics are computed.
    - Company and project entities are split as above.
  - **Ontology alignment (candidates):**
    - Organization: W3C Organization Ontology (ORG), FOAF, vCard.
    - Direction and goals: OMG Business Motivation Model (BMM).
    - Work and requirements: OSLC Change Management and Requirements Management.
    - Processes: BPMN 2.0.
    - Provenance: W3C PROV-O.
    - Concepts: SKOS.
    - Economic exchanges: REA (Resource-Event-Agent).
    - Commercial: schema.org.
    - Finance: FIBO.
    - People and skills: ESCO.
    - Time: OWL-Time.
    - Upper ontology for the core: gist.
- **Behavior:**
  - **The loop:** observe → extract → model → represent → act → observe.
  - **Project lifecycle:** opportunity or initiative → project (scope or project khora) → active → closed. A closed project khora persists as a record, and the company keeps its references.
  - **Failure handling:** to be specified.
- **Depends on khora:**
  - Proxies as an entity kind.
  - Governed actions.
  - Claims and beliefs with uncertainty and decay.
  - Extraction from proxies.
  - The shared concept space.
  - Principals, including agents.
  - Interoperability between khoras (PRD P1), for project khoras.
## 5. Constraints, assumptions and risks
 
- **Constraints:**
  - The first release is an overlay. Source tools stay the systems of record.
  - Legal, statutory and payment acts stay with people and the tools that hold that authority.
  - Project khoras depend on khora interoperability, which is post-launch in the PRD. Until then, projects are scopes in the company khora.
- **Assumptions:**
  - Most of a company's work leaves enough evidence in its tools to be inferred.
  - One core ontology can serve all departments and projects without constraining any of them.
  - Established ontologies cover most of the core and can be aligned without forcing their full shape.
- **Risks:**
| Risk | Impact | Mitigation |
| --- | --- | --- |
| The inferred picture of the company is confidently wrong | High | Confidence, traceability, contradiction flags, correction |
| The core ontology constrains a department or project | High | Packs and projects extend, never modify; review core changes |
| Write-back causes damage in source tools | High | Governed actions, drafts first, reversibility classes |
| Project and company state diverge (effort, budget, goals) | Medium | Explicit links across khoras; reconciliation flags |
| Established ontologies conflict with each other or with khora's kernel | Medium | Align through mappings, not wholesale adoption |
| Extraction volume and cost grow with the company | Medium | Tiered extraction, on-demand depth |
 
## 6. Verification
 
- **Dogfooding:** run our own company on it first, with at least one project as its own khora.
- **Replay:** reconstruct past states and decisions from the log.
- **Inference checks:** compare inferred work, relationships and process runs against labelled periods.
- **Split test:** move a project from a scope to its own khora and back-check its work, history and links.
## 7. Open questions
 
- [ ] Core vs pack boundary: which entities are core and which belong to departments?
- [ ] Which established ontologies to adopt, and how deeply: alignment by mapping or direct use?
- [ ] When does the brain become the system of record for something, and for what first?
- [ ] How is work inferred from evidence, and at what granularity?
- [ ] How is work distributed: by whom, and from which signals of capability and capacity?
- [ ] What does a project share with the company by default, and what needs an explicit grant?
- [ ] Can a project khora merge back into a company khora, and who decides?
- [ ] Shared project khoras: who governs them, and what happens to them when the project ends?
- [ ] What counts as an opportunity, and how are fit and value estimated?
- [ ] Which actions write back first, and to which tools?
- [ ] How do principals' khoras interoperate with the company's?
- [ ] Agent workflows, to be specified later.