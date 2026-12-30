# My Agent Skills

A personal collection of reusable skills for AI coding agents.

Each installable skill lives in its own directory under `skills/` and contains
a `SKILL.md` file with YAML frontmatter (`name` and `description`).

## Repository layout

```text
my-agent-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
├── skills/
│   └── strict-code-formatting/
│       ├── SKILL.md
│       └── references/
│           └── RULES.md
└── templates/
    └── SKILL.md.template
```

## Browse available skills

```powershell
npx skills add YOUR_GITHUB_USERNAME/my-agent-skills --list
```

## Install one skill globally

```powershell
npx skills add YOUR_GITHUB_USERNAME/my-agent-skills --skill strict-code-formatting -g
```

## Install several selected skills globally

Repeat `--skill` for each skill:

```powershell
npx skills add YOUR_GITHUB_USERNAME/my-agent-skills `
  --skill strict-code-formatting `
  --skill another-skill `
  -g
```

## Install all skills in this repository globally

```powershell
npx skills add YOUR_GITHUB_USERNAME/my-agent-skills --all -g
```

Add an agent selector if you want to target a particular tool, for example:

```powershell
npx skills add YOUR_GITHUB_USERNAME/my-agent-skills `
  --skill strict-code-formatting -g -a cursor
```

Use `npx skills list -g` to inspect globally installed skills and
`npx skills update -g` to update tracked installations.

## Add a new skill

1. Create `skills/<skill-name>/`.
2. Add `SKILL.md` with YAML frontmatter containing `name` and `description`.
3. Put supporting documents in subfolders such as `references/` or `scripts/`.
4. Link to those files from `SKILL.md` using paths relative to the skill directory.
5. Check discovery with `npx skills add YOUR_GITHUB_USERNAME/my-agent-skills --list`.

See `templates/SKILL.md.template` for a starter template.

## Design guidance

- Keep each skill focused on one task.
- Keep the `description` specific so agents know when to activate it.
- Put detailed reference material outside `SKILL.md` when it would make the main
  instructions unnecessarily long.
- Treat scripts and instructions from third-party repositories as code: review
  them before running.
- Prefer small, reviewable changes and preserve project behavior unless the user
  explicitly requests functional changes.
