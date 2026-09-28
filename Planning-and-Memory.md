# Planning and memory

Useful continuity depends on giving each fact one clear home. dotSYSTEMX
separates shared context, intended outcomes, current work, learned facts, and
individual worker notes.

## Where information belongs

| Record inside `.SYSTEMX` | Keep here | Avoid duplicating |
| --- | --- | --- |
| `GLOBAL/CONTEXT.md` | Purpose, constraints, terminology, authoritative sources | Whole task lists or session transcripts |
| `PLAN/MASTER-PLAN.md` | Outcomes, milestones, acceptance criteria, dependencies | A second set of task-status checkboxes |
| `WORK/TASKS.json` | Task owner, state, dependencies, evidence, history | Hand-edited copies of generated status pages |
| `MEMORY/PROJECT.md` | Verified facts, accepted decisions, lessons, resume checkpoint | Unreviewed worker conclusions stated as facts |
| `AGENTS/<id>/MEMORY.md` | One worker's scope, observations, blockers, next action | Other workers' notes or a duplicate backlog |
| `MEMORY/sessions/` | Longer, sanitized historical checkpoints | An archive that every session must fully reload |

“Global” means shared across the active project's agents. Reference approved
organization-wide standards with their source, version, scope, and review date.
The template does not synchronize other projects' memory or change a host tool's
global memory settings.

## Connect a milestone to work

Declare a stable milestone ID in the master plan's table:

```markdown
| ID | Outcome | Acceptance evidence required | Dependencies | Task IDs |
| --- | --- | --- | --- | --- |
| M-001 | Establish the project baseline | Reviewed setup and verification evidence | None | TASK-001 |
```

Then create its task in an adopted project:

```bash
bash .SYSTEMX/SYSTEMX.sh task-add \
  --title 'Establish the project baseline' \
  --milestone M-001 \
  --acceptance 'Setup is reproducible and the required checks are recorded' \
  --next 'Confirm the selected runtime and existing project scripts'
```

Milestone IDs use `M-` followed by at least three digits. A task cannot reference
a milestone that is not declared in the plan's Markdown table. Use the ID
returned by `task-add` when updating the plan; `TASK-001` above assumes a fresh
ledger.

## Checkpoint before stopping

Record the objective and task IDs, relevant revision and local changes, work
completed, checks and evidence, remaining uncertainty, exact blocker, and
concrete next action. Include a timestamp and author.

A useful next action is specific enough to resume: for example, “Run the
focused import regression against the current fixture and compare the observed
row count with the accepted contract.” A vague note such as “continue testing”
forces the next session to reconstruct the work.

Use `.SYSTEMX/templates/SESSION-CHECKPOINT.md` for a longer record. Archive it
under `MEMORY/sessions/` with a unique timestamp, task ID, and agent ID. Link the
record from the current memory rather than copying its full contents into every
context file.

## Resume with current evidence

```bash
bash .SYSTEMX/SYSTEMX.sh context --agent agent.0
```

The packet includes up to 6,000 characters from each of four shared/agent memory
documents, plus up to 25 relevant open-task summaries. Truncation is labeled;
read the indicated file or task directly for the remainder.

Recheck facts that can change: repository and branch, local changes, remote
revisions, ports, processes, active accounts, permissions, and service state.
Continue the accepted plan at the next incomplete step instead of restarting
planning or rerunning all historical tests.

## Promote evidence into shared memory

Workers keep tentative findings labeled in their own notes. Agent 0 reviews
the evidence and promotes durable facts, accepted decisions, and useful lessons
into project memory. Include the source and the condition that would require
rechecking a fact. Preserve a short reason when an old conclusion is superseded.

Project files provide persistent context when a later session reads them. They
do not provide automatic model recall, prove current runtime state, or override
current instructions. Keep credentials, personal data, and private transcripts
out of reusable or public memory records.
