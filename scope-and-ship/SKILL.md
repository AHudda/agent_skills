---
name: scope-and-ship
description: Turn a goal with a deadline into a working plan that people and agents run from, then keep it current as the work moves. Scopes the work (done-when, in and out of scope), works backwards from the deadline into dated days, gives every step an owner so independent steps run in parallel, puts risky unknowns first, names what to cut if the work falls behind, and records decisions, open questions, follow-ups and handoffs. Writes an HTML page (published as an artifact where that's available) or a Markdown file. Use it whenever someone asks to plan, scope, outline, sequence, schedule or break down a piece of work, project, ticket, launch, migration or deliverable against a date ("I need X by Friday", "what's the plan to get this out", "split this between me and Claude", "make a work plan", "how do we parallelize this"), and whenever they ask to update, tick off, add a status entry to or hand off an existing plan, even if they never say "plan".
---

# Scope and ship

A work plan is the page someone opens to answer three questions in under a minute: **what's left, who's doing it, and are we on track for the date.** Everything else on it (the record of what was done, the decisions, the reference material) exists so that a person or an agent can pick the work up cold and keep going.

This skill covers two jobs:

- **Create** a plan from a goal, a deadline and whatever context exists.
- **Update** an existing plan as work moves: tick steps, add a dated status entry, spin off follow-ups, record decisions.

## Choose the format first

If the request doesn't say, ask once, in one short question, and recommend the HTML page:

- **HTML page** (recommended): richer layout (day strip, owner badges, status colors), easy to scan, easy to share. Where an artifact or page-publishing tool is available, publish it there and give the link; otherwise write a standalone `.html` file. Start from [assets/plan-template.html](assets/plan-template.html).
- **Markdown file**: lives next to the work (a repo, a notes folder), diffs cleanly, works anywhere. Start from [assets/plan-template.md](assets/plan-template.md).

Skip the question when the answer is already clear: the user named a format or a path, the plan already exists (update it in its own format), or no publishing tool exists and they asked for a "doc" (write Markdown).

## Creating a plan

### 1. Gather what the plan needs

Pull these from the conversation, linked tickets, threads, docs and code before asking anything. Ask only for what's missing **and** changes the plan; for anything else, pick a sensible default and say so on the page.

| Input | Why it matters | If missing |
| --- | --- | --- |
| Goal | The headline and the "done when" | Ask: a plan without a goal is a to-do list |
| Deadline (and what "done" means on that date: merged? shipped? reviewed?) | Everything is scheduled backwards from it | Ask; a plan with no date can't say whether it's on track |
| Done-when: the observable check that proves it's finished | Stops scope creep and tells reviewers what to check | Draft one from the goal and mark it for confirmation |
| People and agents available, and reviewers | Decides what can run in parallel | Assume the requester plus Claude, note it |
| Fixed constraints (freeze dates, holidays, review turnaround, others' deadlines) | Moves the real deadline earlier | Assume one day of review turnaround, note it |
| Sources (ticket, spec, thread, prior similar work) | Lets the plan copy a proven shape instead of inventing one | Plan without; list "find prior art" as a step if it would help |

When the work copies something that already exists (a second platform, a port, a repeat of last quarter's launch), say so in the headline and mirror that shape. It is the single biggest scoping shortcut, and reviewers find a "same as X, except" plan far easier to check.

### 2. Scope it

Write, in this order:

- **Done when**: one to three observable checks. "A fresh install passes the import test on the new platform", not "import works".
- **In scope / not in scope**: the not-in-scope list is the more useful one; it is what stops the plan growing. Name who owns each excluded piece if anyone does.
- **Shaped change**: the few concrete pieces of work, each one line.
- **Unknowns**: things that could change the shape (an unfamiliar API, an emulator's limits, an unanswered question to another team). Each becomes either a spike (a short throwaway experiment) scheduled first, or a question with a default.

### 3. Work backwards from the deadline

Lay out the calendar from the deadline backwards, then fill it forwards:

1. Put the fixed points down first: the deadline, review turnaround, anyone's absence, freeze dates.
2. Reserve the end: review, fixes from review, and a buffer of about 20% of the build time. Work that has to be reviewed is not done when the code is written.
3. Put the riskiest unknown first. A spike on day one that answers "does the emulator even support this" is worth more than a day of building on a guess. Make the spike exercise the risky thing end to end, the way it will really be used (the whole demo on the real laptop, not just installing the tool), and add a go/no-go point soon after it where a fallback can still be chosen calmly.
4. Fill the middle with build steps, smallest-first where order doesn't matter, so something demonstrable exists early.
5. Group into days (or weeks for longer work). Each day gets a one-line theme and two to four blocks tagged **learn/risk**, **build/check**, or **coordinate/review**.

If the work doesn't fit, say so plainly at the top, with the trade-off: cut scope (name what), move the date (to when), or add people (to do what). Don't quietly plan an impossible week.

### 4. Assign owners and find the parallel work

Every step gets exactly one owner. Typical owners: the requester, Claude (or another agent), a named reviewer, another team. Then:

- **Record every dependency.** Each step lists the steps it waits on ("after 2, 3"). Be honest and minimal: a step waits on another only if it truly needs that output. Every false dependency removes a chance to work in parallel.
- **Group the steps into waves.** A step's wave is one more than the latest wave it waits on; a step that waits on nothing is in wave 1. Everything in one wave can run at the same time. This grouping is what makes the parallel work visible, so the plan always shows it (the "Runs in parallel" part of Steps).
- **Fill each wave across owners.** If a wave has only one owner busy, look for work another owner can do then: reading, drafting the description, preparing test data, the next piece's spike. While the person reads docs or waits on a review, an agent can run checks or prepare the next piece. If nothing fits, that's fine; say so rather than inventing work.
- **Find the critical path**: the longest chain of dependent steps. That chain sets the real finish date; speeding up anything off it doesn't help, and anything on it that slips moves the date. Mark those steps as critical.
- **Place each step on a day.** The schedule then shows one row per owner, so steps on the same day in different rows are visibly parallel.
- **Separate the waits.** Anything blocked on someone outside (an answer, an approval, access) gets a "default until answered" so work continues, and an "ask by" date early enough that the answer can still change the work.
- **Keep the human's decisions with the human.** Committing, pushing, publishing, sending messages and approving belong to the person unless they've said otherwise; an agent step stops at "ready for you to do X".

### 5. Plan the cut order

Write a short "if behind, cut in this order" note: two or three things that can slip or move to a follow-up, and what must never be skipped (usually the checks that catch real bugs: tests, review, a hand check of the main path). Deciding this calmly on day one is much easier than at 5pm on the deadline.

### 6. Write the page

Every plan uses the same numbered sections, in the same order, under the same headings, so a reader who has seen one plan can find anything in the next without reading it top to bottom. Read [references/plan-sections.md](references/plan-sections.md) for what goes in each:

1. **Overview**: title (goal plus where it stands against the date), summary, deadline, done-when, in and out of scope.
2. **Pull requests and work items**: everything the work produces (PRs, branches, docs, designs, tickets) in one table with order, state, what each is based on, owner and notes. For a PR stack, the merge order and the rebase rule go above the table; related items outside the plan go in a "Related" list below it.
3. **Steps**: "Runs in parallel" (the waves, and which steps are critical), then every step, numbered, with a mark, one owner and what it waits on.
4. **Schedule**: one row per owner, one column per day, and the cut order.
5. **Status log**: dated entries, newest first.
6. **Follow-ups**: lettered spin-offs, with handoffs when they're big.
7. **Decisions**: choices beyond the request, and who made them.
8. **Open questions**: who to ask, by when, and the default meanwhile.
9. **Quick reference**: commands, key files, links, gotchas, terms, setup. The place for anything someone needs to look up while doing the work.
10. **How to take over**: how to pick the work up, and the working rules.

Once work starts (the first PR, branch, command or key doc exists), add a **Pinned** line under the title: the three to six things people reach for most, such as the open PRs, the main test command and the spec. It's a shortcut to the full Quick reference, not a copy of it; keep it short and update it as the PRs change. A brand-new plan with nothing to link yet doesn't need one.

Use **expandable blocks** (`<details>`, which GitHub renders in Markdown too) for material that matters but isn't needed at a glance: status entries older than the newest, follow-up handoffs, per-day task detail, the less-used Quick reference parts (gotchas, terms, setup, diagrams) and How to take over. Keep the current state, the steps, the waves, the schedule and the PR table always visible: those are what people open the plan to see.

Keep the heading names and their order exactly as listed. Drop only sections that would be empty (a small plan may have just Overview, Steps, Status log and Quick reference), and number the ones you keep consecutively, so a reader never wonders whether a section went missing. Put an "On this page" line under the title linking to each kept section.

**Using the templates.** Both templates hold a fictional example (a CSV export feature split into a two-PR stack) that shows the level of detail; replace every value. In the HTML template, edit only the `PLAN` object at the bottom: the page renders the numbered sections from it, in the fixed order, and hides any section whose field is empty, so a later update is a small edit to one array rather than to markup. Delete the template's "fictional example" comment once the values are yours. Its strings take a small markup (`` `code` ``, `**bold**`, `[text](https://…)`), and everything else is escaped. Restyle only if the user asks; the colours were chosen to stay readable for colour-blind readers.

**What the HTML page draws for you** from that data, so fill in the fields that drive it: a header with the deadline, a working-days countdown (`deadlineDate`) and a progress bar; the pinned strip with copy buttons; a stack diagram of the PRs (`order`, `state`, `stackBase`); the "Runs in parallel" waves and a dependency graph with the critical path outlined (each step's `after`); and a timeline with one row per owner (each step's `day`, and `to` for multi-day steps). Give every step `after`, `day` and `kind` (learn, build or other) so none of these come out empty. When the work has a shape worth seeing (a data flow, an architecture, a before and after), draw a small inline SVG in Quick reference → Diagrams: labelled boxes and arrows, using `currentColor` so it reads in light and dark themes.

**In Markdown**, show the same things in text: the stack as a small text diagram above the PR table, the waves as a "Runs in parallel" table, the schedule as an owner-by-day table, and an optional Mermaid diagram (GitHub renders ` ```mermaid ` blocks) for a flow or architecture.

Write for someone picking it up cold: full names of files, commands that can be copied and run, links instead of "the ticket". Use present-tense, checkable statements ("tests pass at abc123") rather than hopes ("should work").

**Status marks**: ☐ not started · ◐ in progress · ✓ done. Always pair any color with a mark or a word: some readers can't tell red from green, so status must never rely on color alone. The HTML template uses teal, amber and slate for this reason.

### 7. Deliver

- HTML: publish it (or write the file), then give the link or path and one sentence on what the plan says: the date, whether it fits, and the first step.
- Markdown: write the file where the user asked (or next to the work), then the same one-sentence summary.

Don't paste the whole plan into the chat; the page is the deliverable.

## Updating a plan

Most of a plan's value comes after day one, when it's kept true. When asked to update it (or after finishing a step, if the user has asked you to keep it current):

1. **Read the current version first.** For a published page, fetch the live version; someone may have edited it since you last saw it. Never rewrite from memory.
2. **Check facts before writing them.** If the update says a review was approved, a build passed or something merged, confirm it from the source (the tracker, the CI page, the repo) when you can. If you can't, write what you were told and who said it.
3. **Edit in place, keeping history and the plan's own format.** If the plan was written in a different layout (by hand, or before this skill), update it in that layout: an update is a small diff that's easy to review, not a rewrite. Offer to move it onto the standard sections as a separate step if it would help. Change only what moved:
   - flip marks (☐ → ◐ → ✓) in Steps and the matching day in Schedule;
   - update the state of each PR or work item that moved, and add a row for any new one (a new PR in the stack, a follow-up that became a PR);
   - add one dated entry at the **top** of the status log, saying what changed, what was checked, and what's left;
   - rewrite the title and "where it stands" if the overall state changed;
   - add any new command, file, link or gotcha you hit to Quick reference;
   - leave earlier status entries as they were: they are the record.
4. **Spin off follow-ups** when work outgrows the plan. A reviewer's "not for this change, but…" becomes a lettered follow-up (A, B, C…) with its own short handoff (see [references/plan-sections.md](references/plan-sections.md#6-follow-ups)), not a silent addition to the current step.
5. **Record decisions as they're made**, with who made them, and move answered questions out of "open" with the answer.
6. Report back in a few lines: what you changed on the page, and anything you couldn't confirm.

For a published page, prefer a targeted text edit over republishing the whole page, so you can't drop someone else's changes.

## What stays out of the plan

- Secrets, tokens, internal hostnames that aren't needed, and personal data beyond names and roles.
- Long logs or raw output: summarize the result and link the source.
- Speculation presented as fact. "Expected, not yet verified on a real instance" is a perfectly good status.
