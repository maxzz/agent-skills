# Contributing a Skill

## Naming

Use lowercase kebab-case directory names, for example `api-contract-audit`.

## Required files

Every installable skill directory must contain `SKILL.md` with YAML frontmatter:
- `name`
- `description`

## Supporting files

Store supporting documentation in `references/`, executable helpers in
`scripts/`, and reusable assets in `assets/`. Mention every important supporting
file from `SKILL.md`.

## Quality checklist

- Keep the skill focused on one task.
- Make activation conditions clear in `description`.
- State safety boundaries and what the skill must not change.
- Include a validation and reporting step.
- Test discovery with `npx skills add <owner/repo> --list`.
