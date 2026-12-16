---
name: crosscheck
description: Review a code change with a small panel of reviewer agents (Behavior for correctness and tests, Clarity for comments, docs, simplicity and the repo's own standards), then check every finding against the code before reporting it, so the report holds only what's real. Also takes findings from elsewhere (another agent's review, a pasted review) and gives a verdict on each. Three depths keep token use reasonable: quick (one reviewer), normal (two, the default), deep (four). Ends with a numbered "changes I recommend" list the author can answer in one line. Use it before asking anyone else to review, when asked to review a branch, diff, commit range or PR ("crosscheck this", "review my changes", "is this ready for review", "find problems in this"), and when asked whether another review's points hold up ("confirm or deny these", "is this agent right", "which of these should I fix").
---

# Crosscheck

A review is only useful if the author can trust every line of it. Reviewers, human or agent, produce some findings that are wrong, overstated or not worth the change. This skill splits finding problems from checking them: reviewers cast a wide net, then each finding is checked against the code before the author sees it.

## 0. Pick the target and depth

**Target**, in this order of preference: what the person named (a PR number, branch, commit range, paths); otherwise the current branch against its base (`git merge-base HEAD <default-branch>`) plus uncommitted changes. If findings were pasted or attached, they're an input too (see [Judging outside findings](#judging-outside-findings)).

**Depth.** Use what the person asked for; otherwise choose by diff size and say which you picked:

| Depth | Reviewers | Use for |
| --- | --- | --- |
| quick | One agent covering both Behavior and Clarity | Small diffs (roughly under 150 changed lines) or a re-check after fixes |
| normal (default) | **Behavior** and **Clarity**, in parallel | Most changes |
| deep | Four: correctness, tests, comments & docs, simplicity & standards | Large or risky changes, only when asked |

## 1. Gather context, once

Collect these before briefing anyone, so each reviewer gets the same short packet:

- The diff, its stat, and the list of changed files.
- **What the change claims to do**: the PR description, commit messages, a linked ticket if one is available. A reviewer can only judge correctness against a stated intent.
- **The repo's own rules for the changed paths**: contributing guides, coding-standards docs, agent instruction files (`CLAUDE.md`, `AGENTS.md`), linter and formatter configs, and the README in each changed folder. Only the parts that apply to these paths.
- Test commands for the touched area.

## 2. Run the reviewers

Brief each reviewer with the packet and its own section of [references/reviewer-briefs.md](references/reviewer-briefs.md). Rules for the briefs:

- **Don't pass on your own suspicions.** A reviewer handed a hypothesis tends to confirm it.
- Give file paths and the diff, not whole files. Reviewers read excerpts on their own as needed.
- Ask for **at most 8 findings each**, most important first, in the structured format the briefs define. Fewer is fine. "Nothing worth raising" is a valid answer.
- **Don't give reviewers the earlier review discussion** (resolved threads, replies). That's used in step 3, not by the reviewers.
- Run the reviewers in parallel. If there's no way to start sub-agents, go through the reviewer sections one after another yourself.

## 3. Check every finding

This step is done in the main session, not by more agents.

1. **Merge duplicates** across reviewers. Note when two reviewers found the same thing independently, because that's evidence it's real.
2. **Read the cited code** for every finding. Confirm that the line exists, the claim is accurate and the failure scenario can happen. When a finding's impact depends on what happens downstream ("X arrives before Y", "it's briefly empty"), follow it to whatever consumes the output before you rate it. A low-confidence nit can turn out to be a real bug one file away.
3. **Reproduce when in doubt.** For a blocker or should-fix Behavior finding you can't settle by reading, write the smallest throwaway test or script that shows it. Keep it out of the change.
4. **Check what's already been decided.** Read the change's earlier review discussion: PR review threads (resolved ones too), the author's replies, the description's "known gaps" or "not in this change" notes, and decisions from this conversation. A finding the author already considered and settled is **known / decided**, not new. Say where it was decided.
5. **Give each one a verdict:**
   - **confirmed**: checked, it's real.
   - **plausible**: likely, but not proven. Say what would prove it.
   - **known / decided**: real, but the author already considered it and made a choice (kept it on purpose, deferred it to a named follow-up). Point to where.
   - **rejected**: wrong, impossible in practice, or the fix would make the code worse. One line saying why.
6. **Separate what's pre-existing.** Problems that existed before this change go in their own list and don't count against it.
7. **Push back on review habits that don't help:** defensive checks for states that can't happen, extra abstraction "for later", tests that assert implementation details, and comments that just repeat the code. Reject these, or turn them around into a Clarity finding.

## 4. Report

Lead with a one-line verdict: "Ready", "Ready after 2 small fixes", or "Not ready: 1 bug in X". Then use this layout. **Group by severity under subheadings**; don't put the severity word at the start of each line. Number the items continuously across the groups (1, 2, 3… straight through Blockers, Should fix and Nits) so the author can answer "1, 3 yes; 2 no". Leave out any group that would be empty.

```
## Changes I recommend

### Blockers
1. **<problem in a few words>** · `file:line`
   <what goes wrong, as a concrete scenario>. Fix: <one line>. *<how it was checked>*

### Should fix
2. ...

### Nits
3. ...

## Known / decided
- **<finding>**: <the choice the author made, and where (PR thread, description, follow-up)>

## Checked and rejected
- **<finding>**: <why it doesn't hold>

## Pre-existing (not from this change)
- **<finding>** · `file:line`: <one line, and whether it's worth a follow-up>

## Not checked
- <anything the review couldn't cover, such as live environments or real external services>
```

Keep it to one screen when possible. Put long evidence (reproduction output, traces) in `<details>` blocks or a linked file.

Write the report in chat. Save it to a file or post it on the PR only when asked, and never resolve threads or request reviewers yourself.

## 5. Fixing

Change nothing until the author picks items ("1, 3 yes; 2 no"). Then:

- Make each fix as small as possible, matching the repo's standards.
- Rerun the related tests, plus any reproduction from step 3.
- Re-crosscheck only the lines that changed, at quick depth.
- Stop at "ready to commit" unless the author's rules say otherwise.

## Judging outside findings

When given a review written somewhere else (another agent, a teammate, a tool):

- Split it into separate findings, keep each one's original wording, and number them in the source's order.
- Put each one through step 3 exactly like your own findings.
- Report per item as **agree · partly · disagree**, with the evidence, and say what you would change (or "no change").
- If you were also asked to review, merge the outside findings into your list and mark where each came from.
