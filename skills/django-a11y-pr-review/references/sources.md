# General a11y sources (fetch on demand)

For general WCAG, ARIA and HTML behavior, use your own knowledge by default and fetch one of the sources below when a finding depends on exact details. Django-specific rules are in [rules.md](rules.md).

## How to use these sources

- **Fetch only when it matters.** Fetch when the model is unsure, or when a finding depends on exact behavior, such as the required keys for a widget pattern or what a success criterion actually requires. Most findings shouldn't need a fetch.
- **Fetch the specific page, never an index.** Ask a focused question about it, e.g. "What keyboard interactions does this pattern require?" Pages are large: WCAG Understanding pages are about 200 KB of HTML, and APG pattern pages are 40–70 KB.
- **Never fetch `wcag.json` during a review.** It's about 500 KB. Use the quick reference or a specific Understanding page instead.
- **Cite the source URL in every finding that relies on it,** so a non-expert reviewer can verify it.
- **When sources disagree,** the Django docs and team rules win on *what Django does*, WCAG wins on *what is required*, and APG is guidance, not a requirement.

## Django's own a11y docs (read from the checkout, don't fetch)

| Topic | Source |
|---|---|
| Target standard (**WCAG 2.2 AA**), testing baseline, recommended assistive technology and browser pairs, forced-colors via screenshot tests | `docs/internals/contributing/accessibility.txt` |
| Screenshot tests, including `"high_contrast"` mode | `docs/internals/contributing/writing-code/unit-tests.txt` (`screenshot-tests` label) |
| Known open a11y issues | https://code.djangoproject.com/query?status=!closed&keywords=~accessibility |

## WCAG 2.2 (what is required)

- Quick reference, filterable by level: https://www.w3.org/WAI/WCAG22/quickref/
- Understanding pages: `https://www.w3.org/WAI/WCAG22/Understanding/<slug>.html`

Success criteria most relevant to admin, forms and error-page diffs:

| SC | Level | Slug | Typical trigger in a PR |
|---|---|---|---|
| 1.3.1 Info and Relationships | A | `info-and-relationships` | Markup structure: lists, tables, headings, fieldsets, labels |
| 1.4.1 Use of Color | A | `use-of-color` | State shown only by color (errors, selection, status icons) |
| 1.4.3 Contrast (Minimum) | AA | `contrast-minimum` | Text color or background changes, dark mode |
| 1.4.4 Resize Text | AA | `resize-text` | Fixed sizes, `px` font sizes |
| 1.4.10 Reflow | AA | `reflow` | Layout and width changes, overflow, wrapping |
| 1.4.11 Non-text Contrast | AA | `non-text-contrast` | Icons, borders, focus indicators, form control outlines |
| 1.4.13 Content on Hover or Focus | AA | `content-on-hover-or-focus` | Tooltips, popovers, `title` |
| 2.1.1 Keyboard | A | `keyboard` | New interactive elements, click handlers on non-buttons |
| 2.1.2 No Keyboard Trap | A | `no-keyboard-trap` | Popups, dialogs, focus management |
| 2.4.1 Bypass Blocks | A | `bypass-blocks` | Skip links, landmarks |
| 2.4.2 Page Titled | A | `page-titled` | `<title>` blocks in templates |
| 2.4.3 Focus Order | A | `focus-order` | DOM reordering, `tabindex`, focus moves |
| 2.4.4 Link Purpose (In Context) | A | `link-purpose-in-context` | Link text, icon-only links |
| 2.4.6 Headings and Labels | AA | `headings-and-labels` | Heading and label wording |
| 2.4.7 Focus Visible | AA | `focus-visible` | `outline: none`, focus styles |
| 2.4.11 Focus Not Obscured (Minimum) | AA | `focus-not-obscured-minimum` | Sticky headers and footers, overlays |
| 2.5.3 Label in Name | A | `label-in-name` | `aria-label` that differs from visible text |
| 2.5.8 Target Size (Minimum) | AA | `target-size-minimum` | Small icon buttons and links |
| 3.2.1 On Focus / 3.2.2 On Input | A | `on-focus`, `on-input` | Auto-submit, navigation on change |
| 3.3.1 Error Identification | A | `error-identification` | Form error rendering |
| 3.3.2 Labels or Instructions | A | `labels-or-instructions` | Form fields, help text |
| 3.3.3 Error Suggestion | AA | `error-suggestion` | Error message wording |
| 3.3.7 Redundant Entry | A | `redundant-entry` | Multi-step forms |
| 3.3.8 Accessible Authentication (Minimum) | AA | `accessible-authentication-minimum` | Login and password forms |
| 3.1.2 Language of Parts | AA | `language-of-parts` | Mixed-language content, `lang` attributes |
| 4.1.2 Name, Role, Value | A | `name-role-value` | Custom widgets, ARIA roles and states |
| 4.1.3 Status Messages | AA | `status-messages` | Success and error messages, live regions |

