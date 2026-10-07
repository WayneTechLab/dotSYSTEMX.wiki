# Security and support

> **ALPHA — USE AT YOUR OWN RISK.** `.SYSTEMX` is experimental and may change daily.
> Pin a reviewed release, keep recoverable backups, and validate it in your project.
> Template checks do not certify production readiness. See [release policy](Release-Policy).

**Current alpha: [1.8.9-alpha.1](https://github.com/WayneTechLab/dotSYSTEMX/releases/tag/v1.8.9-alpha.1)** · [Alpha1 branch](https://github.com/WayneTechLab/dotSYSTEMX/tree/Alpha1)

Start with [first-time setup](First-Time-Setup),
[release policy](https://github.com/WayneTechLab/dotSYSTEMX/wiki/Release-Policy),
and [uninstall and cleanup](https://github.com/WayneTechLab/dotSYSTEMX/wiki/Uninstall-and-Cleanup).
Use the [Access Matrix](Access-Matrix) to document the project's real actor,
resource, operation, approval, and freshness boundaries. The matrix is a
review aid, not an access-control mechanism. Verify the actual host and service
permissions before a consequential action; role names, task ownership, and
Agent Z scores do not confer them. The [System MAP](System-MAP) records where
sources and evidence belong without storing credentials or a second task list.

For bugs, questions, and feature requests, use
[GitHub Issues](https://github.com/WayneTechLab/dotSYSTEMX/issues).
Include `systemx --version`, the selected defaults version from
`systemx status --target PATH`, OS/Python version, setup profile, expected behavior,
and a minimal reproduction in a temporary project. An old copied root `VERSION`
may differ from the active defaults; report both when relevant.

Review and redact logs before posting. Status and operation receipts can contain
local paths; exported context can contain private project data. Share only the
smallest sanitized evidence needed. Sensitive vulnerabilities use the
[private reporting path](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/SECURITY.md).

Support is community/maintainer best effort, without an SLA or guaranteed release
date. This project does not operate a hosted service, manage your cloud accounts,
or install an MCP server. A passing template check is not a production audit.

## Repository protection scope

As verified on 2026-10-07, this upstream public repository has GitHub secret
scanning, secret-scanning push protection, and Dependabot vulnerability alerts
enabled. Automated Dependabot security updates and GitHub Actions are disabled.
An active ruleset blocks deletion and non-fast-forward pushes on `main` and
`Alpha1`; it does not require a pull request, approval, or status check. Local
release verification therefore needs its own retained evidence. These
settings do not transfer automatically to repositories created from this
template, and no scanning setting guarantees detection of every secret or
vulnerability. Configure the adopted project's own protections and review
its actual access boundaries.

For the 1.8.9 release, the requested Codex Security Deep Scan did **not start**:
this host lacked the managed filesystem permission profile required by that
tool. The [release readiness record](Code-Review-and-Readiness#current-release-evidence-189-alpha1)
reports the checks that did run and their limits. Do not describe the missing
plugin scan as a pass or as evidence that no vulnerabilities exist.

## Private security reports

.SYSTEMX is experimental alpha software, provided under the [MIT License](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/LICENSE)
without warranty. It is not a production-readiness or security certification.

Report suspected vulnerabilities privately through
[GitHub private vulnerability reporting](https://github.com/WayneTechLab/dotSYSTEMX/security/advisories/new).
That repository feature is enabled. Include the affected release/tool version,
platform, expected boundary, and minimal sanitized reproduction. Never include
credentials, customer information, or private project records in a public issue.

Reports are reviewed as maintainer capacity permits. There is no guaranteed
response time, supported-version window, or backport commitment during alpha.
Report issues in older releases too and identify the affected versions; do not
assume an older numeric version is security-supported. Corrections will identify
their affected and fixed versions when known.

The template manager downloads explicitly selected defaults and can run configured
project commands with the caller's permissions. Review publishers, sources,
commands, and target paths. Distribution fingerprints check consistency with
their manifest; they do not independently authenticate a publisher. The selected
release cache is checked for unexpected files, links, and directories before its
Python runner executes. For an exact remote tag, an independently obtained
`--archive-sha256` digest can pin the downloaded codeload ZIP before parsing.
In the 1.8.9 check-only manager, opted-in startup discovery reads
release metadata and cannot download or select the unpinned archive. Older
preserved root managers may still select at startup; refresh them before
enabling `on-start`. See
[installation and updates](Installation-and-Updates#independent-archive-pin).
Direct manager, runner, and release-script entry points enter Python `-I` mode
before imports. Named local helpers load from their source bytes, blocking
unlisted local modules and substituted `.pyc` files in those direct paths. The
installed `systemx` console entry point resolves its package using the initial
Python import paths before restarting in isolated mode. If `PYTHONPATH` or the
working directory is untrusted, start a reviewed virtual environment's Python
with `-I -B -m systemx` so the first import is isolated. Library imports inherit
the host application's Python trust environment. These guards do not
authenticate those named source files, a publisher, or the host Python
installation. Use a trusted interpreter and package installation. The optional
white-paper tools also start isolated, accept only HTTPS and internal PDF links,
and reject linked figure roots. On POSIX systems, they anchor output writes to
an opened directory and reject linked final outputs; the legacy PDF builder
also rejects hardlinked outputs. Native Windows publication fails closed until
equivalent directory-descriptor protection is available. A published paper
edition is preserved in place; build a separate draft before publishing a new
edition. See the [research paper format](Research-Paper-Format).
Fresh setup refuses conflicting executable defaults;
updating an older managed installation may require an explicit, backed-up
[bootstrap refresh](Installation-and-Updates#select-lock-or-update-a-version).
That refresh handles eight recognized stock bootstrap and launcher files; it
can add a genuinely absent historical stock file, while backing up only files
it replaces. The current manager newly selects releases 1.8.7-alpha.1 or newer.
An already selected verified older snapshot can run through a compatibility shim
while a reviewed migration is prepared; its old code retains historical limits.
GitHub's immutable-release setting protects releases published after it was
enabled on 2026-10-05; earlier releases are not retroactively protected. Avoid
administrator privileges, protect project data and operation logs, coordinate
writers, and keep recoverable backups.

Project-specific security guidance remains in
[.SYSTEMX/docs/SECURITY.md](https://github.com/WayneTechLab/dotSYSTEMX/blob/main/.SYSTEMX/docs/SECURITY.md). Adopting projects must define
their own security contacts, deployment boundaries, and incident process.
