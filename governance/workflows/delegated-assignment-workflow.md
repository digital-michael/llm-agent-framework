---
template-version: 0.1.0
override: replacement
extends: assignment-workflow.md
---

# Delegated Assignment Workflow

> Describes: an assignment whose implementation is split into units of work and run by smaller models acting as agents and subagents, with a more capable model planning, checking and integrating.
> Status: v0 [2026-11-29], first iterations. Mark additions and changes with `[date]`.
> Extends: [assignment-workflow.md](assignment-workflow.md). Every step not named under **Replaced** or **Added** below is followed exactly as written there.

---

## When to Use This Workflow

Use it when the work can be split into units that smaller models can each finish alone, and the goal is to run as much of the work as possible on those models. For work one agent does with the technologist, use [assignment-workflow.md](assignment-workflow.md).

The aim is to run as much of the work as possible on the smallest models able to do it: local models first, then remote. The planning model is not the target. It plans, checks and integrates. It does not do the units itself.

---

## Inherited and Replaced Steps

| Step | In this workflow |
|---|---|
| 1 Provision Files | **Inherited**, plus the domain's delegation procedure (if the domain has one) |
| 2 Resolve README | **Inherited** |
| 3 Assignment Intake | **Inherited** through item 4 (Refinement); item 5 (Plan) is **replaced** by 3D below; item 6 (Testing requirements) is **inherited** and applies to every unit |
| 3b HITL Approval Gate | **Inherited**, and becomes the plan review gate of 3D.5 |
| 4 Implement | **Replaced** by 4D below |
| 5 Validate | **Inherited**, applied to the integrated result |
| 6 Retrospective | **Inherited**, with the additions under 6D |

```mermaid
flowchart TD
  A[Steps 1-2: inherited] --> B[Step 3 items 1-4: inherited]
  B --> C[3D: Decompose into units\nDependencies · interfaces · placement]
  C --> D[3b / 3D.5: Plan review gate\nHuman approves]
  D --> |Changes needed| C
  D --> |Approved| E[4D: Dispatch units\nIn dependency order, parallel where possible]
  E --> F[4D: Verify each unit separately\nClassify the outcome]
  F --> |Failed| E
  F --> |All accepted| G[4D: Integrate and roll up]
  G --> H[Step 5: inherited]
  H --> I[Step 6 + 6D: Retrospective]
```

---

## Step 3D: Decompose the Plan

Replaces item 5 of Step 3. The more capable model writes the plan and splits it into units. Apply first-principles reasoning and separation of concerns, as in the base workflow.

1. **Units, shaped to a model tier.** Each unit is something one model can finish and that can be checked without running the rest. Size and scope each unit for the kind of model expected to handle it. Low-decision work goes to the smallest models. Assembling work to a plan, integrating, verifying and evaluating end to end go to progressively larger ones. The planning model makes the first plan and does the final verification. Keep splitting a unit until its brief is enough for its tier.
2. **The unit brief.** A worker gets a definition of its own unit, never the whole plan. Write every brief the same way:
   - the unit of work to execute, as text or a link to its ticket
   - summary, goals, and known tasks to complete
   - workflows, use cases and test cases, where they apply
   - acceptance criteria
   - scope and not in scope, where it helps
   - defined interfaces and API requirements: the files and contracts it reads and must produce, as a list of files
   - a reference to the parent task, to consult for scope if needed

   The planner also records, but does not send, each unit's dependencies (the units it waits for) and the capability it needs (its tier).
3. **Dependencies and interfaces.** Write down the order the units run in. Write the shared interfaces before the units that use them, so related units agree without talking to each other.
4. **Placement and settings.** For each unit, record which model or kind of model runs it, where it runs (local or remote), its budget, and whether it needs a human gate. A plan-wide default applies, and any unit may override it.
5. **Plan review gate** (this is Step 3b). Before anything runs, check the plan for:
   - security: what each unit may read, write and reach;
   - work that is appropriate and legal;
   - deliverables that are realistic and can be scheduled;
   - **requirement coverage** [2026-11-29]: every requirement of the plan appears in the acceptance criteria of at least one unit, and a requirement that spans units (for example "every error names its line") appears in each unit it touches, copied in as one line. The planner keeps this requirement-to-unit list. The roll-up check reads it, so a requirement dropped during decomposition is found there.

   Hard limits are enforced in code. A model's review is advice. A human approves every plan. Auto-approval is allowed only when a human has explicitly signalled it for this plan.

---

## Step 4D: Dispatch, Verify, Integrate

Replaces Step 4. The planning model runs this loop. It does not do the units itself.

1. **Dispatch.** Start every unit whose dependencies are met. Run units in parallel wherever the machines allow, local and remote.
2. **Verify separately.** Check each result in its own step, against the unit's acceptance criteria and tests. A unit's own claim to be done does not count.
3. **Classify** every result, both per unit and for the roll-up:

   | Outcome | Next |
   |---|---|
   | Accepted | Feed it to the units that wait on it |
   | Accepted, needs harmonizing | Reconcile it with related units against the shared interfaces |
   | Failed in part | See the escalation rule below |
   | Failed in whole | See the escalation rule below |

   **Escalation rule** [2026-11-29]. The rule keeps a first failure from wasting time and a second from wasting work.
   - **Zero value: one shot.** The result is empty, the model lost its context, or it contributed nothing meaningful. Do not retry on the same model; move the unit up one tier.
   - **Partial: a second shot that continues.** The result is, say, 80% done. Send the same model a continuation, not a restart. Give it what it delivered, plus a definition of what is missing (the failed criteria, in the brief's terms), and have it pick up where it left off.
   - **Partial again: repair one tier up.** Hand what was delivered, the brief and the definition of what is still missing to the next tier up, to repair rather than redo.
   - **Fundamentally wrong:** if the delivered work is judged wrong at its root (wrong approach, wrong interface), discard it and give the brief to the next tier up as new work. If the next tier fails the same way, return the unit to the plan to be clarified or split.

   Moving up a tier follows the plan's gating setting: propose it and wait for approval, unless auto-approval was signalled (3D.5). Record the model, the kind of unit and the shot that failed, so later plans can start that kind of unit one tier up.

4. **Record** for each unit: its outcome, the number of retries, the model that did the work, where it ran (local, remote or the planning model), and the run's environment. When the planning model takes over a unit, record why.
5. **Integrate.** When every unit has been accepted, assemble the result, run the full tests, and classify the roll-up as a whole.

For changes inside a unit, the iterative loop of [assignment-iterative-process.md](assignment-iterative-process.md) still applies to whoever reviews and applies that unit's output.

---

## Step 6D: Retrospective Additions

On top of Step 6:

- **Share of work by placement.** What fraction of the units ran locally, ran remotely, or fell back to the planning model, and why. A growing share for the planning model is a finding to explain. Do not paper over it.
- **Unit sizing.** Which units were too big or too small for the models that ran them.
- **Settings to promote.** Settings that kept the same meaning across plans become documented, fixed settings.

---

## Key Principles

- The base workflow's principles hold, including its hard gates.
- A worker gets its unit's brief, not the plan. Decompose until the brief is enough for the tier it targets.
- Checking is a separate step from doing. Whoever checks a unit gets the same acceptance criteria as the worker.
- Stop when a unit fails. Never pass a failure on to the units that depend on it.
- Shape work to the smallest tier shown to handle it. Move up a tier only after a recorded failure, and carry the delivered work up with it.
