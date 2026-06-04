# Lighthouse — Workday Extend App

> **See the rocks before your team hits them.**
> A multi-agent early-warning system that reads workload, time-off, tenure,
> recognition, skill-gap, and compensation signals across a manager's team and
> guides them to step in before burnout becomes an exit.

Built for the **2026 Workday DevCon Hackathon** by **Team Lumos Agentium**.

---

## Table of Contents

- [Overview](#overview)
- [Why Lighthouse](#why-lighthouse)
- [How It Works](#how-it-works)
- [The Six Signal Agents](#the-six-signal-agents)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Security & Access](#security--access)
- [A2UI in the Chat Window](#a2ui-in-the-chat-window)
- [Folder Structure](#folder-structure)
- [App Configuration](#app-configuration)
- [Prerequisites](#prerequisites)
- [Deployment](#deployment)
- [Team](#team)

---

## Overview

Managers learn too late. By the time an engagement survey flags a problem or an
exit interview captures *why* someone left, the cost of replacement has already
been baked in — **≥ 1.5× annual salary** for a mid-level employee, according to
SHRM, Gallup, and Work Institute benchmarks.

Lighthouse runs continuous **multi-agent sweeps** across a manager's direct
reports. Each agent specialises in one dimension (workload, time-off behaviour,
tenure milestones, recognition gaps, skill development, compensation position).
A synthesiser agent — **verdict-analysis** — fuses the per-dimension signals
into a single risk score, picks a *top driver*, and (optionally) fires the
right Workday business process: request time off, request a one-time payment,
or send anytime feedback / appreciation.

The whole flow runs **headless** behind a Workday Business Process. Managers
see results on the **Team Radar** dashboard and can act on individuals via
**Person Detail → Coach Action**, or skip the page entirely and log an
intervention **inline in the chat window** via an A2UI form.

---

## Why Lighthouse

| Today's tools fail because… | Lighthouse instead… |
|---|---|
| Engagement surveys arrive quarterly — too late for high-flight-risk employees. | Sweeps run on-demand and produce a per-worker risk score in minutes. |
| Exit interviews capture *why* only **after** the worker has left. | Six specialised agents flag the *why* — workload, comp, recognition, skills — while there's still time to act. |
| Manager intuition is uneven; the burden lands hardest on under-represented groups. | The same six lenses run for every worker the manager selects. Consistent, auditable, traceable to a signal record. |
| One-size burnout detectors miss equity-driven attrition (pay residuals, broken-rung advancement, inclusion-sentiment fades). | Lens-aware sweeps support a dedicated **WMO** (Women in Tech, Minorities, Other under-represented) variant alongside the general lens. |

---

## How It Works

```text
┌──────────────────────────────────────────────────────────────────────┐
│ 1. SWEEP SETUP                                                       │
│    Manager picks workers, agents (any of the six), lens, threshold.  │
│    trigger-sweep skill OR B_01_ScanSetup PMD page can launch it.     │
├──────────────────────────────────────────────────────────────────────┤
│ 2. ANCHOR ROW                                                        │
│    A single EmployeeSignal "anchor" row is written carrying the      │
│    sweep plan (sweepWorkers, requestedAgents, sweepLens, threshold). │
│    Workday business process TriggerTimeOffAnalysis fires.            │
├──────────────────────────────────────────────────────────────────────┤
│ 3. MASTER AGENT (headless)                                           │
│    Reads the anchor → loops every worker → conditionally invokes     │
│    only the requested agents:                                        │
│       TIME_OFF      → timeoff-analysis                               │
│       WORKLOAD      → workload-analysis                              │
│       TENURE        → tenure-analysis                                │
│       RECOGNITION   → recognition-analysis                           │
│       SKILL_GAP     → skillgap-analysis                              │
│       COMPENSATION  → compensation-analysis                          │
│    Each agent returns a (score, note) per dimension. Pure            │
│    evaluators — they do not write the BO.                            │
├──────────────────────────────────────────────────────────────────────┤
│ 4. VERDICT SYNTHESIS                                                 │
│    verdict-analysis fuses dimension scores → riskScore, riskLevel,   │
│    topDriver, lens. Performs the SINGLE write of EmployeeSignal      │
│    for the worker (all fields at once). Fires BPs if the verdict     │
│    warrants action (request time off / comp change / appreciation).  │
├──────────────────────────────────────────────────────────────────────┤
│ 5. MANAGER REVIEW                                                    │
│    Team Radar (B_02 / C_02_WmoTeamRadar) ranks workers by risk.      │
│    Person Detail (B_03 / C_03) shows per-dimension scores and notes. │
├──────────────────────────────────────────────────────────────────────┤
│ 6. COACH ACTION                                                      │
│    Either: B_04_CoachAction PMD page (full dashboard form)           │
│    Or:     LogCoachAction A2UI page (inline in chat window).         │
│    Persists to CoachingAction BO.                                    │
└──────────────────────────────────────────────────────────────────────┘
```

---

## The Six Signal Agents

Each is a **pure evaluator** — it reads Workday data, returns a 1/2/3 score
and a manager-facing note, and never touches the EmployeeSignal BO. Only
`verdict-analysis` writes.

| Agent | Reads | Looks for |
|---|---|---|
| **timeoff-analysis** | Worker absence history, balances, eligibility | No PTO in 90+ days; balance accruing beyond cap; sustained zero usage |
| **workload-analysis** | Time tracking totals, periods, payslips | Sustained overload (hours worked vs scheduled), overtime signals |
| **tenure-analysis** | Worker service dates, history events | Tenure milestones (1-yr, 2-yr, 5-yr) with no recognition/promotion |
| **recognition-analysis** | Anytime feedback events, recent feedback | Long gaps since last feedback; recognition desert |
| **skillgap-analysis** | Job profile, role requirements, learning data | Role drift, missing skills for next-step jobs |
| **compensation-analysis** | Pay history, comp position, market data | Below-market pay, no recent comp adjustment, equity gap |

The **lighthouse-admin** agent lets app admins add/update/remove which agents
are visible to managers via the `LighthouseAgent` BO (drives the
`A_03_ManagerConfig` page).

---

## Architecture

### Technology Stack

| Layer | Technology |
|---|---|
| Platform | Workday Extend (PaaS) |
| Agent framework | Workday AI Platform — Agents + Skills + A2UI |
| UI / Pages | PMD (Presentation Model Definition) — JSON |
| Chat UI | A2UI chat tags rendered in Workday Self-Service Chat |
| Scripting | PMD Scripton (JavaScript-like) |
| Data querying | WQL (Workday Query Language) |
| Backend flows | Orchestrations + Business Processes |
| Data store | Workday Extend Business Objects |
| LLM | `anthropic.claude-opus-4-6-v1` (master + analysis agents) |

### Component Counts

| Component | Count |
|---|---|
| Business Objects | 5 (+ 2 Business Processes) |
| Security Domains | 2 |
| Agents | 4 (`master`, `lighthouse-admin`, `compensation-admin`, `skill-gap-analyser`) |
| Agent Skills | 12 |
| Orchestrations | 3 |
| PMD Pages | 18 |
| A2UI Pages | 2 (`ManageAgentA2UI`, `LogCoachAction`) |
| Card components | 13 |
| WQL Queries | 5 |
| Shared Scripts | 1 |

For deeper architecture detail see [`docs/architecture.md`](docs/architecture.md).
For a visual tour see [`docs/diagrams.md`](docs/diagrams.md) (SVGs live in
[`docs/images/`](docs/images/)).

---

## Data Model

### Object Relationships

```text
EmployeeSignal (per worker per sweep — also serves as sweep "anchor")
  ├── worker → WORKER (SINGLE_INSTANCE)
  ├── lens / riskScore / riskLevel / topDriver
  ├── timeOffScore / timeOffNote
  ├── workloadScore / workloadNote
  ├── tenureScore / tenureNote
  ├── recognitionScore / recognitionNote
  ├── compScore / compNote
  └── skillGapScore / skillGapNote
       (anchor rows carry sweepWorkers, requestedAgents, sweepLens, sweepThreshold)

LighthouseAgent (admin-configurable display catalog)
  └── agentName · agentType · agentDescription · isActive · sortOrder

CoachingAction (one per logged manager intervention)
  ├── worker → WORKER
  ├── signalWid → links back to the EmployeeSignal that triggered it
  ├── playType (GROWTH_CONVERSATION / COMP_REVIEW / RE_ENGAGE / PROTECT_TIME / SKIP_LEVEL)
  ├── messageBody (RICH_TEXT)
  ├── status (DRAFT / LOGGED)
  └── actionName · actionReferenceId · createdBy

CompChangeRequest (one per requested comp adjustment)
  └── Used by compensation-admin agent and CompensationPage

Appreciation (one per recognition payload)
  └── Used by recognition-analysis flows
```

### Business Objects

| Object | Collection | Purpose |
|---|---|---|
| `EmployeeSignal` | `employeeSignals` | The core record — one row per worker per sweep, plus "anchor" rows that carry the sweep plan. Verdict agent writes all fields atomically. |
| `LighthouseAgent` | `lighthouseAgents` | Admin-configured catalog of agents shown to managers on the Manager Config page. |
| `CoachingAction` | `coachingActions` | Logged manager interventions — created via PMD page or A2UI form. |
| `CompChangeRequest` | `compChangeRequests` | Compensation change requests raised by the comp-admin agent. |
| `Appreciation` | `appreciations` | Recognition payloads used by recognition flows. |

### Business Processes

| BP | Purpose |
|---|---|
| `TriggerTimeOffAnalysis` | Fires when a sweep anchor row is written; invokes `master-agent` headless. |
| `CompensationBP` | Routes comp-change actions raised by `verdict-analysis`. |

---

## Security & Access

| Domain | Purpose |
|---|---|
| `SecureLighthousePages` | Manager + people-partner access to dashboards, scan setup, person detail, coach action, and the LogCoachAction A2UI form. |
| `ManageLighthouseAgents` | App admin access — Manager Config page, ManageAgentA2UI form, agent catalog CRUD via the lighthouse-admin agent. |

### Role Summary

| Role | Access |
|---|---|
| Manager | Their own direct reports' signals; can run sweeps and log coach actions. |
| People Partner / HRBP | Same as manager — broader scope via Workday security. |
| Comp Admin | Bound to the compensation-admin agent + CompensationPage. |
| App Admin | Full agent catalog management; can also use any manager surface. |

---

## A2UI in the Chat Window

Lighthouse uses **A2UI chat tags** so admins and managers can stay in the
Workday Self-Service Chat window for high-frequency actions. Two A2UI pages
are deployed:

| Page | Route | Skill | Purpose |
|---|---|---|---|
| `ManageAgentA2UI` | `/ManageAgentA2UI` | `manage-lighthouse-config` | Add / edit LighthouseAgent catalog entries inline. |
| `LogCoachAction` | `/LogCoachAction` | `log-coach-action` | Log a manager intervention (play type + notes + date) directly in chat after the agent has surfaced an at-risk worker. |

Both pages follow the standard A2UI render-then-submit flow:
1. Agent calls `generate_a2ui` with the page ID + queryParams (worker WID,
   name, optional signal context).
2. The form renders inline in the chat panel.
3. User clicks Submit; data flows back to the agent as a new turn.
4. The agent's skill calls the corresponding `post_*` Model Component Tool
   to persist the record. A2UI itself does not POST — persistence is always
   the skill's job.

See [`docs/architecture.md`](docs/architecture.md) for the full A2UI rationale.

---

## Folder Structure

```text
lighthouse_zfpglt/
│
├── appManifest.json                        # App metadata and identifiers
│
├── cards/
│   ├── LightHouse.carddefinition           # Workday Home card definition
│   └── LightHouseTenantSetting.cardtenantsetting
│
├── images/
│   └── Lighthouse.png                      # App icon (56×56 tenant upload)
│
├── docs/
│   ├── architecture.md                     # Deep architecture + dev reference
│   └── images/
│       ├── system_architecture.svg
│       ├── agent_topology.svg
│       ├── sweep_lifecycle.svg
│       └── a2ui_coach_action_flow.svg
│
├── model/
│   ├── EmployeeSignal.businessobject       # Core signal record + sweep anchor
│   ├── LighthouseAgent.businessobject      # Admin catalog of visible agents
│   ├── CoachingAction.businessobject       # Logged manager interventions
│   ├── CompChangeRequest.businessobject    # Comp change requests
│   ├── Appreciation.businessobject         # Recognition payloads
│   ├── CompensationBP.businessprocess
│   ├── TriggerTimeOffAnalysis.businessprocess
│   ├── SecureLighthousePages.securitydomain
│   └── ManageLighthouseAgents.securitydomain
│
├── agents/
│   ├── master-agent.agent                  # Sweep orchestrator (headless)
│   ├── lighthouse-admin.agent              # App admin chat agent
│   ├── compensation-admin.agent
│   ├── skill-gap-analyser.agent
│   │
│   ├── timeoff-analysis.agentskill         # Six pure evaluators
│   ├── workload-analysis.agentskill
│   ├── tenure-analysis.agentskill
│   ├── recognition-analysis.agentskill
│   ├── skillgap-analysis.agentskill
│   ├── compensation-analysis.agentskill
│   ├── verdict-analysis.agentskill         # Synthesiser — sole BO writer
│   │
│   ├── trigger-sweep.agentskill            # Manager-facing sweep launcher
│   ├── manage-lighthouse-config.agentskill # Agent catalog CRUD (A2UI)
│   ├── log-coach-action.agentskill         # Coach action logger (A2UI)
│   ├── compensation-admin.agentskill
│   ├── skill-gap-analyser.agentskill
│   └── recognition-analysis.agentskill
│
├── orchestration/
│   ├── TriggerAgent.orchestration          # Fires master-agent from BP
│   ├── SweepFlowVerdict.orchestration      # Verdict orchestration support
│   └── RequestOneTimePayment.orchestration # Comp action fulfilment
│
└── presentation/
    ├── lighthouse_zfpglt.amd               # App manifest (tasks, routes, flows)
    ├── lighthouse_zfpglt.smd               # Site/auth config
    │
    ├── 00_LandingPage.pmd                  # Landing
    ├── A_01_Initiate.pmd                   # Tenant card target / initiate
    ├── A_03_ManagerConfig.pmd              # Admin: manager config
    ├── A_04_Reporting.pmd                  # Reporting / inclusivity rank
    ├── B_00_Dashboard.pmd                  # General manager dashboard
    ├── B_01_ScanSetup.pmd                  # Sweep setup
    ├── B_02_TeamRadar.pmd                  # Risk-ranked direct reports
    ├── B_03_PersonDetail.pmd               # Per-worker signals + notes
    ├── B_04_CoachAction.pmd                # PMD coach action (full form)
    ├── B_05_ScanConclusion.pmd             # Sweep wrap-up
    ├── B_06_SweepRunning.pmd               # Headless sweep status page
    ├── C_00_WmoDashboard.pmd               # WMO (women/minorities/other) dashboard
    ├── C_03_WmoPersonDetail.pmd            # WMO person detail
    ├── CompensationPage.pmd                # Comp event handler
    ├── LogCoachAction.pmd                  # A2UI: chat-window coach action
    ├── ManageAgentA2UI.pmd                 # A2UI: chat-window agent catalog
    ├── S_01_Admin.pmd                      # Admin landing
    ├── S_02_MaintainAgents.pmd             # Admin: maintain agents
    │
    ├── cards/                              # 13 PMD card components
    ├── scripts/
    │   └── lighthouseData.script           # Suggested-play helpers, formatting
    └── wqlQueries/
        ├── employeeSignals.wqlquery
        ├── lighthouseAgents.wqlquery
        ├── myDirectReports.wqlquery
        ├── myOrganization.wqlquery
        └── inclusivityRank.wqlquery
```

---

## App Configuration

| File | Purpose |
|---|---|
| `appManifest.json` | App ID, reference ID, name, description, version. |
| `presentation/lighthouse_zfpglt.amd` | Tasks/routes (including A2UI page entries), data providers, flow definitions (`sweepFlow`, `coachFlow`, `wmoSweepFlow`, `wmoCoachFlow`). |
| `cards/LightHouse.carddefinition` | Workday Home card (title, subtitle, icon, footer task target = `A_01_Initiate`). |
| `cards/LightHouseTenantSetting.cardtenantsetting` | Tenant card routing (`routePath: /A_01_Initiate`, security domains). |

---

## Prerequisites

Before deploying to a tenant:

- [ ] Workday Extend enabled and provisioned.
- [ ] Workday AI Platform agents enabled (Opus 4.6 access).
- [ ] Security groups populated for `SecureLighthousePages` and
      `ManageLighthouseAgents`.
- [ ] Business Processes `TriggerTimeOffAnalysis` and `CompensationBP`
      configured and active.
- [ ] Workday data sources accessible: Time Tracking, Absence, Compensation,
      Performance, Talent, Staffing.
- [ ] App icon uploaded (56×56 PNG, `images/Lighthouse.png`).
- [ ] After first deploy: replace `REPLACE_AFTER_DEPLOY` WIDs in
      `agents/log-coach-action.agentskill` with the assigned
      `post_lighthouse_zfpglt_coachingActions` WID.

---

## Deployment

### Local

```bash
cd ~/IdeaProjects/WorkdayExtendApps/apps/lighthouse_zfpglt
wdcli upload .
wdcli deploy
```

### Tenant card

After deploy, attach Lighthouse to the Workday Home page via *Maintain
Dashboards* or *Configure Worklet*, pointing the card at the deployed app's
`A_01_Initiate` task. See `cards/LightHouse.carddefinition` for the
card spec and copy.

### Promotion

This is a hackathon app — current promotion level is `DEVELOPMENT`. For
sandbox/prod promotion, follow the standard Workday Extend promotion flow
via the Developer Portal.

---

## Team

**Lumos Agentium** — DevCon 2026 Hackathon

- App ID: `lighthouse_zfpglt`
- Reference ID: `lighthouse_zfpglt`
- LLM: `anthropic.claude-opus-4-6-v1`

---

*Built with Workday Extend.*
