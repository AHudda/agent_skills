# scope-and-ship

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that turns a goal with a deadline into a working plan, then keeps the plan current as the work moves.

It scopes the work, works backwards from the date into days, gives every step an owner so independent steps run in parallel, puts risky unknowns first, names what to cut if the work falls behind, and records status, decisions, open questions, follow-ups and handoffs. It writes an HTML page or a Markdown file.

## Layout

| Path | What it is |
| --- | --- |
| `SKILL.md` | The skill: when it triggers, how to create a plan, how to update one |
| `references/plan-sections.md` | What each section of a plan holds, and which to include by plan size |
| `assets/plan-template.html` | A self-contained page that renders from one `PLAN` object |
| `assets/plan-template.md` | The same plan as Markdown |
| `evals/` | Test prompts for checking the skill (`claude plugin eval .`) |

## Install

Copy the folder to `~/.claude/skills/scope-and-ship/` (Claude Code), or upload it where you manage skills in Claude.

## Try it

- "I need to move our nightly reports job off cron onto the task queue by Friday. It's me and Claude, and Dana reviews. Make a plan."
- "Update the plan: the spike is done and review is booked for Wednesday."
