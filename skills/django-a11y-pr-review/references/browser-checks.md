# Browser checks with Playwright

Use these after the code review to check that the PR does what it claims, to confirm or clear suspected issues, and to look for regressions. Run them against the PR's code using Django's own Playwright test setup. Screen reader output can't be automated, so checks that depend on it stay manual.

## 1. Get the PR's code into a separate worktree

Never switch or modify the user's current checkout.

1. Find the remote that points at django/django: `git remote -v`.
2. Fetch the PR. This works for PRs from forks too, because GitHub exposes every PR on the base repo:
   `git fetch <remote> pull/<N>/head:a11y-pr-review-<N>`
3. Create a worktree outside the checkout, e.g. in a temp directory:
   `git worktree add <tmp>/django-pr-<N> a11y-pr-review-<N>`

For a local branch instead of a PR, use that branch in step 3.

To compare against the code before the PR, add a second worktree at the merge base:
`git worktree add <tmp>/django-base $(git merge-base <remote>/main a11y-pr-review-<N>)`
Run the same test module in both and compare the output.

## 2. Get a Python environment that can run the tests

The tests must import Django from the worktree, not from any installed copy.

- Run tests from `<worktree>/tests` with `PYTHONPATH=<worktree>`.
- They need `asgiref`, `sqlparse` and `playwright`. The version range for `playwright` is in `tests/requirements/py3.txt`.
- Use a shared virtualenv at `~/.cache/django-a11y-pr-review/venv`, reused across reviews. If it exists, check that the packages are installed and that `playwright` is in the required range.
- axe-core is cached as `~/.cache/django-a11y-pr-review/axe-4.14.0.min.js`, downloaded from `https://cdn.jsdelivr.net/npm/axe-core@4.14.0/axe.min.js`.
- If the virtualenv doesn't exist or anything is missing (including the axe-core file), **ask the user before creating, installing or downloading**. If the user declines, skip the browser checks and leave those items under manual verification.

### Browser: prefer an installed Chrome

1. **Installed Google Chrome or Microsoft Edge (preferred).** No download needed. Use `"chrome"`, or `"msedge"` for Edge, as the channel in the snippet below. Playwright runs it with a fresh temporary profile, not the user's own.
2. **Playwright's own Chromium (fallback).** Only if neither browser is installed: ask, then run `python -m playwright install chromium`. If that fails too, skip the browser checks.

To use an installed browser, add this to the top of the temporary test module. Django's Playwright base class doesn't support choosing a browser channel, and this only affects that test run:

```python
from playwright.sync_api import BrowserType

_launch = BrowserType.launch


def _launch_installed_chrome(self, *args, **kwargs):
    kwargs.setdefault("channel", "chrome")
    return _launch(self, *args, **kwargs)


BrowserType.launch = _launch_installed_chrome
```

Either way, run with `--playwright=chromium`. Say in the review output which browser the checks ran in.

## 3. Write a temporary test module

Put it in the test app closest to the changed UI, so its models, admin and URLs are available. For example, `tests/admin_widgets/` for widgets, `tests/admin_views/` for most admin pages, `tests/admin_inlines/` for inlines and `tests/admin_changelist/` for the changelist. Name it `test_a11y_review_tmp.py`.

Reuse the app's existing Playwright base class and login helper rather than writing your own. Read an existing Playwright test in the same app first to copy its setup. For example:

```python
from django.urls import reverse

from .tests import AdminWidgetPlaywrightTestCase


class A11yReviewTmp(AdminWidgetPlaywrightTestCase):
    def test_calendar_focus_on_open(self):
        self.admin_login(username="super", password="secret", login_url="/")
        self.page.goto(self.live_server_url + reverse("admin:admin_widgets_member_add"))
        self.page.locator("#calendarlink0").focus()
        self.page.keyboard.press("Enter")
        print("FOCUSED:", self.page.evaluate("document.activeElement.outerHTML"))
```

Prefer printing what you observe over asserting. The aim is to gather evidence for the review, not to write a polished test.

`PlaywrightTestCase` in `tests/playwright_tests/base.py` has helpers for the modes in Django's testing baseline: `dark()`, `high_contrast()` (forced colors), `rtl()`, `mobile_size()` and `small_screen_size()`.

