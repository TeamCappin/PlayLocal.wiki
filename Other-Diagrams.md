# Other Diagrams

Updated: 2026-03-22

This files contains detailed sequence diagrams and state machines that dont belong in the core architecture document but are critical for understanding the system design and implementation.

## 1. State Machines

### 1.1 Game Lifecycle State Machine
Covers: US 2.2

<img width="490" height="636" alt="Game lifecycle state machine" src="https://github.com/user-attachments/assets/b6e8bbba-e3e7-48b5-a0de-e6d1fc2cd3a2" />

### 1.2 Participation & Waitlist State Machine
Covers: US 2.5

<img width="653" height="787" alt="Participation and waitlist state machine" src="https://github.com/user-attachments/assets/451b7bbf-796f-429c-ad45-f9b7a9260d24" />

## 2. Sequence Diagrams (By User Story)

### 2.1 Epic 1: Identity & Foundation

#### US 1.1: Register / Login (with Legal/Growth)
<img width="677" height="517" alt="US 1.1 sequence diagram" src="https://github.com/user-attachments/assets/803ce47c-f888-47d8-b1b8-c1d92defd158" />

#### Addendum: generating unique usernames during registration and editing them in profile settings

![PR #364](./plantuml/img/sequence-diagram_001.png)

#### US 1.2: Player Profile (Intensity & Reliability)
<img width="681" height="534" alt="US 1.2 sequence diagram" src="https://github.com/user-attachments/assets/fe2c52c8-d6bb-454c-8134-ffc8c9b145a0" />

#### US 1.3: Privacy Defaults (Profile & Location)
<img width="647" height="506" alt="US 1.3 sequence diagram" src="https://github.com/user-attachments/assets/b7f1b22b-9baa-4371-a318-a9427bbd0f9b" />

#### US 1.4: Report Issue (Safety)
<img width="633" height="292" alt="US 1.4 sequence diagram" src="https://github.com/user-attachments/assets/20a58819-8a56-4fe8-8a81-cf2e5166efea" />

#### US 1.5: Moderation Queue
<img width="627" height="318" alt="US 1.5 sequence diagram" src="https://github.com/user-attachments/assets/00708b03-6589-49d1-b9d4-ecb797587939" />

### 2.2 Epic 2: Core Game Loop

#### US 2.1: Create Game
<img width="630" height="341" alt="US 2.1 sequence diagram" src="https://github.com/user-attachments/assets/fa82db2e-15e4-45fc-b840-6e2e516c383b" />

#### US 2.3: Discover Games (Geospatial)
<img width="626" height="313" alt="US 2.3 sequence diagram" src="https://github.com/user-attachments/assets/54017db2-c7df-48ba-a5e9-a261e6bcc6f0" />

#### US 2.4: Game Details Page and Organizer Actions
<img width="560" height="650" alt="US 2.4 sequence diagram 1" src="https://github.com/user-attachments/assets/ce5b16e1-7eaa-4368-9200-68a6bf5b08ad" />

<img width="567" height="658" alt="US 2.4 sequence diagram 2" src="https://github.com/user-attachments/assets/755e087e-7af3-45c2-8d4f-dc215770ebe0" />

<img width="542" height="665" alt="US 2.4 share game link sequence" src="https://github.com/user-attachments/assets/303b06c8-1de7-407e-b15a-ccc64ae75323" />

<img width="617" height="785" alt="US 2.4 cancel game sequence 1" src="https://github.com/user-attachments/assets/50a9d87a-1e0c-4a15-a35b-4c256dd07591" />

<img width="641" height="653" alt="US 2.4 cancel game sequence 2" src="https://github.com/user-attachments/assets/bd3f385b-31ee-4682-a43e-be55b43dffba" />

<img width="566" height="775" alt="US 2.4 cancel game sequence 3" src="https://github.com/user-attachments/assets/4f4f05ee-2961-44eb-b0f1-8068aeec38b8" />

#### US 2.5: Join Game (Concurrency Safe)
<img width="602" height="573" alt="US 2.5 sequence diagram" src="https://github.com/user-attachments/assets/c1ff0615-a446-470b-b0fd-82d2588ce1ca" />

#### US 2.6 and US 2.7: Confirm Attendance and Reliability Update
<img width="683" height="485" alt="US 2.6 and 2.7 sequence diagram" src="https://github.com/user-attachments/assets/7330dd80-ca53-4d10-84b9-dfb717b12f37" />

### 2.3 Epic 3: Social & Trust (Future Implementation)

#### US 3.1: Friend Request Flow
<img width="609" height="264" alt="US 3.1 sequence diagram" src="https://github.com/user-attachments/assets/d5689b33-d31e-4465-8c62-67b719ea7fb6" />

#### US 3.3: Organizer Endorsements
<img width="720" height="750" alt="US 3.3 sequence diagram" src="https://github.com/user-attachments/assets/d2cc8fa1-7cd9-41dc-88eb-72ee13a3be37" />

### 2.4 Epic 4: Advanced Filters

#### US 4.1: Reputation Gating Check
<img width="600" height="447" alt="US 4.1 sequence diagram" src="https://github.com/user-attachments/assets/40428b54-6494-4446-ace3-32a72eca0ccc" />

### 2.5 Epic 5: Communication (Future/Stretch)

#### US 5.1: Game Chat
<img width="604" height="341" alt="US 5.1 sequence diagram" src="https://github.com/user-attachments/assets/b2ef8ed1-d15d-4bd0-b6e7-1aa513144b4e" />

### 2.6 Extra Risks: Legal & Growth

#### Legal C: Soft Delete Account
<img width="610" height="297" alt="Legal C soft delete sequence diagram" src="https://github.com/user-attachments/assets/f382c2bc-7208-4794-8637-9584b84f104b" />


### 2.7 Organiser Verification Flow 

#### US 6.2.2 Organiser Provisional to Full Status Tracking
![Organiser Provisional to Full Status Tracking](./plantuml/img/sequence-diagram.png)


### 2.8: US 7.0 PIPEDA
![](./plantuml/img/privacy-sequence-diagram.png)
![](./plantuml/img/privacy-sequence-diagram_001.png)
![](./plantuml/img/privacy-sequence-diagram_002.png)
![](./plantuml/img/privacy-sequence-diagram_003.png)
![](./plantuml/img/privacy-sequence-diagram_004.png)