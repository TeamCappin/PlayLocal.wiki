### **Performance Plan**

This document defines the performance goals, strategies, and metrics required to satisfy the system's non-functional requirements.

## **1. Performance Requirements**

Derived from [Project Requirements](./Project-Requirements).

| Requirement ID | Description | Performance Target |
| :--- | :--- | :--- |
| [**REQ-N-001**](Project-Requirements#req-n-001-integrity-isolation) | **Integrity & Isolation** | Aggregation must strictly enforce serial writes to prevent race conditions (0% corruption rate). |
| [**REQ-N-002**](Project-Requirements#req-n-002-observability) | **Observability** | System must provide real-time visibility into processing status (e.g., "Processing 50 of 100 chunks"). |
| [**REQ-N-003**](Project-Requirements#req-n-003-resilience) | **Resilience** | System must support granular retries for individual failed chunks without re-processing the entire document. |
| [**REQ-N-004**](Project-Requirements#req-n-004-error-handling) | **Error Handling** | Failed units must be routed to a Dead Letter Queue (DLQ) with the original error code preserved. |

## **2. Architectural Strategy**

To satisfy the requirements of **Resilience** ([`REQ-N-003`](Project-Requirements#req-n-003-resilience)) and **Integrity & Isolation** ([`REQ-N-001`](Project-Requirements#req-n-001-integrity-isolation)), the system implements a **Hybrid Orchestration-Choreography** model.

### **2.1. Concurrency Model: Fan-Out/Fan-In**
*   **Strategy:** The pipeline decouples the resource-intensive parsing from the transaction-sensitive aggregation.
*   **Fan-Out (Parallelism):** The `DecompositionService` splits a document into $N$ independent `WorkUnits`. These are published to Pub/Sub, allowing $N$ `ParserService` instances to process them in parallel.
    *   *Target Concurrency:* TBD (Based on load testing).
*   **Fan-In (Serialization):** The `CompletionTrackerService` utilizes a Cloud Tasks queue with `max_concurrent_dispatches: 1`. This ensures that status updates and final aggregation are strictly sequential, eliminating race conditions ([`REQ-N-001`](Project-Requirements#req-n-001-integrity-isolation)).

### **2.2. Bottleneck Management**

| Bottleneck | Component | Mitigation Strategy |
| :--- | :--- | :--- |
| **LLM Latency** | `LangchainParser` | **Horizontal Scaling:** Cloud Run scales instances to match Pub/Sub queue depth. Latency is absorbed by parallelism. |
| **Write Contention** | `BigQuery` | **Micro-Batching:** Metadata updates are handled per-unit, but final commits use atomic increments on the `StructureRoot` entity. |
| **Cold Starts** | `Cloud Run` | **Min Instances:** TBD (Configured based on weekly schedule). |

## **3. Resource Sizing & Limits**

### **3.1. Compute Allocation (Cloud Run)**
*   **ParserService:**
    *   **CPU:** TBD.
    *   **Memory:** TBD.
    *   **Concurrency:** TBD.
*   **DecompositionService:**
    *   **CPU:** TBD.
    *   **Memory:** TBD.
    *   **Concurrency:** TBD.

### **3.2. Queue Configuration (Cloud Tasks)**
*   **Queue Name:** `completion-tracker-queue`
*   **Rate Limits:**
    *   `max_dispatches_per_second`: TBD.
    *   `max_concurrent_dispatches`: 1 (**CRITICAL:** Enforces serial aggregation).

## **4. Metrics & Monitoring**

### **4.1. Key Performance Indicators (KPIs)**

| Metric | Target | Query Source |
| :--- | :--- | :--- |
| **Throughput (Historical)** | TBD | `count(WorkUnit) where status='PARSED' per hour` |
| **Throughput (Weekly)** | TBD | `max(timestamp) - min(timestamp)` per run |
| **Error Rate** | TBD | `count(dlq_messages) / count(total_messages)` |
| **Cost Efficiency** | TBD | Billing export (Cloud Run + LLM API costs) |

### **4.2. Scaling Triggers**
*   **Scale Out:** Not required for weekly incremental runs due to low volume. 
*   **Scale In:** Pub/Sub `num_undelivered_messages` == 0 $\rightarrow$ Scale to 0.

## **5. Future Optimization**
*   **Caching:** Implement content hashing on `WorkUnits`. If a document is re-uploaded with identical chunks, bypass parsing ([`REQ-N-003`](Project-Requirements#req-n-003-resilience)).
*   **OCR Offloading:** Move OCR from `LangchainParser` to Google Cloud Document AI if CPU costs on Cloud Run exceed projections.