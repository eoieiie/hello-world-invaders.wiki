# Sprint Log

## 2026-11-10 (Tue) — Sprint 2 scope and release schedule

Decided:
- Run Sprint 2 from November 10 to November 17. Every developer merges one small, tested change, and the pause-menu bugs are fixed.
- Set feature freeze for November 24. After that, allow only bug fixes and tests so exam weeks can focus on small fixes. Schedule the final release for December 1 and the presentation for December 8.
- Keep the workload at approximately six hours per person per week. Reduce scope rather than increase working hours.
- Assign development work as follows:

| Member | Jira item | Work |
| --- | --- | --- |
| Junwoo | HW-39 | Fix the SFX preview issue in Settings. |
| Hyeokjun | HW-66, HW-68 | Prevent held Space input from immediately dismissing the pause menu; prevent boost duration from expiring while paused. |
| Yongtae | HW-62 | Improve the visual appearance of the main menu title. |
| Myeongho | HW-70 | Add a boss practice stage. |
| Jaeone | HW-65, HW-71 | Align GameScreen key hints with the screen rules; remove the duplicate Cash out screen hint drawn outside `drawKeyHints`. |
| Taehyun | HW-79, HW-60 | Add `parseHighScores` tests and recovery for a missing name line; fix the black screen after quitting from the pause menu. |
| Junhyeok | HW-64 | Add a filter to show locked achievements. |
| Changyong | HW-69 | Add varied enemy attacks. |

- Complete Hyeokjun's pause-bug fixes first because they affect shared files.

## 2026-11-03 (Tue) — Second-half workflow and responsibilities

Decided:
- Use `eoieiie/hello-world-invaders` for second-half development, with Jira for task tracking and the Wiki for team records. Write GitHub, Jira, Wiki, and Slack content in English; Korean is acceptable on KakaoTalk.
- Run five weekly sprints from November 3 to December 8. Each Tuesday, demonstrate completed work, hold a retrospective, and select and estimate the next tasks.
- Follow this weekly schedule:

| Deadline | Deliverable |
| --- | --- |
| Friday 22:00 | Slack update: Done / Next / Blocked |
| Sunday 22:00 | PRs ready for review |
| Monday 22:00 | Assigned reviews, actual hours, and role deliverables completed |
| Tuesday class | Demo, retrospective, and planning |

- Plan approximately six hours per person per week outside class, including documentation and reviews. Rebalance work in the third week using the first two weeks' actual hours.
- Assign responsibilities as follows:

| Member | Responsibility |
| --- | --- |
| Junwoo | Backlog, acceptance criteria, and demo order |
| Hyeokjun | Technical direction, shared-file reviews, and dependencies |
| Yongtae | Testing approach, CI test integration, and test records |
| Myeongho | Static analysis, review checklist, and quality metrics |
| Jaeone | Screen rules and UI consistency |
| Taehyun | Bug reproduction, severity, and triage |
| Junhyeok | Release rules, version tags, and release notes |
| Changyong | Meeting minutes, weekly updates, Wiki, and chat backups |
| Byeongjoo | Sprint priorities, facilitation, CI, and team metrics |

- Each member creates their own Jira tasks with an epic, estimate, and acceptance criteria where applicable. Split tasks estimated above four hours and limit work in progress to two items per person.
- Use branches named `hello-world/HW-<number>-<short-name>` and one Jira item per PR. Include test instructions and use auto-merge once approval and required checks pass.
- Consider code work complete only when acceptance criteria are met, relevant unit tests and CI pass, a reviewer comments and approves, the game is run manually, and actual hours are recorded. Include screenshots for visible changes and update the Wiki when rules or usage change.
- Rotate reviewers weekly and provide an initial review within 24 hours. Add Hyeokjun for changes to `Core`, `Screen`, `GameScreen`, or `DrawManager`; Byeongjoo reviews `.github/` changes. Preserve failed checks and the subsequent fixes.
- Submit one or two feature proposals per person as Jira stories labelled `proposal` by November 6 at 22:00. Junwoo consolidates them for the next planning session.
- By November 10 at 09:00, target three recorded tool/process decisions, at least one unit test running successfully in CI, the Wiki foundations and review checklist, at least nine feature proposals, and progress updates from all members. Record unfinished items with their reasons.

Open questions:
- Select the JUnit approach, static analysis tool, and release policy, recording the alternatives and rationale in `Decision Log`.