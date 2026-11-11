# Risk Register

Owner: Byeongjoo. v1, Nov 8; updated Nov 10. Updated every Monday: new risks, and whether each risk actually happened.

Likelihood and impact: H (high), M (medium), L (low).

| # | Risk | Likelihood | Impact | Response | Owner | Happened? |
|---|---|---|---|---|---|---|
| R1 | Work piles up on a few people again, as in the first half, and nobody says so | M | H | Everyone logs actual hours. Weekly table per person; over 7.5 h or under 4.5 h for two sprints means work is moved at planning | Byeongjoo | Too early to tell. Sprint 1 closed with 9 of 35 Done items without hours (HW-73 was a duplicate), so the workload table is incomplete. Logging hours at planning is now experiment E3 |
| R2 | Eight people change the same shared files (GameScreen, DrawManager, Screen) and break each other's work | M | H | Hyeokjun reviews shared-file PRs (CODEOWNERS, PR #7). Items that touch the same file are linked at planning | Hyeokjun | Not yet |
| R3 | Screen rules drift again: footer and colours fixed and lost three times in the first half | H | M | Screen Rules page; screen PRs routed to Jaeone (PR #7); screenshots required in screen PRs | Jaeone | Happened in the first half. Shop footer fixed again in PR #5 |
| R4 | Unit tests stay a token gesture: one test exists, logic changes merge without tests | M | H | Unit tests become a required check after PR #6. Sprint 3 exit criterion: at least two tests per developer, technique marked in Test Records | Yongtae | PR #6 merged Nov 9 and Unit tests is now a required check on main. Still one JUnit test |
| R5 | Scope is too big (augment system, enemy dives, new stages) and features are unfinished at the Nov 24 freeze | H | M | Items over 4 h are split. Sprint 2 favours small, testable fixes. Unfinished items are carried over with a reason, not hidden | Byeongjoo, Junwoo | Not yet. Likelihood raised on Nov 10, when the freeze moved from Dec 4 to Nov 24 (Decision Log) |
| R6 | Automation stops running without anyone noticing | M | M | Weekly check of skipped and failed runs in Automation Evaluation | Byeongjoo | Happened Nov 3 (three workflows skipped). Fixed in eddfb39 |
| R7 | Friday checks and Monday updates are missed, so progress is invisible again (midterm feedback) | M | M | Changyong reminds by name at 22:30 Friday; missed updates are noted in the weekly update | Changyong | Partly: Sprint 1 ended with 8 of 9 Friday check-ins |
| R8 | Free plan limits block us: Jira is at 10 of 10 users, and the Jira automation has 100 runs a month | L | M | One Jira rule only. Check the run count before adding anything. No paid upgrade | Byeongjoo | Not yet |
| R9 | A reviewer is busy and a PR waits, blocking the author | M | L | First review within 24 hours; swap in Slack beforehand if you cannot. Review wait is measured weekly | Byeongjoo | Not yet. Sprint 1 first reviews: median about 2 h, longest 12.3 h |
| R10 | CI fails for a reason outside our code (a download) and blocks every PR, now that Unit tests is required | M | H | Cache Gradle and let the wrapper retry (PR #15, HW-82). Re-run once before looking for a code cause | Byeongjoo | Happened Nov 9: Unit tests failed three times on main (HTTP 504, then timeouts) while build and smoke passed. PR #15 merged Nov 12 |

## Changes

- Nov 8: v1 with nine risks.
- Nov 10: R10 added after it happened. R1, R4, R5, R7 and R9 updated.
