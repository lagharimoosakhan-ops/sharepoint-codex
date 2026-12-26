# Prelaunch review · The SharePoint Codex

Reviewed against the supplied application, the [SUHAILFORGE site](https://www.suhailforge.com/) and the product references in [VERIFY.md](VERIFY.md).

| Area | Finding | Severity | Release decision |
|---|---|---|---|
| Administrative changes | The version report path also changed site policy. Several examples routinely removed WOPI bindings or cache hosts, changed access or operated on many servers. | Critical | Separate reporting from policy, use diagnostic examples and protect change plans with confirmations. |
| Input and credential handling | Form strings flowed into executable PowerShell. Secure Store setup converted a secure input to plaintext. | Critical | Validate the fields and link parameters, prompt for credentials only in the appropriate shell and move Secure Store initialization to a reviewed administrative step. |
| Cmdlets, parameters and claims | The certificate assignment omitted the required port, Graph search used GET, and Server database limits mixed farm and web application scope. Cache guidance conflicted across references. | High | Correct examples, use the SE procedure for OIDC, compare parameter names and flag build-dependent choices. |
| Navigation and empty states | Old filters could hide deep links. Saved and recent items were absent. Filtered views could have no clear next step. | High | Resolve explicit IDs independently, add reset controls, empty states, bookmarks and recent paths. |
| Keyboard and screen readers | The search overlay did not contain focus or restore it reliably. Some diagrams conveyed information only visually. | High | Use native dialogs, a search combobox, active options, named controls, labelled choices, a skip link and keyboard alternatives for drag operations. |
| Mobile and contrast | Fixed widths, concealed overflow and low-contrast brass or status colors made content harder to read in narrow or light layouts. | High | Reflow at 320 CSS pixels, contain tables, wrap code, measure foreground/background pairs and remove a transition that mixed old and new theme colors. |
| Visual consistency | Mixed logo treatments, spacing, card borders and hardcoded SVG colors competed for attention. | Medium | Use the official mark, shared tokens, consistent stroke weights and an engraved illustration with theme-driven color. |
| Performance | The 204,644-byte original forced a layout read during navigation and could regenerate the page after logo probing. Preview updates retained obsolete code blocks. | Medium | Build one search index, render a selected record on demand, replace a single cached preview per ID and avoid default image probes. The expanded release is larger because all content and artwork are embedded. |
| Ownership and release identity | Internal build numbers could be mistaken for public release history. | Medium | Retain the original source attribution and license. Use a single public release and a task-oriented guide. |

The design targets WCAG 2.2 AA. The browser tests in [TESTS.md](TESTS.md) cover selected criteria. A full assistive-technology evaluation and runtime validation in an actual farm and tenant remain outside those results.
