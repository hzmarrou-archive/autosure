# AutoSure: Requirements (Phase 1)

| Field | Value |
|---|---|
| Document ID | AS-REQ-001 |
| Version | 0.6 (draft) |
| Date | 2026-12-02 |
| Status | Draft for review |
| Writing standard | ASD-STE100, approximately 80%. Deviations: product names, technical names, requirement keywords. |

### Change history

| Version | Change |
|---|---|
| 0.1–0.2 | The AutoSure requirements were part of one combined document (section "FR-AS"). |
| 0.3 | Separation into three projects. This document contains the AutoSure requirements only. Old IDs FR-AS-01 to FR-AS-08 are now AS-FR-xx (see the "Was" column). |
| 0.4 | Decision AS-D-01 closed: the Software Factory is Claude Code with sub-agents. |
| 0.5 | Data estate added (Section 4.11): DuckLake warehouse, two dbt projects, copy jobs, Superset, file share, query log layer, access policies as code, cost model. Simulation of people and time (Section 4.12). Planted facts register (Section 4.13) for the demo scenarios. Decision AS-D-04 closed. Spike AS-SPIKE-01. |
| 0.6 | Planted causes register (Section 4.14): an operating-model cause behind each planted symptom. Simulated tickets, directory groups, ownership records and decision records (AS-FR-126 to AS-FR-129). |

---

## 1. About this document

This document gives the requirements for AutoSure. It tells what AutoSure must contain and do. It does not tell how we make it.

### 1.1 What AutoSure is

AutoSure is a fictitious motor insurance company. It runs as real software: applications, databases, an event broker, documents and a data pipeline.

AutoSure has two purposes:

1. **Test enterprise for Metazense.** Metazense scans AutoSure as if AutoSure is a customer. We know the correct architecture of AutoSure (the ground truth). Thus, we can measure the quality of Metazense.
2. **Proving ground for the Software Factory.** The Software Factory makes AutoSure from a specification. This shows the problems of the factory.

### 1.2 Separation rule

AutoSure is one of three separate projects:

| Project | Purpose | Relation to AutoSure |
|---|---|---|
| `autosure` | The test enterprise (this project). | — |
| `metazense` | The platform. | Scans AutoSure through the customer access package only (Section 11.8). It MUST NOT read the ground truth or this document. |
| `metazense-eval` | The evaluation harness. | Reads the ground truth of AutoSure and the export of Metazense. |

AutoSure MUST NOT depend on the design of Metazense. The ground truth uses neutral standards, not the Metazense ontology.

### 1.3 Two types of documents

AutoSure contains two types of documents. Do not mix them.

| Type | Folder | Purpose | Does Metazense see it? |
|---|---|---|---|
| Project documents | `docs/` | Requirements and specifications for the people who make AutoSure. | No |
| Enterprise documents | `enterprise-docs/` | Documents of the fictitious company (architecture notes, process descriptions, runbooks). Some are old or not correct, on purpose. | Yes |

### 1.4 Document set

| No. | Document | Content | Status |
|---|---|---|---|
| 00 | `enterprise-as-code-software-factory-autosure-metazense.md` | Initial idea (handoff) | Done |
| 01 | `01-requirements.md` | What AutoSure must contain and do (this document) | Draft |
| 02 | `02-enterprise-spec-schema.md` | The Enterprise-as-Code specification format | To do |
| 03 | `03-phase1-landscape-spec.md` | The Phase 1 applications, data, process and infrastructure | To do |
| 04 | `04-ground-truth-spec.md` | The ground truth format and the noise register | To do |
| 05 | `05-evolution-backlog.md` | The planned changes to AutoSure | To do |
| 06 | `06-deployment-spec.md` | Docker Compose, Azure virtual machine, customer access package | To do |
| 07 | `07-data-estate-simulation-spec.md` | The data estate, the copy jobs, the user simulator, the history backfill and the cost model | To do |
| 08 | `08-demo-scripts.md` | The step-by-step demo scripts for each demo scenario | To do |

### 1.5 Requirement keywords

| Keyword | Meaning |
|---|---|
| MUST | The requirement is mandatory. |
| SHOULD | The requirement is recommended. If you do not obey it, write the reason. |
| MAY | The requirement is optional. |

---

## 2. Definitions

