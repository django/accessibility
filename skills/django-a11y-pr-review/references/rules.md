# Django a11y review rules

Django-specific a11y rules and team stances that general sources don't cover. General WCAG, ARIA and HTML guidance lives in [sources.md](sources.md) and Django's `docs/internals/contributing/accessibility.txt`. These rules don't repeat it.

## Semantic HTML

1. **Controls that perform an action must be `<button>`, not `<a href="#">`.** The admin has legacy `href="#"` controls. With VoiceOver, activating one moved focus to the window and broke the date and time widgets.
2. **Semantic element swaps must be complete and look the same.** Convert the whole structure, not just the container. Reset the default browser styles the new elements bring, and compare before and after screenshots.
3. **Don't rely on the `title` attribute.** It isn't shown to keyboard or touch users, and screen readers announce it inconsistently. It must never be the only way information or an accessible name is conveyed, and avoiding it altogether is preferred (`<iframe>` titles are fine).
4. **Mark the current page with `aria-current="page"`** on exactly one breadcrumb or pagination item, and style it through the `[aria-current]` selector rather than structural selectors or extra classes.

## Prefer the platform over custom JS

5. **Prefer native features over custom logic.** Use built-in HTML elements, attributes and browser behavior where they exist, rather than reimplementing them in JS. Keep any custom JS as small and simple as possible: less code means fewer bugs, easier tests and more predictable assistive technology support.

## Accessible names and labels

6. **All accessible-name text must be translatable**, in templates and in JS.
7. **Repeated admin regions need distinct, translated names,** so landmarks and controls that appear more than once can be told apart.
8. **Don't override labels.** Django code adding `aria-label` or `aria-labelledby` must not replace a name already provided, e.g. through `widget.attrs`.
9. **ID references must resolve.** Admin pages render many copies of the same form or widget (formsets, inlines), so ids used by `for` or `aria-*` attributes need a per-input prefix to stay unique, and code must handle a missing id.
10. **Mandatory fields have the `required` attribute,** including in admin inline forms.

## Keyboard and focus

11. **Admin popups move focus into themselves when opened,** onto the element the user most likely wants (such as the current value), not just the first focusable element.
12. **Don't assume keyboard behavior equals screen reader behavior.** Screen readers send their own activation commands (e.g. VoiceOver's Ctrl+Option+Space), and Tab navigation already works with a screen reader. Logic tied to specific keys can break screen reader users; prefer `click` handlers on real buttons.

## Color and themes

13. **Color changes must meet contrast in both light and dark themes.** Use the admin's existing theme variables rather than hardcoded colors.

## Testing

14. **Browser tests assert focus:** trigger the interaction with the keyboard, then assert on the active element. The suite is moving from Selenium to Playwright.

## Previews for manual checks

When suggesting manual checks, point the reviewer to the PR's previews so they don't need a local setup:

- **Static admin demo:** `https://preview-<PR>--django-admin-tests.netlify.app/` (not every PR has one)
- **Docs preview:** `https://django--<PR>.org.readthedocs.build/en/<PR>/`
