
### **System Architecture: PlayLocal Backend Services**
**Last Updated:** 2026-03-22

Quick Links:
- [Coding Standards](https://github.com/TeamCappin/PlayLocal/wiki/Code-Standards)
- [Full ERD](PlayLocal-Database-ERD-%E2%80%94-Documentation)
- [Sequence Diagrams and State Machines](Other-Diagrams)


## 1. Architectural Patterns

The system employs a **Polyglot Persistence** model to leverage the optimal data storage technology for each distinct feature set. Core transactional features are isolated from scalable, real-time social features to ensure system integrity and performance.

Scope note:
- MVP implementation priority is the reliability loop and moderation baseline defined in [MVP-Scope-Lock](MVP-Scope-Lock).
- Social graph and direct chat components are documented for future/stretch architecture planning and are not MVP term deliverables.

*   **Relational Database (PostgreSQL):** Manages core business logic requiring strict ACID compliance, such as user identity, game state, and the reputation system.
*   **Graph Database (Neo4j/Neptune):** Manages the social graph to provide efficient, low-latency traversal of complex user relationships (friends, mutuals).
*   **Document/Key-Value Store (MongoDB/DynamoDB):** Manages high-volume, low-latency data streams like the in-game chat.

### Core Patterns Used
*   **Polyglot Persistence:** Using multiple database technologies for different services.
*   **Service-Oriented Architecture (SOA):** Decomposing the application into distinct services (e.g., User Service, Game Service, Chat Service) based on business capabilities.
*   **API Gateway:** A single entry point for all client requests, routing traffic to the appropriate backend service.
*   **Asynchronous Processing:** Using message queues (e.g., RabbitMQ, SQS) for non-critical tasks like sending notifications to improve responsiveness and resilience.

## 2. System Design

### 2.1. High Level Domain Model
![High-Level Domain Model](./plantuml/img/domain-model.png)
The backend is composed of modular services communicating via a central API Gateway. Each service is responsible for its own domain and manages its own database schema.
- **User & Game Service:** The monolithic core managing profiles, game creation/discovery, and attendance. Uses the relational DB.
- **Reputation Service:** Handles the logic for calculating and updating Reliability and Organizer Quality Scores. Uses the relational DB with strict transaction scopes.
- **Social Graph Service:** Manages friend connections and calculates mutuals. Uses the graph DB. *(Future/Stretch)*
- **Chat Service:** Manages real-time messaging for games. Uses the document DB. *(Future/Stretch)*

### 2.2. Data Architecture
The data model is split across multiple databases to align with the polyglot persistence strategy.

See the [full ERD](PlayLocal-Database-ERD-%E2%80%94-Documentation) for detailed entity relationships and schema design.


### 2.3. Domain Models (Class Diagrams)

#### 2.3.1 Domain: Auth & Identity
Covers: US 1.1, US 1.2, US 1.3, Growth A, Legal Stories.

<img width="892" height="592" alt="Auth and Identity class diagram" src="https://github.com/user-attachments/assets/68ed1639-f772-4b90-bab0-02b7ad92dba0" />

#### 2.3.2 Domain: Games & Participation (Core)
Covers: Epic 2 (all), US 4.1, US 4.2.

<img width="707" height="617" alt="Games and Participation class diagram" src="https://github.com/user-attachments/assets/1694dbdf-d14a-4153-b8c5-5eb28c0c2402" />

#### 2.3.3 Domain: Social & Safety
Covers: Epic 3, Epic 5, Epic 6.

<img width="476" height="678" alt="Social and Safety class diagram 1" src="https://github.com/user-attachments/assets/48160943-81d1-4d7d-8925-850598d721b8" />

<img width="693" height="646" alt="Social and Safety class diagram 2" src="https://github.com/user-attachments/assets/5158ffb8-ec5c-4959-8220-7c60435bc999" />

#### 2.3.4 Domain: Organizer Endorsements
Covers: US 3.3.

<img width="888" height="889" alt="Organizer Endorsements class diagram" src="https://github.com/user-attachments/assets/e319c765-7825-422c-99f9-dddc490d3aa4" />




## 3. Core Transactional Flows

This section describes the most critical transactional workflow: the post-game reliability score update.

TODO

### 3.2. Sequence Diagram
![Sequence Diagram: Reliability Score Update](https://github.com/user-attachments/assets/7330dd80-ca53-4d10-84b9-dfb717b12f37)


## 4. Design Rationale

| Decision | Linked Requirement(s) | Linked Risk(s) | Scope | Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Relational Core (PostgreSQL)** | [REQ-F-6](Project-Requirements#req-f-6), [REQ-N-5](Project-Requirements#req-n-5) | [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | MVP | Core attendance confirmation and reliability updates must be transactionally atomic; relational ACID guarantees prevent partial writes during commit/rollback in the reliability loop. |
| **Polyglot Persistence** | [REQ-N-7](Project-Requirements#req-n-7) | [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4), [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | Future/Stretch | Separating storage by domain reduces cross-feature coupling and preserves reliability-loop stability while allowing future social/chat scale-out without reworking MVP transactional paths. |
| **Dedicated Social Graph DB** | [REQ-F-14](Project-Requirements#req-f-14) | [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | Future/Stretch | Friend/mutual traversal workloads are graph-centric and can be isolated from transactional game operations to reduce architectural risk when social features enter scope. |
| **Dedicated Chat Service/DB**| [REQ-F-15](Project-Requirements#req-f-15) | [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3), [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | Future/Stretch | Chat produces high write volume and moderation-sensitive content; isolating it protects core game/reliability data paths and supports independent scaling and controls. |
| **Service-Oriented Architecture**| [REQ-N-6](Project-Requirements#req-n-6) | [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | MVP | Bounded services keep MVP implementation maintainable, reduce blast radius of changes, and preserve clear ownership of core reliability functionality. |
| **Asynchronous Notifications** | [REQ-F-7](Project-Requirements#req-f-7), [REQ-N-8](Project-Requirements#req-n-8) | [RISK-1](Risks-(Top-5)---Mitigation---Links#risk-1), [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | MVP | Attendance prompts are non-critical side effects; async delivery prevents notification latency/failure from blocking core transactional update flows. |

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