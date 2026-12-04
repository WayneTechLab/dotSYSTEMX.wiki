# .SYSTEMX Control beta.15 native acceptance

On December 4, 2026, all four dotSYSTEMX Page links and all four workflow cases passed in Codex for Mac. The native add-on was `0.1.0-beta.15`. Reviewed setup used pinned core `1.11.0-beta.4`.

## Dashboard links

| Page link | Native destination | Result |
| --- | --- | --- |
| Agents | Agents & bots | Pass |
| Bots | Provider accounts | Pass |
| Connections | Advanced settings | Pass |
| Setup | Start New Project | Pass |

The native test returned to the Page between clicks. The earlier signed-in Chrome test encountered a web plugin listing failure or did not expose a destination. The supported path for the local add-on is the Codex desktop Page or the Codex sidebar.

## Full native walkthrough

| Case | Result |
| --- | --- |
| Reviewed setup | Present, absent and blocked folder states displayed correctly. An empty test folder and an existing codebase completed reviewed setup at the exact selected destinations. |
| Project switching | Exact A, B and duplicate-name decoy bindings held. Staging a dropdown choice left the current folder bound until explicit open. Cancel preserved the unsaved draft. |
| Provider accounts | Three mock account records stayed scoped to the selected project. A separate read-only project exposed no records and disabled Apply. |
| Markdown | The applied file matched its expected 2,093 bytes and SHA-256 and retained mode `0640`. |

An independent post-run disk audit accounted for 1,644 baseline files and 1,103 expected additions. Both original custom files retained their contents and permissions. The approved Markdown append was the only baseline file change.

The add-on is a local beta tested on Mac. Public directory review and publication are separate from this acceptance run.
