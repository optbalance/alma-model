# alma

Personal prompt, rules and skills for AI coding tools, distributed with
[rulesync](https://github.com/dyoshikawa/rulesync). Targets: Claude Code and Antigravity CLI (`agy`).

Needs git, Node.js (`npx`) and `bin/` on your `PATH`.

## Layout

- `global/`: the prompt (`.rulesync/rules/root.md`), global rules (`.rulesync/rules/<name>.md`) and skills (`.rulesync/skills/<name>/SKILL.md`)
  wanted on every device.
- `presets/<name>/rules/*.md`, `presets/<name>/skills/<skill>/SKILL.md`: sets picked per project.
- `bin/`: shortcuts for rulesync commands.
- `prompts/<name>.md`: one-off task prompts to paste into an agent by hand (e.g. setting up a status
  bar). rulesync and the scripts don't read this folder.

## Commands

| Command | Run it in | What it does |
|---|---|---|
| `device-sync` | anywhere | Pulls alma and writes the global prompt and skills |
| `project-init java ...` | project root | Creates `rulesync.jsonc` for those presets, then syncs |
| `project-sync` | project root | Fetches the latest presets and regenerates the files |
| `rulesync ...` | anywhere | Runs the pinned rulesync version |

To publish a change, commit and push alma. Projects fetch presets from its `origin` remote, so
unpushed changes don't reach them.

## Good to know

- Edit the sources here, not the generated files: syncing overwrites those.
- `device-sync` backs up a prompt it changes (`*.bak-<time>`). It doesn't back up skills, so a global
  skill here replaces an installed one with the same name.
- Don't set `root: true` in a preset rule: it would overwrite the project's own `AGENTS.md` or
  `CLAUDE.md`.
- Every rule file must start with a frontmatter block (copy `presets/java/rules/java.md`). One
  without it makes `project-sync` fail in every project using that preset.
- Syncing doesn't remove files. After deleting or renaming a rule or skill here, delete the old
  generated copies by hand.
- Rule and skill names must be unique across presets. On a clash, the first preset listed wins.
- In projects, commit `rulesync.jsonc`, `rulesync.lock` and the generated files. Ignore
  `.rulesync/**/.curated/`, which is a download cache.

## Scope of the scripts

They may run rulesync and git, and create a starter `rulesync.jsonc`. They never parse or edit rules,
or keep their own state.
