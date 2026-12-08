# CloudGuard: Making Security Alert Triage Fast & Easy to Understand

**Author:** Sriya Panigrahi  
**Assignment:** Product Management Trainee — Option [2] Alert Triage Workflow  
**Interactive Prototype (with Design Notes):** [Open Live Prototype](https://sriyapanigrahi78.github.io/alert-triage-workflow/)

> *Note for Reviewers: Yellow design notes are visible at the top of each screen in the live prototype to explain the product reasoning behind every layout decision.*

---

## 1. The Problem & Who We Are Building For

### What Is Broken Today?
Cloud security tools generate hundreds of alerts every day across AWS, Google Cloud, and Azure. Most tools show these alerts in a long, chronological list filled with technical jargon—without telling the user **whether live customer data is actually in danger** or **who owns the affected system**. As a result, engineers waste hours jumping between tools just to figure out which alerts are real emergencies and which ones are harmless test-server noise.

### Target User Persona
* **Name:** Rohan, Cloud Security Engineer (On-Call Responder)
* **Daily Reality:** Responsible for keeping 20+ cloud accounts safe (live customer apps, internal test servers, and developer sandboxes).
* **Top 3 Frustrations:**
  1. **Too Much Noise:** A harmless test-server warning looks just as urgent in a list as a hacker accessing live customer data.
  2. **Constant Tab-Switching:** Checking a single alert requires opening 4–5 separate dashboards to trace what happened and look up which team owns the server.
  3. **Fear of Breaking Live Apps:** Engineers hesitate to run quick fixes if they cannot see exactly what a fix will change beforehand.

---

## 2. How the Solution Works (3-Step Flow)

Instead of forcing users to dig through raw logs, the workflow guides them through three simple steps: **Spot What Matters → Understand What Happened → Fix Safely**.

| Step | Screen | How It Helps the User |
| :--- | :--- | :--- |
| **1. Spot What Matters** | **Security Alert Inbox** | Ranks alerts by **real business impact** (whether live customer data is exposed) instead of timestamp, with clear deadlines and one-click filters. |
| **2. Understand What Happened** | **Investigation View** | Shows a plain-English **step-by-step path** of how the issue occurred, an automatic activity timeline, and the responsible team—all on one screen. |
| **3. Fix Safely** | **Fix & Close Modal** | Lets the user either block access immediately (showing the exact command first for transparency) or send a pre-filled task to the owning team. |

---

## 3. Feature Prioritization (What to Build First)

To deliver the biggest time savings in Version 1 without overcomplicating the product, features were ranked by **User Time Saved vs. Engineering Effort**:

* **Must-Have (Version 1 — Core MVP):**
  * **Impact-Based Sorting & "Live Production" Filter:** Immediately separates customer-facing emergencies from test-server noise (High Impact, Low Effort).
  * **All-in-One Investigation Screen:** Combines the activity timeline and team owner info in one view so users stop switching tabs (High Impact, Medium Effort).
  * **One-Click Team Handoff (Jira Ticket):** Lets security engineers assign non-urgent fixes to the right product team with all context pre-filled (High Impact, Low Effort).
* **Should-Have (Version 1.1 — Fast Follow):**
  * **Visual Step-by-Step Path Diagram:** Helps users visually trace how an outside IP reached sensitive customer files (High Impact, High Effort).
  * **"What Caused This?" Tag on Closure:** Captures simple feedback (`Real Threat`, `Setup Mistake`, `False Alarm`) to automatically quiet noisy alerts over time (Medium Impact, Low Effort).
* **Could-Have (Future Roadmap):**
  * **Fully Automated Containment:** Automatically blocking suspicious accounts without human approval once trust and rollback rules are established (High Impact, High Effort).

---

## 4. How We Measure Success (KPIs)

| Goal | Metric | Target |
| :--- | :--- | :--- |
| **Faster Decisions** | **Average Time to Review an Alert** | Cut review time by **35–40%** by showing impact and ownership upfront. |
| **Faster Protection** | **Time to Fix Critical Live Alerts** | Reduce fix time by **25%** for issues affecting customer data. |
| **Less Tab-Switching** | **Alerts Resolved Inside the App** | **>70%** of alerts handled without opening external cloud log consoles. |
| **Less Alert Fatigue** | **Drop in Repeat False Alarms** | **20% fewer** recurring false alarms over 60 days using closure feedback tags. |

---

## 5. Bonus: Action Items for the Development Team

To turn this prototype into a working product, engineering work breaks down into four clear tasks:

1. **Unify Alert Data (Backend):** Connect AWS, GCP, and Azure alert feeds into one standard format and automatically attach the **System Type** (`Live` vs. `Test`) and **Responsible Team** from internal company tags.
2. **Impact Scoring Rules (Backend):** Score each alert based on simple business rules: base severity + whether it is a live customer system + whether it is open to the public internet.
3. **Core APIs (Backend):**
   * `GET /alerts` — Loads the sorted alert list with filters (`live_only`, `unassigned`, `urgent`).
   * `GET /alerts/{id}/details` — Pulls the recent activity timeline and connected resources for the investigation view.
   * `POST /alerts/{id}/close` — Logs the fix action, saves the user's root-cause tag, and optionally creates a Jira ticket.
4. **Fast, Accessible UI (Frontend):** Build keyboard shortcuts (`J`/`K` to move through alerts) and shareable filter links so on-call engineers can paste a filtered view directly into team chat during an incident.
