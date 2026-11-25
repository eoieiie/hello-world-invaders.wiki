# Sprint Log

## 2026-11-24 (Tue) — Sprint 4 planning: feature freeze, quality checks, and final evidence

Decided:

- Freeze features at 09:00 on November 24 and tag `v0.3.0` before merging any refactoring PRs. Use this tag as the baseline for the final quality comparison.
- Open final code PRs by **Sunday, November 29 at 22:00**. Reserve November 30 for reviews and merges. Release `v1.0` on **December 1** to close development.
- Keep game behaviour consistent during refactoring. Add a test first where coverage is missing, keep each PR focused on one method where practical, and record its complexity before and after the change.
- Create individual Sprint 4 Jira items with estimates and log actual hours when closing them.

| Member | Final development and evidence responsibilities |
| --- | --- |
| Hyeokjun | Refactor `GameScreen.update()` and `GameScreen.draw()`, starting from complexity scores of 46 and 24. |
| Jaeone | Refactor `WarpIn.drawWarp()` (38). Select 5–8 reviews for folder `02` and explain what each review changed. |
| Taehyun | Refactor `ItemDefinitions.validateDefinitions()` (38). Prepare a short gameplay clip and class diagram for folder `08`. |
| Junwoo | Refactor `ShipSelectScreen.drawInfo()` (25). Prepare the final presentation with Byeongjoo. |
| Myeongho | Add unit tests for economy and shop classes. Measure `v0.3.0` and `v1.0` using the same method and save the comparison table and CSV files in folder `04`. |
| Yongtae | Add tests for core gameplay classes and complete the Test Records, final `v1.0` coverage report, and CI evidence in folder `03`. |
| Junhyeok | Tag `v0.3.0` at the freeze and `v1.0` on December 1. Prepare the release evidence and final README in folders `05` and `11`. |
| Changyong | Take over unit tests for item classes from Yongtae. Playtest the frozen build, report reproducible bugs, and save the Slack and KakaoTalk backups and Sprint Log in `06_meetings_chat_PRIVATE`. |
| Byeongjoo | Capture baseline coverage on `v0.3.0` and collect CI, Jira, review, gameplay, and project management evidence. Coordinate the final presentation. |

- Use the shared Drive for final evidence. Follow `00_READ_ME_FIRST` for file names, source links, and folder assignments. Keep private chat records in folder `06`.
- Upload one personal retrospective and AI usage note per member to `09_retro_ai_usage` by **December 2**. For AI-assisted work, use the shared guide, define the completion criteria and deadline, and verify the output against source records or by running the game and tests. Each member remains responsible for the final decisions. Automating repetitive work is an optional example to document.
- Byeongjoo and Junwoo begin preparing the presentation on **December 3**. Other members help collect supporting evidence. Rehearsals are scheduled for December 6 and 7, ahead of the December 8 presentation.

## 2026-11-17 (Tue) — Sprint 3 planning: gameplay pace and visual feedback

Decided:

- Focus Sprint 3 on polish. Keep each item under four hours and aim for at least two tests per developer. PRs are due Sunday, November 22 at 22:00. Feature freeze is Tuesday, November 24.
- Follow the shared Motion section of `Screen Rules` for animation timing, easing, and colours. Add unit tests for timing logic and attach a short clip or screenshot to PRs with visible changes.
- Each member plays one full run and proposes one small improvement. The assignments below include the ideas selected on November 19. The team chose faster early waves and deferred the proposed 2× game-speed option.

| Owner | Sprint 3 work |
| --- | --- |
| Hyeokjun | Allow vertical ship movement within a band at the bottom of the screen and test both boundaries. |
| Junhyeok | Build a run summary with counters that count up one at a time. Let players press Space to skip the game-over animation and reach the summary. |
| Changyong | Replace the six-second countdown with a short “STAGE N” intro. Speed up early waves by adjusting the base speed from 60 to about 45 in Level 1 and from 50 to about 40 in Level 2. Reduce enemy counts in selected late levels. |
| Taehyun | Add hit and explosion feedback with flashes and debris. If HW-101 and HW-103 leave room, automatically collect items still falling at level clear. |
| Jaeone | Publish the motion rules first, then implement screen fades. Review Junhyeok’s run summary. |
| Yongtae | Add visual feedback to the HUD when the score or remaining lives change. |
| Myeongho | Address the outstanding review feedback and finish the boss mode PR (#31). |
| Junwoo | Show the tutorial only on the first run. |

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