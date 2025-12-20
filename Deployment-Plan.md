# Deployment Plan

## 1. Deployment Strategy Overview

*   **System Type**: The system is an asynchronous ETL (Extract, Transform, Load) pipeline composed of containerized batch-processing jobs. The deployment strategy is optimized for the lifecycle of data processing jobs, not for real-time services.
*   **Environment**: Stakeholder-managed Google Cloud Platform.
*   **Method**: Docker containers deployed via a CI/CD pipeline, managed through Infrastructure as Code (IaC).

## 2. Release Strategy

The project utilizes a two-track release strategy to differentiate between major functional deliveries and urgent operational fixes.

### 2.1. Milestone Releases

*   **Purpose**: To deliver major, pre-defined project milestones for stakeholder review and sign-off.
*   **Frequency**: Aligned with the project plan's major checkpoints.
*   **Scope**: Delivery of core system components or parsers for new municipalities.
*   **Process**:
    1.  Deployment to a dedicated staging environment.
    2.  Formal stakeholder acceptance testing.
    3.  Deployment to the production environment upon documented sign-off.

### 2.2. Maintenance Releases (Hotfixes)

*   **Purpose**: To rapidly deploy urgent, targeted fixes for operational failures. This is the primary mitigation strategy for [R-01 (Scraper Failure)](Risks-and-Mitigation#r-01-scraper-failure-due-to-source-changes).
*   **Frequency**: As needed, in response to production monitoring alerts.
*   **Scope**: Typically a single container fix (e.g., updating a broken parser).
*   **Process**:
    1.  Utilizes an accelerated CI/CD pipeline.
    2.  Verification is limited to automated testing and developer review.
    3.  Deploys directly to production, bypassing formal staging and stakeholder UAT to minimize data pipeline downtime.

## 3. Deployment Infrastructure

### 3.1. Containerization & Orchestration

*   **Docker Configuration**: Language-specific slim base images; versioned in Google Artifact Registry.
*   **Container Orchestration**: Google Cloud Run for serverless, scalable execution of individual pipeline jobs.
*   **Security**: Automated vulnerability and license compliance scanning on all images in the CI/CD pipeline. This serves as the technical control for [R-08 (Open Source License Contamination)](Risks-and-Mitigation#r-08-open-source-license-contamination).

### 3.2. GCP IAM Roles and Permissions

The principle of least privilege is enforced by separating deployment-time and run-time permissions.

*   **Deployment (CI/CD Pipeline)**: Requires `roles/artifactregistry.writer` to push images and `roles/run.developer` to deploy new Cloud Run revisions.
*   **Runtime (Service Accounts)**: Each service has a dedicated service account with the minimal permissions required for its task (e.g., `roles/storage.objectViewer` for reading, `roles/pubsub.publisher` for publishing events).

### 3.3. Infrastructure as Code (IaC)

*   **Provisioning**: Terraform is used to define and manage all GCP resources.
*   **CI/CD**: Cloud Build automates testing, building, and deploying container images.
*   **Configuration**: Environment-specific configurations and secrets are managed via GCP Secret Manager.
*   The use of IaC ensures that adding new municipalities ([R-10 Uncontrolled Scope Creep](Risks-and-Mitigation#r-10-uncontrolled-scope-creep)) is a manageable configuration update, not a manual re-engineering effort.

## 4. Rollback and Data Integrity Strategy

This strategy separates the immediate action of code rollback from the more complex process of data correction.

### 4.1. Code Rollback

*   **Immediate Action**: The primary response to a faulty deployment is to instantly revert to the previous stable container revision in Google Cloud Run. This is a near-zero downtime action that restores the prior working version of the code.

### 4.2. Data Integrity on Faulty Deployments

Code rollback does not retroactively correct data produced by a faulty revision. Integrity controls are now partially resolved using lineage and granular retry architecture (DMP-06, DMP-08):

*   **Resolved – Data Quarantine (DMP-06):** Full lineage (document ID, parser version, timestamp, work-unit IDs) enables deterministic identification of affected records for isolation queries in BigQuery.
*   **Resolved – Data Reprocessing (DMP-08):** Granular per-`WorkUnit` retry and DLQ allow selective re-execution without wholesale document replay; reprocessing scope can be constrained to faulty parser version + time window.
*   **Resolved – Data Patching:** Chunks can be retried manually via GCP. 

Future Action: Define patch approval matrix (roles), implement signed change log, and extend Admin View to surface DLQ + lineage filters for targeted patch proposals.