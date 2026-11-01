# Current visual guide

The current public graphic set has **four system maps, seven detailed agent guides, and one combined atlas**. Each topic has one canonical SVG in the template. The art is illustrative; exact paths, commands and boundaries are selectable vector text with an adjacent [full text companion](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.3/.SYSTEMX/MEDIA/Reference/visual-guide.md). The SVG canvas is 7680 × 4320; embedded generated art has its own smaller native resolution.

These images explain the selected beta source. They do not start agents, authenticate providers, grant access, or prove deployment. Use the [versioned CLI manual](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.4/.SYSTEMX/docs/CLI-TOOLS.md) before running commands.

## Watch the current source explained

[Watch the beta.4 film](https://www.youtube.com/watch?v=5A3k_sLzovU) · [Read its chapter and scene guide](Beta-Video-Guide) · [Transcript](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-beta-explainer-v1.0/SYSTEMX-Beta-Explainer-Transcript.md). The film animates this twelve-image library around a fictional task. Its software baseline is `v1.11.0-beta.4`; the illustrations keep their beta.3 asset provenance. Use the full-size panels and text companion for exact commands and authority boundaries. The film does not demonstrate a live provider, device security, or downstream deployment.

## Combined overview

![Combined atlas of four system maps and seven agent roles, converging on one canonical task ledger and reviewed evidence.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-atlas.svg)

[Open the full-size atlas](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-atlas.svg) · [Read its complete description](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.3/.SYSTEMX/MEDIA/Reference/visual-guide.md#combined-atlas). The atlas connects scope, task authority, governance, and the host toolchain. Open the separate maps and agent sheets below for their full-size paths, commands, and process flows.

The [separate 8K PNG export pack](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/v1.11.0-beta.3/dotsystemx-1.11.0-beta.3-current-graphics-8k.zip) contains twelve 7680 × 4320 exports, a source-bound manifest, checksums, and the text guide. Its embedded generated illustrations originated at 1672 × 941 pixels; the larger export keeps vector labels sharp without adding native illustration detail. The pack is a release download, outside the portable source.

## Four current system maps

<a id="map-1"></a>

### 1. Architecture and selected scope

![Map of selected .SYSTEMX root and .SYSTEMXP child records.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-architecture.svg)

[Open full-size SVG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-architecture.svg) · [Read full text](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.3/.SYSTEMX/MEDIA/Reference/visual-guide.md#map-1)

**Text equivalent:** Select the intended root or registered child before reading or writing. GLOBAL/CONTEXT.md and PLAN/MASTER-PLAN.md provide purpose and outcomes; WORK/TASKS.json is the sole task-status ledger. WORK/FOCUS.json selects the next useful step. A child has independent records and does not create a second outer installation.

<a id="map-2"></a>

### 2. Task and evidence cycle

![Map of the task, evidence, agent review, and owner acceptance cycle.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-task-cycle.svg)

[Open full-size SVG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-task-cycle.svg) · [Read full text](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.3/.SYSTEMX/MEDIA/Reference/visual-guide.md#map-2)

**Text equivalent:** An authorized objective becomes a scoped task in WORK/TASKS.json. Agent X records events and due items; Agent Y may run one selected installed CLI; Agent Z reviews fixed questions. ROOT compares retained harness and optional bot observations without contacting them. Agent 0 integrates evidence, and the designated owner accepts or saves the remaining work.

<a id="map-3"></a>

### 3. Governance and access

![Map separating Agenda, Access Matrix, BOT/DOT, and security records.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-governance.svg)

[Open full-size SVG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-governance.svg) · [Read full text](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.3/.SYSTEMX/MEDIA/Reference/visual-guide.md#map-3)

**Text equivalent:** Agent Alpha selects from up to ten reference functions. Agenda ships ten setting definitions, all unset; project options are empty. The Access Matrix ships 20 default-deny role rows and four decision-rule states, with no active decisions. Agent Beta records named folders under AGENTB/.SYSTEMXB-BOT_NAME/; Agent1 supports 20 × 20 security questions and ten event buckets. None of these records grants external access or launches a bot.

<a id="map-4"></a>

### 4. First run and toolchain

![Map of first-run setup, host I/O, local DATA, and release records.](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-onboarding.svg)

[Open full-size SVG](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-map-onboarding.svg) · [Read full text](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.3/.SYSTEMX/MEDIA/Reference/visual-guide.md#map-4)

**Text equivalent:** Preview `systemx first-run --target PATH --profile project` before apply. Select a root or registered child and inspect `onboard status` and `onboard plan`. VS Code, Codex, Cursor, Kiro and JetBrains may invoke the reviewed CLI or a host-owned read-only JSON-lines session; this template installs no native MCP or ACP binding. DATA payloads stay local and ignored by Git by default. A version tag or package is not a deployment receipt.

## Seven detailed agent guides

Each role guide shows its record location, an example prompt, a CLI help route, a five-step flow, and an authority boundary. The [detailed field-guide text](Detailed-Agent-Field-Guides) spells these out; the compact table below is navigation.

| Role | Current SVG | Boundary |
| --- | --- | --- |
| Agent 0 | [Open guide](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-agent-0.svg) | Coordinates canonical tasks, roster, evidence and owner acceptance; its records do not grant host permissions. |
| Agent X | [Open guide](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-agent-x.svg) | Records event history, occurrence times and due items; it does not run a scheduler. |
| Agent Y | [Open guide](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-agent-y.svg) | Carries one selected task through an installed CLI and optional draft PR; it does not merge or accept a task. |
| Agent Z | [Open guide](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-agent-z.svg) | Applies its fixed 100-question advisory review; a scorecard is evidence, not acceptance. |
| Agent Alpha | [Open guide](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-agent-alpha.svg) | Selects up to ten AUTOBOT references; Agenda starts unset and does not start workers. |
| Agent Beta | [Open guide](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-agent-beta.svg) | Records named offline BOT/DOT workspaces; a folder does not authenticate a provider. |
| Agent1 | [Open guide](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.11.0-beta.3/.SYSTEMX/MEDIA/Infographics/systemx-agent-1.svg) | Supports warning-only security and access review; no check certifies a device clean. |

## Historical editions

The earlier [four-part alpha.3 posters](https://github.com/WayneTechLab/dotSYSTEMX/tree/v1.11.0-alpha.3/.SYSTEMX/MEDIA/Infographics) and [beta.1 graphic set](https://github.com/WayneTechLab/dotSYSTEMX/tree/v1.11.0-beta.1/.SYSTEMX/MEDIA/Infographics) remain in immutable release history. They are not embedded as current graphics. The [edition 2.2 white paper](White-Paper) examines beta.4; these illustrations retain their beta.3 art provenance.
