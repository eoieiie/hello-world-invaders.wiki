# Metrics

Owner: Byeongjoo. Updated every Monday by 23:00. Numbers come from Jira (estimates and logged hours) and GitHub (pull requests and Actions runs). Anything not recorded says so.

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