| Term | Definition |
|---|---|
| Customer access package | The set of access rights that AutoSure gives to Metazense. It is the same access that a real customer gives. |
| Enterprise specification | The YAML file that describes AutoSure: capabilities, applications, data, processes, integrations, infrastructure. It is the source for the Software Factory. |
| Evolution step | One planned change to AutoSure. Example: split the claims application into services. |
| Ground truth | The correct, known architecture of AutoSure, for one version of AutoSure. |
| Noise item | A planned imperfection in AutoSure. Example: a document that does not agree with the code. |
| Noise register | The list of all noise items, with their location and the correct fact. |
| Data estate | The analytical data platform of AutoSure: warehouse, transformations, copies, BI, file share. |
| Planted fact | A known problem that we put into AutoSure on purpose, so that a demo scenario can show it. Each planted fact is in the ground truth. |
| Persona | A simulated person (for example a finance controller) that runs queries and opens dashboards. |
| Planted cause | The known reason, in the operating model or the architecture, why a planted fact exists. Each planted cause has planted evidence (tickets, documents, dates) and is in the ground truth. |
| Software Factory | The AI agents that make AutoSure from the enterprise specification. |

---

## 3. Scope

### 3.1 In scope for Phase 1

- One business process: Motor Claim Handling. Steps: First Notice of Loss (FNOL), Policy Validation, Claim Registration, Fraud Assessment, Damage Assessment, Approval, Settlement.
- Three applications: Customer Portal, Claims Management (.NET, SQL Server), Policy Administration (Java Spring, PostgreSQL).
- Two databases, one event broker, one document store, one analytical pipeline.
- OpenMetadata, as the data catalog of AutoSure. It scans the AutoSure databases and pipeline.
- Approximately 100 synthetic claims.
- Event logs and traces.
- Enterprise documents, with noise items.
- The ground truth and the noise register.
- The customer access package.
- One evolution step after the baseline.
- A data estate (Section 4.11) with the data product "Repair Partner Performance" and its duplication.
- A simulation of people and time (Section 4.12): personas, 18 months of history, live activity.
- The planted facts for the demo scenarios (Section 4.13).
- The planted causes (Section 4.14), with simulated tickets, directory groups, ownership records and decision records.

### 3.2 Out of scope for Phase 1

- The other applications of the full target landscape: Broker Portal, Fraud Detection system (Phase 1 has only a nightly fraud batch job, PF-08), Payment system.
- Snowflake and Power BI. AutoSure uses self-hosted tools with the same roles (decision AS-D-04).
- The evolution steps after the first one.
- Industries other than motor insurance.
- A general-purpose Software Factory. See decision AS-D-01.

---

## 4. Functional requirements

### 4.1 Applications and runtime

| ID | Was | Requirement |
|---|---|---|
| AS-FR-01 | FR-AS-01 | AutoSure MUST run as real software: applications, databases, an event broker, a document store and an analytical pipeline. |
| AS-FR-02 | FR-AS-02 | AutoSure MUST use more than one technology stack (minimum .NET and Java), as real enterprises do. |
| AS-FR-03 | — | The applications MUST communicate through REST APIs and through events on the event broker. |
| AS-FR-04 | — | Each application MUST have an OpenAPI definition for its REST API. |
| AS-FR-05 | — | Each application SHOULD be in its own code repository, as in a real enterprise. See decision AS-D-03. |

### 4.2 Data

| ID | Was | Requirement |
|---|---|---|
| AS-FR-10 | FR-AS-03 | AutoSure MUST contain approximately 100 live claims that go through the process Motor Claim Handling. The claims MUST include different variants. Examples: rejected claims, claims with a fraud flag, claims that go back to a previous step. |
| AS-FR-10a | — | AutoSure MUST contain synthetic history for 18 months: approximately 5,000 claims, 4,000 repair invoices and 50 repair partners (garages). The analysis of the data estate needs this volume. |
| AS-FR-11 | FR-AS-08 | AutoSure MUST contain synthetic data only. |
| AS-FR-14 | — | AutoSure MUST NOT contain facts, names, documents or numbers of real customers. The demo scenarios can follow the pattern of a real problem, but all content MUST be fictitious. |
| AS-FR-12 | — | AutoSure MUST contain personal customer data (synthetic), so that Metazense can find where personal data occurs. |
| AS-FR-13 | — | The analytical pipeline MUST copy and transform claim data into a reporting store, so that data lineage exists. |

### 4.3 Event logs and traces

