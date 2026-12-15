# Retainer design spec

Dec 14, 2026 · @Braydin Gadouas

## Overview

Retainer is a Claude Code plugin that turns a real ticket into a step-by-step plan, lets the user choose which steps to do themselves, and teaches the concepts behind those steps. It keeps a running record of every concept the user has applied, reviewed and mastered across all their repos.

**Principles**

- **Teach, don't test.** The goal is understanding. When a user is stuck, Claude gives more help, never a failing grade.
- **Real work, not toy problems.** Every concept is learned on an actual ticket in an actual repo.
- **The user decides what to learn.** Each step has a User/Agent switch. Skipping a low-value concept is a correct choice, not a failure.
- **Lightweight.** JSON files for storage, a tiny local server, a prebuilt frontend. No database, no accounts.
- **Spend tokens only on teaching.** Agent steps run like normal Claude Code. The frontend never passes through Claude.

**Sources in v1:** GitHub issues (through `gh`). Jira and other trackers come through MCP connectors the user already has.

## Concept lifecycle

A concept moves through four states. Only User steps move it forward; Agent steps never give credit.

| State | How it is reached | Where it shows |
| --- | --- | --- |
| New | The concept appears on a step and the user has never applied it | "(new)" pill on the step card |
| Applied | The user completes a User step: the step's tests pass **or** the user commits | Concept appears in the concepts card |
| Reviewed | The user answers a review question about that application, and Claude is satisfied they understand it | Counts toward mastery |
| Mastered | Reviewed on **3 distinct applications** | Diamond icon; glossy card |

- **Distinct application** = a different step. Two different tasks in the same repo count separately.
- Mastery progress (for example 2/3) shows in the concepts card, not on the step cards.
- Getting the code through hint level 3 (chunks from Claude) still counts as applied. The review question is the real check.
- "Hand to agent" mid-step gives no credit.
- Mastery is never taken away.

## Concept system and scoring

Concepts come from a seed catalog plus AI-proposed additions, and each step's rating is computed by the script from fixed rubric scores, clamped to 0.0–10.0.

### Catalog

- **Seed list** of 310 concepts (256 core, 54 lower-importance), kept in docs/concept-catalog.md and shipped as catalog/seed.json. The plugin uses this full catalog from the first working version. Each entry: slug ID, name, aliases, description, category tag (frontend, backend, testing, devops, data, AI/ML, security, tooling) and the four rubric scores. Example: `api-routing` with aliases "REST routes", "route handlers", category backend.
- The seed list must cover **frontend fundamentals** (responsive layout, semantic HTML, accessibility, image optimization, static site structure), not only backend topics.
- **No near-duplicates.** Each entry is clearly distinct from its neighbors ("React hooks" and "useEffect" cannot both exist).
- **Granularity rule:** a concept is a specific skill you would plausibly use in 3+ different tasks within a year. "Responsive layout with flexbox/grid" passes; "the gap property" is too narrow; "frontend" is too broad. The step's overall theme is never a concept.
- **Base scores** are set when the list is written: AI drafts them, Braydin reviews them.
- **Description:** every concept has a plain-English description of the general idea, not tied to any repo, written for someone new to it. Seed concepts ship with a reviewed description written up front (agent drafts, Braydin reviews); concepts created during matching get one generated the first time they are taught, then cached.
- **New concepts** are created only when nothing in the full catalog matches, and stored with `"source": "generated"`.
- **Later:** generated concepts that appear often are promoted into the seed list. Each concept records how often it is matched (timesMatched), and retain usage lists the most, least and never-matched concepts so the catalog can be pruned.

### Matching pipeline

Matching runs per step, not per repo, inside the single `/retain plan` command: Claude writes the steps, the script filters candidates for each one, and Claude chooses.

1. **Claude drafts the steps:** title, one-line description and the files each step will probably touch. No concepts yet.
2. **`retain candidates`:** the script scores the catalog against each step and returns a short list per step (about 10–15). Plain code, no tokens.
3. **Claude picks one concept per step** from its list. If nothing fits, it proposes one; the script checks the full catalog for it before creating a new concept.
4. **Claude supplies centrality** for each step, plus rubric scores only for brand-new concepts.
5. **`retain finalize`:** the script computes ratings, sets default switches, writes `active-plan.json` and opens the browser.

