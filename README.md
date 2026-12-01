# Design Project OS

![Design Project OS — folder and file structure overview](assets/structure-overview.jpeg)

_Do I have everything I need for this project? What did we agree on last week? What did engineering push back on for this flow? Why did we drop the pie chart two months ago?_

Every designer asks some version of these questions multiple times a day, across multiple projects, and usually answers them by scrolling through Slack or trying to remember a conversation from three weeks ago. Design Project OS is a small, boring file-and-folder convention that makes those questions answerable in seconds instead of a memory exercise — with AI doing the writing, filing, and retrieval, so the organization costs you almost nothing.

I'm a Staff IC Designer at a SaaS company, usually running several projects at once across several teams. This grew out of needing to answer those questions for myself.

**It's written from a designer's point of view.** Some of what goes in here is just context for you, not a deliverable — whether any of it gets shared with a PM or an engineer is your call, project by project, not the default.

This isn't a methodology in the capital-M sense. It's a folder convention plus a six-file pipeline per project. Take what's useful, drop what isn't.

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

It's a **pipeline, not a form you fill out top to bottom on day one**: raw input → distilled brief → chronological work log → canonical decisions → handoff. Each file has a different relationship to time:

- **`01` and `02` are snapshots.** Written once, touched again only if the brief fundamentally changes.
- **`03` is a ledger — the real discipline here.** It only grows. If last week's call turns out wrong, you don't edit last week's entry, you add a new one explaining what changed. Lose this and you lose the ability to answer "what did we believe at the time, and why did that change."
- **`04` is curated.** Not every log entry becomes a decision — just the ones someone will ask about later, each one numbered and permanent. Superseded decisions get marked, not deleted.
- **`05` is a translation.** The one file whose audience isn't you. Whoever builds the thing should be able to read `04` and `05` and have what they need.

You don't need all six files from day one, and a project that already has some of them written manually shouldn't be overwritten — only the missing ones get scaffolded.

### What else ends up in the folder

The six files are just the ones with a fixed name and purpose. A real project folder also tends to collect:

- a `prototype/` subfolder for interactive HTML prototypes
- an `assets/` subfolder for screenshots, documents, and other files
- raw material sitting loose in the root — most often call transcripts, which `00-project-hub.md` and `04-design-decisions.md` draw on directly

This part is intentionally messy. Be disciplined about the six files; let everything else land wherever's convenient, as long as it stays in the folder.

## When not to use this

Skip the six-file structure for:
- throwaway prototypes or sketches you don't expect to reference again
- work scoped to under a day
- anything where the overhead of maintaining the log would exceed the value of having it

If a quick exploration turns into something real, scaffold the structure retroactively — don't force it upfront.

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
