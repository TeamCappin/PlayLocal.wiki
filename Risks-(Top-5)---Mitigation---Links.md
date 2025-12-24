# PlayLocal — Risks (Top 5) + Mitigation + Links

**Last updated:** 2025-12-24  
----

## 0) Risk scoring (how we rank)

We rank risks using:

- **Impact:** Low / Medium / High / Critical  
- **Likelihood:** Low / Medium / High  
- **Risk level (rough):**
  - **Critical** = high real-world harm or project failure potential
  - **High** = very likely to cause major slips, unsafe outcomes, or major project setbacks
  - **Medium** = manageable but must be tracked and measured
  - **Low** = noted but not a top driver

---

## 1) Top 5 risks (overview table)

|  # | Risk                                                                              | Impact   | Likelihood | Why it matters                                                                       | Primary mitigation                                                                                                  |
| -: | --------------------------------------------------------------------------------- | -------- | ---------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
|  1 | **Critical mass / cold-start adoption**                                           | Critical | High       | A pickup platform with no games/users feels “dead” and fails instantly               | **Invite-code gated rollout + seeded games + critical-mass metrics**                                                |
|  2 | **User safety & real-world liability**                                            | Critical | Medium     | In-person meetups can lead to injury/harassment/disputes                             | **Code of Conduct + report/block + moderation queue + enforcement actions + audit logs**                            |
|  3 | **Privacy/security incident (location + UGC + chat)**                             | Critical | Medium     | Leaks of personal/location/media create real harm + legal exposure                   | **Consent + retention limits + secure uploads + rate limiting + RBAC + incident register (admin-only)**             |
|  4 | **Scope creep / not shipping substantial engineering**                            | High     | High       | Too many features → unfinished MVP → weak demos → course failure risk                | **MVP scope lock (versioned) + strict iteration “Definition of Done” + kill list**                                   |
|  5 | **Concurrency & data integrity (overbooking / waitlist drift / race conditions)** | High     | Medium     | If joins aren’t concurrency-safe, the platform becomes unreliable and disputes spike | **DB-backed join/waitlist correctness + atomic transactions + constraints + CI concurrency regression test suite**  |

---

## 2) Risk #1 — Critical mass / cold-start adoption (and controlled scaling)

### What could go wrong
- Users open the app and see **no games** (or games too far away).
- Early users have a bad first experience and never return.
- A public launch **before quality/safety controls are proven** increases moderation risk and hurts retention.

### Impact / Likelihood
- **Impact:** Critical  
- **Likelihood:** High  

### Mitigation plan (what we will do)
**A) Invite-code gated rollout (closed beta)**
- Launch as a **closed beta** using **invite codes**.
- Keep growth intentionally limited until:
  - core flows are reliable (join/leave/waitlist),
  - safety/moderation controls exist and are usable,
  - early cohorts show acceptable activation/retention.

**B) Seeded games + starter organizers**
- Provide **seeded games** so new users don’t see an empty platform.
- Use seeded games to bootstrap new regions (campus, neighborhood) before broader rollout.

**C) Measure “critical mass health”**
- Track activation/supply/retention metrics to prove we’re overcoming cold-start and not guessing.

### How we’ll detect it (metrics)
- **Activation:** % of new users who join at least 1 game within 7 days  
- **Supply coverage:** games-per-user/week (cohort + region)  
- **Retention:** week-1 retention (returning users / active users)  
- **Cohort tracking:** invited cohorts vs non-invited (once invite gate is lifted)

### Contingency (if risk becomes real)
- Reduce geography to a single region (e.g., one campus).
- Increase seeding, reduce friction to host.
- Keep invite-gate on longer until metrics improve.

### Traceability (prove we acted)
**Stories added for this risk (see Section 7):**
- Growth: Invite-code gated signup (closed beta) — **P0**
- Growth: Seed starter games for new regions — **P1**
- Analytics: Critical-mass dashboard metrics (basic) — **P1**

**Wiki cross-links:**
- [Project Overview](Project-Overview)
- [Iteration & Release Notes](Iteration-&-Release-Notes)
- [Legal & Ethical Issues](Legal-&-Ethical-Issues)

**PR links (add when merged):**
- `PR: <link> Invite-code gated signup`
- `PR: <link> Seeded games script/tool`
- `PR: <link> Critical-mass metrics endpoint/export`