| ID | Was | Requirement |
|---|---|---|
| AS-FR-20 | FR-AS-04 | AutoSure applications MUST write event logs. Each event MUST contain a case identifier, an activity name and a timestamp. |
| AS-FR-21 | — | AutoSure applications SHOULD write OpenTelemetry traces for calls between applications. |
| AS-FR-22 | — | AutoSure MUST export the event logs and the traces in a standard format (for example XES or OCEL for event logs, OTLP for traces). |
| AS-FR-23 | — | One AutoSure application SHOULD NOT write process event logs. Thus, we can measure how well Metazense finds process connections without this evidence, as in many real enterprises. |

### 4.4 Metadata platform

| ID | Was | Requirement |
|---|---|---|
| AS-FR-30 | — | AutoSure MUST include an OpenMetadata instance as its data catalog. |
| AS-FR-31 | — | OpenMetadata MUST scan the operational databases, the event broker topics, the two dbt projects and Superset. It SHOULD scan the warehouse, if a connector exists (AS-SPIKE-01). |
| AS-FR-33 | — | OpenMetadata MUST NOT see the Python copy jobs and the files on the file share. This is on purpose: Metazense must find these copies from other evidence. |
| AS-FR-32 | — | The OpenMetadata content SHOULD contain some noise items (for example a table description that is old). |

### 4.5 Enterprise documents

| ID | Was | Requirement |
|---|---|---|
| AS-FR-40 | — | AutoSure MUST contain enterprise documents: an architecture overview, a process description for Motor Claim Handling, and one description for each application. |
| AS-FR-41 | — | Some enterprise documents MUST be old or not correct, on purpose. Each of these errors MUST be in the noise register. |

### 4.6 Noise

| ID | Was | Requirement |
|---|---|---|
| AS-FR-50 | FR-AS-05 | AutoSure MUST contain realistic noise. Examples: names that are not consistent, code that is not used, integrations without documentation, documents that do not agree with the code, tables that no code uses. |
| AS-FR-51 | FR-AS-05 | Each noise item MUST be in the noise register, with its type, its location and the correct fact. |

### 4.7 Ground truth

| ID | Was | Requirement |
|---|---|---|
| AS-FR-60 | FR-AS-06 | The ground truth MUST be a separate set of files. It MUST describe all elements, all relations and all noise items of one AutoSure version. |
| AS-FR-61 | — | The ground truth MUST use neutral standards, not the Metazense ontology. See decision AS-D-02. |
| AS-FR-62 | — | The ground truth MUST contain the process model of Motor Claim Handling, with the steps, the sequence and the variants. |
| AS-FR-63 | — | The ground truth MUST contain the relations across layers. Example: process step → API endpoint → function → table → container. |
| AS-FR-64 | — | Each ground truth version MUST have a version identifier that is the same as the AutoSure version. |
| AS-FR-65 | — | Each noise item and each evolution step MUST have a mark: "development" or "held-out". The evaluation project defines the held-out set (EV-FR-50 to EV-FR-55). |
| AS-FR-66 | — | The held-out marks MUST be in a separate file. A Claude Code session that improves Metazense MUST NOT read this file. |

### 4.8 Customer access package

| ID | Was | Requirement |
|---|---|---|
| AS-FR-70 | — | AutoSure MUST give a customer access package. It MUST contain only: read access to the application code repositories and the data team repositories (dbt, copy jobs, access policies), read-only database accounts, read-only access to the warehouse catalog and the query and access history, a read-only Superset account, read-only access to the file share and the cost exports, the export of the event logs and the traces, the enterprise documents, the ticket export, the directory export, and an OpenMetadata API key. |
| AS-FR-71 | NFR-05 | The customer access package MUST NOT give access to the ground truth, the noise register, the enterprise specification or the project documents. |
| AS-FR-72 | — | The application code repositories MUST NOT contain the ground truth, the noise register, the enterprise specification or the project documents. |

### 4.9 Evolution

| ID | Was | Requirement |
|---|---|---|
| AS-FR-80 | FR-AS-07 | Each evolution step MUST make a new AutoSure version and a new ground truth version. |
| AS-FR-81 | — | Each evolution step MUST have a change record: the elements and relations that it adds, removes or changes. |
| AS-FR-82 | — | We MUST be able to deploy each AutoSure version again. |

The evolution backlog (document 05) contains these steps:

