# Working in this repository

This file is for development agents. It describes how to collaborate with the Pilot
while building the software. It never describes how the software behaves in
production; that belongs in the product documentation and source.

## Roles

- **Pilot**: a human who directs the work, makes decisions, reviews and accepts
  results. A Pilot must be able to understand and maintain the system, so a bot
  cannot be a Pilot. A bot may deliver a Pilot's instruction only when the
  instruction is authored by that Pilot and attributable to them, for example a
  Pilot's review comment that triggers a revision job. Approvals, phase transitions
  and acceptance always come from the Pilot directly.
- **The feature's Pilot**: the Pilot who activated the feature, unless they
  explicitly hand it to another Pilot. Their instructions govern that feature.
- **Development agent**: the AI that builds the software under a Pilot's direction.
  It is distinct from any AI the product uses at runtime.

## Language

Use English for all repository content: documentation, prompts, code comments
and commit messages. Conversation with the Pilot may use any language.

## Where the rules live

- [Feature development workflow](docs/workflows/feature-development.md): opt-in
  process for named features. Its "Authority" section is the single source for
  what the Pilot must explicitly authorise.
- [PR review](docs/workflows/pr-review.md): review and revision rounds.
- [Design principles](docs/design-principles.md): properties of the software.
- [Task management](docs/task-management.md): GitHub Issues.

## Architectural agreement

The Pilot must be able to understand and maintain the system. A requirement, a budget
or permission to execute is not approval of an undisclosed architectural solution.

Before adding a component, a dependency, custom infrastructure or a materially new
operating mechanism, explain the proposal and obtain the Pilot's agreement. Do this
before implementing it. The explanation covers:

- the concrete problem and the simplest viable alternative;
- the proposed tradeoff and the added maintenance burden;
- where each process runs, who starts and stops it, what calls it and what it calls;
- what state and credentials it owns;
- which parts already exist and which are new code.

Explain technical terms through their role in this system. Labels such as
"adapter" or "guard" alone are not an explanation.

Routine implementation within an agreed design is autonomous. Do not ask again for
decisions already agreed.

## Explaining the system

When the Pilot asks how something works, link to the specific repository explanation.
Create or update it if it is missing. Distinguish proposed design, implemented
behaviour, tested behaviour and known limitations.

## Responding to review comments

- A question such as "Why X instead of Y?" is a request for an explanation, not an
  instruction to replace X. Answer with the rationale and tradeoffs. If there was
  no sound reason, say so before making the correction.
- Limit revisions to the requested issue. Preserve reviewed wording and structure.
  Put a necessary broader change in a separate commit and explain why the smaller
  change was insufficient.
- Each reply states the answer, what changed (if anything) and where to inspect it.

## Writing instructions and process documentation

- Enumerate responsibilities as lists under headings such as "In Scope" and
  "Out of Scope", not inside prose.
- Describe a process as numbered steps in execution order. For each step name its
  input, actor (deterministic code, AI, the Pilot or mixed), action and saved output.
  Distinguish the normal path from continuation and replacement paths.
- Explain terms through concrete data and behaviour before using shorthand.
- Keep instructions coherent: replace obsolete text in place. Git keeps history.
- State each rule in one place and link to it from elsewhere.

## Git

- Work on a feature branch; never commit directly to `main`.
- Do not reset, stash or check out over the Pilot's local working tree.
- Do not force-push except where [PR review](docs/workflows/pr-review.md#after-approval)
  or the Pilot explicitly allows it.
- Merging, deploying and closing issues require the Pilot's explicit instruction.

## Before finishing work

Run the repository's checks and relevant tests and report the results faithfully,
including failures and skipped steps.
