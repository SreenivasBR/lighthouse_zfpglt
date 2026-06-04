# Lighthouse — Architecture & Developer Reference

**App ID:** `lighthouse_zfpglt`
**Platform:** Workday Extend + Workday AI Platform (Agents)
**LLM:** `anthropic.claude-opus-4-6-v1`
**Team:** Lumos Agentium · DevCon 2026 Hackathon

---

## Contents

- [Mental Model](#mental-model)
- [System Architecture](#system-architecture)
- [Agent Topology](#agent-topology)
- [Sweep Lifecycle (Headless)](#sweep-lifecycle-headless)
- [The Six Signal Agents](#the-six-signal-agents)
- [Verdict Synthesis](#verdict-synthesis)
- [A2UI Surfaces](#a2ui-surfaces)
- [Coach Action Flow](#coach-action-flow)
- [Business Object Schemas](#business-object-schemas)
- [Page Navigation](#page-navigation)
- [Orchestrations](#orchestrations)
- [WQL Queries](#wql-queries)
- [Security Layers](#security-layers)
- [Design Decisions Worth Knowing](#design-decisions-worth-knowing)
- [Diagrams](#diagrams)

---

## Mental Model

Three sentences:

1. A **manager picks workers and lenses** to sweep. A single anchor row is
   written to `EmployeeSignal`, a Business Process fires the `master-agent`
   **headless**.
2. The master agent **loops every worker** and dispatches to only the
   requested signal agents (workload, time-off, tenure, recognition,
   skill-gap, compensation). Each agent is a *pure evaluator* — it returns
   a 1/2/3 score plus a note. **No agent except `verdict-analysis` writes
   to the BO.**
3. `verdict-analysis` runs last per worker, fuses the dimension scores,
   writes that worker's `EmployeeSignal` row **in a single atomic patch**,
   and (if the verdict warrants action) fires the right Workday business
   process: request time off, request comp change, or send anytime feedback.

Everything else — Team Radar, Person Detail, Coach Action, the chat agents —
is read/act surface area on top of those signal records.

---

## System Architecture

See [`images/system_architecture.svg`](images/system_architecture.svg).

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                       MANAGER / APP ADMIN                               │
└──────────────┬──────────────────────────────┬───────────────────────────┘
               │                              │
               ▼                              ▼
       ┌───────────────┐              ┌────────────────────────┐
       │  PMD Pages    │              │ Workday Self-Service   │
       │  (Dashboard,  │              │ Chat (lighthouse-admin │
       │  Team Radar,  │              │  agent + A2UI forms)   │
       │  Coach…)      │              │                        │
       └───────┬───────┘              └───────────┬────────────┘
               │                                  │
               ▼                                  ▼
       ┌──────────────────────────────────────────────────────┐
       │            EmployeeSignal BO (signals + anchors)     │
       └──────────────────────────────────────────────────────┘
                                ▲
                                │ writes (verdict-analysis only)
                                │
       ┌──────────────────────────────────────────────────────┐
       │                       master-agent                    │
       │                    (HEADLESS — invoked by BP)         │
       │ ┌──────────────────────────────────────────────────┐ │
       │ │ time-off · workload · tenure · recognition ·     │ │
       │ │ skill-gap · compensation   (pure evaluators)     │ │
       │ └──────────────────────────────────────────────────┘ │
       │           ▼                                          │
       │   verdict-analysis ───► fires WD BPs                 │
       │   (synthesise + patch    (time-off / comp / fb)      │
       │    BO + trigger actions)                             │
       └──────────────────────────────────────────────────────┘
                                ▲
                                │ TriggerTimeOffAnalysis BP
                                │
              ┌─────────────────┴─────────────────┐
              │  Anchor row written to            │
              │  EmployeeSignal (workerName =     │
              │  "MASTER SWEEP", sweepWorkers,    │
              │  requestedAgents, sweepLens,      │
              │  sweepThreshold)                  │
              └───────────────────────────────────┘
                                ▲
                                │
                    trigger-sweep skill OR B_01_ScanSetup PMD
```

---

## Agent Topology

See [`images/agent_topology.svg`](images/agent_topology.svg).

| Agent | Type | Invoked By | Role |
|---|---|---|---|
| `master-agent` | Orchestrator (headless) | `TriggerTimeOffAnalysis` BP via `TriggerAgent` orchestration | Reads anchor row, loops workers, dispatches signal agents, runs verdict last |
| `lighthouse-admin` | Chat agent | Workday Self-Service Chat | Admin: manage agent catalog, trigger sweeps, log coach actions |
| `compensation-admin` | Chat agent | Workday Self-Service Chat | Comp admin: review and act on comp change requests |
| `skill-gap-analyser` | Chat agent | Workday Self-Service Chat | Ad-hoc skill gap exploration outside of a sweep |

### Skills attached to `master-agent`

| Skill | Role |
|---|---|
| `timeoff-analysis` | Evaluator |
| `workload-analysis` | Evaluator |
| `tenure-analysis` | Evaluator |
| `recognition-analysis` | Evaluator |
| `skillgap-analysis` | Evaluator |
| `compensation-analysis` | Evaluator |
| `verdict-analysis` | **Synthesiser — sole BO writer + sole BP trigger** |

### Skills attached to `lighthouse-admin`

| Skill | Surface |
|---|---|
| `manage-lighthouse-config` | A2UI (`ManageAgentA2UI`) |
| `trigger-sweep` | Chat |
| `log-coach-action` | A2UI (`LogCoachAction`) |

---

## Sweep Lifecycle (Headless)

See [`images/sweep_lifecycle.svg`](images/sweep_lifecycle.svg).

```text
┌──────────────────────────────────────────────────────────────────────┐
│ SETUP                                                                │
│                                                                       │
│   Manager via B_01_ScanSetup PMD OR via chat (trigger-sweep skill):  │
│   selects sweepWorkers, requestedAgents (subset of six), sweepLens   │
│   (GENERAL | WMO), sweepThreshold (risk score 0–10).                 │
└─────────────────────────────────┬────────────────────────────────────┘
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│ ANCHOR                                                                │
│                                                                       │
│   POST to /employeeSignals with workerName = "MASTER SWEEP" and the  │
│   sweep plan packed into anchor-only fields. This row IS the         │
│   sweep — there is no separate "sweep" object.                       │
└─────────────────────────────────┬────────────────────────────────────┘
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│ BP FIRES                                                              │
│                                                                       │
│   Workday Business Process TriggerTimeOffAnalysis listens for the    │
│   anchor row and invokes master-agent HEADLESS via the TriggerAgent  │
│   orchestration. No human in the loop from this point.               │
└─────────────────────────────────┬────────────────────────────────────┘
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│ MASTER LOOP                                                           │
│                                                                       │
│   For each worker in sweepWorkers:                                   │
│     For each agentKey in requestedAgents:                            │
│       invoke the matching skill (worker context only)                 │
│       collect (score, note) into a per-worker dossier                 │
│     invoke verdict-analysis(dossier) → writes the row, fires BPs     │
└─────────────────────────────────┬────────────────────────────────────┘
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│ REVIEW                                                                │
│                                                                       │
│   B_02_TeamRadar (or C_02_WmoTeamRadar) reads employeeSignals via    │
│   WQL, ranks by riskScore, surfaces topDriver chips.                 │
│   B_06_SweepRunning is the in-flight status page.                    │
└─────────────────────────────────┬────────────────────────────────────┘
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│ ACT                                                                   │
│                                                                       │
│   Manager opens Person Detail (B_03 / C_03) OR uses the chat agent   │
│   to log a coach action. Either path writes a CoachingAction record. │
└──────────────────────────────────────────────────────────────────────┘
```

---

## The Six Signal Agents

Every agent below follows the **same contract**:

> Given one worker, return a `{score, note}` JSON object. Do not write the
> BO. Do not trigger business processes. Pure evaluator.

| Skill | Tools used | What it looks for |
|---|---|---|
| `timeoff-analysis` | `find_worker_eligible_absence_types`, `find_worker_valid_time_off_dates`, absence balances | Sustained PTO drought (90+ days), runaway balance accrual, zero-usage anti-pattern |
| `workload-analysis` | `find_time_tracking_worker_time_totals`, `find_time_tracking_worker_period`, `find_worker_payslips` | Hours worked vs scheduled, overtime spikes, sustained overload |
| `tenure-analysis` | Worker service dates, history events | Anniversary milestones with no recognition / promo / comp adjustment |
| `recognition-analysis` | Anytime feedback events lookup | Gaps since last feedback, recognition desert |
| `skillgap-analysis` | Job profile, role requirements, learning enrolment | Role drift, missing skills for next-step roles |
| `compensation-analysis` | Pay history, comp position vs market, scorecard | Below-market pay, no recent adjustment, equity residual |

### Scoring convention

- `1` — low signal (healthy)
- `2` — yellow signal (watch)
- `3` — red signal (act)

`riskScore` (on the verdict) is **not** a sum — it's a weighted convergence
score computed by `verdict-analysis` (see below).

---

## Verdict Synthesis

`verdict-analysis` runs **once per worker, last in the chain**. Its contract:

1. **Read** the worker's existing `EmployeeSignal` row if present (via
   `get_lighthouse_zfpglt_employeeSignals`).
2. **Fuse** the per-dimension dossier returned by the upstream skills.
3. **Compute**:
   - `riskScore` — 0.0–10.0
   - `riskLevel` — LOW / MEDIUM / HIGH
   - `topDriver` — which of the six dimensions dominates
   - `lens` — passed through from the sweep anchor
4. **Patch** the row in a **single write** (`patch_lighthouse_zfpglt_employeeSignals`).
   All score and note fields are sent together — no partial writes.
5. **Fire BPs** if warranted:
   - `create_absence_workers_requestTimeOff` — if `timeOffScore = 3` and
     `topDriver = TIME_OFF` and worker has available balance.
   - `create_compensation_workers_requestOneTimePayment` — if
     `compScore = 3` and the worker qualifies.
   - `create_performanceEnablement_workers_anytimeFeedbackEvents` — if
     `recognitionScore = 3` and the recommended play is appreciation.

Why this matters: making `verdict-analysis` the **sole writer and sole
trigger** prevents partial-row corruption (six agents each PATCHing different
fields) and prevents duplicate BP fires.

---

## A2UI Surfaces

A2UI lets agents render structured forms **inside the Workday Self-Service
Chat panel**. Two pages currently use it.

### `ManageAgentA2UI` (`/ManageAgentA2UI`)

- **Driver skill:** `manage-lighthouse-config`
- **Purpose:** Add / edit `LighthouseAgent` records inline.
- **Pattern:** Universal form (works for add or edit) — agent passes
  `queryParams.id` for edit, omits it for add.
- **Submit action:** `add` or `update` → skill POSTs / PUTs to
  `lighthouseAgents` collection.

### `LogCoachAction` (`/LogCoachAction`)

- **Driver skill:** `log-coach-action`
- **Purpose:** Log a manager intervention without leaving chat.
- **Inputs (via queryParams):** `workerWid`, `workerName`, `signalWid`,
  `signalSummary`, `suggestedPlay`.
- **Form fields:** play type picker (5 options), conversation date, notes.
  Worker WID + signal WID are hidden.
- **Submit action:** `logCoachAction` → skill POSTs to `coachingActions`
  collection. Plays a label-mapping step before posting
  (e.g. `GROWTH_CONVERSATION` → `"Growth Conversation"` for `actionName`).

### Why A2UI can't POST directly

Per Workday's A2UI spec, A2UI pages **do not support outbound endpoints**.
Persistence is always the skill's job:

1. `generate_a2ui` renders the form (and **must be the last tool call** of
   the agent's turn — it ends the turn).
2. User clicks Submit → data flows back to the agent as a new turn.
3. The skill calls a Model Component Tool (`post_*` / `patch_*`) against
   the deployed BO collection.

---

## Coach Action Flow

See [`images/a2ui_coach_action_flow.svg`](images/a2ui_coach_action_flow.svg).

```text
1. Sweep runs. EmployeeSignal row written for Priya (riskScore = 7.8,
   topDriver = WORKLOAD, lens = GENERAL).

2. Manager opens Workday Self-Service Chat:
     Manager: "Show me who's at risk this week"
     lighthouse-admin agent (or another skill): lists Priya, summarises.
     Manager: "Log a check-in with her"

3. log-coach-action skill activates:
     generate_a2ui("LogCoachAction", {
       workerWid: "<wid>",
       workerName: "Priya Sharma",
       signalWid: "<wid>",
       signalSummary: "Workload top driver, 78% risk",
       suggestedPlay: "PROTECT_TIME"
     })
     -- this is the LAST tool call of the turn --

4. Form renders inline. Manager picks play, enters notes, clicks Log Action.

5. New turn fires. Submission payload:
     {
       workerWid, signalWid,
       playType: ["PROTECT_TIME"],
       conversationDate: "2026-06-04",
       messageBody: "<notes>"
     }

6. Skill unwraps playType, maps to label, prepends date to notes, POSTs:
     post_lighthouse_zfpglt_coachingActions({
       worker: workerWid,
       signalWid,
       playType: "PROTECT_TIME",
       messageBody: "[2026-06-04] <notes>",
       status: "LOGGED",
       actionName: "Protect Time - Priya Sharma"
     })

7. Skill confirms: "Logged. Coach action 'Protect Time - Priya Sharma'
   saved against Priya's record."
```

If the manager clicks Cancel instead, the skill ack's and stops — no POST.

---

## Business Object Schemas

### `EmployeeSignal`

The central object. One row per worker per sweep — plus **anchor rows** that
carry the sweep plan and trigger the BP.

| Field | Type | Used by |
|---|---|---|
| `worker` | WORKER (SINGLE_INSTANCE) | All signal rows |
| `lens` | TEXT | Verdict (`GENERAL` / `WMO`) |
| `riskScore` | DECIMAL | Verdict |
| `riskLevel` | TEXT | Verdict |
| `topDriver` | TEXT | Verdict |
| `timeOffScore` / `timeOffNote` | DECIMAL / TEXT | timeoff-analysis dossier |
| `workloadScore` / `workloadNote` | DECIMAL / TEXT | workload-analysis dossier |
| `tenureScore` / `tenureNote` | DECIMAL / TEXT | tenure-analysis dossier |
| `recognitionScore` / `recognitionNote` | DECIMAL / TEXT | recognition-analysis dossier |
| `compScore` / `compNote` | DECIMAL / TEXT | compensation-analysis dossier |
| `skillGapScore` / `skillGapNote` | DECIMAL / TEXT | skillgap-analysis dossier |
| (anchor-only) `sweepWorkers`, `requestedAgents`, `sweepLens`, `sweepThreshold` | — | trigger-sweep / master-agent |

### `LighthouseAgent`

Admin-configurable catalog of which signal agents managers can choose from on
the Manager Config page.

| Field | Type | Notes |
|---|---|---|
| `agentName` | TEXT | Display name — reference ID |
| `agentType` | TEXT | Category/type |
| `agentDescription` | TEXT | Short description |
| `isActive` | BOOLEAN | Whether visible to managers |
| `sortOrder` | INTEGER | Display order |

### `CoachingAction`

One per logged manager intervention.

| Field | Type | Notes |
|---|---|---|
| `worker` | WORKER (SINGLE_INSTANCE) | The coached worker |
| `signalWid` | TEXT | Source EmployeeSignal WID |
| `playType` | TEXT | GROWTH_CONVERSATION / COMP_REVIEW / RE_ENGAGE / PROTECT_TIME / SKIP_LEVEL |
| `messageBody` | RICH_TEXT | Manager notes (date prepended) |
| `status` | TEXT | DRAFT / LOGGED |
| `actionName` | TEXT | Human-readable, used as display label |
| `actionReferenceId` | TEXT | Reference ID |
| `createdBy` | WORKER | Auto |

### `CompChangeRequest` & `Appreciation`

Used by `compensation-admin` and recognition flows respectively. See the
.businessobject files for full schemas.

---

## Page Navigation

```text
LANDING
───────
00_LandingPage ──► A_01_Initiate (also tenant-card target)

GENERAL MANAGER FLOW (sweepFlow)
────────────────────────────────
B_00_Dashboard
  ├── [Start sweep] ──► B_01_ScanSetup ──► B_06_SweepRunning ──► B_02_TeamRadar
  ├── [View team] ──► B_02_TeamRadar
  │                     ├── [Pick worker] ──► B_03_PersonDetail
  │                     │                       └── [Coach] ──► B_04_CoachAction
  │                     │                                          └── B_05_ScanConclusion
  └── [Coach inline]  ──► (chat) ──► LogCoachAction A2UI

WMO (UNDER-REPRESENTED) FLOW (wmoSweepFlow / wmoCoachFlow)
──────────────────────────────────────────────────────────
C_00_WmoDashboard
  └── (same shape, WMO-lens variants) ──► C_03_WmoPersonDetail

ADMIN
─────
S_01_Admin ──► S_02_MaintainAgents ──► A_03_ManagerConfig
                                          └── (chat) ──► ManageAgentA2UI

COMPENSATION
────────────
CompensationPage (event-driven, /CompensationPage/{eventId})
```

---

## Orchestrations

| Orchestration | Purpose |
|---|---|
| `TriggerAgent` | Wraps the call from `TriggerTimeOffAnalysis` BP into `master-agent`. |
| `SweepFlowVerdict` | Verdict-side flow support — currently a thin scaffold (FlowSync). |
| `RequestOneTimePayment` | Fulfilment side of comp action raised by `verdict-analysis`. |

---

## WQL Queries

| Query | Used by |
|---|---|
| `employeeSignals.wqlquery` | Team Radar, Person Detail, Coach Action — reads signals joined to worker |
| `myDirectReports.wqlquery` | Scan setup, person lookup, coach action |
| `myOrganization.wqlquery` | Manager org context |
| `lighthouseAgents.wqlquery` | Manager Config + manage-lighthouse-config agent listing |
| `inclusivityRank.wqlquery` | A_04_Reporting (DEI lens) |

---

## Security Layers

Three layers, in order:

1. **PMD page security domains.** Every PMD declares
   `securityDomains: ["SecureLighthousePages"]` (or
   `ManageLighthouseAgents` for admin pages). A user who isn't in the
   matching security group can't open the page.
2. **A2UI page security domains.** Same convention — `LogCoachAction.pmd`
   and `ManageAgentA2UI.pmd` declare their domain. The chat agent inherits
   the user's session; if they don't have access, `generate_a2ui` fails.
3. **Workday tenant security.** WID-pinned tools (e.g.
   `post_lighthouse_zfpglt_coachingActions`) are governed by Workday's
   standard ISSG / ISU model. The agent inherits the calling user's
   permissions.

---

## Design Decisions Worth Knowing

### Why "anchor rows" instead of a Sweep BO?
A separate `Sweep` BO would have meant either: (a) the BP fires on a row
that *doesn't* link to a worker — awkward — or (b) double the write
volume. Packing the sweep plan into a designated anchor `EmployeeSignal`
row keeps the BP simple, the write footprint small, and the schema flat.

### Why a single `verdict-analysis` writer?
Six concurrent PATCHes from six agents to the same row is a recipe for
lost updates and partial-row corruption. Centralising the write in
`verdict-analysis` also gives one place to fire downstream business
processes consistently.

### Why headless?
A sweep across N workers × M agents can take minutes. Keeping the
manager waiting in chat is poor UX. The headless BP-driven model means
the manager fires the sweep and walks away — the Team Radar populates
when ready, and the chat agent can summarise on demand.

### Why A2UI for Manage Agent + Log Coach Action?
These are **small, focused, frequent** actions where the surrounding
context is already in chat (the agent just told the manager about the
worker). Bouncing them out to a PMD page would discard that context.
Other surfaces — dashboards, reporting, person detail — stay PMD because
A2UI doesn't support grids, charts, or rich tabular data.

### Why both `B_04_CoachAction` (PMD) and `LogCoachAction` (A2UI)?
Same persistence target (`CoachingAction` BO), two entry points:
- PMD page for the manager already on Team Radar / Person Detail.
- A2UI form for the manager in chat. Both deserve to exist; neither
  should be removed.

### Why `lens: GENERAL` vs `lens: WMO`?
WMO (Women, Minorities, Other under-represented) is a separate flow
because attrition drivers differ structurally — pay-equity residuals,
broken-rung advancement, inclusion-sentiment fades — and merging them
into one ranked list would let the dominant-group signal mask the
under-represented signal. Same agents, different scoring weights, parallel
dashboard.

---

## Diagrams

See [`diagrams.md`](diagrams.md) for the visual index with captions.

| File | Shows |
|---|---|
| [`images/system_architecture.svg`](images/system_architecture.svg) | High-level system: user surfaces → BO → agents → BPs |
| [`images/agent_topology.svg`](images/agent_topology.svg) | Master + 6 evaluators + 3 chat agents, with skills |
| [`images/sweep_lifecycle.svg`](images/sweep_lifecycle.svg) | Anchor → BP → master loop → verdict → review |
| [`images/a2ui_coach_action_flow.svg`](images/a2ui_coach_action_flow.svg) | Chat → A2UI render → submit → POST |
