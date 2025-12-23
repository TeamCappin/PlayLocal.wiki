# PlayLocal — User Consent & EULA

**Last updated:** 2025-12-23  
---

## 0) Quick summary (what you’re agreeing to)

By creating an account or using PlayLocal, you agree that:

- PlayLocal helps people organize real-world pickup sports. **You participate at your own risk.**
- You control key preferences (e.g., **location usage** and **email reminders**).  
- You must follow the **Code of Conduct** and not harass, discriminate, or upload illegal/infringing content.
- We may **suspend or ban** accounts for safety, abuse, or policy violations.
- We use reasonable security controls, but no system is perfect.
- We keep data only as long as needed and run **scheduled purge jobs** for time-limited data.

> If you do not agree, do not use PlayLocal.

---

# Part A — User Consent Policy (what you control)

## 1) Definitions (plain language)

- **“PlayLocal”, “we”, “us”**: the PlayLocal student team operating this capstone project.
- **“Service”**: the PlayLocal website/app, APIs, and related features.
- **“Personal information”**: information about an identifiable person (e.g., email, location when linked to you).
- **“UGC / User Content”**: content you upload or post (text, photos, videos, comments).
- **“Game”**: an event created in the Service to organize a sports meetup.
- **“Organizer/Host”**: the user who created or manages a Game.

---

## 2) What data we collect (MVP scope)

### 2.1 Account & identity
- Email address
- Username/display name
- Authentication data (e.g., password hash or OAuth identity)
- Account status flags (active/deactivated/suspended/banned)

### 2.2 Sports profile & preferences
- Sports, roles/positions, self-rated skill band/level, play style
- Availability windows (if provided)
- Optional custom fields (if you add them)

### 2.3 Game participation & activity
- Games you create/join/leave
- Waitlist / attendance / check-in style events (if enabled)
- Basic audit events needed to prevent abuse and resolve disputes (e.g., moderation actions)

### 2.4 Communication
- Game room chat messages and organizer announcements (if chat exists in MVP)

### 2.5 Uploads and post-game artifacts
- Photos/videos you upload, plus minimal metadata (uploader, linked game, timestamp)
- Optional “game recap” data (stats, summaries) if the feature is enabled

### 2.6 Email preferences & logs
- Notification preferences (e.g., reminders on/off)
- Records of preference changes (timestamp)

### 2.7 Security & incident tracking
- Security logs needed to defend the service (rate limiting counters, suspicious activity signals)
- Confidentiality incident register entries (admin-only)

---

## 3) Location consent (your choice + your control)

PlayLocal can use location to help you discover nearby Games and show directions.

### 3.1 Before using location
We will show an **in-app explanation** before the Service uses your location features.

### 3.2 Your location options (initial draft)
We will provide at least these options (exact UI wording may evolve):

- **Enable location-based discovery**
  - You may choose a **discovery radius** (e.g., 1km / 5km / 10km / custom)
- **Approximate-only mode (if applicable)**
  - Use coarse location (e.g., neighborhood/area) rather than precise coordinates
- **Disable location-based discovery**
  - You can still browse using filters (sport, time, tags, etc.)

### 3.3 Consent withdrawal
You can change your location preference at any time in settings (or equivalent). When disabled, PlayLocal stops using your device location for discovery.

> Note: Some features may be less useful without location (e.g., “near me”), but the Service should still remain usable.

---

## 4) Email consent (your choice + unsubscribe)

PlayLocal may send emails for:
- **Transactional** reasons (account verification, password reset, security alerts)
- **Optional** reasons (game reminders, non-essential updates) if you opt in

### 4.1 Your controls
- A preference center will allow you to toggle reminder emails.
- Optional emails include an **unsubscribe link**.

### 4.2 Unsubscribe behavior
- Unsubscribing updates your preferences promptly.
- Unsubscribe applies to **optional emails** (non-essential).
- Transactional/security emails may still be sent when required for account integrity and safety.

---

## 5) Upload consent (photos/videos + rights reminder)

When you upload content, you confirm:
- You have the right to upload and share it, and
- You have necessary consent from people shown (especially for private moments)

We will show an **upload attestation checkbox** (first upload or every upload) and log acceptance.

---

## 6) AI-generated recap consent (if enabled)

If PlayLocal generates a “game recap” using an AI summarizer:
- It may be optional and/or configurable.
- It uses game-provided data (e.g., stats or organizer-entered notes).
- It may be inaccurate or incomplete.

**You agree not to rely on AI output as factual.** You can report or request removal of inappropriate recap content via reporting tools.

---

## 7) Data retention (initial windows + “why”)

We keep data only as long as needed for the Service to function, to keep users safe, and to meet reasonable audit needs.

### 7.1 Proposed retention windows (draft)
These are initial targets and may be adjusted as the MVP evolves:

| Data type | Default retention (draft) | Why we keep it |
|---|---:|---|
| Account profile data (active users) | While account is active | Provide the Service |
| Deactivated account PII | Minimized/anonymized promptly after deactivation (where feasible) | Privacy-by-design while preserving audit integrity |
| Game records (basic metadata) | 24 months | History, disputes, organizer reference |
| Chat messages | 180 days | Coordination + moderation context |
| Uploads (raw media) | 90 days (unless user deletes sooner) | Reduce privacy + storage risk |
| Moderation & audit logs | 24 months | Repeat offender handling + accountability |
| Incident register records | 24 months (or longer if needed) | Track and improve incident response |
| Email preference change logs | 24 months | Consent/accountability |

### 7.2 Automated deletion
We will implement a **scheduled purge job** that deletes or archives data past retention windows and produces run logs/metrics.

