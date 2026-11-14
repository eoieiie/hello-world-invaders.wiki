## Code Quality Review Checklist v1

SonarQube Cloud analysis will run through GitHub Actions.
The following criteria guide the selection of analysis rules
and metrics, within the tool's supported capabilities.

- **Naming:** Check compliance with configured naming conventions.
- **Coding Style & Formatting:** Check coding style using supported rules.
- **Duplicate Code:** Detect duplicated code and measure duplication.
- **Potential Side-effects:** Detect potential defects that may affect existing behavior, where supported by static analysis.
- **Design:** Detect structural issues and unnecessary complexity covered by analysis rules.
- **Readability:** Detect code patterns that make control flow and expressions difficult to understand.
- **Documentation:** Check comments and documentation using supported rules.
- **Complexity:** Measure cyclomatic and cognitive complexity and check against agreed thresholds.

Automated analysis covers only issues detectable by the selected
rules. Findings that require project context remain subject to PR review.

## Code Quality Review Checklist v2

We will transition from SonarQube Cloud to PMD for code analysis. Initially, we will apply the cyclomatic complexity rule, then gradually expand the scope after validating the configuration and analysis results.

### 1. Initial Focus: Cyclomatic Complexity

- **Scope:** Regular methods in production Java source files.
- **Threshold:** Aim for a cyclomatic complexity of 10 or less per method and review methods exceeding 10.
- **Review:** Consider simplifying branches or separating responsibilities in methods exceeding the threshold. If immediate improvement is impractical, document the reason and follow-up tasks.
- **Reporting:** Record the total number of methods analyzed, along with the counts and percentages of methods with complexity ≤ 10 and > 10.
- **Change Impact:** Check the complexity of methods added or modified in each PR.

### 2. Gradual Expansion After Validation

Once the initial analysis works as expected and no issues are found with the results, gradually introduce the following checks where supported by PMD.

- **Naming:** Check compliance with configured naming conventions.
- **Coding Style & Formatting:** Check coding style using supported rules.
- **Duplicate Code:** Detect duplicated code and measure duplication.
- **Potential Side-effects:** Detect potential defects that may affect existing behavior, where supported by static analysis.
- **Design:** Detect structural issues and unnecessary complexity covered by analysis rules.
- **Readability:** Detect code patterns that make control flow and expressions difficult to understand.
- **Documentation:** Check comments and documentation using supported rules.