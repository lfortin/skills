---
name: soddy
description: Runs spec-driven, test-first development for a whole project or a single component (module, function, UI element, route, service, or CLI command). Locks unknown scope, stack, tooling, and file paths before writing a Markdown spec and failing tests, then implements only what the frozen spec requires. Use only when the user says soddy, SDD, or spec-driven development, asks for spec-first or test-first development with a written spec, or wants to onboard an existing project or component (`soddy init`).
license: MIT
metadata:
  author: lfortin
  version: "0.10.2"
  updated: 2026-12-19
  category: Software Development
  tags: [soddy, sdd, spec-driven, tdd, testing]
---

# soddy

Soddy is spec-driven development that locks the ground before building up: scope, stack, tooling, and paths, then a written spec, then failing tests, then the smallest implementation that passes. The name evokes SDD and sod houses anchored on open plains. Use the same workflow for a whole project or for one component (module, function, UI element, route, service, or CLI command).

Three rules govern every step:

1. **Determinism over improvisation.** Never guess project or component scope, tech stack, tooling, test runners, or file paths silently. Lock each unknown with the user, or record it as a named, reversible assumption in the spec, before writing the spec or implementation code.
2. **TDD strengthens the spec.** Every requirement and edge case must map to a concrete test assertion. If a requirement cannot be expressed as a clear test expectation, tighten the spec first. Read [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md) before writing tests.
3. **Paced intake, then a frozen spec.** Ask missing setup questions one at a time, up to the question budget, and confirm the frozen spec before generating implementation code.

Keep this workflow active in context until the user runs `soddy quit` or `soddy exit`. An "I don't know yet", a spike, or a pause does not exit soddy. Read [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md) when the user wants to explore instead of deciding.

## Commands

[CATALOG.md](CATALOG.md) is the source of truth for the command list. When the user runs a soddy command, follow that file and do not advance the workflow unless that command says to. These aliases are equivalent: `soddy question` and `soddy question budget`; `soddy quit` and `soddy exit`.

- `soddy catalog` — [CATALOG.md](CATALOG.md)
- `soddy version` — [CATALOG.md](CATALOG.md)
- `soddy status` — [CATALOG.md](CATALOG.md)
- `soddy question <n|unlimited>` — [CATALOG.md](CATALOG.md)
- `soddy init [<target>]` — [CATALOG.md](CATALOG.md)
- `soddy grid` — [CATALOG.md](CATALOG.md)
- `soddy quit` — [CATALOG.md](CATALOG.md)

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
- [ ] Done: final report posted
```

Init run (`mode: init`), when `soddy init` starts a new run because no workflow is active, or because the active run is already `step: Done`. Command mechanics are in [CATALOG.md](CATALOG.md). Characterization tests are in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md).

**Init differences.** An init run has no Red step and no Green step, and it never edits production code. Step 3 is Baseline Green with characterization tests. Replace or merge an existing spec per [CATALOG.md](CATALOG.md). When Baseline Green completes, post the same final report as standard Step 4, including uncovered ids when tests were skipped and whether results are unverified, and set `step: Done`.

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
- [ ] Done: final report posted
```

`step` also takes the value `Done` after the last step.

If the code cannot be executed in this environment, label any expected failure or pass (Red, Green, or Baseline Green) as unverified, and say so in the final report.

### Step 1 — Intake

Inspect the prompt and the existing project or component files before asking anything. Do not re-ask a choice that is already in the prompt, the repo, or the component under change. An empty or missing project counts as inspected: everything the prompt does not state is unknown.

Track a question budget. Default is `5`. The user changes it with `soddy question <n|unlimited>` or `soddy question budget <n|unlimited>`. Count only an intake question that asks for something you could not already read. Facts you read from the repo do not count. For what counts when a question is asked or redirected, see [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md). The spec-confirmation ask, the Red-results confirmation, the required replace/merge question in `soddy init`, a Step 3 clarification that tightens the spec, and a soddy command do not count. The priority list below is canonical.

Ask one focused question at a time, in this order, skipping any item already known:

1. Scope for this run. Ask the matching case only:
   - **New project or new component:** whole-project vs single-component scope, deliverables, and non-goals.
   - **Modifying existing code, or `soddy init`:** existing behavior that must be preserved, the intended change or baseline scope, and non-goals.
