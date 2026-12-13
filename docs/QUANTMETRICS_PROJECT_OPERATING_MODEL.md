# QuantMetrics Project Operating Model

**Status:** working agreement, v1.0  
**Owner:** Roelof Gootjes (Product Owner)  
**Project lead:** GPT (roadmap, research design and task definition)  
**Applies to:** QuantOS / QuantMetrics software development and quantitative research  
**Last updated:** 13 December 2026

## 1. Purpose

This document is the project-level source of truth for direction, phases, sprint planning and the responsibilities of GPT, Claude and Cursor.

QuantMetrics exists to build a reproducible, auditable and operationally survivable trading research and execution system. A strategy is not considered successful because it is implemented or because one backtest looks good. It must survive controlled validation, realistic costs, risk constraints and forward observation.

> We do not claim edge; we build the system that proves it.

## 2. Where project status lives

- This document owns the **long-range route, phase gates and team working agreement**.
- GitHub Issues own **individual work items, owners, scope, acceptance criteria and status**.
- GitHub pull requests own **implementation, review, CI evidence and commit history**.
- QuantResearch experiment records own **hypotheses, preregistration, runs, metrics and research decisions**.
- Chat is for discussion and decisions. A durable priority, scope change, phase decision or research conclusion must be copied to its proper source above.

Do not create a second active roadmap in a chat, agent prompt or sprint note. Update this document when the route or phase gate changes. Sprint notes may link to issues, but do not replace the roadmap.

## 3. Product outcome and research standard

The product outcome is not “an ML model that trades.” It is a system that can answer, with traceable evidence:

1. What exact decision process was tested?
2. What data, execution assumptions, costs and account rules were used?
3. How did the complete baseline and candidate perform on chronologically unseen data?
4. Where did signals pass, get blocked, fail to fill or close?
5. What evidence supports promotion, rejection, further research or a block?

Every strategy hypothesis starts as unproven. ML is retained only if it adds measurable value over a simpler baseline. A rejected or inconclusive result is a valid research outcome and must be recorded.

## 4. Roadmap

The project advances through evidence gates. Work may be done in parallel only when it does not contaminate comparisons or bypass a gate.

| Phase | Outcome | Exit evidence |
|---|---|---|
| **0. Project control and workflow safety** | One current roadmap, usable work board, clear agent roles and safe automation/review routes. | Current state is reconciled; blocking workflow defects are resolved or explicitly isolated; tasks have IDs, owners and acceptance criteria. |
| **1. Research protocol ready** | The XAUUSD research question, data source, event definition, features, labels, costs, risk profile, splits and criteria are fixed before evaluation. | Reviewed preregistration; data and event contracts; no unresolved look-ahead or label ambiguity. |
| **2. Baseline established** | A deterministic, non-ML reference is evaluated through the same decision and execution measurement path. | Reproducible baseline runs, cost-aware results, sample and regime diagnostics, and a documented decision. |
| **3. ML incremental value tested** | A limited supervised model is compared with the frozen baseline; only the ML contribution changes. | Chronological out-of-sample comparison, leakage checks, uncertainty and robustness analysis, and a documented GO_RESEARCH, REVISE, REJECT or BLOCKED decision. |
| **4. Forward paper validation** | The frozen candidate is observed prospectively on demo/paper execution. | Signal-to-fill reconciliation, realized spread/slippage and risk-rule evidence across the predeclared observation window. |
| **5. Propfirm suitability assessment** | The validated candidate is assessed against a selected, versioned propfirm profile. | Path-based simulations and forward evidence against the profile's actual constraints; explicit approval to proceed to the next risk stage. |
| **6. Capital deployment decision** | Any use of real capital is a separate, explicit owner decision. | Written risk limits, operational readiness and Roelof's explicit authorization. No automated promotion to live trading. |

A phase may be **NOT STARTED, IN PROGRESS, BLOCKED, PASSED or REJECTED**. “PASSED” means the phase's documented gate was met; it does not guarantee future profitability.

### Current position

On adoption of this model, GPT must reconcile the live repository, open PRs, experiment registry and recent decisions, then record the actual status of each phase. Do not infer completion from an old roadmap or a merged software PR. Known workflow or research items must be mapped to a GitHub issue before they become sprint commitments.

The next planning action is to establish Phase 0 status, select the single most important blocker, and define the first sprint goal. The latest status in the relevant GitHub issue/PR and experiment records takes precedence over this starter text.

## 5. Two workstreams

### A. Software and workflow

Build only the infrastructure needed to make the current roadmap gate reliable, observable and reproducible. Examples include data contracts, event correlation, risk guards, test coverage and safe workflow automation.

A software task can pass review while the strategy it enables is rejected. Software completion never promotes a strategy.

### B. Quantitative research

Use one hypothesis per experiment, a registered baseline, controlled changes and chronologically valid evaluation. The research record must preserve the question, protocol, run IDs, metrics, limitations and decision.

Research completion does not mean “positive result.” It means the registered test was executed and interpreted without moving the goalposts.

## 6. Sprint cadence and work limits

Use a lightweight, asynchronous **two-week sprint**. Calendar dates are set at sprint planning; this document does not imply a standing meeting schedule.

### Sprint planning

Choose one sprint goal that advances a named roadmap phase. Select only ready tasks that support that goal. A sprint may include a software task and a research task when their dependencies and evidence remain independent.

### During the sprint

