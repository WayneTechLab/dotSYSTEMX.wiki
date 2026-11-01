# Advanced walkthrough: inside the coordination layer

**Current beta.4 film:** [Watch the source explainer](Beta-Video-Guide).
The historical [Guided Folder film](Guided-Folder) opens four original system
maps with 13 YouTube chapters. This page preserves
its earlier film edition, chapter links, and historical feature baseline.

**Inside the coordination layer** is a **5 minute 54 second narrated technical
walkthrough** of the implemented `.SYSTEMX` alpha.6 format. Eighteen animated
Blender scenes explain the records, agent responsibilities, tools, task-list
observations, scoped projects, preservation, and evidence boundaries.

[Watch the historical advanced walkthrough](https://www.youtube.com/watch?v=pLQu1JAZfRU) · [Open its archived poster](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0-poster-4K.jpg).

[Watch on YouTube](https://www.youtube.com/watch?v=pLQu1JAZfRU) · [Wayne Tech Lab channel](https://www.youtube.com/@WayneTechLab)

[Download the original Full HD MP4](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0.mp4) ·
[Download the native 4K poster](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0-poster-4K.jpg) ·
[Media release and checksums](https://github.com/WayneTechLab/dotSYSTEMX/releases/tag/media-advanced-v2.0)

[English captions](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0.srt) ·
[Narration transcript](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0-narration.md) ·
[Copyable prompts](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0-prompts.md) ·
[Chapter list](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0-YouTube-chapters.txt) ·
[Editable Blender project](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Advanced-Walkthrough-v2.0.blend) ·
[HTML media index](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/index.html) ·
[Third-party license and narration notices](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/THIRD-PARTY-NOTICES.txt)

The film is **1920 × 1080 at 24 fps**, **353.916666 seconds** long. Its separate
poster was rendered natively at **3840 × 2160**. Synthetic English narration
uses Kokoro `af_heart`; it is not a recording of the creator's voice. Native
geometry, moving task packets, routes, transitions, visible captions, and an
original soundtrack carry the explanation.

For a short orientation first, watch the existing
[1:50 introduction](Introductory-Video). Its edition, film, links, and publication
history remain unchanged.

## Follow the four parts

| Part | What to look for | Related manual |
| --- | --- | --- |
| 1. Whole-system orientation | An accepted outcome, a useful plan, one canonical task ledger, a rich brief, and a bounded follow-up | [Planning and memory](Planning-and-Memory), [task workflow](Task-Workflow), [setup prompt](New-Chat-Setup-Prompt) |
| 2. Coordinated execution | App-native workers, Agent Y's external CLI lane, Agent X events/time, Agent Z supplied-answer review, and ROOT observations | [Agent 0](Agent-0-and-Subagents), [Agent Y](Agent-Y), [Agent X](Agent-X), [Agent Z](Agent-Z), [ROOT](ROOT-Planning-and-Task-Delta) |
| 3. Selected reference detail | Agent Alpha and ten AUTOBOT functions; owner-managed DATA with explicit access boundaries | [AUTOBOT](AUTOBOT-and-Agent-Alpha), [DATA](Local-DATA-Storage), [Access Matrix](Access-Matrix) |
| 4. Projects, tools, and measurement | Independent `.SYSTEMXP` scopes, setup profiles, input-context accounting, preserved updates, and a real local fixture | [SYSTEMX PROJECTS](SYSTEMX-Projects), [CLI and Tools](CLI-and-Tools), [installation](Installation-and-Updates), [tokens and cost](Tokens-Cost-and-Time) |

The [archived alpha.3 four-part 4K field guide](https://github.com/WayneTechLab/dotSYSTEMX/tree/v1.11.0-alpha.3/.SYSTEMX/MEDIA/Infographics) supplies the static
reference layouts. Its alpha.3 media identity is separate from this film edition.

## Read the demonstrations correctly

The native-worker and Agent Y diagrams explain supported responsibilities and
controller behavior. **The film does not show a recorded external Codex job or
published pull request.** The host provides running models, app-native workers,
execution tools, credentials, and permissions. A role record does not start them.
Agent Y's task opt-in, draft PR, review, acceptance, separately authorized merge,
verified cleanup, and retained backup remain distinct gates. A Git worktree is
not an operating-system sandbox.

The recorded local demonstration contains **39 actual CLI executions** involving
**20 synthetic HTML inventory files** and local task/ROOT transitions. It shows
readiness, a local file check, review/acceptance, and a saved harness observation
that becomes stale after canonical task state changes. The displayed
`liveSyncVerified: false` and `executed: false` are deliberate: saved observations
are not a live external readback or a claim of provider execution. The fixture is
**not a completed production web application**.

The download below is the separate context-counting fixture. It does not include
the 20 HTML files or 39 raw command receipts from the local record demonstration.

[Download the context-counting fixture](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Context-Demo-v1.0.zip) ·
[Read its methodology](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SYSTEMX-Context-Demo-METHODOLOGY.md)

Agent Z scores supplied answers against its versioned hundred-question policy;
it does not independently perform those checks. Agent 0 or the user records
acceptance against the task's actual criteria. ROOT compares retained snapshots;
authorized real tools perform reconciliation and fresh readback.

## Understand the input-context comparison

Scene 15 counts text in a **constructed local fixture** using
**tiktoken 0.14.0 / `o200k_base`**. There are **zero benchmark model calls**.
These are input-text counts, not provider billing, measured answer quality,
execution speed, or a universal savings result.

| Long-fixture condition | Per-resume input | Upfront setup and readback | First use including upfront |
| --- | ---: | ---: | ---: |
| A. Full constructed history replay | 7,475 | 0 | 7,475 |
| B. SYSTEMX context-command condition | 1,008 | 8,547 | 9,555 |
| C. Ordinary compact-handoff control | 396 | 7,733 | 8,129 |

All three long-case inputs contain **12 of 12 accepted fact groups** under the
deterministic checker. Fact availability is not an LLM answer-quality score.
The ordinary compact control is smaller than SYSTEMX; setup/readback makes both
structured approaches larger than full replay on the first use in this fixture.

The small one-step counterexample uses **98 / 805 / 195 input tokens** for A/B/C.
SYSTEMX also has **1,009 setup/readback tokens** in that small case. Tracking adds
context overhead there. Choose records for the work's coordination needs and
measure the whole workflow against a practical compact handoff. No projected
future totals, billed savings, or productivity guarantee are part of this film.

## Keep the boundaries visible

- **One task authority:** `WORK/TASKS.json` is canonical; plans, views, event records, and observed harness/bot lists are not competing task ledgers.
- **Selected detail:** Alpha selects reference context from ten AUTOBOT functions; they are not ten automatically running models. `Tokens.MD` concerns design/CSS tokens.
- **Local material:** DATA files are owner-managed, with no automatic ingestion. Git-ignore defaults do not establish privacy, encryption, cloud exclusion, or access control.
- **Existing storage clients:** the Drive profile uses a locally available folder and its authorized synchronization client. SYSTEMX supplies no native cloud connector or background sync service.
- **Preserved adoption:** ordinary updates retain adopted project files and older snapshots. Startup checks only notify. Stock bootstrap replacement is a separate backed-up operation; logged uninstall/restore is a bounded recovery workflow.
- **Reviewable evidence:** format validation does not establish application correctness, provider completion, production readiness, or owner acceptance.

## Chapters and publication identity

The original film has **18 animated scenes and 18 native MP4 chapter markers**.
The prepared streaming chapter list has **17 navigation entries**, combining the
opening company/title scene with project context. The downloadable chapter list
above retains the exact navigation text.

| Start | Chapter |
| --- | --- |
| [00:00](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=0) | Wayne Tech Lab presents .SYSTEMX |
| [00:23](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=23) | A headless coordination layer |
| [00:42](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=42) | Turn the idea into accepted work |
| [01:02](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=62) | A rich brief. A bounded follow-up. |
| [01:21](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=81) | Agent 0 and native subagents |
| [01:40](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=100) | Agent Y: the external CLI lane |
| [02:02](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=122) | Agent X: time and interruptions |
| [02:22](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=142) | Agent Z: repeatable evidence review |
| [02:44](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=164) | ROOT: three TODO surfaces |
| [03:04](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=184) | Agent Alpha and AUTOBOT |
| [03:25](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=205) | DATA and permission boundaries |
| [03:43](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=223) | One workspace, multiple projects |
| [04:02](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=242) | Current setup locations |
| [04:21](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=261) | Measure the context budget |
| [04:53](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=293) | Adopt reviewed defaults, keep project records |
| [05:13](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=313) | Inspect the recorded state |
| [05:35](https://www.youtube.com/watch?v=pLQu1JAZfRU&t=335) | Begin with a small pilot |

**Media edition:** 2.0. **Implemented feature reference:** template
`1.11.0-alpha.6`, source `f942daf38fc7f1661910912dbcf07faaec5ad7aa`.
The media label `media-advanced-v2.0` does not change the installer/defaults
version, add runtime capabilities, or relabel earlier media or white-paper files.
At the film's alpha.6 baseline, GitHub Actions was disabled; film authoring
and checks ran outside the portable template.

The media edition 2.0 release groups the original MP4, native 4K poster,
English captions, narration, prompts, chapter list, context/demo fixture,
methodology, optional editable Blender project, HTML media index, delivery
metadata, and checksums. These media/authoring assets remain separate from the
portable template payload. Use the linked delivery metadata and SHA256SUMS to
check exact file identities; this media edition supplies no provider execution
or downstream application verification.

[Delivery metadata](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/DELIVERY.json) · [SHA256SUMS](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/media-advanced-v2.0/SHA256SUMS) ·
[Versions and changelog](Versions-and-Changelog)

## Use it with a first project

Start with [first-time setup](First-Time-Setup) and one accepted outcome. Read the
[copyable setup prompt](New-Chat-Setup-Prompt), select an exact reviewed version,
and practice a small task before adopting advanced coordination. The
[one-shot guide](One-Shot-Project-Guide) explains the larger project workflow;
the [white paper](White-Paper) supplies the technical argument and its limits.

For the beginner-paced native 4K story, continue with **[Start with a Folder](Start-with-a-Folder)**, media edition 3.0. This film's original edition and publication history remain unchanged.

Created by **Lucas (SatoshiUNO)**. A product of **Wayne Tech Lab LLC**.

[Networks.Chat — portfolio](https://Networks.Chat) ·
[WayneTechLab.com — business](https://WayneTechLab.com)
