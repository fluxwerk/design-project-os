# Design Project OS

![Design Project OS — folder and file structure overview](assets/structure-overview.jpeg)

A lightweight file-and-folder system for organizing design project work — grown out of real use, not designed in the abstract.

## Where this comes from

I'm a Staff IC Designer at a SaaS company. At any given time I own multiple projects across multiple teams, with different stakeholders, different context, different pace. Keeping that straight in my head stopped being possible a while ago. This system is how I use AI to help structure my own thinking and ideas — and, just as importantly, how I can immediately say what's missing or stuck on any given project without having to reconstruct it from memory first.

The goal was never "produce documentation." It was: take genuinely chaotic, unorganized thoughts and get them onto the page in a structure good enough to think with.

**This is written from a designer's point of view.** Some of what goes into these files is really just context for the designer working the project — not a deliverable, not something meant for a team wiki. Whether any given file (or section of one) gets shared with the rest of the team, a PM, or an engineer is your call project by project. Treat the structure as personal scaffolding first; sharing is a decision you make on top of it, not a default.

It answers three recurring problems:

- "Where does this project actually stand" — without opening ten files or pinging someone.
- "Why did we decide this" — months later, when someone (often you) needs the reasoning, not just the outcome.
- "What do I even have" — across a dozen overlapping projects, without a naming convention everything turns into a junk drawer.

This isn't a methodology in the capital-M sense. It's a folder convention plus a six-file pipeline per project, plus an optional personal layer for tracking your own trajectory across projects. Take what's useful, drop what isn't.

## Who this is for

Designers (or PMs, or anyone doing scoped project work) who:
- run multiple projects at once, often across multiple teams, and lose track of state between them
- want a decision trail that survives them forgetting the context
- are willing to spend a little structure up front to save a lot of re-explaining later

It is explicitly **not** for throwaway sketches or one-off explorations. Don't scaffold six files for a two-hour spike — see [When not to use this](#when-not-to-use-this).

## The core idea: numbered folders, numbered files

### One folder per project, numbered

```
projects/
  01-checkout-redesign/
  02-onboarding-v2/
  03-search-filters/
```

The number is just a stable, sortable ID — it doesn't encode priority or chronology. Its only job is to make a project unambiguous to reference ("see 02") and to keep the folder list sorted the way you actually think about it (recency/activity, not alphabetically by name). Pick the next free number when starting a project; don't renumber old ones when a project is archived or killed.

### Six files per project, in pipeline order

Inside each project folder:

| File | Purpose | Written |
|---|---|---|
| `00-project-hub.md` | Status dashboard — overview, links, current phase, blockers | Updated continuously |
| `01-brain-dump.md` | Everything read/heard, unstructured | Early, once, then mostly left alone |
| `02-structured-brief.md` | Problem, scenarios, constraints, success criteria | Once the dump has enough signal |
| `03-exploration-log.md` | Dated session log as work happens | Appended every session, **never rewritten** |
| `04-design-decisions.md` | Canonical decision log, extracted from the exploration log | Updated as decisions firm up |
| `05-handoff-context.md` | What engineering needs to build it | Near/at handoff |

This is a **pipeline, not a form you fill out top to bottom on day one.** Raw input → distilled brief → chronological work log → canonical decisions → handoff. Each file has a different relationship to time:

- **`01` and `02` are snapshots.** You write them once, then only touch them if the fundamental brief changes.
- **`03` is a ledger.** It only grows. If a decision from last week turns out to be wrong, you don't edit last week's entry — you write a new entry explaining what changed and why. This is the single most important discipline in the whole system: **the exploration log is append-only.** The moment you let yourself "clean up" old entries, you lose the ability to answer "what did we believe at the time, and why did that change."
- **`04` is curated.** Not every exploration-log entry becomes a decision. You extract the things worth remembering long-term — the ones someone will ask about later — and give each one a permanent, numbered entry. Superseded decisions get marked superseded, not deleted, so the history of "we used to think X, then learned Y" stays visible.
- **`05` is a translation.** It's the only file whose primary audience isn't you — it's whoever builds the thing. If that person reads only `04` and `05`, they should have what they need.

You don't need all six files from day one, and a project that already has some of them written manually shouldn't be overwritten — only the missing ones get scaffolded.

### What else ends up in the folder

The six files aren't the only things in a project folder — they're just the only ones with a fixed name and purpose. In practice a project folder also tends to collect:

- a `prototype/` subfolder for interactive HTML prototypes
- an `assets/` subfolder for screenshots, documents, and other files
- raw source material sitting directly in the root — most commonly call transcripts, which `00-project-hub.md` and `04-design-decisions.md` often draw on directly

This part is intentionally loose. The six numbered files are the structure worth being disciplined about; everything else is just wherever it's convenient to drop it, as long as it stays inside the project folder.

## When not to use this

Skip the six-file structure for:
- throwaway prototypes or sketches you don't expect to reference again
- work scoped to under a day
- anything where the overhead of maintaining the log would exceed the value of having it

If a quick exploration turns into something real, scaffold the structure retroactively — don't force it upfront.

## The optional layer: a personal career log

Separate from project folders, this is a **cross-project** log of your own work — not meeting minutes, a trace of your professional movement over time.

```
career-log/
  2026-01-15.md
  2026-01-16.md
  ...
  weekly-summary-2026-W03.md
  tasks.md
```

- **One file per day** (`daily-note.md` template): what you worked on, what was hard, what it taught you — written for future-you doing a performance review or reflecting on growth, not for someone auditing what happened in a meeting.
- **One weekly synthesis** (`weekly-summary.md` template): written once at the end of the week from the daily notes — main threads, key decisions, open questions, recurring learnings. State explicitly what it's based on (e.g. "built from Mon–Fri notes; no manual notes this week") so a partial synthesis is never mistaken for a complete one.
- **One running task list** (`tasks.md` template): flat, organized by status not date, tagged by whether you can solve it alone (`[SOLO]`) or need alignment first (`[CHECK: name]`).

This layer is independent of the project-folder structure above. You can adopt one without the other. It also assumes nothing about automation — write the daily note by hand, dictate it, or wire it into whatever tool you use; the template only defines the shape.

**Before you put any of this in a shared or public place**: daily/weekly logs tend to accumulate names, internal decisions, and confidential context fast. Treat them as private by default.

## How to use this repo

### Option A — copy the templates, do it by hand

Everything in [`templates/`](templates/) is a plain Markdown file with no dependencies. Copy what you need into a new project folder, replace the `{{placeholders}}`, go.

### Option B — Claude Code skill

If you use [Claude Code](https://claude.com/claude-code), [`skill/`](skill/) packages this as a skill: ask it to scaffold a new project and it creates the numbered folder and the missing files for you, without overwriting anything that already exists. See [`skill/SKILL.md`](skill/SKILL.md) for setup.

### See it filled in

[`examples/01-example-checkout-redesign/`](examples/01-example-checkout-redesign/) is a fictional but fully worked example — a complete pass through all six files for one small project, so you can see what "done" looks like before doing it yourself.

## Inspiration

The idea of thinking about design work as a sequence of named phases was sparked by Tom Johnson's ([@tomjohndesign](https://x.com/tomjohndesign)) post ["The new design process"](https://x.com/tomjohndesign/status/2018385296610746403) (Feb 2026). His process is about AI-assisted prototyping phases rather than documentation structure, but it's the reason this repo exists in a phased form at all — worth a read.

## Contributing

This started as one designer's personal workflow. If you adapt it and find something that should change for other people, open an issue or a PR — especially if you find a place where the structure fights you instead of helping.

## License

MIT — see [LICENSE](LICENSE).
