# Working Agreement (second half, Nov 3 to Dec 8)

These are the team rules for the second half, set by the team leader. This page is the reference. When a rule changes, this page is updated first and then announced.
Everything we write on GitHub, Jira, the Wiki and Slack is in English.

---

## 0. Why we work this way

Feedback we received at the midterm presentation:

- With nine people there must have been issues with roles, ownership and workload, but they did not come to the surface.
- Weekly status updates were not regular yet.
- We did not show whether our automation was actually worth it, or how we judged it from its logs.
- Risks were analysed but did not happen; schedules were made but not kept. That is normal, and the process should be shown.
- A correct baseline takes about two weeks to establish. Do not produce it in one go and stop.
- Unit testing is required. Code review and code quality analysis are part of the evaluation.
- Do not pile on CI/CD that nobody uses.
- The activity report matters.

The second half is evaluated on the **development process**, not on the features. The areas are the Git workflow, the development process (agile), project management (planning, estimation, scheduling, progress tracking), software quality (complexity, code review), testing, and optionally CI/CD.
So we run the same weekly cycle five times: **plan, build, show, reflect, change**, and we keep every record.

### Why "everyone opens issues for what they want to do" is not agile

That is a personal to-do list. In this half we keep these five things:

1. The whole team works towards one **sprint goal**.
2. Work is picked **together** at planning, from an ordered **backlog**.
3. At the end of each sprint we show **working results**.
4. We look at **how we work**, pick one thing to change, and actually change it the next week.
5. Progress is shared **on fixed days**.

---

## 1. Who decides what

| Decision | Who |
|---|---|
| Sprint goal, priorities, changes to team rules | Byeongjoo (final call) |
| Backlog grooming, stories and acceptance criteria | Junwoo (following the direction set by Byeongjoo) |
| How to implement, estimate for your own work item | The assignee |
| Test approach, quality tools, release process | The owner compares options and proposes; Byeongjoo approves |

- If you disagree, say so in the Slack team channel or at the retrospective. Byeongjoo decides within 24 hours and the decision goes into the Decision Log.
- If a rule gets in your way, do not quietly break it. Propose a change at the retrospective. The record of why a rule changed is evaluation material in itself.

---

## 2. Roles and weekly hours

**Everyone spends about 6 hours a week**, not counting class time.
Non-code role work counts the same as code. People with more role work take fewer development items.

| Name | GitHub | Role | Role work | Development and tests | Rotation review | Total |
|---|---|---|---|---|---|---|
| Byeongjoo Hwang | eoieiie | Lead, process, CI/CD | 5h (direction and planning 2, metrics 1.5, automation 1.5) | 0h | 1h (CI and docs PRs) | 6h |
| Junwoo Kang | oofrog | Backlog owner | 2h | 3h | 1h | 6h |
| Hyeokjun Lee | Aninnom | Tech lead | 1.5h | 3.5h | 1h | 6h |
| Yongtae Kim | kyle891204 | Test lead | 1.5h | 3.5h | 1h | 6h |
| Myeongho Song | SongMyeongHo | Code quality lead | 1.5h | 3.5h | 1h | 6h |
| Jaeone Park | kyobak | Screen rules owner | 1h | 4h | 1h | 6h |
| Taehyun Bak | nuyh-99 | Bug triage | 1.5h | 3.5h | 1h | 6h |
| Junhyeok Han | junh000 | Release manager | 1h | 4h | 1h | 6h |
| Changyong Woo | samryong | Records and evidence | 2.5h | 2.5h | 1h | 6h |

