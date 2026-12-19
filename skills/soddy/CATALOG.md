# soddy commands

These commands control the soddy workflow. They are not intake questions and do not count against the question budget. Recognize them when the user message is the command, with or without surrounding words ("run soddy status", "soddy question 3").

Two names on one line are aliases. They do the same thing.

Read `metadata.version` in [SKILL.md](SKILL.md) when a command needs the installed version. Track mode, step, questions asked, and question budget in the workflow checklist so `soddy status` can be answered from the session. The intake question priority list is canonical in [SKILL.md](SKILL.md) Step 1.

## soddy catalog

List every command in this file, one per line, with its aliases and a one-line description:

```text
soddy catalog
  List the available soddy commands.

soddy version
  Print the installed skill version.

soddy status
  Show mode, workflow, step, questions asked, question budget, and questions left.

soddy init [<target>]
  Onboard an existing project, or one component, with a baseline spec and characterization tests. No production changes.

soddy question <n|unlimited>
soddy question budget <n|unlimited>
  Set the question budget. n is a positive integer.

soddy grid
  Write docs/spec-grid.html from the spec or specs. Do not change specs, tests, or code.

soddy quit
soddy exit
  Leave the soddy workflow.
```

Do not advance the workflow.

## soddy version

Report the installed skill version from `metadata.version` in [SKILL.md](SKILL.md). Print the value read from that file at runtime. Do not hardcode it.

```text
soddy <metadata.version>
```

Do not advance the workflow.

## soddy status

Report the current workflow. Include every line:

- **Workflow:** active, or inactive (not started, or exited)
- **Mode:** `standard` or `init` when active; `none` when inactive
- **Step:** in `standard` mode, `1 Intake`, `2 Spec freeze`, `3 Red`, `4 Green`, or `Done`. In `init` mode, `1 Intake`, `2 Spec freeze`, `3 Baseline Green`, or `Done`. `none` when inactive
- **Questions asked:** how many intake questions have been asked this run
- **Question budget:** a positive integer, or `unlimited`
- **Questions left:** `budget − asked` when the budget is a number (never below 0), or `unlimited`

When the workflow is active, add one short line for what soddy is waiting on (the open question, spec confirmation, expected test failures, or the green check). At `Done`, say the run is idle.

Do not ask a new intake question and do not advance the workflow.

## soddy question, soddy question budget

```text
soddy question <n|unlimited>
soddy question budget <n|unlimited>
```

Set the question budget. `<n>` is a positive integer (`3`, `20`, …). `unlimited` removes the cap.

- Apply the new budget immediately. Questions already asked stay asked.
- If the new number is less than or equal to questions already asked, questions left is `0`. Lowering the budget mid-intake stops asking, records assumptions for what is still unknown, and moves to spec freeze. The spec confirmation still applies.
- Setting the budget after intake does not rewind the step. Later clarification questions, if any, use the new budget.
- `0`, a negative number, a non-integer, and a missing argument are invalid. Leave the budget unchanged. Say the form is `soddy question <n|unlimited>` and wait.

Confirm the budget you set, and the questions asked and left, in one or two sentences.

## soddy init

```text
soddy init
soddy init <target>
```

Onboard an existing project, or one existing component, onto soddy. Write a baseline Markdown spec and characterization tests. Do not add or modify production behavior.

- `soddy init` with no target is the whole project. Spec path: `SPEC.md`, unless intake locks another path.
- `soddy init <target>` is that component. `<target>` is a module, function, UI element, route, service, or CLI command. Spec path: `docs/<target>-spec.md`, unless intake locks another path. Slug `<target>` first: before lowercasing, split camelCase and PascalCase: insert `-` at each lowercase-or-digit to uppercase boundary, and between a run of capitals and a following capitalized word. Then lowercase, replace each run of non-alphanumeric characters with a single `-`, and trim leading and trailing `-`. Examples: `isLeapYear` becomes `is-leap-year`, `HTMLParser` becomes `html-parser`, `parseHTMLDoc` becomes `parse-html-doc`, `v2Api` becomes `v2-api`, `App Router` becomes `app-router`. This slug rule is canonical; other files point here. A route or path with slashes or other special characters is slugged the same way, or intake locks the path. If the slug collides with an existing spec file, ask or let intake lock the path. If the slug is empty, fall back to the file's basename slug.

