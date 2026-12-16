# Reviewer briefs

Paste the shared packet (diff, changed files, stated intent, applicable repo rules, test commands) plus one section below into each reviewer's prompt. At **quick** depth, give one agent both Behavior and Clarity. At **deep** depth, split Behavior into Correctness and Tests, and split Clarity into Comments & docs and Simplicity & standards.

## Output format (all reviewers)

Return at most 8 findings, most important first, each as:

```
- area: behavior | clarity (or the deep sub-area)
  where: path/to/file.ext:LINE
  claim: one sentence stating the problem
  scenario: the concrete input / state / sequence where it goes wrong (or, for clarity findings, what a reader would misunderstand)
  severity: blocker | should | nit
  confidence: high | medium | low
  fix: one line
```

Report only what you checked in the code. If you found nothing worth raising, say so. Don't fill the list to reach 8.

## Behavior

You're checking that the change **does what it claims, and that the tests prove it**.

**Correctness**
- Trace the main path and each error path through the changed code. Check each branch condition, especially inverted logic, `and`/`or` mix-ups and off-by-one boundaries.
- Inputs at the edges: empty, missing, null, blank vs. unset, very large, duplicated, out of order, wrong type from external data.
- Failure partway through: if step 2 of 3 fails, what state is left behind, and what does the caller see? Are errors swallowed, logged and then ignored, or turned into a success?
- State and ordering: shared mutable state, async races, retries that aren't safe to repeat, cleanup that doesn't run.
- Contracts: does every caller of a changed function still get what it expects? Check every call site, not just the one in the diff. Callers include whatever consumes the change's output: clients, subscribers, other services.
- Does the behavior match the stated intent and any docs the change updated?

**Tests**
- For each new or changed test: would it **fail if the change were reverted**? If not, it proves nothing.
- Behaviors the change introduces that no test covers, especially error paths and the edge cases above.
- Tests that pass for the wrong reason: over-mocking, asserting on internals, or setup that skips the code under test.
- Duplicate tests that could be merged without losing coverage, and tests whose names don't match what they check.

## Clarity

You're checking that the next person can **read, trust and maintain** this change.

**Comments & docs**
- Comments that restate what the code does instead of why it's that way. Flag them for deletion.
- Comments that run long when one line would do. Suggest the one-line version.
- History or change-log narration in comments ("previously…", "now we…", "fixed bug where…"). That belongs in commit messages.
- Comments, docstrings or docs that no longer match the code after this change, including docs elsewhere in the repo that describe the changed behavior.
- A missing "why" where the code makes a surprising choice that the next reader will want to undo.

**Simplicity**
- Helpers, classes, parameters or layers used once that could be inlined.
- Defensive checks, assertions or fallbacks for states that can't happen given the surrounding code.
- Abstraction or configurability added "for later" with no current use.
- Variables that only rename a simple expression and don't make it clearer.
- A diff bigger than the goal needs: unrelated files, formatting churn, generated files, leftovers from running things locally.

**Standards**
- Breaks of the repo's written rules for these paths (only the rules included in the packet). Quote the rule.
- Naming that doesn't match the surrounding code, or doesn't say what the thing is (for example, a boolean that doesn't read as one).
