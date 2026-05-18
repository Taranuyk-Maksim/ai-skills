# Agent Skills

Public repository for agent skills published through the `skills` CLI and discoverable on skills.sh after installation telemetry is recorded.

## Structure

```text
skills/
  my-skill/
    SKILL.md
```

Each skill lives in its own directory and must contain a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: my-skill
description: Use this skill when the user needs ...
---

# My Skill

Instructions for the agent.
```

## Requirements

- Keep skill names lowercase and hyphenated.
- Include a clear `description` that explains when the skill should activate.
- Do not set `metadata.internal: true` for public skills.
- Keep supporting files inside the skill directory when possible.

## Validation

After pushing this repository to GitHub, check that the CLI can discover the skills:

```sh
npx skills add owner/repo --list
```

Install a specific skill:

```sh
npx skills add owner/repo --skill my-skill
```

Skills appear on skills.sh automatically from anonymous install telemetry after users install them through the CLI.