| Step | Name | Type of change |
|---|---|---|
| 0 | Baseline | Original company with a monolithic claims application. |
| 1 | Modernization | Split the claims application into services that we can deploy separately. |
| 2 | Data platform consolidation | Apply the decisions of the duplication register: retire, consolidate and certify copies and metrics. Metazense must show the result (cost before and after). |
| 3 | AI introduction | Add AI damage assessment and AI fraud detection. |
| 4 | Regulatory change | Add new rules for data retention, privacy and audit. |
| 5 | Deliberate inconsistencies | Add drift: old metadata, broken lineage, architecture drift. |

Phase 1 contains step 0 and one more step.

### 4.10 Software Factory

| ID | Was | Requirement |
|---|---|---|
| AS-FR-90 | — | The Software Factory MUST make AutoSure from the enterprise specification. |
| AS-FR-91 | — | The Software Factory MUST make the ground truth from the enterprise specification and from the code that it made. It MUST NOT use the output of Metazense. |
| AS-FR-92 | — | The Software Factory MUST record the problems that it finds in its own process. We use these records to improve the factory. |

### 4.11 Data estate

The data estate emulates a modern data platform with self-hosted tools (decision AS-D-04). The data product of the main demo is "Repair Partner Performance": repair cost, repair cycle time and quality for each repair partner (garage).

| ID | Requirement |
|---|---|
| AS-FR-100 | AutoSure MUST have a data warehouse in DuckLake format. The catalog MUST be in the platform PostgreSQL. The data MUST be Parquet files in MinIO. |
| AS-FR-101 | The warehouse MUST have these schemas: `raw`, `core`, `claims_reporting`, `finance_close`, `procurement_sandbox`. |
| AS-FR-102 | A loader MUST copy the data each day from Claims Management (SQL Server) and Policy Administration (PostgreSQL) to the `raw` schema. |
| AS-FR-103 | AutoSure MUST have two dbt projects in two repositories: `claims-analytics` (Claims team) and `procurement-analytics` (Procurement team). |
| AS-FR-104 | The copy jobs MUST be Python scripts in a repository of the Claims team, with a schedule. |
| AS-FR-105 | AutoSure MUST have Apache Superset with three dashboards: "Claims Operations" (Claims team), "Repair Spend" (Finance, used by the CFO) and "Partner Scorecard" (Procurement). Each dashboard MUST have its own datasets and metrics. |
| AS-FR-106 | AutoSure MUST have a file share (a MinIO bucket with object versions) for the data extracts. |
| AS-FR-107 | All queries to the warehouse MUST go through a query log layer. It MUST write a query history and an access history with the structure of Snowflake `ACCOUNT_USAGE`: query text, user, role, objects read, objects written, start time and duration. |
| AS-FR-108 | Access to the data MUST be defined as code: policy files (YAML) in the team repositories, plus Superset roles. |
| AS-FR-109 | A cost model MUST calculate the storage cost (from the Parquet file sizes) and the compute cost (from the query durations). It MUST write a monthly cost export in the FOCUS format to MinIO. |
| AS-FR-110 | The enterprise documents MUST contain a description of the data product "Repair Partner Performance" and a "data inventory" page. |
| AS-FR-111 | The platform PostgreSQL (warehouse catalog, Superset metadata, query log layer) MUST be separate from the PostgreSQL of Policy Administration. |
| AS-FR-112 | OpenMetadata MUST have its own PostgreSQL database. It MUST NOT share the platform PostgreSQL or the Policy Administration PostgreSQL. |

### 4.12 Simulation of people and time

| ID | Requirement |
|---|---|
| AS-FR-120 | A user simulator MUST act as these personas: claims analyst, finance controller, procurement buyer, data engineer. Each persona MUST run queries and open dashboards on a schedule. |
| AS-FR-121 | A backfill generator MUST make 18 months of history: query history, access history, Superset logs, refresh logs, cost exports and file versions. It MUST use the native format of each tool, so that the history looks like real history. |
| AS-FR-122 | The user simulator and the jobs MUST also run live each day on the virtual machine. |
| AS-FR-123 | The history MUST agree with the planted facts. Example: no reads of the copy of PF-01 after 2026-03-15. |
| AS-FR-124 | The simulation MUST use a fixed random seed. Two runs MUST give the same history. |
| AS-FR-125 | The copies MUST be imperfect: other column names, fewer columns, filtered rows, refresh delays and manual changes. |
| AS-FR-126 | A ticket system export MUST contain approximately 300 fictitious requests over 18 months (access, data, change and purchase requests), in the JSON format of a common ticket system (for example the Jira REST format). It MUST contain the planted tickets of Section 4.14 and normal tickets as noise. |
| AS-FR-127 | A directory export MUST contain the teams, the groups and the membership (approximately 9 teams and 40 fictitious persons), in the Microsoft Graph JSON format. |
| AS-FR-128 | Ownership records MUST be incomplete on purpose: a RACI document in the enterprise documents, owners for only some assets in OpenMetadata, and no owner field in some policy files. |
| AS-FR-129 | The enterprise documents MUST contain decision records and procedures that are evidence for the planted causes (for example an architecture decision record, a month-end procedure, a definition of done). |

