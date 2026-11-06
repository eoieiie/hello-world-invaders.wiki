# Sprint Log

## 2026-11-03 (Tue) — Sprint 1

Second-half workflow and responsibilities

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