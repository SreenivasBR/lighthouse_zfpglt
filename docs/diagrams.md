# Lighthouse — Architecture Diagrams

Quick visual index of the Lighthouse system. For narrative depth, see
[`architecture.md`](architecture.md).

---

## 1. System Architecture

High-level view of every layer: user surfaces (PMD pages, A2UI chat forms,
admin pages, CompensationPage) → the central `EmployeeSignal` Business Object
→ the `master-agent` orchestration and its six signal evaluators → outbound
Workday Business Processes (request time off, request comp change, send
anytime feedback). Shows which connection writes vs reads, and where the
`TriggerTimeOffAnalysis` BP enters the loop.

![System Architecture](images/system_architecture.svg)

---

## 2. Agent Topology

The four agents and twelve skills in one picture: `master-agent` at the
centre dispatching to six pure-evaluator skills (time-off, workload, tenure,
recognition, skill-gap, compensation), with `verdict-analysis` (gold)
running last as the **sole BO writer and sole BP trigger**. Three
chat-facing agents — `lighthouse-admin`, `compensation-admin`,
`skill-gap-analyser` — sit alongside, driven by the Workday Self-Service
Chat panel.

![Agent Topology](images/agent_topology.svg)

---

## 3. Sweep Lifecycle (Headless)

Seven-stage swimlane from a manager firing a sweep through anchor row
creation, the `TriggerTimeOffAnalysis` Business Process picking it up, the
master loop invoking only the requested evaluators per worker, the verdict
performing one atomic patch, and finally the manager reviewing on Team Radar
and acting via Coach Action. Auto-fired Workday business processes (time
off, comp change, appreciation) branch off from the verdict stage.

![Sweep Lifecycle](images/sweep_lifecycle.svg)

---

## 4. A2UI Coach Action Flow

Step-by-step trace of what happens when a manager logs a coach action
**inline in the chat window** — `lighthouse-admin` activates the
`log-coach-action` skill, `generate_a2ui` renders the `LogCoachAction`
form, the manager fills it in and clicks **Log Action**, the skill
unwraps the payload and POSTs to the `CoachingAction` BO, then confirms
back in chat. Shows the rule that A2UI pages cannot POST directly —
persistence is always the skill's job.

![A2UI Coach Action Flow](images/a2ui_coach_action_flow.svg)
