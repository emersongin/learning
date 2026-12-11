# Agents

## Recording a lesson

When Andrey asks to record a lesson ("registre a aula"), treat this as authorization to create a new branch from updated `main`, save the delivered lesson through `lesson-snapshot`, mark that lesson complete through `progress-tracker`, commit and push the relevant changes, and merge the branch into `main`. Inspect repository state first, preserve unrelated changes, and verify the remote merge. Do not request the same authorization again. Continue to the next lesson when explicitly requested.

## Source of truth

`.agents/` is the **only** source of rules, skills, and workflows for agents in this repository.

If `.cursor/` (or a Cursor path such as `.cursor/skills/` or `.cursor/rules/`) does not exist, resolve those files from `.agents/` instead. Do not require a `.cursor/` copy. Do not invent a second catalog.

| If this path is missing | Read from |
|-------------------------|-----------|
| `.cursor/skills/` | `.agents/skills/` |
| `.cursor/rules/` | `.agents/rules/` |
| `.cursor/workflows/` | `.agents/workflows/` |

Workflows have no Cursor equivalent. Always load them from `.agents/workflows/`.

## Directory structure

Skills, workflows, and rules live under `.agents/`:

```
.agents/
├── skills/
│   └── [skill-name]/
│       └── SKILL.md
├── workflows/
│   └── [workflow-name]/
│       └── SKILL.md
└── rules/
    └── [rule-name].md
```

### skills/

Reusable specialized knowledge for a single task. A skill does one job and does not orchestrate other skills.

Path: `.agents/skills/[skill-name]/SKILL.md`

Examples in this repository: `learning-planner`, `professor`, `progress-tracker`, `lesson-snapshot`.

### workflows/

Multi-skill orchestration. A workflow decides which skill to load, in which order, and which confirmations to ask. It does not replace the delegated skill: it reads that skill's `SKILL.md` and follows it.

Path: `.agents/workflows/[workflow-name]/SKILL.md`

Example in this repository: `learning-conductor`.

### rules/

Rules and instructions for consistent agent behavior. Files in `.agents/rules/` are always applied.

Path: `.agents/rules/[rule-name].md`

## Conventions

- Organize skills and workflows by domain or capability
- Use descriptive folder and file names
- Keep `SKILL.md` up to date
- Do not put workflows in `.agents/skills/`
- Do not put skills in `.agents/workflows/`
- Treat `.agents/` as the only catalog; a missing `.cursor/` folder is not an error
