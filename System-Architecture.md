### **System Architecture: PermitParser Ingestion Pipeline**
**Last Updated:** 2025-11-23

Quick Links:
- [Project Requirements](./Requirements)
- [Infrastructure and Tools](./Infrastructure-and-Tools)
- [Scraper Architecture](./Scraper-Backend-Documentation)
- [Performance Plan](./Performance-Plan)
- [Stakeholder's Montreal Parsing Pipeline (for reference)](./Montreal-Parsing-Pipeline-From-Stakeholder)



## 1. Architectural Patterns

The system employs a **Hybrid Orchestration-Choreography Model** (Saga Pattern) to address conflicting requirements between sequential transactional processing and massively parallel parsing.

*   **Google Cloud Tasks (Orchestration):** Manages transactional, sequential steps (initial decomposition and final aggregation) to guarantee reliability and prevent race conditions.
*   **Google Cloud Pub/Sub (Choreography):** Manages stateless, parallel parsing stage to achieve maximum performance and scalability.

### Core Patterns Used
*   **Saga Pattern:** The end-to-end workflow is a distributed transaction managed by Cloud Tasks (orchestration) and Pub/Sub (choreography).
*   **Fan-Out/Fan-In Pattern:** Work is fanned out in parallel via Pub/Sub and safely fanned back in sequentially via Cloud Tasks queue for aggregation.
*   **Strategy Pattern:** Used for scrapers, decomposition strategies, and parsers to allow for extensible, pluggable logic.
*   **Adjacency List Pattern:** Used to model the hierarchical `StructureNode` tree in BigQuery, enabling SQL-based hierarchical queries.



## 2. Stakeholder's Current Architecture

The stakeholder provided their existing architecture and data model, which informed our architectural decisions.

### 2.1. Stakeholder's Data Model
![Stakeholder ERD](./plantuml/img/stakeholder-erd.png)

The stakeholder's entity model centers on **MunicipalCase** as the primary business entity, with relationships to:
- **SourceDocument:** The raw documents scraped from municipal sources
- **Address:** Physical locations associated with each case
- **Permit:** Construction permits issued for the case
- **Stakeholder:** Individuals and organizations involved in the case

### 2.2 Stakeholder's Legacy Pipeline
[For Reference Only](Montreal-Parsing-Pipeline-From-Stakeholder)



## 3. System Design

### 3.1. Component Architecture
![Component Diagram](./plantuml/img/component-diagram.png)

Modular components integrate with the stakeholder's existing infrastructure (see [Infrastructure-and-Tools](./Infrastructure-and-Tools)).

### 3.2. Data Architecture
![Our ERD](./plantuml/img/erd.png)

**Stakeholder's Core Business Entities (BQ_Struct):**
- **MunicipalCase:** Central entity (not Project).
- **Address, Permit, Stakeholder:** Related to MunicipalCase.

**Processing Infrastructure (BQ_Meta):**
- **SourceDocument:** Raw scraped documents with GCS paths.
- **StructureRoot:** Processing state with `workUnitCount` and `completedWorkUnits` counters.
- **StructureNode:** Hierarchical document structure using Adjacency List pattern (`parentId` links).
- **WorkUnit:** Individual processing units with `rawContentGcsUri` and `parsedObjectGcsUri`.

**GCS-Stored Objects:**
- **ParsedObject:** Abstract - `ParsedText`, `ParsedTable`, `ParsedImage` stored in GCS.



## 4. Processing Pipeline Architecture

### 4.1 Scraping Pipeline 
The scraping pipeline is designed to be modular via the Strategy Pattern. Details can be found in [Scraper Backend Documentation](Scraper-Backend-Documentation).

### 4.2. Hybrid Parsing Pipeline
![Processing Domain Architecture](./plantuml/img/domain-model-parsing.png)

#### Stage 1: Orchestrated Decomposition (Transactional Fan-Out)
*   **CloudStorageTrigger** (Cloud Function) detects document uploads and enqueues tasks.
*   Cloud Tasks delivers **DocumentProcessingTask** to **DecompositionService** (Cloud Run).
*   DecompositionService orchestrates:
    - Delegates to **IHierarchicalChunker** for structure recognition.
    - Delegates to **IMunicipalCaseProcessor** for construction content filtering.
*   Creates records in BigQuery (BQ_Meta): `StructureRoot`, `StructureNode`, `WorkUnit`.
*   Stores raw content chunks in GCS.
*   Publishes N **WorkUnitCreatedEvent** messages to Pub/Sub (fan-out).

#### Stage 2: Choreographed Parallel Parsing
*   Pub/Sub auto-triggers dynamically scaling **ParserService** instances (Cloud Run).
*   Each instance:
    - Reads **WorkUnit** from BQ_Meta.
    - Fetches raw content from GCS.
    - Parses using **LangchainParser**.
    - Creates **ParsedObject** in GCS.
    - Updates **WorkUnit** in BQ_Meta.
    - Inserts parsed entities into BQ_Struct.
    - Enqueues **CompletionTrackerTask** in Cloud Tasks.

#### Stage 3: Orchestrated Sequential Aggregation (Transactional Fan-In)
*   **completion-tracker-queue** with `max_concurrent_dispatches: 1` ensures sequential processing.
*   **CompletionTrackerService** (Cloud Run):
    - Performs atomic read-modify-write on **StructureRoot**.
    - Increments `completedWorkUnits` counter.
    - When `completedWorkUnits == workUnitCount`, publishes **DocumentCompleteEvent**.
*   **CloudWorkflowTrigger** receives DocumentCompleteEvent and executes dbt transformation.

### 4.3. Sequence Diagram
![Sequence Diagram](./plantuml/img/sequence-diagram-parsing.png)

**Detailed Flow:**
1.  **Trigger:** Scrapy uploads document to GCS; CloudStorageTrigger detects upload.
2.  **Decomposition:** Service creates hierarchical sections, inserts metadata, and fans out events.
3.  **Parallel Parsing:** N parallel instances parse content, update DB, and enqueue completion tasks.
4.  **Sequential Aggregation:** Service atomically updates counter.
5.  **Automation:** Cloud Workflow triggers dbt transformation upon completion.

### 4.4. End-to-End Automation
![End-to-End Automation Sequence](./plantuml/img/end-to-end-automation-sequence.png)



## 5. Design Rationale

Decisions map to requirements in [Requirements](./Requirements):

| Decision | Linked Requirement | Justification |
| : | : | : |
| **Hybrid Orchestration-Choreography** | [`REQ-N-001`](Project-Requirements#req-n-001-integrity-isolation) (Integrity & Isolation) | Using Cloud Tasks for sequential aggregation prevents race conditions. |
| **Fan-Out/Fan-In Pattern** | [`REQ-N-001`](Project-Requirements#req-n-001-integrity-isolation) (Integrity & Isolation) | Ensures parallel processing while preventing data corruption during write steps. |
| **Adjacency List** | [`REQ-F-003`](Project-Requirements#req-f-003-data-integrity) (Data Integrity) | Enables SQL-based traversal of hierarchical document trees. |
| **Serverless Compute** | [`REQ-N-002`](Project-Requirements#req-n-002-observability) (Observability) | Minimizes operational overhead; enables explicit progress tracking via counters. |
| **Granular Retry Logic** | [`REQ-N-003`](Project-Requirements#req-n-003-resilience) (Resilience) | Allows retrying specific WorkUnits without re-processing entire documents. |
| **Legacy Integration** | [`REQ-C-002`](Project-Requirements#req-c-002-legacy-scraping), [`REQ-C-005`](Project-Requirements#req-c-005-legacy-frontend) | Retains Scrapy and Next.js as per stakeholder constraints. |