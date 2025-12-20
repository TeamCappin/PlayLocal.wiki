### **Security Plan**

This document outlines the technical controls and security measures implemented to mitigate the risks identified in the [Risk Register](Risks-and-Mitigation).


### **1. Infrastructure and Cloud Security (GCP)**

*   **Identity and Access Management (IAM)**: All access to GCP resources is governed by IAM roles. The principle of least privilege is enforced. Service accounts are used for inter-service communication, each with a minimal, specific role (e.g., "Storage Object Viewer," "Datastore User").
*   **Secret Management**: All secrets, API keys, and credentials are stored in GCP Secret Manager. Application code retrieves secrets at runtime via IAM-authorized service accounts. No secrets are stored in source code or container images.
*   **Network Security**: Services are deployed within a Virtual Private Cloud (VPC). Firewall rules are configured to deny all ingress traffic by default, with explicit rules to allow necessary communication between services on specific ports. Cloud Run services are configured for "internal" ingress only, accessible solely through the VPC.
*   **Encryption**: All data is encrypted at rest in Google Cloud Storage and Datastore by default. All data is encrypted in transit via TLS.
*   **Vulnerability Scanning**: Google Artifact Registry is configured to automatically scan all container images for known vulnerabilities upon upload. The CI/CD pipeline will fail if high-severity vulnerabilities are detected.


### **2. Application and Data Security**

*   **R-06 (Non-Compliance with Data Privacy (PII))**: All extracted data, regardless of source, is passed through a PII Redaction Module before storage. This module uses regular expressions and pattern matching to identify and scrub common PII formats (e.g., phone numbers, email addresses, specific personal names). This process is logged for auditing.
*   **R-03 (Data Integrity and Decisioning Failure)**: The data processing pipeline includes a mandatory validation stage using a Pydantic schema for type and format enforcement. Each stored record (modeled in BigQuery via `WorkUnit` and historical `WorkUnitExecution` entries) includes a `confidence_score` (float) derived from extraction method (e.g., API=1.0, OCR=0.6), and lineage fields: `source_url` (from `SourceDocument`), `extraction_timestamp`, `parser_version`, `work_unit_id`, `retry_attempt_count`, `last_error_code` (if DLQ), and `page_start`/`page_end` (for dossier-level traceability) (DMP-06, DMP-08). Historical attempts retain granular error codes per execution in `WorkUnitExecution`.
*   **R-12 (Facilitation of Speculation)**: Access to the final dataset is logged and audited. An aggregation layer is available to roll up data to less granular geographic levels (e.g., postal code) for analysis, preventing direct property targeting. The internal Admin View (Firestore, segregated backend – never public) provides controlled review of raw vs parsed records (DMP-05.2, DMP-3.3) without exposing competitive insights externally.
*   **Input Sanitization**: All data received from scraped sources is treated as untrusted. Standard libraries are used to sanitize inputs and prevent injection attacks, even though the data is not directly rendered in a user-facing web context.


### **3. Scraping and Pipeline Integrity**

*   **R-01 (Scraper Failure)**: The system uses Google Cloud Monitoring and alerting. Each parser's output stream is monitored for volume anomalies (e.g., zero records for 24 hours). Failed parsing jobs are automatically sent to a Pub/Sub dead-letter queue, triggering an alert for manual review. A comprehensive regression testing suite runs in the CI/CD pipeline to validate parsers against cached versions of source pages before deployment.
*   **R-05 (Violation of Municipal Terms of Service)**: Each scraper module includes a rate-limiter and respects `robots.txt` directives parsed via a standard library. The HTTP client uses a descriptive `User-Agent` string identifying the project. IP rotation is implemented via a managed proxy service for sources that employ aggressive IP-based blocking.
*   **R-02 (Unparsable Data)**: For sources requiring OCR, Google Cloud Vision API is used. For sources with advanced anti-scraping, third-party CAPTCHA-solving APIs are integrated on a case-by-case basis, with their use and cost explicitly tracked.


### **4. Development and Deployment (CI/CD)**

*   **R-08 (Open Source License Contamination)**: The CI/CD pipeline includes an automated license compliance check using `pip-audit`. The build will fail if a dependency with a non-compliant or restrictive license (e.g., GPL, AGPL) is detected in the project's Software Bill of Materials (SBOM).
*   **R-10 (Uncontrolled Scope Creep)**: The parser architecture is modular. Each municipality is a self-contained code module with its own configuration and tests. Adding a new municipality follows a formal change control process, resulting in a distinct feature branch and deployment artifact, technically isolating new scope from existing production code.
*   **Static Analysis**: The CI/CD pipeline integrates SAST (Static Application Security Testing) to automatically scan code for security anti-patterns and vulnerabilities before a merge to the main branch is permitted.