# PlayLocal — MVP Scope Lock (v1.0)

**Last updated:** 2025-12-28

## Purpose
This document formally defines the scope of the PlayLocal Minimum Viable Product (MVP) for the capstone term. It establishes a clear boundary between **in-scope**, **out-of-scope**, and **stretch** functionality to ensure team alignment, prevent scope creep, and support realistic planning and evaluation.

The MVP is designed to validate PlayLocal’s **core reliability loop**:

> Create a game → RSVP → Play → Organizer confirms attendance → Game Ends → Reliability score updates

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
  - Game locations hidden until RSVP
  - No public friend lists
- Logging sufficient for debugging and demos
- Deployment suitable for demo (local + staging)

---

## 2. Out-of-Scope (Explicitly Not Included in MVP)

The following features are **explicitly excluded** from the MVP and will **not** be implemented this term, even if suggested later.

### 2.1 Social & Communication Features
- Friend system
- Direct messaging or group chat
- Photo uploads or shared albums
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
