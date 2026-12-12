# færdigheder

[![skills.sh](https://skills.sh/b/tedlindholm/faerdigheder)](https://skills.sh/tedlindholm/faerdigheder)

Small, composable skills for real work.

This repository is intentionally lightweight: each skill should be easy to read,
easy to adapt, and easy to package. The repo also carries a small amount of
shared agent context so the skills live inside a coherent system instead of a
bag of unrelated markdown files.

## Installation

Install a single skill:

```sh
pnpm dlx skills add tedlindholm/faerdigheder -s british-spelling
```

Install all skills from this repo:

```sh
pnpm dlx skills add tedlindholm/faerdigheder --all
```

## Quickstart

Use the local helper scripts:

- `scripts/init_skill.py` — scaffold a new skill
- `scripts/quick_validate.py` — validate a skill's frontmatter and structure

The repo-level setup for agents lives in:

- `AGENTS.md`
- `CONTEXT.md`

## Why this repo exists

Big agent workflows can be useful, but they can also become brittle and hard to
adapt. `færdigheder` takes the opposite approach:

- small skills
- explicit supporting docs
- local-first setup
- simple packaging

Hack around with it. Make it your own.

## Repository layout

```text
.
├── AGENTS.md
├── CONTEXT.md
├── scripts/
└── skills/
    ├── backstage-catalog-info/
    ├── british-spelling/
    ├── semi-minify/
    ├── skill-creator/
    ├── specs/
    ├── tanstack-ai-code-mode/
    └── use-cases/
```

## Reference

- `backstage-catalog-info` — Create, update, or validate a Backstage catalog-info.yaml file following the official Software Catalog descriptor format specification.
- `british-spelling` — Enforce British English spelling and usage in project-owned text without rewriting external contracts.
- `semi-minify` — Author-time identifier abbreviation for browser-only JavaScript to reduce network payload while keeping committed source legible.
- `skill-creator` — Create and refine reusable skills with strong frontmatter, concise instructions, and supporting references where needed.
- `specs` — Write one test-first specification per feature, with its flow, tests, diagrams, wireframes, API contracts and scope.
- `tanstack-ai-code-mode` — Build and tune TanStack AI Code Mode with typed programmes, hand-declared tools, authored snippets, a GraphQL-as-one-tool pattern and what the packages do beyond their docs.
- `use-cases` — Write granular use cases, one behaviour per file, with IDs that tests carry, sketches for owned screens, and a checker that fails the test run when the two disagree.

## Conventions

- Skill names use kebab-case.
- `SKILL.md` requires frontmatter with `name` and `description`.
- Keep main skill files short and action-oriented.
- Move deep detail into `references/`.
