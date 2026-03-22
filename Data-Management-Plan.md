# Data Management Plan

**Last updated:** 2026-03-22

[LEGACY PAGE from PermitParser. Not applicable to PlayLocal. Needs update.]

## 1. Purpose and Scope

This document defines finalized governance decisions for data classification, storage architecture, retention, quality, and lineage within the PermitParser project. It operationalizes stakeholder directives from Iteration 4 Debrief (2025-11-19) and closes previously open questions. Remaining open items are explicitly listed.

Key mitigated risks: [RISK-5 (Data Integrity and Decisioning Failure)](Risks-(Top-5)---Mitigation---Links), [RISK-3 (Non-Compliance with Data Privacy (PII))](Risks-(Top-5)---Mitigation---Links), [RISK-4](Risks-(Top-5)---Mitigation---Links)/[RISK-4 (Facilitation of Speculation)](Risks-(Top-5)---Mitigation---Links).

Risk Register: [Risks-(Top-5)---Mitigation---Links](Risks-(Top-5)---Mitigation---Links).

## 2. Data Classification

* **Raw Documents**: Immutable source artifacts (PDF, HTML, etc.). Evidentiary baseline.
* **Parsed / Processed Data**: Structured entities (e.g., `ParsedObject`, `StructureNode`). Primary analytical asset.
* **Metadata**: Operational and lineage facts (timestamps, source URI, parser version, municipality code, page indices, error codes, retry counters).

## 3. Storage & Segregation Architecture

### 3.1 Raw Document Segregation (Resolved)
Decision: Separate physical Cloud Storage buckets per municipality.
Rationale: Simplifies audit trails, isolates schema differences, aligns with access patterns (users rarely cross-municipality simultaneously), and supports municipality-specific operational controls.
Example Naming (illustrative): `raw-docs-laval`, `raw-docs-montreal`.

### 3.2 Processed Data Layout (Resolved)
Decision: Single BigQuery dataset (e.g., `permitparser_processed`) for all municipalities with logical separation via a required `municipality_code` field + supporting partitioning/clustering.
Benefits: Unified analytics surface, simpler schema evolution, cheaper cross-municipality aggregation without managing multiple datasets.

### 3.3 Presentation / Unified Schema (Pending)
Requirement: A unified presentation-layer schema for customer-facing views, regardless of underlying raw segregation.
Status: Awaiting finalized schema definition from stakeholder (Clement). Tracked as open item **DMP-07**.

### 3.4 Stakeholder / Tenant Data Model (Resolved)
Decision: No global consolidated stakeholder table will be enforced, duplication is OK across municipalities.
Rationale: Low cross-municipality query demand; avoids premature complexity; acceptable to stakeholder.

## 4. Data Retention & Lifecycle (Resolved)

### 4.1 Raw Documents
Policy: **Infinite retention for all ingested documents.** Stakeholder directive: "storage is not the expensive part" No deletion or archival is planned for any raw document at this time. Out-of-scope/irrelevant artifacts (failed type detection, unsupported formats) are not to be discarded, maybe quarantined or tagged for clarity.

Risk Considerations: Public municipal documents → low privacy exposure; infinite retention aids reproducibility & lineage (mitigates [RISK-5](Risks-(Top-5)---Mitigation---Links)).

### 4.2 Processed / Parsed Data
Policy: **Infinite retention in BigQuery for all processed/parsed data.** No archival or deletion schedule is planned. Historical records support longitudinal analysis and reprocessing verification. Storage is considered cheap compared to the cost of re-running any processing.
Cost Mitigation: Utilize partitioning (e.g., by `ingest_date`) and clustering (e.g., by `municipality_code`) to control query cost; periodic review of storage usage only.

### 4.3 Metadata & Operational Logs
Policy: **All metadata and operational logs are retained indefinitely for now.** Core lineage + error metadata is always kept (supports dbt lineage + compliance audits). No TTL or deletion is currently planned, even for high-volume transient execution logs. This may be revisited in the future, but the current policy is to keep everything indefinitely.

## 5. Data Quality & Lineage

### 5.1 Validation (Partially Open)
Automated Validation Rules: TBD formal list (e.g., mandatory fields, enum domain checks, document-type compatibility). Still tracked under **DMP-05**.
Confidence Scoring: TBD (stakeholder may adopt future AI + BQ ML scoring; out of current scope).

### 5.2 Manual Review (Resolved Current State)
Current State: Stakeholder performs manual spot checks externally. Internal Admin View (US 10.3) will provide side-by-side `RawDocument` vs `ParsedObject` comparison in a separate Firebase/Firestore-backed backend (never exposed to customers).

