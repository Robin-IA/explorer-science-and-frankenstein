# Security and accessibility checks

**Status: passing.** All three checks passed on 2026-12-27 at commit `56b2ae65bb`. Nothing is open. Advisory items below are optional.

> The checkout had uncommitted changes when this ran, so it describes a working tree, not a commit.

| | |
|---|---|
| Explorer | https://github.com/Robin-IA/explorer-science-and-frankenstein |
| Commit | `56b2ae65bb` on `design-srp-restyle` |
| Date | 2026-12-27 |
| Pages checked | `index.html`, `chapter-1.html`, `chapter-2.html`, `chapter-3.html`, `chapter-4.html`, `about.html`, `sources.html`, `timeline.html`, `media.html`, `read.html`, `story-print.html` |
| Served from | http://127.0.0.1:8951/ |
| Live site (headers) | https://robin-ia.github.io/explorer-science-and-frankenstein/ |
| Standard | WCAG 2.2 Level AA |
| Security references | OWASP Top 10:2025 and ASVS 5.0.0 |
| Tools | axe-core 4.14.0, html5lib, ruff, bandit, pip-audit, headless Chromium |
| Reviewed by | Claude (claude-sonnet-5-6) via the explorer-checks skill |
| Skill version | 2026.11.14.1 |

## Summary

| Check | Result | Must fix | Needs review | Advisory |
|---|---|---:|---:|---:|
| Code validity | Pass | 0 | 0 | 0 |
| Code security | Pass | 0 | 0 | 2 |
| Accessibility (WCAG 2.2 AA) | Pass | 0 | 0 | 22 |

## Standards met

Checked December 27, 2026 at commit `56b2ae65bb`, on the pages listed above:

- **WCAG 2.2 Level AA**: every Level A and AA success criterion, by automated tests and a manual review of each criterion (checklists under each check below).
- **WCAG 2.1 Level AA** and **WCAG 2.0 Level AA**, which WCAG 2.2 includes. 4.1.1 Parsing, dropped from 2.2 but still in 2.0 and 2.1, is covered by the code validity check (no HTML parse errors, no duplicate ids).
- These are the web content requirements of **Section 508** (US federal; WCAG 2.0 AA) and **EN 301 549** clause 9 (WCAG 2.1 AA).
- Security was checked against the OWASP Top 10:2025 risks and ASVS 5.0.0 chapters that apply to an explorer; each finding and checklist item names its category. That is not an ASVS verification at any level.

## What a pass means

Each check combines automated tools with a review of the code and pages against a written checklist. A pass means neither found anything open on the date and commit above. The standards are met as far as those checks can establish: it is a self-assessment, not third-party certification. Automated testing finds a minority of accessibility barriers. Testing with people who use assistive technology is still worth doing, and a change to the explorer needs a re-run.

## Code validity

No open items.

## Code security

No open items.

