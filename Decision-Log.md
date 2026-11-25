# Decision Log

## JUnit setup: Gradle with the Gradle Wrapper

Date: 2026-11-06

Related issue: HW-22

Status: Proposed

### Context
Our second-half working agreement requires unit testing, code review,
and regular quality checks. Multiple team members will add and run
tests throughout the remaining sprints.

The project currently uses javac commands for compilation. We need
a shared approach for running JUnit tests on team members' computers,
in IntelliJ IDEA, and in GitHub Actions.

The comparison follows the criteria in our team guidance:
installation and setup effort, CI integration, and ease of local
and IntelliJ execution.

### Options considered

1. JUnit managed through Gradle with the Gradle Wrapper.
2. JUnit Console Launcher standalone JAR, with compilation and
   execution managed through commands or scripts.

Both options support JUnit testing and can be integrated into CI.
The decision concerns how the team manages and runs tests,
rather than which option produces better tests.

### Comparison

| Criterion | Gradle with Wrapper | Standalone JAR |
|---|---|---|
| Initial setup | Requires build configuration and Wrapper setup | Can be added with fewer changes to the current javac workflow |
| Team members' PCs | Provides shared configuration and platform-specific Wrapper scripts | Requires consistent JAR versions, paths, and execution instructions |
| IntelliJ IDEA | Imports dependencies and source settings from the Gradle configuration | May require separate library and test-folder configuration |
| GitHub Actions | Can invoke the shared Gradle test task | Requires explicit download, compilation, and execution steps |
| Ongoing maintenance | Manages test dependencies and tasks in build configuration | Requires maintaining dependency files, paths, and scripts |

### Proposed decision

Adopt Gradle with the Gradle Wrapper to manage JUnit dependencies
and test execution.

### Rationale

Although Gradle requires more initial configuration, we consider
the recurring work of the whole team more important than minimizing
the first setup alone.

Our team has nine members, and testing is a continuing responsibility
across several sprints. A shared build configuration should reduce
repeated setup work and differences between individual environments.

The Gradle Wrapper specifies the Gradle version used by the project.
Once the Wrapper is included, team members do not need to install
Gradle separately. They still need a compatible JDK and access to
the required downloads.

Gradle also provides a common test task that can be used locally
and in GitHub Actions. IntelliJ IDEA can import the same build
configuration. This should make test execution easier to explain,
repeat, and maintain as more tests are added.

This approach supports our working agreement by making verification
repeatable and test results easier to collect. It does not guarantee
code quality by itself; meaningful tests and careful reviews remain
necessary.

### Trade-offs and scope

The standalone JAR remains a valid, simpler option. Scripts could
also make its execution consistent. However, the team would then
maintain the compilation commands, dependency paths, and
platform-specific execution details directly.

With Gradle, we accept additional configuration and learning effort,
including maintaining compatibility between Gradle, the JDK,
and any plugins used.

The initial adoption should focus on JUnit test execution.
It should avoid unnecessary changes to game code, source locations,
or release workflows.

Existing main-based regression checks must be accounted for:
adding Gradle does not automatically turn them into JUnit tests.

### Validation and follow-up

This recommendation is based on documentation review and the
current project structure. Local, IntelliJ, and CI execution
have not yet been verified.

Implementation and execution checks will be performed under HW-23.
They should confirm that tests run successfully and that a failing
test causes the CI test job to fail.

We will review the decision after two weeks, considering team
setup difficulties, execution reliability, and maintenance effort.

---

## Static analysis tool selection: SonarQube Cloud

Date: 2026-11-08

Related issue: HW-45

Status: Proposed

### Context

We need a static analysis tool to measure code complexity,
identify code quality issues, and track improvements across sprints.

### Options considered

1. PMD
2. Checkstyle
3. SonarQube Cloud

### Comparison

We reviewed widely used static analysis tools suitable for Java projects and selected PMD, Checkstyle, and SonarQube Cloud for comparison based on our project's code quality management needs.

#### PMD

**Advantages**

- Detects various code quality issues, such as unused variables, unnecessary code, and poor coding practices.