**Candidate signals, strongest first**

| Rank | Signal | Role |
| --- | --- | --- |
| 1 | Words in the step's title and description | Main filter |
| 2 | File paths the step touches | Main filter |
| 3 | Words in the ticket | Boost |
| 4 | Concepts already applied in this repo | Small boost |
| 5 | Repo categories (languages, frameworks) | Tiebreaker only |

- **Nothing is excluded by repo category.** A backend step in a frontend-only repo still surfaces backend concepts through its own words and paths. Full-stack repos work the same way.
- **Weak matches widen the list:** if a step's best candidates score poorly, the script returns about 40 for that step.
- **One call for all steps:** `retain candidates` takes every step at once. Never one call per step, which would add a model round trip each time.
- **Step cap:** past about 12 steps, Claude suggests splitting the ticket or grouping steps into phases.

**Timing and cost** (rough estimates)

- Total ≈ fixed overhead (issue read and repo exploration, about 15–45 s) + about 1.5 s per step: roughly 25–50 s at 5 steps, 45–75 s at 20.
- The two-pass design adds about 2–5 s over a single pass, almost all from one extra model round trip.
- Candidate tokens: roughly 2k at 7 steps, 5k at 20. Seed list size does not affect per-plan cost.

### Base score (fixed per concept)

Scored once when the concept enters the catalog: each criterion is a whole number 0–10, and the base is their weighted average, stored and clamped to 0–10.

| Criterion | Weight | Question |
| --- | --- | --- |
| Transferability | 35% | Does it apply beyond this repo? |
| Durability | 15% | Will it still matter in 5 years? |
| Debugging value | 30% | Does knowing it help fix things when they break? |
| Inverse AI-replaceability | 20% | Is it more than boilerplate the AI will always write? |

Durability has the lightest weight because most concepts last, so it does little to tell an important concept from a trivial one. Debugging value and transferability separate them best.

### Step rating

```latex
\text{rating} = \operatorname{clamp}(\text{base} + \text{centrality} + \text{progress},\ 0.0,\ 10.0)
```

- **Centrality** (−1.0 to +0.5): three levels: core +0.5, supporting 0, incidental −1.0. The only per-task part.
- **Progress nudge** (+0.3 max): only when the concept is started (1/3 or 2/3) but not mastered.
- **No bonus for being new.** The "(new)" pill already draws attention.
- Rounded to one decimal, shown like 6.2/10.
- The script does the math. Claude only supplies sub-scores.
- **Mastered concepts get no rating** on the step card.

### Thresholds

| Range | Label | Color | Default switch |
| --- | --- | --- | --- |
| 0.0–2.9 | Skippable | Orange | Agent |
| 3.0–4.9 | Optional | White (gray-bordered pill) | Agent |
| 5.0–6.9 | Useful | Yellow | User |
| 7.0–8.4 | Recommended | Green | User |
| 8.5–10.0 | Essential | Deep green, bold | User |

There is no beginner/intermediate setting. The rating replaces it.

## Step breakdown

One step = one concept + one committable result, so step, concept and commit boundaries always line up.

### Rules

1. **One main concept per step.** If two concepts are both strong (each would score 5.0+ and both are core to the step, not supporting or incidental), split the step. If the second is minor, keep one step and show the stronger concept.
2. **Every step ends in a working, committable state.** The app runs and existing tests pass. Never split in a way that leaves the repo broken halfway, even to separate concepts.
3. **Ordered by dependency.** Each step relies only on earlier steps, usually data → logic → API → UI → polish. Orientation in a User step explains what earlier Agent steps set up.
4. **Size target: about 10–60 lines**, 15–45 minutes for a user. Over \~80 estimated lines → split. Under \~5 lines with no meaningful concept → fold into a neighboring step.
5. **Grounded in the repo.** Steps name real files and follow existing patterns, never generic advice.
6. **4–10 steps typical**, with the \~12-step cap from the matching pipeline.

