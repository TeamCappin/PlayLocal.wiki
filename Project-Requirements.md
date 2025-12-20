# Project Requirements

Quick Links:
- [System Architecture](System-Architecture)
- [Infrastructure and Tools](Infrastructure-and-Tools)
- [Risk Register](Risks-and-Mitigation)
- [Work Procedures](Work-Procedures)

## 1. Executive Summary

### Problem Statement
**As a stakeholder, I want to discover early-stage construction projects in the Greater Montreal area so I can get involved.**

PermitParser is a series of custom ETL pipelines designed to scrape and parse real estate OSINT from various municipalities. Currently, each municipality uses a different system and document format, requiring city-specific parsers to extract key information from unstructured sources (HTML, PDFs, etc.) and load it into a structured database.

This structured database is provided to **Munera Intelligence** for use in their downstream data analysis and construction prospecting systems.

### Current System Health & Pain Points
The current system is fragile, requiring frequent manual intervention.
*   **Manual Execution:** Processes are triggered manually, leading to delays and human error.
*   **Data Corruption Risk:** Lack of concurrency controls creates race conditions where data is overwritten or lost.
*   **Blind Spots:** No progress tracking or error lineage makes debugging impossible.
*   **Fragility:** Failure in a single document chunk crashes the entire process with no ability to retry specific parts.

**Project Goal:** Refactor the system into an automated, event-driven architecture that eliminates manual intervention and ensures 100% data consistency.

## 2. Stakeholder Context: Greater Montreal
The target scope is the **Greater Montreal Area**, encompassing multiple municipalities.
*   **Volume:** ~2,500 construction projects over a 10-year historical backfill (scale estimation for the city of Montreal).
*   **Velocity:** Weekly ingestion of new permits (Mondays). ~250 new/updated cases per year per municipality.
*   **Data Complexity:**
    *   Documents contain **mixed content** (zoning, dog tags, renovations, new builds).
    *   **Critical Requirement:** System must effectively filter *only* construction-related content.
    *   Relationships are complex: One document $\leftrightarrow$ Many Projects $\leftrightarrow$ Many Files.
*   **Target Entities:**
    *   **Core:** MunicipalCase (The central business entity).
    *   **Supporting:** Blueprints, Owner/Stakeholder info, Locations, Urban Committee decisions.
*   **Constraints:** Retain GCP, Scrapy, Next.js, BigQuery.



## 3. System Requirements

### 3.1. Functional Requirements (REQ-F)