- Identifies methods and classes with high code complexity.

**Disadvantages**

- May report rule violations even in valid code (false positives).

- Requires initial configuration of analysis rules suitable for the project.

- Has limitations in detecting runtime errors and complex logical errors.

#### Checkstyle

**Advantages**

- Ensures consistent coding styles, including indentation, spacing, braces, and line length.

- Checks naming conventions for classes, methods, and variables.

- Checks the presence, format, and tags of Javadoc comments.

**Disadvantages**

- Has limitations in detecting complex logical errors and runtime issues.

- Supports some complexity checks but provides less comprehensive maintainability analysis than PMD.

#### SonarQube Cloud

**Advantages**

- Provides comprehensive analysis of maintainability issues, code complexity, and code duplication.

- Tracks changes in code quality metrics through repeated analysis.

- Provides a web dashboard to visualize analysis results.

- Integrates with GitHub to automate code quality analysis.

**Disadvantages**

- The free plan has limitations on the number of users, code size, and certain features.

- Is less specialized in detailed coding style checks, such as indentation and Javadoc, compared to Checkstyle.

### Proposed decision

Adopt SonarQube Cloud as our static analysis tool.

### Rationale

SonarQube Cloud provides comprehensive analysis of maintainability issues, code complexity, and code duplication, which are important aspects of our project's code quality management.

Checkstyle is effective at enforcing coding conventions and includes
some complexity checks. However, it does not by itself provide the
centralized quality dashboard we want for tracking improvements
across sprints.

PMD supports code quality and complexity checks, while its CPD tool
detects duplicated code. Tracking and visualizing results over time
requires additional setup.

In contrast, SonarQube Cloud provides a web dashboard that makes it easy to review analysis results and compare code quality metrics over time.

Although SonarQube Cloud is less specialized in detailed coding style checks than Checkstyle, we determined that measuring and continuously monitoring code complexity and maintainability are more important for our project.

Therefore, we propose adopting SonarQube Cloud to regularly measure code quality and track improvements across sprints.

### Validation and follow-up

We will verify that SonarQube Cloud can analyze our Java project successfully and that the selected plan supports our required analysis features and quality profile configuration.

We will clarify which complexity metric to use for the “methods with complexity over 10” measure and record cyclomatic and cognitive complexity separately.

After two weeks of use, we will review the setup usefulness of findings, and limitations of the selected plan to determine whether SonarQube Cloud continues to meet our team's needs.

## Static Analysis Tool Change: SonarQube Cloud → PMD

- Date: 2026-11-14
- Related issue: HW-45
- Status: Decision to adopt PMD

### Background

We initially selected SonarQube Cloud to visualize code quality metrics and track changes across sprints.

However, during implementation, the rule and quality profile configuration restrictions in our current free plan made it difficult to configure the method-level complexity measurement approach required by our project.

Our project needs to measure not only overall complexity but also the cyclomatic complexity of individual regular methods, recording the counts and percentages of methods with complexity ≤ 10 and > 10. We also need to distinguish cyclomatic complexity from cognitive complexity.

SonarQube Cloud does support complexity analysis. However, our current free plan restricts the custom quality profile features needed to activate specific rules or adjust their thresholds, limiting our ability to collect complexity scores for all applicable methods in the desired way.

We therefore considered SonarQube Community Build and PMD as alternatives that could support our requirements without an additional subscription cost.

### Alternatives Considered

#### SonarQube Community Build

In our local environment, we were able to configure a custom quality profile and rule threshold to measure method-level cyclomatic complexity. We used the S1541 rule with its threshold set to 0 and extracted the analysis results to produce our existing quality metrics.

However, continuous analysis through GitHub Actions would require running a SonarQube server and configuring connectivity and authentication so that the workflow runner could access it.

GitHub Actions integration is supported, but we determined that server operation and initial integration would require additional setup time and maintenance in our current team environment.

#### PMD

PMD can run as part of the project's build or CI workflow without a separate, continuously running analysis server.

