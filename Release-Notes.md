# Release Notes

## v1.0 — Final release — 2026-11-30

This fixed build is Team Hello World's final release for CSE2024 and the source for the final coverage and complexity measurements. The team confirmed `52b400e` as the cutoff on 30 November 2026 KST. [Source commit](https://github.com/eoieiie/hello-world-invaders/commit/52b400e4b44703e3c4b7cc0946c6660e1aa26ad3) · [HW-134](https://helloworld-invaders.atlassian.net/browse/HW-134)

Download `Invaders.jar` and run `java -jar Invaders.jar` with Java 17 or newer. Keep the files next to the JAR when upgrading an existing game. Use a clean folder for a fresh profile.

### Changes since v0.3.0

- Falling items are collected when a stage is cleared. [#52](https://github.com/eoieiie/hello-world-invaders/pull/52)
- Refactored the Warp In drawing, item definition validation, gameplay update, gameplay draw and ship information rendering. The corresponding PRs include tests that capture existing behavior. [#48](https://github.com/eoieiie/hello-world-invaders/pull/48) · [#47](https://github.com/eoieiie/hello-world-invaders/pull/47) · [#55](https://github.com/eoieiie/hello-world-invaders/pull/55) · [#56](https://github.com/eoieiie/hello-world-invaders/pull/56) · [#53](https://github.com/eoieiie/hello-world-invaders/pull/53)
- Added tests for core gameplay, item inventory and effects, and the economy and shop. [#50](https://github.com/eoieiie/hello-world-invaders/pull/50) · [#51](https://github.com/eoieiie/hello-world-invaders/pull/51) · [#54](https://github.com/eoieiie/hello-world-invaders/pull/54)
- Updated the README with launch instructions, controls, save locations and project records. [#49](https://github.com/eoieiie/hello-world-invaders/pull/49)

### Verification

- Java 17 CI passed the build, startup smoke check and all **216 JUnit tests**, with zero failed or skipped. The release build passed on the same commit. [CI and coverage artifact](https://github.com/eoieiie/hello-world-invaders/actions/runs/46337506618) · [Release build](https://github.com/eoieiie/hello-world-invaders/actions/runs/46337506606)
- SHA-256 `296a7437261b9090cb64eb7f243fddfe5c69371706d28a2e8b8d47d1c7a69ea0`. Size 6,078,466 bytes. The JAR passed archive integrity and Java 17 bytecode checks. A clean Windows run with JDK 27 loaded fonts and sprites and reached the title screen.

### Known behavior and test scope

- With an empty upgrade list, Customize still shows the locked-item message. [PR #53 review](https://github.com/eoieiie/hello-world-invaders/pull/53#pullrequestreview-6098707991)
- The release check covered startup and the automated suite. Full gameplay, all late stages and migration of existing saves remain unverified on this JAR.

[Compare with v0.3.0](https://github.com/eoieiie/hello-world-invaders/compare/v0.3.0...52b400e4b44703e3c4b7cc0946c6660e1aa26ad3)

[GitHub release](https://github.com/eoieiie/hello-world-invaders/releases/tag/v1.0) · [Invaders.jar](https://github.com/eoieiie/hello-world-invaders/releases/download/v1.0/Invaders.jar) · [SHA256SUMS.txt](https://github.com/eoieiie/hello-world-invaders/releases/download/v1.0/SHA256SUMS.txt)

---

## v0.3.0 — Sprint 3 baseline — 2026-11-25

This fixed snapshot is the starting point for Sprint 4 coverage and complexity measurements. The team included the already-approved stage pacing change in PR #45. Source [`3e5b4fa5800c3562092f494e436445d3b1f01aaa`](https://github.com/eoieiie/hello-world-invaders/commit/3e5b4fa5800c3562092f494e436445d3b1f01aaa). Published on 25 November 2026 KST. [HW-120](https://helloworld-invaders.atlassian.net/browse/HW-120)

Download `Invaders.jar` and run `java -jar Invaders.jar` with Java 17 or newer. Use a clean folder for baseline measurements. Keep existing save files when moving an installed game to a new JAR.

### Changes since v0.2.0

- The run summary now counts up after the screen fade. Space reveals its totals. A separate fresh Space press can skip the game-over animation, and holding that press keeps the results screen open. Game over preserves the final score. [#32](https://github.com/eoieiie/hello-world-invaders/pull/32) · [#38](https://github.com/eoieiie/hello-world-invaders/pull/38) · [#46](https://github.com/eoieiie/hello-world-invaders/pull/46)
- Shorter stage intros and faster early waves. The ship can also move within a vertical band, and the tutorial is shown on the first run. [#45](https://github.com/eoieiie/hello-world-invaders/pull/45) · [#43](https://github.com/eoieiie/hello-world-invaders/pull/43) · [#40](https://github.com/eoieiie/hello-world-invaders/pull/40)
- Boss mode, hit effects, spread shots, stage backgrounds, screen fades and a clearer HUD with score and life feedback. [#31](https://github.com/eoieiie/hello-world-invaders/pull/31) · [#33](https://github.com/eoieiie/hello-world-invaders/pull/33) · [#27](https://github.com/eoieiie/hello-world-invaders/pull/27) · [#35](https://github.com/eoieiie/hello-world-invaders/pull/35) · [#36](https://github.com/eoieiie/hello-world-invaders/pull/36) · [#44](https://github.com/eoieiie/hello-world-invaders/pull/44) · [#42](https://github.com/eoieiie/hello-world-invaders/pull/42)
- The release docs describe the bundled Silkscreen font. CI reports advisory method complexity and checks Jira key casing in branch names. [#37](https://github.com/eoieiie/hello-world-invaders/pull/37) · [#41](https://github.com/eoieiie/hello-world-invaders/pull/41) · [#26](https://github.com/eoieiie/hello-world-invaders/pull/26)

### Verification

- The build, smoke check and all **112 JUnit tests** passed on this commit in Java 17 CI. The release workflow passed on the same commit. [CI run](https://github.com/eoieiie/hello-world-invaders/actions/runs/45315277748) · [Release run](https://github.com/eoieiie/hello-world-invaders/actions/runs/45315277680)
- The downloaded build matched GitHub's SHA-256 for asset 785445217. Archive integrity, Java 17 bytecode, the launch manifest, sprites, default scores and bundled font files were checked. On Windows with JDK 27, the JAR reached the title screen and loaded fonts and sprites during a 10-second clean-folder launch.
- SHA-256 `770a142470ae2fb299bc2be49d219dffeb70c52022fd150d17afe7d3414c4156`. Size 6,075,976 bytes.

### Scope of this snapshot

Sprint 4 refactors, including PRs #47 and #48, are outside the baseline. The release check covered startup and the CI suite. Full gameplay, late stages and migration of existing saves remain unverified on this exact JAR.

[GitHub release](https://github.com/eoieiie/hello-world-invaders/releases/tag/v0.3.0) · [Invaders.jar](https://github.com/eoieiie/hello-world-invaders/releases/download/v0.3.0/Invaders.jar) · [SHA256SUMS.txt](https://github.com/eoieiie/hello-world-invaders/releases/download/v0.3.0/SHA256SUMS.txt)

---

[Release v0.2.0](https://github.com/eoieiie/hello-world-invaders/releases/tag/v0.2.0)

## v0.2.0 — Sprint 2 — 2026-11-16

Fixed snapshot of the reviewed changes merged into `main` at the release cutoff. This is not a claim that every Sprint 2 task is complete. The moving `latest` prerelease remains available for everyday testing.

- Source commit: [`b9983ae0294a8d8bbe089602da15babb33e08d31`](https://github.com/eoieiie/hello-world-invaders/commit/b9983ae0294a8d8bbe089602da15babb33e08d31)
- [Download Invaders.jar](https://github.com/eoieiie/hello-world-invaders/releases/download/v0.2.0/Invaders.jar) · [SHA256SUMS.txt](https://github.com/eoieiie/hello-world-invaders/releases/download/v0.2.0/SHA256SUMS.txt)
- Build: [Release run 43758486683](https://github.com/eoieiie/hello-world-invaders/actions/runs/43758486683), successful on the same source commit.
- Artifact: `Invaders.jar`, 6,056,329 bytes, copied unchanged from that build's `latest` asset.
- SHA-256: `78c566347d05e605e07ef6710948e4fd3bc9179540d75e33bcbb089d4b58e2de`
- Runtime: **Java 17 or newer**. Run `java -jar Invaders.jar` from the folder containing the JAR.
- Release tracking: [HW-99](https://helloworld-invaders.atlassian.net/browse/HW-99).
- Preparation/verification record: began 2026-11-16 18:44 KST; initial CI, digest and manual checks completed by 18:48 KST (about 4 minutes), followed by a separate restart/save check after resuming publication. Publishing and reporting time is recorded separately in Jira. These are assisted-session elapsed times, not a substitute for the assignee's actual work log.

### Changes since v0.1.0

- Sound volumes persist between sessions. [HW-51](https://helloworld-invaders.atlassian.net/browse/HW-51), [PR #10](https://github.com/eoieiie/hello-world-invaders/pull/10).
- Achievements show a global unlocked count and an `F` toggle for All / Locked only, with a message when a page has no locked achievements. [HW-46](https://helloworld-invaders.atlassian.net/browse/HW-46), [PR #11](https://github.com/eoieiie/hello-world-invaders/pull/11); [HW-64](https://helloworld-invaders.atlassian.net/browse/HW-64), [PR #23](https://github.com/eoieiie/hello-world-invaders/pull/23).
- Main menu title uses the agreed amber presentation. [HW-62](https://helloworld-invaders.atlassian.net/browse/HW-62), [PR #17](https://github.com/eoieiie/hello-world-invaders/pull/17).
- Holding Space to fire no longer immediately resumes the game when opening Pause. [HW-66](https://helloworld-invaders.atlassian.net/browse/HW-66), [PR #21](https://github.com/eoieiie/hello-world-invaders/pull/21).
- Item timers preserve their remaining time across a pause. [HW-68](https://helloworld-invaders.atlassian.net/browse/HW-68), [PR #22](https://github.com/eoieiie/hello-world-invaders/pull/22).
- High-score loading recovers after a missing name line, with additional parser tests. [HW-79](https://helloworld-invaders.atlassian.net/browse/HW-79), [PR #28](https://github.com/eoieiie/hello-world-invaders/pull/28).
- Tutorial and game key hints follow Screen Rules; Cash out uses one shared footer. [HW-89 / PR #16](https://github.com/eoieiie/hello-world-invaders/pull/16), [HW-65 / PR #24](https://github.com/eoieiie/hello-world-invaders/pull/24), [HW-71 / PR #25](https://github.com/eoieiie/hello-world-invaders/pull/25).
- CI caches Gradle and publishes report-only JaCoCo coverage. [HW-82 / PR #15](https://github.com/eoieiie/hello-world-invaders/pull/15), [HW-90 / PR #18](https://github.com/eoieiie/hello-world-invaders/pull/18). Sprint 1 verification/review records were also merged in [#13](https://github.com/eoieiie/hello-world-invaders/pull/13) and [#14](https://github.com/eoieiie/hello-world-invaders/pull/14).

### Verification

| Check | Environment | Result / evidence |
| --- | --- | --- |
| Build, unit tests and startup smoke | GitHub Actions, Java 17, exact source commit | All jobs passed in [CI run 43758486727](https://github.com/eoieiie/hello-world-invaders/actions/runs/43758486727). Downloaded JUnit XML totals: **31 tests, 0 failures, 0 errors, 0 skipped**. |
| Artifact integrity and packaging | Downloaded release JAR | Local SHA-256 matches GitHub's asset digest; `latest` targets the selected SHA. Core class version is 61 (Java 17); manifest, graphics, default scores and Silkscreen font are present. |
| Startup, font and menu rendering | Windows build 26300, OpenJDK 27.0.1.0.3 | Observed the amber title, stars and Achievements screen; no exceptions in captured logs. Java 17 was used by CI; no local Java 17 runtime was available. |
| Manual controls | Same isolated JAR, tested by Junhyeok | Confirmed F filtering, achievement page navigation and ESC; movement, firing, pause/resume; holding Space while pressing P keeps Pause open; changing Settings volume and returning with ESC. |
| New profile persistence | Same isolated JAR, restarted | Gameplay saved `first_kill`; after restart, First Flight remains UNLOCKED and the global counter shows 1/20. Sound settings were written to the isolated save file; restored slider values were not checked. |

The release assets include cursor-free title and achievement-persistence captures. Screenshots document rendering and persistence, not every manual input.

**Not verified in this release session:** timed boost/item pause behavior in live gameplay, game-over/restart edge cases, TWO_WAY accuracy, all levels/ships, Cash out flow, corrupted-score scenarios through the UI, and migration of old user saves. Automated tests and earlier PR evidence do not replace those gameplay checks.

### Known issues and excluded changes

- Long achievement descriptions can extend beyond the right edge at the default window size; observed on the Infinity Void entry.
- [HW-67](https://helloworld-invaders.atlassian.net/browse/HW-67), game-over animation continuing during the restart countdown, remains a tracked follow-up. The previously reported TWO_WAY accuracy above 100% was not retested or claimed fixed here.
- Quit to menu still follows the old game-over/score flow; [HW-60 / PR #30](https://github.com/eoieiie/hello-world-invaders/pull/30) is not in this snapshot. Settings SFX preview [HW-39 / #29](https://github.com/eoieiie/hello-world-invaders/pull/29), enemy spread shots [HW-69 / #27](https://github.com/eoieiie/hello-world-invaders/pull/27), boss mode [HW-70 / #31](https://github.com/eoieiie/hello-world-invaders/pull/31), and Jira branch-check changes [HW-97 / #26](https://github.com/eoieiie/hello-world-invaders/pull/26) are also excluded.
- The rolling workflow's generated font description remains outdated ([HW-81](https://helloworld-invaders.atlassian.net/browse/HW-81)). **Silkscreen is bundled in this JAR.** This release note corrects the description; it does not change the workflow.

### Save data

Keep existing save files when replacing a JAR. Scores, profile, currency, ownership, equipment and sound settings are stored next to the JAR; logs use the working directory. Verification used a fresh, separate folder with isolated working directory, `user.home` and temporary directory. No existing user saves were copied or overwritten. A new-profile unlock survived restart; compatibility with old saves was not tested.

This is the first fixed Sprint 2 snapshot. Never move this tag or replace its JAR; use a new patch version for corrections. [Compare with v0.1.0](https://github.com/eoieiie/hello-world-invaders/compare/v0.1.0...v0.2.0) · [Release convention](https://github.com/eoieiie/hello-world-invaders/blob/main/docs/release-conventions-proposal.md).

---

[Release v0.1.0](https://github.com/eoieiie/hello-world-invaders/releases/tag/v0.1.0) | [Download Invaders.jar](https://github.com/eoieiie/hello-world-invaders/releases/download/v0.1.0/Invaders.jar) | [SHA-256 file](https://github.com/eoieiie/hello-world-invaders/releases/download/v0.1.0/SHA256SUMS.txt)

## v0.1.0 — Sprint 1 — 2026-11-09

Fixed Sprint 1 snapshot of `main`. The moving `latest` prerelease remains available for everyday testing.

**Validation limitation:** the required `build` and `smoke` checks passed, but the overall CI run is **failed**. The Gradle download failed on three attempts (HTTP 504, then two 10-second read timeouts), so **JUnit tests did not execute**. This snapshot does not establish completion of Sprint 1's unit-test criterion.

- Source: [`88ef3397e99162807bb49247ee219c83c8e10f02`](https://github.com/eoieiie/hello-world-invaders/commit/88ef3397e99162807bb49247ee219c83c8e10f02)
- Artifact: `Invaders.jar`, 6,051,530 bytes, copied unchanged from the successful [Release run](https://github.com/eoieiie/hello-world-invaders/actions/runs/42579619731).
- SHA-256: `87685275bd5d3c3cad0e7ada7051602aa9cb9bf7b3e4a0fced523905ada8d69e`
- Runtime: Java 17 or newer. Run with `java -jar Invaders.jar`.
- Preparation and verification: 14 minutes (2026-11-09, 16:40–16:54 KST), assisted by Codex; includes CI investigation and clean-folder checks, excludes subsequent publication.

### Changes

- Menu stars stream outward from the centre; the Shop key hint uses consistent punctuation. [HW-32 / PR #4](https://github.com/eoieiie/hello-world-invaders/pull/4), [HW-55 / PR #5](https://github.com/eoieiie/hello-world-invaders/pull/5).
- Damaged high-score entries are skipped while valid entries continue to load. [HW-38 / PR #8](https://github.com/eoieiie/hello-world-invaders/pull/8).
- Added a shared menu-screen base and migrated High Scores to it. [HW-58 / PR #9](https://github.com/eoieiie/hello-world-invaders/pull/9).
- Added the Gradle Wrapper, a JUnit score-ordering test and CI report uploads. Execution on this commit remains unverified because of the download failure above. [HW-23 / PR #6](https://github.com/eoieiie/hello-world-invaders/pull/6).
- Added Jira-key checks and automatic reviewer routing. [HW-77 / PR #7](https://github.com/eoieiie/hello-world-invaders/pull/7).
- Adopted fixed sprint snapshots, release evidence and preparation-time records. [HW-41 / PR #12](https://github.com/eoieiie/hello-world-invaders/pull/12); release verification: [HW-42](https://helloworld-invaders.atlassian.net/browse/HW-42).

PR #11 / HW-46 (achievement-count display) is not included in this commit.

### Verification

| Check | Environment | Result |
| --- | --- | --- |
| Required `build` and `smoke` checks | GitHub Actions / Java 17 | Passed; smoke covers 10 seconds of startup, not gameplay |
| JUnit | GitHub Actions / Java 17 | Not executed: Gradle download failed; overall CI remains failed |
| JAR integrity | Download from `latest` targeting the selected SHA | Local SHA-256 matches GitHub's asset digest |
| Startup and resources | Windows 11 Home build 26300 / OpenJDK 27.0.1.0.3 | Title and outward-moving stars displayed; sprites and Silkscreen loaded; no exception in captured startup logs |
| Menu navigation | Same isolated JAR | Mouse entry to Achievements and Tutorial confirmed; both achievement pages displayed |

[CI run and job results](https://github.com/eoieiie/hello-world-invaders/actions/runs/42579619823) · [JUnit download failure](https://github.com/eoieiie/hello-world-invaders/actions/runs/42579619823/job/129039598818)

Keyboard input through the test tool was intermittent. ESC return, tutorial completion, movement/fire, pause/resume, complete levels, achievement unlocks and save/reload behavior were not verified in this release session. Java 17 was used by CI; local visual checks used Java 27 because no local Java 17 runtime was available. The damaged-score cases were not rerun for this snapshot. This is limited startup/menu validation, not a full gameplay regression test.

### Known issues and follow-up

- Some long achievement descriptions extend beyond the right edge at the default window size, observed during the visual check.
- Previously reported pause, restart-during-game-over, paused-item-timer and TWO_WAY accuracy issues were not retested here; this release does not claim to fix them.
- Restore JUnit execution and confirm a successful CI test result before claiming Sprint 1's unit-test criterion is complete.
- The rolling Release workflow's generated font wording is outdated: Silkscreen is bundled in this JAR. [HW-81](https://helloworld-invaders.atlassian.net/browse/HW-81).

### Save data

Scores and other game save files are stored beside the JAR. Preserve those files when replacing an existing JAR. Verification used a fresh directory with an isolated working directory, `user.home` and temporary directory; no existing saves were copied or overwritten. Save-format compatibility and migration were not tested. Both test game processes were closed after verification.

This is the first fixed Sprint 1 snapshot. Published tags and artifacts must not be replaced; use a new patch version for corrections.
