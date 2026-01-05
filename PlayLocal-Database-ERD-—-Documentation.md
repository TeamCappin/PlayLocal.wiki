# PlayLocal Database ERD — Documentation

1) Core User & Authentication

<a href="https://github.com/user-attachments/assets/65d5a140-0d21-43cb-afad-56527aed6f54">
  <img width="900" alt="Untitled diagram-2026-01-05-061443"
       src="https://github.com/user-attachments/assets/65d5a140-0d21-43cb-afad-56527aed6f54" />
</a>


2) Privacy & Visibility

<a href="https://github.com/user-attachments/assets/3622a4c5-603d-4010-b4ea-3b73e5a33bcb">
  <img width="900" alt="Untitled diagram-2026-01-05-061521"
       src="https://github.com/user-attachments/assets/3622a4c5-603d-4010-b4ea-3b73e5a33bcb" />
</a>


3) Sports, Positions, Skills, Availability

<a href="https://github.com/user-attachments/assets/688daa22-a581-4345-a47c-de359c37a7ca">
  <img width="900" alt="Untitled diagram-2026-01-05-061538"
       src="https://github.com/user-attachments/assets/688daa22-a581-4345-a47c-de359c37a7ca" />
</a>


4) Custom Fields (User + Sport)

<a href="https://github.com/user-attachments/assets/43080463-c829-4e50-ad0c-c1c95c36a007">
  <img width="900" alt="Untitled diagram-2026-01-05-061605"
       src="https://github.com/user-attachments/assets/43080463-c829-4e50-ad0c-c1c95c36a007" />
</a>


5) Social (Friendship + Blocking)

<a href="https://github.com/user-attachments/assets/692fa083-a27f-412d-b0e2-97a40d7ee57c">
  <img width="900" alt="Untitled diagram-2026-01-05-061631"
       src="https://github.com/user-attachments/assets/692fa083-a27f-412d-b0e2-97a40d7ee57c" />
</a>


6) Locations + Game Templates + Games + Tags

<a href="https://github.com/user-attachments/assets/695cff37-8247-45db-b6d3-6b6cff0ec307">
  <img width="900" alt="Untitled diagram-2026-01-05-061657"
       src="https://github.com/user-attachments/assets/695cff37-8247-45db-b6d3-6b6cff0ec307" />
</a>


7) Participation, Teams, Check-in, Invites

<a href="https://github.com/user-attachments/assets/3f901a6e-4f9e-41dc-b513-20011b19f174">
  <img width="900" alt="Untitled diagram-2026-01-05-061725"
       src="https://github.com/user-attachments/assets/3f901a6e-4f9e-41dc-b513-20011b19f174" />
</a>


8) Team Balancing

<a href="https://github.com/user-attachments/assets/31725430-fac7-4eee-b2c9-0cb04f97a65e">
  <img width="900" alt="Untitled diagram-2026-01-05-061756"
       src="https://github.com/user-attachments/assets/31725430-fac7-4eee-b2c9-0cb04f97a65e" />
</a>


9) Chat + Announcements

<a href="https://github.com/user-attachments/assets/dee0c4af-2a86-4b9e-bef7-09d4af1e35e0">
  <img width="900" alt="Untitled diagram-2026-01-05-061823"
       src="https://github.com/user-attachments/assets/dee0c4af-2a86-4b9e-bef7-09d4af1e35e0" />
</a>


10) Match Records + Recaps

<a href="https://github.com/user-attachments/assets/f0994aef-f8e4-412f-b9db-b193c0f2467c">
  <img width="900" alt="Untitled diagram-2026-01-05-061845"
       src="https://github.com/user-attachments/assets/f0994aef-f8e4-412f-b9db-b193c0f2467c" />
</a>


11) Media + Share Links

<a href="https://github.com/user-attachments/assets/2dac31fa-37c3-4684-9979-cc32614dae9d">
  <img width="900" alt="Untitled diagram-2026-01-05-061906"
       src="https://github.com/user-attachments/assets/2dac31fa-37c3-4684-9979-cc32614dae9d" />
</a>


12) Ratings, Reports, Audit Logs

<a href="https://github.com/user-attachments/assets/c9a32323-effb-48cf-866f-81b40b955f9f">
  <img width="900" alt="Untitled diagram-2026-01-05-061939"
       src="https://github.com/user-attachments/assets/c9a32323-effb-48cf-866f-81b40b955f9f" />
