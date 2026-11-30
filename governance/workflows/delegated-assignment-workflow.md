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
| 3b HITL Approval Gate | **Inherited**, and becomes the plan review gate of 3D.4 |
| 4 Implement | **Replaced** by 4D below |
| 5 Validate | **Inherited**, applied to the integrated result |
| 6 Retrospective | **Inherited**, with the additions under 6D |

```mermaid
flowchart TD
  A[Steps 1-2: inherited] --> B[Step 3 items 1-4: inherited]
  B --> C[3D: Decompose into units\nDependencies · interfaces · placement]
  C --> D[3b / 3D.4: Plan review gate\nHuman approves]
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

1. **Units.** Each unit is something one smaller model can finish and that can be checked without running the rest. Write each unit the same way:
   - Summary
   - Goals
   - Acceptance criteria
   - Test requirements
   - Defined interfaces (the files or contracts it reads and must produce)
   - API requirements
   - Requirements carried from the parent plan. Put the full requirements into every unit. Never assume a unit can see the plan.
   - Dependencies (the units it waits for)
   - Capability needed (what kind of model can do it)
2. **Dependencies and interfaces.** Write down the order the units run in. Write the shared interfaces before the units that use them, so related units agree without talking to each other.
3. **Placement and settings.** For each unit, record which model or kind of model runs it, where it runs (local or remote), its budget, and whether it needs a human gate. A plan-wide default applies, and any unit may override it.
4. **Plan review gate** (this is Step 3b). Before anything runs, check the plan for:
   - security: what each unit may read, write and reach;
   - work that is appropriate and legal;
   - deliverables that are realistic and can be scheduled.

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
   | Failed in part | Retry with the failure given back, or split the unit further |
   | Failed in whole | See the escalation rule below |

   **Escalation rule** [2026-11-29]. A unit may fail twice on the same model. After the second failure, compare the two:
   - **The same failure both times** (the same check failed for the same reason): the model cannot do this kind of unit. Propose moving the unit up one model size, with the two failures as evidence, and wait for approval unless auto-approval was signalled (3D.4). Record the model and the kind of unit, so later plans start one size up for that kind.
   - **Different failures:** the unit or its prompt is the likely problem, not the model. Return the unit to the plan to be clarified or split.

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
- Units carry their full requirements. A smaller model sees only its own unit.
- Checking is a separate step from doing.
- Stop when a unit fails. Never pass a failure on to the units that depend on it.
- Prefer the smallest model that has been shown to do this kind of unit, and move up a size only after a recorded failure.
