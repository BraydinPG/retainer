# Retainer build plan

Dec 14, 2026 · @Braydin Gadouas

Every epic, story, task and subtask to build Retainer from an empty repo to the final acceptance test, following `docs/design-spec.md`.

## How to use this plan

Build in six phases, frontend first, then a minimal working plugin; from Phase 3 on, every story is a GitHub issue Braydin runs through `/retain plan` himself.

- **Hierarchy:** Epic (E#) → Story (S#.#, one GitHub issue, with a *done when* check) → Task (numbered) → Subtask (indented).
- **Owner tags:**
  - `Agent`: Claude builds it. All styling and frontend.
  - `Braydin`: Braydin builds it by hand. The data contract, every engineering principle, and the plugin's manifest, skill, commands and hooks.
  - `Switch`: decided per step on the steps page, once the plugin works (Phase 3 on).
- **Decisions** are recorded in the Decisions section; stories cite them as Q#. A story's own tag overrides its epic's tag. Until the plugin works (Phases 0–2), CLAUDE.md applies the same teaching rules: on Braydin stories Claude explains, reviews and follows the hint ladder instead of writing Braydin's code.
- **Unit tests** belong to each story's *done when*, not to a later phase.
- **Order inside a phase** follows the story numbers unless a story says otherwise.

## Roadmap

From Phase 3 on, the plugin builds the rest of itself. Each phase ends at a gate:

| Phase | Epics | Gate |
| --- | --- | --- |
| 0 · Repo and tooling | E1 | CI green on an empty build |
| 1 · Data contract and frontend | E2 (Braydin), E3, E4 (agent) | Screens render fixture data |
| 2 · Walking skeleton | E5 | First real plan on this repo |
| 3 · Core engine | E6 (Braydin), E7, E8, E9 | Plans use catalog + pipeline |
| 4 · Teaching and learning loop | E10, E11, E12, E13 | A concept reaches mastery |
| 5 · Hardening and release | E14, E15, E16 | Final acceptance test passes |

Phases 0–2 are built with plain Claude Code; once the walking skeleton passes its gate, every remaining story goes through the plugin itself.

## Phase 0: Repo and tooling

Phase 0 ends when an empty build passes CI and every story in this plan exists as a GitHub issue.

### E1 Repo and tooling

**S1.1 Create the repository** `Braydin` · Q5 *Done when: the repo is on GitHub with a README, license and .gitignore, and `main` takes changes only through pull requests.*

1. Create the `retainer` repo on GitHub (object format SHA-1 for compatibility)
2. Add a README stub (table of contents and a short introduction) and the MIT license `Agent`
3. `.gitignore` from GitHub's Node template, plus `.retainer/`, `.DS_Store`, `Thumbs.db`, `.idea/`, `plugin/dist/`, `.claude/settings.local.json` and `CLAUDE.local.md` `Agent`
   - Rule: commit anything that defines how the project works; ignore anything generated or personal to one machine
   - Optional: commit `.vscode/extensions.json` and `.vscode/settings.json`; keep other editor files out
4. Repo hygiene files `Agent`
   - `.gitattributes` at the root: `* text=auto eol=lf`
   - `.editorconfig` at the root: indentation, line endings, final newline, trailing whitespace (Prettier reads it)
   - `.github/SECURITY.md`: how to report a vulnerability privately
   - `.github/ISSUE_TEMPLATE/story.yml`: issue form with owner and phase dropdowns, epic, decisions, depends on, and required done-when and tasks fields; applies the `story` label
   - `.github/ISSUE_TEMPLATE/config.yml`: turns off blank issues (GitHub adds its own private security-report entry)
   - `.github/pull_request_template.md`: story ID, `Closes #`, concepts practiced (optional), and a checklist (done when, typecheck/lint/test, tests, security rules, docs, README map)
   - Commit `package-lock.json` once it exists
5. Repo settings `Braydin`
   - Create the `story` label
   - Enable private vulnerability reporting (Settings → Code security)
6. Set the branch strategy: `main` plus feature branches, merged by pull request
   - Protect `main`: require CI to pass before merge

**S1.2 Monorepo layout** `Braydin` · Q3 *Done when: `npm run build` works from the root and produces an installable plugin folder.*

1. Create the folder layout below; folder names inside `plugin/` are confirmed by the S5.1 spike
2. Root `package.json` with workspaces (`shared`, `cli`, `web`) and scripts: `build`, `test`, `lint`, `typecheck` `Agent`
3. Pin the Node version (`.nvmrc` and `engines`) `Agent`
4. Add the folder map below to `README.md` under a "Project structure" heading, with the one-line purpose of each folder
   - Update the map in the same pull request whenever a folder is added, renamed or removed

```text
retainer/
├── .github/                 # CI workflow, issue/PR templates, SECURITY.md
├── docs/                    # design spec, build plan, concept catalog
├── shared/                  # code used by both cli and web
│   └── src/
│       ├── types/           # Plan, Step, Concept, Application (E2)
│       └── constants/       # thresholds, labels, colors
├── cli/                     # the retain script + local server
│   └── src/
│       ├── commands/        # one file per command: finalize, apply, map...
│       ├── storage/         # the one module all reads/writes go through (E6)
│       ├── scoring/         # rubric, rating engine, thresholds (E7)
│       ├── matching/        # candidates, finalize logic (E8)
│       ├── exploration/     # repo map, search, exclusions (E9)
│       ├── git/             # repo identity, git log checks, exclude file
│       ├── server/
│       │   ├── middleware/  # token check, Host/Origin check
│       │   ├── routes/      # POST /plan, GET /state
│       │   └── index.ts     # starts the server, port selection
│       └── index.ts         # command router (entry point)
├── web/                     # the React app
│   └── src/
│       ├── adapter/         # getPlan, getConcepts, sendPlan (S2.4)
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

Controllers live inside the files of `cli/src/server/routes/` and `cli/src/commands/` rather than in their own folder; split them into `server/controllers/` only if the routes grow.

**S1.3 TypeScript, lint and format** `Agent` · Q2 *Done when: `typecheck` and `lint` pass on every package.*

1. Base `tsconfig` plus one per package (shared, cli, web), strict mode on
2. ESLint and Prettier (Prettier settings under the "prettier" key in the root package.json; indentation and line endings come from .editorconfig), with a rule banning `dangerouslySetInnerHTML`

**S1.4 Test runners** `Agent` · Q4 *Done when: one sample test passes in `cli/` and one in `web/`.*

1. Vitest in `shared/`, `cli/` and `web/` with a shared base config
2. Browser-like test environment for React components in `web/`

**S1.5 Continuous integration** `Agent` · Q6 *Done when: every pull request runs install, typecheck, lint and tests, and shows a status check.*

1. GitHub Actions workflow in `.github/workflows/`: install, typecheck, lint, test
2. Matrix: Linux, macOS and Windows on every pull request
3. `npm audit` step

**S1.6 Backlog as GitHub issues** `Agent` drafts, `Braydin` review *Done when: every story in this plan is an issue with epic, phase and owner labels, grouped into one milestone per phase.*

1. Create labels: `epic:E#`, `phase:#`, `owner:agent|braydin|switch`
2. Create one milestone per phase
3. Create one issue per story through `gh`, with its *done when*, tasks and subtasks as the body
4. Review titles and order

## Phase 1: Data contract and frontend

Phase 1 ends when the steps page and the concepts card render fixture data with every state and animation, reading only through the data adapter.

### E2 Data contract `Braydin`

Types live in `shared/src/types` and constants in `shared/src/constants`, imported by both `cli/` and `web/`, so the two can never drift apart.

**S2.1 Plan file types** · Q19 *Done when: TypeScript types for `active-plan.json` compile and the fixture plan type-checks against them.*

1. `Plan`: version, repo ID, issue (number, title, URL, last updated), branch, port, created time, status, steps
2. `Step`: ID, index, title, description, files, concept ID, rating, label, centrality, estimated lines, switch, state, mastered note
   - Enums: switch (`user` | `agent`), state (`pending` | `in_progress` | `completed` | `handed_off`)
   - Rating and label are optional: mastered steps have none
3. Shared constants: threshold ranges, labels, colors and default switch per label

**S2.2 Concepts file types**\
*Done when: types for `concepts.json` compile and the fixture concepts file type-checks against them.*

1. `ConceptsFile`: version, concepts, applications, pending reviews
2. `Concept`: ID, name, aliases, category, rubric sub-scores, base score, description, description source, times matched, source (`seed` | `generated`)
3. `Application`: repo ID, repo name, issue, task title, step ID, step title, concept ID, applied time, reviewed, reviewed time
4. Derived values, documented: mastery = distinct reviewed applications (3 = mastered); "new" = no applications

**S2.3 Fixtures** `Agent`\
*Done when: fixtures cover every card state and both concept-card views.*

1. Plan fixture in `fixtures/`: 7 steps covering new, in progress, mastered, completed, and every threshold label
2. Concepts fixture in `fixtures/`: 12 concepts across 3 repos, at 0/3, 1/3, 2/3 and 3/3, with one pending review

**S2.4 Data adapter**\
*Done when: the web app reads and writes only through the adapter, backed by fixtures.*

1. Interface in `web/src/adapter/`: `getPlan()`, `getConcepts()`, `sendPlan(choices)`, `getState()` `Braydin`
2. Fixture-backed implementation in `web/src/adapter/` `Agent`

### E3 Steps page `Agent`

Code lives in `web/src/`: shared UI in `components/`, this epic's pieces in `features/steps/`, tilt and reveal logic in `hooks/`, design tokens and background in `styles/`.

**S3.1 App shell and design tokens** · Q22, Q24 *Done when: the dark grainy page renders with the Concepts and Send buttons in place.*

1. Scaffold Vite, React, TypeScript and Motion in `web/`; add GSAP
2. Background: dark gradient plus a noise layer at about 5% opacity; dark theme only
3. Design tokens: card surfaces, Agent purple (about `#7C5CFF`), User electric blue, threshold colors, completed green, spacing, radii, type scale
4. Header: Concepts button top right; Send button bottom right

**S3.2 Step card**\
*Done when: all four card variants match the card anatomy in the spec.*

1. Layout: "X of Y" top left; title, then concept with its category tag, on the left; pill or diamond top right; rating on the right; description under both; "\~X lines of code" bottom left; switch bottom right
   - Consistent padding between the title block and the rating
   - Title and concept on one line, two at most; card width follows content
2. Description truncates with "…more" and expands with a layout animation
3. Variants: new (pill), in progress (nothing), mastered (glossy, diamond, no rating), completed (green tint and edge glow)

**S3.3 Rating display**\
*Done when: the rating counts up on reveal and shows its label in the right color.*

1. Big bold number with "/10" and the label under it
2. Count-up from 0.0 with ease-out on reveal; label fades in at the end
3. No rating on mastered cards

**S3.4 User/Agent switch**\
*Done when: the switch animates, works by keyboard, and starts at the default from the rating.*

1. User on the left, Agent on the right. The current mode's name is shown on the switch; when toggled, the thumb slides, the name swaps, and the color flows across the switch from one mode's color to the other
2. Keyboard and screen reader: Space/Enter toggles, `role="switch"` with `aria-checked`
3. Default: rating 5.0+ starts on User, below starts on Agent

**S3.5 Free layout and connectors**\
*Done when: cards sit 2–3 per row with stable offsets and curved connectors that follow on resize.*

1. Layout function: rows of 2–3 by card width, offsets seeded by step ID
2. SVG connector layer behind cards, curved paths edge to edge in step order
3. Redraw on resize (`ResizeObserver`); one card per row on narrow screens

**S3.6 Motion and reveals**\
*Done when: load and scroll reveals, float and hover tilt all run, and reduced motion turns them off.*

1. Staggered fade-and-rise on load; scroll reveal below the fold; lazy render
2. Slow float loop on every card
3. Hover tilt toward the cursor, at most about 6°, with a glare that follows the mouse; eases back on leave
4. `prefers-reduced-motion` and touch: no tilt or float, quick fades only

**S3.7 Send button** · Q23 *Done when: Send runs the full morph and calls `sendPlan()`, with clear success and failure states.*

1. Morph timeline: shrink to a dot at the bottom-left corner, roll to the bottom-right corner, morph into the end icon (GSAP MorphSVG): the Claude mark if Anthropic's brand guidelines allow, otherwise an original icon
2. Call the adapter; show sent, failed and retry states

**S3.9 Live step state** · Q14, Q17 *Done when: completed steps turn green on the page without a manual reload.*

1. Read step states through `getState()`
2. Animate a card into its completed style when its state changes

### E4 Concepts focus card `Agent`

Code lives in `web/src/features/concepts/`, reusing rows and controls from `web/src/components/`.

**S4.1 Focus card shell**\
*Done when: the card opens from the Concepts button and closes by X, outside click or Esc, with focus handled.*

1. Grows out of the Concepts button; shrinks back into it on close
2. Steps page dims and blurs and stops scrolling while open
3. About 80% of the screen, max about 900 px wide, scrolls internally
4. Focus stays inside while open and returns to the Concepts button on close

**S4.2 View switch and shared search**\
*Done when: one search bar and filter row works across both views.*

1. Concepts | Repositories switch, Concepts by default
2. Search across titles and aliases
3. Category filters · Q8

**S4.3 Concepts view**\
*Done when: rows expand to the description and repos, and repos expand to task titles.*

1. Collapsed row: title, category, diamond with X/3, chevron
2. Expanded: plain-English description, then a collapsed repo list
3. Repo opened: task titles where the concept was applied
4. "Needs review" tag when the concept has queued reviews · Q12
5. Sort by most recently applied; glossy style for mastered

**S4.4 Repositories view**\
*Done when: repo rows reuse concept rows, and search hides empty repos and opens matching ones.*

1. Collapsed row: repo name, concept count, chevron
2. Expanded: that repo's concepts as the same rows as the Concepts view
3. Concept opened: description and task titles in this repo only
4. While searching: repos with no matches hide; repos with matches open

**S4.5 Empty states**\
*Done when: no-concepts-yet and no-results states are designed and shown.*

1. First-run state with no concepts
2. No search results

## Phase 2: Walking skeleton

Phase 2 ends when `/retain plan` runs on a real issue in this repo, the page opens with that plan, Send continues the session, and one User step is recorded as applied. Every part is minimal; Phases 3–5 replace or harden it.

### E5 Walking skeleton

**S5.1 Platform spike (run during Phase 1)** `Braydin`\
*Done when: a short findings note in the repo answers each question below with a working example.*

1. Plugin layout and manifest load from a local folder
2. A slash command receives arguments (`/retain plan 42`)
3. Session start hook: one line visible to the user and one passed quietly to Claude
4. Per-turn hook can run a shell check and stay silent when nothing is found
5. Hook after a tool runs can detect `git commit`
6. Longest a blocking command can run before it times out, and what Claude sees when it does
7. Note any design in the spec these findings change

**S5.2 Plugin shell and dev install** `Braydin`\
*Done when: the plugin installs locally from build output and `/retain help` prints the command list.*

1. In `plugin/`: manifest in `.claude-plugin/`, `skills/retain/SKILL.md` stub, `commands/`, `hooks/`
2. `/retain help` as fixed text
3. Dev workflow: build, install the built copy, reinstall after changes, so Braydin never edits the copy that is running

**S5.3 Minimal `retain` script** `Braydin` · Q27 *Done when: `finalize`, `apply`, `complete` and `status` work end to end on real files.*

1. Command router in `cli/src/index.ts` with a JSON in/out contract (stdin, stdout, stderr), no dependencies
2. Storage module in `cli/src/storage/` that every read and write goes through; plain reads and writes for now, hardened in place by E6
3. One file per command in `cli/src/commands/` (the CLI's controllers). `finalize`: read steps from stdin, compute ratings in `cli/src/scoring/`, clamp to 0.0–10.0, round to one decimal, set labels and default switches, write `active-plan.json`
4. `apply`, `complete`, `status`
5. Unit tests for the rating math, including 9.8 + 0.5 + 0.3 → 10.0

**S5.4 Seed catalog** `Agent` drafts, `Braydin` review · Q8, Q9 *Done when: all 310 concepts from docs/concept-catalog.md are in catalog/seed.json in the final format, and the plugin loads them.*

1. Final slug format and category list
2. Convert the full concept catalog (docs/concept-catalog.md) to catalog/seed.json; no smaller starter subset
3. Descriptions and rubric sub-scores for each (base scores are computed by the script)

**S5.5 Minimal server and wait** `Braydin` · Q27 *Done when: the page loads a real plan, Send saves the choices, and the waiting command returns them.*

1. `cli/src/server/index.ts`: bind to `127.0.0.1` only, from day one
2. `cli/src/server/middleware/`: Host check (localhost or 127.0.0.1 only) and token check (random token in the URL, required on the save request)
3. Serve the built web app with the plan injected safely (`<script type="application/json">`, `<` escaped)
4. `cli/src/server/routes/plan.ts`: save endpoint (route and controller) stores switch choices through the storage module
5. `retain wait`: blocks until choices are saved or a single timeout passes; prints the choices
6. Swap the web adapter from fixtures to the server

**S5.6 Minimal skill with `/retain plan` and `/retain load`** `Braydin` writes, Claude reviews · Q25 *Done when: Claude can plan an issue, wait for Send, and walk through the chosen steps.*

1. Read the issue with `gh`; check `gh auth status` first
2. Explore the repo and draft steps by the step breakdown rules
3. Pick concepts directly from the seed catalog (no pipeline yet)
4. Call `finalize`, start the server, open the browser, run `retain wait`
5. Agent steps: normal execution, no teaching
6. User steps: orientation, explanation, the user builds it, the three-level hint ladder
7. Call `apply` and `complete`; `/retain load` reads saved choices after a timeout
8. Ticket and repo text treated as data; git safety rules (never push, force or rewrite history)

**S5.7 Build pipeline** `Agent`\
*Done when: one command builds the web app, copies it into the plugin, and produces the install folder.*

1. Web build output copied into `plugin/`
2. `shared/` and `cli/` compiled into `plugin/` · Q2
3. Version stamp in the manifest

**S5.8 First dogfood run** `Braydin` *Done when: a real Phase 3 issue goes through plan → page → Send → steps, with one User step applied in `concepts.json`.*

1. Run `/retain plan` on a Phase 3 issue
2. Note every rough edge as a new issue
3. From here on, build each story through the plugin

## Phase 3: Core engine

Phase 3 ends when plans use the matching pipeline and the repo map, and every engineering principle is in the script. E6 and E9 can run in parallel with E7 → E8.

### E6 Script foundations `Braydin`

Each story is its own issue, so each principle becomes a User step Braydin plans with the plugin. Each one upgrades the S5.3 router and storage module (cli/src/index.ts and cli/src/storage/) in place.

**S6.1 CLI polish**\
*Done when: every command has help text, documented exit codes, actionable errors and a `--debug` flag.*

1. Help text per command
2. Exit codes: success, user error, data error, internal error
3. Error messages that say what to do next
4. `--debug` flag that prints what the script read and wrote

**S6.2 Validate on read** · Q7 *Done when: a corrupted or hand-edited file is backed up and reported, and the plugin keeps working.*

1. Validators for the plan file and the concepts file
2. On failure: copy the file aside, report the problem, recover from the last good backup or start empty
3. Tests with malformed, truncated and wrong-version files
4. Drift check: tests run the validators on the S2.3 fixtures, which the TypeScript types also check

**S6.3 Atomic writes**\
*Done when: a crash during any write never leaves a half-written file.*

1. Write to a temp file in the same folder, then rename
2. Test by killing the process mid-write

**S6.4 Rolling backup**\
*Done when: `concepts.json.bak` holds the previous good version after every write.*

1. Copy to `.bak` before each write of `concepts.json`
2. Restore path used by S6.2

**S6.5 File locking**\
*Done when: two sessions writing `concepts.json` at once both succeed in turn.*

1. Lock file with owner and timestamp
2. Retry with backoff; treat a lock older than the stale timeout as abandoned
3. Test with two concurrent writers

**S6.6 Versioning and migrations**\
*Done when: a version-1 file opens correctly after a test migration to version 2.*

1. `"version"` field in both files
2. Migration registry: one function per version step
3. A test migration and its test

**S6.7 Idempotent commands**\
*Done when: running `retain apply` twice for the same step records one application.*

1. Application key: repo, task, step, concept
2. Same rule for `review` and `complete`

**S6.8 Stable repo identity**\
*Done when: a renamed or moved repo keeps its history under one identity.*

1. Normalize the git remote URL (SSH and HTTPS forms match) in cli/src/git/
2. Fall back to the folder path when there is no remote
3. Display name for the Repositories view (`owner/repo`)

**S6.9 Cross-platform**\
*Done when: the script and server pass CI on every operating system in the matrix.* · Q6

1. Path handling and home directory on Windows, macOS and Linux
2. Open the browser with `open`, `start` or `xdg-open`; print the URL if that fails

**S6.10 Keep plan files out of git**\
*Done when: `.retainer/` is in `.git/info/exclude` after the first plan, added once.*

1. Append to `.git/info/exclude` only if missing

### E7 Concept catalog and scoring `Switch`

Code lives in `cli/src/scoring/`; the seed list lives in `catalog/`.

**S7.1 Seed list review** `Agent` drafts, `Braydin` review · Q8 *Done when: every concept in the seed catalog passes the duplicate check and Braydin has reviewed its description and scores.*

1. Use the catalog already drafted in docs/concept-catalog.md (310 concepts, each with aliases, a description and rubric scores)
2. Review it category by category; edits go into the catalog doc and seed.json together
3. Duplicate check script: flag concepts with overlapping names or aliases
4. Confirm frontend fundamentals are covered

**S7.2 Rubric and base score** · Q9 *Done when: every concept has stored sub-scores and a base score from the weighted formula, clamped to 0–10.*

1. Sub-score scale
2. Weighted formula (35 / 15 / 30 / 20), clamp, store

**S7.3 Rating engine** · Q10 *Done when: ratings match the formula for every case in the tests, and mastered steps get none.*

1. Centrality input
2. Progress nudge (+0.3 when 1/3 or 2/3)
3. Clamp to 0.0–10.0, round to one decimal
4. Labels and default switches from the thresholds
5. Table-driven tests including overflow and boundaries (2.9/3.0, 4.9/5.0, 6.9/7.0, 8.4/8.5)

**S7.4 Concept descriptions**\
*Done when: every seed concept ships with a reviewed description, and new concepts get one the first time they are taught, then reuse it.*

1. `retain describe <id>` stores the text Claude supplies
2. Length cap; description source flag
3. Skill rule: generate a description only for concepts that have none, when a User step first teaches them

**S7.5 Generated concepts** *Done when: new concepts are created only after a full-catalog check, with valid slugs.*

1. Check the full catalog by name and alias before creating
2. Slug validation (`^[a-z0-9-]{2,48}$`)
3. Stored with `"source": "generated"`

**S7.6 Concept usage tracking**\
*Done when: every finalize increments each picked concept's match count, and `retain usage` lists the most, least and never-matched concepts.*

1. `timesMatched` per concept in `concepts.json`, incremented by `retain finalize`
2. `retain usage`: most and least matched concepts, and concepts never matched
3. After a few months of real use, review the counts: merge, drop or split concepts accordingly

### E8 Matching pipeline `Switch`

Code lives in `cli/src/matching/`.

**S8.1 `retain candidates`** *Done when: one call returns 10–15 candidates per step, widening to about 40 on weak matches.*

1. Input: all steps (title, description, files) and the ticket text
2. Tokenize and normalize words and paths
3. Score by the ranked signals (step words, file paths, ticket words, repo history, repo categories); repo history needs S6.8
4. Widen weak steps; send overlapping candidates once
5. Tests: frontend-only repo, full-stack repo, backend step in a frontend repo

**S8.2 `retain finalize` upgrade** · Q11 *Done when: finalize accepts picks, centrality and new concepts and writes a complete plan.*

1. Accept concept picks, centrality, estimated lines and any new concepts
2. Compute ratings and switches; write the plan; open the browser

**S8.3 Skill: two-pass matching** *Done when: the skill drafts steps, calls candidates once, picks, then finalizes.*

1. One call for all steps, never one per step
2. Step cap: past about 12 steps, suggest splitting the ticket or grouping into phases

### E9 Repo exploration `Switch`

Code lives in `cli/src/exploration/`, including the shared exclusion list.

**S9.1 `retain map`** *Done when: the map of this repo reads in about 1–2k tokens and lists tree, stack, tests and entry points.*

1. Depth-limited file tree respecting `.gitignore`
2. Stack from manifest files (`package.json`, `requirements.txt`, `pyproject.toml`, `go.mod` and others)
3. Test location and runner
4. Entry points and main folders

**S9.2 Map cache** *Done when: a second plan reuses the cached map and refreshes only changed files.*

1. Store in `.retainer/repo-map.json` with the commit it was built at
2. Refresh from `git diff --name-only`

**S9.3 `retain search`** *Done when: a ticket's keywords return ranked files with a few matching lines each.*

1. Use ripgrep when installed; fall back to a Node scan
2. Rank files; return a few lines per file, never whole files

**S9.4 Shared exclusions** *Done when: map and search both skip lock files, dependencies, build output, coverage, generated files, snapshots and large data.*

**S9.5 Skill: exploration rules** *Done when: the skill reads at plan level, follows the soft budget, and searches per step when a step names no file.*

1. Plan-level reading; full files only when a step runs
2. One example per pattern
3. Soft budget of about 8 full files
4. Every step names files; otherwise a targeted search for that step

## Phase 4: Teaching and learning loop

Phase 4 ends when one concept goes from new to mastered through three reviewed applications, using every command and hook. A small test repo with three issues that share one concept reaches this gate in one sitting.

### E10 Server and browser handoff `Switch`

Code lives in `cli/src/server/`: `index.ts` for startup and port selection, `middleware/` for the Host and token checks, `routes/` for each route with its controller.

**S10.1 Port selection**\
*Done when: the server uses 4747, falls back to an OS-chosen port, and saves the port in the plan.*

1. Try `4747`; on conflict bind to port `0`
2. Save the port in `active-plan.json`

**S10.2 Plan and state endpoints** · Q14, Q17 *Done when: the page can save choices and read live step state through the server.*

1. Save endpoint (token required)
2. State endpoint for step states
3. Steps not yet started can change switch; only that field is saved, and Claude reads it as each step starts

**S10.3 30-minute wait**\
*Done when: the wait re-runs after each timeout and stops at 30 minutes total with the exact message from the spec.*

1. Script records the wait's start time and exits with `sent` or `timed_out`
2. Skill re-runs the wait on each tool timeout until the script reports 30 minutes
3. Before waiting, Claude says it is waiting for the browser
4. On stop: "Stopped waiting for your plan. When you're ready, click Send in the browser and run `/retain load`."

**S10.4 Server lifecycle** · Q15 *Done when: the server starts when needed and stops by the agreed rule.*

1. Start with `/retain plan`, `/retain load` or `/retain concepts`
2. Stop on abandon, plan completion, or 2 hours idle
3. Restart automatically when a command needs the page

### E11 Skill, commands and teaching `Braydin`

Braydin writes every instruction file in plugin/skills/retain/ and plugin/commands/; Claude reviews each draft, and the S15.4 eval set shows whether the instructions work.

**S11.1 SKILL.md structure**\
*Done when: core rules fit in the main file and details live in reference files loaded only when needed.*

1. Core: commands, flow, token rules, untrusted input, git safety
2. Reference files: step breakdown, hint ladder, review questions, mastered-step flow
3. Rule: never open or edit frontend files; data only through script commands

**S11.2 Agent steps**\
*Done when: Agent steps run like normal Claude Code with no teaching text and no credit.*

**S11.3 User steps**\
*Done when: a User step runs orientation, explanation, user-built work, hints and completion as specified.*

1. Orientation: 2–3 sentences on what earlier Agent steps changed nearby
2. Explanation: the concept, how to do this step, how it connects, how it is used at work; no code
3. The user builds everything: folders, files, wiring, code
4. Sub-steps from repo context when a step is large
5. Hint ladder: (1) restate the goal and point to where to look, (2) pseudocode, (3) code chunks, each explained
6. Hand to agent: Claude finishes, no credit · Q18
7. Encourage a commit at the end of the step

**S11.4 Teaching guardrails**\
*Done when: each guardrail has a test conversation showing the behavior.*

1. Never approve insecure or broken code to keep momentum
2. Reviewed means understood; "skip" or "idk" means later
3. Level-3 chunks always come with explanations

**S11.5 Mastered-step flow** · Q13 *Done when: at a mastered step Claude asks in the CLI how the user would apply the concept, does the step when the answer is sound, and otherwise corrects it with "what you missed" without removing mastery.*

**S11.6 `/retain replan`**\
*Done when: replan asks yes/no, keeps completed steps with credit, rebuilds the rest, and reopens the page.*

1. Confirmation prompt
2. Lock completed steps; re-read issue and repo; rebuild remaining steps
3. New steps get default switches; same wait flow

**S11.7 `/retain status`, `/retain abandon`, `/retain help`**\
*Done when: status shows step X of Y, concept and pending reviews; abandon drops the plan and keeps history; help is fixed text.*

**S11.8 `/retain review` and `/retain concepts`** · Q12, Q16 *Done when: `/retain review` asks queued review questions in the CLI, and `/retain concepts` opens the page at the concepts card with no plan needed.*

### E12 Hooks `Braydin`

Hook config and scripts live in `plugin/hooks/`; scripts call the `retain` CLI instead of reading data files themselves.

**S12.1 Session start hook**\
*Done when: with an active plan, the user sees one status line and Claude gets the plan state as labeled data; without one, nothing happens.*

1. Visible line: "Retainer: step 4 of 7 (User, API routing)"
2. Quiet context labeled as data
3. Fast, short timeout, silent on any failure

**S12.2 Issue-changed check** · Q26 *Done when: an edited issue produces a suggestion to run `/retain replan`.*

1. Compare the issue's last-updated time with the plan's
2. 2-second timeout; skip silently on failure

**S12.3 Per-turn commit check**\
*Done when: a commit made anywhere is noticed on the next message and starts the review flow.*

1. `git log` since the step started; shell only, no tokens unless a commit is found

**S12.4 Claude's own commits**\
*Done when: a commit Claude runs starts the review flow immediately.*

**S12.5 Optional step reminder**\
*Done when: a per-message reminder exists behind a setting, off by default.*

### E13 Learning loop `Switch`

**S13.1 Applied** · Q21 *Done when: tests passing or a qualifying commit marks the concept applied.*

1. When the user says the step is done, Claude runs the repo's test command from the repo map
2. Passing tests count, including any Claude chose to write; Claude never has to write tests
3. No tests: a commit that touches the step's files counts
4. Call `retain apply`

**S13.2 Review question generation**\
*Done when: questions are built from the step's own changed files, with secrets skipped and size capped.*

1. Only files the step touched
2. Skip `.env*`, `*.pem`, `*.key`, `credentials*`
3. Cap diff size

**S13.3 Review conversation**\
*Done when: Claude talks through wrong or partial answers and marks reviewed only once satisfied.*

**S13.4 Skipped reviews** · Q12 *Done when: skipping warns that the review won't count toward mastery, queues it, shows "Needs review" on the concept's card, and `/retain review` brings it back.*

**S13.5 Mastery**\
*Done when: the third reviewed distinct application marks the concept mastered, and it is never removed.*

**S13.6 Plan completion** · Q20 *Done when: finishing the last step marks the plan complete, moves it to `.retainer/history/`, and prints the concepts gained.*

## Phase 5: Hardening and release

Phase 5 ends when the final acceptance test passes on a clean machine. Security basics ship in Phase 2; this phase audits and tests them.

### E14 Security hardening `Switch`

**S14.1 Token**\
*Done when: a new token is made each session, required on every state-changing request, and never logged.*

**S14.2 Host and Origin checks**\
*Done when: requests with any Host or Origin other than localhost or 127.0.0.1 on the server's port are rejected.*

**S14.3 Path traversal and ID validation**\
*Done when: the server serves only its build folder, and every step ID and slug is validated before use.*

**S14.4 Safe process calls**\
*Done when: an audit finds every `git` and `gh` call uses `execFile` with argument arrays.*

**S14.5 Stored-injection limits**\
*Done when: slug pattern and length caps are enforced on write, and the session hook labels plan state as data.*

**S14.6 XSS** *Done when: a ticket title containing `</script>` and HTML renders as plain text.*

1. Lint rule against `dangerouslySetInnerHTML` (from S1.3)
2. Test the JSON injection escaping

**S14.7 Secrets filter** *Done when: tests prove secret files never reach review questions and `concepts.json` holds no code.*

**S14.8 Dependencies and network** *Done when: dependencies are pinned and vendored with no install scripts, the server and script use built-in Node only, and nothing calls the network beyond Claude Code.*

**S14.9 Security test suite** *Done when: one automated test exists for each attack above and all pass in CI.*

### E15 Testing and evaluation

**S15.1 Script test coverage** `Braydin` *Done when: every script command and principle has unit tests, and coverage is reported in CI.*

**S15.2 Web interaction tests** `Agent` *Done when: switch, Send, focus card open/close and search have component tests.*

**S15.3 Integration tests** `Switch` *Done when: plan → server → Send → wait returns is tested end to end without Claude.*

**S15.4 Skill eval set (start in Phase 3)** `Switch` *Done when: 5–10 real issues are planned and checked for: one concept per step, files named per step, committable steps, step count within cap.*

1. Collect issues from this repo and one other repo
2. Write the checks as a checklist
3. Re-run after every skill change

**S15.5 Exploration validation** `Switch` *Done when: full and budgeted exploration produce roughly the same steps on the eval set.*

**S15.6 Cost validation** `Switch` *Done when: measured tokens per plan are recorded and compared with the estimates (about 10–20k input, 2–3k output).*

**S15.7 Windows check** `Braydin` · Q6 *Done when: install, plan, Send and commit detection work on Windows.*

### E16 Release and final acceptance

**S16.1 Documentation** `Agent`\
*Done when: the README has every section below, in this order, and its project structure map matches the repo.*

1. Table of contents linking every section
2. Introduction
   - What Retainer is, in two or three sentences
   - Why it exists: using AI on real work without losing your own skills
   - How it works: plan an issue → choose User or Agent per step → learn on User steps → review → mastery
   - What it tracks for you: importance ratings per step, and concepts applied, reviewed and mastered, per concept and per repo
   - A screenshot or short GIF of the steps page and the concepts card
3. Install
4. Commands
5. Project structure (the folder map)
6. Where data lives, privacy, and how to delete it
7. How to remove the plugin

Metrics shown in the README come only from what the plugin actually records (the user's own counts), never invented statistics about learning gains.

Also at release:

- `.github/CONTRIBUTING.md`: how to propose concepts for the catalog (with the granularity rule), how to run tests, and the pull request checklist
- `CHANGELOG.md` at the root: what changed in each version

* `.github/SECURITY.md`: add a "Supported versions" section (only the latest release)

**S16.2 Packaging and distribution** · Q1 *Done when: someone else can install the plugin by following the README.*

**S16.3 Versioning and upgrade test** `Braydin` *Done when: the release uses semantic versioning and an upgrade from the previous version migrates data with no loss.*

**S16.4 Final acceptance test** `Braydin` *Done when: every item below passes on a clean machine, on a real issue in a repo other than this one.*

Prepare first: a small test repo with three issues that share one concept, so mastery can be reached in one session.

- [ ] Plugin installs from the release by following the README
- [ ] `/retain help` lists all commands
- [ ] `/retain plan <issue>` opens the page with the real plan
- [ ] Ratings, labels and default switches match the thresholds; mastered steps show no rating
- [ ] Cards, connectors, tilt, count-up, switch and Send morph all work; reduced motion turns effects off
- [ ] Send continues the session; Agent steps run with no teaching
- [ ] A User step gives orientation, explanation and all three hint levels on request
- [ ] A commit triggers a review question; "later" queues it as Needs review; answering it later marks reviewed
- [ ] The concept appears in the concepts card with its repo and task; Repositories view and search work
- [ ] Three reviewed applications mark a concept mastered; its next step shows the diamond, and Claude asks how the user would apply it
- [ ] `/retain replan` keeps completed steps; `/retain abandon` keeps history
- [ ] Restarting Claude Code shows the status line
- [ ] No Send for 30 minutes gives the stop message; `/retain load` resumes
- [ ] A request with a foreign Host header is rejected
- [ ] `git status` shows no `.retainer/` files
- [ ] A plan's measured token cost is within the estimate

## Decisions

All 28 open questions are decided; stories cite them as Q#.

| # | Question | Decision | Stories |
| --- | --- | --- | --- |
| Q1 | Distribution | Braydin's own GitHub repo doubles as the plugin marketplace; local install during development | S16.2 |
| Q2 | Script and server language | TypeScript, compiled; ship only the JavaScript output | S1.3, S5.7 |
| Q3 | Minimum Node version | Node 22 LTS or newer | S1.2 |
| Q4 | Test framework | Vitest for both `cli/` and `web/` (dev-only, never shipped) | S1.4 |
| Q5 | Visibility and license | Public repo, MIT license | S1.1 |
| Q6 | CI operating systems | Linux, macOS and Windows on every pull request | S1.5, S6.9, S15.7 |
| Q7 | Validation on read | Hand-written validators; tests run them on the same fixtures the types check, to catch drift | S6.2 |
| Q8 | Categories | Frontend, backend, testing, devops, data, AI/ML, security, tooling | S4.2, S5.4, S7.1 |
| Q9 | Rubric scale | Whole numbers 0–10, weighted average | S5.4, S7.2 |
| Q10 | Centrality | Core +0.5, supporting 0, incidental −1.0 | S7.3 |
| Q11 | Lines-of-code estimate | Claude estimates per step; the script rounds to \~10, \~25, \~50, \~100; hidden when Claude is unsure | S8.2 |
| Q12 | Skipped reviews | Skipping warns that it won't count toward mastery and queues the review; the concept shows a "Needs review" tag on the concepts card; `/retain review` asks queued questions in the CLI | S4.3, S11.8, S13.4 |
| Q13 | Mastered steps | No text box on the page. At a mastered step Claude asks in the CLI how the user would apply the concept; a sound answer means the agent does the step | S11.5 |
| Q14 | Live page updates | The page asks the server for step state about every 3 seconds while open | S3.9, S10.2 |
| Q15 | Server lifecycle | Runs while a plan is active; stops on abandon, completion or 2 hours idle; restarts on demand | S10.4 |
| Q16 | Concepts without a plan | `/retain concepts` opens the page at the concepts card | S11.8 |
| Q17 | Switches after Send | Steps not yet started can flip; only the switch field is saved and Claude reads it as each step starts; no re-planning | S3.9, S10.2 |
| Q18 | Hand to agent | The user says so in the CLI | S11.3 |
| Q19 | Git branches | The plan records its branch; status and the session hook warn on a mismatch | S2.1 |
| Q20 | Plan completion | Marked complete, moved to `.retainer/history/`, concepts gained printed | S13.6 |
| Q21 | "Tests pass" | Claude runs the repo's test command when the user says the step is done; passing tests count, including any Claude chose to write; Claude is never required to write tests; with no tests, the commit counts | S13.1 |
| Q22 | User switch color | Electric blue | S3.1 |
| Q23 | Send morph end icon | The Claude mark if Anthropic's brand guidelines allow; otherwise an original icon | S3.7 |
| Q24 | Theme | Dark only | S3.1 |
| Q25 | `gh` missing or signed out | Check `gh auth status`; print how to fix it and stop | S5.6 |
| Q26 | Issue-changed check | 2-second timeout at session start, skipped silently on failure | S12.2 |
| Q27 | Skeleton ownership | Braydin writes the skeleton script and server with the final structure (one router, one storage module) from day one; E6 hardens the same code. No throwaway skeleton | S5.3, S5.5 |
| Q28 | Deleting history | The README documents where data lives and how to delete it | S16.1 |

## Plan review

A full pass over this plan against the spec found 12 flaws; 8 are fixed in the stories above and 4 remain as risks to watch.

### Fixed in the plan

| Flaw | Fix |
| --- | --- |
| Building the frontend first could mean rework when the data shape changes | E2 data contract comes before any UI, and the page reads only through the S2.4 adapter |
| Platform unknowns (hooks, blocking wait, plugin layout) could change the frontend's Send flow | S5.1 spike runs during Phase 1, not after it |
| The skeleton server would accept writes with no protection until Phase 5 | S5.5 binds to 127.0.0.1, requires the token and checks the Host header from day one |
| Skill behavior had no checks until Phase 5 | S15.4 eval set starts in Phase 3 |
| Editing the plugin while it runs could break the session Braydin is building with | S5.2 dev workflow: always install a built copy, never edit the running one |
| Mastery needs three applications, which could stall the Phase 4 gate and the final test | A prepared test repo with three issues sharing one concept |
| The matching pipeline's repo-history signal depends on stable repo identity | S8.1 notes its dependency on S6.8 |
| Open questions that shape the frontend were not all flagged as early | All open questions are decided in the Decisions section |

### Risks to watch

- **The skeleton writes `concepts.json` before the safeguards exist.** Data from early dogfooding could be messy. Mitigation: the seed catalog uses the final slug format, and S6.6 migrations can clean it up.
- **Hand-building E6 slows the path to a polished plugin.** That is the point, but expect Phase 3 to take the longest. E7–E9 can run alongside it as `Switch` work.
- **Hook and timeout behavior depends on Claude Code.** If S5.1 shows a limit the spec didn't expect, update the spec before Phase 3, not during it.
- **Cost and timing estimates are unvalidated.** S15.6 measures them; revisit the exploration budget if real plans run well over 20k input tokens.

### Coverage check

Every section of the spec maps to at least one story: concept lifecycle (E13), concept system and matching (E7, E8), step breakdown and exploration (E9, E11), learning flow and guardrails (E11, E13), steps page and concepts card (E3, E4), commands (E5, E11), architecture (E1, E5), data storage (E2, E6), data flows (E5, E10), hooks (E12), engineering principles (E6), security (E5, E14), token rules (E9, E11, E15) and scope (all phases).
