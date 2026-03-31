# PlayLocal — Diversity & Inclusion Statement 

**Last updated:** 2025-12-22

> **Purpose:** PlayLocal exists to help people connect through sports. That only works if the platform is **safe, accessible, and welcoming** for users across different identities, backgrounds, languages, abilities, and skill levels.

> **Legal stance (locked):** The definitive legal agreements (Terms of Service, Privacy Policy, and Organizer Agreement) are locked and represent the project's official legal position. Those documents make clear PlayLocal is an academic, non-commercial project and include strong disclaimers and limits of liability. This DEI statement describes our operational and ethical commitments in support of inclusion; it is aspirational and is not intended to contradict the locked legal agreements.

---

## 1) Our DEI commitment 

### What we commit to

* Build PlayLocal so that **participation is equitable** across skill levels and backgrounds.
* Design the product to reduce exclusion caused by **harassment, inaccessible UI, unclear rules/expectations, and “gatekeeping” culture**.
* Maintain an enforceable **Code of Conduct**, plus reporting, blocking, and moderation workflows so users can participate without fear of discrimination or harassment.

### What we do not plan to do (policy intent)

* We do not plan to require users to disclose sensitive identity traits to use PlayLocal.
* We do not plan to use protected characteristics (e.g., race, religion, gender identity) as factors for matchmaking, team creation, discovery visibility, or any rating/reputation features.

---

## 2) Non-discrimination baseline (Québec context)

PlayLocal is built in Montréal and is designed with Québec human-rights expectations in mind.

### Protected grounds we respect

Québec’s Charter of human rights and freedoms recognizes a right to full and equal exercise of rights **without distinction, exclusion, or preference** based on protected grounds (including race, colour, sex, gender identity or expression, pregnancy, sexual orientation, civil status, age, religion, political convictions, language, ethnic or national origin, social condition, handicap, or means to palliate a handicap). ([Légis Québec][1])

### Harassment is explicitly prohibited

The Charter also states that no one may harass a person on the basis of any protected ground. ([Légis Québec][1])

### Our platform policy

* **No discriminatory event descriptions** (e.g., excluding people on protected grounds).
* **No harassment/hate speech** in chat, comments, profiles, or media captions.
* **No retaliation** against users who report safety or discrimination issues.

(Enforcement details live in the **Legal & Ethical Issues** page and the **Code of Conduct** page.)

---

## 3) Inclusive participation in pickup sports (skill level + belonging)

Pickup sports often exclude people indirectly (e.g., new players, people returning after injury, people without a friend group). We reduce these barriers by design.

### Game creation supports “expectation clarity”

Organizers can tag games with:

* **Casual / competitive**
* **Beginner-friendly**
* **Skill band** (e.g., “New / Intermediate / Advanced”)
* **Roles/positions needed** (so newcomers aren’t blamed for role confusion)


### Discovery avoids “elite-only by default”

Game discovery should highlight:

* Beginner-friendly games
* Games with clear expectations and respectful rules
* Games with open roles/positions (where relevant)

### Team formation supports inclusion (without identity-based filtering)

If team balancing or organizer-assigned teams are used, we aim to keep participation inclusive by:

* Relying on **sports-relevant inputs** (roles/positions, self-rated skill bands, game constraints) and **not** on protected attributes.
* Ensuring users can still find appropriate games through clear tags and filters (beginner-friendly, casual/competitive, intensity/contact level).

---

## 4) Accessibility: our minimum standard is “usable by everyone”

PlayLocal is a web-first experience and aims to be designed around recognized accessibility standards. WCAG 2.2 is the W3C web accessibility standard. ([W3C WCAG 2.2][2])

### Our target

* **WCAG 2.2 Level AA** for core user flows (auth, discovery, join/leave, chat, settings, reporting, media visibility controls). ([W3C WCAG 2.2][2])

### MVP accessibility checklist (engineering requirements)

**Perceivable**

* Text alternatives for meaningful icons and non-text UI elements.
* Clear typography and spacing; avoid information conveyed only by color. ([WCAG Quick Ref][3])

**Operable**

* Keyboard navigation for all core flows.
* Visible focus states; predictable tab order.
* Avoid interactions that require only one input method. ([WCAG Quick Ref][3])

**Understandable**

* Plain-language error messages and forms (no “silent failures”).
* Consistent navigation patterns and predictable UI behavior. ([WCAG Quick Ref][3])

**Robust**

* Semantic HTML and ARIA where needed so assistive technologies can interpret the interface correctly. ([WCAG Quick Ref][3])

### Accessibility for maps and location