## WAI-ARIA Authoring Practices (how widgets should behave)

- Patterns index (for finding a slug, don't fetch it during a review): https://www.w3.org/WAI/ARIA/apg/patterns/
- Pattern pages: `https://www.w3.org/WAI/ARIA/apg/patterns/<slug>/`

| Widget in the PR | Pattern slug |
|---|---|
| Modal popup (calendar, clock, related-object popup) | `dialog-modal` (also the [date picker dialog example](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/datepicker-dialog/)) |
| Show/hide section (collapsible fieldsets, sidebar toggle) | `disclosure` |
| Tabs | `tabs` |
| Accordion | `accordion` |
| Selectable list (filter_horizontal / filter_vertical) | `listbox` |
| Autocomplete (autocomplete_fields) | `combobox` |
| Button that opens a menu | `menu-button` |
| Interactive grid (calendar days) | `grid` |
| Breadcrumbs | `breadcrumb` |
| Inline alert or message | `alert` |
| Static data table (changelist) | `table` |
| Toolbar (object tools, actions bar) | `toolbar` |
| Button vs link semantics | `button`, `link` |

Cross-cutting practices: `https://www.w3.org/WAI/ARIA/apg/practices/<slug>/`

| Topic | Slug |
|---|---|
| Accessible names and descriptions | `names-and-descriptions` |
| Keyboard interface conventions, focus management | `keyboard-interface` |
| Landmarks and naming repeated landmarks | `landmark-regions` |
| When *not* to use ARIA | `read-me-first` |

## Specs (precise rules on ARIA and names)

| Question | Source |
|---|---|
| Which ARIA roles and attributes are allowed on which HTML element | ARIA in HTML: https://www.w3.org/TR/html-aria/ |
| How the accessible name is computed (precedence of `aria-labelledby`, `aria-label`, `<label>`, `title`) | Accessible Name Computation 1.2: https://www.w3.org/TR/accname-1.2/ |
| Role, state and property definitions | WAI-ARIA 1.2: https://www.w3.org/TR/wai-aria-1.2/ |

## MDN (element, attribute and CSS behavior)

| Topic | Source |
|---|---|
| ARIA roles and attributes overview | https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA |
| HTML elements | `https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/<element>` (e.g. `dialog`) |
| Global attributes | `https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/<attr>` (e.g. `inert`) |
| Forced colors | https://developer.mozilla.org/en-US/docs/Web/CSS/@media/forced-colors |
| `light-dark()` (admin theming) | https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark |

## Automated-check rule descriptions

| Topic | Source |
|---|---|
| What an Axe rule ID means and how to fix it | `https://dequeuniversity.com/rules/axe/<version>/<rule-id>` (index: https://dequeuniversity.com/rules/axe/) |
| Plain-language checklist for non-experts | https://www.a11yproject.com/checklist/ |