---

## 3) Risk #2 — User safety & real-world liability (meetups)

### What could go wrong
- Harassment, stalking, or unsafe meetups occur.
- Injuries happen and disputes escalate.
- Lack of enforcement tooling makes the platform unsafe and untrustworthy.

### Impact / Likelihood
- **Impact:** Critical  
- **Likelihood:** Medium  

### Mitigation plan (what we will do)
- Publish and enforce a **Code of Conduct**.
- Provide **reporting and blocking** across high-risk surfaces (profile, chat, game pages, media, ratings).
- Maintain a **moderation queue** with enforcement actions (warn/suspend/ban).
- Maintain **audit logs** for accountability and consistency.

### How we’ll detect it (metrics)
- Reports per active user (spikes = risk rising)
- Time-to-action on reports (internal SLA target)
- Repeat offender rate (same users repeatedly reported)
- Optional post-game “felt safe?” micro-feedback (if implemented)

### Traceability (prove we acted)
**Already created story (do not duplicate here):**
- **Report + moderation queue + enforcement + audit logs — P0** (already in backlog)

**Wiki cross-links:**
- [Diversity & Inclusion Statement](Diversity-&-Inclusion-Statement)
- [Legal & Ethical Issues](Legal-&-Ethical-Issues)
- [User Consent & EULA](User-Consent-&-EULA)
- [Code of Conduct](Code-of-Conduct)

**PR links (add when merged):**
- `PR: <link> Reporting flow`
- `PR: <link> Moderation queue`
- `PR: <link> Enforcement actions + audit logs`

---

## 4) Risk #3 — Privacy/security incident (location + UGC + chat)

### What could go wrong
- Unauthorized access to accounts, chats, or uploads.
- Location exposure increases stalking risk.
- Uploads include malicious files (unsafe content types).
- A breach occurs without a consistent incident response trail.

### Impact / Likelihood
- **Impact:** Critical  
- **Likelihood:** Medium  

### Mitigation plan (what we will do)
**Privacy-by-design**
- Meaningful **location consent** and stored preferences (don’t assume consent).
- **Account deactivation** (soft delete) + PII minimization where feasible.
- **Scheduled purge job** for expired media/chat/logs.

**Security controls**
- **RBAC** for admin/moderator endpoints (server-side enforced).
- **Rate limiting** on abuse-prone endpoints (login/report/chat).
- **Secure file upload validation** (size/type/MIME/header checks + controlled access).

**Incident readiness**
- Admin-only **confidentiality incident register** with export.

### How we’ll detect it (metrics)
- Rate-limit trigger counts (brute force / spam signals)
- Upload rejection counts (blocked MIME/header mismatches)
- Auth failures per IP/user
- Incident register entries + time-to-containment

### Traceability (prove we acted)
**These controls are already backed by stories committed in Legal/Ethical + EULA pages (no new stories required here):**
- Consent: Location permission disclosure + preference storage
- Email: Notification preferences and consent capture
- Privacy: Account deactivation (soft delete) + PII minimization
- Retention: Scheduled purge job for expired media/chat/logs
- Security/Privacy: Confidentiality incident register (admin-only)
- Security: RBAC for moderator/admin endpoints
- Security: Rate limiting on abuse-prone endpoints
- Security: Secure file upload validation (type/size)
- Email: Unsubscribe mechanism for optional emails
- Email: Template compliance (sender identity + contact info)
- UGC: Upload attestation (rights + consent checkbox)

**Wiki cross-links:**
- [Legal & Ethical Issues](Legal-&-Ethical-Issues)
- [User Consent & EULA](User-Consent-&-EULA)
- [Security](Security)
- [Testing Plan & CI](Testing-Plan-&-Continuous-Integration)

**PR links (add when merged):**
- `PR: <link> Location consent + preference enforcement`
- `PR: <link> Retention purge job`
- `PR: <link> RBAC + rate limiting + secure uploads`
- `PR: <link> Incident register`

---

## 5) Risk #4 — Scope creep / not shipping substantial engineering

### What could go wrong
- Too many features (maps, weather, real-time rooms, AI recaps, highlights, ratings, ELO, tournaments) → nothing finished.
- Incomplete flows → weak demos → 490 failure risk (requires “substantial engineering” each iteration).