</a>


13) Notifications + Weather + Analytics

<a href="https://github.com/user-attachments/assets/74b8ae5f-7b51-4af1-a604-c191bb51a608">
  <img width="900" alt="Untitled diagram-2026-01-05-062001"
       src="https://github.com/user-attachments/assets/74b8ae5f-7b51-4af1-a604-c191bb51a608" />
</a>


14) Organizer Quality + Verification

<a href="https://github.com/user-attachments/assets/ce6ef994-6259-4949-8bfe-af765c554b4d">
  <img width="900" alt="Untitled diagram-2026-01-05-062021"
       src="https://github.com/user-attachments/assets/ce6ef994-6259-4949-8bfe-af765c554b4d" />
</a>








## Overview
This Entity-Relationship Diagram (ERD) represents the **PlayLocal** database schema, a location-based platform for organizing pickup sports and events. PlayLocal helps users discover and organize local pickup games, build connections with fellow sports enthusiasts, and maintain a reliable sports community through accountability features.

The schema follows a **Polyglot Persistence** architecture design, with **PostgreSQL** as the primary relational database. The schema consists of **54 tables** organized across **16 functional domains** that power the core reliability loop:

> **Create a game → RSVP → Play → Organizer confirms attendance → Reliability score updates**

---

## Table of Contents
- [Architectural Domains](#architectural-domains)
  - [1. Core User & Authentication Domain](#1-core-user--authentication-domain)
  - [2. Visibility & Privacy Lookup Tables](#2-visibility--privacy-lookup-tables)
  - [3. Sports & Player Profiles Domain](#3-sports--player-profiles-domain)
  - [4. Custom Fields Domain](#4-custom-fields-domain)
  - [5. Social Graph Domain](#5-social-graph-domain)
  - [6. Games & Locations Domain](#6-games--locations-domain)
  - [7. Teams & Participation Domain](#7-teams--participation-domain)
  - [8. Team Balancing Domain](#8-team-balancing-domain)
  - [9. Chat & Announcements Domain](#9-chat--announcements-domain)
  - [10. Match Records & Recaps Domain](#10-match-records--recaps-domain)
  - [11. Media & Sharing Domain](#11-media--sharing-domain)
  - [12. Ratings & Reputation Domain](#12-ratings--reputation-domain)
  - [13. Reports & Moderation Domain](#13-reports--moderation-domain)
  - [14. Notifications Domain](#14-notifications-domain)
  - [15. Weather & Analytics Domain](#15-weather--analytics-domain)
  - [16. Organizer Trust Domain](#16-organizer-trust-domain)
- [Key Integrity Patterns](#key-integrity-patterns)
- [Visual Legend](#visual-legend)
- [Conclusion](#conclusion)

---

## Architectural Domains

### 1. Core User & Authentication Domain
**Tables:** `user`, `role`, `user_role`, `user_privacy_settings`, `policy_document`, `user_consent`

**Application Context:**  
This domain represents every person using PlayLocal. When someone signs up, they become a **user** with a profile that tracks their reliability score, game history, and attendance record. The reliability score (**0–100**) is the cornerstone of PlayLocal's trust system—it updates based on whether users show up to games they RSVP'd for.

The **soft delete policy** ensures that even if a user leaves the platform, their historical game participation and ratings remain intact for audit purposes and to maintain the integrity of other users' game histories.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `user ← 1:N → user_role ← N:1 → role` | Users can have roles like `user`, `moderator`, or `admin`. Moderators handle safety reports; admins manage the platform. A user can hold multiple roles. |
| `user ← 1:1 → user_privacy_settings` | Each user controls who can see their profile, skills, game history, and location (e.g., friends-only profile, public game history). |
| `user ← 1:N → user_consent ← N:1 → policy_document` | Tracks every time a user accepts the EULA, privacy policy, or code of conduct. When policies update, users must re-accept to continue. |

---

### 2. Visibility & Privacy Lookup Tables
**Tables:** `content_visibility`, `game_visibility`, `location_visibility_rule`

**Application Context:**  
These lookup tables power PlayLocal's privacy-first design. Users choose visibility levels when creating content or games:

- **Content Visibility:** when uploading photos or sharing recaps (`private`, `friends`, `participants`, `public`)
- **Game Visibility:** whether a game is discoverable publicly, friends-only, or invite-only
- **Location Visibility:** hide exact venue address until confirmation (show approximate area until eligible)

---

### 3. Sports & Player Profiles Domain
**Tables:** `sport`, `position_role`, `user_sport_profile`, `user_sport_position`, `user_availability_window`, `sport_availability_window`

**Application Context:**  
PlayLocal supports multi-sport players. One user might play basketball competitively but also enjoy casual soccer—each sport needs separate skill ratings and position preferences.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `sport ← 1:N → position_role` | Each sport defines valid positions (e.g., Basketball: PG/C; Soccer: GK/MF). Enables position-based matchmaking. |
| `user ← 1:N → user_sport_profile ← N:1 → sport` | One profile per sport per user (e.g., basketball “competitive” ELO 1500, soccer “casual” ELO 1200). |
| `user_sport_profile ← 1:N → user_sport_position ← N:1 → position_role` | Players rank preferred positions within a sport (e.g., PG first, SG second). Helps team balancing. |
| `user ← 1:N → user_availability_window` | General availability windows (e.g., Tue 6–9pm). Used for discovery filters. |
| `user_sport_profile ← 1:N → sport_availability_window` | Sport-specific availability (e.g., basketball weekends only, tennis weekday evenings). |

---

### 4. Custom Fields Domain
**Tables:** `custom_field_def_user`, `custom_field_value_user`, `custom_field_def_sport`, `custom_field_value_sport`

**Application Context:**  
Supports extensible profile fields beyond the standard schema (e.g., accessibility needs, tournament experience, years playing).

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `user ← 1:N → custom_field_def_user ← 1:N → custom_field_value_user` | Users define profile fields and set values. Field type drives validation (text/number/boolean). |
| `user ← 1:N → custom_field_def_sport ← 1:N → custom_field_value_sport` | Sport-specific custom fields (e.g., tennis serve speed, court preference). |

---

### 5. Social Graph Domain
**Tables:** `friendship`, `block`

**Application Context:**  
Friends see each other’s activities, get priority access to friend-hosted games, and see mutual connections.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `user ← 1:N → friendship (requester/addressee)` | Friend requests are accepted/declined. Canonical ordering prevents duplicate A↔B records. |
| `user ← 1:N → block` | Blocking prevents messaging, profile visibility, and game joining. Critical for safety. |

---

### 6. Games & Locations Domain
**Tables:** `location`, `game_template`, `game`, `game_tag`, `game_tag_assignment`

**Application Context:**  
The creation surface for pickup games: sport, location, time, intensity, capacity, and discovery.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `game ← N:1 → sport` | Every game belongs to exactly one sport (drives discovery filtering). |
| `game ← N:1 → location` | Each game occurs at a venue (GPS coordinates enable “near me”). |
| `game ← N:1 → game_template` | Organizers reuse templates (pre-fill sport/location/intensity/capacity). |
| `game ← 1:N → game_tag_assignment ← N:1 → game_tag` | Community tags (e.g., beginner-friendly, women-only). Restricted tags require eligibility confirmation. |
| `game.min_reliability_required` (field) | Reputation-gated games: require a minimum reliability (e.g., 80+) to RSVP. |

---

### 7. Teams & Participation Domain
**Tables:** `team`, `game_participation`, `game_participation_event`, `checkin_state`, `checkin_event`, `game_invite`

**Application Context:**  
This domain powers the reliability loop—RSVPs, attendance, and score updates. It must be bulletproof.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `game ← 1:N → team` | Optional teams for structured games (Team A vs Team B). |
| `game ← 1:N → game_participation ← N:1 → user` | Core join record per user per game (confirmed/waitlisted, role, attendance). Enforces one participation per user per game. |
| `game_participation.join_status` (field) | Journey: `CONFIRMED`, `WAITLISTED`, `CANCELLED`, `REMOVED`. |
| `game_participation.attendance_status` (field) | Reliability: `ATTENDED` vs `NO_SHOW` (confirmed post-game). |
| `game_participation ← N:1 → team` | Team assignment with composite FK so teams must belong to the same game. |
| `game_participation ← 1:1 → checkin_state` | Optional check-in status (QR / geo / manual). |
| `game_participation ← 1:N → game_participation_event` | Audit log of state changes (joined, waitlisted, promoted, attendance confirmed). |
| `game ← 1:N → game_invite ← N:1 → user` | Private invites with unique tokens shareable as links. |

---

### 8. Team Balancing Domain
**Tables:** `team_balance_run`, `team_balance_assignment`

**Application Context:**  
Fair team balancing: record each balancing attempt, mode, and rationale.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `game ← 1:N → team_balance_run` | Multiple balance runs per game (e.g., rerun after new RSVPs). |
| `team_balance_run.mode` (field) | `RANDOM`, `CAPTAINS_PICK`, `SMART_BALANCE`, `MANUAL`. |
| `team_balance_run ← 1:N → team_balance_assignment` | Links player → team (+ rationale text). |
| `team_balance_run.created_by_participation_id` | Only participants can run balancing—prevents outsider manipulation. |

---

### 9. Chat & Announcements Domain
**Tables:** `chat_room`, `chat_message`, `announcement`

**Application Context:**  
Each game has a chat room for participants; organizers broadcast announcements.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `game ← 1:1 → chat_room` | Exactly one chat room per game (auto-created). |
| `chat_room ← 1:N → chat_message` | Chat messages with timestamps; soft delete supports moderation review. |
| `game_participation ← 1:N → chat_message` | Only participants can message; leaving the game removes chat access. |
| `game_participation ← 1:N → announcement` | Organizers post announcements shown prominently above chat. |

---

### 10. Match Records & Recaps Domain
**Tables:** `match_record`, `match_record_revision`, `game_recap`

**Application Context:**  
Post-game outcomes: score, stats, highlights; versioned edits; AI/manual recaps.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `game ← 1:1 → match_record` | One match record per game (created by a participant). |
| `match_record ← 1:N → match_record_revision` | Versioned changes; one revision is `is_current = true`. |
| `match_record_revision ← 1:N → game_recap` | Multiple recaps per revision (AI + organizer-written). |
| `match_record.recorded_by_participation_id` | Only participants can record outcomes (prevents fake stats). |

---

### 11. Media & Sharing Domain
**Tables:** `media_asset`, `media_tag`, `game_share_link`, `media_share_link`, `recap_share_link`, `match_record_share_link`

**Application Context:**  
Upload photos/videos, tag teammates, and share via tokenized links.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `media_asset ← N:1 → game OR match_record_revision` | Media belongs to exactly one parent (XOR constraint prevents dual parent/orphan). |
| `media_asset ← 1:N → media_tag` | Tag players in media; videos can include timestamps. |
| Share link tables | Token-based external sharing with optional expiry, respecting visibility rules. |

---

### 12. Ratings & Reputation Domain
**Tables:** `rating`

**Application Context:**  
Participants rate each other (sportsmanship, skill, reliability) after playing together.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `game ← 1:N → rating` | Ratings are game-scoped. |
| `game_participation ← 1:N → rating (rater/ratee)` | Both rater and ratee must be participants of the same game. |
| `rating.rating_type` | Distinguishes `SPORTSMANSHIP`, `SKILL`, `RELIABILITY`. |
| `CHECK(rater <> ratee)` | No self-rating. |
| `UNIQUE(game, rater, ratee, type)` | One rating per category per pair per game (prevents spam). |

---

### 13. Reports & Moderation Domain
**Tables:** `report`, `audit_log`

**Application Context:**  
Safety workflows: reporting harassment/spam/safety issues; moderator actions; immutable auditing.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `user ← 1:N → report (reporter)` | Any user can file a report. |
| `report → user OR game OR media OR match_record` | Report targets exactly one entity (XOR constraint). |
| `report.handled_by_user_id → user` | Moderator who handled the report (accountability). |
| `audit_log` | Immutable moderation action trail (who/when/what/why). |

---

### 14. Notifications Domain
**Tables:** `notification`

**Application Context:**  
Keeps users informed: updates, reminders, confirmations, friend requests, moderation actions.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `user ← 1:N → notification` | Notifications belong to one user. |
| `notification.channel` | `IN_APP`, `EMAIL`, `PUSH` (future). |
| `notification.notif_type` | e.g., `game_reminder`, `attendance_prompt`, `waitlist_promotion`, `friend_request`. |
| `notification.scheduled_for` | Supports scheduled delivery (e.g., 1 hour before start). |

---

### 15. Weather & Analytics Domain
**Tables:** `weather_snapshot`, `analytics_event`

**Application Context:**  
Weather warnings for outdoor games; analytics for product metrics and cold-start tracking.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `game ← 1:N → weather_snapshot` | Multiple weather snapshots per game time/location (includes risk flags). |
| `user ← 1:N → analytics_event` | Tracks user actions (view/join/complete) for retention/activation. |
| `game ← 1:N → analytics_event` | Game-level funnel metrics (views → joins → attendance). |

---

### 16. Organizer Trust Domain
**Tables:** `organizer_quality_score`, `organizer_verification`

**Application Context:**  
Organizer quality matters. Tracks Organizer Quality Score (OQS) and verification status.

**Key Relationships:**

| Relationship | Application Meaning |
|---|---|
| `user ← 1:1 → organizer_quality_score` | OQS computed from completion rate + repeat player rate. |
| `user ← 1:N → organizer_verification` | Verification sources (campus/clubs/manual admin). Shows “verified” badge. |

---

## Important Constraints 
The following advanced PostgreSQL constraints are implemented in the database migrations but cannot be visually represented in the ERD notation. These rules enforce critical business logic at the database level.

| Constraint Type | Examples | Why It Matters |
|---|---|---|
| Composite Foreign Keys | `FK(game_id, sport_id) -> game(game_id, sport_id)` | Prevents sport-mismatched chains (e.g., soccer position used in basketball context). |
| Partial Unique Indexes | `UNIQUE(game_id, waitlist_position) WHERE join_status='WAITLISTED'` | Waitlist queue positions are unique only among waitlisted users. |
| CHECK Constraints | `CHECK(latitude BETWEEN -90 AND 90)`, `CHECK(rating_value BETWEEN 1 AND 5)` | Blocks impossible data (bad coords, invalid ratings, etc.). |
| Computed Columns | `user_low_id = LEAST(requester, addressee)` | Canonical friendships: prevents A→B and B→A duplicates. |
| XOR Constraints | media has `game XOR match_record_revision` | Ensures every media asset has exactly one parent. |
| Null-Safety Checks | `(captain_participation_id IS NULL) = (captain_team_id IS NULL)` | Avoids half-configured captain assignments. |
| Participation Legality | Waitlisted users can’t have `team_id`; cancelled must have `left_at` | Enforces valid state transitions and prevents impossible states. |
| Domain Enums | `user_status IN ('ACTIVE','SUSPENDED','DELETED')` | Prevents typos and invalid status values at the DB layer. |

---

## Key Integrity Patterns

### 1. Participants-Only Actions (Trigger-Free Pattern)
**Rule:** Only participants can chat, post announcements, rate teammates, or record match stats.  
**How:** Composite foreign keys like `FK(game_id, sender_participation_id) -> game_participation(game_id, participation_id)` enforce this. The DB rejects any attempt from non-participants.

### 2. Cross-Game Safety
**Rule:** You can only be assigned to a team that belongs to your game.  
**How:** `FK(game_id, team_id) -> team(game_id, team_id)` prevents cross-game team references.

### 3. Sport Consistency
**Rule:** Requested positions must exist for the game’s sport.  
**How:** Composite FK chains keep `position_role.sport_id` consistent with `game.sport_id` through participation.

### 4. Concurrency-Safe Joins
**Rule:** Even with multiple users joining simultaneously, the game cannot be overbooked.  
**How:** `UNIQUE(game_id, user_id)` prevents duplicates; partial unique waitlist positions prevent queue conflicts; capacity is enforced via `SELECT ... FOR UPDATE` transactions.

---

## Visual Legend

- **PK** = Primary Key  
- **FK** = Foreign Key  
- **UK** = Unique Constraint  
- Field descriptions in quotes indicate `CHECK` constraints or enum intent enforced in DDL

---


This ERD serves as the visual documentation of the PlayLocal schema. The relationships model a complete pickup sports ecosystem: from user profiles and social connections, through game discovery and participation, to post-game stats and reputation tracking.
