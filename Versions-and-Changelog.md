# Versions and changelog

**Current managed-install release: 1.5.0** · [GitHub releases](https://github.com/WayneTechLab/dotSYSTEMX/releases)

Template versions, per-project selection, and application versions are separate.
Managed projects report their selected defaults with `systemx status --target ...`.
The outer `.SYSTEMX/VERSION` is preserved as the original seed version; it does
not change when a managed project selects newer defaults.

## Downloads

- [Folder-only SYSTEMX ZIP](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/v1.5.0/SYSTEMX-1.5.0.zip)
- [Python library wheel](https://github.com/WayneTechLab/dotSYSTEMX/releases/download/v1.5.0/dotsystemx-1.5.0-py3-none-any.whl)
- [Platform verification](https://github.com/WayneTechLab/dotSYSTEMX/actions/runs/36394919943)

The suite includes 95 tests across Windows, macOS, and Linux with Python 3.9
and 3.13. Filesystem-specific alias cases run where supported. Lifecycle checks
cover preview-only behavior, records and host-file preservation, failed operations,
backup integrity, restore refusal, scoped audits, and read-only guide menus.
The library's install/uninstall lifecycle is also checked in an isolated environment.
These checks do not measure an LLM's token savings or certify cloud synchronization.

## Reproducible setup URLs

| Purpose | URL or command |
| --- | --- |
| Stable discovery | [Getting started](Getting-Started) |
| Exact source release | [v1.5.0](https://github.com/WayneTechLab/dotSYSTEMX/tree/v1.5.0) |
| Exact chat setup | [Chat guide at v1.5.0](https://raw.githubusercontent.com/WayneTechLab/dotSYSTEMX/v1.5.0/.SYSTEMX/profiles/chat.md) |
| Exact Python package from Git | `python -m pip install "git+https://github.com/WayneTechLab/dotSYSTEMX.git@v1.5.0"` |
| Version selection for an unpinned project | `systemx update --target "/path/to/project" --version 1.5.0` |

The library's initial install uses its bundled release unless an exact version
or local source is supplied. New installs are pinned and use manual updates.
See [Installation and updates](Installation-and-Updates) for unlocking, selection,
relocking, and opt-in startup updates. Older manual-copy releases do not have
installer manifests; adopt a managed-install release without overwriting their
records, then reconcile compatibility through [Upgrading](Upgrading).

Release details belong here. The public README remains the product overview and
adoption entry point; an offline changelog remains inside the portable folder.

## 1.5.0

- Added honest token/cost/time guidance, a measurement approach, and new Technical,
  Stack, About, First-Time Setup, and Uninstall guides.
- Added preview-first `first-run` with explicit apply, empty configuration seeding,
  preservation of existing settings, and clear remaining setup steps.
- Added local install/update/policy/alias/first-run operation receipts and an
  offline audit of the selected project's installation footprint.
- Added reversible uninstall to a new external same-filesystem backup, including
  user records, file inventories, raw-byte hashes, alias handling, and an external log.
- Added verified restore with conflict refusal and failure/recovery receipts;
  package removal and manual integrations have separate logged cleanup instructions.
- Kept updates additive, new installs pinned/manual, reusable records blank,
  exact-case path guards active, and all existing host files protected.

## 1.4.0

- Standardized the public name and canonical folder spelling as `.SYSTEMX`.
- Added shared exact-case guards for installers, updates, library calls, local
  sources, remote archives, and direct project commands, including mixed-case conflicts.
- Added an opt-in relative `.systemx -> .SYSTEMX` alias through setup, CLI,
  menu, and library. Case-insensitive filesystems need no extra directory entry.
- Added path diagnostics, conflict recovery guidance, explicit LLM and chat
  naming rules, and portable alias checks across Linux, macOS, and Windows.
- Preserved all project records, version pins, earlier snapshots, root defaults,
  and the compatible nested manager cache. No case-conflict data is merged or deleted.

## 1.3.0

- Added setup profiles for project roots/VS Code, OS directories, local Google
  Drive folders, and LLM chats, using one canonical template and record format.
- Added a Python library and CLI, Bash and PowerShell installation entry points,
  exact version selection, per-project pins, and manual updates by default.
- Added immutable default snapshots and an additive updater that preserves all
  existing project files, directories, and prior releases, including upstream removals.
- Added opt-in startup updates with an offline override and manual major-version
  changes; no background OS scheduler or automatic user-record migration.
- Added a fingerprinted distribution inventory, local writer locking, state
  history, dry-run planning, and local chat packet export without uploads.

## 1.2.0

- Added a compact focus record and generated CURRENT.md, linked to existing
  task state and optional dated checkpoints. Focus changes preserve task history.
- Added advisory dependency-ready task selection and bounded worker packets
  with explicit source-revision provenance and selected-owner memory.
- Prioritized focus tasks in resume context; retained bounded loading and
  independent historical checkpoints.
- Added evidence categories, compact worker reports, live-job ownership and
  changed-condition retry guidance, and a record-preserving upgrade guide.
- Applied reusable lessons from existing SYSTEMX deployments without importing
  their project records, provider configuration, domain rules, or agent runtime.
- Added a canonical format contract and `validate --template` for blank public
  distributions, including seed fingerprints and an explicit file inventory.
- Replaced source-specific component restrictions with the public distribution
  inventory; adopted projects can add their own linked supporting documents.
- Standardized task-note terminology and instruction-precedence guidance;
  aligned the optional message schema with its documented evidence requirements.
- Enforced chronological history and consistent current fields, and replaced
  recursive dependency traversal so long task chains remain valid.

## 1.1.0

- Added an LLM start/resume entry point, global project context, master plan,
  shared project memory, and session checkpoint templates.
- Added Agent 0 coordination, a worker registry, and per-agent memory files.
- Added one canonical task ledger with generated TODO, WORKING-ON, BLOCKED,
  REVIEW, DONE, and CANCELLED pages.
- Added work/status/context commands, dependency and acceptance checks,
  transition history, and guarded local writes.
- Kept all project records empty in the reusable template. Role registration
  does not start agent processes, and context loading does not sync global memory.

## 1.0.0

- Extracted a standalone operations standard from the upstream `.SYSTEMX` folder.
- Consolidated overlapping setup and instruction packets into one standard,
  one setup guide, and reusable project templates.
- Removed the local builder, asset collections, embedded application starter,
  provider-specific provisioning, automatic Git hooks, and historical project state.
- Added explicit project command configuration, a portable launcher, local
  validation, and regression checks. No app or cloud provider is preconfigured.
- Retained the upstream MIT notice and recorded the exact source revision in
  [SOURCE.json](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/.SYSTEMX/SOURCE.json).

This version belongs to the operations template. Downstream products own their
application versions and release histories separately.
