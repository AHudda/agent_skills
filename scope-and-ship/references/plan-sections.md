# Plan sections

A plan has a fixed set of sections, always in this order and always under these exact headings, so anyone who has seen one plan can find their way around the next. Leave a section out when it would be empty, never rename or reorder the ones you keep, and number the kept ones consecutively. The numbers below are each section's position when all ten are present.

| # | Heading | Answers | Include when |
| --- | --- | --- | --- |
| 1 | Overview | What is this, by when, is it on track, what counts as done | Always |
| 2 | Pull requests and work items | What concrete things are being produced, in what order, and where each stands | Always, once anything is produced (a PR, doc, design, ticket) |
| 3 | Steps | What's left, who's doing it | Always |
| 4 | Schedule | Which day each thing happens, what to cut if behind | Work longer than a day |
| 5 | Status log | What changed and what was checked, by date | Always, from the first update |
| 6 | Follow-ups | Work spun out of this one, with handoffs | When anything is spun out |
| 7 | Decisions | Choices the request didn't make, and who made them | When there are any |
| 8 | Open questions | What's waiting on someone, and the default meanwhile | When there are any |
| 9 | Quick reference | Commands, files, links, gotchas, terms | Almost always |
| 10 | How to take over | How someone new picks this up | Work that might change hands or span sessions |

Under the title: a **Pinned** line once work has started (the three to six most-used links and commands), then a one-line "On this page" list of the kept headings, so the reader can jump straight to any section.

Use expandable blocks (`<details>`) for detail a reader opens on demand: older status entries, follow-up handoffs, per-day tasks, gotchas, terms, setup, diagrams and How to take over. Keep the state, steps, waves, schedule and PR table always open.

## Contents

- [1. Overview](#1-overview)
- [2. Pull requests and work items](#2-pull-requests-and-work-items)
- [3. Steps](#3-steps)
- [4. Schedule](#4-schedule)
- [5. Status log](#5-status-log)
- [6. Follow-ups](#6-follow-ups)
- [7. Decisions](#7-decisions)
- [8. Open questions](#8-open-questions)
- [9. Quick reference](#9-quick-reference)
- [10. How to take over](#10-how-to-take-over)

## 1. Overview

- **Title**: the goal and where it stands against the date, as one line. "Search filters on mobile: review-ready Thu Mar 12" before work starts; "…: on track, review starts Wed" during; "…: shipped Thu Mar 12" after. If it won't fit, say so here ("one day behind: cutting the e2e test").
- **Summary**: two or three sentences. What it is, why the date matters, and the shape it copies, if any ("same as the PDF export, plus a CSV writer").
- **Deadline**: the date and what must be true on it (merged? shipped? review-ready?).
- **Done when**: one to three observable checks.
- **Scope**: in scope, and the more useful list, not in scope (with who owns each excluded piece, if anyone).

## 2. Pull requests and work items

One table of everything the work produces: pull requests, branches, documents, designs, tickets. Columns:

| Column | Holds |
| --- | --- |
| Order | Position in the stack, bottom first (1 is merged first). For unrelated items, number them in the order they're needed |
| Item | Link plus short title ("[#412](…) CSV writer") |
| State | Mark plus word: ☐ not opened · ◐ draft / in review / changes requested · ✓ merged / done · ✗ closed |
| Based on | The item it's stacked on, or the main branch; for non-code items, what it depends on |
| Owner | Who drives it; reviewer in brackets ("Sam (review: Priya)") |
| Notes | What it changes, in one line, and anything blocking |

When the items form a stack (each built on the one below it), say so above the table, name the merge order, and note the rule for updating it ("after 1 merges, rebase 2 onto main"). Related items that aren't part of this plan (another team's PR this depends on, an earlier PR being copied) go in a short "Related" list under the table, not in the table.

## 3. Steps

Two parts.

**Runs in parallel** comes first, because it's the answer to "what can happen at the same time". Group the steps into waves: a step that waits on nothing is in wave 1, and every other step is one wave after the latest step it waits on. One row per wave lists its steps with their owners, joined by ∥ ("can run at the same time"), plus what the wave waits on. Mark the steps on the critical path (the longest chain, which sets the finish date). In HTML the page also draws the dependency graph, one column per wave, with the critical path outlined.

**All steps** follows: numbered, in the order they happen, each with

- a status mark (☐ ◐ ✓),
- exactly one owner, shown as a badge or a column,
- what it waits on ("after 2, 3"), listing only real dependencies, since each false one removes parallel work,
- a bold one-line outcome, then a sentence of detail. Once done, say what happened and where the evidence is ("done Tue: 71 tests pass, proof on #412").

## 4. Schedule

- **Timeline**: one row per owner, one column per day (or week), each column headed with its date and a one-line theme. Each step sits in its owner's row on its day (spanning days if it takes several), with its mark and its kind: ◆ learning or risk (spikes, reading, unknowns), ■ building or checking, ○ coordination or review. Steps in the same column but different rows are running in parallel. Mark the deadline column.
- **Cut order**: "If behind by <day/time>, cut in this order: (1) …, (2) …. Never skip …"
- **Day detail** (optional, larger plans): one subsection per day with its task list, each task detailed enough to do without asking (files, commands, what done looks like). A finished day stays as the record.

## 5. Status log

Dated entries, **newest first**, each a short paragraph: what changed, what was checked (with versions, counts and links), and **Left:** what remains. Never rewrite an old entry; add a new one. This is how a reader sees the trajectory and what was actually verified.

## 6. Follow-ups

Work spun out of this plan, lettered A, B, C…, each one line with its mark, its state and where it came from. When one is more than an afternoon, or someone else may do it, give it a handoff subsection:

- **Where it comes from**: the review comment or finding, quoted or linked.
- **Tracking**: issue link, or "no issue yet: file one under <parent>".
- **Where the work is**: files and functions, with what each does today.
- **Shaped change**: the few concrete changes, and what must not change.
- **Decisions to flag**: choices the request didn't make, each with a recommendation.
- **Tests and docs to touch.**
- **How to prove it**: commands, and a before/after check that would fail without the change.

Once a follow-up becomes a PR, it also gets a row in section 2.

## 7. Decisions

Table: decision, what was chosen, why, who decided. When the work copies an existing shape, split it into "Same as <original>" and "Made for this work". A decision that isn't written down gets relitigated in review.

## 8. Open questions

Table: question, who to ask, ask by, default until answered. When answered, keep the row and replace the default with the answer and its date.

## 9. Quick reference

The section people return to while doing the work. Subsections, each only if it has content:

- **Commands**: copyable block(s) to build, test, run and prove the work.
- **Key files and places**: path or location, and what it is.
- **Links**: tickets, specs, threads, prior art, external docs, each with a few words on what it is.
- **Gotchas**: what the request or docs understate, as "you'd expect… / actually…".
- **Terms**: short definitions of names a newcomer won't know.
- **Setup**: one-time steps to get a working environment.

- **Diagrams**: when the work has a shape worth seeing (a data flow, an architecture, a before and after), a small diagram with a caption: inline SVG in HTML, a Mermaid block in Markdown.

Keep long material (comparison tables, diagrams) after the shorter subsections, and collapse everything but commands, files and links.

## 10. How to take over

Numbered: what to read first, how to check the current state (branch, folder, environment), what to run, and how to update this plan afterwards. Then **Working rules**: who commits or publishes, naming and branching conventions, tests to run and not run, where descriptions and reports go. These rules are what an agent picking up the work most often gets wrong.
