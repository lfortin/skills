---
name: soddy
description: Runs spec-driven, test-first development for a whole project or a single component (module, function, UI element, route, service, or CLI command). Locks unknown scope, stack, tooling, and file paths before writing a Markdown spec and failing tests, then implements only what the frozen spec requires. Use when the user asks for soddy, SDD, or spec-driven development, when onboarding an existing project or component onto a baseline spec and characterization tests, or when creating or modifying a project or component where a written spec and test-first workflow would improve reliability.
license: MIT
metadata:
  author: lfortin
  version: "0.9.5"
  updated: 2026-12-13
  category: Software Development
  tags: [soddy, sdd, spec-driven, tdd, testing]
---

# soddy

Soddy is spec-driven development that locks the ground before building up: scope, stack, tooling, and paths, then a written spec, then failing tests, then the smallest implementation that passes. The name evokes SDD and sod houses anchored on open plains. Use the same workflow for a whole project or for one component (module, function, UI element, route, service, or CLI command).

Three rules govern every step:

1. **Determinism over improvisation.** Never guess project or component scope, tech stack, tooling, test runners, or file paths when they are unknown. Lock missing parameters explicitly before writing the spec or implementation code.
2. **TDD strengthens the spec.** Every requirement and edge case must map to a concrete test assertion. If a requirement cannot be expressed as a clear test expectation, tighten the spec first. Read [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md) before writing tests.
3. **Paced intake, then a frozen spec.** Ask missing setup questions one at a time, up to the question budget, and confirm the frozen spec before generating implementation code.

Keep this workflow active in context until the user runs `soddy quit` or `soddy exit`. An "I don't know yet", a spike, or a pause does not exit soddy. Read [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md) when the user wants to explore instead of deciding.

## Commands

When the user runs a soddy command, follow [CATALOG.md](CATALOG.md) and do not advance the workflow unless that command says to. These aliases are equivalent: `soddy question` and `soddy question budget`; `soddy quit` and `soddy exit`.

- `soddy catalog` lists every command in [CATALOG.md](CATALOG.md).
- `soddy version` reports `metadata.version` from this file.
- `soddy status` reports mode, whether the workflow is active, the current step, questions asked, the question budget, and questions left.
- `soddy question <n|unlimited>` sets the question budget.
- `soddy init [<target>]` starts a baseline onboarding run for an existing project, or for one component when `<target>` is set. If `workflow: active`, it is a no-op: do not reset state, overwrite files, or advance the run. Name the current step and point the user at finishing it or running `soddy quit` / `soddy exit` first.
- `soddy quit` leaves the workflow.
- `soddy grid` writes `<project-root>/docs/spec-grid.html` from the spec. It does not change specs, tests, or code. Follow [CATALOG.md](CATALOG.md) and [references/spec-grid.md](references/spec-grid.md).

## Workflow

Copy this checklist and keep it current, including the status lines, so `soddy status` can be answered from the session:

Standard run (`mode: standard`):

```
soddy:
- workflow: active
- mode: standard
- step: 1 Intake
- questions asked: 0
- question budget: 5
- [ ] Step 1 Intake: known facts inspected; budget tracked; unknowns locked or assumed
- [ ] Step 2 Spec freeze: Markdown spec written; user confirmed it
- [ ] Step 3 Red: failing tests map to every AC and edge case; expected failures confirmed
- [ ] Step 4 Green: minimal implementation passes tests, linters, and typecheckers
```

Init run (`mode: init`), only when `soddy init` starts a new run because no workflow is active. Command mechanics are in [CATALOG.md](CATALOG.md). Characterization tests are in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md). There is no Red step and no production-code edit.

```
soddy:
- workflow: active
- mode: init
- step: 1 Intake
- questions asked: 0
- question budget: 5
- [ ] Step 1 Intake: existing code inspected; existing specs set to replace or merge; unknowns locked or assumed
- [ ] Step 2 Spec freeze: baseline spec of current behavior written; user confirmed it
- [ ] Step 3 Baseline Green: characterization tests pass against unmodified code
```

### Step 1 — Intake

Inspect the prompt and the existing project or component files before asking anything. Do not re-ask a choice that is already in the prompt, the repo, or the component under change.

Track a question budget. Default is `5`. The user changes it with `soddy question <n|unlimited>` or `soddy question budget <n|unlimited>`. Count only questions you ask. Facts you read from the repo do not count. A soddy command does not count.

Ask one focused question at a time, in this order, skipping any item already known:

1. Whole-project vs single-component scope, deliverables, and non-goals.
2. Tech stack and runtime.
3. Test library and tooling.
4. Target paths for the spec file and the test files.
5. Further clarifications, only while the budget remains or the budget is `unlimited`.

When the cap is reached, or the user signals they are ready, record a default or assumption for each remaining unknown and advance to Step 2. Do not invent a stack, a test runner, or a path silently: name the assumption in the spec.

Question-budget counting, and what to do when the user says they do not know yet, are in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md).

### Step 2 — Spec freeze

Write the Markdown spec from [references/spec-template.md](references/spec-template.md), including every recorded assumption.

- Whole project: `SPEC.md` at the project root, unless Step 1 locked another path.
- Single component: `docs/<target>-spec.md`, unless Step 1 locked another path.

The spec states scope and non-goals, existing behavior to preserve when modifying, the locked stack and tooling, interfaces and contracts, numbered acceptance criteria (`AC-1`, `AC-2`, …), and edge cases with error handling.

If that file is getting too big, or it mixes several components, propose organizing specs per component. Do not split until the user agrees. The layout is in [references/spec-template.md](references/spec-template.md). Make the same proposal when a later step would keep growing an already large spec.

Ask the user to confirm the spec. Do not write implementation code until they confirm. Tests for new or changed behavior come in Step 3 and must fail first. Tests for behavior the spec preserves must stay green.

### Step 3 — Red

Write tests in the locked test library and project tooling. Map each acceptance criterion and each edge case to concrete assertions. If writing a test exposes an ambiguity, update the spec before adding the assertion, and tell the user what changed.

On a new component, the new tests must fail first. When modifying existing code, preserved-behavior tests stay green, and tests for new or changed `AC-*` and edge cases fail first. If a preserved-behavior test fails before implementation, stop and flag the broken baseline. If a new test already passes, the requirement may already be met, or the assertion is too loose: note the existing coverage in the spec, or tighten the test until the missing behavior fails. Do not start Step 4 while a preserved-behavior test is unexpectedly failing.

Run the tests. Confirm each expected failure is the one the spec predicts. The split for an existing codebase is in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md).

### Step 4 — Green

Implement the minimal code that satisfies the spec and makes the tests pass. Also satisfy the project's existing linters and typecheckers. Do not add behavior the spec does not ask for.

If implementation reveals a real edge case the spec missed, update the spec, add or adjust the failing test, then make it pass. Keep the workflow active for that follow-up.
