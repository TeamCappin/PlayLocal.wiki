# PlayLocal — Legal & Ethical

**Last updated:** 2026-03-22  
---

> Note: authoritative legal agreements (Terms of Service, Privacy Policy, Organizer Agreement) are locked and remain the definitive legal stance for PlayLocal. Those agreements state PlayLocal is an academic, non-commercial student project and include explicit disclaimers and limits of liability. This page provides operational and ethical guidance for the team and community and is not intended to contradict the locked legal agreements; it is intended to be practical and aspirational rather than creating new legal obligations.


## 1) Executive summary (what could go wrong + how we prevent it)

PlayLocal is a location-based platform for organizing local pickup sports and events. Because it involves **real-world meetups**, **location features**, **email notifications**, and **user-generated content (UGC)**, our highest-risk legal/ethical areas are:

- **Safety & liability:** in-person meetups can lead to injury, unsafe interactions, and disputes.
- **Privacy & consent:** location and account data should be handled with meaningful user consent and clear purpose.
- **Security:** unauthorized access to accounts, chats, and uploads can cause real harm.
- **Harassment/discrimination:** the platform should not enable targeting or exclusion; we should provide reporting channels and reasonable moderation guidance.
- **Email compliance:** notification emails should respect user preferences and unsubscribe requirements where applicable.
- **IP & copyright:** we need a clear repository license and controls to reduce non-consensual or infringing media uploads.
- **Environmental & economic impacts:** storage/compute footprint and any disruption to existing coordination practices.

This page is paired with:
- **Diversity & Inclusion Statement** (separate Wiki page)
- **Code of Conduct** (separate Wiki page)
- **Security** and **Testing Plan** pages (separate Wiki pages)
- **User Consent & EULA** (planned later)

### 1.1 Traceability mapping (authoritative IDs)

- Primary requirement source: [Project-Requirements](Project-Requirements)
- Primary risk source: [Risks (Top 5) + Mitigation + Links](Risk-and-Mitigation)