### REQ-F-001 (Filtration)
System must filter and discard non-construction content (e.g., pet licenses, minor zoning) prior to expensive parsing. (Mitigates [R-06](Risks-and-Mitigation#r-06-non-compliance-with-data-privacy-pii) Privacy via data minimization).

### REQ-F-002 (Schema Enforcement & Extraction)
System must transform unstructured documents (PDF, HTML) into a unified, queryable schema. This includes:
*   Extracting core entities: `MunicipalCase`, `Address`, `Permit`, `Stakeholder`.
*   Preserving hierarchical relationships (e.g., Project $\to$ Dossier $\to$ File).
*   Enriching metadata (Blueprints, Urban Committee decisions).
(Mitigates [R-02](Risks-and-Mitigation#r-02-unparsable-or-inaccessible-data-sources) Unparsable Data).

### REQ-F-003 (Data Integrity)
System must guarantee unique records and handle quality variances:
*   **De-duplication:** Enforce uniqueness using composite keys (Municipality + Permit ID).
*   **Null Handling:** Assign specific `NULL` types for missing data vs. not-applicable data.
*   **Confidence:** Append confidence scores to extracted fields to flag low-quality OCR.
(Mitigates [R-03](Risks-and-Mitigation#r-03-data-integrity-and-decisioning-failure) Data Integrity).

### REQ-F-004 (Scraping Lifecycle)
System must support two distinct execution modes:
1.  **Backfill:** Historical ingestion of 10-year archives.
2.  **Incremental:** Weekly updates for new or modified records.
(Mitigates [R-10](Risks-and-Mitigation#r-10-uncontrolled-scope-creep) Scope Creep).

### REQ-F-005 (Lineage)
System must maintain strictly traceable data lineage from Source $\to$ Transformation (dbt) $\to$ Final Record to ensure auditability. (Mitigates [R-11](Risks-and-Mitigation#r-11-market-distortion) Market Distortion, [R-03](Risks-and-Mitigation#r-03-data-integrity-and-decisioning-failure) Data Integrity).

### 3.2. Non-Functional Requirements (REQ-N)

### REQ-N-001 (Integrity & Isolation)
System must guarantee transactional integrity during aggregation. Additionally, the system must enforce strict separation between **Development** (test data) and **Production** (live data) environments to prevent data corruption. (Mitigates [R-03](Risks-and-Mitigation#r-03-data-integrity-and-decisioning-failure) Data Integrity).

### REQ-N-002 (Observability)
System must provide real-time visibility into processing status and alert on failures. (Mitigates [R-01](Risks-and-Mitigation#r-01-scraper-failure-due-to-source-changes) Scraper Failure).

### REQ-N-003 (Resilience)
System must support granular retries and modular parsing architecture. A failure in one work unit must not fail the entire document. (Mitigates [R-01](Risks-and-Mitigation#r-01-scraper-failure-due-to-source-changes) Scraper Failure, [R-04](Risks-and-Mitigation#r-04-platform-and-dependency-risk) Platform Risk).

### REQ-N-004 (Error Handling)
Failed units must be routed to a Dead Letter Queue (DLQ) with the original error code preserved for triage. (Mitigates [R-01](Risks-and-Mitigation#r-01-scraper-failure-due-to-source-changes) Scraper Failure).

### REQ-N-005 (Data Retention)
Raw and processed data must be retained according to lifecycle policies (Cold Storage for artifacts > 1 year). (Mitigates [R-09](Risks-and-Mitigation#r-09-operational-cost-overrun) Cost Overrun).

### REQ-N-006 (Privacy Isolation)
Raw documents must be physically segregated per municipality. Analysis aggregation must support privacy-preserving levels (e.g., neighborhood level) to prevent targeting. (Mitigates [R-12](Risks-and-Mitigation#r-12-facilitation-of-speculation) Speculation, [R-06](Risks-and-Mitigation#r-06-non-compliance-with-data-privacy-pii) Privacy).

### 3.3. Technical Constraints (REQ-C)

### REQ-C-001 (Cloud Provider)
System must be deployed on **Google Cloud Platform (GCP)**. (Stakeholder mandated).

### REQ-C-002 (Legacy Scraping)
System must retain and integrate with the existing **Scrapy** framework. (Legacy constraint).

### REQ-C-003 (Cost Control)
System must enforce strict financial guardrails:
*   **Budget Cap:** System must halt processing if daily spend exceeds **$TBD**.
*   **Throttling:** System must throttle API request rates to **$TBD/sec** to prevent runaway billing.
(Mitigates [R-09](Risks-and-Mitigation#r-09-operational-cost-overrun) Cost Overrun).

### REQ-C-004 (Database)
System must integrate with existing BigQuery datasets (`BQ_Meta`, `BQ_Struct`, `BQ_Mart`). (Legacy constraint).

### REQ-C-005 (Legacy Frontend)
System must remain compatible with the existing **Next.js** frontend. (Legacy constraint).

### REQ-C-006 (Licensing & Copyright)
System must audit dependencies and data artifacts to ensure:
*   Compliance with **Copyright Law** regarding architectural plans (No binary storage of blueprints without exemption).
*   Compliance with Open Source licenses (e.g., PyMuPDF AGPL isolation).
(Mitigates [R-07](Risks-and-Mitigation#r-07-copyright-infringement-architectural-works) Copyright, [R-08](Risks-and-Mitigation#r-08-open-source-license-contamination) Licenses).