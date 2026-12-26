# Release checks · 26 December 2026

**The SharePoint Codex · SFX-CODEX-MML-2026**

Tested the underlying application during development in headless Microsoft Edge on Windows. Automated browser checks used temporary test copies with the same runtime and inline test instrumentation. The visible app, responsive layouts and print output were also rendered separately. Test code and profiles are excluded from the release.

## Launch copy

- [x] Verified **What's Inside?** and all 11 guide links at 320, 768 and 1440 CSS pixels in Edge. Inspected the light and dark dialogs and the Script Forge reminder.
- [x] At each width, checked 215 reminder placements across 179 rendered states. These include 86 diagnostics, 32 default generators, 24 change previews, three installation scripts, 15 service examples, 12 reference sheets, 37 command tips and all six Kerberos failure paths. Checked that the other 26 tips have no script reminder.
- [x] Inspected the text passed to the Copy and Download handlers. Clipboard input preserves the snippet. The 173 PowerShell and SQL download cases retain a final comment. All 32 bundled plans include the reminder.
- [x] Parsed 137 generated PowerShell downloads and the combined bundle with the PowerShell 7.7 parser. No syntax errors were reported. The bundle contains 32 function definitions.
- [x] Compared the embedded reference data and generator definitions to the supplied working copy byte for byte. Checked that release metadata reports 1.0.

## Browser checklist during development

- [x] Opened all **21 sections** and 11 representative details in light and dark at 320, 768 and 1440 CSS pixels. Repeated at 320 with compact density and 125% text. The 256 renders showed no document or main-view horizontal overflow. Large reference tables scroll within their own region.
- [x] Checked solid text/background combinations in those views and in the search, settings and guide dialogs. The final pass found no sampled ratio below 4.5 to 1. Removed the transition that had briefly mixed foreground and background themes.
- [x] Opened **426 indexed routes** in three batches. These cover 21 sections, 86 issues, 32 generators, 63 tips, four runbooks, 12 phases, 15 services, 12 reference sheets and 181 glossary terms. Also tested both health tabs. No missing view or uncaught application exception was observed in the final batches.
- [x] Ran **120 interaction assertions** at 320 and again at 1440. Checked palette shortcuts, arrow selection, Enter, slash, sidebar collapse, fuzzy queries, filtered queries, highlighting output, zero-result recovery, toolkit add/remove, decoder matches, saved checks, snapshots and the interactive diagrams.
- [x] Tested example searches including **se: script: IIS**, **spo: script: Grant**, **issue: 404.13**, **term: KDC**, **spo: 403** and the misspelling **Kerbros**.
- [x] Ran keyboard and compatibility checks at 320 and 1024. Exercised forward and reverse drawer focus wrapping, Escape, search focus and restoration, keyboard definitions, and programmatic focusability of controls in 12 workflows. Used the hub select control to move a site without dragging.
- [x] Loaded seeded theme, platform, phase, collapsed state and prior health responses. Verified an SE issue and generator with an SPO default, and the original answer positions.
- [x] Tested invalid calendar dates, leap years, unknown route IDs, malformed URL protocols, a credential-like URL and script interpolation input. Verified rejection or safe recovery.
- [x] Checked all 32 parameter round trips, Safe mode restoration and change prompts. Captured individual, bundle and HTML-report Blob creation without saving private test data to a browser download folder.
- [x] Generated actual PDFs in Edge from **#/codex/se-503** (2 pages), **#/runbooks/patch** (1 page) and **#/health/spo** (3 pages). Page counts vary with printer settings.
- [x] Checked the default local runtime for external resource loads. The built-in logo and illustration rendered without fetching another asset.
- [x] Compared the license SHA-256 with the supplied source file. The checksum matched **B4504CBB19D58F3B106A1940CD9ED78EA323EECCF25CC81D6994C85A0B4F0DB2**.

## PowerShell checklist

- [x] Parsed **149 distinct generated outputs** across all 32 generators, including Safe mode, change-enabled branches, option variations, all service application choices, trust types, certificate stages, sharing roles and version modes. All default fields validated.
- [x] Parsed 124 additional PowerShell examples from issues, reference sheets and tips. The PowerShell 7.7 parser returned **zero syntax errors in 273 samples**. The combined bundle parsed separately as 32 function definitions and had zero syntax errors.
- [x] Inspected local command metadata for 74 resolved names across 735 command occurrences. Compared the SharePoint named parameters with the reference inventory in [VERIFY.md](VERIFY.md). The two additional OIDC parameters were checked against the SE procedure.
- [x] Checked dynamic TeamSite options against PnP documentation. The locally installed PnP.PowerShell 3.5.0 static command listing omitted those dynamic options. The installed SPO shell 16.0.23710.12000 predates the version-policy parameters and report/batch jobs. Use a current compatible shell. Policy plans check the required parameter before proceeding.
- [x] Confirmed the version report branch has no Set-SPOSite call. Verified that unsupported scheduled-task registration is commented in Safe mode.

## Boundaries

- The browser checks use synthetic keyboard and DOM events. They do not establish full WCAG 2.2 AA conformance, assistive-technology compatibility, physical touch behavior or support in every browser. Contrast sampling does not cover every hover, gradient or native OS control.
- PowerShell syntax and reference checks cannot validate effective privileges, installed farm modules, API responses or live service configuration. No generator was executed against SharePoint, Entra ID, AD DS, Graph, IIS or Azure. No credentials were requested.
- Publishing, DNS changes and live tenant tests were outside this release. The local HTML and ZIP are the deliverables.
