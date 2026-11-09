# Release Notes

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
