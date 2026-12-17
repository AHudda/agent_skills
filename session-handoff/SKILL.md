---
name: session-handoff
description: Write a self-contained context handoff so a fresh agent session (or a teammate) can pick up the work cold without relitigating anything, and resume from one by checking it against the current state of the repo. The handoff captures the goal, where things stand, branches and pull requests, decisions with their reasons and the alternatives rejected, the person's working rules, verified facts vs assumptions, open questions, gotchas and the exact next step. Use it whenever someone asks to summarize the session for another agent, hand off, save context, write a context blurb, prepare for a new session, or when the context window is filling up; and to resume ("where did we leave off", "get me back up to speed", "I stepped away from this", "pick this up from the handoff").
---

# Handoff

A handoff exists so the next session starts where this one stopped: it shouldn't redo the investigation, reopen decisions that were settled, or break the person's working rules. Write it for a capable reader who has seen none of this conversation.

## Writing a handoff

### 1. Gather the state fresh

Don't write it from memory alone. Check the facts at the moment of writing:

- Repository: current branch, `HEAD` sha, uncommitted or stashed changes (`git status`, `git stash list`), and how the branch relates to its base.
- Pull requests: number, title, state, base branch, CI status, reviewers, and anything still waiting on someone.
- Any plan page, doc, ticket or artifact the work has been updating, with its link.
- Test results: what was run, at which commit, and whether it passed.

### 2. Write it

Write it to a Markdown file. Use the place the person names; if they don't name one, use the repo's ignored scratch folder (for example `tmp/`) or the session scratchpad, and give the full path. Start it with one line giving the date and time it was written and the `HEAD` sha, so the next session can tell what changed after it. Then use these sections, in this order, and leave out any that would be empty:

1. **Read this first.** Up to five lines: the goal, where it stands, and the very next action. That action must be the same as step 1 of Next steps.
2. **Goal and done-when.** What is being built or fixed, and the check that proves it's finished.
3. **Where it stands.** What's done (verified, with the commit or PR), what's in progress (exactly how far along), and what hasn't started.
4. **Branches and PRs.** A table with columns branch · PR · base · state · CI · notes. For a stack, give the merge order and how to keep each branch updated.
5. **Decisions.** Each one as: what was decided, why, and **what was rejected and why**. This section stops the next session from arguing the same points again, so don't skip the rejected alternatives.
6. **Working rules.** How the person wants to work, as stated or shown in this session. For example: who commits and pushes, how long comments should be, when to ask before acting, which reviewers, preferred formats. Use their words where you can.
7. **Verified facts vs assumptions.** Facts with how they were checked ("ran X at abc123: passed"), and assumptions marked as not yet confirmed.
8. **Open questions.** For each: who can answer it, and the default to follow until they do.
9. **Next steps.** Numbered and concrete enough to start without asking: the command to run, the file to open, the person to message.
10. **Gotchas.** Traps you hit and how you got past them, such as flaky tests, environment quirks, or commands that look right but aren't.
11. **Key files, commands and links.** Absolute paths, commands that can be copied and run, full URLs.

### 3. Make it stand on its own

- Use full names, not shorthand from this chat: "the PR that moves config checks into `prepare()`" rather than "B2". If the session used short labels, define them once.
- Use full paths, full links and exact commands.
- Write in the present tense, with statements someone can check.
- **Leave out secrets**: tokens, keys, passwords, and personal data beyond names and roles. Point to where a credential lives, never its value.
- Include as much as the next session needs, and make it skimmable: tables and bullets, with `<details>` blocks for long reference material.

### 4. Hand it over

Give the file path, then a short prompt the person can paste into the new session, for example:

> Read `<path>` and pick up from "Next steps". Confirm the repo state matches before changing anything.

Don't paste the whole handoff into the chat unless asked.

## Resuming from a handoff

When starting from a handoff, or when asked "where did we leave off":

1. Read the handoff completely.
2. **Compare it with reality.** Check the current branch, `HEAD`, the working tree, PR states and CI, and list anything that has changed since it was written. Examples: a PR merged, new review comments, a teammate's commit, a base branch that moved.
3. Report in about five lines: the goal, where it stands now (including any changes you found), and the next step you propose. Then wait for a go-ahead before acting on anything that hard to undo.
4. If there's no handoff file, rebuild the same picture from the conversation, git history, PRs and any plan page, and say which parts you couldn't confirm.
