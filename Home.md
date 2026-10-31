# .SYSTEMX user manual

<img src="https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-logo.png" alt=".SYSTEMX logo" width="420">

**DOT SYSTEMX keeps a project's objective, work, evidence, and memory connected.**
Use this manual to install the folder, complete a first task, and maintain
continuity across AI chats and agents. Start with the basics below; advanced
coordination and operational details follow them.

> **BETA PRERELEASE.** Interfaces and coverage remain under review.
> Pin reviewed defaults, retain recoverable backups, and validate them in your
> project. See [Release policy](Release-Policy) and [Versions and changelog](Versions-and-Changelog).

**Current beta: [1.11.0-beta.2](https://github.com/WayneTechLab/dotSYSTEMX/releases/tag/v1.11.0-beta.2).** Source `6da4fe2d67b68057b6a15756068e6188d1849767` (direct `main` and peeled tag).
Use its exact versioned instructions for an installation; the wiki is a
changeable manual.
The `v1.9.0-alpha.1` tag was withdrawn after a distribution-manifest mismatch;
do not install it. See [Versions and changelog](Versions-and-Changelog).

[Repository](https://github.com/WayneTechLab/dotSYSTEMX) ·
[First-time setup](First-Time-Setup) · [Agent 0 roster](Agent-0-Roster) ·
[Agent 0 toolchain I/O](Agent-0-Toolchain-IO) ·
[Provider and harness onboarding](Provider-and-Harness-Onboarding) ·
[Copy a setup prompt](New-Chat-Setup-Prompt) ·
[Read current white paper edition 2.1](White-Paper) · [Watch The Guided Folder](Guided-Folder)

## Current beta reference

The beta includes [Agent Beta named BOT/DOT records, Agent1 advisory security
and access review, and Agent Alpha Agenda](Agent-Beta-Agent1-and-Agenda). The
[Access Matrix](Access-Matrix) supplies 20 default-deny standard entries with
no active decisions, ten `unset` Agenda context definitions, and four
access-decision rule states. The [Agent 0 roster](Agent-0-Roster) adds a
read-only CLI/menu/workbook view; [provider and harness onboarding](Provider-and-Harness-Onboarding)
pairs Agent1 setup status and open-question counts with distinct external Codex, Kiro, Grok,
Muse, Copilot, SDK, IDE, BOT, and manual coding-CLI lanes. [Four new guides and seven agent cards](Current-Visual-Guide)
show the beta.1 roles. The [seven detailed agent infographics](Detailed-Agent-Field-Guides)
add folder locations, example prompts, CLI families, flows, and boundaries.
[Edition 2.1](White-Paper) remains the beta.1 paper; the wiki covers beta.2
additions. [Release/deployment counters](Release-and-Deployment-Counters)
report observed GitHub records separately. The initial Agent1 service is
manual stdio and does not install a background daemon. On macOS, Python 3.14
and 3.11 each ran 406 tests, with six skipped and zero failures. The three
release assets were downloaded and matched their published byte counts and
SHA-256 digests; the tagged source ZIP was checked separately.
GitHub Actions remains disabled in this repository.

## The Guided Folder: watch the project take shape

[![The Guided Folder: the .SYSTEMX folder, a garden task, and four system maps.](https://i.ytimg.com/vi/77ZUBxEciXk/maxresdefault.jpg)](https://www.youtube.com/watch?v=77ZUBxEciXk)

[Watch the eight-minute 4K walkthrough](https://www.youtube.com/watch?v=77ZUBxEciXk) ·
[Guide, captions, and all 13 chapters](Guided-Folder) ·
[Four distinct poster chapter links](Guided-Folder#visual-chapter-index-the-four-original-posters)

Follow a fictional community-garden project into an illustrated auditorium.
The four original system maps explain the goal, plan, canonical tasks, Agent
0/X/Y/Z, ROOT, Agent Alpha, all ten AUTOBOT references, DATA, and named
`.SYSTEMXP` scopes. English SDH captions accompany synthetic narration.
The film describes implemented alpha.6 behavior; its garden and agent diagrams
are educational illustrations, rather than a deployed app or recorded provider run.
The preview is a YouTube-derived image; use the player for native 4K playback.

<a id="start-with-a-folder-the-4k-story"></a>
<a id="watch-the-introduction"></a>
<a id="go-deeper-inside-the-coordination-layer"></a>

Earlier films remain available: [1:50 introduction](Introductory-Video),
[5:54 technical walkthrough](Advanced-Walkthrough), and
[9:55 Start with a Folder story](Start-with-a-Folder). Each retains its original
media identity and implementation baseline.

## Historical four-part system at a glance

[![One selected .SYSTEMX or named .SYSTEMXP connects ROOT internal rules/planning, canonical tasks, observed harness and optional bot TODOs, Agent 0/X/Y/Z, AGENTA and ten AUTOBOTS, local DATA and scoped memory. Read-only delta informs authorized reconciliation and readback; provider completion never accepts a task.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-alpha.3/.SYSTEMX/MEDIA/Infographics/systemx-field-guide-01-overview-4k.jpg)](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-alpha.3/.SYSTEMX/MEDIA/Infographics/systemx-field-guide-01-overview-4k.jpg)

[Open / download the full 4K JPEG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-alpha.3/.SYSTEMX/MEDIA/Infographics/systemx-field-guide-01-overview-4k.jpg)

The historical **[four-part 4K field guide](Four-Part-System-Infographic)** starts with one
complete overview, then gives three detailed pages for Agent 0/X/Y/Z and CLI
coordination, AGENTA with all ten AUTOBOTS, and DATA with named `.SYSTEMXP`
projects. The refreshed artwork now includes ROOT internal rules/planning and
SYSTEMX/harness/optional-bot TODO observations and reconciliation. Each page has a separate full-size download and accessible text.
The panel connects shared context, plan, tasks, evidence, tools, and scoped memory.

Agent 0 retains task acceptance. Agent X records events/time, Agent Y carries an
optional task-selected external CLI/PR handoff, Agent Z applies the fixed review,
and **Agent Alpha / AGENTA** routes selected detail from Design, Soul, Memory,
Rules, Research, Brand, Media, Tokens, Data, and Archive. These reference roles
add no automatic worker, recursive checking loop, or permission grant.

[AUTOBOT and Agent Alpha](AUTOBOT-and-Agent-Alpha) explains explicit activation,
bounded requests and unchanged-result reuse. [Local DATA storage](Local-DATA-Storage)
explains the eight payload folders, exact tracked scaffolds, sampled Git-ignore
audit, and privacy limits. Root and named child panels/data stay separate.
Use [CLI and Tools](CLI-and-Tools) to select the command, defaults, and scope.

[Four environment cards](Use-Case-Infographics) cover ChatGPT + Drive,
Codex + GitHub, Dots / Codex Cloud, and a local CLI. Their earlier artwork retains
its stated baseline; the refreshed four-part field guide includes ROOT together
with the Tier 2 panel and existing agent/tooling boundaries.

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
| [Agent 0 roster](Agent-0-Roster) | Find registered roles, named instances, setup paths, and external CLI boundaries |
| [Agent 0 toolchain I/O](Agent-0-Toolchain-IO) | Read local roster/settings/onboarding through project CLI or bounded stdio; review host integration targets |
| [First-time setup](First-Time-Setup) | Preview installation, add project facts, and verify setup |
| [Provider and harness onboarding](Provider-and-Harness-Onboarding) | Review Agent1 security and distinct external Codex, IDE, CLI, and BOT execution boundaries |
| [One-shot project guide](One-Shot-Project-Guide) | Take a researched brief through a complete 20-page app or other deliverable |
| [Shared workspaces, clouds, and bots](Shared-Workspaces-Cloud-and-Bots) | Coordinate authorized chats and workers against explicit record ownership |
| [Daily workflow](Daily-Workflow) | Take a task from an objective to reviewed completion |
| [Visual Guide](Visual-Guide) | See the project loop, folder tree, and record flow |
| [New chat setup prompt](New-Chat-Setup-Prompt) | Copy a prompt to adopt the format or resume in another chat |
| [Prompt cookbook](Prompt-Cookbook) | Ask for solo work, Agent 0 with subagents, review, and recovery |

For multiple projects or channels, use **SYSTEMX PROJECTS**:
`.SYSTEMX/Projects/Project-A/.SYSTEMXP`. Each child keeps separate context,
plans, work, status, sources, decisions, and agent memory. Never install another
`.SYSTEMX` inside the outer folder. The public project registry starts empty; each new scope's agent registry starts with Agent 0 only.
[Create and select a child project](SYSTEMX-Projects).

## 2. Use the records consistently

| Guide | Responsibility |
| --- | --- |
| [SYSTEMX PROJECTS](SYSTEMX-Projects) | Set up separate `.SYSTEMXP` records for multiple projects or channels |
| [AUTOBOT and Agent Alpha](AUTOBOT-and-Agent-Alpha) | Ten on-demand detail specialists and bounded request/result reuse |
| [Local DATA storage](Local-DATA-Storage) | Local payload folders ignored by Git by default, audit, and privacy limits |
| [Planning and memory](Planning-and-Memory) | Context, milestones, verified facts, and session checkpoints |
| [ROOT planning, rules, and task delta](ROOT-Planning-and-Task-Delta) | Optional request/plan structure and observed IDE/cloud task reconciliation |
| [System MAP](System-MAP) | Trace sources, record scopes, toolchain, environments, and evidence routes |
| [Access Matrix](Access-Matrix) | Record project-specific actors, action boundaries, approval sources, and freshness |
| [Task workflow](Task-Workflow) | Ownership, dependencies, status transitions, and generated views |
| [Agent X](Agent-X) | Track human/bot/automation events, observation time, and due items |
| [Agent Y](Agent-Y) | Route an authorized task through a selected CLI provider, isolated branch, and draft-PR handoff |
| [Agent Z](Agent-Z) | Use the fixed 100-question peer review and compare evidence/revision deltas |
| [100 review questions](Agent-Z-Questions) | Read the complete standard rubric |
| [Agent 0 and subagents](Agent-0-and-Subagents) | Harness setup, bounded assignments, routing, logging, and review |
| [Agent 0 roster](Agent-0-Roster) | Read-only role/instance navigation, menu and workbook views, and provider setup paths |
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
role. Activate optional X/Y/Z, Alpha, Beta, or Agent1 records in a compatible
selected version and populate your own project's copy. An empty ledger means no tasks have been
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

The current beta template is **1.11.0-beta.2** (Python package
`1.11.0b2`). It includes selected-scope BOT/DOT, Agent1, Agenda, Access
Matrix records, a roster and provider onboarding view, and a manual local session
helper. GitHub Actions remains
disabled for this repository; maintainers retain local validation evidence.
Published source and package receipts are recorded in
[Versions and changelog](Versions-and-Changelog); deployment and adopter
acceptance require separate evidence. The prior alpha.7 cleanup remains in the
historical release record.

[The Guided Folder](Guided-Folder) is the current eight-minute native 4K
walkthrough, media edition 5.0, with English SDH captions and 13 YouTube chapters.
It demonstrates **alpha.6 behavior**. Its four visual chapter links use the original
static alpha.3 poster exports; the current software version does not relabel
those images or make the educational garden a live provider/deployment result.
Use [Versions and changelog](Versions-and-Changelog) for exact source, tag,
archive pin, package identities, and publication evidence.

[Historical white paper edition 2.0](White-Paper), *Portable Project Coordination for
AI-Assisted Work*, remains a 24-page publication with four original figures,
a reproducible 30-command local walkthrough on Python 3.9/3.14, and a proposed
evaluation. It examines the alpha.4 implementation, was published with alpha.5,
and labels its input-token model hypothetical, without claiming measured savings.
The introduction retains its alpha.5 feature reference and separate media edition
1.0. Application SDKs/business integrations remain host-owned; reusable template
records stay generic. The ROOT-aware four-page artwork keeps its
**1.11.0-alpha.3 media edition** and exact bytes.
`WORK/TASKS.json` retains canonical status and acceptance. ROOT initializes
independently in outer and selected child scopes, compares retained snapshots,
and starts no provider or synchronization service.

The historical [four-page 4K field guide](Four-Part-System-Infographic) depicts
ROOT, `SX-RULES.md`, `SX-MILESTONE.md`, and observed task-list reconciliation
alongside the existing agents, AUTOBOTS, DATA, and named projects. The
[ROOT manual](ROOT-Planning-and-Task-Delta) supplies current Mermaid diagrams
and exact examples.
Agent 0 retains acceptance, X records events/time, Y carries an optional CLI/PR
handoff, Z reviews evidence, and AGENTA supplies selected specialist context
without extra checking loops. Exact release IDs, downloads, validation evidence,
and changes belong in [Versions and changelog](Versions-and-Changelog). `.SYSTEMX` is a
project-maintained operating standard under the [MIT License](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/LICENSE),
maintained by [Wayne Tech Lab LLC](https://github.com/WayneTechLab). Adoption and
template validation do not certify a downstream project's production readiness.

## Complete projects and connect shared work

- [One-shot project guide](One-Shot-Project-Guide): start with a deep-research brief, map a 20-page web app, organize phases/milestones/tasks/waves, coordinate workers, and finish with evidence.
- [Shared workspaces, clouds, chats, and bots](Shared-Workspaces-Cloud-and-Bots): choose repository, portfolio, or hybrid ownership; connect authorized Drive/cloud/local context; reconcile multi-chat and bot handoffs.

Both guides explain the shared-context feedback model and provide copyable prompts.
Verified project knowledge can accumulate across turns; persistence and review
remain explicit rather than automatic model training or a guarantee of AGI.
