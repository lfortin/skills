# Spec template

Copy this skeleton into the spec file. Fill every section. Delete a placeholder only after replacing it with a locked fact or a named assumption.

- Whole project: `SPEC.md` at the project root, unless intake locked another path.
- Single component: `docs/<target>-spec.md`, unless intake locked another path. `<target>` is a short slug for the module, function, UI element, route, service, or CLI command.

## When the spec gets too big

Propose a split when one Markdown spec is getting too big: it mixes several components, or adding the next acceptance criteria would make a single freeze hard to review and test. Say which components would move, and wait for a yes. Keep the single file if the user declines.

After they agree:

- Leave `SPEC.md` as the project index: shared scope, non-goals, locked stack and tooling, and links to each component spec.
- Write one `docs/<target>-spec.md` per component from the skeleton below. Acceptance criteria and edge cases for that component stay in its file.
- Point each test at the component spec it covers.
- Ask the user to confirm the new layout before continuing red or green.

```markdown
# <Project or component name>

## Scope

- Kind: whole project | single component
- Target: <project name, or the component and where it lives>
- Deliverables: <what this change produces>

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

## Interfaces and contracts

- <public function, route, command, props, event, or module boundary>
- Inputs: <types and valid ranges>
- Outputs: <types and success shape>
- Errors: <how failure is signaled>

## Acceptance criteria

Each criterion must be checkable by a test assertion. Number them `AC-1`, `AC-2`, and so on. One behavior per criterion.

- **AC-1.** <observable outcome given a specific input or action>
- **AC-2.** <observable outcome>

## Edge cases and error handling

Give each case an id (`EC-1`, `EC-2`, …) and point it at the AC it constrains, or note that it stands alone.

- **EC-1** (constrains AC-1). <input or state> → <expected error or fallback>
- **EC-2.** <input or state> → <expected error or fallback>

## Assumptions

List defaults recorded because the question budget ran out or the user deferred a choice. If nothing was assumed, write "None."

- <unknown> assumed as <default>, because <why this default is reversible>
```
