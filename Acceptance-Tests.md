

# User Stories Index (Wiki)

Repo: https://github.com/TeamCappin/PlayLocal
---

## Table of Contents
- [Epic 1 — Foundational Systems: Profile, Safety, and Identity](#epic-1--foundational-systems-profile-safety-and-identity)
  - [US 1.1 — Register / Login / Logout](#us-11--register--login--logout)
  - [US 1.2 — Player Profile (Intensity + Reliability Score)](#us-12--player-profile-intensity--reliability-score)
  - [US 1.3 — Privacy Defaults (Profile Visibility + Location Reveal)](#us-13--privacy-defaults-profile-visibility--location-reveal)
  - [US 1.4 — Report Issue (From Game + User)](#us-14--report-issue-from-game--user)
- [Epic 2 — Core Loop: Game Lifecycle & Reliability Engine](#epic-2--core-loop-game-lifecycle--reliability-engine)
  - [US 2.1 — Discover games (list + filters + sorting)](#us-21--discover-games-list--filters--sorting)
  - [US 2.2 — Create game (essential fields + validation)](#us-22--create-game-essential-fields--validation)
  - [US 2.3 — Join/leave game with capacity + waitlist (concurrency-safe)](#us-23--joinleave-game-with-capacity--waitlist-concurrency-safe)
  - [US 2.4 — Game details page (roster + share link + role-based visibility)](#us-24--game-details-page-roster--share-link--role-based-visibility)
  - [US 2.5 — Game lifecycle states (Scheduled → Completed/Cancelled → Archived)](#us-25--game-lifecycle-states-scheduled--completedcancelled--archived)
  - [US 2.6 — Post-game attendance confirmation (organizer workflow)](#us-26--post-game-attendance-confirmation-organizer-workflow)
  - [US 2.7 — Reliability Score Updates + History](#us-27--reliability-score-updates--history)
  - [US 2.8 — In-App Notifications (Bell/Inbox)](#us-28--in-app-notifications-bellinbox)
- [Epic 3 — Social Graph: Friends, Mutuals, and Endorsements](#epic-3--social-graph-friends-mutuals-and-endorsements)
  - [US 3.1 — Friending System](#us-31--friending-system)
  - [US 3.2 — Active Connections & Mutuals](#us-32--active-connections--mutuals)
  - [US 3.3 — Organizer Endorsements ("Organizer’s Pick")](#us-33--organizer-endorsements-organizers-pick)
- [Epic 4 — Trust & Community Controls: Reputation Gates + Community Tags](#epic-4--trust--community-controls-reputation-gates--community-tags)
  - [US 4.1 — Reputation-Gated Games](#us-41--reputation-gated-games)
  - [US 4.2 — Community-Specific Game Filters](#us-42--community-specific-game-filters)
  - [US 4.3 — EDIT/DELETE Game](#us-43--editdelete-game)
- [Epic 5 — Communication & Engagement Features](#epic-5--communication--engagement-features)
  - [US 5.1 — Integrated Group Chat (Per-Game Room)](#us-51--integrated-group-chat-per-game-room)
  - [US 5.2 — Shared Photo Album (Per-Game)](#us-52--shared-photo-album-per-game)
- [Epic 6 — Organizer Reputation & Onboarding](#epic-6--organizer-reputation--onboarding)
  - [US 6.1 — Organizer Quality Score (OQS)](#us-61--organizer-quality-score-oqs)
  - [US 6.2 — New Organizer Onboarding](#us-62--new-organizer-onboarding)
- [Epic 7 — Game Experience Enhancements: Maps, Insights & Personalization](#epic-7--game-experience-enhancements-maps-insights--personalization)
  - [US 7.1 — Google Maps: Map-Based Discover View](#us-71--google-maps-map-based-discover-view)
  - [US 7.3 — Weather: Forecast for Upcoming Games](#us-73--weather-forecast-for-upcoming-games)
  - [US 7.4 — Calendar: Enhanced Calendar + Upcoming Panel + Conflict Detection](#us-74--calendar-enhanced-calendar--upcoming-panel--conflict-detection)
  - [US 7.5 — Match History with Filters + Sort](#us-75--match-history-with-filters--sort)
  - [US 7.6 — Stats & Analytics: Dashboard + Metrics](#us-76--stats--analytics-dashboard--metrics)
  - [US 7.7 — Post-Game Feedback + Player Ratings (Feeds Stats & Analytics)](#us-77--post-game-feedback--player-ratings-feeds-stats--analytics)
  - [US 7.8 — Settings Hub (Overall Settings Page + Basic Functionalities)](#us-78--settings-hub-overall-settings-page--basic-functionalities)
  - [US 7.9 — Forgot Password (Request Reset Email) & Auth Improvements](#us-79--forgot-password-request-reset-email--auth-improvements)
  - [US 7.11 — Change Password (While Logged In)](#us-711--change-password-while-logged-in)
  - [US 7.12 — Privacy/Visibility Toggles + Enforcement Across App](#us-712--privacyvisibility-toggles--enforcement-across-app)
  - [US 7.13 — Profile Icon (Avatar) Upload/Change](#us-713--profile-icon-avatar-uploadchange)
  - [US 7.15 — Action Feedback & Confirmation Messages](#us-715--action-feedback--confirmation-messages)
- [Epic 8 — AI Assistant & Virtual Coordinator (Information + Safe Action Automation)](#epic-8--ai-assistant--virtual-coordinator-information--safe-action-automation)
  - [US 8.0 — User Guide Documentation Pages](#us-80--user-guide-documentation-pages)
  - [US 8.1 — Assistant Chat UI + Basic AI Integration](#us-81--assistant-chat-ui--basic-ai-integration)
  - [US 8.2 — AI Assistant Knowledge Grounding + User-Aware Answers](#us-82--ai-assistant-knowledge-grounding--user-aware-answers)
- [Epic 9 — Mobile Web Responsiveness & App-Like Experience](#epic-9--mobile-web-responsiveness--app-like-experience)
  - [US 9.1 — Mobile UI Mockups for Core Pages](#us-91--mobile-ui-mockups-for-core-pages)
  - [US 9.2 — Frontend Mobile Responsive Implementation](#us-92--frontend-mobile-responsive-implementation)
- [Epic 10 — Admin Dashboard: Moderation, Monitoring & Platform Management](#epic-10--admin-dashboard-moderation-monitoring--platform-management)
  - [US 10.1 — Admin Access Control (Auth + RBAC)](#us-101--admin-access-control-auth--rbac)
  - [US 10.2 — Reports Inbox + Resolution Workflow](#us-102--reports-inbox--resolution-workflow)
  - [US 10.3 — Admin Management Tools (Users + Games)](#us-103--admin-management-tools-users--games)
- [Epic 11 — Security, Performance, and DevOps Hardening](#epic-11--security-performance-and-devops-hardening)
  - [US 11.1 — Document Complex Service Algorithms for Onboarding](#us-111--document-complex-service-algorithms-for-onboarding)
  - [US 11.2 — Align Security Documentation with Current JWT Implementation](#us-112--align-security-documentation-with-current-jwt-implementation)
  - [US 11.3 — Clarify Refresh Token and MFA Status in Security Documentation](#us-113--clarify-refresh-token-and-mfa-status-in-security-documentation)
  - [US 11.4 — Prevent Production Startup with Default JWT Secret](#us-114--prevent-production-startup-with-default-jwt-secret)
  - [US 11.5 — Add Request Correlation IDs to Backend Logs](#us-115--add-request-correlation-ids-to-backend-logs)
  - [US 11.6 — Implement One Concrete Performance Optimization](#us-116--implement-one-concrete-performance-optimization)
  - [US 11.7 — Add Lightweight Performance Validation and Map Targets to Code Locations](#us-117--add-lightweight-performance-validation-and-map-targets-to-code-locations)
  - [US 11.8 — Add CI Lint Workflow for Backend and Frontend](#us-118--add-ci-lint-workflow-for-backend-and-frontend)
  - [US 11.9 — Align SonarCloud and Codecov Checks with Core PR Branches](#us-119--align-sonarcloud-and-codecov-checks-with-core-pr-branches)
  - [US 11.10 — Add PR Docker Image Build Check](#us-1110--add-pr-docker-image-build-check)
  - [US 11.11 — Add Production-Specific Docker Compose Configuration for Deploy Parity](#us-1111--add-production-specific-docker-compose-configuration-for-deploy-parity)
---

## Epic 1 — Foundational Systems: Profile, Safety, and Identity

### US 1.1 — Register / Login / Logout
- Issue: [#14](https://github.com/TeamCappin/PlayLocal/issues/14)
- Demo video: 

https://github.com/user-attachments/assets/890adf4b-dbe2-4262-948d-849339ca720e



### US 1.2 — Player Profile (Intensity + Reliability Score)
- Issue: [#15](https://github.com/TeamCappin/PlayLocal/issues/15)
- Demo video: 

https://github.com/user-attachments/assets/f15544f9-f3f9-48d5-bb90-b489c33ec2e1



### US 1.3 — Privacy Defaults (Profile Visibility + Location Reveal)
- Issue: [#16](https://github.com/TeamCappin/PlayLocal/issues/16)
- Demo video: _(add later)_


### US 1.4 — Report Issue (From Game + User)
- Issue: [#17](https://github.com/TeamCappin/PlayLocal/issues/17)
- Demo video:  

https://github.com/user-attachments/assets/a08a479f-7ee0-4311-9c0f-bede6af4ca0e



---

## Epic 2 — Core Loop: Game Lifecycle & Reliability Engine

### US 2.1 — Discover games (list + filters + sorting)
- Issue: [#7](https://github.com/TeamCappin/PlayLocal/issues/7)
- Demo video:

https://github.com/user-attachments/assets/88c4f1fe-d925-4943-9368-4a01a4926b32




### US 2.2 — Create game (essential fields + validation)
- Issue: [#10](https://github.com/TeamCappin/PlayLocal/issues/10)
- Demo video: 

https://github.com/user-attachments/assets/f83c9e62-84c8-4849-8cb3-c9ebf35a08c8



### US 2.3 — Join/leave game with capacity + waitlist (concurrency-safe)
- Issue: [#6](https://github.com/TeamCappin/PlayLocal/issues/6)
- Demo video: 



### US 2.4 — Game details page (roster + share link + role-based visibility)
- Issue: [#9](https://github.com/TeamCappin/PlayLocal/issues/9)
- Demo video: _(add later)_



### US 2.5 — Game lifecycle states (Scheduled → Completed/Cancelled → Archived)
- Issue: [#10](https://github.com/TeamCappin/PlayLocal/issues/10)
- Demo videos: 

https://github.com/user-attachments/assets/5047e737-e21e-4bb1-abb9-60f9fd4c5c72


https://github.com/user-attachments/assets/b993692b-f206-411f-b94c-377fc1d6faf4







### US 2.6 — Post-game attendance confirmation (organizer workflow)
- Issue: [#11](https://github.com/TeamCappin/PlayLocal/issues/11)
- Demo video:

https://github.com/user-attachments/assets/ac67ad29-e091-4f4d-a225-e83953204238



### US 2.7 — Reliability Score Updates + History
- Issue: [#12](https://github.com/TeamCappin/PlayLocal/issues/12)
- Demo video: 

https://github.com/user-attachments/assets/3d56b8dd-2865-4cee-be87-c70b6700c55a



### US 2.8 — In-App Notifications (Bell/Inbox)
- Issue: [#13](https://github.com/TeamCappin/PlayLocal/issues/13)
- Demo video: _(add later)_

---

## Epic 3 — Social Graph: Friends, Mutuals, and Endorsements

### US 3.1 — Friending System
- Issue: [#129](https://github.com/TeamCappin/PlayLocal/issues/129)
- Demo video: 

https://github.com/user-attachments/assets/834e750c-7697-4f19-8bd9-4a318364e7ff

### US 3.2 — Active Connections & Mutuals
- Issue: [#130](https://github.com/TeamCappin/PlayLocal/issues/130)
- Demo video: 

https://github.com/user-attachments/assets/6e884d62-b380-4a0c-93a7-79ef0ab1e7e6


### US 3.3 — Organizer Endorsements ("Organizer’s Pick")
- Issue: [#128](https://github.com/TeamCappin/PlayLocal/issues/128)
- Demo video: _(add later)_

---

## Epic 4 — Trust & Community Controls: Reputation Gates + Community Tags

### US 4.1 — Reputation-Gated Games
- Issue: [#131](https://github.com/TeamCappin/PlayLocal/issues/131)
- Demo video: _(add later)_

### US 4.2 — Community-Specific Game Filters
- Issue: [#132](https://github.com/TeamCappin/PlayLocal/issues/132)
- Demo video: 

https://github.com/user-attachments/assets/f9acdad8-b44a-4ae4-a500-21a99788d28f



### US 4.3 — EDIT/DELETE Game 
Detailed video showing the 1st 4 points from the US requirements
https://drive.google.com/file/d/1d_6f0dUVkamoEI1ReK5gbOr4KoFSa-Km/view?usp=drive_link

Detailed Video showing the remaining points from the US requirements
https://drive.google.com/file/d/1Mq4SIA8dEzCoaJdJIG97www1qx4DPun3/view?usp=drive_link
---

## Epic 5 — Communication & Engagement Features

### US 5.1 — Integrated Group Chat (Per-Game Room)
- Issue: [#68](https://github.com/TeamCappin/PlayLocal/issues/68)
- Demo video:

https://github.com/user-attachments/assets/3484091b-d388-4ae9-84aa-78bea30ea21f

 _(add later)_

### US 5.2 — Shared Photo Album (Per-Game)
- Issue: [#69](https://github.com/TeamCappin/PlayLocal/issues/69)
- Demo video: 

https://github.com/user-attachments/assets/c41a4304-0dba-4fd1-ae21-32c7ab0abe8a


## Epic 6 — Organizer Reputation & Onboarding

### US 6.1 — Organizer Quality Score (OQS)
- Issue: [#133](https://github.com/TeamCappin/PlayLocal/issues/133)
- Demo video: 

https://github.com/user-attachments/assets/650fb6b4-0562-413e-a877-9632bf027692



### US 6.2 — New Organizer Onboarding
- Issue: [#134](https://github.com/TeamCappin/PlayLocal/issues/134)
- Demo video: _(add later)_


## Release 2 — Extension (Epics 7–10)

Repo: https://github.com/TeamCappin/PlayLocal

---

## Epic 7 — Game Experience Enhancements: Maps, Insights & Personalization
- Epic Issue: [#150](https://github.com/TeamCappin/PlayLocal/issues/150)

### US 7.1 — Google Maps: Map-Based Discover View
- Issue: [#154](https://github.com/TeamCappin/PlayLocal/issues/154)
- Demo video:

https://github.com/user-attachments/assets/7f65b485-d511-410a-ad91-124fd71aaf06

### US 7.3 — Weather: Forecast for Upcoming Games
- Issue: [#156](https://github.com/TeamCappin/PlayLocal/issues/156)
- Demo video: _(add later)_

### US 7.4 — Calendar: Enhanced Calendar + Upcoming Panel + Conflict Detection
- Issue: [#157](https://github.com/TeamCappin/PlayLocal/issues/157)
- Demo video: 

https://github.com/user-attachments/assets/c1c19bea-f61d-4c7f-8e2a-a15cc00848c1



### US 7.5 — Match History with Filters + Sort
- Issue: [#158](https://github.com/TeamCappin/PlayLocal/issues/158)
- Demo video: _(add later)_

### US 7.6 — Stats & Analytics: Dashboard + Metrics
- Issue: [#159](https://github.com/TeamCappin/PlayLocal/issues/159)
- Demo video:

https://github.com/user-attachments/assets/54adda17-b086-4040-995e-79043a8577eb

### US 7.7 — Post-Game Feedback + Player Ratings (Feeds Stats & Analytics)
- Issue: [#160](https://github.com/TeamCappin/PlayLocal/issues/160)
- Demo video: _(add later)_

### US 7.8 — Settings Hub (Overall Settings Page + Basic Functionalities)
- Issue: [#181](https://github.com/TeamCappin/PlayLocal/issues/181)
- Demo video: _(add later)_

### US 7.9 — Forgot Password (Request Reset Email) & Auth Improvements
- Issue: [#182](https://github.com/TeamCappin/PlayLocal/issues/182)

- Demo video: 

https://github.com/user-attachments/assets/787b1be9-01ba-42ce-95bc-2ce3d8ab6e56


### US 7.11 — Change Password (While Logged In)
- Issue: [#184](https://github.com/TeamCappin/PlayLocal/issues/184)
- Demo video: 

https://github.com/user-attachments/assets/5b3ee089-67e6-42f1-8010-a9052ccbc133





### US 7.12 — Privacy/Visibility Toggles + Enforcement Across App
- Issue: [#185](https://github.com/TeamCappin/PlayLocal/issues/185)
- Demo video: 

https://github.com/user-attachments/assets/77507316-47d7-45b4-998a-cddb7234b369


### US 7.13 — Profile Icon (Avatar) Upload/Change
- Issue: [#186](https://github.com/TeamCappin/PlayLocal/issues/186)
- Demo video: _(add later)_

### US 7.14 — Monetize Website with Third-Party Display Advertising
- Issue: [#273](https://github.com/TeamCappin/PlayLocal/issues/273)
- Demo video: _(add later)_

### US 7.15 — Action Feedback & Confirmation Messages
- Issue: [#198](https://github.com/TeamCappin/PlayLocal/issues/198)
- Demo video: _(add later)_

### US 7.16 — Transactional Email Authentication Flows
- Issue: [#288](https://github.com/TeamCappin/PlayLocal/issues/288)
- Demo video: _(add later)_

### US 7.17 — Add CAPTCHA
- Issue: [#296](https://github.com/TeamCappin/PlayLocal/issues/296)
- Demo video: _(add later)_

---

## Epic 8 — AI Assistant & Virtual Coordinator (Information + Safe Action Automation)
- Epic Issue: [#151](https://github.com/TeamCappin/PlayLocal/issues/151)

### US 8.0 — User Guide Documentation Pages
- Issue: [#209](https://github.com/TeamCappin/PlayLocal/issues/209)
- Demo video: _(add later)_

### US 8.1 — Assistant Chat UI + Basic AI Integration
- Issue: [#210](https://github.com/TeamCappin/PlayLocal/issues/210)
- Demo video: 

https://github.com/user-attachments/assets/4bd05b42-5c03-485a-b75a-ba7fe9280f38



### US 8.2 — AI Assistant Knowledge Grounding + User-Aware Answers
- Issue: [#211](https://github.com/TeamCappin/PlayLocal/issues/211)
- Demo video: _(add later)_

---

## Epic 9 — Mobile Web Responsiveness & App-Like Experience
- Epic Issue: [#152](https://github.com/TeamCappin/PlayLocal/issues/152)

### US 9.1 — Mobile UI Mockups for Core Pages
- Issue: [#207](https://github.com/TeamCappin/PlayLocal/issues/207)
- Demo video: _(add later)_

### US 9.2 — Frontend Mobile Responsive Implementation
- Issue: [#208](https://github.com/TeamCappin/PlayLocal/issues/208)
- Demo video issue [#304](https://github.com/TeamCappin/PlayLocal/issues/304) [#309](https://github.com/TeamCappin/PlayLocal/issues/208): 

https://github.com/user-attachments/assets/57ef3d28-d09a-4035-aba3-e7e0df3b192e


---

## Epic 10 — Admin Dashboard: Moderation, Monitoring & Platform Management
- Epic Issue: [#153](https://github.com/TeamCappin/PlayLocal/issues/153)

### US 10.1 — Admin Access Control (Auth + RBAC)
- Issue: [#212](https://github.com/TeamCappin/PlayLocal/issues/212)
- Demo video: _(add later)_

### US 10.2 — Reports Inbox + Resolution Workflow
- Issue: [#213](https://github.com/TeamCappin/PlayLocal/issues/213)
- Demo video: _(add later)_

### US 10.3 — Admin Management Tools (Users + Games)
- Issue: [#214](https://github.com/TeamCappin/PlayLocal/issues/214)
- Demo video: _(add later)_

---

## Epic 11 — Security, Performance, and DevOps Hardening

### US 11.1 — Document Complex Service Algorithms for Onboarding
- Issue: [#239](https://github.com/TeamCappin/PlayLocal/issues/239)
- Demo video: _(add later)_

### US 11.2 — Align Security Documentation with Current JWT Implementation
- Issue: [#240](https://github.com/TeamCappin/PlayLocal/issues/240)
- Demo video: _(add later)_

### US 11.3 — Clarify Refresh Token and MFA Status in Security Documentation
- Issue: [#241](https://github.com/TeamCappin/PlayLocal/issues/241)
- Demo video: _(add later)_

### US 11.4 — Prevent Production Startup with Default JWT Secret
- Issue: [#242](https://github.com/TeamCappin/PlayLocal/issues/242)
- Demo video: _(add later)_

### US 11.5 — Add Request Correlation IDs to Backend Logs
- Issue: [#243](https://github.com/TeamCappin/PlayLocal/issues/243)
- Demo video: _(add later)_

### US 11.6 — Implement One Concrete Performance Optimization
- Issue: [#244](https://github.com/TeamCappin/PlayLocal/issues/244)
- Demo video: _(add later)_

### US 11.7 — Add Lightweight Performance Validation and Map Targets to Code Locations
- Issue: [#245](https://github.com/TeamCappin/PlayLocal/issues/245)
- Demo video: _(add later)_

### US 11.8 — Add CI Lint Workflow for Backend and Frontend
- Issue: [#246](https://github.com/TeamCappin/PlayLocal/issues/246)
- Demo video: 
<img width="1685" height="690" alt="image" src="https://github.com/user-attachments/assets/ca76d3a7-4e15-4e60-b05a-f86a0607f7ea" />
Lint file: https://github.com/TeamCappin/PlayLocal/blob/dev/.github/workflows/lint.yml

### US 11.9 — Align SonarCloud and Codecov Checks with Core PR Branches
- Issue: [#247](https://github.com/TeamCappin/PlayLocal/issues/247)
- Demo video: _(add later)_
<img width="719" height="333" alt="image" src="https://github.com/user-attachments/assets/0578fe1c-d15e-4b50-bad6-bf76f9385919" />

### US 11.10 — Add PR Docker Image Build Check
- Issue: [#248](https://github.com/TeamCappin/PlayLocal/issues/248)
- Demo video: _(add later)_

### US 11.11 — Add Production-Specific Docker Compose Configuration for Deploy Parity
- Issue: [#249](https://github.com/TeamCappin/PlayLocal/issues/249)
- Demo video: _(add later)_