**Already active.** If `workflow: active` and `step` is not `Done`, this command is a no-op. Do not reset state, overwrite files, or advance the workflow. Reply that a soddy workflow is already active, name the current step, and note that the user can finish it or run `soddy quit` / `soddy exit` first. If `step: Done`, start a new init run as under **Not active**. An explicit `soddy init` at `Done` always starts init mode. Any other request at `Done` follows the Lifecycle note in [SKILL.md](SKILL.md).

**Not active.** Start a new run with `mode: init`. This does not continue or advance some earlier run. Copy the init checklist from [SKILL.md](SKILL.md).

1. **Intake.** Inspect the repo or `<target>` before asking anything: stack, runtime, test runner, linters and typecheckers, existing tests, current behavior, and any Markdown specs already on disk. Follow the canonical priority list in [SKILL.md](SKILL.md) Step 1. Spend the question budget (default `5`, or whatever `soddy question` set) only on unknowns you cannot read, such as spec layout or splitting, a missing test runner or paths, or an ambiguous component boundary. If a relevant spec is already present, ask whether to replace or merge before writing. For `soddy init`, relevant files are `SPEC.md` and any `docs/*-spec.md`. For `soddy init <target>`, the relevant file is `docs/<target>-spec.md`. This question is required and is budget-exempt: ask it even when the budget is already spent, and do not count it. Do not assume replace or merge. **Replace** rewrites those files as the new baseline. **Merge** keeps their existing sections and criteria, and adds baseline `AC-n` / `EC-n` only for current behavior they do not already cover. Baseline `AC-n` / `EC-n` written by init, including merge additions, are untagged. Ids are per spec file and append-only: continue from the highest existing number, never renumber, and never reuse a retired id. If an existing AC contradicts current code, flag it to the user and do not rewrite it silently.
2. **Spec freeze.** Write the baseline spec of current behavior from [references/spec-template.md](references/spec-template.md), using the replace or merge choice when a spec was already present. `AC-n` is what the code already does. `EC-n` is an existing error or fallback. Fill **Existing behavior to preserve** and **Assumptions**. Wait for the user to confirm before writing tests.
3. **Baseline Green.** Write characterization tests, and map existing tests onto those ids, in the locked test library and paths. Run the tests, linters, and typecheckers. They must pass against the unmodified production code. There is no Red step and no Step 4. When they pass, post the final report and set `step: Done`, as in [SKILL.md](SKILL.md) Step 4. The workflow stays `active` but idle.

If a test fails during Baseline Green, stop. Do not edit production code. Say which of these it is: the spec misdescribed current behavior (fix the spec or the test), or the failure looks like a latent bug (the user decides whether to record it as current behavior or fix it in a separate run). Characterization-test rules are in [references/tdd-and-escape-hatches.md](references/tdd-and-escape-hatches.md).

## soddy grid

```text
soddy grid
```

Write `<project-root>/docs/spec-grid.html`, a self-contained page of the spec's acceptance criteria and edge cases. Create `docs/` if it is missing. If `spec-grid.html` already exists, replace it. Do not ask, back it up, or merge.

Do not change specs, tests, or production code. Do not add ids to tests, edit a spec, or fix coverage. If no spec contains an `AC-n`, write nothing. Say that no spec was found and name the paths you checked.

This command does not advance, reset, or exit the workflow. It works whether a workflow is active or not. The page is built from [references/spec-grid.md](references/spec-grid.md). Follow that file's source order: the locked path, then `SPEC.md` when it contains acceptance criteria, then `docs/*-spec.md`. Report any spec files skipped.

## soddy quit, soddy exit

Leave the soddy workflow. Stop intake, spec writing, tests, and implementation. Do not start the next step.

Confirm that soddy has exited, and name the step where it stopped. Quitting from `Done` behaves the same as quitting mid-run. A later request to use soddy, SDD, or spec-driven development starts a new run.
