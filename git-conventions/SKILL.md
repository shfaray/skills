---
name: git-conventions
description: 'Git rules layered on top of git-commit, git-workflow-and-versioning, git-advanced-workflows, and commit-message-storyteller. Use when creating a commit or writing a commit message, naming or creating a branch, splitting a dirty working tree into atomic commits, preparing a PR, or when the base git skills disagree about message language or style. Holds the language-detection rule, the skill priority order, and the red lines.'
---

# Git Conventions

The base skills define what good Git practice is. This skill pins the choices they leave
open. When they disagree with each other or with this file, this file wins.

## Priority

1. An explicit instruction from the user.
2. Repository rules: `commitlint.config.*`, `.commitlintrc*`, `CONTRIBUTING.md`, recent history.
3. This skill.
4. Base skills: `git-commit` (staging and committing), `commit-message-storyteller`
   (message only, no commit), `git-workflow-and-versioning` (process, PR, release),
   `git-advanced-workflows` (rebase, cherry-pick, reflog, worktrees).

## Message language

Never default to English or Russian. Detect first:

```bash
git log --format=%s -20
```

- Predominantly English → English. Predominantly Russian → Russian.
- Mixed → follow the language of `README` / `CONTRIBUTING`.
- Still unclear → ask once, then keep that choice for the rest of the session.

Type tokens (`feat`, `fix`, `chore`, ...) and footer tokens stay Latin in every language.
A language named by the user overrides detection.

## Format

`type(scope): summary` — 72 characters or fewer, imperative mood, no trailing period.

- Body: why the change was made, not a restatement of the diff.
- Footers: `Refs: #123`, `Closes: #123`, `BREAKING CHANGE: <migration note>`.
- Scope: the module or top-level directory that changed (`auth`, `api`, `cli`). Omit it
  when the change is repo-wide.
- Breaking change: prefer `!` before the colon when it is obvious, and add the
  `BREAKING CHANGE:` footer when a migration step is needed.

## Atomicity

- One logical change per commit. Do not mix a refactor with a feature, or formatting
  with behavior.
- Split a dirty tree by file, or by hunk when files carry two changes.
- "Ready to commit" means the tests and linter for the touched area pass, and the diff
  contains no secrets.

## Branches

- Names: `feature/<kebab-case>`, `fix/<kebab-case>`, `chore/<kebab-case>`,
  `refactor/<kebab-case>`.
- Cut from an up-to-date default branch. Delete after merge.
- Before a PR: rebase onto the default branch, collapse `fixup!` / `wip` commits, and
  keep the remaining commits individually meaningful.

## Red lines

Ask for explicit permission before:

- changing `git config`, using `--no-verify`, or using `--force` /
  `--force-with-lease` on a shared branch;
- `reset --hard`, `clean -fd`, or deleting a branch with unmerged work;
- rewriting commits that are already pushed.

Never commit secrets (`.env*`, `*.pem`, credentials, tokens). If they appear in the
staged diff, stop and report instead of committing.

## Pull requests

Title uses the same conventional format as the commit. Description covers what changed,
why, how it was verified, and what was deliberately left untouched.

## Dead pointers

`git-workflow-and-versioning` references `code-review-and-quality`,
`api-and-interface-design`, `deprecation-and-migration`, and `shipping-and-launch`.
Those skills are not installed — ignore the pointers.