- **Lead (Byeongjoo):** sets the sprint goal and priorities, runs the Tuesday meeting, reads the weekly metrics to spot overload and bottlenecks, and decides which automation stays or goes. The metrics include the four the industry uses for delivery performance: deployment frequency, lead time to merge, change failure rate (merges that needed a fix), and time to restore.
- **Backlog owner (Junwoo):** collects feature ideas and turns them into stories with acceptance criteria; sets the demo order for the sprint review.
- **Tech lead (Hyeokjun):** decides code structure; reviews every PR that touches shared files (Core, Screen, GameScreen, DrawManager); resolves conflicts between changes.
- **Test lead (Yongtae):** chooses how JUnit is set up; owns the test plan and the test record (which test verifies which Jira item).
- **Code quality lead (Myeongho):** chooses the static analysis tool and the review checklist; records complexity and warning counts every sprint.
- **Screen rules owner (Jaeone):** owns the shared screen rules (title, key hints, colours) and checks every PR that changes a screen.
- **Bug triage (Taehyun):** receives bug reports, reproduces them, files them as Jira bugs with a severity.
- **Release manager (Junhyeok):** tags a version and publishes the jar every sprint; writes the release notes.
- **Records and evidence (Changyong):** meeting notes, weekly update, Wiki upkeep; weekly backup of Slack and KakaoTalk for the activity report.

### What each role delivers every week

Role work is checked by **the output that appears at a fixed time each week**. No output means the role work was not done that week.

| Name | Weekly output | Due | Where |
|---|---|---|---|
| Byeongjoo | Sprint goal, one or two lines | Tuesday planning | Jira sprint goal |
| Byeongjoo | Weekly metrics table and a one-line reading (overload, bottleneck) | Mon 23:00 | Wiki Metrics |
| Byeongjoo | Risk register update (new risks, whether each actually happened) | Mon 23:00 | Wiki Risk Register |
| Byeongjoo | Automation evaluation update | Mon 23:00 | Wiki Automation Evaluation |
| Junwoo | Ordered backlog for the next sprint, acceptance criteria per story | Mon 22:00 | Jira backlog |
| Junwoo | Demo order for the sprint review | Before Tuesday class | Meeting notes |
| Hyeokjun | Reviews of shared-file PRs, dependencies between items | Ongoing, at planning | GitHub PRs, Jira links |
| Yongtae | Test record update (count, pass and fail) | Mon 22:00 | Wiki Test Records |
| Myeongho | Quality metrics (warnings, methods with complexity over 10) | Mon 22:00 | Wiki Quality Metrics |
| Jaeone | Screen PR checks (file a bug when a rule is broken) | Ongoing | GitHub PRs, Jira |
| Taehyun | Bug list update (new bugs, reproduction, severity) | Mon 22:00 | Jira bugs |
| Junhyeok | Version tag and release notes | Before Tuesday planning | GitHub Releases, Wiki |
| Changyong | Meeting notes | Tue 22:00 | Wiki Sprint Log |
| Changyong | Weekly update, reminder to anyone who missed the Friday check, Slack and KakaoTalk backup | Mon 23:00, Fri 22:30 | Wiki Weekly Updates, backup folder |

**Workload check:** at the end of every sprint we look at actual hours per person. If someone is above 7.5 hours or below 4.5 hours for two sprints in a row, work is redistributed at the next planning, and that decision is recorded.
Six hours is a starting value. We set it again at the third planning, using the first two weeks of actual data.

---

## 3. The weekly cycle

A sprint runs **one week, from Tuesday 09:00 to the next Tuesday 09:00**.

| When | What | Who | Output |
|---|---|---|---|
| Tue, 10 min in class | **Sprint review:** demo what was merged this week in the running game, one minute each | Junwoo runs it, everyone | Demo list (meeting notes) |
| Tue, 10 min in class | **Retrospective:** what went well, what did not, one thing to change | Byeongjoo runs it, everyone | The change, filed as a Jira item |
| Tue, 20 min in class | **Planning:** Byeongjoo states the goal, Junwoo shows the backlog order, everyone picks and estimates items | Everyone | New sprint started |
| Fri by 22:00 | **Mid-sprint check:** three lines in the Slack thread (done, next, blocked) | Everyone | Slack thread |
| Sun by 22:00 | Last time to open PRs for this sprint | Developers | Open PRs |
| Mon by 22:00 | Reviews and merges done, actual hours logged in Jira | Everyone | Done items |
| Mon by 23:00 | Weekly update posted on Slack and the Wiki | Changyong | Weekly Updates page |
| Mon by 23:00 | Metrics read, draft of the next sprint goal | Byeongjoo | Sprint goal draft |

