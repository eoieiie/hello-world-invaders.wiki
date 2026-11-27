# Automation Evaluation

Owner: Byeongjoo. Updated every Monday. In Sprint 4 we decide, check by check, what to keep, change or drop.

Numbers come from the GitHub Actions run history and the pull requests themselves. Anything we could not check from a record says "not checked".

## Current numbers (Nov 3 to Nov 8, 09:45 KST)

| Automation | What it does | Runs | Failed | Real problems caught | False alarms | Avg run time |
|---|---|---|---|---|---|---|
| CI: build | Compiles the game | 9 | 0 | 0 | 0 | 33 s (whole CI workflow) |
| CI: smoke | Runs the game for 10 s on a virtual display | same runs as CI | 0 | 0 | 0 | included above |
| CI: unit tests | Runs JUnit through Gradle | 1 (PR #6, not merged yet) | 0 | 0 | 0 | included above |
| PR title | Checks the `type: subject` format | 9 | 1 | 1 | 0 | 6 s |
| Review reminder | Pings reviewers after 6 h without a review | 18 | 0 | n/a | 0 | 9 s |
| Release | Builds and publishes the jar on every merge | 4 | 0 (1 skipped) | n/a | 0 | 40 s |
| Jira rule: PR merged → Done | Moves the Jira item when its PR merges | Confirmed working on Nov 12 (HW-82 moved to Done by "Automation for Jira" about 1 min after PR #15 merged). Monthly count not checked yet | 0 | n/a | 0 seen | about 1 min after merge |

## What the records show

1. **PR title caught one real problem.** PR #6 was opened with GitHub's default title "Hello world/hw 23 junit ci". The check failed, and the title was changed to `test: add JUnit setup and CI integration` 26 seconds later. Without the check this would have become the commit title on main. [Failed run](https://github.com/eoieiie/hello-world-invaders/actions/runs/42210163647)
2. **The review reminder has never had to ping anyone.** It ran 18 times and posted no comments, because every PR got its first review well inside 6 hours: PR #4 in 12 minutes, PR #5 in 7 minutes, PR #6 in 1 hour 54 minutes. It is cheap (9 s), but so far it has not changed anything. Keep watching; if it still never fires by Sprint 4, it is a candidate to drop. **Corrected on Nov 27: it was in dry-run mode the whole time, see Update, Nov 27.**
3. **Scheduled runs are not reliable on time.** The reminder is scheduled every hour but ran 18 times in 5 days. GitHub delays and skips scheduled jobs on low-activity repositories. This matters only if we start relying on it.
4. **CI has not failed yet.** 9 runs, 9 passes. That does not prove it is useless: in the first half the smoke test caught a game that compiled but would not start. It means we have no second-half evidence yet either way.
5. **Unit tests are not yet a required check.** The job exists only on PR #6. After PR #6 merges, `Unit tests` is added to the required checks on main.

## Numbers on Nov 27 (Nov 3 to Nov 27, 18:30 KST)

| Automation | Runs | Failed | Real problems caught | False alarms | Median run time |
|---|---|---|---|---|---|
| CI: build, smoke, unit tests | 124 | 1 | 0 | 1 (Nov 9, download timeout) | 35 s |
| PR title: title format, Jira key, branch name | 176 | 3 | 3 | 0 | 6 s |
| Review reminder | 81 | 0 | 0, it never posted (dry run) | 0 | 9 s |
| Release | 43 | 0 (1 skipped, 2 cancelled) | n/a | 0 | 33 s |
| Method complexity (PMD, advisory, since Nov 21) | 9, on 6 PRs | 0 | 2 PRs flagged | 0 seen | 13 s |
| Jira rule: PR merged → Done | 123 of the 150 free steps used this cycle | 0 seen | n/a | 0 seen | about 1 min after merge |

## Update, Nov 27

1. **The review reminder was never switched on in this repository.** The workflow only posts when the repository variable `PR_REMINDER_ENABLED` is `true`. Variables are repository settings, so this one was left behind when we moved on Nov 3, and the workflow has run in dry-run mode since: green on every run, nothing posted. The logs show what it would have sent, for example #18 on Nov 13 (that PR waited 57.6 h in all for its first review) and #37, #40, #41 and #42 on Nov 22. Point 2 above, "has never had to ping anyone", was right on Nov 8 and wrong from Sprint 2 on. We read "81 runs, 0 failed" as "working". To decide by Dec 1: set the variable, or drop the workflow.
2. **CI has not failed on a test yet.** 124 runs, one failure, and that was the Nov 9 download timeout. PR descriptions report local test runs, so failures are probably caught before the push; no record shows them. What CI has given us so far is the guarantee that main builds, starts and passes its tests (112 on v0.3.0), not a list of caught bugs.
3. **PR title failed three times and all three were real:** GitHub's default title on #6, a lowercase Jira key in the branch name on #39 (reopened as #42), and `feat:add` without a space on #42. Each was fixed by the author. `title` is not one of the required checks (build, smoke, Unit tests), so it warns but does not block.
4. **A merge rule blocked an approved PR and the cause was misread.** #47 was approved on Nov 26 with every check green and stayed blocked. It was first put down to the branch being one commit behind main, but branches do not have to be up to date, and #50 was in the same state and mergeable. The cause was "conversations must be resolved": the approval text had been written as a line comment, which opens a conversation. Approvals go in the review box, or the thread is resolved.
5. **The Jira rule is close to the free limit.** The limit is 150 automation steps per cycle, not 100 runs as the Risk Register said. A merge that moves an item costs 3 steps. 123 are used and the cycle resets on Dec 3, so about 9 merges are left. If the rule pauses, items are moved to Done by hand. No paid upgrade.
6. **Method complexity (PR #41) is advisory and has changed one PR so far.** On #48 two new methods came in at 11 and were split again in a follow-up commit. On #47 it reports one method at 13 while the author's count is 7; the #47 review notes that the two tools count switch cases differently, so the bot's numbers are not compared with [[Quality Metrics]].

## Update, Nov 12

- Gradle cache (PR #15, merged Nov 12): a re-run of Unit tests on the PR restored the cache (about 135 MB) and skipped the Gradle download; the job took 24 s instead of 31 s. Main's first run after the merge downloaded Gradle once and saved its own cache, which every PR can now restore. Tracked as experiment E2.
- The Jira rule was checked for the first time: it moved HW-82 to Done when PR #15 merged.

## Update, Nov 10

- Unit tests became a required check on main on Nov 9, after PR #6 merged.
- The first CI failure in the second half was not a code problem but a download problem (see Incidents). A required check that can fail for outside reasons blocks everyone, so it is fixed before anything else.

## Update, Nov 9

- Jira key check (part of PR title) added on Nov 9 in PR #7. Runs and catches are counted from next week.
- CODEOWNERS now requests Jaeone for screen files and Hyeokjun for shared files. Whether this shortens review wait is checked in the Sprint 2 metrics.
- Lesson: a human review found a hole in a new automated check before it went live. The check alone would not have told us.

## Incidents

| Date | What happened | How we found it | Fix |
|---|---|---|---|
| Nov 3 | After moving to the new repository, three workflows (PR title, review reminder, release) were still guarded to the old repository name, so they were skipped without any error | Release showed "skipped" on the import commit | eddfb39 |
| Nov 6 | PR #6 branch used a lowercase key (`hw-23`), which Jira does not link | Code review | PR #7 adds a Jira key check (HW-77), merged Nov 9 |
| Nov 9 | Unit tests failed three times on main because the Gradle distribution download returned HTTP 504 and then timed out. Not caused by our code: build and smoke passed | Junhyeok, while verifying v0.1.0 | PR #15 caches Gradle and lets the wrapper retry (HW-82). Tracked as experiment E2 |
| Nov 8 | The new Jira key check would have passed an untouched PR template, because the template comment contains the example key `HW-12` | Jaeone ran the check against the template while reviewing PR #7 | HTML comments are stripped before the check (c12b0cd) |
| Nov 26 to 27 | #47 was approved and green but stayed blocked for more than a day. The approving review was written as a line comment, and "conversations must be resolved" is on | Looking at the PR's merge state and review threads on Nov 27, after "behind main" was ruled out | The author resolves the thread. Approvals are written in the review box |
| Nov 3 to 27 | The review reminder ran 81 times in dry-run mode. Its on/off switch is a repository variable that was never set in the new repository | Counting bot comments for the final evidence on Nov 27: there were none, although #18 and #37 had each waited more than 40 h for a first review | To decide by Dec 1: set `PR_REMINDER_ENABLED` or drop the workflow |

## Setup time

| Automation | Setup time |
|---|---|
| CI, PR title, reminder, release | Built in the first half; time was not recorded |
| Nov 3 repository move fix | Not recorded |
| Unit tests in CI (PR #6) | See HW-22 and HW-23 actual hours |
| Jira key check and CODEOWNERS (PR #7) | See HW-77 actual hours |

From now on, setup time is the actual hours on the Jira item that adds or changes the automation.

## Not added on purpose

- **Jenkins:** needs a server we would have to run and maintain. GitHub Actions already runs build, smoke and tests on every PR.
- **Docker:** the game runs on plain Java 17; nothing in our setup currently differs between machines enough to need it.

New automation needs an experiment card first (what problem it reduces, how we measure it). See [[Experiments]].
