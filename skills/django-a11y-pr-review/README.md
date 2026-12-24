# django-a11y-pr-review

A [Claude Code](https://claude.com/claude-code) skill for accessibility review of a django/django pull request or branch. It reviews UI code (admin, forms, error pages, docs build UI) against Django's accessibility rules and WCAG 2.2 AA, then checks the PR in a browser with Playwright. The review gives:

- a verdict: "No a11y issues found" or "Changes needed"
- findings the PR introduces, each with a suggested fix
- what was verified in the browser, with screenshots
- manual checks for anything that couldn't be verified automatically, such as screen reader behavior

## Install

From the root of this repo, link the skill into your Claude Code skills folder:

```
ln -s "$(pwd)/skills/django-a11y-pr-review" ~/.claude/skills/django-a11y-pr-review
```

## Use

From a django/django checkout, start Claude Code and run:

```
/django-a11y-pr-review <PR number>
```

Or run it without a PR number to review the current branch against `main`.

You don't have to call the skill explicitly. You can also just ask Claude, e.g. "Can you do an accessibility review of Django PR 21562?", and it will use the skill.

## Requirements

- `git` and the [GitHub CLI](https://cli.github.com/) (`gh`), logged in
- Python 3, for the browser checks
- Google Chrome or Microsoft Edge, recommended for the browser checks. Otherwise the skill can install Playwright's own Chromium.

The skill asks before installing anything. It keeps its Python environment and axe-core in `~/.cache/django-a11y-pr-review/`, and runs the PR in a temporary git worktree, so your checkout isn't touched.