---

## 8) Your choices and rights (MVP direction)

You can:
- Change location and email preferences
- Deactivate your account (soft delete)
- Stop using the Service at any time

Deactivation means:
- Your profile becomes non-visible
- You can’t log in or interact
- We minimize/anonymize PII where feasible while preserving audit integrity

---

# Part B — End User License Agreement (EULA)

## 9) Eligibility

You must be at least **13 years old** to use PlayLocal. If you are under the age of majority where you live, you must have permission from a parent/guardian to use the Service.

---

## 10) License to use the Service

We grant you a limited, revocable, non-exclusive, non-transferable license to use PlayLocal for personal, non-commercial use (unless we explicitly allow otherwise).

We may revoke this license if you violate these terms or the Code of Conduct.

---

## 11) Community rules (acceptable use)

You agree that you will not:

- Harass, threaten, stalk, bully, or discriminate against others
- Post hate speech, slurs, or targeted abuse
- Share private information about others (doxxing)
- Upload illegal, infringing, or non-consensual content
- Impersonate others or misrepresent your identity in a harmful way
- Attempt to hack, scrape, reverse engineer, or disrupt the Service
- Use automated scripts to spam, brute-force login, or flood chat/report systems
- Use PlayLocal to organize unlawful activity

We may remove content and/or restrict accounts that violate these rules.

---

## 12) Safety, sports risk, and “real-world meetup” disclaimer

PlayLocal helps people meet to play sports. **Sports and meetups carry inherent risk.** You are solely responsible for:

- your own health and fitness decisions,
- your safety while traveling to/from a game,
- your behavior and decisions during real-world events.

PlayLocal does not:
- perform identity verification by default,
- guarantee the conduct of participants,
- guarantee that any meetup is safe, supervised, or appropriate for you.

If you feel unsafe, leave the situation and contact local emergency services.

---

## 13) User Content (ownership, responsibilities, and our limited license)

### 13.1 Your ownership
You keep ownership of content you create or upload.

### 13.2 License you grant to PlayLocal
To operate the Service, you grant PlayLocal a limited worldwide, non-exclusive, royalty-free license to:
- host, store, reproduce, and display your content,
- distribute it to audiences you select through the Service (e.g., participants/friends/public),
- format/resize/compress it for performance and safety.

This license exists only for running the Service and ends when your content is deleted, except:
- we may retain limited copies when required for moderation, disputes, or legal/safety reasons (e.g., content under active report review).

### 13.3 Content removal
We can remove or restrict content that violates rules or creates safety/legal risk.

---

## 14) Intellectual property (Service code vs open-source repo)

- The PlayLocal Service includes software, UI, and content that is owned by the team or licensors.
- The **GitHub repository license** (e.g., MIT) governs reuse of the code in that repo.
- This EULA governs your use of the **running Service** and the in-app experience.

---

## 15) Moderation, enforcement, and account actions

We may take enforcement actions to protect users and the platform, including:
- warnings,
- temporary suspensions,
- permanent bans,
- content takedowns,
- limiting features (e.g., chat, uploads) for safety.

We aim for consistent enforcement and maintain moderation/audit logs.

---

## 16) Security and availability

We will implement reasonable safeguards (RBAC for admin/moderation endpoints, rate limiting, secure upload validation). However:
- no system is perfectly secure,
- we do not guarantee uninterrupted availability,
- we may perform maintenance, updates, and fixes that temporarily affect access.

---

## 17) Disclaimers

To the fullest extent permitted by applicable law, PlayLocal is provided **“as is”** and **“as available”** without warranties of any kind, including fitness for a particular purpose, accuracy, or reliability.

Examples:
- We do not guarantee that team assignments will feel fair to every user.
- We do not guarantee that AI-generated recaps are accurate.

---

## 18) Limitation of liability

To the fullest extent permitted by law, PlayLocal and the student team will not be liable for:
- injuries, damages, or losses arising from participation in sports or meetups,
- user-to-user disputes or conduct,
- lost data, service outages, or security incidents beyond our reasonable control.

This limitation applies even if we have been advised that such damages are possible.

---

## 19) Indemnity

If you violate these terms or the Code of Conduct and your actions cause claims or harm, you agree to indemnify and hold the PlayLocal team harmless to the extent permitted by law.

---

## 20) Changes to this document

We may update this document as the project evolves. If changes are significant, we will:
- update the “Last updated” date, and
- post the updated version in the Wiki (and/or in-app notice if implemented).

Continued use after changes means you accept the updated terms.

---

## 21) Governing law

This document is governed by the laws applicable in Québec, Canada (subject to mandatory consumer/privacy protections that may apply).

---

## 22) Contact

For questions or concerns:
- Use the project’s GitHub Issues page (recommended for the capstone), or
- Use a contact method listed in the repository README (if added later).

For urgent real-world safety concerns, contact local emergency services.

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

---

## References (paste-friendly)

```text
Québec Charter of human rights and freedoms (C-12):
https://legisquebec.gouv.qc.ca/en/showdoc/cs/c-12

Québec private-sector privacy law (P-39.1):
https://www.legisquebec.gouv.qc.ca/en/document/cs/p-39.1

CASL guidance (CRTC) + consent overview (ISED):
https://crtc.gc.ca/eng/com500/faq500.htm
https://ised-isde.canada.ca/site/canada-anti-spam-legislation/en/getting-consent-send-email

PIPEDA breach reporting guidance (OPC):
https://www.priv.gc.ca/en/privacy-topics/business-privacy/breaches-and-safeguards/privacy-breaches-at-your-business/gd_pb_201810/
