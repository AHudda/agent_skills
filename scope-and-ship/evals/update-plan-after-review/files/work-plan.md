# Dark mode for the mobile app: in review by Fri Jan 15

Adds a dark theme to the React Native app on iOS and Android. Extends the existing light design tokens with a dark set and moves hard-coded colors onto tokens. Review-ready Friday; Jordan reviews.

## Steps

Marks: ☐ to do · ◐ in progress · ✓ done

| # | Status | Owner | Step | Detail |
| --- | --- | --- | --- | --- |
| 1 | ✓ | Claude | Spike: count and classify hard-coded colors | Done Mon: 41 screens, 212 literals; 180 map to existing tokens. |
| 2 | ✓ | Claude | Dark token set and theme provider | Done Tue: `theme/dark.ts`, provider reads the system setting. |
| 3 | ✓ | Alex | Move screens onto tokens | Done Wed: all 41 screens; snapshot tests updated. |
| 4 | ✓ | Alex | Open the PR | Done Wed: [#88](https://example.com/pr/88). |
| 5 | ◐ | Jordan | Review | Requested Wed afternoon. |

## Current status

- **Wed Jan 13:** PR #88 open with all 41 screens on tokens; 312 tests pass on iOS and Android simulators. **Left:** Jordan's review.
- **Mon Jan 11:** spike done; 180 of 212 color literals map to existing tokens, the other 32 need new dark-only tokens. **Left:** tokens, screens, PR.

## Decisions not in the request

| Decision | Chosen | Why |
| --- | --- | --- |
| Follow the system setting | No in-app toggle in this PR | Smallest change; a toggle can follow. |

## Open questions

| Question | Ask | Default until answered |
| --- | --- | --- |
| Ship to everyone at once? | Jordan | Yes, everyone on the next release |
