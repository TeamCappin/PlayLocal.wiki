# PlayLocal - Project Requirements

**Last updated:** 2026-03-22

## 1) Traceability conventions

- Functional requirement ID format: `REQ-F-number` (example: `REQ-F-1`)
- Non-functional requirement ID format: `REQ-N-number` (example: `REQ-N-1`)
- Risk ID format: `RISK-number` (example: `RISK-1`)

Rules:
- Requirements are derived from [MVP-Scope-Lock](MVP-Scope-Lock).
- Requirements do not repeat full mitigation narratives from [Risks (Top 5) + Mitigation + Links](Risks-(Top-5)---Mitigation---Links); they link to relevant risk IDs.
- Every requirement includes MVP status and links to related legal and architecture documents where applicable.

## 2) MVP source and scope status

Primary scope source:
- [MVP-Scope-Lock](MVP-Scope-Lock)

Status values used in this document:
- `MVP`: Must be delivered this term.
- `Future/Stretch`: Explicitly out-of-scope for MVP, retained for forward planning consistency.

## 3) Functional requirements

| ID | Requirement | MVP Status | Related Risk(s) | Legal/Policy Link(s) |
| :--- | :--- | :--- | :--- | :--- |
| <a id="req-f-1"></a>REQ-F-1 | The system shall support user account registration and authentication. | MVP | [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [User-Consent-EULA](User-Consent-EULA), [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-2"></a>REQ-F-2 | The system shall provide an authenticated player profile with display name, self-rated intensity (Beginner/Casual/Competitive), and reliability score visibility to authenticated users only. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [User-Consent-EULA](User-Consent-EULA), [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-3"></a>REQ-F-3 | The system shall allow creation of games with sport, location, date/time, and intensity level. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | [User-Consent-EULA](User-Consent-EULA), [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-4"></a>REQ-F-4 | The system shall allow users to browse/discover games and RSVP/un-RSVP. | MVP | [RISK-1](Risks-(Top-5)---Mitigation---Links#risk-1), [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | [User-Consent-EULA](User-Consent-EULA) |
| <a id="req-f-5"></a>REQ-F-5 | The system shall implement organizer-confirmed attendance after a game, including organizer review of the RSVP list and final attendance submission. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | [User-Consent-EULA](User-Consent-EULA), [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-6"></a>REQ-F-6 | The system shall automatically update reliability score from confirmed attendance using objective, rule-based logic. | MVP | [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-7"></a>REQ-F-7 | The system shall provide minimal notification capability to close the attendance confirmation loop (in-app or email prompt). | MVP | [RISK-1](Risks-(Top-5)---Mitigation---Links#risk-1), [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [User-Consent-EULA](User-Consent-EULA), [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-8"></a>REQ-F-8 | The system shall provide a "Report Issue" action on user profiles and game pages. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [Legal-Ethical](Legal-Ethical), [User-Consent-EULA](User-Consent-EULA) |
| <a id="req-f-9"></a>REQ-F-9 | The system shall provide a basic moderation queue with manual review and manual enforcement actions. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [Legal-Ethical](Legal-Ethical), [User-Consent-EULA](User-Consent-EULA) |
| <a id="req-f-10"></a>REQ-F-10 | The system shall maintain auditable moderation/security events required for debugging and demo verification. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [Legal-Ethical](Legal-Ethical), [Security-Plan](Security-Plan) |
| <a id="req-f-11"></a>REQ-F-11 | The system shall support account deactivation with loss of platform interaction and profile visibility according to privacy policy. | MVP | [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [User-Consent-EULA](User-Consent-EULA), [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-12"></a>REQ-F-12 | The system shall support user-controlled location and notification preferences where applicable. | MVP | [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [User-Consent-EULA](User-Consent-EULA), [Legal-Ethical](Legal-Ethical) |
| <a id="req-f-13"></a>REQ-F-13 | The system shall support a basic invite-gated onboarding path for controlled rollout. | Future/Stretch | [RISK-1](Risks-(Top-5)---Mitigation---Links#risk-1), [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | [User-Consent-EULA](User-Consent-EULA) |
| <a id="req-f-14"></a>REQ-F-14 | The system shall support friend/social graph features for mutual connection queries. | Future/Stretch | [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | [MVP-Scope-Lock](MVP-Scope-Lock) |
| <a id="req-f-15"></a>REQ-F-15 | The system shall support in-game direct messaging/group chat features. | Future/Stretch | [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3), [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | [MVP-Scope-Lock](MVP-Scope-Lock), [User-Consent-EULA](User-Consent-EULA) |

## 4) Non-functional requirements

| ID | Requirement | MVP Status | Related Risk(s) | Legal/Policy Link(s) |
| :--- | :--- | :--- | :--- | :--- |
| <a id="req-n-1"></a>REQ-N-1 | The system shall enforce authentication and authorization for protected actions and privileged moderation/admin paths. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [Legal-Ethical](Legal-Ethical), [Security-Plan](Security-Plan) |
| <a id="req-n-2"></a>REQ-N-2 | The system shall apply baseline privacy protections, including no public friend lists and controlled exposure of user data. | MVP | [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [Legal-Ethical](Legal-Ethical), [User-Consent-EULA](User-Consent-EULA) |
| <a id="req-n-3"></a>REQ-N-3 | The system shall maintain logging/auditability sufficient for debugging, moderation accountability, and demonstrations. | MVP | [RISK-2](Risks-(Top-5)---Mitigation---Links#risk-2), [RISK-3](Risks-(Top-5)---Mitigation---Links#risk-3) | [Legal-Ethical](Legal-Ethical), [QA-Testing-Plan](QA-Testing-Plan) |
| <a id="req-n-4"></a>REQ-N-4 | The system shall provide deployment support for local and staging/demo environments. | MVP | [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4) | [Deployment-Plan](Deployment-Plan) |
| <a id="req-n-5"></a>REQ-N-5 | The system shall preserve transactional integrity for attendance confirmation and reliability updates. | MVP | [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | [System-Architecture](System-Architecture), [Security-Plan](Security-Plan) |
| <a id="req-n-6"></a>REQ-N-6 | The system shall support maintainable modular service boundaries that allow future feature isolation without breaking MVP reliability loop. | MVP | [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4), [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | [System-Architecture](System-Architecture) |
| <a id="req-n-7"></a>REQ-N-7 | The system should support polyglot persistence patterns for future social/chat scale needs while keeping MVP complexity controlled. | Future/Stretch | [RISK-4](Risks-(Top-5)---Mitigation---Links#risk-4), [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | [System-Architecture](System-Architecture), [MVP-Scope-Lock](MVP-Scope-Lock) |
| <a id="req-n-8"></a>REQ-N-8 | The system should support asynchronous processing for non-critical workflows (such as notifications) to protect responsiveness. | MVP | [RISK-1](Risks-(Top-5)---Mitigation---Links#risk-1), [RISK-5](Risks-(Top-5)---Mitigation---Links#risk-5) | [System-Architecture](System-Architecture), [Legal-Ethical](Legal-Ethical) |

## 5) Requirement-to-scope mapping note

Out-of-scope MVP items retained as Future/Stretch requirements:
- `REQ-F-14` (social graph / friend system)
- `REQ-F-15` (in-game chat)
- `REQ-N-7` (polyglot persistence for future scale)

These remain documented to preserve architectural continuity and forward planning, but are explicitly outside current MVP deliverables per [MVP-Scope-Lock](MVP-Scope-Lock).

## 6) Architecture decision linkage

| Decision | Linked Requirement(s) | Linked Risk(s) | Justification |
| :--- | :--- | :--- | :--- |
| **Relational Core (PostgreSQL)** | `REQ-F-6`, `REQ-N-5` | `RISK-5` | Ensures ACID integrity for reliability updates and attendance confirmation. |
| **Polyglot Persistence** | `REQ-N-7` | `RISK-4`, `RISK-5` | Supports future scaling domains while avoiding forced complexity in MVP core loop. |
| **Dedicated Social Graph DB** | `REQ-F-14` | `RISK-4` | Supports future social traversal needs; explicitly Future/Stretch. |
| **Dedicated Chat Service/DB** | `REQ-F-15` | `RISK-3`, `RISK-4` | Isolates future high-volume chat workload; explicitly Future/Stretch. |
| **Service-Oriented Architecture** | `REQ-N-6` | `RISK-4` | Keeps bounded contexts clear and reduces scope coupling between features. |
| **Asynchronous Notifications** | `REQ-F-7`, `REQ-N-8` | `RISK-1`, `RISK-5` | Prevents non-critical message work from blocking core transactional flows. |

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