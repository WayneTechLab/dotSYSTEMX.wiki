# Agent 0 and subagents

Agent 0 is the coordinator recorded as `agent.0`. It can perform all work in a
solo workflow or coordinate approved workers in an environment that supports
delegation.

## Responsibilities

| Responsibility | Agent 0 | Subagent |
| --- | --- | --- |
| Master plan and shared priorities | Maintains the accepted plan | Proposes relevant changes |
| Task ownership and dependencies | Assigns and coordinates | Works within its assignment |
| File changes | Coordinates integration and shared-file ownership | Changes files within its assigned scope |
| Memory | Reviews and promotes verified shared facts | Maintains its own scoped checkpoint |
| Acceptance | Reviews evidence and records completion | Submits findings, changes, and evidence |

The registry is a record of roles. It is not a process supervisor, authentication
system, or permission grant. Your chosen agent tool starts workers, delivers
instructions, and reports their actual runtime state.

## Register a worker

```bash
bash .SYSTEMX/SYSTEMX.sh agent-add agent.1 --role test
```

This creates a registry entry and `.SYSTEMX/AGENTS/agent.1/MEMORY.md`. Repeating
the command for an existing agent fails without overwriting its notes.

Use stable IDs such as `agent.1` and `agent.2`. Choose a role that describes the
assignment: for example, code, research, test, docs, or review. Register only
workers the project needs.

## Assign a bounded task

```bash
bash .SYSTEMX/SYSTEMX.sh task-add \
  --title 'Verify the changed behavior' \
  --owner agent.1 \
  --scope 'tests/' \
  --acceptance 'A focused regression check demonstrates the expected behavior' \
  --next 'Inspect the existing test and affected code'
```

Agent 0 also supplies the relevant repository instructions, constraints,
dependencies, allowed tools, and stop conditions through the agent environment.
The task's `scope` field records intended boundaries; it is not a filesystem
sandbox.
Use `task-ready` to discover dependency-ready TODO work and `task-packet` to
prepare bounded context from an existing record. Verify the reported base
revision, concrete requirement or failure, exact file scope, permitted actions,
required evidence, and stop condition. Reuse suitable existing workers and choose
work based on dependencies; this standard prescribes no provider, model, or worker count.

## Load worker context

```bash
bash .SYSTEMX/SYSTEMX.sh context --agent agent.1
bash .SYSTEMX/SYSTEMX.sh task-show TASK-001
```

The context packet includes current focus, shared context, the master plan, project memory,
that worker's notes, and a summary of its open tasks. It does not preload other
workers' memory or the entire session archive. Use `task-show` to read full
acceptance criteria and dependency IDs, then inspect those dependency records
as needed.

## Review and integration

The worker returns changed artifacts, check results, evidence references,
limitations, and its exact next action. Agent 0 records `needs_review`, inspects
the result, resolves integration conflicts, and records `done` only when the
acceptance criteria are satisfied.

Workers propose changes to shared context and project memory. Agent 0 reviews
and applies those changes. Coordinate shared-file writes explicitly; the local
task-ledger lock does not prevent two workers from editing application files.
Also assign ownership of shared test databases, compilers, browser sessions,
installers, and deployment targets. Retain live job handles and reconcile their
terminal results before starting conflicting replacement work. Run relevant
combined checks after integration; repeat after a relevant change or failure.
The portable `.SYSTEMX/templates/WORKER-REPORT.md` provides a compact report format.

## Session continuity

Each worker updates its own memory before a handoff or context loss. Agent 0
maintains the project resume checkpoint. Follow
[Planning and memory](Planning-and-Memory) to distinguish verified facts,
hypotheses, and historical observations.

Only `agent.0` or `user` can be recorded by the CLI as a completion reviewer.
That convention checks record consistency; it does not authenticate the person
or process entering the value. External-action and release authority remain
governed by the project's actual policies.
