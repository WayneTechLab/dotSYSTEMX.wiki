# Visual Guide

These diagrams explain the `.SYSTEMX` format, including Agent 0, Agent X,
Agent Z, named `.SYSTEMXP` projects, execution waves, and shared-source handoffs.
The existing raster poster predates Agent Y; use the current
[Agent Y diagram and text equivalent](Agent-Y#lifecycle-and-authority-gates)
for the external CLI and pull-request channel.
The arrows show responsibilities and evidence flow. The folder does not launch
workers or install a transport when you open a diagram.

## Four environment cards

[Use-case infographics](Use-Case-Infographics) provides separate 4K cards and
step-by-step text for ChatGPT + Drive, Codex + GitHub, Dots / Codex Cloud, and
Codex / Copilot CLI on a local drive. The source assets travel in `.SYSTEMX/MEDIA`.

## Full-system overview

[![.SYSTEMX full-system map: shared context, Agent 0 and authorized subagents, canonical tasks and generated views, Agent X event logs, Agent Z fixed reviews, execution tools, named .SYSTEMXP children, and versioned setup and recovery.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-full-system.png)](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-full-system-4k.png)

[Download the 4K PNG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-full-system-4k.png) ·
[Native PNG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-full-system.png) ·
[Read the complete text equivalent](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/assets/systemx-full-system.md) ·
[Generation and correction prompts](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/assets/systemx-full-system-prompt.md)

The **3840 × 2160** download is an upscale of the **1672 × 941** imagegen
master. Both are available; the larger canvas does not add native detail.

This poster brings the original standard locations, roles, logs, and toolchain
together. It depicts Agent 0/X/Z; the current format also defines Agent Y in
the linked CLI/PR diagram. Numeric subagents are scoped workers. X/Y/Z records
appear after role activation, and managed installation metadata appears after
installation. Use the linked guides for exact commands and permissions.

| Section | How information moves |
| --- | --- |
| Shared context | Read relevant instructions, Global context, Master Plan, reviewed memory, and checkpoints. |
| Agent 0 and workers | Assign bounded tasks; workers return results and original evidence to the integration owner. |
| Canonical work | Update `WORK/TASKS.json` and focus; generate current and status views from those records. |
| Agent X | Record actual events, actor/time/revision/evidence, retry keys, and due items. Scheduling execution stays external. |
| Agent Y | Delegate an authorized task to one selected installed CLI in an isolated worktree; return changed paths/commit and an opt-in draft PR. Agent 0 runs/cites independent project checks. |
| Agent Z | Assess the fixed 100 questions with evidence; return findings to Agent 0/user for acceptance or a concrete next task. |
| Toolchain | The harness supplies models, processes, permissions, and application tools; local entry points invoke configured work. |
| SYSTEMX PROJECTS | Select `Projects/NAME/.SYSTEMXP` explicitly; children share outer tools and keep separate records. |
| Defaults and recovery | Use selected versions, additive updates, audits, and backup/restore receipts. |

The internal `.SYSTEMX/.systemx/` cache is distinct from an optional sibling
`.systemx → .SYSTEMX` alias. Cloud/Drive/Git transport requires actual authorized
access and verified snapshots; a URL alone neither grants access nor synchronizes
records. Review scores do not authorize work or launch an automatic rebuild loop.
See [technical details](Technical-Guide), [commands](Command-Reference),
[Agent X](Agent-X), [Agent Y](Agent-Y), [Agent Z](Agent-Z), and [project routing](SYSTEMX-Projects).

## Shared context, work, time, and review

![A researched brief and Global/Master Plan context guide Agent 0 and authorized work. Agent X records time and evidence, Agent Z reviews 100 fixed questions, and acceptance produces a saved next action or a finished handoff.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-coordination.png)

**Text equivalent:** keep the researched objective and constraints in shared
context; Agent 0 selects and integrates bounded work; the harness supplies actual
tools and workers. Agent X records meaningful times, attempts, revisions, and
evidence. Agent Z reviews the fixed policy at a completion boundary or on request,
reusing unchanged proof. Agent 0/user accepts against the original criteria or
identifies a concrete gap. Save canonical tasks, generated views, reviewed facts,
and a checkpoint. A later authorized turn reads the relevant current state.

This is the practical shared-brain metaphor: useful project knowledge can
accumulate across turns. It is not model training, AGI, guaranteed improvement,
or an automatic endless work loop. [Turn protocol](One-Shot-Project-Guide#6-keep-each-meaningful-turn-connected).

## From a researched brief to delivery

![Six waves in two stages: research, foundation, and parallel work; then integration, verification and Agent Z review, and authorized delivery. Time and canonical records are maintained across every wave.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-project-waves.png)

**Text equivalent:** wave 0 researches the brief; wave 1 verifies shared
foundations/contracts; wave 2 performs independent scoped tasks; wave 3 integrates
user journeys; wave 4 verifies and reviews; wave 5 delivers within authority and
checks the actual target. Each transition requires the milestone's evidence.
Agent X records events throughout; Agent 0 owns plan/task consistency.

Phases and waves are planning conventions, not extra commands or schema fields.
See the [20-page app walkthrough](One-Shot-Project-Guide) for the route matrix,
research and execution prompts, acceptance gates, and alternative project types.

## Multiple chats and bots, one record authority

![Chats, bots, and subagents submit scoped results to a canonical writer. Shared records are published through an authorized transport and verified before the next run reads them.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-shared-workspace.png)

**Text equivalent:** several readers/workers can use a selected snapshot. One
owner reconciles accepted changes to each canonical record scope. Git, Drive,
a connector, or a cloud snapshot adapter supplies transport. Verify saved
revision, conflicts, and readback before the next session writes. A URL does
not itself grant access, persist changes, or synchronize concurrent edits.
See [shared workspaces, clouds, chats, and bots](Shared-Workspaces-Cloud-and-Bots).

## Folder and record tree

```mermaid
flowchart LR
    Root[".SYSTEMX"] --> Global["GLOBAL / shared context"]
    Root --> Plan["PLAN / Master Plan"]
    Root --> Work["WORK / canonical tasks and focus"]
    Work --> Views["Generated CURRENT and six status views"]
    Root --> Memory["MEMORY / accepted facts and checkpoints"]
    Root --> Agents["AGENTS / 0, optional X/Y/Z, registered workers"]
    Root -. role activation .-> Events["EVENTS / occurrence time and due items"]
    Root -. role activation .-> Jobs["AGENTS/agent.y/JOBS.json / external CLI channels"]
    Root -. role activation .-> Reviews["REVIEWS / policy, requests, scorecards"]
    Root --> Config["project.json / explicit command arrays"]
    Root -. managed install .-> Selected["INSTALLATION.json / selected defaults"]
    Root -. managed install .-> Cache[".systemx / retained releases and operation logs"]
```

**Text equivalent:** Global and Plan preserve purpose; Work owns task state and
focus; Memory holds reviewed knowledge; Agents holds scoped role notes. Activated
X/Y/Z records add event/due ledgers, CLI job channels, and fixed-policy review
records. Configuration selects explicit commands. Managed metadata selects versioned defaults. The
internal `.SYSTEMX/.systemx/` cache differs from the optional sibling alias.

The public distribution stays blank with only Agent 0 registered. New role
activation preserves existing records and starts no runtime process. Generated
views come from canonical records, not independently edited status lists.
[Standard format](Standard-Format) · [Exact casing](Exact-Case-and-Alias).

## Named project scopes

```mermaid
flowchart TD
    Root[".SYSTEMX / shared tools and selected defaults"] --> Outer["Portfolio Global, Master Plan, Agent 0"]
    Root --> Registry["Projects/REGISTRY.json / explicit selection"]
    Registry --> App["WebApp/.SYSTEMXP"]
    Registry --> Research["Research/.SYSTEMXP"]
    Registry --> Bot["BotOps/.SYSTEMXP"]
    App --> AppRecords["App context, tasks, memory; optional X/Y/Z"]
    Research --> ResearchRecords["Research context, tasks, memory; optional X/Y/Z"]
    Bot --> BotRecords["Operations context, tasks, memory; optional X/Y/Z"]
```

**Text equivalent:** one outer installation provides defaults, while each named
child owns separate context, plans, tasks, and memory. X/Y/Z activation is scoped.
The supported path is `.SYSTEMX/Projects/NAME/.SYSTEMXP`; a nameless
`Projects/.SYSTEMXP` and nested `.SYSTEMX` installations are unsupported. No scope
or role is a process tree or an authentication boundary. [SYSTEMX PROJECTS](SYSTEMX-Projects).

## Reuse a review or assess a real change

```mermaid
flowchart TD
    Boundary["Completion boundary or requested review"] --> Match{"Matching report exists<br/>and inputs unchanged?"}
    Match -->|Yes| Reuse["Reuse saved scorecard and evidence"]
    Match -->|No| Assess["Agent Z / same versioned 100 questions"]
    Assess --> Report["Scorecard / unknowns / evidence / delta"]
    Reuse --> Decision["Agent 0 or user / original acceptance criteria"]
    Report --> Decision
    Decision -->|Met| Done["Accept and checkpoint"]
    Decision -->|Concrete gap| Next["Next bounded action or real blocker"]
```

**Text equivalent:** review when needed, reuse identical inputs, and compare only
matching subjects/policies. Changed policy requires a new baseline. The acceptance
owner chooses completion or a bounded next step. Neither a score nor a due item
automatically reopens tasks, executes jobs, or repeats the pipeline.
[Agent X](Agent-X) · [Agent Z](Agent-Z) · [100 questions](Agent-Z-Questions).

## Diagram sources, downloads, and accessibility

The brand is the standalone **`.SYSTEMX`** wordmark. Maintainer attribution stays
separate in project information. The original imagegen logo remains current.
The comprehensive full-system poster is generated raster artwork with a saved
prompt and text equivalent. Three focused workflow diagrams are rendered from
editable Mermaid sources, with PNG previews and SVG exports in the repository's
[asset directory](https://github.com/WayneTechLab/dotSYSTEMX/tree/main/docs/assets).
The earlier six-step raster illustration is retained only as a legacy asset;
current instructions use the diagrams above plus the
[Agent Y CLI/PR workflow](Agent-Y#lifecycle-and-authority-gates). The older
raster artwork has not been redrawn to include Agent Y.

| Diagram | Editable source | Vector | Raster |
| --- | --- | --- | --- |
| Full-system overview | [Imagegen prompt](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/assets/systemx-full-system-prompt.md) | Raster artwork | [Native PNG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-full-system.png) · [4K upscale](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-full-system-4k.png) |
| Shared-context coordination | [Mermaid](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/assets/systemx-coordination.mmd) | [SVG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-coordination.svg) | [PNG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-coordination.png) |
| Project waves | [Mermaid](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/assets/systemx-project-waves.mmd) | [SVG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-project-waves.svg) | [PNG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-project-waves.png) |
| Shared workspace | [Mermaid](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/docs/assets/systemx-shared-workspace.mmd) | [SVG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-shared-workspace.svg) | [PNG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/main/docs/assets/systemx-shared-workspace.png) |

Text equivalents and alt text accompany the diagrams. Color is not the sole
indicator of meaning. Mermaid source also remains readable when a viewer cannot
render it. Update the diagram, explanation, and exports together when behavior
changes. [GitHub's diagram documentation](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).
