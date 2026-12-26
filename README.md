# The SharePoint Codex

**Courtesy of [SUHAILFORGE](https://www.suhailforge.com) · Created by Muhammad Moosa Laghari**

© 2026 Muhammad Moosa Laghari · SUHAILFORGE. All rights reserved. The source is visible for transparency only. See [LICENSE.md](LICENSE.md).

Open **index.html** in a modern browser. It runs directly from disk and has no package manager, build step, external fonts, trackers or CDN dependencies. For offline use, save the file locally. A browser that has never loaded the hosted site still needs a connection to retrieve it. There is no service worker.

Select **What's Inside?** in the Command Center to explore the guide.

## Where to start

| Task | Open | What to expect |
|---|---|---|
| Triage an outage | Error Decoder → Issue Codex | Paste sanitized status or ULS text. Follow the relevant symptom, cause, numbered fix, diagnostic and tip. |
| Prepare automation | Script Forge | 32 generators with local validation, Safe mode, copy, stamped downloads, review links and a combined PowerShell bundle. |
| Investigate the web tier | IIS & Web Tier | An AAM map, 12 new cases and tools for pool inspection, request limits, internal URLs and warm-up. |
| Trace a sign-in | Identity & Authentication Lab | Follow a Kerberos ticket, answer six diagnostic questions and inspect SAML or OIDC trust requirements. |
| Plan renewal | SSL / TLS & Certificates Vault | Paste public names and expiry dates, inspect the timeline and work through request, import and assignment. |
| Plan app access | Cloud Identity & Security | Compare application permissions, identify missing site grants and review governance controls. |
| Build or migrate | Install & Build, Service Apps Atlas, Intranet Blueprint, Permissions Atlas | 12 phases, eight MinRole choices, 15 service and integration entries, a movable hub diagram and permissions guidance. |
| Review operations | Runbooks and Health Scanner | Four checklists and weighted self-assessments with local snapshots, change since last save, top five follow-ups and printable reports. |
| Keep references close | My Toolkit, Tricks & Perks, Limits & Numbers, Grimoire, Lifecycle Radar, Glossary | 86 issues, 63 tips, 12 reference sheets and 181 definitions. Select a star to bookmark an issue, generator or tip. |

## Keyboard and display

| Control | Action |
|---|---|
| Ctrl + K or ⌘ + K | Open or close search |
| / | Search when outside a text field |
| ↑, ↓, Enter | Select and open a palette result |
| [ | Collapse desktop navigation or toggle the mobile drawer |
| Esc | Close a dialog or drawer, dismiss a definition or skip the intro |
| Tab, Shift + Tab | Navigate controls and focus dotted terms |
| Enter or Space | Activate a focused native control with its standard key |
| Ctrl + P or ⌘ + P | Print the current page or save as PDF |

Try **se: script: aam**, **spo: 403**, **issue: 404.13**, **term: KDC**, **runbook: patch** or **all: kerbros**. In Settings you can disable single-key shortcuts, choose a theme, set density and text size, reduce motion and choose the platform. The hub builder includes a select menu for every draggable site.

Deep links use the URL fragment, so static hosting requires no rewrite rules. Examples include [an existing issue](index.html#/codex/se-503), [an existing generator](index.html#/forge/se-svcapps), [a new issue](index.html#/codex/spo-selected), [patch night](index.html#/runbooks/patch) and [tenant health](index.html#/health/spo).

## Script safety

> Review every script before running it. Test in non-production and run as an account with only the rights it needs.

The reminder appears below each script. PowerShell and SQL file downloads keep it as a comment, including each plan in the PowerShell bundle. Copy preserves the original snippet.

1. Select the indicated management shell and confirm the required permissions. Replace Contoso data with reviewed values. The app generates text and never invokes PowerShell or connects to a tenant.
2. Safe mode starts on. It uses read-only inspection, supported **-WhatIf** operations or commented plans. Inspection can still sign in, query services, request tickets or create a local report. Read the script before executing it. Simulations do not prove that a later change will succeed.
3. Use change mode only in the approved scope. Generated changes require typing **APPLY**. Risky operations such as trimming, renaming, mounting or activating a search topology have extra gates. A version report and a version policy change are separate choices. The report needs a real library path and a new filename.
4. **Export all** includes the current valid values or the defaults for all 32 templates. It exports functions that return plans as text. Review the functions in a text editor. Loading the file does not execute changes. Individual downloads include the author stamp.
5. **Share parameters** shows the link before copying it. Links reopen in Safe mode. Values are visible to anyone who receives the URL and may appear in browser history or sync. Never enter a password, token, certificate key, secret or confidential log. Use the hosted URL to share across devices.
6. Use an authorized test environment and a tested rollback procedure. Review [VERIFY.md](VERIFY.md) before running administrative actions. The checklist records syntax and UI results, separate from live execution.

## Local data and ownership

The browser saves theme, platform, navigation, installation progress, health responses, bookmarks, recent paths and settings under the **spcodex.** prefix. It also saves runbook progress and the hub layout. Snapshots retain the latest 100 saves across both platforms and show the latest 10 for each. Local storage is scoped to the origin and browser profile. Moving between a disk file, GitHub Pages and a subdomain does not transfer these answers.

The built-in vector mark works offline. To use a custom official PNG, put it at **assets/suhailforge-logo.png** and set **USE_PNG=true** in the HTML. A one-load preview is available with **?logo=png** before the hash. The opt-in avoids an unnecessary missing-file request for single-file installations. The embedded mark remains the standalone print/export fallback.

The public ownership fingerprint is **SFX-CODEX-MML-2026**. See [CHANGELOG.md](CHANGELOG.md), [AUDIT.md](AUDIT.md), [TESTS.md](TESTS.md) and [VERIFY.md](VERIFY.md).

## Publish on GitHub Pages

These deployment steps are for the owner or an authorized publisher.

1. Back up any existing site files. In the intended repository, put the contents of this package at the publishing root, with **index.html** at the top level. Retain the license and notices. Check repository visibility and Pages access against your licensing requirements.
2. In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select the publishing branch and **/(root)**, then save. A static branch deployment requires no project-specific workflow.
3. Check the Pages deployment status and open the published URL provided by GitHub. Test **#/codex/se-503**, reload **#/forge/se-svcapps**, open Settings and inspect the printed issue. Confirm the build fingerprint on About & Ownership.
4. If rolling back, restore the saved site files and check the publishing branch.

[GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) · [Publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Publish on Hostinger at codex.suhailforge.com

1. In hPanel, select the website for **suhailforge.com** and open **Domains → Subdomains**. Create **codex** with its own folder. Note the actual document root shown in hPanel. Do not overwrite the consultancy homepage.
2. If DNS is managed outside Hostinger, create the subdomain record with that provider using the hosting destination shown by hPanel. Point this hostname at only one publishing target.
3. Back up any files in the subdomain root. In File Manager, open that exact directory and upload or extract the package contents so **index.html** is directly under that root. Avoid an extra wrapper directory. Retain the ownership and license files.
4. Confirm the hostname resolves, provision or verify SSL for the subdomain, and enable HTTPS after the certificate is valid. Clear any relevant hosting or CDN cache.
5. Visit [the intended deployment address](https://codex.suhailforge.com/) in a private window. Confirm the ownership notice on About, refresh a deep link, test a script download and inspect a mobile view. If stale files appear, compare the document root and fingerprint before changing the main site.

[Hostinger subdomain guide](https://www.hostinger.com/support/1583405-how-to-create-and-delete-subdomains-in-hostinger/)

Not affiliated with Microsoft. SharePoint and Microsoft 365 are trademarks of Microsoft. Scripts are provided as-is. Review and test before use.
