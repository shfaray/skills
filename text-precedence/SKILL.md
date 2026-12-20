---
name: text-precedence
description: |
  Routing patch for universal-humanizer, hum-rhetoric, pr, git-commit and writing-for-agents, which all claim to control prose in commits, PRs, docs and messages. Read this when a request asks to rewrite, humanize, tighten, make convincing, or write a commit or PR body, so structure and style stop fighting.
  Триггеры: humanize, очеловечь, перепиши, убедительнее, PR body, commit message, AGENTS.md.
---

# Text precedence (patch)

## Rulings

1. Structure before style. Commit and PR formats come from `git-commit`, `pr`
   and `git-conventions`. `universal-humanizer` edits prose inside that
   structure and never removes required sections, the `type(scope):` title,
   tokens or footers.
2. `universal-humanizer` "return only the final text" yields when the
   deliverable is a PR body or commit message: keep the template, edit the
   wording.
3. Persuasion is not surface. `hum-rhetoric` changes arguments and structure;
   `universal-humanizer` changes wording and removes tells. Do not apply both
   to the same text in one pass. Default: rhetoric only on an explicit
   persuasion request ("убедительнее", "convince", "speech"), humanizer
   otherwise.
4. If the two clash (rhetoric adds pathos, humanizer strips inflated claims),
   the user's stated goal wins; with no goal stated, clarity wins.
5. Agent-facing docs (`AGENTS.md`, `CLAUDE.md`, `SKILL.md`) belong to
   `writing-for-agents`. Humanizer may fix grammar there but must not restyle
   the instruction format.
6. `pr` owns the template; `git-conventions` owns the PR title and the
   what/why/verified content. When both apply, keep the template and fill its
   sections per `git-conventions`.
