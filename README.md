# Recreate Reference

A Codex skill for recreating a website from a reference URL. It guides browser inspection, local implementation, and visual checks of layout, interactions, and responsive behavior.

## Install in Codex

Open Codex and paste this prompt.

```text
Use $skill-installer to install https://github.com/ChrstprJohn/reaw/tree/main/recreate-reference
```

Start a new chat after installation. Restart Codex if the skill does not appear.

### Manual installation

1. [Download the ZIP](https://github.com/ChrstprJohn/reaw/archive/refs/heads/main.zip) and unzip it.
2. Copy the inner `recreate-reference` folder containing `SKILL.md` into `%USERPROFILE%\.agents\skills\` on Windows or `~/.agents/skills/` on macOS or Linux. Create the `skills` folder if needed. For a project-only install, use `.agents/skills/` at the project root.
3. Open your project in Codex and select `recreate-reference` from the skill picker or invoke it with `$recreate-reference`.

## Use the skill

```text
Use $recreate-reference to recreate https://example.com. Match the layout, interactions, and responsive behavior using my own assets.
```

Use designs and assets you have permission to reproduce. The workflow requires browser access to the reference and the local preview.

[Skill instructions](recreate-reference/SKILL.md) · [Motion audit](recreate-reference/references/motion-audit.md)
