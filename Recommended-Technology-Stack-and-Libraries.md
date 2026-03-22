## PlayLocal — Recommended Technology Stack and Libraries

**Last updated:** 2026-03-22

## 1. Backend (Spring Boot)

The backend requires support for multiple database types, transaction management, asynchronous messaging, and media storage for album photos.

### A. Data Access Layers (Polyglot Persistence)

| Category | Requirement | Recommended Library | Related REQ | Related RISK | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Relational** | ACID compliance, User/Game data | **Spring Data JPA (Hibernate)** | `REQ-F-6`, `REQ-N-5` | `RISK-5` | Standard for Spring Boot. Provides repository abstraction and transaction management (`@Transactional`) required for the reliability workflow. |
| **Graph** | Social Graph (Friends, Mutuals) | **Spring Data Neo4j** | `REQ-F-14` | `RISK-4` | Support for Neo4j. Allows mapping nodes/relationships to Java objects for future social graph features. |
| **Document** | Chat Messages (High volume) | **Spring Data MongoDB** | `REQ-F-15` | `RISK-3`, `RISK-4` | Efficient for storing chat logs with flexible schema for future chat features. |
| **Object Storage** | Album photos / media assets (binary files) | **AWS SDK v2 (S3 Client)** *(S3-compatible)* | `REQ-F-10`, `REQ-N-2` | `RISK-3` | **Do not store images in the DB.** Store photos in object storage and only persist metadata (URL/key, owner, gameId, timestamps) in PostgreSQL. Supports **presigned PUT/GET URLs** for secure direct uploads, scales well, and works with **MinIO locally** + **Cloudflare R2 in deployment**. |
| **Migrations** | Schema Versioning | **Flyway** | `REQ-N-4`, `REQ-N-5` | `RISK-4`, `RISK-5` | Allows the relational DB to manage schema changes reliably across environments. |

### B. Service Communication & Architecture

| Category | Requirement | Recommended Library | Related REQ | Related RISK | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **API Gateway** | Routing, Single Entry Point | **Spring Cloud Gateway** | `REQ-N-6` | `RISK-4` | Built on Spring WebFlux with native Spring routing for modular service boundaries. |
| **Messaging** | Async Notifications | **Spring AMQP (RabbitMQ)** | `REQ-F-7`, `REQ-N-8` | `RISK-1`, `RISK-5` | Decouples notification dispatch from transactional flows. |
| **Real-time** | In-game Chat | **Spring WebSocket (STOMP)** | `REQ-F-15` | `RISK-3`, `RISK-4` | Supports pub/sub chat architecture for future/stretch chat rooms. |

### C. Testing & Quality

| Category | Recommended Library | Related REQ | Related RISK | Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Integration Testing** | **Testcontainers** | `REQ-N-4`, `REQ-N-5` | `RISK-5` | **Critical for data integrity verification.** Allows spinning up real containers during tests to ensure behavior under real DB engines. |
| **Unit Testing** | **JUnit 5 + Mockito** | `REQ-N-3` | `RISK-4`, `RISK-5` | Standard Java testing stack for fast feedback and regression protection. |

---

## 2. Frontend (Next.js / React)

The frontend needs to handle complex state (social graph data), real-time updates (chat), and a polished UI.

### A. Core Application Logic

| Category | Requirement | Recommended Library | Related REQ | Related RISK | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Data Fetching** | API Interaction | **TanStack Query (React Query)** | `REQ-F-4`, `REQ-F-5` | `RISK-1`, `RISK-5` | Manages server state (caching, loading states, re-fetching) and supports consistent UI behavior. |
| **State Management** | Client-side State | **Zustand** | `REQ-F-2`, `REQ-F-12` | `RISK-3` | Lightweight global state management for session and preference data. |
| **Forms** | User Input | **React Hook Form + Zod** | `REQ-F-1`, `REQ-F-3` | `RISK-3`, `RISK-4` | Performant form validation with schema-backed constraints. |

### B. UI & UX

| Category | Requirement | Recommended Library | Related REQ | Related RISK | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Component Library** | UI Consistency | **shadcn/ui** | `REQ-N-3` | `RISK-4` | Accessible component baseline that reduces implementation overhead and improves consistency. |
| **Icons** | Visuals | **Lucide React** | `REQ-N-3` | `RISK-4` | Clean and consistent iconography for usability with low maintenance cost. |
| **Dates** | Scheduling Games | **date-fns** | `REQ-F-3`, `REQ-F-4` | `RISK-5` | Lightweight date manipulation for game-time formatting and validation. |

### C. Real-time Client

| Category | Requirement | Recommended Library | Related REQ | Related RISK | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WebSocket Client** | Chat Connection | **@stomp/stompjs** | `REQ-F-15` | `RISK-3`, `RISK-4` | Standard JavaScript client for STOMP-over-WebSocket endpoints in future/stretch chat delivery. |

---

## 3. Infrastructure & Dev Environment

To support the "Polyglot Persistence" locally without installing 3 different databases on every developer's machine:

- **Docker Compose:** Create a `docker-compose.yml` at the root to spin up:
  - PostgreSQL (Port 5432)
  - Neo4j (Port 7474/7687)
  - MongoDB (Port 27017)
  - RabbitMQ (Port 5672/15672)
  - **MinIO (S3-compatible object storage) (Port 9000/9001)** — **for local album photo storage**

This ensures everyone (`mvn spring-boot:run`) connects to the same infrastructure configuration.

### Deployment Note (Album Photos)

- **Cloudflare R2** is used in deployment as the production object storage backend for album photos (S3-compatible).
- The backend uses the **same S3 client interface** across environments:
  - **Local:** MinIO
  - **Prod:** Cloudflare R2
- This minimizes environment-specific code and keeps the upload flow consistent (backend issues presigned URLs → frontend uploads directly → backend stores metadata).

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