- If you miss class, post your three lines in Slack and pick your items by Tuesday 12:00.
- The Friday check and the Monday weekly update are **never skipped**. This is exactly what the midterm feedback pointed out.

---

## 4. Work items (Jira)

Jira: https://helloworld-invaders.atlassian.net (space key HW)

- **All work starts from a Jira item**: code, documents, reviews, meeting preparation.
- **You create your own items, in your own words.** Nobody creates them for you. Jira records who created what and when.
- **Types:** Epic (created by the lead), Story (a feature from the player's point of view), Task (anything else), Bug, Subtask.
- **Story format:** `As a player, I want ..., so that ...`, with two to four lines of acceptance criteria.
- **Estimates are in hours**, in the Original Estimate field, in steps of 0.5 hours. Anything over 4 hours is split.
- **Estimation uses planning poker** at the planning meeting. Everyone shows a number at the same time; if numbers differ a lot, we hear why and vote again.
- **Actual time:** when you finish an item, log the time you actually spent. If it took longer than estimated, log it anyway. Wrong estimates are what the baseline is built from.
- **Statuses:** To Do, In Progress, In Review, Done.
  - At most two items In Progress per person.
  - Move your item to In Review yourself when you open the PR.
  - Jira moves it to Done automatically when the PR is merged.

### Definition of Done for a work item

An item is Done only when **all** of these hold. Merged is not the same as Done.

1. Every acceptance criterion is met.
2. If logic changed, unit tests were added and CI is green.
3. A reviewer left at least one comment and approved.
4. You ran the game with the change. If a screen changed, the PR has a screenshot.
5. Actual time is logged in Jira.
6. If a rule or usage changed, the Wiki was updated.

- **Epics:** HW-5 Team setup and workflow, HW-6 Game improvements, HW-7 Code quality and review, HW-8 Testing, HW-9 Final presentation and retrospective. Every item belongs to one of them.

---

## 5. Git and pull requests

Repository: https://github.com/eoieiie/hello-world-invaders (first-half history: https://github.com/eoieiie/Invaders-SDP-23621)

1. **Branch from the latest main**, with the Jira key in the name so the PR shows up in Jira.
   ```bash
   git checkout main && git pull
   git checkout -b hello-world/HW-12-short-name
   ```
2. **PR title is `type: subject`**, where type is one of feat, fix, docs, refactor, test, ci, chore, style. A wrong format fails the check.
3. **Fill in the PR template**: Jira key, how to test, which tests you added.
4. **One work item per PR**, under about 400 changed lines.
5. **main is protected**: one approval, build and smoke green, all review conversations resolved. Force pushes are blocked.
6. **Squash merge only.** Click Enable auto-merge when you open the PR; it merges as soon as it is approved and green, and the branch is deleted.
7. **Fix your own conflicts**: merge main into your branch, compile, run the game, push.

---

## 6. Code review

- **Rotation:** the rotation moves one place every planning. Order: Byeongjoo, Junwoo, Hyeokjun, Yongtae, Myeongho, Jaeone, Taehyun, Junhyeok, Changyong, then back to Byeongjoo. Your PR is reviewed by the next person. CI and documentation PRs are reviewed by Byeongjoo. PRs that touch shared files get a second look from Hyeokjun.
- **First review within 24 hours.** If you cannot, say so in Slack beforehand and swap with someone.
- **Never approve without a comment.** Leave at least one: a question, a suggestion, or "I ran it like this and checked that".
- **Review checklist:** Myeongho writes it in sprint 1. It covers readability, naming, tests, screen rules and complexity.
- **Review the code, not the person.** Prefix taste-only remarks with "nit:" so it is clear they are optional.
- **Review time is logged too.** Each person keeps one "Code review (Sprint N)" item per sprint.

---

## 7. Testing and quality

- **Unit tests are required.** A PR that changes logic comes with JUnit tests. A PR that only changes a screen lists manual test steps and screenshots.
- **Yongtae decides how JUnit is set up in sprint 1**: Gradle, or the JUnit console jar only. The comparison goes into the Decision Log, and we review the decision two weeks later.
- **Test design uses the techniques from the week 12 lecture**: boundary values, equivalence partitioning, basis path (from cyclomatic complexity). The test record says which technique each test uses.
- **Test record (Wiki):** test name, Jira item it verifies, expected result, pass or fail, date run, and why it failed when it did.
- **Quality metrics:** with the tool Myeongho chooses, the same numbers every sprint: warnings, methods with complexity over 10, number of tests. We compare before (sprint 2) and at the end (sprint 5).

---

## 8. Automation (CI/CD): only these

| Check | What it does | Status |
|---|---|---|
| build | Compiles the game | Required |
| smoke | Runs the game for 10 seconds on a virtual display; fails on an exception or if the title screen never appears | Required |
| PR title | Checks the title format | Active |
| review reminder | Pings reviewers after 6 hours without a review | Active |
| release | Publishes the jar on every merge to main | Active |
| unit tests | Runs JUnit | Added after Yongtae's decision |
| Jira transition | PR merged, item moves to Done | Active (free plan limit: 100 runs a month) |

- **New automation needs a reason first.** Write an experiment card ("what problem does it reduce" and "how do we measure it"); Byeongjoo approves before it is added.
- **Automation evaluation (Byeongjoo):** for each check, the time it took to set up, number of runs, real problems caught, false alarms, average run time. In sprint 4 we decide what stays and what goes.
- **First entry:** on the day we moved to this repository, three workflows (PR title, review reminder, release) were still guarded to the old repository name, so they were silently skipped. Fixed on Nov 3.

---

## 9. Where failures and decisions are recorded (Wiki)

Changyong builds the page skeleton; each owner fills their page.

| Page | Content | Owner |
|---|---|---|
| Home | Links, current sprint goal | Changyong |
| Working Agreement | This page | Byeongjoo |
| Sprint Log | One section per sprint: goal, planned vs actual hours, what was demoed, what the retro changed | Changyong |
| Weekly Updates | The Monday update | Changyong |
| Decision Log | Date, problem, options considered, choice, result two weeks later | Whoever decided |
| Experiments | Hypothesis, how it is measured, result, keep, change or drop | Whoever proposed |
| Risk Register | Risk, likelihood, impact, response, owner, whether it actually happened (updated weekly) | Byeongjoo |
| Metrics | Hours per person, PR open-to-merge time, review wait, CI failures and causes, deployment frequency, change failure rate | Byeongjoo |
| Automation Evaluation | Per check: setup time, runs, problems caught, false alarms, run time, keep or drop | Byeongjoo |
| Test Records | The test record | Yongtae |
| Quality Metrics | Quality numbers per sprint | Myeongho |
| Screen Rules | Shared screen rules | Jaeone |
| Release Notes | Changes per version | Junhyeok |
| Setup | Install and run | Hyeokjun |

- **Failed PRs, reverted commits and red CI runs are never deleted.** Why it failed and how it was fixed is the core of the final presentation.
- **Every "one thing to change" from a retro is checked at the next retro.**

---

## 10. Sprint goals and exit criteria

Byeongjoo checks the exit criteria at Tuesday 09:00, when the sprint ends. **Unmet criteria are not hidden**: the Sprint Log says "Not met: reason" and the item moves to the next sprint. That is presentation material too.

Every sprint also has these exit criteria:
- Friday check from all nine people, one Monday weekly update
- The retro's "one thing to change" exists as a Jira item, and its result is checked at the next retro
- Actual hours logged on every Done item
- Every role's weekly output is posted

### Sprint 1 (Nov 3 to Nov 10): set the baseline
- [ ] All nine logged in to Jira; everyone created their own sprint 1 items with an original estimate
- [ ] Three Decision Log entries: JUnit setup (Yongtae), static analysis tool (Myeongho), release rules (Junhyeok)
- [ ] At least one unit test actually runs in CI and is green
- [ ] Review checklist v1, Screen Rules page, new Wiki skeleton
- [ ] At least nine feature proposals (one or more per person); Byeongjoo picks the sprint 2 scope
- [ ] Risk register v1 (at least five risks, each with an owner and a response)
- [ ] Quality "before" numbers recorded once

### Sprint 2 (Nov 10 to Nov 17): first feature slices, baseline fixed
- [ ] Each of the eight developers merged at least one PR; logic PRs include tests
- [ ] Every merged PR has at least one review comment; time to first review recorded
- [ ] Planned vs actual hours for two weeks compared; weekly hours per person set again (**baseline fixed**)
- [ ] First workload table per person published

### Sprint 3 (Nov 17 to Nov 24): features complete, testing done properly
- [ ] Feature freeze on Tue Nov 24: planned stories merged, or moved out with a reason (schedule changed on Nov 10, see Decision Log)
- [ ] Each of the eight developers wrote at least two unit tests; the technique is marked in the test record
- [ ] Boundary values, equivalence partitioning and basis path each applied at least once to real code
- [ ] At least one bug went through the whole flow: found, reproduced, fixed, regression test added
- [ ] Workload redistribution decision recorded (or "not needed" with the reason)

### Sprint 4 (Nov 24 to Dec 1): bug fixes, quality improved, final release
- [ ] Only bug fixes, tests and refactoring after the freeze
- [ ] Second quality measurement; at least three of the most complex methods refactored, with tests added first
- [ ] Automation evaluation complete; keep or drop decided for each check
- [ ] Final version tag and release notes on Dec 1

### Sprint 5 (Dec 1 to Dec 8): small fixes and the presentation
- [ ] Small fixes only
- [ ] Final metrics (hours per person, review wait, CI failures, quality before and after)
- [ ] Presentation and one rehearsal
- [ ] Activity report material complete (Slack, KakaoTalk, Wiki, Jira report captures)

Final presentation in week 15 (Dec 8); retrospective in week 16.

---

## 11. Sprint 1 items per person (Nov 3 to Nov 10)

Create these **yourself** in Jira, add an original estimate, and attach them to an epic. Hours are suggestions; estimate again if you disagree.

| Name | Items (suggested hours) |
|---|---|
| Byeongjoo | Announce this agreement and answer questions (1h), pick the sprint 2 scope from proposals (1h), start the automation evaluation (1.5h), risk register v1 (1h), prepare sprint 2 planning (0.5h) |
| Junwoo | Collect and organise feature proposals (1.5h), two example stories with acceptance criteria (1h), first small development item (2h) |
| Hyeokjun | One-page code map (screens, engine, entities) on the Setup page (2h), scope notes for each proposal (1h), first small development item (2h) |
| Yongtae | Compare JUnit setups and record the decision (2h), first unit test and CI integration PR (3h) |
| Myeongho | Compare static analysis tools and record the decision (2h), review checklist draft (1h), measure "before" quality numbers (2h) |
| Jaeone | Move the screen rules to the new Wiki and update them (2h, see first-half issue #29), check screen bug candidates (1h), first small development item (2h) |
| Taehyun | Reopen PR #83 (menu star effect) in this repository (2h), reproduce bug candidates and file them as bugs (2h) |
| Junhyeok | Release rules: version names, tags, release note format (1.5h), check that release works in this repository (1h), first small development item (2h) |
| Changyong | New Wiki structure with empty page templates (2h), meeting notes and weekly update templates (1h), back up first-half Slack and KakaoTalk (1h), first small development item (1h) |

**Feature proposals:** by Friday Nov 6, 22:00, each person creates one or two Jira stories with the `proposal` label and two lines on why. Junwoo organises them by Sunday Nov 8; Byeongjoo picks the sprint 2 scope by Monday Nov 9, 23:00.

**Bug candidates** (from an October check, need re-checking):
- HighScoreScreen throws when the score file is corrupted
- The preview sound in Settings does not play
- The volume slider direction does not match the documentation

**IC-PBL Problem Analysis Sheet** (individual, due Nov 10, 08:59): write it on your own and do not share drafts. Before the next class we spend about 20 minutes talking through the week 3 scenario so we understand the same problem the same way.

---

## 12. Today

1. Accept the GitHub invitation (still pending: Taehyun).
2. Accept the Jira invitation and check you can log in.
3. Read this page; ask questions in the Slack team channel.
4. Create your sprint 1 items in Jira (by Wednesday Nov 5, 22:00).
