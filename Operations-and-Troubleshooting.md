# Operations and troubleshooting

## Before a release

Establish the intended repository, source revision, local changes, environment,
account, release owner, and artifact. Run the relevant checks and inspect the
actual public output. Exclude `.SYSTEMX`, private records, environment files,
and credentials from application deployment bundles.

```bash
bash .SYSTEMX/SYSTEMX.sh deploy --dry-run
```

The plan lists configured checks, build, and deployment commands. Execute
`deploy` only when the project-specific target and release authority are settled.
The runner stops on a failed command, but it does not automatically commit,
push, select an account, provision services, or verify a live release.

After deployment, check the published artifact/release identifier and the
relevant user journey in the target environment. Keep local test success, Git
publication, provider deployment, and production acceptance distinct.

## Common messages

| Message or symptom | Meaning and next action |
| --- | --- |
| Python is unavailable | Install or select Python 3.9+ for the CLI, or continue using the documents directly. |
| `No project.json` | Run `init`, then configure actual project commands. |
| `project.json already exists` | Initialization preserved the existing file; edit that file deliberately. |
| No project checks configured | Add real checks before `check`, `build`, or `deploy`. |
| Executable unavailable | Verify the selected runtime, PATH, executable permission, and project-relative script path. |
| Unknown task owner | Register the worker before assigning its ID. |
| Milestone not declared | Add the ID to the master-plan table before using `--milestone`. |
| Depends on unfinished work | Complete the prerequisite or correct an inaccurate dependency before starting the task. |
| Invalid task transition | Follow the transition table in [Task workflow](Task-Workflow). |
| Generated work page is stale | Review the canonical ledger, run `refresh-work`, then `validate`. |
| Public-template check fails on an adopted project | Use ordinary `validate`; `--template` intentionally requires blank records. |
| Checkpoint pointer no longer exists | Preserve/reconcile the original file, then replace the focus pointer or use `focus --clear`. |
| Context output is truncated | Read the named file or `task-show` record directly. |

## Recover a coordination lock

Task, registry, and focus writes use `.SYSTEMX/state/coordination.lock` to serialize
CLI writers in one checkout. A second writer fails instead of overwriting a
concurrent update.

If a process exits unexpectedly, the empty lock directory can remain. First
establish that no writer is still running. Only then remove that stale empty
directory, inspect the canonical records, regenerate work views, and validate.
Do not delete task records, agent notes, or unrelated runtime files as recovery.

Atomic replacement protects individual file writes. The ledger and generated
views are not one distributed transaction; if interruption leaves a stale view,
`validate` detects it and `refresh-work` rebuilds it from valid records.

## Reconcile a Git merge

Coordinate shared writes through Agent 0. Resolve the canonical task ledger and
agent registry and focus first, preserving IDs, owners, dependencies, evidence, and chronological
history. Review agent notes and shared-memory changes by their sources.

Then run:

```bash
bash .SYSTEMX/SYSTEMX.sh refresh-work
bash .SYSTEMX/SYSTEMX.sh validate
```

The local coordination lock does not serialize separate machines or independent
Git worktrees. Use normal review and merge discipline for those environments.

## Upgrade an adopted project

Compare the upstream template version and changelog with the project's copy.
Merge the relevant standards and tooling while preserving `project.json`, the
master plan, task history, agent registry, memory, and private runtime data.
Do not replace an active `.SYSTEMX` wholesale with a blank template.
Follow [Upgrading](Upgrading) for the 1.1.0 migration and adoption of older
project-specific layouts. No automatic importer renumbers legacy tasks.

## Incidents and sensitive information

Use the project's own incident owner, escalation route, and recovery plan.
Preserve sanitized evidence, contain the issue, verify recovery, and record the
follow-up work. Rotate exposed secrets; removing a file alone does not revoke
a credential. Keep private reports and customer data out of public issues and
memory records.

For more detail, read the checked-in
[operations guide](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/.SYSTEMX/docs/OPERATIONS.md)
and [recovery playbook](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/.SYSTEMX/AI/RECOVERY-PLAYBOOK.md).

## Managed version troubleshooting

Use `systemx status --target ...` to distinguish the active defaults from the
preserved outer VERSION file. An older root launcher may still run its old
runner after adoption; use `systemx run --target ... -- ...` to select managed
defaults. For pins, offline operation, partial snapshots, and stale update locks,
follow [Installation and updates](Installation-and-Updates). Never delete a local
project directory or reset its records to make an update pass.

## Duplicate or differently cased folders

Use `systemx alias --target PATH` or `.SYSTEMX/SYSTEMX.sh paths` to inspect the
layout. The real folder must be `.SYSTEMX`; independent `.systemx` or mixed-case
paths are refused without automatic merge or deletion. Preserve every existing
record and follow [exact-case recovery](Exact-Case-and-Alias) before retrying.

## Installation history and clean removal

Use `systemx audit --target PATH` to inspect the selected project's footprint and
local operation receipts. A folder that is still installed has `clean: false`;
that flag describes presence, not an error. Uninstall previews by default, then
archives the whole `.SYSTEMX` folder with a verified inventory when explicitly
applied. Keep the external receipt and follow [cleanup and recovery](Uninstall-and-Cleanup)
for interrupted moves, restore, package removal, and intentional leftovers.

## Shared-source and bot recovery

A cloud URL that cannot be read is not connected project memory. A successful
local write is not proof that another computer received it. Inspect source
identity, revision, permissions, sync state, conflicts, and the actual job handle
before retrying. Follow [shared workspace recovery](Shared-Workspaces-Cloud-and-Bots#recovery-privacy-and-removal).
Keep canonical writer ownership explicit across machines and worktrees.
