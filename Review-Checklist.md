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