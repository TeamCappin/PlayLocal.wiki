# **Infrastructure and Tools**

This document outlines the technology stack, infrastructure, and development tools used for the PermitParser project, including the technical rationale for each selection.

## **1. Stakeholder Infrastructure**

![Stakeholder Infrastructure](./plantuml/img/stakeholder-architecture.png)

**Key Characteristics:**
- **Existing (Green):** Infrastructure retained (Cloud Scheduler, Scrapy, GCS, BQ_Mart, Frontend).
- **Refactoring (Blue):** Components open to modification (BQ_Meta, BQ_Struct, Backend/Django).
- **Refactoring (Yellow):** Components replaced by this architecture (Manual triggers, chunking, and parsing).

## **2. Core Platform & Technologies**

*   **Cloud Provider: Google Cloud Platform (GCP)**
    *   **Rationale:** Mandated by the stakeholder. GCP provides the required managed services (Cloud Run, Cloud Tasks, Pub/Sub) to support the Hybrid Orchestration-Choreography pattern while minimizing operational overhead.
    *   **Key Services:** Cloud Run (Compute), BigQuery (Data Warehouse), Pub/Sub (Messaging), Cloud Tasks (Orchestration).

*   **Containerization: Docker**
    *   **Rationale:** Required by the stakeholder. Ensures consistent environments across development and production and integrates natively with the Google Cloud Run deployment model.

*   **Programming Language: Python 3.11+**
    *   **Rationale:** Selected for its extensive ecosystem of libraries required for the pipeline: `Scrapy` (scraping), `Pandas` (data processing), and `Langchain`/`pymupdf4llm` (document analysis).

## **3. Key Frameworks & Data Processing**

*   **Web Scraping: Scrapy**
    *   **Rationale:** Stakeholder requirement. Utilized for its robust concurrency features, middleware customization, and existing integration with the stakeholder's data pipeline.

*   **Parsing Orchestration: Langchain**
    *   **Rationale:** Stakeholder requirement. Orchestrates calls to Large Language Models (LLMs) for document understanding. Wrapped in the parallel processing pipeline to optimize throughput.

*   **Data Transformation: dbt (data build tool)**
    *   **Rationale:** Integrates with the stakeholder's existing analytics engineering workflow. Performs final transformations and entity resolution to move data from `BQ_Struct` to `BQ_Mart`.

## **4. Development & Operations**

*   **Development Environment**
    *   **IDE:** Visual Studio Code (Standardized).
    *   **Local Orchestration:** Docker Compose (Service replication for local testing).

*   **Code Quality & Testing**
    *   **Static Analysis:** SonarQube (Automated security and bug detection).
    *   **Test Coverage:** CodeCov (Ensures unit test reliability and regression prevention).

*   **CI/CD & Version Control**
    *   **Source Control:** Git (GitHub) with feature-branch/PR workflow.
    *   **Automation:** GitHub Actions (Automates testing, building, and deployment to GCP).

## **Software Bill Of Materials (SBOM)**

Critical: PyMuPDF is a strong copyleft license (AGPL-3.0-only) and therefore cannot be used in PermitParser unless a commercial license is acquired from the vendor.

