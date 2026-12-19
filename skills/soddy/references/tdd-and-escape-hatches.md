# Question budget, escape hatches, and TDD

Read this during intake when a parameter is missing, when the user does not know yet, and again before writing tests.

If the code cannot be executed in this environment, label any expected failure or pass (Red, Green, or Baseline Green) as unverified, and say so in the final report.

## Stay in soddy

Keep the soddy workflow active in context for the rest of the session. A deferred decision, a spike, a failed test, or a spec edit does not end it.

Exit only when the user runs `soddy quit` or `soddy exit` (see [CATALOG.md](../CATALOG.md)). Until then, a standard run stays on intake, spec freeze, red, green, or `Done`. An init run stays on intake, spec freeze, baseline green, or `Done`. `Done` is the terminal idle state for both: the workflow stays `active`. A request at `Done` follows the Lifecycle note in [SKILL.md](../SKILL.md). `soddy init` at `Done` starts a new init run; `soddy init` on any other active step stays a no-op.

## Question budget

Default budget: **5** questions. The user sets another positive count or `unlimited` with `soddy question <n|unlimited>` or `soddy question budget <n|unlimited>` (see [CATALOG.md](../CATALOG.md)).

Count a question only when you ask the user for something you could not already read from the prompt or the existing project and component files. Discovering the test runner in `package.json`, or the component path from an open file, costs nothing. A question counts when you ask it, whether or not the user answers it directly. A reply that redirects the scope does not un-count it.

These never count: the spec-confirmation ask, the Red-results confirmation, the required replace/merge question in `soddy init`, a Step 3 clarification that tightens the spec, and a soddy command. The replace/merge question is the one question that must be asked even when the budget is spent.

Ask one question per turn. The priority list is canonical in [SKILL.md](../SKILL.md) Step 1. Follow that list.

Stop asking when any of these is true:

- The budget is a number and you have asked that many questions.
- The user says they are ready, says "go", or confirms you should proceed with assumptions.
- Every item on the Step 1 priority list is already known, so there is nothing left to ask.

Then write each leftover unknown into the spec's Assumptions section as a named, reversible default, and move to the spec freeze. Do not keep questioning past the cap to "be sure."

`unlimited` means you may keep asking one question at a time until the user signals readiness or every priority item is locked. It does not mean asking several questions in one turn.

## Escape hatch: "I don't know yet"

When the user says they do not know yet, wants to explore, or cannot pick a stack, scope, or path:

1. Stay in soddy. Say that the workflow is still active.
2. Offer one of these, and let them pick:
   - A **lightweight reversible default**: name the assumption, put it in the spec's Assumptions section, and continue the freeze. Prefer this when a wrong guess is cheap to undo (file path, test file name, a library the repo already uses elsewhere).
   - A **time-boxed spike**: a small experiment with a single smoke test, enough to learn the unknown. No feature work, no extra scope. End the spike when the unknown is answered or after one attempt, whichever comes first. If it answered the question, delete or keep the smoke test only as the user asks, lock the parameter, and return to the spec. If it did not, fall back to the reversible default.
3. Do not exit, and do not start the full red/green implementation, until the unknown is locked or recorded as an assumption and the spec is confirmed.

If they still cannot choose, record the reversible default yourself as an assumption in the spec's Assumptions section, and continue to the spec freeze. Tell them what you assumed; it is flagged again at spec confirmation.

## TDD mapping

Tests are how the spec becomes unambiguous. Write them in the locked test library, in the locked test paths, using the project's existing commands to run, lint, and typecheck.

If the user says to skip tests or to deviate from the workflow, comply. Record the deviation in the spec's Assumptions section. The final report lists the skipped ids as uncovered.

Before a test is worth writing, the expectation must be concrete: given this input or action, this output, error, or state. If you cannot say what the assertion would check, the acceptance criterion is still vague. Tighten that criterion in the spec, then write the test.

Behavior that reads the clock, randomness, the environment, or the filesystem is tested by faking or injecting that dependency. Tests never depend on real ambient state. The spec names the mechanism under Ambient state.

Map coverage like this:

- Each new or changed `AC-n` has at least one assertion that fails until the behavior exists. An `AC-n` the spec preserves stays green; see "Red on an existing codebase" below.
- Each new or changed `EC-n` has at least one assertion for the error or fallback the spec names.
- A test name or comment cites the bare id it covers (`AC-1`, `EC-2`), so a reader can walk from spec to test without guessing. When specs are split, that spec's Test mapping (`- AC-1 → tests/path/to/file.test.ts`) says which component the id belongs to.

Red:

1. Add the failing tests.
2. If the code under test does not exist yet, add a stub so imports resolve. The stub contains no logic. It throws a plain `Error("not implemented")`, never returns a value, and never throws an error class or message that a test expects. A stub that returns a value can make tests pass by accident, and an accidental pass is not Red. Name the stub in the Red report.
3. If a test forces a decision the spec does not make, stop and update the spec. Whenever the spec changes the meaning of an AC or EC, an interface or contract, a non-goal, or the locked stack (including adding a new AC or EC in Step 3 or Step 4), the user must re-confirm before continuing. Wording-only clarifications: show the user, no re-confirmation.
4. Run the tests. A valid Red failure is an assertion failure, a missing-symbol error, or the stub's "not implemented" error from the code under test, not a config, import, syntax, or runner error. On a new component, confirm each new test fails because the behavior is absent. When modifying existing code, follow "Red on an existing codebase" below.
5. Tell the user what failed and why that failure is the one the spec predicts. This is the Red-results gate. Wait for that confirmation before implementing. Skip the gate only if they already said to continue through red and green without another stop.

## Red on an existing codebase

When the spec modifies a component that already exists, a test run has two outcomes. Treat them separately.

**Preserved behavior stays green.** Existing tests, and new regression tests for behavior the spec explicitly preserves, must pass before any implementation. If one fails, stop. The baseline is already broken. Name the test and the failure. Do not call that an expected Red failure, and do not start Step 4.

**Changed or new behavior fails first.** Tests for a new or changed `AC-*` or `EC-*` must fail because that behavior is absent, not because the test or the runner is broken.

**An accidental pass is not Red.** If a new test passes against the current code before you implement anything, do not continue to Step 4 on the strength of that pass. Decide which of these is true:

- The existing code already does what the criterion asks. Note that in the spec, as coverage that already exists, and do not write implementation for it.
- The assertion is too loose, or it never reaches the missing behavior or the new edge case. Tighten the test until it fails for the predicted reason.

Move to Step 4 only when every preserved-behavior test is green and every test for behavior that is still missing fails for the predicted reason.

Green:

1. Replace any stub with the smallest code that makes those tests pass.
2. Run the tests, and the project's linters and typecheckers when the project has them.
3. Do not add features, refactors, or files the spec does not require.
4. If a real edge case shows up while implementing, add it to the spec as a new `EC-n` (and an `AC-n` if it is a new requirement). Whenever the spec changes the meaning of an AC or EC, an interface or contract, a non-goal, or the locked stack (including adding a new AC or EC in Step 3 or Step 4), the user must re-confirm before continuing. Wording-only clarifications: show the user, no re-confirmation. Then add the failing assertion and make it pass.

Changing the spec during red or green is normal. Shipping behavior that is only in the code, not in the spec, is not.

## Baseline onboarding (`soddy init`)

`soddy init` records behavior that already exists. It does not change production code. The command mechanics, including the mid-run no-op, the new run when `step: Done`, and the replace-or-merge question when a relevant spec file is already present, are in [CATALOG.md](../CATALOG.md). Characterization tests follow the spec that remains after that choice.

A characterization test asserts what the code does today, not what a future change should do. Each `AC-n` and `EC-n` in the baseline spec gets a concrete assertion, or an existing test mapped to that id by name or comment. Every mapped test also gets a Test mapping line in the spec, or the grid will show the row as Open. Prefer mapping a test that already covers the behavior. Add a new test only where coverage is missing.

Run the suite, linters, and typecheckers after the spec is confirmed. Baseline Green means they pass on the code as it stands. Baseline Green ends with the same final report and `step: Done` as in [SKILL.md](../SKILL.md).

If something fails, stop. Do not edit production code to make the run green.

- The spec or the new test misstates current behavior. Correct the spec or the assertion so it describes what the code actually does, then rerun.
- The failure matches a real latent bug: the code does something the surrounding behavior says it should not. Leave production code untouched. Tell the user, and let them choose to document that behavior as the baseline or to fix it in a later standard run.