### Tests

- No test requirement by default. A User step is applied when existing tests pass or, if none apply, when the user commits.
- When the ticket calls for tests, **testing is its own step** with its own concept (for example API testing).
- Cards show **one concept only**. No secondary concepts in v1.

### Example

Ticket: "Add a profile page where users can upload an avatar."

| # | Step | Concept |
| --- | --- | --- |
| 1 | Add an `avatarUrl` field to the User model + migration | Database migrations |
| 2 | Create `POST /users/:id/avatar` to accept the upload | File uploads (multipart) |
| 3 | Resize and store the image | Image processing and storage |
| 4 | Build the profile page component | Component composition |
| 5 | Upload form with preview and error states | Async form handling |
| 6 | Make the page work on mobile | Responsive layout |

Each row can be committed on its own, has one clear concept, and depends only on the rows above it.

### Repo exploration

Planning reads only the repo's structure, conventions and step locations; full files are read when each step runs, cutting exploration from about 5–40k to about 4–12k tokens.

1. **Plan-level vs step-level reading.** Planning needs where things live, the patterns in use, and what each step touches. The full files a step works on are read when that step executes, and only if it runs.
2. **`retain map`.** The script builds a compact repo map with no tokens: a depth-limited file tree respecting `.gitignore`, frameworks and key dependencies from manifest files, test location and runner, entry points and main folders. About 1–2k tokens to read. Cached in `.retainer/repo-map.json` and refreshed only for files changed since the last map (`git diff --name-only`).
3. **`retain search`.** The script runs ripgrep with the ticket's keywords and returns a ranked list of files with a few matching lines each, never whole files. Claude opens only the top few.
4. **One example per pattern.** Read one existing route file to learn the convention, not all of them.
5. **Soft reading budget:** at most about 8 files read in full during planning; for large files, only the relevant functions. Claude may exceed it when the ticket genuinely spans more of the codebase.
6. **Script-enforced exclusions:** lock files, `node_modules`, `dist`/`build`, coverage, generated or minified files, snapshots and large data files never appear as options.

**Accuracy safeguards**

- Every step must name concrete files. A step without a location triggers a targeted search for that step only.
- Steps can still be broken into sub-steps during execution using fresh repo context, and `/retain replan` remains available.
- **Validation:** plan 5–10 real issues with full exploration and with the budget. If the steps come out roughly the same, the limits are safe.

Expected plan cost: about 10–20k input tokens in most repos, about 2–3k output.

## Learning flow

The user writes everything in a User step, Claude writes everything in an Agent step, and help escalates from hints to explained code chunks rather than Claude taking over.

### User/Agent switch

- Every step card has a switch. Its default comes from the rating: 5.0 and above starts on User, below 5.0 starts on Agent. The user can flip any of them.
- **Agent steps** run like normal Claude Code: no teaching, no insights, no credit.
- **User steps** are where all teaching happens.

### Inside a User step

1. **Orientation:** 2–3 sentences on anything Agent steps changed nearby ("I added the model in step 2; your route will call it").
2. **Explanation:** what the concept is, how to do this step precisely, how it connects to the rest, and how it is used in everyday work. No code from Claude.
3. **The user builds all of it:** folders, files, wiring and code. Project structure is part of the learning.
4. Claude may break the step into smaller sub-steps using repo context and walks the user through them.
5. **Done** when the repo's tests pass (including any Claude chose to write; never required) or the user commits. Claude encourages a commit at the end of the step.

### Hint ladder (when stuck)

1. Restate the concept and the goal, and point to where to look ("the router is in `src/routes/`")
2. Show the shape of the solution (pseudocode)
3. Give the code in **chunks**, each with a plain explanation of what it does and why, for the user to type or copy

Level 3 still counts as applied. **Hand to agent** stays available for when the user is out of time; it gives no credit.

### Review questions