### 5.3 Data Lineage (Resolved)
Mandatory: End-to-end lineage is REQUIRED. Each `ParsedObject` must reference: raw document identifier, page index range (nice-to-have: per-page trace), parser version, extraction timestamp, municipality code, work-unit ID, retry attempt count, and originating error code if from a retry/DLQ.

Supports: dbt metadata modeling, auditability, efficient reprocessing after parser upgrades (mitigates [RISK-5](Risks-(Top-5)---Mitigation---Links)) and transparency ([RISK-4](Risks-(Top-5)---Mitigation---Links)).

Enhancement (Nice-to-Have): Precise mapping from parsed entities back to original page number(s) for cheap dossier-level queries vs legacy AI semantic search.

### 5.4 Dead Letter & Retry Metadata (Cross-Cutting)
DLQ entries MUST store original error class, standardized error code, timestamp, work-unit ID, and parser version. No replacement with opaque custom statuses.
Granular per-work-unit retry strategy ensures minimal reprocessing scope.

## 6. Operational Reliability – Retry & DLQ Policy (Resolved)
Mechanism: Cloud Tasks orchestrates granular retries of failed work-units; Pub/Sub enables parallel fan-out for initial processing. Tenacity (Python) permissible for localized transient retries inside idempotent operations.
Scope: Retries occur at the smallest unit (`WorkUnit`) rather than whole document replays.
Backoff: Exponential with jitter; max attempts tuned per workload type (initial defaults: 5 transient retries before DLQ). Configurable via infrastructure as code.
DLQ: Dedicated queue/topic captures terminal failures after max attempts; entries surfaced in internal Admin View for selective manual requeue.
Audit: Real error codes (e.g., parser exceptions, network timeouts) preserved; retry count increments stored in BigQuery metadata table `work_unit_execution`.
Success Criterion: Eliminates manual batch reruns; ensures isolated recovery; supports SLA adherence.

## 7. Appendix – Decision Register

| ID | Decision Area | Status | Final Decision / Notes | Primary Risk(s) Mitigated |
| :--- | :--- | :--- | :--- | :--- |
| DMP-01 | Raw Storage Segregation | Resolved | Separate buckets per municipality | [RISK-4](Risks-(Top-5)---Mitigation---Links), [RISK-4](Risks-(Top-5)---Mitigation---Links) |
| DMP-02 | Multi-Tenancy Model | Resolved | No global tenant table; duplicate per municipality | [RISK-4](Risks-(Top-5)---Mitigation---Links) |
| DMP-03 | Raw Data Retention | Resolved | Infinite retention; discard irrelevant at ingestion | [RISK-3](Risks-(Top-5)---Mitigation---Links), [RISK-5](Risks-(Top-5)---Mitigation---Links) |
| DMP-04 | Processed Data Retention | Resolved | Infinite retention (partition + cluster for cost) | [RISK-3](Risks-(Top-5)---Mitigation---Links), [RISK-5](Risks-(Top-5)---Mitigation---Links) |
| DMP-05 | Data Quality Rules | Open (Partial) | Validation + confidence scoring spec TBD | [RISK-5](Risks-(Top-5)---Mitigation---Links), [RISK-5](Risks-(Top-5)---Mitigation---Links) |
| DMP-06 | Data Lineage Requirement | Resolved | Mandatory full lineage + page index (nice-to-have) | [RISK-5](Risks-(Top-5)---Mitigation---Links), [RISK-5](Risks-(Top-5)---Mitigation---Links), [RISK-4](Risks-(Top-5)---Mitigation---Links) |
| DMP-07 | Unified Presentation Schema | Open | Await stakeholder schema (Clement) | [RISK-4](Risks-(Top-5)---Mitigation---Links), [RISK-5](Risks-(Top-5)---Mitigation---Links) |
| DMP-08 | Retry / DLQ Strategy | Resolved | Granular work-unit retries + DLQ real error codes | [RISK-5](Risks-(Top-5)---Mitigation---Links), [RISK-5](Risks-(Top-5)---Mitigation---Links) |

## 8. Outstanding Follow-Ups
1. Formal validation rule catalog (DMP-05).
2. Confidence scoring model definition (DMP-05).
3. Unified presentation schema from stakeholder (DMP-07).

## 9. Change Control
All future modifications require stakeholder acknowledgment and versioning in the wiki. Each change references decision IDs updated.

---

## Authors (Team PlayLocal)

Minh Huynh (@vibqetowi)
Omar Elmasaoudi (@Omare04)
Asif Ali Khan (@AsifAliKhan2001)
Melissa Rahman (@mE3lissa)
Younes Bouhaba (@Younesbhb)
Alexander El Ghaoui (@Ghawi25)
David Onwionoko (@d-realblank)
Steven Zrihen (@elshito)
Youssef Yacoub (@Pharo-14)
Hudson Lu (@HudsonLu)
Allaye Dicko (@allaye4)
Adib Akkari (@adssib)