# NAVARIS Delivery & Decision Framework (N-DDF)

**Document ID:** NAV-DOC-METHOD-001  
**Version:** 1.0  
**Status:** CONTROLLED BASELINE — pending owner ratification before being labelled formally adopted  
**Owner:** NAVARIS Business Operations & Development  
**Applies to:** Consulting, operations improvement, business intelligence, financial analysis, training, opportunity qualification, and supervised agent-assisted delivery  
**Review trigger:** Annual review, material service change, control failure, or change to a governing formula/workflow  
**Language:** This is the governing methodology. Engagement deliverables may be Arabic, English, or bilingual as agreed in the engagement charter.

> **Relationship and IP notice:** N-DDF is an original NAVARIS operating framework informed by publicly described professional practices in structured problem solving, executive communication, risk management, investment analysis, and value realization. It does not reproduce confidential methods, templates, or intellectual property. NAVARIS is not affiliated with, endorsed by, or acting for McKinsey & Company, BCG, Bain, BlackRock, or any standards body. BlackRock is an investment manager, not a management-consulting firm; references to investment discipline mean general public principles such as risk awareness, liquidity, scenarios, and stewardship—not proprietary BlackRock processes.

---

## 1. Purpose and governing rule

N-DDF defines one repeatable way to convert a client question into an evidence-backed decision, an executable plan, and a measured result. It combines consulting problem-solving discipline with investment-style attention to downside, liquidity, assumptions, and monitoring. It is designed for NAVARIS and does not imply that any named firm uses this exact process.

**North-star rule:**

> **Decision → Evidence → Analysis → Options → Recommendation → Execution → Verified value**

Every material conclusion must be traceable through:

> **FACT → SOURCE → CALCULATION (if applicable) → ASSUMPTION → INTERPRETATION → RISK → ACTION**

No deliverable is complete merely because it is polished. It must answer a defined decision, state what is known and unknown, show why the recommendation follows from the evidence, identify accountable owners, and define how outcomes will be measured.

## 2. Operating principles (non-negotiable)

1. **Start with the decision, not the tool.** Define the decision-maker, decision required, deadline, and consequence of delay.
2. **Structure before analysis.** Decompose the problem into mutually understandable questions; test whether the issue tree covers the decision without overlap or material gaps.
3. **Hypotheses are testable, not conclusions.** Record each hypothesis, evidence needed, test, result, confidence, and disposition.
4. **Evidence before assertion.** Label material statements as FACT, CLIENT-REPORTED, INFERENCE, ASSUMPTION, or UNKNOWN. Cite the source and date for external facts.
5. **Use deterministic calculations.** Formula-based outputs come from versioned code or controlled workbooks, with units, currency, period, inputs, formula, and validation status shown.
6. **Separate scenarios and states.** Actual, forecast, target, estimate, and realized benefit are distinct. Missing data is NOT AVAILABLE / NOT CALCULABLE, never silently zero.
7. **Consider downside and liquidity.** Show downside, reversibility, timing, funding/cash implications, and material dependencies—not only expected upside.
8. **Recommend an action, not just an observation.** Each recommendation has an owner, due date, KPI, required resources, risk, and next decision gate.
9. **Human accountability is explicit.** Agents may research, classify, calculate, summarize, and draft; an authorized human owns consequential decisions and external actions.
10. **Protect client information.** Use minimum necessary data, approved storage, access controls, retention limits, and synthetic/redacted examples in this public repository.
11. **Track value to evidence.** Label benefits as potential, forecast, committed, realized, or cash collected, with measurement method and proof.
12. **Improve through learning.** Close engagements with outcome review, client feedback, lessons, and controlled updates to playbooks.

## 3. Client and engagement structure

Use this hierarchy for ownership, permissions, work allocation, and reporting:

```text
NAVARIS
└── Client account / client group
    ├── Parent or lead client (if designated)
    ├── Related client entities / participating stakeholders
    └���─ Engagement (one agreed scope and commercial mandate)
        └── Workstream (a distinct question or deliverable)
            └── Task (one owner, due date, acceptance criteria, status)
```