## 4. What to check

Only run checks related to what the PR changed.

**The PR's claims first.** Turn each claim into an observable behavior and test it directly, e.g. "the label is announced" becomes "the ARIA snapshot shows the input with that name". If running the same steps on the base worktree shows the old behavior, include both results: that's the clearest evidence the PR works.

Then use these checks for suspected issues and regressions:

| Check | How |
|---|---|
| Focus moves into a popup or dialog when it opens | Focus the trigger, press Enter or Space, then read `document.activeElement` |
| Focus returns when a popup closes | Close it with Escape, then read `document.activeElement` |
| Tab order and focus traps | Press Tab repeatedly and record the focused elements; check that focus can leave the component |
| Visible focus indicator | After focusing an element, take a screenshot and look at it, or read its computed `outline` and `box-shadow` |
| Accessible names, roles and states | `locator.aria_snapshot()` on the changed component. This shows what assistive technology is given, not exactly what it announces. |
| Forced colors, dark mode, RTL | Use the base-class helpers, take a screenshot, and look at it for missing borders, icons or text |
| Reflow at 400% zoom | Set a 320px-wide viewport and check `document.documentElement.scrollWidth > clientWidth` (horizontal scrolling) |
| Target size | Read `locator.bounding_box()` for small controls; WCAG 2.2 AA asks for at least 24×24 CSS pixels or enough spacing |

### Axe scan

Run axe-core on the changed component, in the states the PR affects (e.g. with a popup open), in light and dark mode. Skip it in forced-colors mode, where its contrast results are meaningless.

Inject it with `page.evaluate`, not a `<script>` tag: the admin's Content Security Policy blocks injected script tags, and `AdminPlaywrightTestCase` fails tests on CSP violations. Print only a compact summary, not the full results:

```python
from pathlib import Path

AXE = Path("~/.cache/django-a11y-pr-review/axe-4.14.0.min.js").expanduser().read_text()

def run_axe(page, selector):
    page.evaluate(AXE)
    return page.evaluate(
        """sel => axe.run(document.querySelector(sel), {
            runOnly: ["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "wcag22aa"]
        }).then(r => ({
            violations: r.violations.map(v => ({id: v.id, help: v.help, url: v.helpUrl,
                targets: v.nodes.map(n => n.target.join(" "))})),
            incomplete: r.incomplete.map(v => v.id),
        }))""",
        selector,
    )
```

Run the same scan in the base worktree, and compare violations by rule id and target element. Only violations that are new in the PR count as findings.

Save screenshots in the run folder (see "Keep the evidence" below) with descriptive names, e.g. `after-calendar-open-dark.png`, and view them. Don't add them to the worktree.

## 5. Run it

From `<worktree>/tests`:

```
PYTHONPATH=<worktree> python runtests.py <app>.test_a11y_review_tmp --playwright=chromium --parallel=1
```

`AdminPlaywrightTestCase` fails a test if the page logs a Content Security Policy violation. That's unrelated to a11y unless the PR caused it.

## 6. Use the results

- **Claim doesn't hold, or confirmed problem:** move it to Findings, and say it was verified in a browser.
- **Claim holds, or suspected issue cleared:** list it under "Verified in browser" in the output, so the reviewer knows it was checked.
- **Inconclusive, or needs a screen reader:** keep it under "Needs manual verification".
- **Axe results:** a violation new in the PR is a finding, with Axe's help URL as the reference. A violation also present on the base is pre-existing. An "incomplete" result (Axe couldn't decide) needs manual verification.

## 7. Keep the evidence

Create a run folder at the start, outside the worktrees, e.g. `$TMPDIR/django-a11y-pr-review/<N>-<timestamp>/`. Keep in it:

- the screenshots
- a copy of the temporary test module
- the test output

Don't delete it yourself. Give its full path in the review output, so the reviewer can look at the screenshots and re-run the test, and ask at the end of the report whether to delete it.

## 8. Clean up

Always, even if a step failed:

- `git worktree remove <tmp>/django-pr-<N>` (and `<tmp>/django-base` if created), then `git branch -D a11y-pr-review-<N>`

Leave the shared virtualenv and the run folder in place.
