# .SYSTEMX user manual

<img src="https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-logo.png" alt=".SYSTEMX logo" width="420">

**DOT SYSTEMX keeps a project's objective, work, evidence, and memory connected.**
Use this manual to install the folder, complete a first task, and maintain
continuity across AI chats and agents. Start with the basics below; advanced
coordination and operational details follow them.

> **ALPHA — USE AT YOUR OWN RISK.** Experimental and subject to daily change.
> Pin reviewed defaults, retain recoverable backups, and validate them in your
> project. See [Release policy](Release-Policy) and [Versions and changelog](Versions-and-Changelog).

**Current alpha: [1.10.0-alpha.2](https://github.com/WayneTechLab/dotSYSTEMX/releases/tag/v1.10.0-alpha.2).**
Use its exact versioned instructions for an installation; the wiki is a
changeable manual.
The `v1.9.0-alpha.1` tag was withdrawn after a distribution-manifest mismatch;
do not install it. See [Versions and changelog](Versions-and-Changelog).

[Repository](https://github.com/WayneTechLab/dotSYSTEMX) ·
[First-time setup](First-Time-Setup) · [Copy a setup prompt](New-Chat-Setup-Prompt) ·
[Read the illustrated research paper](White-Paper)

## The complete system at a glance

[![.SYSTEMX full-system map: shared context, Agent 0 and authorized subagents, canonical tasks and generated views, Agent X event logs, Agent Y selected CLI/worktree and draft-PR handoffs, Agent Z fixed reviews, execution tools, named .SYSTEMXP children, and versioned setup and recovery.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-full-system.png)](Visual-Guide#full-system-overview)

[Open the full-system poster and accessible walkthrough](Visual-Guide#full-system-overview)
for the examined alpha.5 CLI/`.SYSTEMXP` baseline. It connects Agent 0/X/Y/Z,
app-native workers, an authorized external CLI, records, tooling, project scopes,
and installation logs. The poster separates the .SYSTEMX management CLI, configured project tools,
app/IDE workers, and Agent Y's external CLI lane. It shows the exact
`.SYSTEMX/Projects/Project-A/.SYSTEMXP` child path and the shared outer tools.
Use [CLI and Tools](CLI-and-Tools) to select the correct command and scope.
[Agent Y](Agent-Y) gives the exact lifecycle and command examples; the optional
channel was introduced in **1.9.0-alpha.2**.
Its PR path keeps draft creation, accepted-ready, cancellation-close, and
merged-and-accepted cleanup separate; Agent Y supplies no merge command.
Older 1.8.9-alpha.1 installations do not include Agent Y. See
[Versions and changelog](Versions-and-Changelog).

[Choose one of four use-case cards](Use-Case-Infographics) for ChatGPT + Drive,
Codex + GitHub, Dots / Codex Cloud, or a local CLI, with separate 4K downloads.

## Tier 2: request project detail on demand

[AUTOBOT and Agent Alpha](AUTOBOT-and-Agent-Alpha) documents the ten-specialist
panel at `.SYSTEMX/AUTOBOT/`, separate optional `agent.a` activation, bounded
request/result reuse, and root/child ownership. [Local DATA storage](Local-DATA-Storage)
explains the eight payload folders, exact tracked scaffolds, effective Git-ignore
audit, and privacy limits. These are documents and local record tools; they add
no background workers, model calls, recursive check loop, or permission grants.
The [live tier diagram](Visual-Guide#tier-2-autobot-detail-and-local-data) extends
the earlier CLI/`.SYSTEMXP` poster above without changing its frozen artwork.

## 1. Understand the working model

One workspace has one canonical **`.SYSTEMX`** installation. It holds the project's
context, Master Plan, tasks, accepted facts, and agent notes. Agent 0 coordinates
that information and reviews results. Your assistant's app, CLI, or IDE supplies
the tools and actual running agents.

The daily loop is **understand → plan → work → verify → review → checkpoint**.
A new session reads the saved state, checks what has changed, and continues the
next incomplete step. The same format can support software, research, operations,
or another process with clear outcomes and evidence.

| Start here | What you will learn |
| --- | --- |
| [Getting started](Getting-Started) | Choose a project, directory, Drive, or chat workspace |
| [First-time setup](First-Time-Setup) | Preview installation, add project facts, and verify setup |
| [One-shot project guide](One-Shot-Project-Guide) | Take a researched brief through a complete 20-page app or other deliverable |
| [Shared workspaces, clouds, and bots](Shared-Workspaces-Cloud-and-Bots) | Coordinate authorized chats and workers against explicit record ownership |
| [Daily workflow](Daily-Workflow) | Take a task from an objective to reviewed completion |
| [Visual Guide](Visual-Guide) | See the project loop, folder tree, and record flow |
| [New chat setup prompt](New-Chat-Setup-Prompt) | Copy a prompt to adopt the format or resume in another chat |
| [Prompt cookbook](Prompt-Cookbook) | Ask for solo work, Agent 0 with subagents, review, and recovery |

For multiple projects or channels, use **SYSTEMX PROJECTS**:
`.SYSTEMX/Projects/Project-A/.SYSTEMXP`. Each child keeps separate context,
plans, work, status, sources, decisions, and agent memory. Never install another
`.SYSTEMX` inside the outer folder. The public registry starts empty.
[Create and select a child project](SYSTEMX-Projects).

## 2. Use the records consistently

| Guide | Responsibility |
| --- | --- |
| [SYSTEMX PROJECTS](SYSTEMX-Projects) | Set up separate `.SYSTEMXP` records for multiple projects or channels |
| [AUTOBOT and Agent Alpha](AUTOBOT-and-Agent-Alpha) | Ten on-demand detail specialists and bounded request/result reuse |
| [Local DATA storage](Local-DATA-Storage) | Local payload folders ignored by Git by default, audit, and privacy limits |
| [Planning and memory](Planning-and-Memory) | Context, milestones, verified facts, and session checkpoints |
| [System MAP](System-MAP) | Trace sources, record scopes, toolchain, environments, and evidence routes |
| [Access Matrix](Access-Matrix) | Record project-specific actors, action boundaries, approval sources, and freshness |
| [Task workflow](Task-Workflow) | Ownership, dependencies, status transitions, and generated views |
| [Agent X](Agent-X) | Track human/bot/automation events, observation time, and due items |
| [Agent Y](Agent-Y) | Route an authorized task through a selected CLI provider, isolated branch, and draft-PR handoff |
| [Agent Z](Agent-Z) | Use the fixed 100-question peer review and compare evidence/revision deltas |
| [100 review questions](Agent-Z-Questions) | Read the complete standard rubric |
| [Agent 0 and subagents](Agent-0-and-Subagents) | Harness setup, bounded assignments, routing, logging, and review |
| [Subagent processing](Subagent-Processing) | Follow a worker through dispatch, execution, evidence, review, and recovery |
| [Advanced use cases](Advanced-Use-Cases) | Apply the format to features, incidents, research, shared folders, and multiple projects |
| [Evidence and acceptance](Evidence-and-Acceptance) | Define what each check proves and when work is actually done |
| [Anti-drift and long-running work](Anti-Drift-and-Long-Running-Work) | Sustain direction across many tasks, interruptions, and handoffs |
| [Tokens, cost, and time](Tokens-Cost-and-Time) | Understand possible savings and measure accepted outcomes fairly |

Use `WORK/TASKS.json` as the task-status authority. `WORK/FOCUS.json` selects the
current objective and task/checkpoint pointers; generated `CURRENT.md` summarizes
them. Generated TODO, WORKING-ON, BLOCKED, REVIEW, DONE, and CANCELLED pages are
views of the selected ledger. “Global” refers to shared context within that scope;
the outer Global context holds explicitly shared workspace constraints.

Begin each session with `START-HERE.md` in the selected defaults; use that
release's `docs/FIRST-RUN.md` for setup. These versioned files are authoritative
for their release, while this wiki is a reference that can change. In managed
installations, the chosen defaults live in a versioned cache while project
records remain in the outer `.SYSTEMX` or the explicitly selected child `.SYSTEMXP`. See [Standard format](Standard-Format).

## 3. Choose and maintain your installation

| Location or operation | Guide |
| --- | --- |
| Repository / VS Code project | [Project setup](Setup-Project) |
| Windows, macOS, or Linux directory | [Directory setup](Setup-Directory) |
| Locally synchronized Google Drive folder | [Google Drive setup](Setup-Google-Drive) |
| LLM chat with attachments or file tools | [Chat setup](Setup-LLM-Chat) |
| Exact spelling and optional lowercase alias | [Exact casing and alias](Exact-Case-and-Alias) |
| Install, pin, select defaults, and opt into check-only startup notices | [Installation and updates](Installation-and-Updates) |
| Preserve records during migration | [Upgrading](Upgrading) |
| Inspect logs, remove an install, and restore its backup | [Uninstall and cleanup](Uninstall-and-Cleanup) |

Keep the exact name **`.SYSTEMX`**, including the dot and uppercase letters.
For an existing managed installation, preview the backed-up
[`bootstrap-refresh` migration](Installation-and-Updates#select-lock-or-update-a-version)
with the new external tool before selecting new defaults. Fresh setup stops on a
conflicting preexisting executable default for review.
The public distribution contains blank project records and only the `agent.0`
role. Activate optional X/Y/Z records in a compatible selected version and
populate your own project's copy. An empty ledger means no tasks have been
recorded; it does not mean the project is complete.

## 4. Integrate and operate

| Advanced reference | Use it for |
| --- | --- |
| [Technical Guide](Technical-Guide) | File layout, manager internals, boundaries, and extension design |
| [Stack Guide](Stack-Guide) | Connect an existing application's tools and commands |
| [Library integration](Library-Integration) | Use the optional Python package and CLI |
| [Configuration and quality](Configuration-and-Quality) | Register real checks, builds, and authorized delivery commands |
| [CLI and Tools](CLI-and-Tools) | Choose installed CLI, trusted local launcher, project tools, or Agent Y provider |
| [Command reference](Command-Reference) | Find exact syntax and flags |
| [Operations and troubleshooting](Operations-and-Troubleshooting) | Diagnose conflicts, failures, and interrupted work |
| [Security and support](Security-and-Support) | Handle private records, report issues, and get help |
| [Code review and readiness](Code-Review-and-Readiness) | See current release evidence, historical reviews, and limits |

Plain documents need no runtime. Optional tools require Python 3.9+ and use its
standard library. The format supplies neither a model nor a background worker,
cloud application, or MCP server. Recorded roles and scopes do not grant access
to external services or authenticate an agent.

## 5. Project background and releases

Read [About .SYSTEMX and the founder's note](About) for the origin of DOT SYSTEMX,
its connection to the larger Firebase/Google Cloud template, and its long-term
goal. [Contributing](Contributing) explains how to improve this public standard.

The current alpha tool is **1.10.0-alpha.2**. It adds an on-demand Tier 2
AUTOBOT panel coordinated by Agent Alpha and explicitly ignored local DATA
storage. The ten specialists keep selected design, purpose, memory, rules,
research, brand, media, design-token, data, and archive detail. Agent 0 owns task
acceptance; X records time, Y returns an optional CLI/PR handoff, and Z reviews
the evidence. Agent Alpha supplies only the requested specialist context;
unchanged requests/results are reused with their original evidence time. Exact release IDs, downloads,
validation evidence, and changes belong in
[Versions and changelog](Versions-and-Changelog). `.SYSTEMX` is a
project-maintained operating standard under the [MIT License](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/LICENSE),
maintained by [Wayne Tech Lab LLC](https://github.com/WayneTechLab). Adoption and
template validation do not certify a downstream project's production readiness.

## Complete projects and connect shared work

- [One-shot project guide](One-Shot-Project-Guide): start with a deep-research brief, map a 20-page web app, organize phases/milestones/tasks/waves, coordinate workers, and finish with evidence.
- [Shared workspaces, clouds, chats, and bots](Shared-Workspaces-Cloud-and-Bots): choose repository, portfolio, or hybrid ownership; connect authorized Drive/cloud/local context; reconcile multi-chat and bot handoffs.

Both guides explain the shared-context feedback model and provide copyable prompts.
Verified project knowledge can accumulate across turns; persistence and review
remain explicit rather than automatic model training or a guarantee of AGI.

## Optional Gusto HR package

[Set up Gusto and test without an account](Gusto-HR-Integration) with portable
HR page/role/data contracts and fictional fixtures. WebAppX supplies the
synthetic management, employee, manager and contractor portals plus a
development-only genuine SDK directory. Real Demo access uses application-specific
credentials; no shared public test key or payroll execution is enabled.
