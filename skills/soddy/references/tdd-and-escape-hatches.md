# Question budget, escape hatches, and TDD

Read this during intake when a parameter is missing, when the user does not know yet, and again before writing tests.

## Stay in soddy

Keep the soddy workflow active in context for the rest of the session. A deferred decision, a spike, a failed test, or a spec edit does not end it.

Exit only when the user runs `soddy quit` or `soddy exit` (see [CATALOG.md](../CATALOG.md)). Until then, a standard run stays on intake, spec freeze, red, or green. An init run stays on intake, spec freeze, or baseline green.

## Question budget

Default budget: **5** questions. The user sets another positive count or `unlimited` with `soddy question <n|unlimited>` or `soddy question budget <n|unlimited>` (see [CATALOG.md](../CATALOG.md)).

Count a question only when you ask the user for something you could not already read from the prompt or the existing project and component files. Discovering the test runner in `package.json`, or the component path from an open file, costs nothing.

Ask one question per turn. Priority:

1. Whole-project vs single-component scope, deliverables, and non-goals. When modifying, include which existing behavior must survive.
2. Tech stack and runtime.
3. Test library and tooling (runner, assertion style, lint, typecheck).
4. Target paths for the spec file and the test files.
5. Anything still blocking a testable acceptance criterion, only while budget remains or the budget is `unlimited`.

Stop asking when any of these is true:

- The budget is a number and you have asked that many questions.
- The user says they are ready, says "go", or confirms you should proceed with assumptions.
- Every priority item is already known, so there is nothing left to ask.

Then write each leftover unknown into the spec's Assumptions section as a named, reversible default, and move to the spec freeze. Do not keep questioning past the cap to "be sure."

`unlimited` means you may keep asking one question at a time until the user signals readiness or every priority item is locked. It does not mean asking several questions in one turn.

## Escape hatch: "I don't know yet"

When the user says they do not know yet, wants to explore, or cannot pick a stack, scope, or path:

1. Stay in soddy. Say that the workflow is still active.
2. Offer one of these, and let them pick:
   - A **lightweight reversible default**: name the assumption, put it in the spec's Assumptions section, and continue the freeze. Prefer this when a wrong guess is cheap to undo (file path, test file name, a library the repo already uses elsewhere).
   - A **time-boxed spike**: a small experiment with a single smoke test, enough to learn the unknown. No feature work, no extra scope. When the spike answers the question, delete or keep the smoke test only as the user asks, lock the parameter, and return to the spec.
3. Do not exit, and do not start the full red/green implementation, until the unknown is locked or recorded as an assumption and the spec is confirmed.

If they still cannot choose, record the reversible default yourself, label it as an assumption, and continue to the spec freeze. Tell them what you assumed.

## TDD mapping

Tests are how the spec becomes unambiguous. Write them in the locked test library, in the locked test paths, using the project's existing commands to run, lint, and typecheck.

Before a test is worth writing, the expectation must be concrete: given this input or action, this output, error, or state. If you cannot say what the assertion would check, the acceptance criterion is still vague. Tighten that criterion in the spec, then write the test.

Map coverage like this:

- Each new or changed `AC-n` has at least one assertion that fails until the behavior exists. An `AC-n` the spec preserves stays green; see "Red on an existing codebase" below.
- Each new or changed `EC-n` has at least one assertion for the error or fallback the spec names.
- A test name or comment cites the id it covers (`AC-1`, `EC-2`), so a reader can walk from spec to test without guessing.

Red:

1. Add the failing tests.
2. If a test forces a decision the spec does not make, stop and update the spec. Show the user the tightened wording.
3. Run the tests. On a new component, confirm each new test fails because the behavior is absent, not because the test is broken or the runner is misconfigured. When modifying existing code, follow "Red on an existing codebase" below.
4. Tell the user what failed and why that failure is the one the spec predicts. Wait for that confirmation before implementing, unless they already said to continue through red and green without another stop.

## Red on an existing codebase

When the spec modifies a component that already exists, a test run has two outcomes. Treat them separately.

**Preserved behavior stays green.** Existing tests, and new regression tests for behavior the spec explicitly preserves, must pass before any implementation. If one fails, stop. The baseline is already broken. Name the test and the failure. Do not call that an expected Red failure, and do not start Step 4.

**Changed or new behavior fails first.** Tests for a new or changed `AC-*` or `EC-*` must fail because that behavior is absent, not because the test or the runner is broken.

**An accidental pass is not Red.** If a new test passes against the current code before you implement anything, do not continue to Step 4 on the strength of that pass. Decide which of these is true:

- The existing code already does what the criterion asks. Note that in the spec, as coverage that already exists, and do not write implementation for it.
- The assertion is too loose, or it never reaches the missing behavior or the new edge case. Tighten the test until it fails for the predicted reason.

Move to Step 4 only when every preserved-behavior test is green and every test for behavior that is still missing fails for the predicted reason.

Green:

1. Write the smallest code that makes those tests pass.
2. Run the tests, and the project's linters and typecheckers when the project has them.
3. Do not add features, refactors, or files the spec does not require.
4. If a real edge case shows up while implementing, add it to the spec as a new `EC-n` (and an `AC-n` if it is a new requirement), add the failing assertion, then make it pass.

Changing the spec during red or green is normal. Shipping behavior that is only in the code, not in the spec, is not.

## Baseline onboarding (`soddy init`)

`soddy init` records behavior that already exists. It does not change production code. The command mechanics, including the no-op when a workflow is already active and the replace-or-merge question when a relevant spec file is already present, are in [CATALOG.md](../CATALOG.md). Characterization tests follow the spec that remains after that choice.

A characterization test asserts what the code does today, not what a future change should do. Each `AC-n` and `EC-n` in the baseline spec gets a concrete assertion, or an existing test mapped to that id by name or comment. Prefer mapping a test that already covers the behavior. Add a new test only where coverage is missing.

Run the suite, linters, and typecheckers after the spec is confirmed. Baseline Green means they pass on the code as it stands.

If something fails, stop. Do not edit production code to make the run green.

- The spec or the new test misstates current behavior. Correct the spec or the assertion so it describes what the code actually does, then rerun.
- The failure matches a real latent bug: the code does something the surrounding behavior says it should not. Leave production code untouched. Tell the user, and let them choose to document that behavior as the baseline or to fix it in a later standard run.
