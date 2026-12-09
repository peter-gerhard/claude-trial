# Task management

GitHub Issues in this repository are the backlog for development work: features,
bugs, improvements and documentation. There is no second tracker and no
synchronisation with other tools.

## Authorisation

Outside the feature workflow, the Pilot and agents create and update issues when the Pilot
requests it or while carrying out authorised work. For features in the
[feature development workflow](workflows/feature-development.md#authority), its
"Authority" section governs issue updates.

An issue is planned work. It does not authorise implementation, spending,
deployment or new architecture.

## Writing an issue

- Use an actionable English title.
- Describe the concrete problem and the desired behaviour.
- Include evidence or reproduction steps, affected scope and acceptance criteria.
- Summarise relevant chat context so a reader without the chat can act on it.
  Chat links are supplementary.
- Record dependencies as issue links.

## Labels

| Label | Use |
| --- | --- |
| `feature` | Work run through the feature development workflow. |
| `bug` | Incorrect behaviour. |
| `enhancement` | Improvement to an existing capability. |
| `documentation` | Documentation-only work. |

## Lifecycle

- An issue stays open while acceptance criteria are unmet.
- On closure, link the change and its evidence, and distinguish implemented,
  tested and verified-in-operation behaviour.
- Closure requires the Pilot's explicit instruction.

## Out of Scope (trial run)

- Prioritisation across features, milestones and roadmaps. The trial-run
  retrospective decides whether and how to add them.