Analysis rules and thresholds can be maintained in the repository. This makes PMD suitable for introducing cyclomatic complexity checks first and gradually expanding the analysis scope.

However, replacing SonarQube's centralized dashboard requires a separate approach for storing analysis reports and aggregating metrics across sprints.

### Decision

We will use PMD for future automated static analysis.

Initially, we will introduce cyclomatic complexity analysis for regular methods. We will aim for a complexity of 10 or less and review methods exceeding 10.

After validating the configuration and analysis results, we will gradually introduce rules covering naming, coding style, potential defects, design, readability, and documentation, following Code Quality Review Checklist v2.

Duplicate code detection will be introduced separately using PMD's CPD. Cognitive complexity will be managed as a separate metric after confirming the applicable rules and aggregation method, rather than being combined with cyclomatic complexity.

### Rationale

- Avoid the custom rule configuration restrictions of our current Cloud plan.
- Run analysis without operating a separate, continuously running SonarQube server.
- Maintain rules and thresholds in the repository.
- Support analysis execution and report storage through GitHub Actions.
- Start with cyclomatic complexity and gradually introduce additional validated rules.

This change is based on our project requirements and the team's setup and maintenance capacity, rather than a lack of analysis capabilities in SonarQube Community Build.

### Validation Results

**This validation was not performed directly in the team repository, `eoieiie/hello-world-invaders`.** We set up a `spaceInvaders` folder in a separate personal repository and verified the complexity analysis and GitHub Actions checks through a PR containing HW-70-related code changes.

The results and screenshots below are from validation performed in the personal repository. After applying the configuration to the team repository, we will verify that the same rules and workflow operate as expected.

We confirmed that the `Method Complexity / complexity (pull_request)` check ran on the PR and displayed the complexity of changed methods together with their pass/fail results against a threshold of 10.

The analysis scope shown in this validation covers **implemented methods containing changed lines in the PR**, including code deletions within methods. Therefore, the results below do not represent a complete analysis of all methods in the project.

| Validation Item | Observed Result |
|---|---|
| PR Check Execution | Confirmed that the `Method Complexity / complexity (pull_request)` check started on the PR. |
| Analysis Scope Display | Confirmed that the report identified its scope as implemented methods containing changed lines in the PR. |
| Method-Level Results | Confirmed that file paths, line numbers, method names, complexity values, and pass/fail results were displayed. |
| Results Within the Threshold | Methods with complexity ≤ 10 were marked as passed (✅). |
| Results Exceeding the Threshold | `Core.main(String)`, with a complexity of 19, was marked as failed (❌). |
| Final Check Status | The GitHub check was marked as failed in the run containing a method that exceeded the threshold. |

These results provided examples of both passing and failing classifications against the threshold.

#### Applied Rules and Configuration

- **PMD Version:** 6.55.0
- **Validation Environment:** A PR containing HW-70-related changes to SpaceInvaders code copied into a personal repository.
- **Analysis Scope:** Implemented regular methods containing changed lines in the PR.
- **Pass/Fail Criterion:** The complexity check fails if an analyzed method has a cyclomatic complexity greater than 10.

<!-- Insert a screenshot of the rule configuration below. -->

#### 1. Starting the Analysis Check on a PR

We confirmed that the `Method Complexity / complexity (pull_request)` check appeared as in progress on the PR page.

This confirmed that the GitHub Actions check for complexity analysis had started for the PR.

<img width="933" height="162" alt="Method Complexity check in progress on the PR" src="https://github.com/user-attachments/assets/b6466a48-685d-4786-ad43-278cf9b008d6" />

#### 2. Method-Level Complexity Results

The analysis results displayed the file location, method name, complexity value, and pass/fail result for each analyzed method.

Of the 11 methods shown in the screenshot, 10 passed with complexity ≤ 10, while `Core.main(String)` exceeded the threshold with a complexity of 19.

<img width="890" height="740" alt="Method-level complexity results showing ten passing methods and one failing method" src="https://github.com/user-attachments/assets/a4897aec-b191-43da-ad90-161c937b7bde" />

