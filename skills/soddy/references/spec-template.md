# Spec template

Copy this skeleton into the spec file. Fill every section. Delete a placeholder only after replacing it with a locked fact or a named assumption. For a new project or component, Existing behavior to preserve is the sentinel "New. No existing behavior."

- Whole project: `SPEC.md` at the project root, unless intake locked another path.
- Single component: `docs/<target>-spec.md`, unless intake locked another path. `<target>` follows the slug rule in [CATALOG.md](../CATALOG.md); for example, `isLeapYear` becomes `is-leap-year`.

## When the spec gets too big

Propose a split when one Markdown spec is getting too big: it mixes several components, or adding the next acceptance criteria would make a single freeze hard to review and test. Say which components would move, and wait for a yes. Keep the single file if the user declines.

After they agree:

- Leave `SPEC.md` as the project index: shared scope, non-goals, locked stack and tooling, and links to each component spec.
- Write one `docs/<target>-spec.md` per component from the skeleton below. Acceptance criteria and edge cases for that component stay in its file.
- Each test is tied to its component by that spec's Test mapping (below).
- Ids stay per file. Continue from the highest number in that file. Do not renumber across files, and do not reuse a retired id.
- Each component spec lists its own Test mapping, one line per id and file: `- AC-1 → tests/path/to/file.test.ts`.
- Ask the user to confirm the new layout before continuing red or green.

```markdown
# <Project or component name>

## Scope

- Kind: whole project | single component
- Target: <project name, or the component and where it lives>
- Deliverables: <what this change produces. `soddy init`: baseline spec and characterization tests; no production changes>

## Non-goals

- <behavior this work will not add or change>

## Existing behavior to preserve

Required when modifying or when `soddy init` writes a baseline. When creating something new, write "New. No existing behavior."

On a baseline (`soddy init`), this section is the summary of what the code does today. The acceptance criteria and edge cases below describe that same behavior. They are not a list of changes to make, and this run does not change production code.

- <current behavior that must keep working>
- <tests or callers that already depend on it>

## Locked stack and tooling

Record an assumption explicitly when the question budget ended before this was answered. Do not leave a field blank.

- Runtime: <language and runtime>
- Frameworks and libraries: <ones this work depends on>
- Test library: <runner and assertion style>
- Lint and types: <linter, formatter, typechecker, or "none in this project">
- Spec path: <path of this file>
- Test path(s): <where the new tests go>
- Scaffolding: <config files and dev dependencies this work adds, or "none">
- Ambient state: <how time, randomness, environment, or the filesystem are faked or injected in tests, or "none">

## Interfaces and contracts

- <public function, route, command, props, event, or module boundary>
- Inputs: <types and valid ranges>
- Outputs: <types and success shape>
- Errors: <how failure is signaled>

## Acceptance criteria

Each criterion must be checkable by a test assertion. Number them `AC-1`, `AC-2`, and so on. One behavior per criterion.

Ids are per spec file. Numbering is append-only: continue from the highest existing number. Do not renumber. Do not reuse a retired id. Tags are used only in modification runs. Baseline ACs and ECs written by `soddy init`, including merge additions, are untagged. On a modification run, tag each AC and EC `(new)`, `(changed)`, or `(preserved)`. On `soddy init` merge, if an existing AC contradicts current code, flag it to the user and do not rewrite it silently.

- **AC-1** (new). <observable outcome given a specific input or action>
- **AC-2** (changed). <observable outcome>
- **AC-3** (preserved). <observable outcome>

## Edge cases and error handling

Give each case an id (`EC-1`, `EC-2`, …) and point it at the AC it constrains, at the Errors contract, or note that it stands alone. Tags and constraint links share one parenthesized group, separated by `; `, tag first, then constrains. Tags are used only in modification runs. Init baselines are untagged.

- **EC-1** (new; constrains AC-1). <input or state> → <expected error or fallback>
- **EC-2** (preserved; constrains Errors). <input or state> → <expected error or fallback>
- **EC-3.** <input or state> → <expected error or fallback>

## Test mapping

One line per id and file: `- AC-1 → tests/path/to/file.test.ts`. An id covered by several files repeats the id on multiple lines. The Test mapping line is authoritative for per-id coverage. The Test path(s) field is only the default location for new tests.

- AC-1 → tests/path/to/file.test.ts
- AC-1 → tests/path/to/other.test.ts
- EC-1 → tests/path/to/file.test.ts

## Assumptions

List defaults recorded because the question budget ran out, the user deferred a choice, or the user told soddy to skip tests or deviate from the workflow. If nothing was assumed, write "None."

- <unknown> assumed as <default>, because <why reversible>; revisit at <step or trigger>
- Tests skipped for <AC/EC ids> assumed as user-approved deviation, because <reason>; revisit at <step or trigger>
```
