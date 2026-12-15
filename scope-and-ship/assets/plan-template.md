<!-- Fictional example: replace every value, then delete this comment. Keep the headings and their order; drop only empty sections and renumber the rest. -->

# CSV export for the reports page: on track for review Thu Mar 12

Users can download any report as CSV. Mirrors the existing PDF export, which already streams rows; the new pieces are a CSV writer and a download button. Review-ready Thursday so it ships in the Mar 16 release.

**Pinned:** [#412 CSV writer](https://example.com/pr/412) · [#415 Download button](https://example.com/pr/415) · `npm test -- reports/csv` · [Spec](https://example.com/spec/exports)

**On this page:** [1. Overview](#1-overview) · [2. Pull requests and work items](#2-pull-requests-and-work-items) · [3. Steps](#3-steps) · [4. Schedule](#4-schedule) · [5. Status log](#5-status-log) · [6. Follow-ups](#6-follow-ups) · [7. Decisions](#7-decisions) · [8. Open questions](#8-open-questions) · [9. Quick reference](#9-quick-reference) · [10. How to take over](#10-how-to-take-over)

## 1. Overview

| Deadline | Where it stands | Steps |
| --- | --- | --- |
| **Thu Mar 12**: both PRs open, tests green, review requested | ◐ On track: writer half done, button not started | 1 of 6 done, 1 in progress |

**Done when**

- Any report downloads as a CSV that opens in a spreadsheet with the same rows as the screen
- Cells with commas, quotes and newlines round-trip unchanged

**In scope:** CSV writer; download button on the reports page.
**Not in scope:** export from the dashboard (follow-up A); scheduled email exports (another team).

## 2. Pull requests and work items

A two-PR stack, merged bottom first. After 1 merges, rebase 2 onto `main`.

```text
  ☐ 2  #415 Download button   (not opened)
  ◐ 1  #412 CSV writer        (in review)
  ── main
```

| Order | Item | State | Based on | Owner | Notes |
| --- | --- | --- | --- | --- | --- |
| 1 | [#412](https://example.com/pr/412) CSV writer | ◐ in review | `main` | Sam (review: Priya) | Writer and tests; no UI |
| 2 | [#415](https://example.com/pr/415) Download button | ☐ not opened | #412 | Sam (review: Priya) | Button, route flag, e2e test |

**Related:** [#300](https://example.com/pr/300) PDF export, the shape being copied.

## 3. Steps

### Runs in parallel

Steps in the same wave wait on nothing unfinished, so they can run at the same time (∥). **Critical** steps form the longest chain and set the finish date.

| Wave | Runs together | Waits on |
| --- | --- | --- |
| 1 | ✓ 1 Spike the row stream (Claude, critical) ∥ ☐ 3 Read docs and design (Sam) | nothing |
| 2 | ◐ 2 CSV writer and tests (Claude, critical) | 1 |
| 3 | ☐ 4 Download button and e2e test (Claude, critical) | 2, 3 |
| 4 | ☐ 5 Open both PRs (Sam, critical) | 2, 4 |
| 5 | ☐ 6 Review both PRs (Priya, critical) | 5 |

### All steps

☐ to do · ◐ in progress · ✓ done

| # | Status | Owner | Step | Detail | After |
| --- | --- | --- | --- | --- | --- |
| 1 | ✓ | Claude | Spike the row stream | Done Mon: rows arrive in order; 10k rows in 1.2 s | |
| 2 | ◐ | Claude | CSV writer and tests (#412) | Quoting, commas, newlines, empty reports | 1 |
| 3 | ☐ | Sam | Read the export docs and button design | | |
| 4 | ☐ | Claude | Download button and e2e test (#415) | | 2, 3 |
| 5 | ☐ | Sam | Open both PRs | Claude drafts the descriptions | 2, 4 |
| 6 | ☐ | Priya | Review both PRs | About one day turnaround | 5 |

## 4. Schedule

One row per owner, so parallel work sits in the same column. ◆ learning or risk · ■ building or checking · ○ coordination or review

| Owner | Mon Mar 9: answer the unknown | Tue Mar 10: build | Wed Mar 11: ship for review | **Thu Mar 12: review (deadline)** |
| --- | --- | --- | --- | --- |
| Claude | ◆ ✓ 1 Spike · ■ ◐ 2 Writer | ■ ◐ 2 Writer, edge cases | ■ ☐ 4 Button, e2e test | |
| Sam | | ◆ ☐ 3 Docs and design | ○ ☐ 5 Open both PRs | |
| Priya | | | | ○ ☐ 6 Review |

> **Cut order.** If behind on Wednesday afternoon, cut in this order: (1) the e2e test moves to a follow-up, (2) the button ships behind a setting that stays off. Never skip the quoting tests or the review.

<details>
<summary><b>Tue Mar 10: build</b> (2 tasks)</summary>

- ✓ **Writer**: `src/reports/csv.ts`, streams rows from `exportRows()`.
- ◐ **Edge cases**: commas, quotes and newlines in a cell; an empty report writes only the header.

</details>

## 5. Status log

Newest first. Add an entry; never edit an old one.

**Tue Mar 10:** spike done; writer half built, 14 tests pass on `csv-export` at `a1b2c3d`. **Left:** edge cases, the button, both PRs.

<details>
<summary>Earlier entries (1)</summary>

**Mon Mar 9:** plan written. The PDF row stream works for CSV, so no new data path is needed. **Left:** everything after step 1.

</details>

## 6. Follow-ups

<details>
<summary>☐ <b>A: export from the dashboard too</b>: asked for in review; separate PR after #415 ships</summary>

- **Where it comes from:** Priya's review of #412.
- **Shaped change:** reuse the writer; add the button to `Dashboard.tsx`.
- **How to prove it:** the e2e export test, pointed at the dashboard.

</details>

## 7. Decisions

| Decision | Chosen | Why | Decided by |
| --- | --- | --- | --- |
| Reuse the PDF export route | Add `format=csv` to the existing route | It already handles auth and streaming | Same as PDF |
| UTF-8 with a byte-order mark | So spreadsheets open accented names correctly | Excel misreads plain UTF-8 | Sam |

## 8. Open questions

| Question | Ask | Ask by | Default until answered |
| --- | --- | --- | --- |
| Max rows per export? | Priya | Wed Mar 11 | 100k, matching PDF |

## 9. Quick reference

### Commands

```sh
npm test -- reports/csv
npm run e2e -- export.spec.ts
```

### Key files and places

| Where | What it is |
| --- | --- |
| `src/reports/csv.ts` | The CSV writer |
| `src/reports/export.ts` | `exportRows()`, shared with PDF |

### Links

- [Spec: report exports](https://example.com/spec/exports)
- [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180): the CSV format

<details>
<summary><b>Gotchas</b> (1)</summary>

| You'd expect | Actually |
| --- | --- |
| Rows come back sorted | Only when the report has a sort; otherwise insertion order |

</details>

<details>
<summary><b>Terms</b> (1)</summary>

| Term | Meaning |
| --- | --- |
| Row stream | The async iterator `exportRows()` returns |

</details>

<details>
<summary><b>Setup</b></summary>

1. `npm install`
2. Seed a report with `npm run seed:reports`

</details>

<details>
<summary><b>Diagram: how an export flows</b></summary>

```mermaid
flowchart LR
  Button --> Route[Export route] --> Stream[Row stream]
  Stream --> PDF[PDF writer]
  Stream --> CSV[CSV writer, new]
```

</details>

## 10. How to take over

<details>
<summary>Read this before picking up the work</summary>

1. Read the overview, the PR stack and the newest status entry.
2. `git status` on branch `csv-export`; run the commands in Quick reference.
3. Pick up the first ☐ in Steps and add a status entry when anything changes.

**Working rules**

- Sam commits, pushes and opens PRs; Claude stops at "ready to commit".
- Tests run with `npm test`, never against production data.

</details>

_Updated Tue Mar 10._