These results demonstrated that reviewers could inspect the complexity of changed methods and identify methods exceeding the threshold for improvement.

#### 3. Failed Check When the Threshold Is Exceeded

We confirmed that the final PR status showed the `Method Complexity / complexity (pull_request)` check as failed. The displayed execution time was 14 seconds.

The method-level results showed that `Core.main(String)` exceeded the threshold, and the final check also displayed a failed status. This demonstrated that threshold violations could be identified during PR review.

<img width="932" height="327" alt="Method Complexity check marked as failed after 14 seconds" src="https://github.com/user-attachments/assets/095a239c-7688-4851-8123-8791a87d8d3c" />

### Follow-up

The current PR check is used to inspect the complexity of changed methods. For methods exceeding the threshold, we will consider simplifying branches or separating responsibilities. If immediate improvement is impractical, we will document the reason and follow-up tasks.

Sprint-wide quality metrics will be managed separately from PR check results. Calculating the percentages of all regular methods with complexity ≤ 10 and > 10 requires a separate analysis of the entire production source code, rather than only changed methods.

Existing SonarQube analysis results will be preserved as records of previous sprints. SonarQube and PMD may differ in their complexity calculation methods and analysis scope, so differences in metrics before and after the tool change will not automatically be interpreted as improvements or declines in code quality.

The full-project PMD analysis results will be recorded as a new baseline. Subsequent sprint comparisons will use consistent tool versions, rule configurations, and analysis scope.

After further validating the initial cyclomatic complexity configuration and results, we will gradually introduce the remaining rules according to Code Quality Review Checklist v2.

---

## Release conventions