2. Tech stack and runtime.
3. Test library and tooling: runner, assertion style, linter, and typechecker.
4. Target paths for the spec file and the test files. Set those defaults from the locked runner, assertion style, and project conventions. Do not pick paths in isolation.
5. Only a detail required to write a concrete, unambiguous test assertion, and only while the budget remains or the budget is `unlimited`. Do not spend a question on a soft preference or an open design question. Record it as a named, reversible assumption.

For a single function, route, CLI command, or similar public boundary, ask the public interface or signature before a later item when you need it to write a concrete acceptance criterion. Still one question, still inside the budget.

Offer a recommended default as the first option of every question, so the user can accept it in one word. An answer that settles several priority items marks all of them known. When the locked runtime needs a minimum version for the chosen mode, verify the installed version if code can run here, or record the minimum as an assumption.

In `soddy init`, if a relevant spec already exists, the replace-or-merge question is required (see [CATALOG.md](CATALOG.md)) and is outside the budget.

When the cap is reached, or the user signals they are ready, record a default or assumption for each remaining unknown and advance to Step 2. Do not invent a stack, a test runner, or a path silently: name the assumption in the spec.

Question-budget counting, and what to do when the user says they do not know yet, are in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md).

### Step 2 — Spec freeze

Write the Markdown spec from [references/spec-template.md](references/spec-template.md), including every recorded assumption.

- Whole project: `SPEC.md` at the project root, unless Step 1 locked another path.
- Single component: `docs/<target>-spec.md`, unless Step 1 locked another path.

The spec also lists any scaffolding (config files and dev dependencies) needed to run and typecheck the tests, per [references/spec-template.md](references/spec-template.md).

The spec states scope and non-goals, existing behavior to preserve when modifying, the locked stack and tooling, interfaces and contracts, numbered acceptance criteria (`AC-1`, `AC-2`, …), and edge cases with error handling.

If that file is getting too big, or it mixes several components, propose organizing specs per component. Do not split until the user agrees. The layout is in [references/spec-template.md](references/spec-template.md). Make the same proposal when a later step would keep growing an already large spec.

Ask the user to confirm the spec. Do not write implementation code until they confirm. When asking for confirmation, name up to three assumptions that most change behavior, one line each (if any).

A wording-only clarification of a frozen spec: show the user the tightened wording; do not ask them to re-confirm. Any change to the meaning of an AC or EC, an interface or contract, a non-goal, or the locked stack, including adding a new AC or EC in Step 3 or Step 4: the user must re-confirm before continuing. Tests for new or changed behavior come in Step 3 and must fail first. Tests for behavior the spec preserves must stay green.

### Step 3 — Red

Write tests in the locked test library and project tooling. Map each acceptance criterion and each edge case to concrete assertions. If writing a test exposes an ambiguity, update the spec before adding the assertion, and tell the user what changed. A change in meaning needs re-confirmation as in Step 2.

On a new component, the new tests must fail first. When modifying existing code, preserved-behavior tests stay green, and tests for new or changed `AC-*` and edge cases fail first. If a preserved-behavior test fails before implementation, stop, flag the broken baseline, and do not start Step 4 ([references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md)). If a new test already passes, the requirement may already be met, or the assertion is too loose: note the existing coverage in the spec, or tighten the test until the missing behavior fails.

Run the tests. This is the Red-results gate: the user confirms each expected failure is the one the spec predicts before Green. Skip this gate only if the user already said to continue through red and green. A standard run has two confirmation gates before implementation: spec freeze, then these Red results. The split for an existing codebase is in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md).

Create only the scaffolding the spec lists. If the code under test must exist for imports to resolve, add a stub as described in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md).

### Step 4 — Green

Implement the minimal code that satisfies the spec and makes the tests pass. Also satisfy the project's existing linters and typecheckers. Do not add behavior the spec does not ask for. Replace any Red stub. Scaffolding the spec lists is allowed. Add nothing else.

If implementation reveals a real edge case the spec missed, update the spec. A change in meaning needs re-confirmation as in Step 2. Adding a new AC or EC always counts as a change in meaning. Add or adjust the failing test, then make it pass. Keep the workflow active for that follow-up.

When Step 4 completes, post a short final report: tests run, AC/EC ids covered, open assumptions, anything skipped, uncovered ids when tests were skipped, and whether results are unverified. Set `step: Done`. The workflow stays `active` but idle.

**Lifecycle.** Answer an unrelated question during an active workflow without advancing the step. At `step: Done`, a request to change the component that was just built amends its existing spec and re-enters at Step 2 (spec freeze), keeping the same mode. A request about a different component or project starts a fresh run at Step 1. An explicit `soddy init` at Done always starts a new init run.
