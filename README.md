# Cloud Security Alert Triage Workflow — Product Case Study

**Author:** Sriya Panigrahi  
**Role:** Product Management Trainee Assignment  
**Selected Problem:** [2] Alert Triage Workflow — *Show how a security engineer might investigate and resolve a cloud security alert.*  
**Live Interactive Wireframe Prototype (with PM Annotations):** [Launch Interactive Prototype](https://sriyapanigrahi78.github.io/alert-triage-workflow/)

> *Tip for Reviewers: Click the **"Toggle PM Annotations"** button in the top-right navigation bar of the live prototype to view product design rationales across all 3 screens.*

---

## 1. Problem Statement & User Persona

### Problem Statement
Cloud security tools generate thousands of alerts daily across multi-cloud environments (AWS, GCP, Azure). Because alerts are typically presented in flat, chronological lists without architectural or business context, security engineers suffer from severe **alert fatigue** and spend excessive time manually pivoting across cloud consoles, logs, and internal directories just to verify if an alert is real and identify who owns the affected resource.

### Primary User Persona
* **Name:** Rohan, Senior Cloud Security Engineer (On-Call Responder)
* **Environment:** Manages security operations across 20+ cloud accounts (Production, Staging, Sandbox).
* **Core Pain Points:**
  1. **Low Signal-to-Noise Ratio:** Critical production threats look identical in a queue to low-risk sandbox misconfigurations.
  2. **Heavy Context Switching:** Investigating a single IAM or network alert requires opening 4–5 separate tabs (CloudTrail logs, asset inventory, IAM console, Slack/Jira).
  3. **High Mean Time to Remediate (MTTR):** Even after confirming a threat, locating the service owner or safely revoking permissions without breaking production slows down containment.

---

## 2. Proposed Solution & 3-Screen User Flow

The proposed workflow transforms alert triage from a manual log-hunting exercise into a guided **Prioritize → Investigate → Contain** pipeline:

| Screen | Focus | Key Capabilities |
| :--- | :--- | :--- |
| **1. Smart Triage Queue** | **Prioritization** | Ranks alerts by a composite **Risk Score** (Severity + Production Tier + Public Exposure) rather than timestamp. Displays live SLA timers and blast-radius tags upfront. |
| **2. Investigation Workspace** | **Root-Cause Context** | Split-screen view pairing a visual **Attack Path Graph** and correlated **CloudTrail Event Timeline** with asset ownership metadata and historical baseline checks. |
| **3. Guided Remediation** | **Containment & Closure** | Provides one-click containment actions (with transparent AWS CLI previews), pre-filled Jira ticket delegation, and mandatory root-cause tagging to reduce future false positives. |

---

## 3. Feature Prioritization (MoSCoW & Impact/Effort Reasoning)

To deliver maximum reduction in triage time within an MVP release, features were prioritized using **Impact on MTTR vs. Engineering Complexity**:

* **Must-Have (P0 — MVP Core):**
  * **Composite Risk Scoring & Environment Filtering:** Immediately separates `Production` + `Internet-Exposed` alerts from `Dev/Sandbox` noise (High Impact, Low-Medium Effort).
  * **Unified Investigation Workspace (Logs + Asset Owner):** Surfaces correlated events and team ownership in one view to eliminate tab-switching (High Impact, Medium Effort).
  * **One-Click Jira Delegation with Pre-Filled Context:** Lets security engineers hand off non-urgent fixes to developers without writing manual tickets (High Impact, Low Effort).
* **Should-Have (P1 — Fast Follow):**
  * **Visual Attack Path / Blast Radius Graph:** Helps engineers visually trace how a compromised resource connects to sensitive PII data stores (High Impact, High Effort).
  * **Root-Cause Feedback Tags on Closure:** Captures structured data (`True Threat`, `Misconfiguration`, `False Positive`) to tune alert suppression rules over time (Medium Impact, Low Effort).
* **Could-Have (P2 — Future Roadmap):**
  * **Automated One-Click Containment Execution:** Directly revoking IAM sessions or quarantining instances from the UI requires strict RBAC approvals and rollback safeguards (High Impact, Very High Effort).

---

## 4. Success Metrics (KPIs)

| Category | Metric | Target / Definition |
| :--- | :--- | :--- |
| **Efficiency (North Star)** | **Mean Time to Triage (MTTT)** | **35–40% reduction** in median time from alert generation to initial disposition (Confirm vs. Dismiss). |
| **Efficiency** | **Mean Time to Remediate (MTTR)** | **25% reduction** in time to resolve `Critical` production alerts. |
| **Adoption & UX** | **In-App Resolution Rate** | **>70%** of alerts triaged without engineers needing to open external AWS/GCP log consoles. |
| **Quality** | **False Positive Suppression Rate** | **20% drop** in recurring noisy alerts over 60 days driven by closure root-cause tagging. |

---

## 5. Bonus: Engineering & Development Action Items

To move this design into sprint planning with the engineering team, the following technical workstreams are required:

1. **Data Ingestion & Normalization (Backend):**
   * Build a unified alert schema mapping fields across AWS GuardDuty, GCP Security Command Center, and Azure Defender (`alert_id`, `account_env`, `resource_arn`, `severity`, `attack_vector`).
   * Integrate with cloud tagging / CMDB APIs to auto-enrich every alert with `Owner_Team` and `Environment_Tier` (`Prod` vs. `Non-Prod`).
2. **Risk Scoring Engine (Backend):**
   * Implement a rule-based scoring service: `Base Severity + Public Exposure Weight (+25) + Production Environment Weight (+25) + Sensitive Data Tag (+20)`.
3. **API Endpoints (Backend):**
   * `GET /api/v1/alerts?env=prod&status=open&sort=risk_score_desc` — Paginated triage queue query.
   * `GET /api/v1/alerts/{id}/context` — Fetches correlated audit events (last 2 hours) and adjacent resource relationships.
   * `POST /api/v1/alerts/{id}/resolve` — Updates alert status, logs audit trail, and triggers optional Jira webhook.
4. **Frontend & State Management (UI):**
   * Build keyboard-navigable triage table (`J`/`K` to move between alerts, `Enter` to open investigation view) to support power-user workflows.
   * Implement URL-persisted filter states so on-call engineers can share filtered queue links directly in incident Slack channels.
