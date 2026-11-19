# Test Records

## HW-23: Score ordering test

- Recorded date: 2026-11-07
- Test: ScoreTest.sortsScoresInDescendingOrder
- Purpose: Verify that scores are sorted in descending order.
- Input: Scores of 100, 500, and 300.
- Expected result: 500, 300, 100.
- Local command: `./gradlew test`
- Local result: Passed.
- CI result: Passed.
- Failure detection: A temporary expected value of 999 caused
  the local test to fail. The correct value was restored.
- Scope: This record covers the JUnit ScoreTest only.
  The main-based tests (EffectIntegrationTest, FinalBossAttackTest
  and TwoHitEnemyTest) are compiled but not executed by the Gradle
  test task. SoundSettingsTest also has a main method, but its
  scenarios run through JUnit.

## Test summary

| Test | Jira key | Technique | Expected result | Result | Run date |
|---|---|---|---|---|---|
| ScoreTest.sortsScoresInDescendingOrder | HW-23 | Functional testing — descending-order sorting | Scores 100, 500, and 300 are sorted as 500, 300, and 100 | Passed in CI | 2026-11-17 |
| SoundSettingsTest.persistsSoundSettings (8 scenarios) | HW-51, HW-39 | Boundary values (0% and 100%), equivalence partitioning (valid, invalid and corrupt save files, I/O failures) | Volumes are saved, reloaded and clamped; corrupt or missing files fall back to defaults; an SFX change plays one rate-limited preview | Passed in CI | 2026-11-17 |
| FileManagerTest (6 tests) | HW-79, HW-38 | Equivalence partitioning (valid pairs, blank lines, non-numeric score, missing name line, empty file, trailing name) | Valid entries are read; broken entries are skipped without stopping the high score screen | Passed in CI | 2026-11-17 |
| EnemySpreadShotTest (6 tests) | HW-69 | Boundary values (spread chance just below and at each stage's threshold), equivalence partitioning (stages 1 to 3 vs later stages) | Stages 1 to 3 fire one bullet; later stages fire three below the threshold and one at it | Passed in CI | 2026-11-17 |
| MidBossSpreadShotTest (4 tests) | HW-69 | Boundary values (0.299999 and 0.30; minimum firing interval 500 ms) | The mid-boss spreads below 30%, keeps single shots at 30% and above, and never fires faster than the minimum interval | Passed in CI | 2026-11-17 |
| EnemyBulletRenderingTest (1 test) | HW-69 | Equivalence partitioning (horizontal speed -2, 0, 2) | Diagonal bullets lean in their travel direction; the drawing transform is restored | Passed in CI | 2026-11-17 |
| ItemSystemPauseTest (2 tests) | HW-68 | Regression test, equivalence partitioning (paused vs running) | A boost keeps its remaining time across a pause and still expires during play | Passed in CI | 2026-11-17 |
| KeyReleaseGateTest (4 tests) | HW-66 | Regression test, one test per gate state (key held when opened, not held, gate open, gate closed again) | Holding Space when the pause menu opens does not select an option until the key is released | Passed in CI | 2026-11-17 |
| AchievementsScreenTest (11 tests) | HW-46, HW-64 | Boundary values (0 unlocked, all unlocked, empty catalogue), equivalence partitioning (all vs locked-only filter) | The unlocked count and the locked-only filter are correct on both pages, including rows beyond the viewport | Passed in CI | 2026-11-17 |

The main-based tests EffectIntegrationTest, FinalBossAttackTest and
TwoHitEnemyTest are not run by `./gradlew test` and are not listed above.

### Evidence
- HW-23 (ScoreTest only): PR https://github.com/eoieiie/hello-world-invaders/pull/6,
  CI https://github.com/eoieiie/hello-world-invaders/actions/runs/42210163663 (2026-11-06)
- All nine test classes above (43 tests): CI on main at b5b2d99 (#27),
  https://github.com/eoieiie/hello-world-invaders/actions/runs/43986339202 (2026-11-17)
