---
name: django-a11y-pr-review
description: Accessibility (a11y) review of a django/django pull request or branch. Checks UI code (admin, forms, error pages, docs build UI) against Django's a11y rules and WCAG 2.2 AA, and gives a merge verdict, findings with suggested fixes, and manual checks. Use when asked for an accessibility or a11y review of a Django change.
---

# Django accessibility review

The person running this review is usually a Fellow or core reviewer deciding whether to merge. They have already decided an a11y review is wanted, and they're not necessarily an a11y expert. Write for them: plain language, concrete, no jargon without explanation.

Run from a django/django checkout.

## 1. Get the change

- **PR number:** `gh pr view <N> --json title,body,files` and `gh pr diff <N>`.
- **Branch:** `git diff main...<branch>` (default: the current branch).
- **Ticket:** if the PR title or branch references a Trac ticket (`#NNNNN`), read its summary and description from `https://code.djangoproject.com/ticket/NNNNN?format=tab`.

## 2. Narrow to UI code

In scope:

- `django/contrib/*/templates/` and `django/contrib/*/static/`
- Python that builds HTML or widget attributes, e.g. `django/contrib/admin/widgets.py`, `helpers.py`, `templatetags/`, and `django/forms/widgets.py`
- `django/forms/templates/` and `django/forms/jinja2/`
- `django/views/templates/` (technical 404/500 pages, `default_urlconf`, CSRF failure page)
- `docs/_ext/` and `docs/_theme/`

Ignore everything else. If nothing in scope changed, say "No UI changes in scope for an a11y review" and stop.

## 3. Gather context

- Read [references/rules.md](references/rules.md): Django-specific rules and team stances.
- Read `docs/internals/contributing/accessibility.txt` from the checkout: the target standard and the testing baseline.
- Use [references/sources.md](references/sources.md) for general WCAG, ARIA and HTML questions. Rely on your own knowledge by default, and fetch a source only when a finding depends on exact details.
- Read surrounding code where a finding depends on it, e.g. the template that includes a changed block, or JS that manipulates changed markup.

## 4. Review

Check the changed code against the rules and WCAG 2.2 AA. Sort every potential issue into one of three groups:

- **Finding:** the PR introduces it or makes it worse. Report it however small it is.
- **Pre-existing:** the issue was already there before the PR, even if it's in code the PR touches. Mention it briefly; it doesn't affect the verdict.
- **Needs manual verification:** a possible issue that can't be confirmed from the code alone, e.g. actual focus behavior, screen reader announcements, rendering at 400% zoom. Always report these, in the Manual checks section, saying what to check and why you suspect a problem.

## 5. Verify in a browser

After the code review, run the PR in a browser with Playwright, following [references/browser-checks.md](references/browser-checks.md). Use a separate git worktree so the user's checkout is untouched, and ask before installing anything. Verify:

1. **The PR's claims.** From the PR description and ticket, work out what the PR says it changes for users, e.g. "focus moves into the calendar when it opens", and check that it actually does. Where it helps, compare against `main` to show the difference.
2. **Findings and suspected issues** from step 4: confirm or clear them.
3. **Regressions** in the components the PR changed: keyboard use, dark mode, forced colors and reflow.
4. **Axe scan** of the changed components, on the base and the PR, to catch new automated-rule violations.

Then update the results:

- A claim that doesn't hold, or a confirmed problem, becomes a finding.
- Verified claims and cleared items go under "Verified in browser".
- Anything inconclusive, or that depends on a screen reader, stays under "Needs manual verification".

If the browser checks can't run (dependencies declined, the test setup fails), say so in one line and continue with the review.

## 6. Output

Use this structure:

```markdown
## Verdict: <No a11y issues found | Changes needed>

<One or two sentences: what the PR changes in the UI, and the main reason for the verdict.>

## Findings

### 1. <Short title>
**Where:** `path/to/file:line`
**Problem:** <What's wrong and who it affects, in plain language.>
**Suggested fix:** <A recommended fix, with a code suggestion where helpful. Other approaches are fine as long as they solve the problem.>
**Reference:** <Rule number from rules.md, or a source URL, if relevant.>

## Verified in browser

<What the browser checks confirmed: the PR's claims that hold, and suspected issues that were cleared. One line each, saying what was checked. Omit this section if the browser checks didn't run.>

**Evidence:** `<full path to the run folder>` (screenshots, test module, test output)

## Manual checks

### Needs manual verification
<Possible issues you couldn't confirm from the code. For each: what to check, how to check it, and why you suspect a problem.>

### Routine checks
<Specific steps for this PR that a non-expert can follow, e.g. "Tab to the calendar icon, press Enter, and check that focus moves into the calendar". Pick only the modalities this change could affect, from the testing baseline in accessibility.txt.>

<The PR's preview links (see rules.md).>

## Pre-existing issues

<Brief list, each with a suggested ticket title. Omit this section if there are none.>
```

- The verdict is "Changes needed" if there is at least one finding, and "No a11y issues found" otherwise.
- Omit the Findings section when there are none.
- Always include Manual checks when UI code changed: a clean code review doesn't mean the UI is accessible.
- If browser checks ran, end the report by asking whether to delete the evidence folder. Delete it only if the user says yes.