Maps can be a barrier if the user cannot rely on visuals. We aim to ensure location features also work with:

* A readable text address/description
* A non-map list view of nearby games
* A directions link/button that does not require map interaction

---

## 5) Language, culture, and community norms

### Language inclusion

Montréal is multilingual. We aim to:

* Keep UI copy **simple and translatable**
* Avoid slang in critical flows (safety, reporting, consent, privacy)
* Plan for **English/French** UI support as the product matures (even if MVP starts in English, we aim to structure the UI for clean localization later)

### Cultural inclusion

Sports culture differs widely. We aim to design for respectful norms by:

* Encouraging organizers to describe expectations clearly (competitive intensity, contact level, equipment rules).
* Providing tools for communities to host safer spaces (invite-only events, approval gates, participant-only chats).

---

## 6) Safety and anti-harassment protections for underrepresented groups

The biggest barrier to inclusion in meetup platforms is **fear of harassment or unsafe situations**. Our inclusion plan depends on enforcing safety.

### Suggested platform features

* **Block:** instantly prevent contact/visibility between users (as defined by product design).
* **Report:** quick reporting flows from chat, profiles, games, and media.
* **Moderation:** documented actions (warn, suspend, ban), with audit logs for consistency and accountability.

### Code of Conduct (minimum rules)

* No hate speech, slurs, threats, stalking, sexual harassment, or bullying.
* No targeting people based on protected grounds. ([Légis Québec][1])
* No harassment based on protected grounds. ([Légis Québec][1])

### Systemic discrimination awareness

Discrimination can occur even without intent; organizations can create biased outcomes through policies and design choices. ([CDPDJ][4])
We treat DEI as a **product quality issue** (not just a policy statement), and we aim to improve flows that lead to exclusion.

---

## 7) Ratings, reputation, and “reliability” signals (bias risk controls)

Feedback features can improve quality but also enable exclusion (e.g., unfair ratings, coordinated downvoting, biased comments).

### Bias risks we acknowledge

* Ratings/comments can reflect prejudice rather than performance.
* “No-show” or reliability flags may disproportionately affect people with unstable schedules or transit barriers.
* Public reputation systems can create shame and discourage participation.

### Controls we aim to implement (operational goals)

* **Context-only feedback:** ratings/comments are tied to a specific game context (not general public reviews).
* **Anti-pile-on rules:** rate limiting and one-rating-per-game constraints.
* **Abuse reporting** on ratings/comments with moderation action.
* **No public shaming:** avoid displaying harsh reputation labels publicly; focus on private signals and organizer tools.
* **Transparency for reliability signals:** if we compute reliability signals, we aim to show users what inputs contributed (e.g., confirmed → checked-in → attended vs late-cancel/no-show).

---

## 8) Inclusion for disability and different physical abilities (sports-specific)

Not all users want (or can) participate in the same physical intensity.

### How we support this in product design

* Game fields/tags for intensity/contact level and accessibility notes (e.g., “low-contact”, “walk/jog pace”, “adaptive-friendly”).
* Clear skill bands + role needs so users can self-select appropriate games.
* Encourage organizers to describe accessibility constraints (terrain, stairs, indoor/outdoor, washroom access) as part of game creation.

---

## 9) Measurement, feedback loops, and continuous improvement

Because we avoid collecting sensitive identity fields inside the product, we aim to evaluate inclusion using (aspirational):

* **User experience signals** (drop-off after joining first game, repeat participation, churn after negative experiences)
* **Safety signals** (report volume, repeat offenders, time-to-action on reports)



### Governance

* A rotating “DEI owner” role per iteration to:

  * review new features for exclusion risks
  * ensure accessibility checks are performed
  * ensure moderation workflows exist for new UGC surfaces

---

## 10) Statement ownership and review cadence

This page is updated at least once per iteration, especially when introducing:

* new UGC surfaces (new comment types, new media flows)
* new reporting/moderation capabilities
* changes to ratings/reputation/reliability signals
* localization/i18n expansion
* new discovery filters and game setup fields (beginner tags, intensity/contact level, accessibility notes)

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

## References

```text
[1] Québec Charter of human rights and freedoms (official text): https://legisquebec.gouv.qc.ca/en/showdoc/cs/c-12
[2] WCAG 2.2 (W3C standard): https://www.w3.org/TR/WCAG22/
[3] WCAG 2.2 Quick Reference: https://www.w3.org/WAI/WCAG22/quickref/
[4] CDPDJ — Discrimination + systemic discrimination explanation: https://www.cdpdj.qc.ca/en/your-obligations/prohibited-practices/discrimination
```
