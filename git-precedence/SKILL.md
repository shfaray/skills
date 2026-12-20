---
name: git-precedence
description: |
  Routing patch for the five overlapping Git skills. Read this first when a request touches commits, commit messages, branches, PRs, releases or history rewriting, so git-commit, commit-message-storyteller, git-workflow-and-versioning, git-conventions and git-advanced-workflows do not all load. Resolves which skill owns the request and where their rules disagree.
  Триггеры: коммит, сообщение коммита, сделай коммит, PR, ветка, rebase, commit, commit message.
---

# Git precedence (patch)

Router for five Git skills that share trigger phrases. Load the skill this
table names, not all of them. `git-conventions` still owns message language
and the red lines; this file only decides ownership.

## Ownership

| Request | Load | Do not load |
|---|---|---|
| Make the commit (stage + `git commit`) | `git-commit` | `commit-message-storyteller` |
| Only a message, no commit; diff pasted inline | `commit-message-storyteller` | `git-commit` |
| Branch, PR process, release, semver, tag, changelog | `git-workflow-and-versioning` | `git-commit` |
| Rebase, cherry-pick, bisect, reflog, worktree | `git-advanced-workflows` | `git-commit` |
| Message format, language, "ready to commit" | `git-conventions` | — |
| PR body | `pr`, plus `git-conventions` for the title | `git-workflow-and-versioning` |

## Conflict rulings

1. Body content: `git-conventions` wins over `git-commit`. The body explains
   why; the diff already shows what.
2. `git-workflow-and-versioning` says "use when making any code change". That
   clause is over-broad: load it only for the rows above.
3. `commit-message-storyteller` never stages or commits, even when the user
   says "commit this". That request belongs to `git-commit`.
4. `git-commit` refuses rebase and history changes. Send those to
   `git-advanced-workflows` instead of refusing.
5. When the named skills disagree and this table is silent,
   `git-conventions` decides.

## Cost rule

Never load more than two of the five at once. `git-conventions` plus one
owner is the normal pair.
