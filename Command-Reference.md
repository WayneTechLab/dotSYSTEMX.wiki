# Command reference

Run commands from the repository containing `.SYSTEMX`, or invoke its launcher
using an absolute path. Configured project commands always execute from that
repository's root.

```bash
bash .SYSTEMX/SYSTEMX.sh --help
```

The compatibility launcher `.SYSTEMX/WSG-MENU.sh` accepts the same arguments.
On native Windows, use `py -3 .SYSTEMX/scripts/systemx.py` with the same command
and flags.

## Inspection and setup

| Command | Behavior |
| --- | --- |
| No arguments or `menu` | Open the interactive menu; EOF exits. |
| `help` or `--help` | Print command usage. |
| `validate` | Check template files, JSON/config structure, local Markdown file links, coordination records, and generated work views. |
| `validate --template` | Also require reviewed blank records and only distribution files; inspect normally ignored folders for extras. |
| `doctor` | Report paths, Python version, available Git state, configuration, and executable availability. |
| `init` | Create `.SYSTEMX/project.json`; refuse to overwrite it. |
| `status` | Print recorded task counts, open work, and registered role IDs. |
| `context --agent agent.0` | Load current focus, shared context, master plan, project memory, selected agent notes, and relevant open-task summaries. |
| `refresh-work` | Regenerate six work views and CURRENT.md from valid canonical records. |
| `task-ready` | List TODO tasks with completed dependencies; optional `--agent` filters the registered owner. |

`doctor` does not contact services or prove authentication. `validate` does not
check external URLs, heading anchors, application behavior, or the truth of
recorded evidence. `context` defaults to `agent.0` and labels truncated output.
Use `--template` only for a pristine distribution. Real project records are
expected to fail that extra check after adoption; use ordinary `validate` then.

## Select current focus

```bash
bash .SYSTEMX/SYSTEMX.sh focus --objective 'Finish the accepted outcome' --task TASK-001
```

`--objective` is required unless using `--clear` and allows up to 600 characters.
Repeat `--task` for up to ten unique existing IDs. `--checkpoint` optionally names
an existing Markdown file under `MEMORY/sessions/`, relative to `.SYSTEMX`.
The command replaces the complete selection, so repeat every ID to retain.
`focus --clear` accepts no selection fields and preserves tasks and checkpoints.

Current task status, next actions, and blockers are always read from the ledger.
The focus timestamp records the selection, not a fresh runtime observation.

## Prepare a worker packet

```bash
# Supply the source revision you have just observed.
bash .SYSTEMX/SYSTEMX.sh task-packet TASK-001 --base 'REPLACE_WITH_VERIFIED_REVISION'
```

Both the existing task ID and `--base` are required. The caller-supplied revision
is recorded as context; this command does not verify it. The packet includes the
task scope/acceptance, dependency summaries, and selected owner's memory, capped
at 14,000 and 3,000 characters respectively with explicit truncation notices.

`task-ready` and `task-packet` are read-only and do not dispatch agents. Dependency
readiness alone does not establish write-scope, resource, or permission readiness.
A packet may describe blocked work for diagnosis; inspect the actual task state
before dispatch. Use `task-show` for original dependency evidence and full detail.

## Project commands

| Command | Execution order |
| --- | --- |
| `check` | Template validation, then configured checks in order |
| `dev` | Template validation, then the configured development command |
| `build` | Template validation, configured checks, then build |
| `deploy` | Template validation, configured checks, build, then deployment |

Each supports `--dry-run`, which prints the plan without running project
commands. Required empty configuration fails. Before executing a plan, the
runner checks executable availability for every step; a failed executed command
stops the sequence. Configure scripts carefully: the runner does not choose an
environment, authenticate, commit, push, or perform a live smoke check.

## Register a worker

```bash
bash .SYSTEMX/SYSTEMX.sh agent-add agent.1 --role test
```

The worker ID must use `agent.` followed by a positive integer. `agent.0` is the
existing coordinator. Registration creates a memory file and registry entry,
without starting an agent process or overwriting an existing worker.

## Create a task

```bash
bash .SYSTEMX/SYSTEMX.sh task-add --title 'Task title' --acceptance 'Acceptance criterion'
```

| Flag | Required? | Meaning |
| --- | --- | --- |
| `--title` | Yes | Nonempty task title |
| `--acceptance` | Yes; repeatable | Acceptance criteria |
| `--owner` | No | Registered owner; defaults to `agent.0` |
| `--scope` | No; repeatable | Intended files or systems in scope |
| `--depends-on` | No; repeatable | Existing prerequisite task IDs |
| `--milestone` | No | ID declared in the master-plan table |
| `--next` | No | Concrete next action |

New tasks start at `todo` and receive the next `TASK-001`-style ID.

## Inspect or update a task

```bash
bash .SYSTEMX/SYSTEMX.sh task-show TASK-001
bash .SYSTEMX/SYSTEMX.sh task-set TASK-001 --status in_progress --next 'Concrete next action'
```

| `task-set` flag | Meaning |
| --- | --- |
| `--status` | One of `todo`, `in_progress`, `blocked`, `needs_review`, `done`, `cancelled` |
| `--owner` | Reassign to a registered role |
| `--next` | Set the next action; required to be nonempty for `in_progress` |
| `--blocker` | Explain what prevents progress; required for `blocked` |
| `--evidence` | Append an evidence reference; repeat for multiple entries |
| `--reviewer` | Record `agent.0` or `user` when accepting `done` |
| `--note` | Add a history note; required when cancelling work |

At least one change or note is required. Transition and dependency rules apply;
see [Task workflow](Task-Workflow). Completed or cancelled tasks reopen to `todo`
before further editing.

## Exit behavior

- `0`: the requested operation succeeded within its documented scope.
- `2`: usage, configuration, record-validation, or handled file errors.
- A failed project command's positive exit status is returned by the runner.
- An interrupted CLI returns `130`.

The interactive menu reports an action's failure and returns to the menu. For
automation that needs a reliable action exit status, invoke the command directly.
