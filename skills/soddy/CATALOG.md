# soddy commands

These commands control the soddy workflow. They are not intake questions and do not count against the question budget. Recognize them when the user message is the command, with or without surrounding words ("run soddy status", "soddy question 3").

Two names on one line are aliases. They do the same thing.

Read `metadata.version` in [SKILL.md](SKILL.md) when a command needs the installed version. Track step, questions asked, and question budget in the workflow checklist so `soddy status` can be answered from the session.

## soddy catalog

List every command in this file, one per line, with its aliases and a one-line description:

```text
soddy catalog
  List the available soddy commands.

soddy version
  Print the installed skill version.

soddy status
  Show workflow, step, questions asked, question budget, and questions left.

soddy question <n|unlimited>
soddy question budget <n|unlimited>
  Set the question budget. n is a positive integer.

soddy quit
soddy exit
  Leave the soddy workflow.
```

Do not advance the workflow.

## soddy version

Report the installed skill version from `metadata.version` in [SKILL.md](SKILL.md).

```text
soddy 0.9.1
```

Do not advance the workflow.

## soddy status

Report the current workflow. Include every line:

- **Workflow:** active, or inactive (not started, or exited)
- **Step:** `1 Intake`, `2 Spec freeze`, `3 Red`, `4 Green`, or `none` when inactive
- **Questions asked:** how many intake questions have been asked this run
- **Question budget:** a positive integer, or `unlimited`
- **Questions left:** `budget − asked` when the budget is a number (never below 0), or `unlimited`

When the workflow is active, add one short line for what soddy is waiting on (the open question, spec confirmation, expected test failures, or the green check).

Do not ask a new intake question and do not advance the workflow.

## soddy question, soddy question budget

```text
soddy question <n|unlimited>
soddy question budget <n|unlimited>
```

Set the question budget. `<n>` is a positive integer (`3`, `20`, …). `unlimited` removes the cap.

- Apply the new budget immediately. Questions already asked stay asked.
- If the new number is less than or equal to questions already asked, questions left is `0`. During intake, stop asking, record assumptions for what is still unknown, and move to spec freeze.
- Setting the budget after intake does not rewind the step. Later clarification questions, if any, use the new budget.
- A missing or invalid argument does not change the budget. Say the form is `soddy question <n|unlimited>` and wait.

Confirm the budget you set, and the questions asked and left, in one or two sentences.

## soddy quit, soddy exit

Leave the soddy workflow. Stop intake, spec writing, tests, and implementation. Do not start the next step.

Confirm that soddy has exited, and name the step where it stopped. A later request to use soddy, SDD, or spec-driven development starts a new run.