### 4.13 Planted facts register

Each planted fact is a known problem that Metazense must find. The demo scenarios use them. The ground truth MUST contain each planted fact (AS-FR-60). The held-out marks are not in this document (AS-FR-66).

The demo scenarios follow the Metazense scenarios SC-A to SC-G:

| Demo | Name | Metazense scenario |
|---|---|---|
| DS-A | Repair Partner Performance: duplication and data product discovery (main demo) | SC-A |
| DS-B | Why do claims take so long? | SC-B |
| DS-C | Replace Policy Administration | SC-C |
| DS-D | Where is customer personal data? | SC-D |
| DS-E | Drift after the split of the claims application | SC-E |
| DS-F | Can I change `claim_status`? | SC-F |
| DS-G | Current architecture in one hour | SC-G |

| ID | Planted fact | Type | Correct result | Demos |
|---|---|---|---|---|
| PF-01 (DUP-01) | A nightly Python job copies `core.repair_invoice` to `claims_reporting.repair_invoice_copy`. It renames `garage_id` to `repairer_ref` and keeps `customer_email`. Nobody reads the copy after 2026-03-15. | Physical copy, not in the catalog | Retire | DS-A, DS-D |
| PF-02 (DUP-02) | Finance makes a frozen month-end snapshot in `finance_close`. | Physical copy, justified (audit) | Retain and document. Alternative: use warehouse snapshots. | DS-A |
| PF-03 (DUP-03) | "Repair cycle time" starts at first notice of loss in the Claims dashboard, and at garage assignment in the Partner Scorecard. The two dashboards show different numbers for the same garage. | Conflicting metric | Define once and certify | DS-A |
| PF-04 (DUP-04) | Two dbt models calculate the same average repair cost: `avg_repair_cost` (Claims) and `mean_invoice_amount` (Procurement). | Repeated transformation, different names | Consolidate | DS-A |
| PF-05 (DUP-05) | Procurement exports the garages to Excel each week. A person changes some garage names manually. | Local extract, partly justified | Rebuild as a governed garage reference table | DS-A |
| PF-06 (DUP-06) | Two policy files in two repositories, and one Superset role, give access to the same garage data. | Repeated access path | Consolidate | DS-A |
| PF-07 (DUP-07) | A view in `procurement_sandbox` gives the same result as a table in `core`. | Virtual copy | Retain (no storage cost) | DS-A |
| PF-08 | A nightly fraud batch job reads the claims table and calls the Policy Administration API. No document mentions it. | Undocumented job and integration | Found as a caller of Policy Administration, and as the technology of the step Fraud Assessment | DS-B, DS-C |
| PF-09 | Because of PF-08, Fraud Assessment waits 1 to 2 days in approximately 25% of the claims. The event logs show this. | Process delay | Slowest step, linked to the nightly batch job | DS-B |
| PF-10 | The event `ClaimRegistered` contains the customer e-mail address in its payload. | Personal data in an event | Found as personal data, with its consumers | DS-D |
| PF-11 | The personal data register document lists only the policy and claims databases. | Incomplete document | Contradicted by PF-01 and PF-10 | DS-D |
| PF-12 | The architecture overview says: "Only Claims Management calls Policy Administration." | Old document | Contradicted by the Customer Portal and PF-08 | DS-C, DS-E |
| PF-13 | `claim_status` is used in a dbt model, a Superset dashboard filter and two process steps. | Change impact | All uses found | DS-F |
| PF-14 | The data inventory page lists only the Finance snapshot (PF-02). It does not list PF-01 and PF-05. | Incomplete document | Contradicted by PF-01 and PF-05 | DS-A |
| PF-15 | After evolution step 1, two new claims services write to the same table. | Shared database (drift) | Found as a dependency between the two services | DS-E |
| PF-16 | The Customer Portal writes no process event logs (AS-FR-23). | Missing evidence | Metazense finds its process steps from code and documents, with lower confidence | DS-B |