| Library/Tool | Purpose | Version | Licence |
|--------------|---------|---------|---------|
| annotated-types | Type annotations support | 0.7.0 | MIT |
| attachments | Document attachment handling | latest | MIT |
| beautifulsoup4 | HTML/XML parsing | 4.12.2 | MIT |
| cachetools | Caching utilities | 6.2.0 | MIT |
| certifi | SSL certificates | 2025.8.3 | MPL-2.0 |
| cffi | C Foreign Function Interface | 2.0.0 | MIT |
| charset-normalizer | Character encoding detection | 3.4.3 | MIT |
| colorlog | Colored logging output | 6.9.0 | MIT |
| cryptography | Cryptographic operations | 46.0.1 | BSD-3-Clause and Apache-2.0 |
| dspy | DSPy framework for LLM programming | latest | MIT |
| fastapi | Web framework for APIs | >=0.104.0 | MIT |
| google-api-core | Google API client core library | 2.25.1 | Apache-2.0 |
| google-auth | Google authentication library | 2.41.0 | Apache-2.0 |
| google-cloud-core | Google Cloud core library | 2.4.3 | Apache-2.0 |
| google-cloud-firestore | Google Cloud Firestore client | >=2.11.0 | Apache-2.0 |
| google-cloud-pubsub | Google Cloud Pub/Sub client | >=2.18.0 | Apache-2.0 |
| google-cloud-secret-manager | Google Cloud Secret Manager client | 2.24.0 | Apache-2.0 |
| google-cloud-storage | Google Cloud Storage client | >=2.10.0 | Apache-2.0 |
| google-cloud-tasks | Google Cloud Tasks client | >=2.14.0 | Apache-2.0 |
| google-crc32c | Google CRC32C checksum | 1.7.1 | BSD-3-Clause |
| google-resumable-media | Google resumable media uploads | 2.7.2 | Apache-2.0 |
| googleapis-common-protos | Common protobuf types for Google APIs | 1.70.0 | Apache-2.0 |
| greenlet | Lightweight concurrent programming | 3.0.3 | MIT |
| grpc-google-iam-v1 | gRPC Google IAM client | 0.14.2 | Apache-2.0 |
| grpcio | gRPC Python implementation | 1.75.1 | Apache-2.0 |
| grpcio-status | gRPC status proto mapping | 1.75.1 | Apache-2.0 |
| idna | Internationalized Domain Names | 3.10 | BSD-3-Clause |
| packaging | Core packaging utilities | 25.0 | Apache-2.0 and BSD-3-Clause |
| pdfminer.six | PDF text extraction | 20221105 | MIT |
| pdfplumber | PDF data extraction | 0.10.3 | MIT |
| pillow | Image processing library | 11.3.0 | HPND |
| playwright | Browser automation | 1.46.0 | Apache-2.0 |
| proto-plus | Protocol buffers wrapper | 1.26.1 | Apache-2.0 |
| protobuf | Protocol buffers | 6.32.1 | BSD-3-Clause |
| pyasn1 | ASN.1 types and codecs | 0.6.1 | BSD-2-Clause |
| pyasn1_modules | ASN.1 protocol modules | 0.4.2 | BSD-2-Clause |
| pycparser | C parser in Python | 2.23 | BSD-3-Clause |
| pydantic | Data validation | >=2.5.0 | MIT |
| pydantic-settings | Settings management | >=2.1.0 | MIT |
| pydantic_core | Pydantic core validation | 2.33.2 | MIT |
| pyee | Event emitter | 11.1.0 | MIT |
| PyMuPDF | PDF manipulation | 1.22.5 | AGPL-3.0-only |
| pypdfium2 | PDF rendering | 4.30.0 | Apache-2.0 |
| pytest | Testing framework | latest | MIT |
| pytest-cov | Test coverage plugin | latest | MIT |
| pytesseract | OCR tool wrapper | 0.3.10 | Apache-2.0 |
| python-dateutil | Date/time utilities | 2.9.0.post0 | Apache-2.0 and BSD-3-Clause |
| python-dotenv | Environment variable management | latest | BSD-3-Clause |
| PyYAML | YAML parser | 6.0.3 | MIT |
| requests | HTTP library | 2.31.0 | Apache-2.0 |
| rsa | RSA cryptography | 4.9.1 | Apache-2.0 |
| six | Python 2/3 compatibility | 1.17.0 | MIT |
| soupsieve | CSS selector library | 2.8 | MIT |
| tenacity | Retry library | 9.1.2 | Apache-2.0 |
| tqdm | Progress bar library | 4.67.1 | MPL-2.0 and MIT |
| typing-inspection | Runtime type inspection | 0.4.1 | MIT |
| typing_extensions | Typing extensions | 4.15.0 | Python Software Foundation License |
| urllib3 | HTTP client | 2.5.0 | MIT |
| uvicorn | ASGI server | >=0.24.0 | BSD-3-Clause |

Notes: 
* The licence information was researched with the help of AI
* Libraries from the Python standard library were not included in the SBOM
