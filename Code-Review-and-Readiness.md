# Code review and readiness

## Historical documentation patch: 1.8.1-alpha.1

Version 1.8.1-alpha.1 adds the [complete-project guide](One-Shot-Project-Guide),
[shared workspace guide](Shared-Workspaces-Cloud-and-Bots), current role diagrams,
and README/manual consistency corrections. It changes no runtime behavior,
project-record schema, or review-policy questions. The release verification report
on [Versions and changelog](Versions-and-Changelog) records that release's artifact
checks. The runtime review below remains tied to its original 1.8.0 source/tests.

## Runtime review: 1.8.0-alpha.1

The 1.8.0-alpha.1 review covered the portable command runner, task/agent records,
project routing, installer and update manager, path handling, uninstall/restore,
version parsing, shell and PowerShell launchers, Python packaging, tests, and
public documentation. It also added the standard [Agent X](Agent-X) and
[Agent Z](Agent-Z) roles. This is a maintainer-assisted code review with recorded
validation, not independent certification or a claim that every defect is known.

## Findings addressed

| Area | Change and reason |
| --- | --- |
| Workspace selection | Reject repeated global targets and abbreviations, including through a preserved older launcher, so arguments cannot redirect an already selected workspace. |
| Record boundaries | Match root and child handling of symbolic links, junctions, and hard links; reject linked writable coordination records. |
| JSON integrity | Reject duplicate fields and non-finite numbers in manager and coordination/configuration inputs instead of accepting ambiguous values. |
| Distribution inputs | Validate malformed distribution and blank-record manifests with readable errors. |
| Child configuration | Return a controlled error for invalid child command configuration instead of an uncaught exception. |
| Growing histories | Remove repeated sibling scans from child guards; bound role records at 32 MiB and refuse oversized replacement before writing. Event views return a selected, limited result. |
| Library contract | Export the documented `run` function and retain explicit argument arrays and scope selection. |
| Interrupted setup | Record failed child-creation receipts on interruption. Standard-role setup also records completion or failure. |
| Role integration | Return scoped role results as structured JSON, reserve role IDs, and preserve existing project policy and memory. |

## Verification and reproducibility

The release includes 126 inventoried distribution files and 78 checked Markdown
documents. Its local macOS run discovered 143 behavioral tests: 138 passed and
five were skipped because the corresponding filesystem behavior was unavailable.
The suite exercises command execution boundaries, paths, additive updates,
coordination/acceptance, child isolation, lifecycle recovery, role activation,
event replay, due tracking, all 100 rubric IDs, answer validation, score math,
policy revisions, report integrity, and review deltas.

An isolated wheel installation verified the full packaged inventory. A project
installed from the published 1.7.0-alpha.1 tag then upgraded to the new defaults:
every pre-existing file except manager-owned installation state was preserved.
The preserved older launcher successfully activated and used X/Z records in the
root and a selected child. An unselected sibling remained unchanged. Repeated
events and score requests reused their records without writes. A locally edited
policy survived an update. Uninstall and restore preserved all recorded file
hashes, child code, role histories, and an empty user directory; the external
receipt recorded successful restoration.

See [Versions and changelog](Versions-and-Changelog) and its machine-readable
historical release verification report for exact source revisions, completed platform CI,
download checksums, and publication verification. Tests use disposable fixtures;
the distributed project/task registry stays blank and only Agent 0 is registered
until an owner explicitly activates additional roles.

To repeat source checks:

```bash
python3 -I -B .SYSTEMX/scripts/release.py --check
python3 -I -B -m unittest discover -s .SYSTEMX/tests -v
```

## Readiness limits

- The release remains **alpha; use at your own risk**. These results establish
  tested template behavior, not a downstream application's production readiness.
- Local file locks coordinate cooperating writers. They are not distributed
  locks, a database transaction system, or protection against hostile concurrent
  filesystem changes. Keep one owner for shared writes.
- Event ledgers are bounded local JSON records. They are not a high-throughput
  event bus; plan archival/partitioning and measure workload limits before
  accumulating long histories. No 10,000-event performance guarantee is made.
- Agent X tracks schedules and observations. It does not install a daemon,
  execute jobs, supply recurrence/DST handling, or authenticate external actors.
  The selected scheduler and harness own those functions.
- Agent Z fixes the questions and arithmetic. Humans or authorized models make
  the judgments. An evidence reference is not proof of authenticity, and a hash
  is not a signed attestation. Critical findings and acceptance criteria remain
  more important than the aggregate score.
- Activated X/Z registries require the new tools. Update the external library
  to receive manager fixes; preserved project bootstrap files are not rewritten.
  Downgrading defaults after activation requires reviewed record migration or a
  pre-activation backup. See [Upgrading](Upgrading).
- No provider-specific deployment, cloud application, private project records,
  or credentials are required by the template. Connected projects still need
  their own runtime, access, security, delivery, and live verification.

Use the [100-question policy](Agent-Z-Questions) to document those distinctions
for a selected project. Reuse unchanged evidence, record what changed, and let
Agent 0/user choose the next bounded action or accept completion.