### Impact / Likelihood
- **Impact:** High  
- **Likelihood:** High  

### Mitigation plan (what we will do)
- Maintain a hard MVP definition per iteration with strict “Definition of Done”.
- Maintain a “kill list” for anything that doesn’t unlock core value:
  - Core value = create game → discover → join/waitlist → coordinate → complete
- Every iteration must include:
  - measurable progress (features + tests + demo),
  - linked PRs/issues,
  - documented tradeoffs (what we cut and why).

### How we’ll detect it (metrics)
- % of committed stories completed per iteration (milestone burn-down)
- Test coverage growth for shipped features (or at minimum “tests added per core PR”)
- Cycle time (issue opened → merged)

### Traceability (prove we acted)
**Story added for this risk (see Section 7):**
- Process: MVP scope lock + out-of-scope list (versioned) — **P1**

**Wiki cross-links:**
- [Iteration & Release Notes](Iteration-&-Release-Notes)
- [Architecture](Overall-Architecture-and-Class-Diagrams)
- [Testing Plan & CI](Testing-Plan-&-Continuous-Integration)

**PR links (add when merged):**
- `PR: <link> Add scope lock page + PR template checkbox`

---

## 6) Risk #5 — Concurrency & data integrity (overbooking / waitlist drift / race conditions)

### What could go wrong
- Two users join at the same time → game becomes **over capacity**.
- Waitlist ordering becomes inconsistent (users “skip” the queue).
- Duplicate participation rows or drift between “events” and true state.
- Reliability collapses → disputes spike → users churn.

### Impact / Likelihood
- **Impact:** High  
- **Likelihood:** Medium  

### Mitigation plan (what we will do)
**A) Transactional joins**
- Join/waitlist operations must be **atomic** inside DB transactions:
  - capacity checks happen inside the transaction,
  - locks/constraints prevent race conditions.

**B) Constraints to prevent “impossible states”**
- Enforce **one participation per user per game** via DB constraints.
- Ensure join/leave endpoints are idempotent.

**C) Deterministic waitlist ordering**
- Waitlist ordering must be deterministic and stable.
- Promotion logic must be consistent and testable.

**D) CI regression protection**
- Add automated concurrency tests that fail on overbooking or inconsistent waitlist promotion.

### How we’ll detect it (metrics)
- Count of prevented overbook attempts (transaction rejects)
- Rate of join conflicts due to concurrency (should be predictable, not corrupting state)
- CI concurrency test pass rate on PRs touching participation logic

### Traceability (prove we acted)
**Stories added for this risk (see Section 7):**
- Core: Concurrency-safe join/leave with capacity + waitlist state machine — **P0**
- Testing: CI concurrency regression suite — **P1**

**Wiki cross-links:**
- [Architecture](Overall-Architecture-and-Class-Diagrams)
- [Testing Plan & CI](Testing-Plan-&-Continuous-Integration)

**PR links (add when merged):**
- `PR: <link> Concurrency-safe join/leave + DB constraints`
- `PR: <link> CI concurrency regression suite`

---

## 7) Stories to add (explicit engineering proof for the Risks page)

> These are the **new stories** we are adding specifically so the Risks page is backed by real engineering work.  
> Add these to GitHub Issues with the fields below, then link them back here once they have issue numbers.

---

### A) Critical mass / cold-start (Risk #1)

#### 1) Invite-code gated signup (Closed beta) — P0

**Title:** Growth: Invite-code gated signup (closed beta)  
**Story:** As the system, I want to restrict signups via invite codes so we can scale safely and avoid launching before quality and safety controls are proven.  
**Points:** 5  
**Priority/Value:** P0  
**Risk:** High  
**Labels:** Growth Release Safety  
**Acceptance Criteria:**
- Signup requires a valid invite code (feature-flag configurable on/off)
- Codes can be created/disabled (admin-only endpoint or seeded list for MVP)
- Rate limit invite-code attempts to prevent brute-force
- Basic telemetry: accepted invites count + failed attempts count
- Tests cover valid/invalid/disabled codes

#### 2) Seeded starter games / starter organizers — P1

