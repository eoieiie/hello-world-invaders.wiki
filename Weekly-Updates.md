# Weekly Updates

## Week of 2026-11-17 — Sprint 3

| Member | Done | Blocked | Summary |
| --- | --- | --- | --- |
| Byeongjoo Hwang | Merged distinct background colours for Stages 1–10 (HW-115, PR #35), fixed the frozen stars, and asked Junwoo to take the HUD cleanup (HW-118). | - | Resolved the star movement issue found in review. Next up are the Sprint 3 review, feature freeze, and art direction note. |
| Junwoo Kang | Merged the SFX volume preview (HW-39, PR #29), created the first-run tutorial ticket (HW-104), proposed a game-speed option, and gave feedback on boss-mode diamond rewards (HW-70, PR #31). | - | Took ownership of HUD cleanup (HW-118) and will share the new score and lives positions with Yongtae for HW-114. |
| Hyeokjun Lee | Merged both pause fixes (HW-66, PR #21 and HW-68, PR #22). Reviewed PRs #24, #27, #30, #31, and #33, approved #31, requested a fix for the frozen stars in #35, and created HW-105. | - | Next up is vertical ship movement within the bottom band, with tests for both edges. |
| Yongtae Kim | Approved the SFX volume preview (HW-39, PR #29). | | Owns score and lives highlights (HW-114), which will use the positions from Junwoo’s HUD cleanup. |
| Myeongho Song | Added the boss practice stage (HW-70, PR #31) and measured Sprint 3 code quality metrics (HW-116). | - | Next up is testing PMD and applying it to the repository. |
| Jaeone Park | Published motion rules as Screen Rule 7 (HW-110), recorded the rationale in the Decision Log, and updated the screen audit. Fixed the exit hint (HW-112, PR #34, merged), opened the screen fade and shared Easing PR with 10 tests and a clip (HW-111, PR #36), and reviewed PRs #31, #33, and #35. | - | The motion rules and shared easing functions give the team a common basis for animation work. |
| Taehyun Bak | | | |
| Junhyeok Han | Opened the run summary PR with eight tests (HW-100, PR #32) and registered the selected idea to skip the game-over animation with Space (HW-119). | - | Next up are run summary verification, the skip control, and Sprint 3 release preparation. |
| Changyong Woo | Backed up the KakaoTalk and Slack logs (HW-108), updated the Sprint Log (HW-107), and playtested stage intros and wave pacing for HW-109. | - | Identified where to shorten stage intros and speed up early waves. The team’s Wiki update (HW-106) is next. |

## Week of 2026-11-10 — Sprint 2

| Member | Done | Blocked | Summary |
| --- | --- | --- | --- |
| Byeongjoo Hwang | Closed Sprint 1 and started Sprint 2; merged PR #15 for Gradle caching, reducing unit test job time from 31s to 24s; recorded experiment cards E1–E4 and the schedule change in the Decision Log; reviewed PRs #15, #18, and #25. | - | Coordinated the sprint transition, improved CI execution time, and documented experiments and scheduling decisions. |
| Junwoo Kang | Groomed proposal stories with acceptance criteria and estimates (HW-49); had volume settings persistence merged (HW-51, PR #10); completed Sprint 1 code review (HW-50); voted for the Amber title design; reviewed the proposed HW-70 scope change. | - | Prepared the backlog, completed volume persistence work, and provided scope and acceptance-criteria feedback. |
| Hyeokjun Lee | Voted for the Amber title design; added HW-66 and HW-68 to Sprint 2 with estimates; opened PR #21 for held Space dismissing the pause menu and PR #22 for item timers expiring while paused. Reported both PRs as CI green and closed superseded PRs #19 and #20. | - | Submitted both pause fixes for review, preparing the shared files for HW-60. |
| Yongtae Kim | Reviewed PR #15; implemented the Amber title design (HW-62); added report-only JaCoCo coverage reporting and CI artifact uploads (HW-90, PR #18); reported all 13 JUnit tests passing locally. | - | Implemented the title redesign and coverage reporting; review follow-up, artifact verification, and merges remained next steps. |
| Myeongho Song | Changed the static analysis tool (HW-95); measured Sprint 2 code quality metrics (HW-94). | - | Updated the analysis approach and recorded quality measurements; PMD testing and repository integration remained next steps. |
| Jaeone Park | Had the Tutorial “esc back” footer merged (HW-89, PR #16); recorded the green-range and Amber main-menu-title decisions in the Decision Log; reviewed PR #17 and requested sentence-case title wording. | - | Resolved screen-rule decisions and reviewed title consistency. |
| Taehyun Bak | - | - | - |
| Junhyeok Han | - | - | - |
| Changyong Woo | Backed up KakaoTalk and Slack chat logs (HW-91); updated the Sprint Log (HW-92); reminded members to submit weekly updates. | - | Maintained team records and coordinated weekly reporting. |

## Week of 2026-11-03 — Sprint 1

| Member | Done | Blocked | Summary |
| --- | --- | --- | --- |
| Byeongjoo Hwang | Set up the new repository and Jira workflow; shared the working agreement (HW-24); reviewed and approved PR #6 for JUnit and CI integration. | Making unit tests a required check on main depends on PR #6 being merged. | Established the collaboration workflow and reviewed test infrastructure. |
| Junwoo Kang | Shared two example stories with acceptance criteria (HW-48); added proposal HW-52; took ownership of HW-39 for Sprint 2. | - | Prepared backlog examples and proposals, and took a Sprint 2 bug task. |
| Hyeokjun Lee | Wrote the Wiki Setup page covering build/run instructions, screen flow, and a package diagram; reviewed PRs #4 and #8; opened PR #9 for a MenuScreen base class (HW-58). | - | Documented the code structure, reviewed changes, and proposed a shared menu base class. |
| Yongtae Kim | Completed the JUnit setup comparison (HW-22); added Gradle Wrapper, ScoreTest, and CI integration (HW-23); verified local test success and failure detection. | - | Prepared unit testing and CI integration, including a deliberate failure check. |
| Myeongho Song | Compared and selected a static analysis tool (HW-45). | - | Completed the static analysis tool comparison and selection. |
| Jaeone Park | Wrote the Screen Rules Wiki page (HW-53); audited nine screens (HW-54); identified four non-compliant screens, filed two bugs, and fixed the Shop footer in a PR (HW-55). | - | Established screen rules, checked compliance, and addressed the Shop footer inconsistency. |
| Taehyun Bak | Ported the starfield (HW-32, PR #4); reproduced bug candidates HW-38 and HW-39 (HW-34); reviewed PR #5; submitted proposals HW-75 (enemy dives) and HW-76 (aiming). | - | Delivered the starfield, reproduced bugs, reviewed a change, and proposed gameplay improvements. |
| Junhyeok Han | Published v0.1.0; updated the Decision Log and release notes. | JUnit verification and the post-release JAR download check are pending due to download errors. | Published a release and documented it; verification remains partially blocked. |
| Changyong Woo | Created Wiki page templates (HW-29); updated meeting notes and weekly update templates (HW-30); backed up KakaoTalk and Slack chat logs (HW-31). | - | Prepared the team's documentation structure, reporting templates, and chat backups. |