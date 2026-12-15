# Retainer

Learn while AI helps you ship.

## Table of contents

- [Introduction](#introduction)
- [What you'll see](#what-youll-see)
  - [The steps page](#the-steps-page)
  - [The concepts card](#the-concepts-card)
- [Status](#status)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [License](#license)

## Introduction

Retainer is a Claude Code plugin that turns a GitHub issue into a visual step-by-step plan. For each step you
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

## What you'll see

Retainer isn't just a list in your terminal. Every plan opens as a visual page in your browser, so you can
see the whole task at a glance, watch it progress step by step, and see your learning add up over time.

<!-- Screenshot or short GIF of the steps page goes here once the frontend is built. -->

### The steps page

Your task, laid out as a flow of connected cards on a dark canvas, one card per step.

- **The whole task at a glance:** cards are linked in order like a flow diagram, so you can see where you
  are and what's coming next.
- **What each step teaches:** every card shows its step number ("2 of 6"), its title, the concept it teaches
  with its category (frontend, backend, testing and so on), a short description, and roughly how many lines
  of code it involves. If there's an area you don't want to learn right now, those steps are easy to spot and
  hand to the agent.
- **How worth learning it is:** a big rating out of 10 (for example 7.4/10) with a colored label, from
  *Skippable* to *Essential*, so you can tell at a glance where your time is best spent.
- **What's new to you:** a "new" tag on concepts you've never applied, and a diamond on concepts you've
  already mastered.
- **You choose who does it:** flip each card's switch between **User** (you build it and learn it) and
  **Agent** (Claude builds it), then send the plan to Claude.
- **Live progress:** as steps are finished, their cards turn green, so you can watch the task come together
  while you work.

### The concepts card

One click on **Concepts** opens a card over the page with everything you've learned, across every repo.

- **Mastery progress:** each concept shows a diamond and how many of its three reviews you've completed
  (for example 2/3). Three reviewed applications mark it mastered.
- **Plain-English explanations:** open any concept to read what it is, in plain language.
- **Where you used it:** see every repo and task where you applied each concept.
- **By repository:** switch views to see each repo and the concepts you learned in it.
- **Search and filter:** find any concept by name or narrow the list by category (frontend, backend,
  testing and more).
- **Needs review:** concepts with a review question you skipped are tagged so you can come back to them
  with `/retain review`.

## Status

Early development. See the [build plan](docs/build-plan.md) for progress.

## Project structure

```text
retainer/
├── .github/                 # CI workflow, issue/PR templates, SECURITY.md
├── docs/                    # design spec, build plan, concept catalog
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
- [Concept catalog](docs/concept-catalog.md): the 310 seed concepts the plugin uses, with aliases, descriptions and rubric scores

## License

[MIT](LICENSE)
