# .SYSTEMX Beta.4 Explained — video and source guide

[Watch the public video](https://www.youtube.com/watch?v=5A3k_sLzovU) · [Source release](https://github.com/WayneTechLab/dotSYSTEMX/releases/tag/v1.11.0-beta.4) · [Media release](https://github.com/WayneTechLab/dotSYSTEMX/releases/tag/media-beta-explainer-v1.0) · [English captions](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-beta-explainer-v1.0/SYSTEMX-Beta-Explainer-Captions.en.srt) · [Transcript](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-beta-explainer-v1.0/SYSTEMX-Beta-Explainer-Transcript.md) · [Poster](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-beta-explainer-v1.0/SYSTEMX-Beta-Explainer-Poster.jpg)

This hosted explainer follows one **fictional** task through the portable
`.SYSTEMX` record model. It explains software `1.11.0-beta.4`, Python package
`1.11.0b4`, white-paper edition 2.2, and the twelve current SVGs whose art was
published with beta.3. The [source tag](https://github.com/WayneTechLab/dotSYSTEMX/tree/v1.11.0-beta.4) pins the implementation; this film has a separate media identity and does not update the software package. Read the [white paper](White-Paper), [current visual guide](Current-Visual-Guide), and [first-time setup](First-Time-Setup) for the full references.

## Chapter and scene map

The authored film has 23 scenes under eleven chapters. The final YouTube player
provides the verified chapter times; this guide uses labels so a later edit
cannot leave incorrect timestamps here.

| Chapter | Authored scenes | What the film explains | Source route |
| --- | --- | --- | --- |
| The problem | S01–S02 | A project handoff needs objective, task, and evidence in one reviewable place | [Overview](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.4/README.md) |
| Architecture | S03–S04 | Context, plan, canonical tasks, focus, memory, and explicit child scope | [Architecture map](Current-Visual-Guide#1-architecture-and-selected-scope) |
| First run | S05–S06 | Version-pinned preview, reviewed apply, provider/credential questions | [First-Time Setup](First-Time-Setup) |
| Worked example | S07–S08 | Fictional TASK-001, acceptance criteria, six task states, evidence | [Task Workflow](Task-Workflow) |
| Agent roles | S09–S12 | Agent 0 coordinates; X records time; Y uses one selected CLI; Z reviews supplied evidence | [Detailed agent guides](Detailed-Agent-Field-Guides) |
| Context and governance | S13–S15 | Alpha chooses AUTOBOT references; Agenda is unset; Access Matrix starts default-deny | [Access Matrix](Access-Matrix) |
| Optional workspaces | S16 | Beta records an offline named BOT/DOT workspace | [Agent Beta and Agenda](Agent-Beta-Agent1-and-Agenda) |
| Security and secrets | S17–S18 | Agent1 advisory questions, local key-name inventory, distinct secret consumers | [Security and Support](Security-and-Support) |
| Host toolchain | S19–S20 | Direct CLI or bounded read-only stdio, with host-owned IDE and provider execution | [Agent 0 Toolchain I/O](Agent-0-Toolchain-IO) |
| Evidence | S21–S22 | Source/package versus adopter acceptance, and four maps plus seven guides plus atlas | [Visual guide](Current-Visual-Guide) |
| Start here | S23 | Pin the reviewed beta, select one project, and begin with one bounded task | [Getting Started](Getting-Started) |

## One example you can try

The film's TASK-001 is a teaching example and is **not seeded** in the public
template. After adopting the folder in your own project, ask your assistant:

```text
Use this project's existing .SYSTEMX and select the root or named child
explicitly. Read its current focus, context, Master Plan, and canonical task
ledger. Show one incomplete task, its acceptance criteria, and the evidence
still needed. Keep provider and credential choices unset until I review them.
```

From the containing directory, the optional CLI can preview a pinned first
run. Inspect the preview before any apply:

```bash
systemx first-run --target "$PWD" --profile project --version 1.11.0-beta.4
```

The [exact tagged instructions](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.4/README.md) cover installation, verification, Windows PowerShell, and managed updates. A selected project supplies its own real facts, permissions, and acceptance criteria.

## What the film does and does not demonstrate

The animation illustrates files, commands, records, and decision points. It is
not a recorded run of Codex, Muse, Grok, Kiro, Cursor, an IDE extension, a
cloud deployment, or a malware scan. Agent 0 is a coordinator role; X records
events but does not execute schedules; Y handles a selected CLI handoff but
does not merge or accept; Z scores supplied evidence; Alpha selects reference
files; Beta's named workspace stays offline; Agent1 reports advisory findings.
The stock Access Matrix has 20 rows with no template grant and no project
decisions. Ten Agenda setting definitions are present, all effectively unset.
A reviewed row is recorded intent and does not grant OS, GitHub, IDE, or cloud
permissions. GitHub Actions was disabled for the public source at beta.4
qualification. The film does not establish an adopter's account state, device
security, installed host behavior, deployment, or measured token savings.

The visible twelve-image library has four system maps, seven detailed agent
sheets, and one atlas. The SVGs declare a 7680 × 4320 canvas with selectable
vector labels; generated illustration inside came from smaller native artwork.
Open the [full-size panels](Current-Visual-Guide) and
[reading-order text alternative](https://github.com/WayneTechLab/dotSYSTEMX/blob/v1.11.0-beta.4/.SYSTEMX/MEDIA/Reference/visual-guide.md) for small print, commands, and exact authority boundaries.

## Publication and reuse

[Media release](https://github.com/WayneTechLab/dotSYSTEMX/releases/tag/media-beta-explainer-v1.0) · [Asset checksums](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-beta-explainer-v1.0/SHA256SUMS.txt) · [Transcript](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-beta-explainer-v1.0/SYSTEMX-Beta-Explainer-Transcript.md) · [English captions](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-beta-explainer-v1.0/SYSTEMX-Beta-Explainer-Captions.en.srt). Verify the hosted player, captions, chapter labels, downloads, and release hashes against the final export before relying on them. Source files and Blender production masters remain in the separately managed owner archive; the reusable repository carries no video or render cache. Earlier films retain their original identities: [The Guided Folder](Guided-Folder), [Start with a Folder](Start-with-a-Folder), [advanced walkthrough](Advanced-Walkthrough), and [introduction](Introductory-Video).

**Next step:** [Use the template](https://github.com/WayneTechLab/dotSYSTEMX/generate), [follow first-time setup](First-Time-Setup), and review the [white paper](White-Paper) before adopting the beta in your project.
