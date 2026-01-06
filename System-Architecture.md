
### **System Architecture: PlayLocal Backend Services**
**Last Updated:** 2025-12-23

Quick Links:
- [Coding Standards](https://github.com/TeamCappin/PlayLocal/wiki/Code-Standards)
- [Full ERD](PlayLocal-Database-ERD-%E2%80%94-Documentation)
- [Class Diagrams (very useful for this iteration)](https://github.com/TeamCappin/PlayLocal/wiki/Class-Diagrams--And-Sequence-Diagrams--And--State-Machines-For-User-Stories)


## 1. Architectural Patterns

The system employs a **Polyglot Persistence** model to leverage the optimal data storage technology for each distinct feature set. Core transactional features are isolated from scalable, real-time social features to ensure system integrity and performance.

*   **Relational Database (PostgreSQL):** Manages core business logic requiring strict ACID compliance, such as user identity, game state, and the reputation system.
*   **Graph Database (Neo4j/Neptune):** Manages the social graph to provide efficient, low-latency traversal of complex user relationships (friends, mutuals).
*   **Document/Key-Value Store (MongoDB/DynamoDB):** Manages high-volume, low-latency data streams like the in-game chat.

### Core Patterns Used
*   **Polyglot Persistence:** Using multiple database technologies for different services.
*   **Service-Oriented Architecture (SOA):** Decomposing the application into distinct services (e.g., User Service, Game Service, Chat Service) based on business capabilities.
*   **API Gateway:** A single entry point for all client requests, routing traffic to the appropriate backend service.
*   **Asynchronous Processing:** Using message queues (e.g., RabbitMQ, SQS) for non-critical tasks like sending notifications to improve responsiveness and resilience.

## 2. System Design

### 2.1. Component Architecture
![Component Diagram](./diagrams/img/component-diagram.png)

The backend is composed of modular services communicating via a central API Gateway. Each service is responsible for its own domain and manages its own database schema.
- **User & Game Service:** The monolithic core managing profiles, game creation/discovery, and attendance. Uses the relational DB.
- **Reputation Service:** Handles the logic for calculating and updating Reliability and Organizer Quality Scores. Uses the relational DB with strict transaction scopes.
- **Social Graph Service:** Manages friend connections and calculates mutuals. Uses the graph DB.
- **Chat Service:** Manages real-time messaging for games. Uses the document DB.

### 2.2. Data Architecture
The data model is split across multiple databases to align with the polyglot persistence strategy.

**Core Relational Model (SQL):**
Handles all transactional data related to users, games, and reliability.

![Core Relational Model ERD](./plantuml/img/erd.png)

**Social Graph Model (Graph):**
Models users as nodes and friendships as edges for efficient social queries.

![Social Graph Model ERD](./plantuml/img/erd_001.png)

**Chat Document Model (NoSQL):**
Stores chat messages in collections partitioned by game ID for fast retrieval.

![Chat Document Model](./plantuml/img/erd_002.png)

**Moderation & Reporting Model (PostgreSQL):**
A relational model for tracking user reports, linked to the core DB via foreign keys.

![Reporting System Model ERD](./plantuml/img/erd_003.png)

**ERD for database relations**
<img width="1424" height="816" src="https://github.com/user-attachments/assets/e4155864-0f4a-4834-bcdd-c86f925e3ca8" />




**Database**
- [PlayLocal Database ERD — Documentation](PlayLocal-Database-ERD-%E2%80%94-Documentation) — Full ERD breakdown by domain, with table relationships and schema notes.




## 3. Core Transactional Flows

This section describes the most critical transactional workflow: the post-game reliability score update.

### 3.1. Game Completion & Reliability Score Update Flow

#### Stage 1: Game Completion Trigger
*   A time-based scheduler (e.g., Cron job) identifies games whose `event_time` has recently passed.
*   The system changes the game's `status` from `Scheduled` to `Pending_Attendance_Confirmation`.
*   A task is enqueued to notify the game organizer to confirm the attendance roster.

#### Stage 2: Organizer Attendance Confirmation
*   The organizer submits the final attendance list via the API (e.g., `POST /api/v1/games/{id}/attendance`).
*   The payload contains a list of `user_id`s and their `attended` status (e.g., `true` or `false`).
*   The API gateway routes this request to the Reputation Service.

#### Stage 3: Atomic Reliability Score Update
*   The Reputation Service initiates a database transaction.
*   It iterates through the submitted list. For each user marked as a no-show (`attended: false`), it calculates the score penalty.
*   It performs an atomic `UPDATE` on the `user_profiles` table for all no-shows within the single transaction.
*   The `game_participants` table is updated with the final attendance status for all players.
*   The transaction is committed. If any part fails, the entire operation is rolled back, ensuring no partial updates.

### 3.2. Sequence Diagram
![Sequence Diagram: Reliability Score Update](./diagrams/img/sequence-diagram-reliability-update.png)

**Detailed Flow:**
1.  **Scheduler:** Triggers the Game Service to update a game's status.
2.  **Notification Service:** (TODO) Sends a prompt to the organizer.
3.  **Organizer Client:** Submits the final attendance roster to the API Gateway.
4.  **API Gateway:** Routes the request to the Reputation Service.
5.  **Reputation Service:** Opens a transaction with the PostgreSQL database.
6.  **DB Transaction:** Atomically updates `user_profiles` and `game_participants` tables.
7.  **Commit/Rollback:** The transaction is either committed on success or rolled back on failure.
8.  **Reputation Service:** Returns a success/failure response to the client.

## 4. Design Rationale

| Decision | Linked Requirement | Justification |
| :--- | :--- | :--- |
| **Relational Core (PostgreSQL)** | `REQ-F-001` (Reliability Score) | Ensures transactional integrity (ACID) for the critical reputation system, preventing data corruption. |
| **Polyglot Persistence** | `REQ-N-001` (Scalability) | Allows using specialized, highly-scalable databases (Graph, Document) for features that would otherwise bottleneck a relational system. |
| **Dedicated Social Graph DB** | `REQ-F-005` (Social Features) | Provides high-performance traversal for complex social queries (e.g., mutual friends) that are inefficient in SQL. |
| **Dedicated Chat Service/DB**| `REQ-F-008` (In-Game Chat) | Isolates high-volume, low-latency chat writes to prevent performance degradation of the core transactional database. |
| **Service-Oriented Architecture**| `REQ-N-002` (Maintainability) | Decouples components, allowing teams to develop, deploy, and scale services independently. |
| **Asynchronous Notifications** | `REQ-N-003` (Responsiveness) | Offloads slow operations (e.g., sending emails) from the main request/response cycle, improving user experience. |