A **parent/lead client** is an administrative and coordination role; it does not automatically grant authority to disclose one related entity's confidential data to another. Record the contracting entity, authorized sponsor, data owners, decision rights, and permitted recipients in the engagement charter. Every task must have one accountable owner even when several agents or people contribute.

## 4. Standard engagement lifecycle and gates

| Stage | Required work | Minimum evidence / artifact | Exit gate |
|---|---|---|---|
| **0 — Qualify & accept** | Confirm fit, authority, independence/conflict, capacity, commercial path, and data/privacy constraints. | Qualification record; conflict check; initial risk screen. | **ACCEPT / HOLD / DECLINE** with named reason and approver. |
| **1 — Contract & charter** | Agree sponsor, decision, scope, exclusions, deliverables, schedule, fees/payment basis, roles, data access, and change control. | Signed/approved agreement as applicable; engagement charter; RACI. | Scope and authority are clear; no work beyond approved mandate. |
| **2 — Frame the problem** | Establish decision question, baseline, success measure, constraints, issue tree, and prioritized hypotheses. | Problem statement; issue tree; hypothesis log; initial workplan. | Sponsor confirms the problem and decision to be addressed. |
| **3 — Collect & validate evidence** | Request, inventory, source, date, and quality-check data; reconcile contradictions; protect sensitive information. | Data request list; evidence register; data-quality and gap log. | Evidence is sufficient for analysis, or gaps are explicitly accepted as limitations. |
| **4 — Analyze & test** | Run relevant market, customer, operational, organizational, financial, and risk analyses; test hypotheses; model scenarios. | Reproducible analysis; calculation register; scenario and sensitivity outputs; QA record. | Material claims, formulas, and assumptions pass review; unresolved issues are visible. |
| **5 — Synthesize & decide** | Develop real alternatives, evaluate trade-offs, recommend one or a staged choice, and state conditions that would change the answer. | Decision package; options matrix; risk register; recommendation rationale. | Independent challenge/QA completed; decision-maker receives a clear choice. |
| **6 — Mobilize** | Convert the decision into initiatives, accountable owners, milestones, resources, dependencies, and KPIs. | 30/60/90-day or agreed implementation plan; benefits baseline; governance cadence. | Sponsor accepts owners, resources, and review cadence. |
| **7 — Realize & close** | Track implementation, adoption, leading/lagging indicators, benefits evidence, exceptions, and handover. | Benefits tracker; closure report; client feedback; lessons learned. | Outcomes and remaining risks are recorded; work is formally closed or renewed. |

**Gate statuses:** **GO** = evidence and authority support proceeding; **HOLD** = a named material input, approval, or control is missing; **KILL / DECLINE** = a defined criterion fails or the engagement has no defensible path. Record rationale, approver, date, and next action for every gate.

## 5. Analysis design standard

Select methods based on the question and data—not to make a report look sophisticated. Examples include issue trees, process mapping, customer/market segmentation, unit economics, working-capital and cash-cycle analysis, scenario/sensitivity analysis, risk assessment, root-cause analysis, KPI trees, and implementation readiness. Use named strategic frameworks (for example PESTEL, Five Forces, SWOT, Balanced Scorecard, or NPV/IRR) only when their assumptions and limitations are appropriate and explained.

For every quantitative output, retain:

- Source or source record for every input; extraction date and as-of date.
- Definition, unit, currency, period, entity scope, and any normalization.
- Formula name/version, calculation timestamp, and reproducible calculation.
- Assumptions, exclusions, sensitivity range, and confidence/limitations.
- Reconciliation or validation checks and reviewer disposition.

For every recommendation, test at minimum: expected value, downside, cash timing, affordability/funding, reversibility, implementation capability, legal/regulatory or contractual dependencies, and the evidence that would invalidate the recommendation. Do not present an illustrative threshold as a universal rule; identify its authority, scope, and approval status.

