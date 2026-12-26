# Skills

OpenCode skills used on this machine, kept under version control. Each
directory is one skill: a `SKILL.md` with `name` and `description` frontmatter,
plus optional `references/` and `scripts/`.

## Layout

| Path | What it is |
|---|---|
| `<skill>/SKILL.md` | One skill, loaded by the model on demand |

## Install

OpenCode discovers `~/.agents/skills` as a global compatibility source. Install
every skill from its original repository with `npx skills` (this also records
the source, so `npx skills update -g` keeps them current):

```sh
npx skills add anthropics/skills -g -y --skill docx pdf pptx
npx skills add blader/humanizer -g -y --skill humanizer
npx skills add ilyautov/humanizer-ru -g -y --skill humanizer-ru
npx skills add github/awesome-copilot -g -y --skill git-commit
npx skills add mattpocock/skills -g -y --skill pr research retro handoff writing-for-agents
npx skills add vercel-labs/skills -g -y --skill find-skills
npx skills add asgard-ai-platform/skills -g -y --skill hum-rhetoric
```

To get the curated copies from this repo instead:

```sh
git clone git@github.com:shfaray/skills.git ~/.agents/skills
```

Skills load on demand. At each step the model sees only the ID, name and
description, then loads one with the `skill` tool. To hide a skill from that
list, set `metadata.opencode/autoinvoke: false` in its frontmatter; it stays
loadable by ID.

## Contents

| Area | Skills |
|---|---|
| Git | `git-commit`, `pr` |
| Text | `humanizer`, `humanizer-ru`, `hum-rhetoric`, `writing-for-agents` |
| Documents | `docx`, `pdf`, `pptx` |
| Research and meta | `research`, `find-skills` |
| Other | `handoff`, `retro` |

`handoff` and `retro` set `disable-model-invocation: true`, so the model never
picks them on its own; invoke them by name.

## Disabled skills

These sit in `~/.agents/.disabled-skills`, outside this repo, and are not
loaded: `milestone-planning`, `minecraft-modding`, `minecraft-texture`,
`technical-design-document`. Move a directory back into `skills/` to re-enable
it, then commit.

## Adding a skill

1. Create `<id>/SKILL.md`.
2. Write a specific `description`. It is the only text the model sees before
   loading the skill.
3. Add the skill to the table above if it belongs to a cluster.
4. Commit.
