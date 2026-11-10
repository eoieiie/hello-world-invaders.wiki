# Final Presentation Plan

Owner: Byeongjoo (HW-86). Draft, Nov 10. The presentation is on Dec 8. This page says what story we will tell and which records each of us keeps, so nothing has to be rebuilt in the last week.

## The message in one line

In the first half we adopted tools. In the second half we checked whether they actually work for our team, and kept, changed or dropped them based on our own records.

## The story

| # | What we say | The record that shows it |
|---|---|---|
| 1 | First half: we tried something, it broke, we fixed it, and it broke again | The screen footer was fixed and lost three times. CI passed while the game did not start |
| 2 | What was really wrong: decisions were not written down, progress was not visible, and work was split into large, uneven pieces | Midterm feedback |
| 3 | What we decided, and why: Jira with hour estimates, a weekly output per role, small PRs, required checks | Decision Log, Working Agreement |
| 4 | What got better: progress became visible | Sprint 1: 36 of 36 items done, 11 PRs from 7 people, every PR reviewed |
| 5 | What went wrong: with nine people working in parallel, direction drifted, and pulling it together took effort | Duplicate items, Done items without hours, uneven check-ins |
| 6 | What we changed: ways to see each other's work | Automatic review requests, the Jira key check, review rotation, weekly metrics, [[Experiments]] |
| 7 | What we learned: in a nine-person team, how work is divided and how we track each other matter most. With AI making code and documents faster to produce, this matters even more. Decisions, checking and tracking stay with people | Metrics before and after each change |
| 8 | What we recommend: the practices we keep, change and drop, each with the record behind it | [[Automation Evaluation]], [[Risk Register]], [[Quality Metrics]], [[Test Records]] |

Part 8 answers the project problem from Week 3: a specific best-practice proposal backed by what we actually tried.

## What each role keeps as we go

| Who | Keep this | Where |
|---|---|---|
| Junwoo | Backlog order and acceptance criteria per sprint, demo order | Jira, [[Sprint Log]] |
| Hyeokjun | Shared-file reviews; the refactoring of the most complex methods, with numbers before and after | PRs, [[Quality Metrics]] |
| Yongtae | Test records with the technique and the Jira key; the coverage report | [[Test Records]] |
| Myeongho | Quality numbers before and after, measured the same way | [[Quality Metrics]] |
| Jaeone | Screen PR checks and screen rule decisions | PRs, [[Screen Rules]], [[Decision Log]] |
| Taehyun | One bug traced from report to regression test | Jira bug, PR, [[Test Records]] |
| Junhyeok | One release per sprint with notes | Releases, [[Release Notes]] |
| Changyong | Meeting notes, weekly updates, chat backups | [[Sprint Log]], [[Weekly Updates]] |
| Byeongjoo | Metrics, risks, automation keep or drop, experiments, decisions | [[Metrics]], [[Risk Register]], [[Automation Evaluation]], [[Experiments]] |

## What everyone can do from now

1. Log actual hours when you close an item. Parts 4, 5 and 7 are built from them.
2. When something goes wrong, write one line in the PR or the Sprint Log: what happened and what we changed. Failures count, and they are the most convincing part of the story.
3. If you use AI for code, a review or a document, check it yourself before you post it, and be ready to explain every line in review.

## Dates

| Date | What |
|---|---|
| Nov 24 | Feature freeze |
| Dec 1 | Final release, quality measured again, keep or drop decided for each automation |
| Dec 4 | Slide draft and one rehearsal (plan) |
| Dec 8 | Presentation |
