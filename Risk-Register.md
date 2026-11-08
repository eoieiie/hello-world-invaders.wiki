# Risk Register

Owner: Byeongjoo. v1, Nov 8. Updated every Monday: new risks, and whether each risk actually happened.

Likelihood and impact: H (high), M (medium), L (low).

| # | Risk | Likelihood | Impact | Response | Owner | Happened? |
|---|---|---|---|---|---|---|
| R1 | Work piles up on a few people again, as in the first half, and nobody says so | M | H | Everyone logs actual hours. Weekly table per person; over 7.5 h or under 4.5 h for two sprints means work is moved at planning | Byeongjoo | Too early to tell. As of Nov 6, 8 of 13 Done items had no actual hours, so the data is not there yet |
| R2 | Eight people change the same shared files (GameScreen, DrawManager, Screen) and break each other's work | M | H | Hyeokjun reviews shared-file PRs (CODEOWNERS, PR #7). Items that touch the same file are linked at planning | Hyeokjun | Not yet |
| R3 | Screen rules drift again: footer and colours fixed and lost three times in the first half | H | M | Screen Rules page; screen PRs routed to Jaeone (PR #7); screenshots required in screen PRs | Jaeone | Happened in the first half. Shop footer fixed again in PR #5 |
| R4 | Unit tests stay a token gesture: one test exists, logic changes merge without tests | M | H | Unit tests become a required check after PR #6. Sprint 3 exit criterion: at least two tests per developer, technique marked in Test Records | Yongtae | One JUnit test so far (PR #6, not merged) |
| R5 | Sprint 2 scope is too big (augment system, enemy dives, new stages) and features are unfinished at the Dec 4 freeze | M | M | Items over 4 h are split. Sprint 2 favours small, testable fixes. Unfinished items are carried over with a reason, not hidden | Byeongjoo, Junwoo | Not yet |
| R6 | Automation stops running without anyone noticing | M | M | Weekly check of skipped and failed runs in Automation Evaluation | Byeongjoo | Happened Nov 3 (three workflows skipped). Fixed in eddfb39 |
| R7 | Friday checks and Monday updates are missed, so progress is invisible again (midterm feedback) | M | M | Changyong reminds by name at 22:30 Friday; missed updates are noted in the weekly update | Changyong | Partly: on Nov 6 at 22:33 four people, including Byeongjoo, had not posted yet |
| R8 | Free plan limits block us: Jira is at 10 of 10 users, and the Jira automation has 100 runs a month | L | M | One Jira rule only. Check the run count before adding anything. No paid upgrade | Byeongjoo | Not yet |
| R9 | A reviewer is busy and a PR waits, blocking the author | M | L | First review within 24 hours; swap in Slack beforehand if you cannot. Review wait is measured weekly | Byeongjoo | Not yet. First reviews so far: 12 min, 7 min, 1 h 54 min |

## Changes

- Nov 8: v1 with nine risks.
