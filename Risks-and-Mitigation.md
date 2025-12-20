# Risk Register and Mitigation Strategies

This document identifies, analyzes, and outlines mitigation strategies for key risks associated with the PermitParser project. Each risk is classified by its potential Impact on project objectives and its Likelihood of occurrence.

## **Evidence of Risk Mitigation**

[Project Requirements](Project-Requirements)

**Technical**
-   [Infrastructure and Tools](Infrastructure-and-Tools)—Software Bill Of Materials (SBOM) and infrastructure details
-   [QA Testing Plan](QA-Testing-Plan)—Comprehensive testing approach
-   [Deployment Plan](Deployment-Plan)—Phased delivery strategy
-   [Security Plan](Security-Plan)—Security considerations and implementation
-   [Performance Plan](Performance-Plan)—Performance optimization strategy
-   [Data Management Plan](Data-Management-Plan)—Data governance and lifecycle policies

**Non Technical**
-   [Legal & Ethical Compliance Framework](Compliance-Framework)—Legal and ethical compliance measures
-   [Diversity Statement](Diversity-Statement)—Technical neutrality commitments
-   [Economic Impact](Economic-Impact)—Business model transparency
-   Process Evidence: [Project Board](https://github.com/munera-intelligence/PermitParser/projects/1)



## **Technical Risks**

### R-01: Scraper Failure due to Source Changes
*   **Description**: Scrapers are custom-built for specific municipal website structures (HTML DOM). Modification to these sources by the municipality will break the corresponding scraper, halting data collection.
*   **Impact**: High
*   **Likelihood**: High
*   **Mitigation Strategies**:
    *   Automated monitoring and alerting for zero-yield runs or schema mismatches. ([REQ-N-002](Project-Requirements#req-n-002-observability))
    *   Modular parser architecture for rapid component replacement. ([REQ-N-003](Project-Requirements#req-n-003-resilience))
    *   Regression testing suite against known static source snapshots. ([REQ-N-003](Project-Requirements#req-n-003-resilience))

### R-02: Unparsable or Inaccessible Data Sources
*   **Description**: Data sources may be technically infeasible due to obfuscation, poor OCR quality, or anti-scraping measures (CAPTCHAs, fingerprinting).
*   **Impact**: High (Source specific)
*   **Likelihood**: Medium
*   **Mitigation Strategies**:
    *   Mandatory feasibility spikes/PoC before commitment to development. ([REQ-F-002](Project-Requirements#req-f-002-schema-enforcement-extraction))
    *   Budget allocation for third-party CAPTCHA/OCR services. ([REQ-N-006](Project-Requirements#req-n-006-privacy-isolation))
    *   Fallback procedures for manual extraction of high-value targets.

### R-03: Data Integrity and Decisioning Failure
*   **Description**: Data extraction errors, normalization faults, or lineage breaks result in corrupted datasets. This directly causes flawed downstream decision-making, misallocated capital, or failed developments by stakeholders relying on this intelligence.
*   **Impact**: High
*   **Likelihood**: High
*   **Mitigation Strategies**:
    *   Composite key de-duplication (Municipality + Permit ID) to prevent record collision. ([REQ-F-003](Project-Requirements#req-f-003-data-integrity))
    *   Multi-stage validation enforcing schema compliance post-extraction. ([REQ-F-002](Project-Requirements#req-f-002-schema-enforcement))
    *   Append confidence scores to all records; flag low-confidence entries for manual review. ([REQ-F-003](Project-Requirements#req-f-003-data-integrity))
    *   Clear metadata/lineage documentation to warn end-users of potential error margins. ([REQ-F-005](Project-Requirements#req-f-005-lineage))

### R-04: Platform and Dependency Risk
*   **Description**: Reliance on external proprietary platforms (GCP, OpenAI) introduces risks regarding sudden pricing changes, API deprecation, or service outages that are outside project control.
*   **Impact**: High
*   **Likelihood**: Medium
*   **Mitigation Strategies**:
    *   Implement abstraction layers for LLM calls to facilitate switching providers (e.g., OpenAI to Anthropic/Llama). ([REQ-N-003](Project-Requirements#req-n-003-resilience))
    *   Strict Terraform/IaC definitions to allow rapid migration of infrastructure. ([REQ-N-003](Project-Requirements#req-n-003-resilience))



## **Legal and Compliance Risks**

### R-05: Violation of Municipal Terms of Service
*   **Description**: Automated collection may violate municipal website Terms of Service (ToS), risking IP bans or civil litigation.
*   **Impact**: High
*   **Likelihood**: Medium
*   **Mitigation Strategies**:
    *   Legal review of target ToS prior to scraper deployment. ([REQ-N-006](Project-Requirements#req-n-006-privacy-isolation))
    *   Strict adherence to `robots.txt` and rate-limiting protocols. ([REQ-C-003](Project-Requirements#req-c-003-cost-control))
    *   Identification via User-Agent strings to demonstrate transparency.

### R-06: Non-Compliance with Data Privacy (PII)
*   **Description**: Inadvertent collection of Personally Identifiable Information (PII) from public permits violates privacy statutes (PIPEDA).
*   **Impact**: High
*   **Likelihood**: Low
*   **Mitigation Strategies**:
    *   Parsing logic explicitly excludes/hashes fields identified as PII. ([REQ-N-006](Project-Requirements#req-n-006-privacy-isolation))
    *   Physical segregation of production data from development environments. ([REQ-N-006](Project-Requirements#req-n-006-privacy-isolation))

### R-07: Copyright Infringement (Architectural Works)
*   **Description**: Reproduction or storage of architectural plans, blueprints, or artistic renderings attached to permits may violate federal Copyright laws, distinct from site ToS.
*   **Impact**: High
*   **Likelihood**: Medium
*   **Mitigation Strategies**:
    *   Restrict extraction to text metadata only; do not download or store binary PDF assets (blueprints). ([REQ-C-006](Project-Requirements#req-c-006-licensing))
    *   If binary storage is required, obtain explicit legal counsel regarding Fair Dealing exemptions.

### R-08: Open Source License Contamination
*   **Description**: Utilization of libraries with restrictive licenses (GPL/AGPL) may mandate source code disclosure, compromising proprietary value.
*   **Impact**: Medium
*   **Likelihood**: Medium
*   **Mitigation Strategies**:
    *   Automated SBOM generation and license auditing during CI/CD. ([REQ-C-006](Project-Requirements#req-c-006-licensing))
    *   Policy restricting dependencies to Permissive licenses (MIT, Apache 2.0).



## **Financial Risks**

### R-09: Operational Cost Overrun
*   **Description**: Uncapped retention policies combined with high-volume scraping and AI token consumption can lead to exponential cost growth, exceeding the project budget.
*   **Impact**: High
*   **Likelihood**: High
*   **Mitigation Strategies**:
    *   System halt mechanisms if daily spend exceeds defined thresholds ($TBD). ([REQ-C-003](Project-Requirements#req-c-003-cost-control))
    *   Strict throttling of API request rates. ([REQ-C-003](Project-Requirements#req-c-003-cost-control))
    *   Implementation of lifecycle retention policies (e.g., cold storage archival). ([REQ-N-005](Project-Requirements#req-n-005-retention))



## **Societal and Project Risks**

### R-10: Uncontrolled Scope Creep
*   **Description**: Requests for additional municipalities or fields without resource adjustment threaten delivery timelines.
*   **Impact**: High
*   **Likelihood**: Medium
*   **Mitigation Strategies**:
    *   Formal Change Control processes linked to SOW updates.
    *   Strict adherence to Incremental/Backfill lifecycle definitions. ([REQ-F-004](Project-Requirements#req-f-004-scraping-lifecycle))

### R-11: Market Distortion
*   **Description**: Aggregating obscure data creates information asymmetry, potentially disadvantaging smaller entities unable to afford such intelligence.
*   **Impact**: Medium
*   **Likelihood**: High
*   **Mitigation Strategies**:
    *   Ensure transparent data lineage for auditability. ([REQ-F-005](Project-Requirements#req-f-005-lineage))
    *   Document risk for stakeholder Legal/Ethical review.

### R-12: Facilitation of Speculation
*   **Description**: Data may be weaponized for predatory real estate speculation or displacement of communities.
*   **Impact**: High
*   **Likelihood**: Medium
*   **Mitigation Strategies**:
    *   Anonymize outputs to neighborhood/FSA levels where feasible. ([REQ-N-006](Project-Requirements#req-n-006-privacy-isolation))
    *   Establish Acceptable Use Policies prohibiting predatory targeting.