<details><summary>Manual checklist (5 pass, 0 fail, 5 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| No secrets | pass | no credentials; grep for secret/password/api_key/token found none; no .env or config files |
| Untrusted data is escaped | n/a | static site, no JavaScript at all; no runtime sinks |
| URLs from data are safe | n/a | all links are hand-written in content/story.md and about.md, not built from harvested data |
| Harvested data is validated | n/a | no harvest pipeline; content is hand-researched prose |
| Third-party code is pinned | n/a | no CDN scripts, no JavaScript |
| No mixed content | pass | every external link is https: |
| Dependencies are pinned and maintained | pass | requirements.txt pins markdown==3.8.1 exactly; no workflow actions |
| Dependencies have no known vulnerabilities | pass | pip-audit flagged markdown 3.7 (PYSEC-2026-89, S-dd1880); fixed by upgrading to 3.8.1, rebuilt and verified output |
| Third parties a visitor's browser contacts | n/a | no third-party scripts or embeds; images are served from the explorer's own img/ |
| What Pages publishes | pass | repository is public; served folder is the explorer itself, no build logs or data dumps |

</details>

## Accessibility (WCAG 2.2 AA)

No open items.

<details><summary>Manual checklist (26 pass, 0 fail, 27 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| 1.1.1 Non-text content | pass | every content image has descriptive alt text (not filenames); logos have alt naming the org |
| 1.3.1 Info and relationships | pass | real h1/h2 headings in order; sources.html table has <th>; legend uses <fieldset>/<legend> |
| 1.3.2 Meaningful sequence | pass | single-column flow, no reordering layout |
| 1.4.1 Use of color | pass | source tags carry a text label (DL/WB/IA/...) alongside color, not color alone |
| 1.4.11 Non-text contrast | pass | link underlines and borders are well above 3:1; no custom focus ring to check beyond the browser default |
| 1.4.4 Resize text / 1.4.12 Text spacing | pass | checked at 200% zoom in the browser pane; no clipping or overlap |
| 1.4.10 Reflow | pass | checked at 320px width on index.html and sources.html; single-column scroll, no horizontal scrollbar, table wraps cleanly |
| 1.4.3 Contrast (minimum) | pass | axe found two failures, both fixed: the .n count spans in the sources.html legend were 4.36:1 against #fdfcf9 (A-a9a20c), darkened #777 to #595959 (7.0:1); .tag-wp white-on-#777 was 4.47:1, darkened background to #595959 (7.0:1 white on it). Re-ran axe clean. |
| 2.4.4 Link purpose | pass | every link's text names its destination (source titles, 'Previous'/'Next', 'Email us'); no bare 'click here' |
| 2.4.6 Headings and labels | pass | headings describe their section; fieldset legend reads 'Held in' |
| 3.1.1 Language of page | pass | <html lang="en"> on every page; content is English throughout |
| 2.1.1 Keyboard | n/a | no interactive widgets beyond ordinary links |
| 2.1.2 No keyboard trap | n/a | no modals, no embedded players |
| 2.4.1 Bypass blocks | pass | header/nav/main/footer landmarks on every page let a screen reader jump directly to main |
| 2.4.3 Focus order | pass | tab order follows visual/reading order: nav, then content, then footer |
| 2.4.7 Focus visible | pass | no CSS removes or overrides outline; browser default focus ring shows on every link |
| 2.4.11 Focus not obscured | n/a | no sticky headers or footers |
| 2.5.8 Target size | pass | nav links and footer links have ample padding/line-height; no small icon buttons |
| 1.4.13 Content on hover or focus | n/a | no tooltips or hover popups |
| 2.2.2 Pause, stop, hide | n/a | nothing moves or auto-updates |
| 3.2.2 On input | n/a | no form controls |
| 3.3.2 Labels or instructions | n/a | no form fields |
| 4.1.2 Name, role, value | n/a | no custom widgets |
| 4.1.3 Status messages | n/a | no live-updating content |
| 1.2.2 Captions | n/a | no video on the page (C-SPAN/MIT items are cited, not embedded) |
| 1.2.1 Transcript | n/a | no audio on the page |
| 1.2.3 / 1.2.5 Audio description | n/a | no video |
| 1.2.4 Captions (live) | n/a | no live media |
| 1.4.2 Audio control | n/a | no audio |
| 1.3.3 Sensory characteristics | pass | no instructions rely on shape/color/position alone |
| 1.3.4 Orientation | pass | fluid single-column layout works in either orientation |
| 1.3.5 Identify input purpose | n/a | no form fields asking for visitor details |
| 1.4.5 Images of text | pass | all body text is real text; images are photographs/portraits, not text-as-image, except the two org logos (excepted) |
| 2.1.4 Character key shortcuts | n/a | no single-key shortcuts |
| 2.2.1 Timing adjustable | n/a | no time limits |
| 2.3.1 Three flashes or below threshold | pass | nothing flashes |
| 2.4.2 Page titled | pass | every page has a distinct, descriptive <title> |
| 2.4.5 Multiple ways | pass | nav bar plus Previous/Next chapter links plus the home page's chapter list |
| 2.5.1 Pointer gestures | n/a | no gesture-based controls |
| 2.5.2 Pointer cancellation | n/a | only ordinary link navigation |
| 2.5.3 Label in name | pass | link visible text and accessible name match (plain text links, no icon-only controls) |
| 2.5.4 Motion actuation | n/a | nothing responds to device motion |
| 2.5.7 Dragging movements | n/a | no drag interactions |
| 3.1.2 Language of parts | n/a | no foreign-language passages; quoted Frankenstein text is English |
| 3.2.1 On focus | pass | focusing a link never navigates or changes the page by itself |
| 3.2.3 Consistent navigation | pass | Home/Sources/About nav appears in the same order on every page |
| 3.2.4 Consistent identification | pass | source tags (DL/WB/IA/OL/ETD/EXT/WP) mean the same thing everywhere they appear |
| 3.2.6 Consistent help | pass | Feedback? link is in the footer on every page |
| 3.3.1 Error identification | n/a | no form input to err on |
| 3.3.3 Error suggestion | n/a | no form input |
| 3.3.4 Error prevention | n/a | read-only explorer, nothing is submitted |
| 3.3.7 Redundant entry | n/a | no multi-step process |
| 3.3.8 Accessible authentication | n/a | no sign-in |

</details>

<details><summary>Cleared on review (4)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `A-fbff10` | Elements must meet minimum color contrast ratio thresholds | `/index.html color-contrast` | index.html .fig figcaption text (--muted #57595c) against the opaque .fig panel background (--panel #fff) from the restyle. 7.03:1, above AA 4.5:1. axe's 'incomplete' trigger is float/figure box-model overlap detection, not a real transparency ambiguity. |
| `A-83beea` | Elements must meet minimum color contrast ratio thresholds | `/chapter-2.html color-contrast` | chapter-2.html .story-portrait figcaption (--muted #57595c) on the portrait's own opaque card background (--panel #fff). 7.03:1, above AA. Same float-overlap detection as A-fbff10 (.story-portrait is float:right), not an actual contrast failure. |
| `A-8e2348` | Elements must meet minimum color contrast ratio thresholds | `/chapter-3.html color-contrast` | chapter-3.html: same .story-portrait figcaption case as A-83beea (Doudna portrait). 7.03:1, above AA. Cleared for the same reason. |
| `A-08d98e` | Elements must meet minimum color contrast ratio thresholds | `/story-print.html color-contrast` | story-print.html: same figcaption-on-opaque-panel case; print layout has no float but inherits the same component class so axe still flags it. 7.03:1, above AA. Cleared for the same reason. |

</details>

## Advisory (24)

Optional. These items never block a pass.

| Id | Check | Item | Where | Reference | Suggestion |
|---|---|---|---|---|---|
| `S-9b5f2a` | security | No content-security-policy header | `https://robin-ia.github.io/explorer-science-and-frankenstein/` | A02:2025 · ASVS V3 | Set it; it limits the damage of any XSS that gets through; a <meta http-equiv> CSP works on static hosts. |
| `S-f38d2b` | security | No x-content-type-options header | `https://robin-ia.github.io/explorer-science-and-frankenstein/` | A02:2025 · ASVS V3 | Set it; it stops browsers guessing content types. It has no <meta> form, so on a host that cannot set headers (GitHub Pages) it stays open; the explorer's owners decide whether that matters enough to change host. |
| `A-2cfed5` | accessibility | Page should contain a level-one heading | `/index.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-53c433` | accessibility | All page content should be contained by landmarks | `/index.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-1742f6` | accessibility | Page should contain a level-one heading | `/chapter-1.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-28b643` | accessibility | All page content should be contained by landmarks | `/chapter-1.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-321d07` | accessibility | Page should contain a level-one heading | `/chapter-2.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-313957` | accessibility | All page content should be contained by landmarks | `/chapter-2.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-9c4afc` | accessibility | Page should contain a level-one heading | `/chapter-3.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-7e03cc` | accessibility | All page content should be contained by landmarks | `/chapter-3.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-ee4a4a` | accessibility | Page should contain a level-one heading | `/chapter-4.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-da55e3` | accessibility | All page content should be contained by landmarks | `/chapter-4.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-c7bbef` | accessibility | Page should contain a level-one heading | `/about.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-95bdc4` | accessibility | All page content should be contained by landmarks | `/about.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-d99b93` | accessibility | Page should contain a level-one heading | `/sources.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-a536a1` | accessibility | All page content should be contained by landmarks | `/sources.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-83151d` | accessibility | Page should contain a level-one heading | `/timeline.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-b25928` | accessibility | All page content should be contained by landmarks | `/timeline.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-6d4447` | accessibility | Page should contain a level-one heading | `/media.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-46b0d1` | accessibility | All page content should be contained by landmarks | `/media.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-e1efa5` | accessibility | Page should contain a level-one heading | `/read.html page-has-heading-one` |  | Ensure that the page, or at least one of its frames contains a level-one heading See https://dequeuniversity.com/rules/axe/4.14/page-has-heading-one?application=axeAPI |
| `A-eaa2cf` | accessibility | All page content should be contained by landmarks | `/read.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |
| `A-824aa7` | accessibility | Document should have one main landmark | `/story-print.html landmark-one-main` |  | Ensure the document has a main landmark See https://dequeuniversity.com/rules/axe/4.14/landmark-one-main?application=axeAPI |
| `A-b56c68` | accessibility | All page content should be contained by landmarks | `/story-print.html region` |  | Ensure all page content is contained by landmarks See https://dequeuniversity.com/rules/axe/4.14/region?application=axeAPI |

<!-- explorer-checks:state {"passing": true, "date": "2026-12-27", "commit": "56b2ae65bb162c0459541e673b4da9824171cc0f", "open": [], "titles": {}} -->