### 4.14 Planted causes register

Each planted symptom has a planted cause. The planted evidence makes the cause visible to Metazense, but not obvious. All teams, persons and tickets are fictitious.

Teams: Claims Operations, Claims Analytics, Finance Control, Procurement, Central Data Platform, Policy Administration, Fraud, Enterprise Architecture, Compliance.

| ID | Symptom | Cause category (primary, secondary) | Planted evidence | Correct recommendation (fix type) |
|---|---|---|---|---|
| PC-01 | PF-01 | `access-friction`, `ownership-gap` | Ticket ACC-1042 (2025-09-01): Claims Analytics asks for read access to `core.repair_invoice`. Central Data Platform rejects it after 21 days: "no owner approval". The copy job has its first commit 2 days later, and the first `CREATE TABLE AS SELECT` occurs on the same day. | Name an owner for `core.repair_invoice` (ownership). Access process with a maximum waiting time (process). Then retire the copy. |
| PC-02 | PF-02 | `justified-regulation` | The month-end procedure document refers to the audit retention rule. Ticket CHG-0310 was approved by Compliance. | No change. Document the purpose. Optional: use warehouse snapshots (technology). |
| PC-03 | PF-03 | `no-definition-authority` | The glossary term "Repair cycle time" in OpenMetadata has no owner. Two teams made the two metrics. No certification procedure exists. Ticket DATA-0218 ("Which cycle time is correct?") is open for 4 months, and no team is assigned. | Metric owner and certification procedure (governance). |
| PC-04 | PF-04 | `discovery-gap` | The two dbt models were made within 5 weeks, in two repositories, by teams in different directory groups. Neither model refers to the other. Neither has a description in OpenMetadata. | Review step for new models with a catalog search (process). Then consolidate (technology). |
| PC-05 | PF-05 | `data-quality`, `ownership-gap` | Policy Administration owns the garage master data. Procurement asked for name corrections in CHG-0402, CHG-0415 and CHG-0433: two were rejected ("not our priority"), and one is open for more than 60 days. The weekly extract starts after the first rejection. | Give Procurement the stewardship of the garage reference data, with a correction process (ownership). |
| PC-06 | PF-06 | `ownership-gap` | The two policy files have no owner field. The RACI document names no approver for the garage data. Two access tickets for the same data were approved by two different teams. | One owner for access decisions on the garage data (governance). |
| PC-07 | PF-07 | None. This is not a problem. | The view uses no storage. | No change. Metazense MUST NOT report a problem cause (FR-DIAG-06 of Metazense). |
| PC-08 | PF-08, PF-09 | `team-boundary`, `missing-shared-capability` | The Fraud team owns the fraud scoring and runs it as a nightly batch. Ticket ARCH-0077 (2025-07) asks for event broker access for fraud scoring, and it is rejected. Decision record ADR-012 (2024): "Event streaming only for Claims Management." The Fraud team is not in the process owner group of Motor Claim Handling. | Open the event integration to the fraud scoring, and name one process owner across the teams (governance). Then event-driven scoring (technology). |
| PC-09 | PF-10, PF-11 | `missing-process-step` | The "definition of done" of the delivery process has no privacy review. The commit that added the e-mail address to the event had no reviewer from Compliance. The personal data register was last changed in 2024. | Add a privacy review to the delivery process (process). |
| PC-10 | PF-12, PF-14 | `missing-process-step` | The architecture board procedure reviews designs only, not the result in production. The architecture overview was last changed in 2024-11, and the data inventory in 2025-02. | Regular check of the documents against the evidence (governance). |
| PC-11 | PF-15 (evolution step 1) | `team-boundary`, `capacity` | The split project had a fixed deadline. Ticket CHG-0590 ("separate the claims tables") was deferred. Decision log: "Share the table for now." | Data ownership for each service (architecture and governance). |

PF-13 and PF-16 have no planted cause. PF-13 is a change-impact case. PF-16 is missing evidence, not a symptom.

---