- Keep at most **one primary implementation task** and **one primary research experiment** in progress.
- Make blocked work visible immediately, with the blocking decision or dependency.
- Do not silently add scope. Re-plan when an urgent defect or new evidence changes priority.
- Provide one concise asynchronous status: completed, next, blocked, and decision needed.

### Sprint review and close

For each item, record its result, evidence, remaining limitation and next action. Update GitHub Issues, PR links and the experiment record. Update the roadmap phase status only when its exit evidence has been reviewed.

A sprint may finish with an inconclusive experiment or a blocked task. Never change a research threshold after seeing the result merely to make the sprint appear complete.

## 7. Definition of ready and done

### A work item is ready when it has

- a unique issue/task ID and roadmap phase;
- one concrete objective and a clear reason it matters now;
- owner, dependencies and allowed scope;
- acceptance criteria and required evidence;
- relevant research protocol or design review, when applicable;
- risk level and stop/escalation conditions.

If any of these are missing, GPT prepares the task before Cursor starts.

### Software task is done when

- implementation matches the approved scope;
- required tests/checks and their results are reported;
- Claude's independent review is resolved at the reviewed commit;
- the PR, commit SHA, changed files, limitations and status are recorded;
- GPT records the outcome and next step.

Only Roelof authorizes a merge where owner approval is required. No agent approves its own work or deploys live trading.

### Research task is done when

- the registered protocol and exact run artifacts are linked;
- data, cost, execution and risk assumptions are reported;
- baseline/candidate comparison and diagnostics are complete;
- limitations and decision are documented in QuantResearch;
- GPT records the next research action without implying unsupported edge.

## 8. Role-specific standing actions

### Roelof — Product Owner and risk authority

- Sets business priorities and resolves trade-offs that affect scope, time or capital.
- Approves material architecture changes and any real-capital or live-trading decision.
- Reviews sprint goal, phase-gate decisions and PRs requiring owner approval.
- Does not need to review routine implementation steps unless a decision is escalated.

### GPT — Project lead and research lead

At the start of a work session:
1. Read this operating model and verify the current source of truth.
2. Summarize the current phase, sprint goal, in-progress work and blockers.
3. Identify the next highest-priority task and explain its roadmap connection.
4. Check that the task is ready before handing it to Cursor or Claude.

For every handoff:
- provide the task ID, objective, why now, phase, dependencies, scope, acceptance criteria, required checks/evidence, risk, stop conditions and deliverables;
- name whether it is software work, research work or a gate decision;
- keep one source of truth and link relevant issues, PRs and experiments.

At task or sprint close:
- reconcile implementation/review/research evidence with the issue;
- update the phase or sprint status only from evidence;
- record decisions, blockers and the next concrete action;
- escalate to Roelof only for owner decisions, material scope/architecture changes, costs or capital.

GPT may direct and assess work but must not claim independent approval of its own implementation or claim an edge without evidence.

### Claude — Independent technical and research auditor

Before review:
- read the issue/task, this operating model, relevant protocol and exact commit under review;
- assess against the frozen scope and acceptance criteria;
- for consequential changes, review the design before implementation starts.

In review:
- report verdict, reviewed SHA, evidence, critical/major/minor findings, missing checks, required fixes and limitations;
- challenge data leakage, execution realism, risk behavior, security and scope where relevant;
- distinguish code quality approval from research validity and strategy promotion;
- do not expand scope without evidence, modify the implementation or approve a new commit without reviewing it.

At a sprint gate, Claude may flag insufficient evidence. GPT owns roadmap updates; Roelof owns product and capital decisions.

### Cursor — Implementer

Before implementation:
- read the task, this operating model and applicable repository instructions;
- confirm scope, dependencies and acceptance criteria;
- stop and report if the requested task conflicts with the approved protocol or cannot be completed within scope.

During and after implementation:
- work on a separate branch and keep changes within allowed files;
- run the required checks and report exact outcomes;
- open a draft PR, report branch, PR, head SHA, changed files, known limitations and deviations;
- address review findings within the task and re-run affected checks;
- do not change research parameters, weaken checks, approve your own PR, merge independently or initiate live trading.

## 9. Standard status formats

### Sprint status

```text
sprint:
phase:
sprint_goal:
done:
in_progress:
blocked:
evidence_or_links:
decision_needed_from_roelof:
next_action:
```

### Task handoff

```text
task_id:
type: SOFTWARE | RESEARCH | GATE
roadmap_phase:
objective:
why_now:
owner:
dependencies:
scope:
acceptance_criteria:
required_evidence:
risk_and_stop_conditions:
deliverables:
```

### Closeout

```text
task_id:
status: DONE | BLOCKED | REJECTED | INCONCLUSIVE
evidence:
limitations:
issue_pr_experiment_links:
roadmap_effect:
next_action:
owner_decision_needed:
```

## 10. Priority and change control

Order work by:

1. Safety, data integrity, reproducibility or workflow defects that block trusted evidence.
2. The current phase's exit criteria.
3. Tasks that unblock a registered experiment or required measurement.
4. Reliability and maintainability needed for the next gate.
5. Longer-term product expansion.

A new strategy idea, feature or model is captured in the backlog first. It enters a sprint only after GPT explains its phase connection and Roelof accepts a priority change when it displaces committed work.

Change this operating model only through an explicit decision recorded in the project. Preserve the audit trail for changed research rules and never rewrite old results as if the new rule had applied.