- Jira: [HW-41](https://helloworld-invaders.atlassian.net/browse/HW-41)
- Author: Junhyeok Han
- Proposed: 2026-11-09
- Status: **Accepted**
- Approved: 2026-11-09 by Byeongjoo in [PR #12](https://github.com/eoieiie/hello-world-invaders/pull/12)
- Review date: 2026-11-23

Source document: [Accepted release convention](https://github.com/eoieiie/hello-world-invaders/blob/c6b90a37d8460b7df58a574fcbacae53971dd12c/docs/release-conventions-proposal.md).

### Context

The team needs a reproducible build and release notes for each sprint review.
The existing Release workflow publishes `Invaders.jar` after a push to `main`,
replacing the prerelease named `latest`. This is useful for daily testing, but
does not preserve each sprint's artifact.

### Options considered

| Option | Benefit | Cost or limitation |
| --- | --- | --- |
| Keep `latest` only | No additional publishing step | Earlier sprint artifacts and notes are replaced |
| Keep `latest` and publish a fixed version per sprint | Preserves the exact demo build and evidence | A small manual verification and publishing step each sprint |
| Add release branches and a separate tag-triggered workflow | Supports independent maintenance lines | More workflow and branch maintenance for one active development line |

### Decision

Choose the second option without changing the existing workflow in this task.

#### Names and tag behavior

- Keep `latest` as the moving prerelease produced from `main`. It is a convenience
  download, not a permanent version identifier.
- Use `v0.<sprint>.<patch>` for fixed sprint snapshots: `v0.1.0` for the first
  Sprint 1 snapshot, `v0.2.0` for Sprint 2, and so on. Increment the patch number
  for a corrected snapshot of the same sprint, such as `v0.1.1`.
- This is a project-specific pre-1.0 convention using the familiar
  `MAJOR.MINOR.PATCH` layout. The minor number identifies the sprint; it does not
  promise an API compatibility contract or automatically make the final sprint
  `v1.0.0`.
- Create each fixed version tag on the exact, verified `main` commit. Never move
  or reuse a published version tag. Publish a new patch version for a correction
  and explain what changed.
- Decide whether to name the final delivery `v1.0.0` separately, based on the
  final acceptance criteria and the lead's approval.

#### When to publish

1. Select a merged `main` commit after its required checks pass and the intended
   sprint changes have been reviewed.
2. Verify the corresponding Release run succeeded. Obtain the JAR for that exact
   source SHA, record its digest, and launch it in an isolated test directory.
3. Publish the fixed sprint snapshot and its release notes before Tuesday
   planning. Record known bugs and unverified checks explicitly. A title-screen
   smoke check is not a full gameplay test.
4. If verification cannot finish in time, record the reason and remaining work
   instead of labeling the snapshot ready.

#### Artifact and evidence

- Attach the verified `Invaders.jar` to the fixed release. Record the full commit
  SHA, build-run link, SHA-256, runtime requirement, test results, and related
  Jira and PR links using the [release notes template](https://github.com/eoieiie/hello-world-invaders/blob/c6b90a37d8460b7df58a574fcbacae53971dd12c/docs/release-notes-template.md).
- Check that the downloaded `latest` asset still corresponds to the selected
  commit. If `latest` has moved, obtain or build an artifact from the selected
  commit and verify it before publication. Do not attach a different commit's
  JAR to the old tag.
- Mirror the version's notes on the Wiki Release Notes page and keep earlier
  entries.
- Use Java 17 or newer and `java -jar Invaders.jar`. Keep existing saved game
  files when replacing the JAR; record and verify any save-format changes.
- Manual Release workflow runs must target `main`. A version-tag push alone
  does not trigger the current workflow.

### Rationale

Fixed snapshots preserve evidence for sprint demonstrations while `latest`
stays convenient for everyday testing. The team can use the existing build
without maintaining a second release pipeline. A patch suffix makes corrections
explicit without rewriting earlier evidence.

### Scope and follow-up

This document does not create a tag, publish a release, change workflow triggers,
or introduce a release branch. A tag-triggered workflow would be a separate
automation proposal and implementation task.

HW-42 records verification of the existing workflow and released JAR. Record the
time spent on each release, including SHA-256 verification, launching the JAR in
a clean folder, and checking that the `latest` asset matches the source commit.
At the review on 2026-11-23, assess the publishing effort, wrong-version
incidents, and use of snapshots in sprint reviews to judge whether the benefits
justify the work.

The existing workflow notes describe the project font as absent, although
Silkscreen is already tracked and selected by the code. Correcting that wording
is a separate follow-up; this document does not change the workflow.

### References

- [Working Agreement](https://github.com/eoieiie/hello-world-invaders/wiki/Working-Agreement)
- [Decision Log destination](https://github.com/eoieiie/hello-world-invaders/wiki/Decision-Log)
- [Release Notes destination](https://github.com/eoieiie/hello-world-invaders/wiki/Release-Notes)
- [Workflow at the reviewed commit](https://github.com/eoieiie/hello-world-invaders/blob/0467dd34bfad4ef634857803e52dae1e90aa91cc/.github/workflows/release.yml)
- [Existing rolling release](https://github.com/eoieiie/hello-world-invaders/releases/tag/latest)

---

## Screen rules: how far green reaches, and ESC on Tutorial

- Author: Jaeone Park (screen-rules owner)
- Date: 2026-11-10
- Status: **Accepted**
- Written into: [Screen Rules](https://github.com/eoieiie/hello-world-invaders/wiki/Screen-Rules), rules 3 and 5
- Review date: 2026-11-24

### Context

Screen Rules carried two open decisions from the first half. Neither was a
bug, but while they stayed open a reviewer could not say whether a screen
broke the rules. PR #9 added `MenuScreen`, which draws the title and the
footer for its subclasses, so the footer wording it defaults to and the colours
around it should be settled before more screens move onto it.

### Decision 1: green means selected, on, or available

**Options considered**

| Option | Benefit | Cost |
|---|---|---|
| Keep #29: green only for the title and the selected row | Narrowest rule, easiest to check | About a dozen places in Customize and Shop become violations; each needs a new colour for *on*/*active*/*unlocked* |
| Widen: green for selected, on, or available | Matches what the screens already do on purpose | One more meaning to remember when reviewing |

**Decision:** widen the rule. Green may mark the title, the selected row, and
any state that is on, active or unlocked. Green must never mark something that
is off, locked or unavailable.

**Rationale:** the dozen uses in Customize and Shop are consistent with each
other and read as deliberate, not as drift. They all mean "this is good / this
is yours", the same meaning green already has for the selected row. Rewriting
them would change two working screens to satisfy a rule that was never written
with those states in mind.

### Decision 2: Tutorial says `esc back`

**Options considered**

| Option | Benefit | Cost |
|---|---|---|
| Keep `esc menu` | Names the destination; the wording #84 chose when it closed #81 | The only menu screen that does not say `esc back`; needs an exception in rule 3 |
| Change to `esc back` | Same as the other five screens and the `MenuScreen` default; matches #29 "ESC goes back, everywhere" | A one-line code change |

**Decision:** Tutorial ends its footer with `esc back`. The footer becomes
`s skip to stage 1, esc back`.

**Rationale:** both wordings are accurate, so the deciding factor is
consistency. The player learns one word for ESC on every screen, rule 3 needs
no exception, and if Tutorial later moves onto `MenuScreen` the default
already fits. The only remaining exception is Cash out, where ESC really does
something different (ends the run).

### Follow-up

- `TutorialScreen.java:178`: change `esc menu` to `esc back` (Jira bug, one line).
- No code change is needed for decision 1; Screen Rules rule 5 now describes the
  existing screens.
- At the review date, check whether any new screen used green for something
  that is off or locked, and whether the wider rule caused review arguments.

---

## Schedule: feature freeze moved to Nov 24

Date: 2026-11-10

Related issue: HW-85

Status: Accepted (Byeongjoo)

### Context
The plan froze features on Fri Dec 4, four days before the presentation. Exams in other courses fall in the last weeks of the semester, so bug fixing and presentation work would land in the busiest time for everyone.

### Decision
- Features until Tue Nov 24, the end of Sprint 3. After that, only bug fixes, tests and refactoring.
- Final release on Dec 1. Sprint 5 is for small fixes and the presentation.
- Hours stay at about 6 per person per week. We cut scope, not add hours.

### Trade-offs
- Two feature sprints instead of three. Proposals that do not fit, such as HW-63, wait or are dropped, and the reason is recorded.
- Refactoring the most complex methods moves after the freeze, so it conflicts with fewer feature PRs.

### Review
At Sprint 4 planning on Nov 24: how many planned stories were merged by the freeze, and what was dropped and why.

---

## Main menu title: amber instead of green

Date: 2026-11-11

Related issue: HW-62

Status: Accepted (Jaeone and Hyeokjun; Yongtae implements)

### Context
Yongtae proposed three title mockups for the main menu — cyan, violet and
amber — and asked which to implement. Rule 5 of the Screen Rules says a screen
title is green, decided on 10 November as part of "green means selected, on,
or available". The page did not cover the main menu title at all.

### Decision
The main menu title is amber. Every other screen title stays green.

### Why
Green already carries meaning on these screens: the selected row, and anything
on, active or unlocked. The main menu is the only screen where a title sits
directly above a selected row, so a green title competes with `> PLAY <`. Cyan
was rejected for being close enough to green to read as the same signal.

The change is confined to `DrawManager.drawTitle`, which only `TitleScreen`
calls. The other seven screens use `drawScreenTitle` and are untouched.

### Trade-offs
- One title no longer matches the rest, which looks like drift unless the
  reason is written down. That is why this entry exists and why Rule 5 now
  states the exception.
- Yongtae was leaning towards cyan. Two of three preferred amber and he said he
  would implement whichever we settled on. The decision is one line in each
  document and can be reversed cheaply if he disagrees.

### Review
If another screen ever puts a title directly above a selected row, revisit
whether this is a main-menu exception or a general rule about titles next to
selections.

---

## Motion rules: durations, easing and colours

- Author: Jaeone Park (screen-rules owner)
- Date: 2026-11-19
- Status: **Accepted**
- Written into: [[Screen Rules]], rule 7
- Review date: 2026-11-24

Sprint 3 is a polish sprint and eight people are writing animation at once, so
timings had to be settled before the work rather than reconciled after it.

The four duration steps (100 / 200 / 300 / 600 ms) are not new numbers. Each is
already in the game or in an open PR: `HitFlash` and `RespawnBlink` at 100,
menu selection at 200 on four screens, `RunSummaryCounters` at 300,
`DamageDimEffect` at 600. Picking values already in use means no open PR has to
change to comply — #32 and #33 both land on a step as written.

Easing is close to new. Almost every effect computes `(now - start) / duration`
and uses it raw; the exception is `WarpIn`, which already had a private cubic
ease-out. Three curves — linear, easeOut, easeInOut — from one shared `Easing`
class, so nobody writes their own, with easeOut matching WarpIn's curve so it
can move across later without looking different.

(Corrected 20 November. This entry and rule 7 both first said there was no
easing anywhere, which was wrong — Hyeokjun found `WarpIn.ease`. Hyeokjun also
settled where the class lives: in the screen-fade PR, #36.)

Colours do not change. Rule 5 still decides them and motion only moves alpha.

Recorded as rule 7 on [[Screen Rules]]. The current-state table was refreshed
in the same edit: all five violations it had listed since 11 November are
closed, and one new one is open — the title screen's exit confirmation hint.

(Updated 21 November. PR #34 closed that hint. The table now carries the run
summary instead, which had never been listed on it at all. See the 21 November
entry below.)

## Counters stay linear, and a screen's own motion waits for the fade

- Author: Jaeone Park (screen-rules owner)
- Date: 2026-11-21
- Status: **Accepted**
- Written into: [[Screen Rules]], rule 7
- Review date: 2026-11-24

### Context

Reviewing #32 (run summary counters) turned up two questions that rule 7 as
written on 19 November did not answer. Hyeokjun raised both and left the first
to me as rules owner.

### Decision 1: digit counters are linear

Rule 7's curve table puts "anything arriving" on `easeOut`, and a counter
arriving at its final value fits that wording. It is still the wrong curve.
Easing a number makes its last increments crawl, so the figure reads as stuck
just short of its target — the player is reading digits, not watching motion,
and a clean stop is better than a soft one. Rule 7 now names counters as a
second exception, next to the impact clause added on 19 November after PR #33.

The pattern is deliberate: the rule holds, the exception is named, and the
reason sits on the page instead of in a pull request thread where the next
reviewer will not find it.

### Decision 2: a screen's own motion starts after the fade

PR #36 made `Frame.setScreen` begin a 300 ms fade from black before `run()`
returns. I did not think that through for screens that start animating at the
top of `run()`, and #32 is the first one.

Measured on the run summary: during the first row's full 300 ms count-up the
screen is 50% black on average. At 100 ms the overlay is still 85% black while
the counter is already a third done, and the row lands on its final value at
the millisecond the fade clears. The first row's animation is effectively
invisible.

A screen's own clock now starts `ScreenTransition.DURATION_MILLIS` after
`run()` begins, taken from the constant rather than a literal 300, so it
follows the fade if the fade ever changes.

### Consequence: HW-119 is not optional

That offset puts the run summary's four 300 ms rows at 1.5 s. Rule 7 calls
anything over a second a cutscene and asks for a skip key — a line the 1.2 s
version had already crossed without anyone noticing. Leaving the screen early
with space or esc is not a skip; it exits instead of revealing the numbers. So
HW-119, space skips the game over animation, is what keeps this screen inside
rule 7, and it needs to land before the freeze on 24 November.

(Corrected 25 November. That last sentence is wrong. #38 landed on time, but
it adds `space skip to results` to the game over animation on `GameScreen`
and does not reach the counters on `ScoreScreen`, so the run summary has no
skip key either way. #32 also merged without the offset, so its sequence is
1.2 s rather than 1.5 s. #45 did take the offset. Both sequences are now
listed as named exceptions under rule 7's duration section, with the reason
each one stands, rather than being left as a clause nothing satisfies.)

### Credit

Both were found by Hyeokjun on #32. The second is a defect in my own #36, not
in #32.
