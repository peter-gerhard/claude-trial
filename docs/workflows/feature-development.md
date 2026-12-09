# Feature development workflow

A phase-based workflow for building one named feature together: the feature's
[Pilot](../../AGENTS.md#roles) and a development agent move from problem to accepted implementation through
versioned artifacts. The Pilot's understanding and explicit decisions govern progress.

**Status: trial run.** This workflow has not yet been used. The first feature run
through it records friction (see [Trial run: friction log and retrospective](#trial-run-friction-log-and-retrospective))
and ends with a retrospective that revises this document.

## In Scope

- Named features for which the Pilot explicitly activates this workflow.
- Agreeing on behaviour, domain language, design, delivery and acceptance.
- Versioned artifacts and traceability proportional to the change.

## Out of Scope

- Activation by discussing this workflow or by encountering a feature request.
- Ceremonies for ordinary fixes outside this workflow.
- Prioritisation across several features (deferred until after the trial run).
- Implicit permission to implement, merge, deploy, close issues or adopt the
  workflow outside this repository.

## Authority

This section is the single source for what requires the Pilot's explicit instruction
in this workflow. Other documents link here instead of restating it.

| Action | Authorised by |
| --- | --- |
| Activate the workflow for a feature | The Pilot, naming the feature. |
| Move to the next phase | The Pilot's explicit transition instruction. The agent may suggest that a phase looks covered. |
| Combine phases | The Pilot, explicitly; usually decided in chat. |
| Create or update the Feature Brief (issue body) | The Pilot's explicit request. A request to create the issue includes writing the brief from current understanding. |
| Create or update a phase comment | The Pilot's explicit request, or a phase transition (which authorises the outgoing phase's summary). Provisional summaries may be requested without advancing. |
| Edit feature artifacts in `docs/features/` | Autonomous within the current phase. |
| Append to the friction log | Autonomous. |
| Implement code | Transition to phase 6. |
| Open a separate design PR | The Pilot's decision at the end of phase 5. |
| Fold review fixups and force-push once | The Pilot's merge instruction (see [PR review](pr-review.md#after-approval)). |
| Replace a merged branch's links in the issue with commit-pinned links | The Pilot's merge instruction for that branch. |
| Change an agreed behaviour, scope or design | The Pilot's decision after the agent explains the impact. |
| Merge, deploy, close the issue | The Pilot's explicit instruction, each separately. |

Feedback, approval of an artifact or green checks alone authorise neither issue
updates nor transitions.

## Records

- **Feature Brief** (issue body): problem, intended outcome, scope, non-goals,
  constraints and open questions.
- **Phase comments** (issue): one comment per phase, titled `Phase N — <name>`.
  When phases are combined, one comment holds one `Phase N — <name>` heading per
  phase. Each phase section records
  findings, agreed decisions, open `TBD`s with their destination, and artifact links.
  The issue has no "current phase" field; the sequence of summaries shows progress.
- **Feature artifacts** (repository): `docs/features/<n>-<short-name>/README.md`,
  where `<n>` is the unpadded issue number. Split into `scenarios.md`, `domain.md`,
  `design.md` or `validation.md` only when the single file becomes hard to read.
  Do not create empty files to represent phases.
- **Friction log and retrospective**: `docs/features/<n>-<short-name>/retrospective.md`
  (trial run only).

`TBD` is valid in every phase. Name where a deferred question will be resolved;
do not silently substitute an assumption for agreement.

## Phases

Actors are the Pilot and the development agent. "Agent" here means the development
agent, not any AI the product uses at runtime. In every phase the agent may
suggest that the exit checklist is met; only the Pilot moves on.

### 1. Problem and scope

| | |
| --- | --- |
| Input | The Pilot's description, existing evidence. |
| Actor | The Pilot and agent in conversation. |
| Output | Feature Brief in the issue body (on request). |

Exit checklist:
- [ ] Problem and intended outcome are stated in one or two sentences each.
- [ ] Scope and non-goals are listed.
- [ ] Constraints are known; open questions have a destination phase.

### 2. Scenarios and behaviour

| | |
| --- | --- |
| Input | Feature Brief. |
| Actor | The Pilot and agent; agent writes. |
| Output | Scenarios (`F<n>-S01`…) and acceptance criteria (`F<n>-AC01`…) in the feature artifact. |

Describe normal paths, meaningful alternatives and consequential failures as
short Markdown examples. Use Given/When/Then when it helps; it is not required.
Use a Mermaid flow only where branching is hard to follow in prose.

Exit checklist:
- [ ] Every in-scope outcome has at least one scenario.
- [ ] Consequential failures have scenarios.
- [ ] Each acceptance criterion is observable from outside the code.
- [ ] No open `TBD` hides materially different expected behaviour.

### 3. Domain modelling

| | |
| --- | --- |
| Input | Scenarios, existing glossary. |
| Actor | The Pilot and agent; agent writes. |
| Output | Concepts, relationships, invariants (`F<n>-INV01`…) and lifecycles in the feature artifact; new shared terms proposed for `docs/domain/glossary.md`. |

Notation, as a reading aid: concepts in bold (**Candidate**), states in code
(`rejected`), actions in italics (*apply*). Use Mermaid entity or state diagrams
where useful. Model only what the feature needs.

Exit checklist:
- [ ] Every term used in scenarios is defined.
- [ ] Scenarios use the model's terms consistently.
- [ ] Invariants referenced elsewhere have IDs.
- [ ] Lifecycles of stateful concepts are explicit.

### 4. Solution design

| | |
| --- | --- |
| Input | Scenarios, acceptance criteria, domain model, [design principles](../design-principles.md). |
| Actor | Agent proposes; the Pilot and agent decide tradeoffs. |
| Output | Design in the feature artifact; lasting choices as a decision record in `docs/decisions/`. |

The agent proposes the simplest viable approach and meaningful alternatives, then
walks through the scenarios against it. The design covers, at each meaningful
boundary:
- where each part runs, what starts and stops it, what calls it and what it calls;
- what state and credentials it owns;
- failure handling and retries;
- which responsibilities are deterministic code and which are runtime AI,
  decomposed until ownership is clear;
- contracts and schemas where precision matters.

Use Mermaid component and sequence diagrams where useful. This phase satisfies
the [architectural agreement](../../AGENTS.md#architectural-agreement) for the feature.

Exit checklist:
- [ ] The Pilot can explain the main path, the boundaries and the main tradeoff.
- [ ] Every scenario is traced through the design.
- [ ] Every new component or dependency is explicitly agreed.
- [ ] Remaining `TBD`s are deferred with a destination.

### 5. Validation and delivery planning

| | |
| --- | --- |
| Input | Acceptance criteria, design. |
| Actor | Agent proposes; the Pilot agrees. |
| Output | Validation map and ordered slice list in the feature artifact. |

The validation map states, per acceptance criterion, how it will be shown: test,
inspection or walkthrough. Each slice names its outcome, the criteria it covers,
its verification and its dependencies. Plan slices, not functions.

A technical spike is proposed only for a blocking uncertainty, with a question,
scope and stopping condition. Spike findings may reopen design; spike code is not
automatically production code.

Exit checklist:
- [ ] Every acceptance criterion has a verification method.
- [ ] The first slice is small enough to review in one sitting.
- [ ] Slice order and dependencies are explicit.
- [ ] The Pilot has decided whether the design gets its own PR.

**Design review.** If the Pilot wants a separate design PR, the agent opens it
from the design branch with the feature artifacts of phases 2–5 and any decision
records. It is reviewed and merged following [PR review](pr-review.md). Feature
artifacts on `main` are proposals until implemented; shared documentation stays
unchanged. Without a design PR, the design commits lead the implementation PR.

### 6. Incremental implementation

| | |
| --- | --- |
| Input | Agreed design and slice plan. |
| Actor | Agent; the Pilot at agreed review points. |
| Output | Code, tests and updated documentation per slice. |

1. The agent starts the implementation branch from `main` after the design PR is
   merged, or continues on the design branch if there was no design PR.
2. For each slice: implement, verify against the plan, update affected
   documentation, commit.
3. The agent continues without per-slice approval unless a review point was agreed
   or a decision needs the Pilot.
4. The agent gives a short walkthrough connecting execution, design and evidence.

Exit checklist:
- [ ] All slices are implemented.
- [ ] Required checks pass.
- [ ] Limitations and deviations from the design are listed.

### 7. Acceptance and reconciliation

| | |
| --- | --- |
| Input | Implementation, evidence, validation map. |
| Actor | Agent presents; the Pilot accepts. |
| Output | Accepted PR; reconciled shared documentation; closure comment. |

1. The agent presents coverage per acceptance criterion, gaps and a walkthrough.
2. The Pilot accepts both behaviour and understanding. Passing tests alone are insufficient.
3. The agent reconciles shared documentation (glossary, architecture, decisions)
   with the implementation and marks the feature artifact as a historical design
   record linking to the current documentation.
4. The PR links issue, design, implementation and evidence. Deferred work is
   tracked as issues.
5. On the Pilot's instruction: merge following [PR review](pr-review.md#after-approval),
   then closure. At closure the agent writes the phase-7 comment.

Exit checklist:
- [ ] Every acceptance criterion is covered or explicitly deferred.
- [ ] Shared documentation describes the implemented behaviour.
- [ ] Issue links survive deletion of the feature branch.

## Continuation and reopened decisions

1. **Continuing in a new chat.** The agent reads the issue, phase comments and
   linked artifacts. The phase comments and the Pilot's instructions establish what is
   authorised; complete documents alone do not. If the authorised scope is unclear,
   ask before dependent work.
2. **New evidence invalidates an agreement.** The agent explains the affected
   behaviour, scope or design and asks the Pilot to decide. Unaffected work continues.
3. **Revisiting a phase.** The Pilot decides whether to revisit a phase or replace the
   scope. The agent updates artifacts and, when authorised, edits the existing
   phase comment rather than adding a new one.

Earlier phase comments remain historical conclusions; later ones may resolve
their `TBD`s without editing them.

## Shared documentation

- `docs/domain/glossary.md`: shared vocabulary, created when first needed.
  Describes implemented behaviour only; proposals stay in feature artifacts.
- `docs/decisions/NNN-<name>.md`: lasting architectural choices with context,
  alternatives, decision and consequences.
- Delivered feature artifacts are historical records. They are not rewritten to
  match later redesigns; current behaviour lives in the shared documentation.

## Traceability

Connect problem → scenario → acceptance criterion → design → implementation →
evidence through IDs and links. Tests or verification notes name the criteria
they cover; the PR links the issue and evidence. Do not tag every function or
paragraph. Keep proposed, implemented and verified behaviour distinct.

Traceability is a convention. Whether to check it automatically is a retrospective
question; adding such a check is a new mechanism and needs agreement.

## Git

- Branches: `design/<n>-<short-name>` for phases 1–5, `feature/<n>-<short-name>`
  for implementation. Without a design PR, the design branch simply continues as
  the implementation branch.
- During design, commit and push as often as useful for preservation and links.
  Artifacts linked from the issue must be pushed.
- Before opening a PR, structure the commits for the reviewer. Review, fixups and
  the final history follow [PR review](pr-review.md).
- When a branch is merged, the agent replaces that branch's links in the issue
  with links pinned to the merged commit, so links survive branch deletion.
- No commit is needed merely for a phase transition.

## Trial run: friction log and retrospective

During the trial run the agent appends to `retrospective.md` whenever the
workflow causes friction: a rule was unclear, contradictory, missing, too heavy
or ignored. The Pilot may add entries too. Each entry:

```markdown
### <date> — Phase N — <short title>
- What happened:
- Effect (time lost, rework, confusion, risk):
- Suggested change:
```

After phase 7, the Pilot and the agent hold a retrospective in the same file:

1. Group friction entries by rule or phase.
2. For each group decide: keep, change, drop, or defer.
3. Answer the open trial-run questions:
   - Were the exit checklists useful, or ignored?
   - Was the authority table too strict or too loose?
   - Was a single feature artifact enough, or were splits needed?
   - Was the separate design PR worth its overhead?
   - Did isolated review fixups and the autosquash step work in practice?
   - Is automated traceability worth a check?
   - What is needed to scale to a product: feature prioritisation, milestones,
     several features in parallel?
4. Apply agreed changes to this workflow in separate commits, one per decision.
