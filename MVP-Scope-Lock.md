# PlayLocal — MVP Scope Lock (v1.0)

**Last updated:** 2026-03-22

## Purpose
This document formally defines the scope of the PlayLocal Minimum Viable Product (MVP) for the capstone term. It establishes a clear boundary between **in-scope**, **out-of-scope**, and **stretch** functionality to ensure team alignment, prevent scope creep, and support realistic planning and evaluation.

The MVP is designed to validate PlayLocal’s **core reliability loop**:

> Create a game → RSVP → Play → Organizer confirms attendance → Reliability score updates

---

## 1. In-Scope (MVP — Term Deliverable)

The following features **must be implemented and demonstrated** for the project to be considered complete this term.

### 1.1 User Identity & Profiles
- User account creation and authentication
- Basic player profile including:
  - Display name
  - Self-rated intensity level (Beginner / Casual / Competitive)
  - Reliability Score
- Profiles visible only to authenticated users

### 1.2 Game Creation & Discovery
- Create a pickup game with essential details:
  - Sport
  - Location
  - Date & time
  - Intensity level
- Browse and discover nearby games
- RSVP / un-RSVP to games

### 1.3 Core Reliability Loop
- Organizer-confirmed attendance workflow:
  - Post-game prompt to organizer
  - Organizer reviews RSVP list
  - Organizer marks no-shows and submits final attendance
- Reliability Score calculation:
  - Automatically updated based on confirmed attendance
  - Objective, rule-based (no subjective ratings)

### 1.4 Notifications (Minimal)
- Basic notification to close the reliability loop, such as:
  - In-app notification, or
  - Automated email prompting organizer to confirm attendance

### 1.5 Safety & Moderation (MVP Level)
- “Report Issue” button on:
  - User profiles
  - Game pages
- Basic moderation queue for administrative review
- Manual moderation actions (no automation)

### 1.6 Non-Functional Requirements (MVP Level)
- Basic security practices (authentication, access control)
- Privacy protections:
  - No public friend lists
- Logging sufficient for debugging and demos
- Deployment suitable for demo (local + staging)

---

## 2. Out-of-Scope (Explicitly Not Included in MVP)

The following features are **explicitly excluded** from the MVP and will **not** be implemented this term, even if suggested later.

### 2.1 Social & Communication Features
- Friend system
- Direct messaging or group chat
- Shared albums
- Comments or public discussion threads

### 2.2 Advanced Trust & Reputation
- Organizer Quality Score (OQS)
- Organizer endorsements (“Organizer’s Pick”)
- Reputation-gated game access
- Mutuals / active connection metrics

### 2.3 Payments & Monetization
- Payments, fees, or subscriptions
- Financial transactions of any kind

### 2.4 Mobile & Platform Expansion
- Native mobile applications (iOS / Android)
- Push notifications
- App store deployment

### 2.5 Advanced Moderation & Automation
- Automated moderation or ML-based detection
- Appeal workflows
- Real-time abuse handling

### 2.6 External Integrations
- Third-party identity providers beyond basic auth
- Calendar integrations
- Mapping/navigation APIs beyond basic location display

---

## 3. Stretch Goals (Optional — Time Permitting)

Stretch goals may be attempted **only after all MVP in-scope items are complete, tested, and stable**. Failure to deliver stretch goals does **not** affect MVP success.

Potential stretch goals include:
- Friend requests and basic social graph
- Community-specific game filters (e.g., Women-Only)
- Reputation-gated games
- Organizer endorsements
- Improved notification UX
- Enhanced analytics dashboards

---

## 4. Scope Lock Agreement

Any feature **not explicitly listed under “In-Scope (MVP)” is considered out of scope by default**.

Changes to this scope require:
- Team consensus
- Explicit documentation update
- Instructor approval if changes affect deliverables

This document serves as the authoritative reference for MVP evaluation, sprint planning, and dispute resolution.

---

## 5. Traceability IDs (Requirements and Risks)

Canonical ID conventions:
- Functional requirement: `REQ-F-number`
- Non-functional requirement: `REQ-N-number`
- Risk: `RISK-number`

Authoritative linked docs:
- [Project-Requirements](Project-Requirements)
- [Risks (Top 5) + Mitigation + Links](Risks-(Top-5)---Mitigation---Links)

### 5.1 MVP in-scope requirement IDs

- Identity and profiles: `REQ-F-1`, `REQ-F-2`
- Game creation/discovery/RSVP: `REQ-F-3`, `REQ-F-4`
- Reliability loop: `REQ-F-5`, `REQ-F-6`
- Minimal notifications: `REQ-F-7`
- Safety/moderation baseline: `REQ-F-8`, `REQ-F-9`, `REQ-F-10`
- Privacy and user control baseline: `REQ-F-11`, `REQ-F-12`
- Non-functional MVP baseline: `REQ-N-1`, `REQ-N-2`, `REQ-N-3`, `REQ-N-4`, `REQ-N-5`, `REQ-N-6`, `REQ-N-8`

### 5.2 Out-of-scope features retained as future/stretch requirement IDs

- Social graph/friend system: `REQ-F-14`
- Direct/group chat: `REQ-F-15`
- Polyglot persistence for social/chat scale: `REQ-N-7`

These IDs are retained for architecture continuity and planning, but they are explicitly out of MVP term scope unless scope lock is revised.

---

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