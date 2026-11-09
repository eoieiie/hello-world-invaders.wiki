# Metrics

Owner: Byeongjoo. Updated every Monday by 23:00. Numbers come from Jira (estimates and logged hours) and GitHub (pull requests and Actions runs). Anything not recorded says so.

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
