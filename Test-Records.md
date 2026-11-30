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
| KeyReleaseGateTest (4 tests; 6 since #38 on 2026-11-23) | HW-66 | Regression test, one test per gate state (key held when opened, not held, gate open, gate closed again) | Holding Space when the pause menu opens does not select an option until the key is released | Passed in CI | 2026-11-17 |
| AchievementsScreenTest (11 tests) | HW-46, HW-64 | Boundary values (0 unlocked, all unlocked, empty catalogue), equivalence partitioning (all vs locked-only filter) | The unlocked count and the locked-only filter are correct on both pages, including rows beyond the viewport | Passed in CI | 2026-11-17 |

The main-based tests EffectIntegrationTest, FinalBossAttackTest and
TwoHitEnemyTest are not run by `./gradlew test` and are not listed above.

### Evidence
- HW-23 (ScoreTest only): PR https://github.com/eoieiie/hello-world-invaders/pull/6,
  CI https://github.com/eoieiie/hello-world-invaders/actions/runs/42210163663 (2026-11-06)
- All nine test classes above (43 tests): CI on main at b5b2d99 (#27),
  https://github.com/eoieiie/hello-world-invaders/actions/runs/43986339202 (2026-11-17)

## Sprint 3 and 4 tests

Test classes added after 2026-11-17. Each row names the PR that added it.

| Test | Jira key | PR | Technique | Expected result | Result | Run date |
|---|---|---|---|---|---|---|
| ItemSystemPracticeTest (1 test) | HW-70 | #31 | Regression test | A practice run does not replace the current run | Passed in CI | 2026-11-24 |
| HitFlashTest (5 tests) | HW-101 | #33 | Boundary values (before, during and after the flash duration), invalid input (non-positive duration) | The flash is on only during its duration and restarts when hit again | Passed in CI | 2026-11-24 |
| RespawnBlinkTest (3 tests) | HW-101 | #33 | Equivalence partitioning (first, second and third blink interval) | The ship is shown right after a hit, hidden in the second interval and shown again in the third | Passed in CI | 2026-11-24 |
| ParticleTest (2 tests) | HW-101 | #33 | Functional testing — movement over time | Debris is thrown upward, then falls below its start | Passed in CI | 2026-11-24 |
| LevelBackgroundTest (13 tests, parameterized) | HW-114, HW-115 | #35 | Boundary values (levels 0, -1 and 11; timestamps 0 and very large), equivalence partitioning (nebula, mid-boss and final-boss themes) | Every level has its own non-black theme, and the stars drift while the screen stays covered | Passed in CI | 2026-11-24 |
| EasingTest (5 tests) | HW-111, HW-114 | #36 | Boundary values (start 0 and end 1, clamped input), property checks (never goes backwards, symmetric) | Every curve runs from 0 to 1 without going backwards; ease-out matches the curve WarpIn already uses | Passed in CI | 2026-11-24 |
| ScreenTransitionTest (5 tests) | HW-111, HW-114 | #36 | Boundary values (before the fade, start, end), state transition (a new screen restarts the fade) | Each screen fades in from black to clear and stays clear afterwards | Passed in CI | 2026-11-24 |
| TutorialSeenTest (2 tests) | HW-104 | #40 | Equivalence partitioning (first run vs later run) | The tutorial shows on the first run only | Passed in CI | 2026-11-24 |
| HudFeedbackTest (3 tests) | HW-114 | #42 | State transition (pause and reset), equivalence partitioning (score gain vs loss, last life) | Score glow ignores score loss; pause and reset do not carry effects over; the lost-life outline uses the removed slot | Passed in CI | 2026-11-24 |
| ShipVerticalBandTest (7 tests) | HW-105 | #43 | Boundary values (top and bottom edge, a step that would cross an edge), invalid input (top below bottom) | The ship moves only inside its band and lands exactly on an edge | Passed in CI | 2026-11-24 |
| HudLayoutTest (4 tests) | HW-118 | #44 | Boundary values (maximum lives, score, coins and gems) | HUD values do not overlap at their maximum, large balances shorten to at most four characters | Passed in CI | 2026-11-24 |
| WavePacingTest (2 tests) | HW-109 | #45 | Equivalence partitioning (early vs late formations) | Early formations use shorter movement intervals; late formations have six columns and keep their row progression | Passed in CI | 2026-11-24 |
| StageIntroTest (1 test) | HW-109 | #45 | Functional testing — timing | The stage label stays after the warp and gameplay starts at 1200 ms | Passed in CI | 2026-11-24 |
| RunSummaryCountersTest (11 tests) | HW-100 | #32 | Boundary values (zero and negative elapsed time, exact end, late frames), invalid input (duration, row) | Counters never overshoot or reverse, end on exact values, and keep negative scores | Passed in CI | 2026-11-24 |
| LifeBonusTest (3 tests) | HW-103 | #46 | Regression test, boundary values (one life left, extra lives, game over) | 100 points per extra life; no bonus and no penalty on game over | Passed in CI | 2026-11-24 |
| BulletPoolTest (4 tests) | HW-124 | #50 | Equivalence partitioning (same size vs different size), state-based testing (a recycled bullet is reset) | A recycled bullet is reused only for the same size and comes back with a fresh position, speed and sprite | Passed in CI | 2026-11-27 |
| GameStateTest (4 tests) | HW-124 | #50 | Equivalence partitioning (negative values, three constructors) | Every constructor keeps its values in place; negative values become 0 | Passed in CI | 2026-11-27 |
| EnemyShipFormationTest (7 tests) | HW-124 | #50 | Equivalence partitioning (living vs destroyed ships), boundary values (no ship alive) | Ships start on the grid; removal and the next shooter skip destroyed ships | Passed in CI | 2026-11-27 |
| ItemDefinitionsTest (11 tests) | HW-128 | #47 | Equivalence partitioning (one rule per effect kind), invalid input (definitions that break a rule), boundary values (Boost multiplier at 1.0) | The default catalog passes validation; each kind of broken definition is rejected | Passed in CI | 2026-11-27 |
| WarpInCharacterizationTest (5 tests) | HW-131 | #48 | Characterization test (pixel checksums recorded at v0.3.0), boundary values (frames on and just below each stage boundary) | Every warp frame draws the same pixels as at v0.3.0, and the graphics state is restored | Passed in CI | 2026-11-27 |
| ItemInventoryTest (4 tests) | HW-141 | #51 | Boundary values (index -1 and capacity, last free slot), invalid input (storing in an occupied slot) | A failed operation keeps the player's items; consuming frees only its own slot | Passed in CI | 2026-11-27 |
| ItemEffectSystemTest (2 tests) | HW-141 | #51 | Boundary values (Rapid Fire at its stack limit), equivalence partitioning (stage-only vs run-wide effects) | A pickup over the limit is rejected; level end removes Boost and keeps Rapid Fire stacks | Passed in CI | 2026-11-27 |
| LevelClearCollectTest (3 tests) | HW-130 | #52 | Regression test, boundary values (stack at its limit, full inventory) | Drops left on the field at level clear are collected, turned into score at the limit, or cleared if they do not fit | Passed in CI | 2026-11-27 |
| CurrencyManagerTest (3 tests) | HW-144 | #54 | Boundary values (spending exactly the balance, one coin more than the balance), functional testing (adding and spending) | Adding and spending change the balance correctly; spending more than the balance fails and keeps it; spending exactly the balance leaves 0 | Passed in CI | 2026-11-28 |
| PurchaseManagerTest (3 tests) | HW-144 | #54 | Boundary values (balance one coin below the price, exactly the price), equivalence partitioning (enough vs not enough coins) | A purchase takes the price and grants the item; with too few coins it returns INSUFFICIENT_FUNDS and changes nothing; the exact price is enough | Passed in CI | 2026-11-28 |
| GameScreenUpdateTest (20 tests) | HW-135 | #55 | Characterization test (written before update() was split, unchanged after), state transition (pause, game over, level clear, screen end), boundary values (side borders, key debounce, finish delay) | One frame of update() moves, fires, pauses, ends the game and pays level rewards the same way before and after the split | Passed in CI | 2026-11-29 |
| LevelClearDiamondsTest (3 tests) | HW-135 | #55 | Equivalence partitioning (normal play vs boss practice, boss levels vs other levels) | Normal play pays the level number; boss practice pays a fixed amount for the two boss levels and nothing for others | Passed in CI | 2026-11-29 |
| GameScreenDrawTest (17 tests) | HW-136 | #56 | Characterization test (written before draw() was split, unchanged after; checks pixel colours in known places), state-based testing (playing, paused, stage intro, game over, achievement popup) | Each state draws what it should and hides what it should not, before and after the split | Passed in CI | 2026-11-29 |
| ShipSelectDrawInfoCharacterizationTest (18 tests) | HW-142 | #53 | Characterization test (text and colours shown before the refactor), equivalence partitioning (owned, locked and limited items; upgrades and effects on, off and not in the shop) | The ship select info panel shows the same text and colours in every state after the refactor | Passed in CI | 2026-11-30 |

### Evidence (sprint 3 and 4)
- Main at 3e5b4fa (#45): the CI "Unit tests" job passed (the log does not print a test count),
  https://github.com/eoieiie/hello-world-invaders/actions/runs/45315277748 (2026-11-24)
- Main at 8548c10 (#52), after #47, #48, #50 and #51: the CI "Unit tests" job passed,
  https://github.com/eoieiie/hello-world-invaders/actions/runs/45985392234 (2026-11-27)
- Main at 271f099 (#54), after the economy and shop tests: the CI "Unit tests" job passed,
  https://github.com/eoieiie/hello-world-invaders/actions/runs/46160482317 (2026-11-28)
- Main at 52b400e (#53), after #49, #55 and #56: the CI "Unit tests" job passed,
  https://github.com/eoieiie/hello-world-invaders/actions/runs/46337506618 (2026-11-30)
- Local run on main at 52b400e: `./gradlew clean test`, 216 tests, 0 failures, 0 errors (2026-11-30)
- Local run on tag v0.3.0 (3e5b4fa): `./gradlew clean test`, 112 tests, 0 failures, 0 errors (2026-11-26)
