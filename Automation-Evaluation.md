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
2. **The review reminder has never had to ping anyone.** It ran 18 times and posted no comments, because every PR got its first review well inside 6 hours: PR #4 in 12 minutes, PR #5 in 7 minutes, PR #6 in 1 hour 54 minutes. It is cheap (9 s), but so far it has not changed anything. Keep watching; if it still never fires by Sprint 4, it is a candidate to drop.
3. **Scheduled runs are not reliable on time.** The reminder is scheduled every hour but ran 18 times in 5 days. GitHub delays and skips scheduled jobs on low-activity repositories. This matters only if we start relying on it.
4. **CI has not failed yet.** 9 runs, 9 passes. That does not prove it is useless: in the first half the smoke test caught a game that compiled but would not start. It means we have no second-half evidence yet either way.
5. **Unit tests are not yet a required check.** The job exists only on PR #6. After PR #6 merges, `Unit tests` is added to the required checks on main.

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
