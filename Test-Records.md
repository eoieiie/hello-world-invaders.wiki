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
  The existing main-based tests are compiled but not executed
  by the Gradle test task.

## Test summary

| Test | Jira key | Technique | Expected result | Result | Run date |
|---|---|---|---|---|---|
| ScoreTest.sortsScoresInDescendingOrder | HW-23 | Functional testing — descending-order sorting | Scores 100, 500, and 300 are sorted as 500, 300, and 100 | Passed locally | 2026-11-12 |

### Evidence
- PR: https://github.com/eoieiie/hello-world-invaders/pull/6
- CI: https://github.com/eoieiie/hello-world-invaders/actions/runs/42210163663