---
name: design-project-os
description: "Scaffold the Design Project OS documentation set (project hub, brain dump, structured brief, exploration log, design decisions, handoff context) for a new design project. Use when the user says things like 'set up a new project folder', 'scaffold project docs for X', 'create a project hub for X', or starts a new numbered project folder that needs this documentation trail."
argument-hint: "[project name] [target folder]"
allowed-tools:
  - Read
  - Write
  - Bash
  - AskUserQuestion
---

<objective>
Create a numbered set of project documentation files for a new design project, following the Design Project OS pattern (see the repo's top-level README.md for the full rationale).

The six files, in order, form a pipeline from raw input to engineering handoff:

1. `00-project-hub.md` — status dashboard: overview, links, current phase, blockers, key dates. This is the file to skim for "where does this project stand."
2. `01-brain-dump.md` — unstructured capture of everything read/heard first: PRDs, kickoff calls, screenshots, existing docs, raw quotes, initial gut reactions. No structure imposed yet — this is a scratchpad, not prose.
3. `02-structured-brief.md` — the brain dump distilled into problem statement, user scenarios, constraints, success criteria (must/should/could), and named design directions to explore.
4. `03-exploration-log.md` — dated session log as design work happens. Each session documents decisions made that day, interaction flows/wireframes in text form, open questions, and next steps. This grows chronologically — never rewritten, only appended to.
5. `04-design-decisions.md` — the canonical decision log, extracted from the exploration log. Each decision gets its own numbered entry with rationale. Also tracks deferred decisions, assumptions made, and review checkpoints (pre-handoff, pre-launch).
6. `05-handoff-context.md` — final engineering handoff: design intent (problem, core interaction, what's flexible vs. fixed), design file links, handoff status, open questions for engineering, known technical constraints, out of scope for v1.
</objective>

<when_to_use>
Use when the user is starting a new project that will need this kind of documentation trail — not for quick one-off prototypes or throwaway sketches (those don't need the full six-file structure; see "When not to use this" in the repo README).

If a project already has some of these files (e.g. written manually), don't overwrite — ask which files are missing and only scaffold those.
</when_to_use>

<execution>
1. Confirm the project name and target folder if not given. The convention is a numbered prefix at the project-folder root (e.g. `07-checkout-redesign/`) — check existing folders with `ls` and ask the user for the next free number if they haven't specified one, rather than guessing.
2. Check whether the target folder already exists and whether any of the six files already exist. If some exist, only create the missing ones — never overwrite existing content.
3. For each missing file, read the matching template in `templates/` (same filename) and fill in the project name in the title and any placeholder fields. Leave section bodies as prompts/placeholders — do not invent project content the user hasn't given you.
4. If the user has already shared source material (PRD, transcript, one-pager) in the conversation or pointed at files in the target folder, populate `01-brain-dump.md`'s source sections from that material rather than leaving it fully blank — but keep it as a dump, not a structured brief. Don't skip ahead to filling `02-structured-brief.md` or later files unless explicitly asked.
5. After scaffolding, report which files were created and which were skipped (already existed), and remind the user that `03-exploration-log.md` is meant to be appended to per session, not rewritten.
</execution>