Legal-critical risk links:
- Safety and harassment controls -> [RISK-2](Risk-and-Mitigation#risk-2)
- Privacy, consent, security, email, and UGC controls -> [RISK-3](Risk-and-Mitigation#risk-3)
- Scope and delivery discipline context -> [RISK-4](Risk-and-Mitigation#risk-4)

Primary engineering requirements linked from this page:
- [REQ-F-1](Project-Requirements#req-f-1), [REQ-F-7](Project-Requirements#req-f-7), [REQ-F-8](Project-Requirements#req-f-8), [REQ-F-9](Project-Requirements#req-f-9), [REQ-F-10](Project-Requirements#req-f-10), [REQ-F-11](Project-Requirements#req-f-11), [REQ-F-12](Project-Requirements#req-f-12)
- [REQ-N-1](Project-Requirements#req-n-1), [REQ-N-2](Project-Requirements#req-n-2), [REQ-N-3](Project-Requirements#req-n-3)

---

## 2) Legal context (high-level, Montréal/Québec baseline)

We are building in Montréal (Québec, Canada). Our design assumptions reflect common expectations from:
- **Québec human-rights principles** (anti-discrimination and anti-harassment)
- **Québec private-sector privacy obligations** (privacy-by-default; incident handling)
- **Canadian privacy expectations** (security safeguards; breach handling principles)
- **Canadian anti-spam requirements** (consent, identification, unsubscribe)
- **Third-party provider terms** (e.g., Maps/Directions, email provider)

We do not claim full legal compliance without legal counsel; instead, we commit to conservative controls and transparent documentation.

---

## 3) Safety & liability (real-world meetups)

**Related links:** [RISK-2](Risk-and-Mitigation#risk-2); [REQ-F-3](Project-Requirements#req-f-3), [REQ-F-5](Project-Requirements#req-f-5), [REQ-F-8](Project-Requirements#req-f-8), [REQ-F-9](Project-Requirements#req-f-9), [REQ-F-10](Project-Requirements#req-f-10), [REQ-N-1](Project-Requirements#req-n-1)

### 3.1 Core safety risks
Because PlayLocal coordinates real-world meetups, key risks include:
- physical injuries while playing sports,
- unsafe meetups or harassment,
- disputes (no-shows, aggressive behavior, miscommunication),
- misuse of the platform to target specific people.

### 3.2 Our safety approach
We treat safety as a product requirement:
- publish and enforce a **Code of Conduct**,
- provide **blocking and reporting** tools across the app,
- support **moderation workflows** with documented enforcement actions,
- maintain **audit logs** to ensure enforcement is consistent and reviewable.

> Note: the concrete safety and moderation tooling is tracked as engineering work under the Safety/Moderation issues (already defined in the DEI backlog).

---

## 4) Anti-discrimination and harassment (legal + ethical)

**Related links:** [RISK-2](Risk-and-Mitigation#risk-2); [REQ-F-8](Project-Requirements#req-f-8), [REQ-F-9](Project-Requirements#req-f-9), [REQ-F-10](Project-Requirements#req-f-10), [REQ-N-1](Project-Requirements#req-n-1), [REQ-N-3](Project-Requirements#req-n-3)

### 4.1 Baseline principles
PlayLocal is intended to be welcoming across protected grounds (e.g., race, religion, sex, gender identity/expression, disability, language, etc.). Discriminatory harassment is unacceptable.

### 4.2 Platform rules we aim to enforce (operational intent)
- No discriminatory or exclusionary event descriptions based on protected grounds.
- No harassment/hate speech in chat, profiles, comments, media captions, or feedback.
- No retaliation against reporters.
- Consistent moderation backed by logging/auditing.

### 4.3 Why this is an ethical obligation
Even without malicious intent, platforms can enable gatekeeping or targeted exclusion. We treat this as a **quality and safety requirement**, not “optional policy.”

---

## 5) Privacy-by-design (consent, retention, deactivation, incidents)

**Related links:** [RISK-3](Risk-and-Mitigation#risk-3); [REQ-F-1](Project-Requirements#req-f-1), [REQ-F-11](Project-Requirements#req-f-11), [REQ-F-12](Project-Requirements#req-f-12), [REQ-N-1](Project-Requirements#req-n-1), [REQ-N-2](Project-Requirements#req-n-2), [REQ-N-3](Project-Requirements#req-n-3)

### 5.1 Data categories (MVP)
We aim to minimize personal data and avoid collecting sensitive identity traits.

**Account**
- email, username/display name
- authentication info (hashed password or OAuth identity)
- account status (active/suspended/banned/deactivated)

**Sport profile**
- sports, roles/positions, self-rated level, play style, availability windows
- optional custom fields (user-controlled)

**Game & participation**
- game time, location input used for discovery/logistics, capacity/constraints
- join/leave events, waitlist state changes, check-in/attendance events

**Communication**
- game room chat messages, organizer announcements

**UGC uploads**
- photos/videos and the minimal metadata typically needed to attach them to a game context

**Operational & security**
- moderation/audit logs
- incident register entries (see below)

### 5.2 Consent: location usage should be meaningful (engineering-backed)
We aim to provide an in-app explanation before using location features and store user preferences, so consent is not a hidden assumption.

**Aspirational engineering control (goal; non-contractual):**
- **Consent: Location permission disclosure + preference storage**
  - explain location use before enabling location features,
  - allow a discovery radius / approximate-only mode (if applicable),
  - store and enforce preferences via APIs,
  - allow disabling location-based discovery while still browsing by filters.

### 5.3 Account deactivation & PII minimization (engineering-backed)
Ethically, users must be able to leave the platform without their account continuing to expose them.

**Aspirational engineering control (goal; non-contractual):**
- **Privacy: Account deactivation (soft delete) + PII minimization**
  - provide a deactivate endpoint,
  - block deactivated users from login and interactions,
  - make the profile non-visible,
  - minimize/anonymize PII where feasible while preserving audit integrity,
  - test that deactivated users cannot access the platform.

### 5.4 Retention limits and scheduled deletion (engineering-backed)
We limit retention to reduce privacy risk, storage cost, and environmental footprint.

**Aspirational engineering control (goal; non-contractual):**
- **Retention: Scheduled purge job for expired media/chat/logs**
  - configurable retention durations (env/config),
  - scheduled job deletes or archives eligible records,
  - job produces run logs/metrics (counts deleted),
  - tests validate retention rules.

> Exact retention windows will be defined in the future **User Consent & EULA** page and implemented via configuration.

### 5.5 Confidentiality incident handling (engineering-backed)
Privacy/security incidents can happen even with good controls. We aim to track incidents consistently.

**Aspirational engineering control (goal; non-contractual):**
- **Security/Privacy: Confidentiality incident register (admin-only)**
  - incident entity/table exists (date, description, affected systems, severity, actions taken),
  - admin-only UI/API to create/update incidents,
  - immutable history or append-only notes recommended,
  - export capability (CSV/JSON) for reporting.

---

## 6) Security controls (ethical requirement to protect users)

**Related links:** [RISK-3](Risk-and-Mitigation#risk-3); [REQ-F-10](Project-Requirements#req-f-10), [REQ-N-1](Project-Requirements#req-n-1), [REQ-N-2](Project-Requirements#req-n-2), [REQ-N-3](Project-Requirements#req-n-3)

**Risk:** unauthorized access to accounts, location-related features, chats, and uploads can cause real harm.  
**Ethical duty:** secure the system proportional to the sensitivity of the data and real-world risk.

### 6.1 Role-based access control (engineering-backed)
Moderation/admin capabilities should be appropriately protected.

**Aspirational engineering control (goal; non-contractual):**
- **Security: Role-based access control for moderator/admin endpoints**
  - roles defined (user/moderator/admin),
  - privileged endpoints require correct role,
  - tests confirm unauthorized access returns 403,
  - audit log records privileged actions.

### 6.2 Rate limiting (engineering-backed)
We reduce abuse risk (brute force, report spam, chat spam).

**Aspirational engineering control (goal; non-contractual):**
- **Security: Rate limiting on abuse-prone endpoints**
  - rate limits for login attempts, reporting, chat posting (thresholds configurable),
  - clear error response when limited,
  - tests validate limits are enforced.

### 6.3 Secure file upload validation (engineering-backed)
Uploads are high-risk surfaces.

**Aspirational engineering control (goal; non-contractual):**
- **Security: Secure file upload validation (type/size)**
  - enforce max file size and allowed MIME types/extensions,
  - reject mismatched MIME/header files,
  - store uploads with randomized filenames/paths,
  - access controlled via signed URLs or authenticated endpoints,
  - tests cover rejection cases.

---

## 7) Email notifications (consent, unsubscribe, compliance)

**Related links:** [RISK-3](Risk-and-Mitigation#risk-3); [REQ-F-7](Project-Requirements#req-f-7), [REQ-F-12](Project-Requirements#req-f-12), [REQ-N-2](Project-Requirements#req-n-2)

PlayLocal may send:
- transactional emails (verification, password reset),
- optional operational emails (game reminders, updates) based on user preferences.

### 7.1 Preferences and consent capture (engineering-backed)
Users should be able to control what they receive.

**Aspirational engineering control (goal; non-contractual):**
- **Email: Notification preferences and consent capture**
  - preference center exists (at least reminders on/off),
  - preferences stored and enforced (no reminder emails when off),
  - transactional vs optional emails separated in logic,
  - audit record of preference changes exists (timestamp).

### 7.2 Unsubscribe mechanism (engineering-backed)
Users should be able to stop non-essential emails.

**Aspirational engineering control (goal; non-contractual):**
- **Email: Unsubscribe mechanism for optional emails**
  - unsubscribe link included in optional emails,
  - clicking unsubscribe updates preferences immediately,
  - system respects unsubscribe for future optional emails,
  - timestamp of unsubscribe action is logged.

### 7.3 Template compliance (engineering-backed)
We keep templates transparent and avoid leaking sensitive details.

**Committed engineering control (story):**
- **Email: Template compliance (sender identity + contact info)**
  - templates include product identity + reason for email,
  - include link to preferences/unsubscribe where appropriate,
  - do not include sensitive content (e.g., avoid exact address details if not necessary).

---

## 8) Third-party services (terms compliance)

PlayLocal may integrate with third-party services (e.g., Maps/Directions, email provider). Our commitments:
- use APIs as intended,
- do not store or repurpose third-party outputs in prohibited ways,
- secure keys/secrets (never in the repo),
- document third-party processors and data flows (expanded later in User Consent & EULA).

> We aim to keep third-party compliance documented as we finalize providers and implementation details.

---

## 9) Intellectual property (IP), licensing, and user content rights

**Related links:** [RISK-3](Risk-and-Mitigation#risk-3); [REQ-F-10](Project-Requirements#req-f-10), [REQ-N-1](Project-Requirements#req-n-1), [REQ-N-2](Project-Requirements#req-n-2)

### 9.1 Repository license (engineering-backed)
A clear license sets expectations around IP ownership and liability.

**Committed engineering control (story):**
- **Legal: Add MIT License file and repo headers**
  - LICENSE file exists (MIT unless team chooses otherwise),
  - README references the license,
  - (optional) copyright header policy.

-### 9.2 Upload attestation: reduce accidental harm (engineering-backed)
Users should be reminded not to upload infringing or non-consensual content.

**Aspirational engineering control (goal; non-contractual):**
- **UGC: Upload attestation (rights + consent checkbox)**
  - before upload (or first time), user sees short attestation checkbox,
  - upload blocked unless acknowledged (or recorded once per user),
  - acceptance is logged.

### 9.3 Handling harmful/infringing content
We aim to support reporting and moderation-based takedown decisions via our safety/moderation workflow (tracked in the DEI/Safety backlog).

---

## 10) Research ethics (MVP user testing)

When we conduct interviews, surveys, or usability testing:
- we aim to obtain informed consent,
- collect only necessary data,
- avoid collecting sensitive personal attributes unless strictly needed (and only with clear consent),
- anonymize notes where feasible,
- allow participants to withdraw.

---

## 11) Environmental impact

Even small web apps have environmental impact via compute, storage, and bandwidth. We reduce footprint by:
- enforcing retention limits with scheduled purge jobs,
- restricting file sizes/types and rejecting unnecessary uploads,
- monitoring storage growth and avoiding “store forever” defaults,
- right-sizing infrastructure for the MVP.

---

## 12) Economic impact and job disruption

**Potential positive impact**
- reduces friction to organize pickup sports,
- helps communities form consistent activity habits,
- reduces manual coordination burden (chats/spreadsheets/threads).

**Potential disruption**
- minor reduction in reliance on informal coordinators or existing tools for small groups.
- unlikely to cause meaningful job displacement at MVP scale.

---

## 13) Concrete engineering commitments (traceability)

This page is backed by tracked issues and implementation work. The **only Legal/Ethical-specific stories committed here** are:

1. Consent: Location permission disclosure + preference storage  
2. Email: Notification preferences and consent capture  
3. Privacy: Account deactivation (soft delete) + PII minimization  
4. Retention: Scheduled purge job for expired media/chat/logs  
5. Security/Privacy: Confidentiality incident register (admin-only)  
6. Security: Role-based access control for moderator/admin endpoints  
7. Security: Rate limiting on abuse-prone endpoints  
8. Security: Secure file upload validation (type/size)  
9. Email: Unsubscribe mechanism for optional emails  
10. Email: Template compliance (sender identity + contact info)  
11. Legal: Add MIT License file and repo headers  
12. UGC: Upload attestation (rights + consent checkbox)

Safety/moderation engineering (block/report/mod queue/enforcement/audit logging) is tracked separately under the DEI/Safety backlog and is referenced by this page.

---

## 14) Open questions / deferred items (tracked, not hidden)

These items are intentionally deferred and will be documented later:
- Full **User Consent & EULA** page (detailed consent language, retention windows, disclaimers, user rights).
- Full privacy policy language (if the project evolves beyond course scope).
- Formal legal review (not in course scope).
- Advanced safety measures (verification, deeper trust systems) — only if product direction requires it.

---

## References (paste-friendly)

```text
Québec Charter of human rights and freedoms (C-12):
https://legisquebec.gouv.qc.ca/en/showdoc/cs/c-12

Québec private-sector privacy law (P-39.1):
https://www.legisquebec.gouv.qc.ca/en/document/cs/p-39.1

PIPEDA breach guidance (OPC):
https://www.priv.gc.ca/en/privacy-topics/business-privacy/breaches-and-safeguards/privacy-breaches-at-your-business/gd_pb_201810/

CASL Act (Justice Laws Website):
https://laws-lois.justice.gc.ca/eng/acts/e-1.6/fulltext.html

CASL consent overview (ISED):
https://ised-isde.canada.ca/site/canada-anti-spam-legislation/en/getting-consent-send-email

Email provider policies (example: SendGrid):
https://support.sendgrid.com/hc/en-us/articles/4404315959835-Email-Opt-in-and-Opt-out-Requirements
https://www.twilio.com/en-us/legal/service-country-specific-terms/email

MIT License (OSI):
https://opensource.org/license/mit
```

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
