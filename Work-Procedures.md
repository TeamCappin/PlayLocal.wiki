# Team Work Procedures (Updated 2025-11-23)

**Last updated:** 2026-03-22

## Quick Start for Developers

1.  **Check your Assignments:** [here](https://github.com/TeamCappin/PlayLocal/issues?q=is%3Aissue%20state%3Aopen%20assignee%3A%40me)
    *   *Note:* You do not assign yourself. Team Leads assign User Stories.
2.  **Create a Branch:**
    *   Go to your assigned Issue (User Story).
    *   Click **"Create a branch"** (Right sidebar).
    *   *Checkout:* Use GitHub Desktop or IDE. **Never use CLI to create branches.**
3.  **Code & Commit:**
    *   Use Copilot for commit messages if needed.
    *   Write/Update unit tests.
4.  **Rebase (Mandatory):**
    *   Run the rebase commands (see below) before PR.
5.  **Open Pull Request:**
    *   Target `dev`.
    *   Link the issue (`fixes #123`).
    *   Fill out the mandatory Risk/Requirement sections.


## Detailed Procedures

### 1. Task Assignment & Management
*   **Assignment:** Team Leads create and assign User Stories (US) via the GitHub Projects board.
*   **Estimation:** 1 Story Point ≈ 1 day of student work. Leads validate capacity with developers before assignment.
*   **Execution:** Once a US is assigned to you, it is your responsibility to move it to `In Progress` and see it through to completion.
    *   *Note:* While sub-tasks exist, we focus primarily on the User Story level to keep things simple.
    *   *Attribution:* This workflow was inspired by recommendations from a release manager at Sunlife.

### 2. Git Standards

#### Branching Strategy
*   **`release`**: Production only. No direct commits.
*   **`dev`**: Main integration branch. All PRs target this.
*   **Feature Branches**: Created strictly from the GitHub Issue UI (ensures traceability).

#### The Rebase Rule
**Do not use `git merge` to update your branch.** You must rebase from `dev` to ensure a clean history.
*Attribution:* This procedure is adapted from the [Linux Kernel project submission guidelines](https://www.kernel.org/doc/html/v4.17/process/submitting-patches.html).

**Run this before opening your PR:**
```bash
git fetch origin
git rebase origin/dev
git push --force-with-lease
```

### 3. Pull Request (PR) Protocols

#### Naming & Linking
*   **Title:** `US-[ID]: [Description]` (e.g., `US-123: Implement Auth`).
*   **Link:** Description must contain `fixes #[IssueID]` to auto-close the ticket.

#### Compliance & Audit (Mandatory)
To ensure we meet course requirements for traceability:
1.  **Requirements Reference:** You must list the `REQ-ID` (from [Requirements doc](Project-Requirements)) your code addresses using format `REQ-F-number` or `REQ-N-number`.
2.  **Risk Mitigation:** You must cite the Risk ID from [Risk Ledger](Risks-(Top-5)---Mitigation---Links) using format `RISK-number` and explain how you mitigated it (or why you accepted it).
*The PR template will enforce this. Do not delete these sections.*

#### Review
*   Requires **2** approvals.
*   Team Leads conduct the final merge.


## 4. Team Roles & Structure

*   **Team Leads (4):** Responsible for Sprint Planning, creating User Stories, assigning work to developers, and managing the board.
*   **QA Team (2):** Responsible for Unit Tests validation and Code Quality reports.
*   **Dev Teams (Scraping & Parsing):** Responsible for executing assigned User Stories.


## Changelog
- **2025-11-23:** Added Requirements and Risk Management procedures to ensure traceability.
- **2025-11-10:** Merged `Git-Rules.md`.
- **2025-09-23:** Initial version.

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