- Triggered by a commit. Asked **in the CLI**.
- Built from the user's own commit: only the files that step touched, not the whole diff. Example: "Why did you put `/users/:id` after `/users/me`?"
- The user can answer now or choose **later**, which warns that it won't count toward mastery until answered and queues it as Needs review.
- No grading labels. If the answer is wrong or partial, Claude talks it through. Claude marks the concept **reviewed** only once it believes the user understands.

### Mastered concepts

- The step card shows a diamond and the concept, with no rating.
- When Claude reaches the step, it asks in the CLI how the user would apply the concept here.
- If the approach is sound, the agent does the step. If not, Claude explains the issues and corrects the approach.
- A miss shows a small "what you missed" note. Mastery is not removed.

### Teaching guardrails

1. **Never approve bad code to keep momentum.** Insecure or broken code (SQL built by string concatenation, a missing auth check) is flagged even mid-lesson.
2. **Reviewed means understood.** "Skip" or "idk" means **later**, never reviewed.
3. **Light check for gaming.** A commit counts toward applied only if it touches files the step was about.
4. **Level 3 chunks always come with explanations.** Never a plain code dump.

## Steps page UI

The steps page is a dark, grainy canvas of floating dark cards linked as a flow diagram, with a Concepts button top right and a Send button bottom right.

### Layout

- Cards are placed freely, not in a grid: 2–3 per row depending on card size, with slight offsets.
- Offsets are **seeded by step ID** so the layout is stable across reloads.
- Cards are connected in order by curved SVG paths on a layer behind them, redrawn on resize.
- Card width follows the title and concept length. Titles and concepts aim for one line and may use two.
- Cards beyond the first screen are revealed on scroll.

### Card anatomy

