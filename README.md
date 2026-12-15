# Retainer

Learn while AI helps you ship.

## Table of contents

- [Introduction](#introduction)
- [Status](#status)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [License](#license)

## Introduction

Retainer is a Claude Code plugin that turns a GitHub issue into a step-by-step plan. For each step you
choose who does it: **User** (you build it, and Retainer teaches the concept behind it) or **Agent**
(Claude builds it). Every concept you apply is tracked across all your repos, from new, to applied,
to reviewed, to mastered.

**Why it exists:** AI makes it easy to ship code you don't understand. Retainer lets you keep using AI
on real work while still growing your own skills, and it rates each step by how worth learning it is,
so your time goes where it matters.

**How it works:**

1. `/retain plan <issue>` breaks the issue into steps, each tied to one concept with an importance rating out of 10.
2. A local page opens where you flip each step between User and Agent, then click Send.
3. Agent steps run like normal Claude Code. User steps teach: you build it, with hints if you get stuck.
4. When you commit, Retainer asks a short review question about your own code.
5. Three reviewed applications of a concept mark it mastered.

**What it tracks:** importance ratings per step, and the concepts you've applied, reviewed and mastered,
per concept and per repo. All data stays on your machine.

## Status

Early development. See the [build plan](docs/build-plan.md) for progress.

## Project structure

```text
retainer/
├── .github/                 # CI workflow, issue/PR templates, SECURITY.md
├── docs/                    # design spec + build plan
├── shared/                  # code used by both cli and web
│   └── src/
│       ├── types/           # Plan, Step, Concept, Application
│       └── constants/       # thresholds, labels, colors
├── cli/                     # the retain script + local server
│   └── src/
│       ├── commands/        # one file per command: finalize, apply, map...
│       ├── storage/         # the one module all reads/writes go through
│       ├── scoring/         # rubric, rating engine, thresholds
│       ├── matching/        # candidates, finalize logic
│       ├── exploration/     # repo map, search, exclusions
│       ├── git/             # repo identity, git log checks, exclude file
│       ├── server/
│       │   ├── middleware/  # token check, Host/Origin check
│       │   ├── routes/      # POST /plan, GET /state
│       │   └── index.ts     # starts the server, port selection
│       └── index.ts         # command router (entry point)
├── web/                     # the React app
│   └── src/
│       ├── adapter/         # getPlan, getConcepts, sendPlan, getState
│       ├── components/      # shared UI: Switch, RatingDisplay, Pill...
│       ├── features/
│       │   ├── steps/       # StepCard, layout, connectors
│       │   └── concepts/    # focus card, views, search
│       ├── hooks/           # useTilt, useReveal...
│       ├── styles/          # design tokens, background
│       └── main.tsx
├── plugin/                  # what gets installed
│   ├── .claude-plugin/      # manifest
│   ├── skills/retain/       # SKILL.md + reference files
│   ├── commands/            # one file per slash command
│   └── hooks/               # hook config + scripts
├── catalog/                 # seed concept list
└── fixtures/                # test data used by both cli and web
```

This map is updated in the same pull request as any folder change.

## Documentation

- [Design spec](docs/design-spec.md): how every part of Retainer works
- [Build plan](docs/build-plan.md): epics, stories and decisions, in build order

## License

[MIT](LICENSE)