## 6. Executive report standard (decision-first)

Client-facing reports follow this sequence unless the charter specifies otherwise:

1. **Cover and control:** client/entity, engagement, title, version, status (DRAFT / REVIEWED / APPROVED), author/reviewer, date, as-of date, confidentiality classification.
2. **Executive decision summary:** decision required, recommendation, expected outcome, key conditions, principal downside, and next action. Put the conclusion first; do not hide a HOLD behind optimistic prose.
3. **Situation and objective:** what prompted the work, agreed scope, baseline, and what is out of scope.
4. **Key findings:** prioritized findings, each supported by evidence and implication.
5. **Analysis and options:** method, assumptions, scenario ranges, trade-offs, and why rejected options were not selected.
6. **Recommendation:** what to do, why now, prerequisites, owner, resources, timing, and risks/mitigations.
7. **Implementation and value tracking:** workplan, decision rights, KPI definitions, baseline/target, cadence, and benefits evidence.
8. **Limitations and open questions:** missing or conflicting data, reliance, uncertainty, and what would change the conclusion.
9. **Appendices:** source/evidence register, calculation detail, definitions, risk register, and technical material.

Use concise headlines that state the insight rather than a topic label. Make every chart answer a question and identify source, period, units, and caveat. Drafts must be visibly marked **DRAFT — NOT FOR EXTERNAL RELIANCE** until approved. A report does not constitute audit assurance, legal advice, investment advice, certification, or a guarantee of results unless a separate authorized mandate explicitly provides otherwise.

## 7. Role and decision-rights model

| Role | Accountability |
|---|---|
| **Engagement sponsor / lead client** | Confirms decision, scope, access, and client-side decisions; not automatically authorized for every related entity's data. |
| **Engagement lead (NAVARIS)** | Owns scope, plan, client coordination, quality, escalation, and delivery acceptance. |
| **Workstream owner** | Owns analysis, evidence trail, schedule, risks, and workstream acceptance criteria. |
| **Specialist / agent** | Produces a bounded analysis or draft under an approved task; declares sources, uncertainty, and tool limitations. |
| **Independent QA reviewer** | Challenges arithmetic, evidence, assumptions, consistency, completeness, and control compliance; does not approve their own material calculation. |
| **Authorized NAVARIS owner** | Approves defined external actions, commercial commitments, purchases, bids, contracts, investments, and release of sensitive deliverables. |
| **Client decision-maker** | Makes the client's business decision and accepts the implementation mandate/resources. |

The accountable human and approval record must be captured in the system of record. Agent names in a design document do not prove that agents are deployed, autonomous, or authorized.

## 8. Automation and human-control policy

Automation may start a workflow, create/update internal task records, validate schemas, run deterministic calculations, flag stale/missing evidence, assemble drafts, and notify an internal owner. It must be idempotent where possible, log run ID/state/errors, enforce permissions and duplicate guards, and provide a safe manual fallback.

The following always require explicit, recorded human approval before execution: external communications; tender/RFQ submissions; binding or client-facing quotations; contract or partner commitments; purchases, investments, payments, or movement of funds; publication of claims; access or disclosure of confidential client information; and recognition of collected cash. No system may infer approval from silence, a generated draft, a match score, or a successful CI run.

## 9. Quality assurance and acceptance criteria

A deliverable passes QA only when all applicable checks below are resolved or explicitly accepted by the named reviewer:

- **Decision fit:** answers the agreed question, within scope, for the correct decision-maker and as-of date.
- **Evidence:** material factual claims have traceable sources; facts, client reports, inferences, assumptions, and unknowns are distinguishable; conflicts are preserved and explained.
- **Calculation:** formulas, units, periods, currencies, inputs, edge cases, and missing-data behavior are checked independently; totals reconcile where applicable.
- **Logic:** issue tree and hypotheses connect evidence to findings, options, and recommendation; counter-evidence is considered.
- **Risk:** downside, dependencies, uncertainty, privacy, and implementation risks are disclosed with actions/owners.
- **Execution:** actions have owners, due dates, acceptance criteria, KPI, and review cadence.
- **Communication:** executive summary is decision-first; visuals are legible and sourced; status and limitations are explicit.
- **Governance:** approvals, version, review evidence, and client distribution are recorded; no unapproved external action occurred.

A critical error in source attribution, arithmetic, client identity, scope, confidentiality, or approval status is a **STOP-SHIP** defect until corrected and re-reviewed.

## 10. Standard records and version control

Maintain, in the approved system of record, one engagement charter, one task/workplan register, one evidence register, one hypothesis/issue log, one assumptions and decisions log, one calculation/model register (where applicable), one risk/issue register, one approval/audit log, and one benefits/KPI tracker. Avoid parallel “master” registries that can diverge; link records by stable IDs.

Version controlled artifacts with ID, owner, version, status, effective date, and change note. Material changes to methods, formulas, schemas, agent prompts, workflows, or approval rules require impact assessment, regression tests where applicable, reviewer approval, and migration/rollback notes. Archive retired versions; do not silently overwrite evidence or prior decisions.

## 11. Outcome scorecard

Agree a small set of measures at engagement start. Use leading and lagging measures together; do not claim causation solely from correlation.

| Dimension | Example measure | Control |
|---|---|---|
| Client outcome | Decision implemented; target KPI movement; adoption | Baseline, owner, period, and source agreed in charter. |
| Value realization | Potential / forecast / committed / realized benefit | Keep categories separate; document attribution and proof. |
| Delivery | Milestone reliability; time to decision; rework | Define denominator and treatment of paused/scope-changed work. |
| Quality | QA pass rate; material defects; evidence coverage | Retain review record; never hide failures in an aggregate score. |
| Risk & control | Open high risks; approval-gate compliance; data incidents | Escalate immediately under applicable policy. |
| NAVARIS commercial health | Contracted, invoiced, receivable, and cash collected | Keep each state separate; cash collected only when verified and approved. |

## 12. Adoption, exceptions, and change control

This version is the proposed controlled baseline for NAVARIS delivery. **Formal adoption requires the owner to approve the version, effective date, applicable service lines, and exception authority in a recorded decision.** Until that decision is recorded, teams may pilot the framework under supervision but must not claim it is formally adopted or externally certified.

An exception must state the requirement, reason, affected client/workstream, risk, compensating control, approving owner, expiry/review date, and evidence. No exception may waive legal obligations, confidentiality protections, or required human approval for consequential external actions. Update this document through a reviewed change; add the change to the revision history below.

### Revision history

| Version | Date | Change | Approval |
|---|---|---|---|
| 1.0 | 2026-11-30 | Initial controlled baseline drafted for owner ratification. | Pending |

## 13. Relationship to existing NAVARIS documents

This document is the service-delivery method standard. Use it with, and do not silently replace:

- `docs/workflows/NAVARIS_MASTER_WORKFLOW.md` — opportunity-to-cash operating workflow and task statuses.
- `docs/task-operating-system.md` — task object, lifecycle, assignment, and agent routing.
- `docs/NAVARIS_METHODOLOGY_ARCHITECTURE_v1.md` — service-line methodology map and background references; reconcile material differences through change control.
- `docs/STRATEGIC_MASTER_AI_STANDARD.md` — strategic analysis and AI-specific decision controls.
- `docs/GOVERNANCE.md` — evidence, calculation, privacy, human-gate, and audit policies.
- `docs/PRODUCTION_READINESS_GATES.md` — software release and operational-readiness evidence.

Where these documents conflict, stop and raise a documented governance issue; do not assume that the newest or most detailed file automatically overrides a safety, legal, client-contract, or owner-approval control. The authorized owner resolves the conflict through a versioned decision.