| Position | Content |
| --- | --- |
| Top left | "X of Y" |
| Left, under it | Step title, then concept with its category tag (frontend, backend and so on), so steps in an area the user doesn't want to learn are easy to spot and skip |
| Top right | "(new)" pill, diamond (mastered), or nothing (in progress) |
| Right | Rating, big and bold (e.g. 6.2/10), with the threshold word under it in its color |
| Under both | Description, visually tied to the title block; truncates with "…more" |
| Bottom left | "\~X lines of code" (Claude's estimate rounded to \~10, \~25, \~50 or \~100; hidden when unsure) |
| Bottom right | User/Agent switch: User on the left, Agent on the right |

- Consistent padding between the title/concept block and the rating.
- Mastered steps: glossy card, diamond, no rating.
- Completed steps: card tints muted green with a soft green edge glow.
- One **Send plan to Claude** button for the whole page (no per-card save).

### Colors

- Background: dark gradient with grain (SVG `feTurbulence` or a tiled noise PNG at about 5% opacity).
- Cards: dark, with a faint border. The page is dark theme only.
- **Agent:** space purple, around `#7C5CFF`, with a faint glow.
- **User:** electric blue. Orange is reserved for "Skippable".
- Rating colors follow the threshold table.

### Motion

| Effect | Behavior |
| --- | --- |
| Float | Slow, subtle up-and-down loop on every card |
| Hover tilt | Card tilts toward the cursor, max about 6°, with a light glare following the mouse; eases back on leave |
| Reveal | Staggered fade-and-rise on load; cards below the fold reveal on scroll |
| Rating count-up | Number counts from 0.0 to its value with ease-out when revealed; label fades in at the end |
| Switch | The current mode's name is shown on the switch; when toggled, the thumb slides, the name swaps, and the color flows across the switch from one mode's color to the other |
| Send button | Shrinks toward its bottom-left corner into a dot, rolls to the bottom-right corner, morphs into the end icon |
| Completion | Card fades to muted green |

- Don't load everything at once.
- **Reduced motion:** respect `prefers-reduced-motion`; no tilt or float, quick fades only. No tilt on touch screens.
- **Logo:** the Claude logo is Anthropic's trademark. Check Anthropic's brand guidelines before publishing, or use an original icon for the morph's end shape.

## Concepts focus card

The Concepts button opens a large focus card over the steps page that lists every concept the user has applied; it is not a separate page.

- A concept appears only after it is **applied**.
- **Opening:** the card grows out of the Concepts button and shrinks back into it on close.
- **Closing:** X at the top right, a click outside the card, or Esc.
- **Background:** the steps page dims and blurs slightly and does not scroll while the card is open.
- **Size:** about 80% of the screen, max about 900 px wide. The card scrolls internally.
- **Accessibility:** keyboard focus stays inside the card while open and returns to the Concepts button on close.
- **View switch** at the top: **Concepts | Repositories**. Default is Concepts.
- **One search bar and filter row** at the top: search matches titles and aliases; filters by category (frontend, backend, testing, devops, data, AI/ML, security, tooling). Applies to whichever view is active.
- Default sort: most recently applied first.
- Same visual language and motion as the steps page. Mastered concepts use the glossy card style.

### Concepts view

Every concept the user has applied, one collapsible card each.

| State | Shows |
| --- | --- |
| Collapsed | Title, category, mastery progress (diamond + X/3) on the side, chevron |
| Expanded | Plain-English description of the general concept, then a collapsed list of repositories where it was applied |
| Repository opened | Titles of the tasks in that repo where the concept was applied |

Review questions the user chose to answer **later** show a "Needs review" tag on their concept's card and are asked again with /retain review.

### Repositories view

Every repository where the user has applied a concept with the plugin, one dropdown each.

| State | Shows |
| --- | --- |
| Collapsed | Repo name, number of concepts applied, chevron |
| Expanded | That repo's concepts, using the same row as the Concepts view (title, category, progress, chevron) |
| Concept opened | Its plain-English description and the task titles in this repo only |

Search and filters narrow the concepts inside every repo at once. Repos with no matches hide; repos with matches open automatically while searching.

## Commands

Eight slash commands cover the whole workflow.

| Command | What it does |
| --- | --- |
| `/retain plan <issue>` | Break down an issue, open the browser, wait for the user's plan |
| `/retain load` | Load a plan sent from the browser (backup if the wait timed out) |
| `/retain replan` | Rebuild the remaining steps from the updated issue and repo; completed steps stay. Asks yes/no first |
| `/retain status` | Show step X of Y, current concept, pending reviews |
| `/retain review` | Ask queued review questions in the CLI |
| `/retain concepts` | Open the page at the concepts card, no plan needed |
| `/retain abandon` | Drop the active plan cleanly; concept history stays |
| `/retain help` | List these commands with one-line descriptions (fixed text) |

**Script subcommands** (called by Claude, never typed by the user), for example:

- `retain map` builds or refreshes the cached repo map
- `retain search` returns ranked files with matching lines for the ticket's keywords
- `retain candidates` returns each step's candidate concepts during planning (all steps in one call)
- `retain finalize` computes ratings, sets default switches and writes the plan
- `retain wait` blocks until the plan is sent from the browser, stopping at 30 minutes total
- `retain status` reports the active plan's state, for hooks and `/retain status`
- `retain describe <id>` stores a concept's description the first time it is taught
- `retain apply <concept>` marks a concept applied for the current step
- `retain review <concept>` marks it reviewed
- `retain complete <step>` marks a step complete

**Replan rules:** completed steps are locked with their credit. Claude re-reads the issue and the current repo, rebuilds only the remaining steps, and reopens the browser with the same wait flow. New steps get default switches.

## Architecture and stack

The plugin is a skill, slash commands, hooks, one Node script and a prebuilt React frontend; nothing needs installing or building on the user's machine.

| Part | Choice | Notes |
| --- | --- | --- |
| Plugin pieces | Manifest, skill (SKILL.md + reference files), slash commands, hooks | Written by Braydin; instructions load only when a plan is active |
| Language | TypeScript, compiled; only the JavaScript output ships | Node 22 LTS or newer |
| Shared types | `shared/` package | Types and constants imported by both the script and the web app |
| Frontend | React + Motion, built with Vite | Shipped as static files; layout and exit animations, components, state |
| Send morph | GSAP MorphSVG | Used only for the dot-to-icon morph |
| Connectors | Hand-rolled SVG layer | Not React Flow |
| Server and script | Node, built-in `http` only | No Express; serves page, receives plan, runs the wait, does all JSON writes |
| Tests | Vitest in every package | Dev-only, never shipped |
| CI | GitHub Actions | Linux, macOS and Windows on every pull request |
| Libraries | Vendored in the plugin folder | Works offline; no CDN |
| Issue source | `gh` CLI, signed-in check first; MCP connectors for Jira and others | No custom integrations |
| Distribution | Public GitHub repo, MIT license, doubling as the plugin marketplace | Local install of a built copy during development |

- The script checks that Node is installed and prints a clear message if not.
- The frontend is built once by Braydin. Users only get the output.
- **Dev workflow:** install a built copy of the plugin and reinstall after changes; never edit the copy that is running.
- **README:** table of contents; an introduction covering what Retainer is, why it exists, how it works and what it tracks, with a screenshot or GIF; install; commands; the project structure map; where data lives, privacy and deletion; removal. Metrics come only from what the plugin records.

### Folder layout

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

- The map lives in the README under "Project structure" and is updated in the same pull request as any folder change.
- **Request flow:** middleware (Host and token checks) → route with its controller in `server/routes/` → service (`storage/`, `scoring/` and so on) → response. Commands in `cli/src/commands/` are the CLI's controllers and call the same services, so every engineering principle is built once, in `storage/`.
- Controllers stay inside route and command files; a separate `server/controllers/` folder is added only if the routes grow.

## Data storage and formats

All data is JSON in two places: one global file for learning history and one plan file per repo, and only the script writes to them.

| File | Scope | Holds |
| --- | --- | --- |
| `~/.retainer/concepts.json` | Global, across all repos | Catalog entries, cached explanations, base scores, every application (repo, task, step), review state, mastery count |
| `.retainer/active-plan.json` | Per repo | Steps, concept slugs, ratings, switch positions, completion state, server port, git branch, issue "last updated" time |

- `"version": 1` at the top of each file, so the script can migrate old formats.
- **Single writer:** only the script writes. Claude calls script subcommands and never edits JSON directly.
- **Atomic writes:** write to a temp file, then rename, so a crash never leaves half-written JSON.
- **Compact plan JSON:** IDs, titles, concept slugs, scores and short descriptions. No extra prose.
- `.retainer/` is added to `.git/info/exclude` automatically, so plan files never reach a shared repo.
- **One active plan per repo.**
- **Finished plans** move to `.retainer/history/` and the CLI prints the concepts gained.
- **Branch:** the plan records its git branch; status and the session hook warn on a mismatch.
- **Deleting history:** the README documents where data lives and how to delete it.

## Data flows

One plan runs from issue to mastery in a single loop: Claude plans, the user chooses, then each step either runs quietly or teaches.

Each step loops back until the plan is done; only User steps earn credit:

```text
/retain plan (issue and repo read)
  → Plan JSON written (script scores each step)
  → Steps page opens (Claude waits, max 30 min)
  → User clicks Send (switch choices saved)
  → Claude takes next step ─┬─ Agent → Agent step (Claude builds it, no credit) → next step
                            └─ User  → User step (user builds, hints if stuck)
                                         → Tests pass or commit (concept marked applied)
                                         → Review question in CLI (answer now or later)
                                         → Reviewed (3 reviews = mastered)
```

Agent steps loop straight back to the next step; User steps continue to applied, review and, after three reviewed applications, mastery.

### Plan and wait

1. `/retain plan <issue>`: Claude reads the issue and repo and runs the matching pipeline (see Concept system); the script computes ratings and writes `active-plan.json`.
2. The server starts on `127.0.0.1`, opens the page, and Claude runs a blocking wait. Before waiting, Claude says: "Waiting for you to send the plan from the browser…"
3. On timeout the wait re-runs. The script stops it at **30 minutes total**, tracked by timestamp, and Claude says: "Stopped waiting for your plan. When you're ready, click Send in the browser and run `/retain load`."
4. The page stays open, so switch choices are not lost.

### Browser to Claude

- Send posts the plan, with the URL token, to the server, which saves it. The blocking wait returns the plan and Claude starts step 1.
- The page only displays data the server injects from the JSON. Claude never touches the frontend. While a plan is active, the page asks the server for step state about every 3 seconds, and steps not yet started can still change switch; Claude reads the switch as each step starts, with no re-planning. The server stops on abandon, plan completion or 2 hours idle, and restarts on demand.

### Step to mastery

1. User step done (tests pass or commit) → `retain apply <concept>`.
2. Commit detected (per-turn `git log` check, or Claude's own commit) → review question in the CLI, now or later.
3. Claude satisfied → `retain review <concept>`. Third reviewed application → mastered.

### Resume and replan

- New session → the session start hook prints the status line and restores plan state for Claude.
- Issue edited since planning → the hook suggests `/retain replan`.

## Hooks

Hooks run in the CLI and do nothing unless an active plan exists.

| Hook | When | What it does |
| --- | --- | --- |
| Session start | A Claude Code session opens | If a plan is active: prints a visible line ("Retainer: step 4 of 7, User, API routing") **and** passes plan state to Claude quietly. Also checks, with a 2-second timeout that skips silently on failure, whether the issue changed since planning and suggests `/retain replan` |
| Per-turn commit check | Each user message | Checks `git log` for new commits since the step began; a new commit triggers the review question. Shell only, no tokens unless a commit is found |
| Claude's own commits | Claude runs `git commit` | Same trigger as above |
| Per-message step reminder (optional) | Each user message | One line of current step state. Try without it first |

A **turn** is one round: the user sends a message, Claude works and replies. Exact hook output format is confirmed by the platform spike. Hook scripts live in plugin/hooks/ and call the retain CLI instead of reading data files directly.

## Engineering principles

Braydin builds everything in this section by hand, for practice, along with the plugin's manifest, skill, commands and hooks; Claude may explain and review but does not write them. The skeleton script starts with its final structure (one command router, one storage module), so each principle upgrades that code in place and nothing is thrown away.

1. **The script is the only gateway.** A small CLI with JSON in and JSON out. Hooks, server and skill all go through it. It is the most heavily unit-tested module, especially the scoring math. Every command has help text, documented exit codes, actionable errors and a --debug flag.
2. **Validate on read, not just on write.** Validators are hand-written; a file that fails validation is backed up and reported, never crashes the plugin. Tests run the validators on the shared fixtures to catch drift from the TypeScript types.
3. **Back up the history.** A rolling `concepts.json.bak` is written before every write.
4. **File locking.** A lock file with a stale timeout, so two sessions in two repos cannot write `concepts.json` at the same moment.
5. **Idempotent commands.** Applications are keyed by (repo, task, step, concept); running `retain apply` twice never counts twice.
6. **Stable repo identity.** Repos are identified by normalized git remote URL, falling back to folder path, so renames and moves don't create duplicates.
7. **Hooks never break Claude Code.** Fast, short timeouts, silent failure: a corrupt plan file means no status line, not a broken session.
8. **Cross-platform from the start.** Windows paths, home directories, and opening the browser (`open` / `start` / `xdg-open`).
9. **Lean SKILL.md.** Core rules in the main file; details (hint ladder wording, review question guidelines) in reference files loaded only when needed.

## Security and safety

All outside text is treated as data, and the local server accepts only authenticated requests from localhost.

- **Server binds to `127.0.0.1` only.** Nothing else on the network can reach it.
- **Random token in the URL** (`localhost:4747/?t=…`), required on every request that changes state. Regenerated each session, never logged.
- **Host and Origin checks:** reject any request whose `Host` or `Origin` is not `localhost` / `127.0.0.1` on the server's port. Blocks DNS rebinding.
- **Port:** try `4747` first; if taken, bind to port `0` and let the OS choose. Save the port in the plan file.
- **All outside text is data, never instructions:** tickets, issue comments, READMEs, code comments, MCP results and commit diffs.
- **Stored-injection limits:** slugs must match `^[a-z0-9-]{2,48}$`; titles and descriptions are length-capped; the session hook passes plan state labeled as data.
- **XSS:** rely on React's text escaping, never `dangerouslySetInnerHTML`. Injected JSON goes in `<script type="application/json">` with `<` escaped as `<`.
- **Command injection:** `git` and `gh` are called with argument arrays (`execFile`), never shell strings.
- **Path traversal:** the server serves only its build folder; the script never builds file paths from AI- or user-supplied strings; step IDs and slugs are validated.
- **Secrets:** review questions skip `.env*`, `*.pem`, `*.key` and `credentials*`. `concepts.json` stores metadata only, never code.
- **Git safety:** Claude commits only when asked; never pushes, forces or rewrites history. Claude Code's permission prompts always apply; the skill never asks the user to auto-approve.
- **Dependencies:** pinned and vendored, no install scripts; the server and script use built-in Node only.
- **No extra network calls:** nothing beyond what Claude Code already does. No telemetry, no sync.
- **Grounded steps:** Claude builds steps from the actual repo (existing files, patterns, test locations), not only the ticket.
- Plan files are excluded from git (see Data storage).

## Token budget rules

Tokens are spent only on planning and on teaching User steps; everything else costs nothing.

- **The frontend never passes through Claude.** The skill states: never open or edit frontend files; only use script subcommands for data.
- **Agent steps run like normal Claude Code.** No teaching text, insights or hints.
- **Concept explanations are generated once** and cached.
- **Concept matching** uses a per-step candidate list of about 10–15 concepts filtered by the script, never the full concepts file.
- **Review questions** use only the files the step touched.
- **Hooks** are shell checks that cost nothing unless they find something.
- **The wait** re-runs cheaply and stops for good at 30 minutes.
- `/retain help` is fixed text.

## Scope

Version 1 is GitHub issues end to end; everything else waits until testing shows it is needed. The build plan sequences v1 in six phases: repo and tooling, data contract and frontend, walking skeleton, core engine, teaching and learning loop, then hardening and release. From Phase 3 on, Retainer is built with Retainer: every story is planned with /retain plan and its User/Agent switches. Before that, the repo's CLAUDE.md applies the same teaching rules. Braydin builds the data contract, the skeleton script and server, every engineering principle, and the plugin's manifest, skill, commands and hooks; the frontend is built by the agent.

**In v1**

- [ ] Repo, folder layout, TypeScript, Vitest and CI
- [ ] Shared data types and fixtures
- [ ] Steps page and concepts card (React + Motion, GSAP morph)
- [ ] Walking skeleton: plugin shell, minimal script and server, minimal skill
- [ ] Seed concept catalog with frontend and backend fundamentals
- [ ] Script: scoring, subcommands, atomic writes, versioned JSON, locking, backups, git exclude
- [ ] Matching pipeline and repo exploration
- [ ] Node server: port selection, token, Host checks, plan and state endpoints, 30-minute wait
- [ ] SKILL.md and the eight slash commands
- [ ] Hooks: session start, commit check
- [ ] Security test suite, skill eval set, release README

**Later**

- Jira and other trackers through the user's MCP connectors (may work early if a connector is present)
- Optional per-message step reminder
- Exporting concepts across machines
- Claude-written tests as the spec for a User step (test-first)
- A small "also touches" line for secondary concepts on cards

**Decided against**

- Beginner/intermediate depth setting (the rating covers it)
- Prerequisite links between concepts
- Random spaced-repetition questions (mastery reviews replace them)
- Per-card Save buttons (replaced by one Send button)
- "Why this is important" on every step
- Bonus points for new concepts
- Grading labels on review answers
- `force` and `reload` as command names
- A throwaway skeleton rebuilt later (the skeleton is upgraded in place)
- A text box on mastered step cards (Claude asks in the CLI)
- A separate controllers folder until the routes grow
- Light mode in v1
