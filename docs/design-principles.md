# Software design principles

These principles describe properties of the software. The
[feature development workflow](workflows/feature-development.md) describes how
designs are reached and reviewed. Architectural agreement is governed by
[AGENTS.md](../AGENTS.md).

## Explicit and understandable behaviour

Prefer ordinary code, configuration and explicit rules where practical. Pilots
should be able to understand and maintain every responsibility. Deterministic code
still has to handle networks and external inputs that change or fail.

## Deliberate use of AI

- Use runtime AI where interpretation or judgment adds value over a concrete
  deterministic alternative.
- Reduce AI work through deterministic preparation, for example fetching and
  normalising data before the AI sees it.
- Do not replace a small interpretation task with a disproportionately complex
  rules framework merely to avoid AI.
- Give each runtime AI task clear inputs, instructions, permitted actions,
  expected outputs, uncertainty handling and completion conditions.
- Validate AI output deterministically where practical. Keep interpretation
  (AI) and external writes (code) as separate responsibilities.

## Independence from a specific AI

The repository does not depend on a specific AI provider, model or agent tool.

- Provider-specific details, such as model names, SDK calls and authentication,
  are confined to clearly identified places, so replacing the AI is a local change.
- Runtime prompts and contributor guidance are written as plain instructions,
  without features that only one tool understands.
- Contributor guidance uses tool-neutral conventions, such as `AGENTS.md`.

## Runtime prompts are product source

Prompts used by AI at runtime are product source files: they live in the source
tree, are reviewed like code and are covered by the feature's validation plan.
`AGENTS.md` and other contributor guidance never describe production behaviour.
