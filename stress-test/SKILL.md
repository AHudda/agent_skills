---
name: stress-test
description: Attack a change before its users find the weak spots. Works on any code (an app, a library, a CLI, a script, a service, a single function) and looks for what someone using that code could realistically break. Works out what the change promises and who uses it, maps where it could fail (inputs, partial failures, repeated or interrupted use, ordering, config, limits, compatibility), ranks the attacks by risk, then actually runs them locally with throwaway tests and scripts. Runs each failure on the base branch too, to tell new failures from old ones, weighs who would actually hit each one, shrinks the real ones to minimal repros, and reports which attacks the change survived. Never touches shared environments. Use it when asked to stress-test, pressure-test, try to break, poke holes in or attack a change, PR, feature or fix ("what could go wrong", "try to break this", "is this robust", "find the edge cases"), or when a change is risky enough that passing tests aren't convincing.
---

# Stress test

Tests show the change works in the cases its author thought of. A stress test looks for the cases they didn't. The output is evidence: every "survived" or "failed" comes from something that was actually run.

A **user** here is whoever uses the code: a person clicking through a UI, a developer calling a function or library, someone running a CLI or script, another service sending requests, or an operator deploying and configuring it. Attack the code the way they would actually meet it.

## Safety rules (always)

- **Local only.** Use throwaway tests, scripts in a scratch folder, and the code running on this machine. Never touch shared or deployed environments, real customer data, or anything outside the scratch area, unless the person explicitly allows a specific action.
- **Leave the change alone.** Don't fix anything during the run. Report first; the person decides what to fix.
- **Clean up.** Delete throwaway files, stop local processes, restore any stash, and say what you cleaned up. If a reproduction is worth keeping, offer it as a test to add rather than leaving it lying around.
- Ask before anything that costs money, sends anything outside this machine, or needs credentials you don't already have.

## 1. Find the promise

From the PR description, commits, ticket and the diff, write down in a few bullets:

- What the change claims to do, and what it claims to prevent.
- Who uses it, and how they reach it: public functions, routes, commands, config, UI actions, files it reads.
- The invariants that must hold, for example "clicking Submit twice creates one order, not two", "`parse()` never returns a partial result" or "a signed-out visitor never sees another account's data".

Every attack targets one of these claims and is something a user could realistically do. An attack only reachable by misusing internals isn't worth running.

## 2. Map where it could fail

For each way users reach the code, go through these and keep the ones that apply:

| Area | Ask |
| --- | --- |
| Input edges | Empty, blank vs. missing, huge, malformed, wrong encoding, special characters, duplicated, a type the docs don't mention |
| Partial failure | Each external call (network, disk, database, child process) failing, timing out or returning something unexpected, especially halfway through a multi-step operation |
| Repeated or interrupted use | Call it twice; stop it midway and start again; data written by an older version; caches that go stale |
| Ordering and concurrency | Two calls at once, events arriving out of order, a retry after a partial success |
| Configuration | Unset, set to the wrong value, set in an old format, conflicting settings, different environments or modes |
| Limits | Size caps, rate limits, long-running operations, many items |
| Compatibility | Older callers or clients, previously saved formats, other places that call the changed code |
| The fix itself | Revert it in a scratch copy: does the original bug come back? If not, the fix or its test isn't doing what it should |

## 3. Pick and rank the attacks

Write each attack as one line: *area · what you'll do · which claim it threatens*. Rank by **how likely × how bad**, then favor the cheaper ones. Run the top of the list:

| Depth | Attacks | When |
| --- | --- | --- |
| quick | about 3 | Small changes, or a re-run after fixes |
| normal (default) | about 6 | Most changes |
| deep | 10 or more | Risky changes, only when asked |

If the change adds a new check on input, include at least one attack on data that existed before the check did, read back through each path users really take to it (the next call, a reload, a restart, an upgrade).

Show the ranked list in a few lines, then start running. Pause only if an attack needs approval under the safety rules.

## 4. Run each attack

Use the smallest experiment that can settle it: a throwaway unit test, a short script, or running the code with specific input. **Go through the same path a real user takes.** If you can only exercise a stand-in (a different function, a simplified setup, one environment out of several), say which in the result.

For each attack, record:

- the exact command or steps, and the input;
- the path it went through, if that's a stand-in;
- what you expected, and what actually happened (trimmed output);
- **the result on the base branch too**, if it failed. A failure that also happens without the change is old, not new.

When the result isn't clear, refine the experiment once. If it's still unclear, mark it unsettled and move on.

## 5. Judge

Give each attack one result:

- **survived**: the change did the right thing on the path users take.
- **failed (new)**: this change introduced the failure, or the change claims to handle it and doesn't.
- **failed (old)**: it fails on the base branch too.
- **unsettled**: couldn't be settled locally, or was only run through a stand-in. Say what would settle it (the path users really take, a real cloud service, production-scale data, and so on).

A survived result from a stand-in is unsettled, not survived. Don't turn "the stand-in was fine" into "this can't happen".

An error message or doc that tells someone to do something harmful (irreversible, loses data) counts as a failure even when the code itself works.

For each failure, decide **whether it matters**: how someone would end up there, how often, and how bad it is for them (a crash, wrong data, a confusing message, nothing visible). Don't inflate it. A crash on an input nobody can send is a nit. Don't deflate it either: matching how something else already behaves isn't a reason to rate a failure lower; judge it by the cost to the person who hits it (extra restarts, repeated work).

## 6. Shrink the failures that matter

For each failure that matters, cut it down to the smallest reproduction: the fewest steps and the simplest input. Write it as a test that fails now and would pass once fixed. Propose that test; don't add it to the change.

## 7. Report

Lead with a one-line verdict: "Survived all 6 attacks", or "2 new failures worth fixing before merge". Then:

1. **Failures that matter**: numbered. Each has the claim it breaks, the minimal repro (commands and input), what the user would see, the base-branch comparison, and a suggested fix direction in one line.
2. **All attacks**: a table with columns *# · area · attack · result · matters?*
3. **Not tested**: what couldn't be checked locally, and why.
4. **Cleanup**: what was removed or restored.

Report in chat. Write it to a file or post it on a PR only when asked.
