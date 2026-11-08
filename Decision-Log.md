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

After two weeks of use, we will review the setup effort, usefulness of findings, and limitations of the selected plan.

After two weeks of use, we will review the setup effort, usefulness of findings, and limitations of the selected plan to determine whether SonarQube Cloud continues to meet our team's needs.