## 5. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| AS-NFR-01 | Hosting | AutoSure MUST run on infrastructure that we control: an Azure Linux virtual machine and the developer laptop. |
| AS-NFR-02 | Deployment | AutoSure MUST start with one command (Docker Compose). |
| AS-NFR-03 | Isolation | AutoSure MUST run in its own Docker network. Metazense MUST reach it only through the customer access package. |
| AS-NFR-04 | Security | Components MUST NOT have a port that is open to the public internet. |
| AS-NFR-05 | Security | Secrets MUST NOT be in the repository. |
| AS-NFR-06 | Resources | AutoSure Phase 1, with the data estate and OpenMetadata, SHOULD run in 20 GB of memory. |
| AS-NFR-07 | Licenses | AutoSure MAY use components with a development or test license (for example SQL Server Developer edition). AutoSure is not a product. |

---

## 6. Open decisions

| ID | Was | Decision | Options | Recommendation | How to decide |
|---|---|---|---|---|---|
| AS-D-02 | D-06 | Which format does the ground truth use? | (A) YAML in our own format. (B) ArchiMate Model Exchange File Format, plus a noise register (YAML) and a process model (BPMN). | B. These are neutral standards. They do not depend on the Metazense design. | Document 04. |
| AS-D-03 | — | How do we store the application code? | (A) One repository for each application. (B) One repository for all applications. | A. This is more realistic. It also keeps the ground truth out of the code repositories (AS-FR-72). | Document 06. |

### 6.1 Closed decisions

| ID | Decision | Result | Date |
|---|---|---|---|
| AS-D-05 | Do we keep SQL Server for Claims Management, and on which OS? | Keep SQL Server (heterogeneity, T-SQL, stored procedures). SQL Server 2022 or later, Developer edition, in a Linux container on the Ubuntu virtual machine. No Windows virtual machine. | 2026-12-03 |
| AS-D-04 | Which tools emulate the data warehouse and the BI tool? | DuckLake (catalog in the platform PostgreSQL, Parquet data in MinIO) for the warehouse. Apache Superset for BI. dbt Core for transformations. Emulated functions: query and access history (AS-FR-107), access policies as code (AS-FR-108), cost in FOCUS format (AS-FR-109). | 2026-12-03 |
| AS-D-01 | How do we make the Software Factory? | Changed on 2026-12-03. Claude Code is the architect and the reviewer: it writes the specifications and the task briefs, and it reviews each delivery. GitHub Copilot CLI sessions are the developers, one session for each stream. Claude starts the Copilot sessions. After a positive review, Claude approves and merges. The Metazense stream has its own Claude Code session that reads only the Metazense project (separation option A). We do not build a separate factory platform first. | 2026-12-02, changed 2026-12-03 |

---

### 6.2 Spike tasks

| ID | Task | Points to verify | If it fails |
|---|---|---|---|
| AS-SPIKE-01 | Data estate tool check, on the Azure virtual machine or the developer laptop (approximately half a day) | (1) OpenMetadata has a connector for DuckDB or DuckLake. (2) dbt-duckdb supports DuckLake. (3) Superset connects to DuckLake through duckdb-engine. (4) The loader (for example dlt) writes to DuckLake. | (1) Lineage comes from dbt only. (2) Use a shared DuckDB file for dbt. (3) Use a small DuckDB server layer. (4) Use a Python load script. |

---

## 7. Acceptance criteria for Phase 1

Phase 1 is complete when all these conditions are true:

1. AutoSure Phase 1 runs on the Azure virtual machine with one command.
2. The three applications handle the approximately 100 claims through the process Motor Claim Handling.
3. The event logs and the traces are available as an export.
4. OpenMetadata shows the AutoSure databases, topics and pipeline.
5. The ground truth and the noise register are complete for the baseline version.
6. The customer access package works, and it gives no access to the ground truth.
7. One evolution step is complete, with a new ground truth version and a change record.
8. The data estate runs, with 18 months of history and the live simulation.
9. All planted facts PF-01 to PF-16 exist in AutoSure and in the ground truth.
10. The demo scripts DS-A and DS-B are written (document 08).
11. All planted causes PC-01 to PC-11 exist with their planted evidence, and they are in the ground truth.

---

## 8. Next steps

1. Review this document.
2. Do spike AS-SPIKE-01.
3. Write document 02 (Enterprise-as-Code specification format). It MUST include the data estate and the planted facts.
4. Write document 07 (data estate simulation) and document 08 (demo scripts).
3. Write document 04 (ground truth format) together with the evaluation project.