**Title:** Growth: Seed starter games for new regions  
**Story:** As the team, we want a way to seed initial games so new users don’t see an empty platform.  
**Points:** 3  
**Priority/Value:** P1  
**Risk:** Medium  
**Labels:** Growth Discovery  
**Acceptance Criteria:**
- Admin tool/script can create seeded games tagged as seeded / internal
- Seeded games can be hidden/disabled later without deleting data
- Discovery can optionally filter seeded vs real games
- Tests validate seeded games don’t break filtering logic

#### 3) Critical-mass health metrics (activation/supply/retention) — P1

**Title:** Analytics: Critical-mass dashboard metrics (basic)  
**Story:** As the team, we want to measure activation and supply coverage so we can verify we’re overcoming cold-start.  
**Points:** 3  
**Priority/Value:** P1  
**Risk:** Medium  
**Labels:** Analytics Growth  
**Acceptance Criteria:**
- Metrics computed: activation (join within 7 days), games-per-user/week, week-1 retention
- Export via admin endpoint (CSV/JSON) or basic admin UI
- Metrics documented in Wiki + referenced in Release Notes
- Tests validate metric calculations on sample data

---

### B) Concurrency & data integrity (Risk #5)

#### 4) Concurrency-safe join/leave + waitlist correctness — P0

**Title:** Core: Concurrency-safe join/leave with capacity + waitlist state machine  
**Story:** As a user, I want join/leave and waitlist to be reliable even under simultaneous activity so games never overbook and queues stay correct.  
**Points:** 8  
**Priority/Value:** P0  
**Risk:** High  
**Labels:** Core Backend Integrity  
**Acceptance Criteria:**
- Join is atomic: never overbooks (even under parallel requests)
- Waitlist ordering is deterministic and preserved
- One participation per user per game enforced by DB constraints
- Join/leave endpoints are idempotent
- Tests simulate concurrent joins for the last slot and verify no overbooking + correct waitlist outcome

#### 5) CI concurrency regression suite — P1

**Title:** Testing: Concurrency regression suite for join/waitlist  
**Story:** As the team, we want automated concurrency tests in CI so race conditions don’t regress between iterations.  
**Points:** 5  
**Priority/Value:** P1  
**Risk:** Medium  
**Labels:** Testing CI Backend  
**Acceptance Criteria:**
- Parallel join attempts test (e.g., 20 concurrent requests for last slot)
- Fails if overbooking occurs or waitlist promotion is inconsistent
- Runs in CI for PRs touching participation/waitlist logic
- Documented in Testing Plan wiki

---

### C) Scope creep / “not shipping substantial engineering” (Risk #4)

#### 6) “MVP Scope Lock” config + README/Wiki — P1

**Title:** Process: MVP scope lock + out-of-scope list (versioned)  
**Story:** As the team, we want a single source of truth for MVP vs deferred features so scope doesn’t creep and graders can see what we intentionally didn’t build.  
**Points:** 1  
**Priority/Value:** P1  
**Risk:** Low  
**Labels:** Process Docs Release  
**Acceptance Criteria:**
- Add `docs/scope.md` (or Wiki page) with:
  - MVP “must ship” list
  - Deferred “not in MVP” list
  - Explicit “won’t do” list
- Link it from Wiki Home + README
- Add “Scope change log” section with dates (append-only bullets)
- PR template includes checkbox: “Scope impact reviewed”
- At least 1 PR references the scope page update (for traceability)

---

## 8) Evidence expectations (how to link Stories → PRs → Wiki)

When a mitigation is implemented, we update the relevant Risk section with:
- **Issue link:** `Issue #123 — <title>`
- **PR link:** `PR #456 — <summary>`
- **Test evidence:** mention key tests added (or CI job)
- **Release note:** link the release/demo if relevant

---

## References (paste-friendly)

```text
Québec Charter of human rights and freedoms (C-12):
https://legisquebec.gouv.qc.ca/en/showdoc/cs/c-12

Québec private-sector privacy law (P-39.1):
https://www.legisquebec.gouv.qc.ca/en/document/cs/p-39.1

CASL Act (Justice Laws Website):
https://laws-lois.justice.gc.ca/eng/acts/e-1.6/fulltext.html

WCAG 2.2:
https://www.w3.org/TR/WCAG22/

OWASP Top 10:
https://owasp.org/www-project-top-ten/
````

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

