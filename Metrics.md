# Metrics

Owner: Byeongjoo. Updated every Monday by 23:00. Numbers come from Jira (estimates and logged hours) and GitHub (pull requests and Actions runs). Anything not recorded says so.

## Sprint 3 (Nov 17 to Nov 24), read on Nov 27, 18:30 KST

Sprint 3 closed on Nov 24 with 21 of 24 items Done. Three were moved to Sprint 4: HW-86 (Byeongjoo), HW-113 (Jaeone, review log) and HW-120 (Junhyeok, v0.3.0 release). The feature freeze held on Nov 24, 09:00. The last feature PR (#45) was approved before the freeze and merged at 11:50.

### Pull requests opened in Sprint 3

| PR | Author | First review after | Merged after | Changed lines |
|---|---|---|---|---|
| #32 | Junhyeok | 90.3 h (18.6 h after it left draft) | 143.4 h | 318 |
| #33 | Taehyun | 14.1 h | 21.3 h | 286 |
| #34 | Jaeone | 0.2 h | 0.2 h | 2 |
| #35 | Byeongjoo | 0.1 h | 52.3 h | 311 |
| #36 | Jaeone | 15.2 h | 15.2 h | 259 |
| #37 | Junhyeok | 44.5 h | 63.5 h | 5 |
| #38 | Junhyeok | 63.8 h (0.4 h after it left draft) | 71.9 h | 35 |
| #39 | Yongtae | 2.1 h | closed, reopened as #42 | 290 |
| #40 | Junwoo | 16.5 h | 16.6 h | 172 |
| #41 | Myeongho | 21.1 h | 53.1 h | 209 |
| #42 | Yongtae | 8.3 h | 10.9 h | 295 |
| #43 | Hyeokjun | 0.1 h | 0.1 h | 151 |
| #44 | Junwoo | 3.8 h | 5.3 h | 360 |
| #45 | Changyong | 3.0 h | 44.9 h | 164 |
| #46 | Taehyun | 0.6 h | 0.6 h | 40 |

- 14 PRs merged, 1 closed: #39 used a lowercase key in its branch name and was reopened as #42. All nine people merged at least one PR opened this sprint.
- First review: median 11.2 h, longest 90.3 h. Counted the same way over every merged PR, Sprint 1 was 3.5 h and Sprint 2 was 6.0 h.
- **Missed the 24-hour rule once: #37 waited 44.5 h for its first review. The requested reviewer was Byeongjoo,** as with #18 in Sprint 2. #32 and #38 were drafts for most of their wait.
- First review to merge: median 4.9 h (Sprint 2: 19.7 h).
- PR size: median 191 changed lines, up from 54 in Sprint 2. Three PRs were over 300 lines (#32, #35, #44), none over 400.

### CI (Nov 17 to Nov 23)

| Workflow | Runs | Failed | Cause |
|---|---|---|---|
| CI (build, smoke, unit tests) | 45 | 0 | |
| PR title | 61 | 2 | #39: lowercase key in the branch name. #42: title typed as `feat:add`, without the space. Both fixed by the author |
| Release | 16 | 0 | |
| Review reminder | 22 | 0 | Dry run, see below |
| Method complexity (PMD, advisory, added Nov 21) | 1 | 0 | |

- No CI failure for the second sprint in a row. Sprint 2 ended at 38 runs, 0 failed.
- **The review reminder has never posted anything.** It only posts when the repository variable `PR_REMINDER_ENABLED` is set, and this repository has no variables: the setting did not come along when we moved repositories on Nov 3. The runs we opened (Nov 13, Nov 22, Nov 27) logged their reminders as `[Dry run]`, for example for #18 on Nov 13 and for #37, #40, #41 and #42 on Nov 22, and no PR has a reminder comment. Our Nov 8 reading, that it had never needed to ping anyone, stopped being true in Sprint 2. See [[Automation Evaluation]].

### Hours (read on Nov 27; each item is counted once, in the sprint where it was closed)

| Person | Sprint 1 estimate | Sprint 1 logged | Sprint 2 estimate | Sprint 2 logged | Sprint 3 estimate | Sprint 3 logged |
|---|---|---|---|---|---|---|
| Byeongjoo | 6.0 h | 5.0 h | 4.0 h | 4.0 h | 4.0 h | 4.7 h |
| Junwoo | 5.5 h | 3.4 h | 1.0 h | 0.4 h | 6.0 h | 2.0 h |
| Hyeokjun | 6.0 h | 5.3 h | 2.0 h | 2.0 h | 3.0 h | 2.0 h |
| Yongtae | 5.0 h | 4.0 h | 5.0 h | 3.5 h | 3.0 h | 3.0 h |
| Myeongho | 5.0 h | 0.0 h | 2.0 h | 3.0 h | 4.0 h | 1.0 h |
| Jaeone | 6.0 h | 4.3 h | 5.0 h | 3.7 h | 5.5 h | 5.7 h |
| Taehyun | 7.5 h | 5.2 h | 4.0 h | 1.0 h | 4.5 h | 3.9 h |
| Junhyeok | 5.5 h | 4.5 h | 3.0 h | 0.2 h | 4.5 h | 0.7 h |
| Changyong | 4.0 h | 2.5 h | 5.0 h | 4.0 h | 5.0 h | 2.0 h |
| Total | 50.5 h | 34.2 h | 31.0 h | 21.8 h | 39.5 h | 24.9 h |

- Numbers differ a little from the Sprint 2 table below, because items that were carried over (HW-86, HW-88, HW-96) are now counted where they were closed. HW-70 (Myeongho, boss stage, 2.0 h) and HW-81 (Junhyeok) were Done outside any sprint and are not in the table.
- Logged time was 68%, 70% and 63% of the estimate in Sprints 1, 2 and 3.
- Done items with hours: Sprint 1, 33 of 35; Sprint 2, 24 of 25; Sprint 3, 19 of 21 (HW-109 and HW-117 have none). At the close of Sprint 1 it was 26 of 35 (experiment E3).
- **The workload rule cannot be used as written.** It says to move work when someone is under 4.5 h or over 7.5 h for two sprints. Seven of nine people logged under 4.5 h in both Sprint 2 and Sprint 3, and nobody was over 7.5 h. Either the 6 h weekly plan is more than the work takes, or hours are under-logged: for example, 0.7 h is logged in Sprint 3 against two feature PRs (#32, #38). Jira alone cannot tell us which, so workload is read together with the table below.

### Merged PRs and reviews per person (Nov 3 to Nov 27, 18:20 KST)

| Person | Merged PRs | PRs reviewed |
|---|---|---|
| Yongtae | 4 | 20 |
| Hyeokjun | 4 | 13 |
| Jaeone | 7 | 13 |
| Byeongjoo | 4 | 10 |
| Taehyun | 6 | 5 |
| Changyong | 2 | 3 |
| Myeongho | 2 | 2 |
| Junwoo | 4 | 1 |
| Junhyeok | 8 | 1 |

- All 41 merged PRs had a review from someone else before merge.
- Reviews are uneven: three people did 46 of the 68 reviews, and two people reviewed one PR each. Authoring is spread more evenly, 2 to 8 merged PRs each. For the remaining PRs, reviews go first to the people with the fewest.

### Weekly check-ins

- Sprint 2 (Nov 13): 2 of 9 posted on Friday, 5 more over the weekend, 1 on Tuesday. One was not found in the channel.
- Sprint 3 (Nov 20): 6 of 9 posted on Friday, 2 more on Saturday. One was not found in the channel.

### Delivery

- v0.2.0 was published on Nov 16. v0.3.0 was published on Nov 25 from the freeze commit (3e5b4fa), one day after the sprint closed. It is the "before" point for the Sprint 4 quality comparison.
- Baseline on v0.3.0: 112 unit tests, line coverage 18.6%, branch coverage 11.5% (JaCoCo). Complexity numbers are on [[Quality Metrics]].
- The `latest` jar was rebuilt on every merge: 16 release runs, 0 failed.

---

## Sprint 2 (Nov 10 to Nov 17), read on Nov 16, 10:30 KST

### Pull requests opened in Sprint 2

| PR | Author | First review after | Merged after | Changed lines |
|---|---|---|---|---|
| #15 | Byeongjoo | 0.1 h | 27.5 h | 9 |
| #16 | Jaeone | 17.5 h | 17.5 h | 2 |
| #17 | Yongtae | 7.0 h | 7.1 h | 151 |
| #18 | Yongtae | 57.6 h | 77.6 h | 25 |
| #21 | Hyeokjun | 0.4 h | 0.5 h | 86 |
| #22 | Hyeokjun | 0.5 h | 0.9 h | 93 |
| #23 | Junhyeok | 0.1 h | 0.2 h | 159 |
| #24 | Jaeone | 18.2 h | 18.2 h | 4 |
| #25 | Jaeone | 7.3 h | 28.5 h | 5 |
| #26 | Byeongjoo | 0.9 h | open | 6 |
| #27 | Changyong | 0.1 h | open | 370 |
| #28 | Taehyun | 6.2 h | 6.2 h | 75 |
| #29 | Junwoo | 6.0 h | open | 95 |
| #30 | Taehyun | 10.1 h | open | 32 |

- 10 PRs merged, 4 open. Two (#19, #20) were closed and replaced by #21 and #22 within 15 minutes.
- Developers with a merged or open code PR this sprint: 7 of 8. Myeongho has none yet (HW-70 is in progress).
- First review: median 6.1 h (Sprint 1: about 2 h), longest 57.6 h.
- **Missed the 24-hour rule once: #18 waited 57.6 h for its first review. The requested reviewer was Byeongjoo.** Changyong reviewed it first. Review wait went up as PRs moved from two or three people to all eight.
- PR size: median 54 changed lines; one PR over 300 (#27, 370 lines, most of it tests).

### CI (Nov 10 to Nov 16)

| Workflow | Runs | Failed |
|---|---|---|
| CI (build, smoke, unit tests) | 29 | 0 |
| PR title | 48 | 0 |
| Release | 8 | 0 |
| Review reminder | 15 | 0 |

No CI failures this sprint, including no download failures since the Gradle cache (E2).

### Hours

| Person | Sprint 1 estimate | Sprint 1 logged | Sprint 2 estimate | Sprint 2 logged so far |
|---|---|---|---|---|
| Byeongjoo | 6.0 h | 5.0 h | 6.0 h | 3.8 h |
| Junwoo | 5.5 h | 3.4 h | 1.0 h | 0.4 h |
| Hyeokjun | 6.0 h | 5.3 h | 2.0 h | 2.0 h |
| Yongtae | 5.0 h | 4.0 h | 5.0 h | 3.5 h |
| Myeongho | 5.0 h | 0.0 h | 2.0 h | 3.0 h |
| Jaeone | 6.0 h | 4.3 h | 5.0 h | 3.7 h |
| Taehyun | 7.5 h | 5.2 h | 4.5 h | 1.2 h |
| Junhyeok | 5.5 h | 4.5 h | 2.0 h | 0.0 h |
| Changyong | 4.0 h | 0.0 h | 5.0 h | 0.0 h |

- Sprint 1 Done items still without hours: HW-29, HW-30, HW-31 (Changyong), HW-43, HW-44 (Myeongho). 30 of 35 now have hours (86%, up from 74% at sprint close).

### Baseline proposal for Sprint 3 planning (Nov 17)

1. **Estimates run high.** For the seven people with Sprint 1 hours, logged time was 76% of the estimate (31.7 h of 41.5 h).
2. **Sprint 2 was planned light.** Most people planned 2 to 5 h, below the 6 h agreement, because items were small bug fixes.
3. **Proposal:** keep 6 h per person per week, and at planning each person pulls items until their estimates add up to about 6 h. Re-check after Sprint 3 with three sprints of data, since two people have no logged hours yet.
4. Nobody is over 7.5 h, so no redistribution is needed now.

---

## Sprint 1 (Nov 3 to Nov 10), read on Nov 9, 15:45 KST

### Hours per person (Sprint 1 items)

| Person | Items | Done | Done but no hours logged | Estimated | Logged |
|---|---|---|---|---|---|
| Byeongjoo | 6 | 4 | 0 | 6.0 h | 3.5 h |
| Junwoo | 4 | 3 | 0 | 5.5 h | 3.4 h |
| Hyeokjun | 4 | 4 | 1 | 6.0 h | 4.3 h |
| Yongtae | 2 | 2 | 2 | 5.0 h | 0 h |
| Myeongho | 3 | 2 | 1 | 5.0 h | 0.03 h |
| Jaeone | 4 | 3 | 2 | 6.0 h | 1.3 h |
| Taehyun | 5 | 5 | 0 | 7.5 h | 5.2 h |
| Junhyeok | 4 | 0 | 0 | 5.5 h | 0 h |
| Changyong | 3 | 3 | 3 | 4.0 h | 0 h |

**Reading:** we cannot judge workload yet. 9 Done items have no hours logged, so "logged" is far below the real effort for Yongtae, Changyong, Jaeone and Myeongho. Junhyeok's four items are still open in Jira, although PRs #11 to #14 were opened today. The first thing to fix is logging, not redistribution. Planned vs actual is compared again after Sprint 2, when the baseline is set.

### Pull requests

| PR | Author | Opened (UTC) | First review after | Merged after |
|---|---|---|---|---|
| #4 | Taehyun | Nov 4 04:37 | 0.2 h | 11.1 h |
| #5 | Jaeone | Nov 6 09:18 | 0.1 h | 0.1 h |
| #6 | Yongtae | Nov 6 11:25 | 1.9 h | open (approved Nov 6) |
| #7 | Byeongjoo | Nov 8 00:43 | 11.9 h | 29.8 h |
| #8 | Taehyun | Nov 8 11:18 | 5.3 h | 5.3 h |
| #9 | Hyeokjun | Nov 8 16:37 | 12.3 h | 12.3 h |
| #10 | Junwoo | Nov 8 16:54 | 0.1 h | open |
| #11 to #14 | Junhyeok | Nov 9 04:16 | #12: 2.2 h, others not yet | open |

- Merged: 5 PRs (#4, #5, #7, #8, #9). Every merged PR had at least one review.
- First review: median about 2 hours, longest 12.3 hours. All within the 24-hour rule.
- **Bottleneck:** PR #6 (unit tests) has been approved and green since Nov 6 but is not merged. Jira already shows HW-23 as Done. Until it merges, unit tests do not run on main or on any other PR.

### CI (GitHub Actions, Nov 3 to Nov 9)

| Workflow | Runs | Failed | Cause |
|---|---|---|---|
| CI (build, smoke) | 23 | 0 | |
| PR title | 30 | 1 | PR #6 opened with GitHub's default title; fixed in 26 s |
| Release | 7 | 0 (1 skipped) | Skipped on the import commit, Nov 3 |
| Review reminder | 23 | 0 | Has not needed to ping anyone yet |

### Delivery

- Deployment frequency: the `latest` jar was published on every merge to main (5 merges). No fixed sprint version yet; release conventions approved today in PR #12.
- Change failure rate: no merge needed a follow-up fix this sprint, as far as Jira and GitHub show.
- Time to restore: no incident on main.

### Weekly check-ins

Friday check posted on time by 7 of 9. Hyeokjun posted on Nov 9. Junhyeok's was not found in the channel.
