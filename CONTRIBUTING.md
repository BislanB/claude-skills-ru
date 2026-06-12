# Contributing

Thanks for wanting to help! The rules are simple.

## What's welcome

- **Bugs and inaccuracies** in the skills — open an [issue](https://github.com/BislanB/claude-skills-ru/issues) with an example input and what went wrong.
- **New patterns** for `humanizer-ru` (living constructions, stop-words, calques) — with a "before → after" example.
- **New techniques** for `creativity` — with a concrete example where the technique yields a non-obvious result.
- **New skills** for the collection — if they fit the spirit of the project (a real result, not just a prompt wrapper).

## How a skill is structured

Each skill is a folder under `skills/` containing a `SKILL.md` file:

```
skills/<skill-name>/
├── SKILL.md              # required: frontmatter + instructions
└── references/           # optional: deep material loaded on demand
    └── *.md
```

`SKILL.md` starts with YAML frontmatter:

```yaml
---
name: skill-name
description: When and why to invoke the skill (Claude uses this field to decide whether to apply it).
user-invocable: true
argument-hint: "[what to pass]"
---
```

The `description` field is the most important one: Claude auto-selects the skill based on it. Be specific and include trigger words.

> Note: `humanizer-ru` is a Russian-language skill — its instructions are intentionally written in Russian because it operates on Russian text. Language-agnostic skills may be written in English.

## Process

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-skill`.
3. Make your changes and test the skill locally (drop it into `~/.claude/skills/` and try it out).
4. Open a Pull Request describing what you added and why.

## Style

- Keep `SKILL.md` instructions in the skill's working language.
- No fluff. A skill should do one thing well.
- Every rule comes with an example.

Questions? Open a [Discussion](https://github.com/BislanB/claude-skills-ru/discussions).
