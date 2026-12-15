# Snyk – Application Security Testing Platform

## 1. Introduction

### What is Snyk?

Snyk is a developer-focused application security platform designed to identify and help remediate security vulnerabilities in software projects.

It integrates security testing into development workflows and supports multiple areas of application security, including source code, open-source dependencies, container images and infrastructure as code.

Official website: [https://snyk.io/](https://snyk.io/)

### Why is Snyk used?

Modern applications depend on source code, third-party libraries, frameworks, container images and infrastructure configurations. Security weaknesses can exist in any of these components.

Snyk helps development and security teams:

- Identify vulnerable dependencies.
    
- Detect security issues in source code.
    
- Review container image vulnerabilities.
    
- Identify infrastructure-as-code misconfigurations.
    
- Prioritize security findings.
    
- Generate reports.
    
- Integrate security checks into CI/CD pipelines.
    

---

## 2. Main Snyk Products

Snyk provides several security testing capabilities.

|Product|Purpose|
|---|---|
|Snyk Open Source|Identifies known vulnerabilities in open-source dependencies.|
|Snyk Code|Performs static application security testing on source code.|
|Snyk Container|Identifies vulnerabilities in container images and their components.|
|Snyk IaC|Detects security misconfigurations in infrastructure-as-code files.|
|Snyk CLI|Allows developers to run security scans from terminals and automation workflows.|

Product availability and features depend on the subscription and platform configuration.

---

## 3. How Snyk Works

Snyk analyzes software projects using different security analysis methods.

### Snyk Open Source

Snyk Open Source examines dependency information and compares package versions against known vulnerability intelligence.

It can identify:

- Direct dependency vulnerabilities.
    
- Transitive dependency vulnerabilities.
    
- Affected package versions.
    
- Available upgrade or remediation guidance.
    
- Dependency-related security risks.
    

A direct dependency is included explicitly by a project. A transitive dependency is included through another package.

### Snyk Code

Snyk Code performs Static Application Security Testing (SAST).

It analyzes source code without requiring the application to be running.

It can identify insecure coding patterns and potential data flows, such as:

- Untrusted input entering sensitive functions.
    
- Unsafe output handling.
    
- Injection risks.
    
- Cross-Site Scripting patterns.
    
- Insecure use of APIs.
    

### Snyk Container

Snyk Container analyzes container images for known vulnerabilities in operating-system packages and application dependencies.

### Snyk IaC

Snyk IaC examines infrastructure configuration files for potentially insecure settings.

Examples include:

- Insecure cloud permissions.
    
- Publicly exposed resources.
    
- Weak network restrictions.
    
- Insecure configuration options.
    

---

## 4. Snyk CLI

### What is Snyk CLI?

Snyk CLI is a command-line interface that allows developers to perform security testing locally or through automated development pipelines.

It supports scanning workflows for source code, dependencies, container images and infrastructure-as-code configurations.

Official documentation: [https://docs.snyk.io/snyk-cli](https://docs.snyk.io/snyk-cli)

### Installation

Snyk CLI can be installed using npm.

```
npm install -g snyk
```

Verify the installation:

```
snyk --version
```

Check the installed executable:

```
which snyk
```

### Authentication

Authenticate the CLI with a Snyk account:

```
snyk auth
```

The command initiates the authentication process. Follow the instructions displayed by the CLI.

Check authentication status:

```
snyk whoami
```

Keep authentication tokens private. Never commit tokens or authentication files to a public repository.

---

## 5. Dependency Scanning – Snyk Open Source

Dependency scanning identifies known security vulnerabilities in packages used by a software project.

### Scan a project

Navigate to the project directory:

```
cd /path/to/project
```

Run:

```
snyk test
```

This command checks project dependencies for known vulnerabilities.

### JSON report

```
snyk test --json > snyk-dependencies.json
```

### HTML report

Snyk CLI versions and supported commands may differ in their native reporting options. A common approach is to save JSON output and convert it into HTML using a separate reporting process.

The report should preserve the original finding information and clearly identify the scan date and tool version.

### Important concepts

|Term|Explanation|
|---|---|
|Dependency|External package used by a project.|
|Direct dependency|Package explicitly declared by the project.|
|Transitive dependency|Package included through another dependency.|
|CVE|Common Vulnerabilities and Exposures identifier.|
|CVSS|Common Vulnerability Scoring System.|
|Fix version|Package version containing a correction, when available.|
|Upgrade path|Suggested package update to address a vulnerability.|

### Interpreting dependency results

A dependency finding should be reviewed using:

- Package name.
    
- Installed version.
    
- Vulnerability identifier.
    
- Severity.
    
- Dependency path.
    
- Fixed version, if available.
    
- Whether the vulnerable component is actually used.
    
- Potential impact on the application.
    

A reported dependency vulnerability does not automatically mean that the application is exploitable. Context and validation are important.

---

## 6. Source Code Scanning – Snyk Code

### What is Snyk Code?

Snyk Code is Snyk's SAST capability. It analyzes source code to identify potentially insecure coding patterns.

Unlike dynamic testing, SAST does not require the application to be deployed and running.

### Run a code scan

```
snyk code test
```

### JSON output

```
snyk code test --json > snyk-code.json
```

### What does Snyk Code examine?

Depending on supported languages and project configuration, analysis can include:

- Source code patterns.
    
- Input and output handling.
    
- Data flow.
    
- Dangerous function usage.
    
- Potential injection weaknesses.
    
- Security-sensitive operations.
    

### Understanding source code findings

A SAST finding should be reviewed using:

|Field|Explanation|
|---|---|
|Rule|Security rule that detected the issue.|
|Severity|Reported risk level.|
|File|Source file containing the finding.|
|Line|Relevant code location.|
|Message|Explanation of the potential issue.|
|Data flow|How data may travel through the application.|
|Remediation|Recommended secure coding change.|

### Example: XSS finding

A SAST tool may identify a potential Cross-Site Scripting issue when untrusted input reaches an unsafe browser output operation.

The developer should examine the source and determine:

- Whether the input is controlled by an untrusted user.
    
- Whether the output context is vulnerable.
    
- Whether appropriate encoding is applied.
    
- Whether the finding is exploitable.
    
- What secure coding change is appropriate.
    

Do not assume that every static-analysis alert is a confirmed vulnerability.

---

## 7. Snyk Container and Infrastructure as Code

### Container scanning

Snyk Container can identify known vulnerabilities in container images.

A typical workflow involves:

1. Building or selecting an image.
    
2. Identifying the image and its version.
    
3. Running a container security scan.
    
4. Reviewing operating-system and package vulnerabilities.
    
5. Updating vulnerable components.
    
6. Rebuilding and rescanning the image.
    

Consult the official CLI documentation for the supported image-scanning command and configuration.

### Infrastructure-as-code scanning

Snyk IaC analyzes supported infrastructure configuration files.

It can help identify issues such as excessive permissions, public exposure and insecure resource configuration.

The findings should be reviewed against the actual deployment requirements before changing infrastructure.

---

## 8. Dashboard and Reporting

The Snyk web interface provides centralized visibility into projects and security findings.

Depending on the product and account configuration, the dashboard can provide:

- Project inventory.
    
- Vulnerability findings.
    
- Severity information.
    
- Dependency details.
    
- Source code findings.
    
- Remediation guidance.
    
- Historical scan information.
    
- Integration and policy settings.
    

### Report formats

CLI and platform workflows may support different output formats.

Common formats used in security reporting include:

- JSON for structured data and automation.
    
- HTML for readable technical reports.
    
- PDF for formal assessment documentation.
    

Always verify that a report includes the correct project, scan date, tool version and findings.

---

## 9. Integrating Snyk into CI/CD

Snyk can be integrated into development pipelines to identify vulnerabilities before software is released.

### Example workflow

```
Developer Commit
       |
       v
CI/CD Pipeline
       |
       v
Install Dependencies
       |
       v
Run Snyk Security Checks
       |
       v
Review Scan Results
       |
       v
Apply Security Policy
       |
       v
Build / Release Decision
```

A pipeline may include dependency and source code scanning.

Example commands:

```
snyk test
snyk code test
```

Organizations should define their own failure thresholds and exception processes.

For example, a pipeline may fail when a newly introduced finding exceeds an agreed severity threshold.

Avoid treating every finding identically. Existing technical debt, exploitability, application exposure and business risk should be considered.

---

## 10. Snyk Workflow in Application Security

A practical workflow for application security teams is:

1. Identify the repository to assess.
    
2. Confirm the approved project and source branch.
    
3. Review the project's dependency files.
    
4. Run dependency scanning.
    
5. Run SAST scanning.
    
6. Export the reports.
    
7. Review findings and remove false positives through documented validation.
    
8. Prioritize issues.
    
9. Share findings with developers.
    
10. Track remediation.
    
11. Rescan after fixes.
    
12. Preserve the final evidence.
    

Dependency scanning and source code scanning should be treated as separate assessment activities because they detect different types of issues.

---

## 11. Advantages and Limitations

### Advantages

- Supports multiple application security testing areas.
    
- Provides developer-oriented remediation guidance.
    
- Supports CLI-based automation.
    
- Can integrate with CI/CD.
    
- Identifies known vulnerable dependencies.
    
- Provides source code security analysis.
    
- Supports centralized project visibility.
    

### Limitations

- Feature availability depends on the plan and product.
    
- Static analysis can produce false positives.
    
- Dependency scanning cannot prove that a vulnerable component is exploitable in a particular application.
    
- Automated scanning cannot replace manual security testing.
    
- Results depend on supported languages, package ecosystems and project configuration.
    
- A clean scan does not prove that an application is completely secure.
    

---

## 12. Security Best Practices

- Keep Snyk CLI updated.
    
- Protect API tokens and authentication credentials.
    
- Scan the correct branch and project.
    
- Review dependency paths and affected versions.
    
- Validate high-risk source code findings.
    
- Prioritize exploitable and business-critical issues.
    
- Integrate security checks into CI/CD.
    
- Document accepted risks and exceptions.
    
- Rescan after remediation.
    
- Keep reports sanitized before publishing them.
    

---

## 13. Practical Work and Evidence

### Documented proof-of-concept work

A Snyk proof of concept was documented using CLI-based scanning and report generation.

The available proof-of-concept material records two distinct types of results:

**Dependency scanning**

- A Snyk dependency scanning workflow was documented.
    
- The recorded test showed zero open issues for that particular scan.
    
- This result applies only to the tested project and scan state.
    
- It does not establish that the entire application or its dependencies are vulnerability-free.
    

**Source code scanning**

- A separate Snyk Code report identified a High Risk Cross-Site Scripting finding.
    
- The finding should be treated as a reported source-code security issue requiring technical review.
    
- The available evidence does not establish that the issue was fixed or successfully retested.
    

### Evidence to maintain

- Snyk CLI version.
    
- Sanitized authentication status.
    
- Dependency scan report.
    
- Snyk Code report.
    
- Project and branch identification.
    
- Finding details.
    
- Remediation recommendations.
    
- Retest evidence, when available.
    

Never publish authentication tokens, private repository details or confidential source code in the portfolio.

---

## 14. Important Terms

|Term|Meaning|
|---|---|
|SAST|Static Application Security Testing.|
|SCA|Software Composition Analysis.|
|DAST|Dynamic Application Security Testing.|
|CLI|Command-Line Interface.|
|CVE|Common Vulnerabilities and Exposures.|
|CVSS|Common Vulnerability Scoring System.|
|CI/CD|Continuous Integration and Continuous Delivery or Deployment.|
|Dependency|External package used by an application.|
|False Positive|A reported issue that is not actually applicable.|
|Remediation|Corrective action taken to address a security issue.|

---

## 15. Official Documentation and References

1. Snyk Official Website: [https://snyk.io/](https://snyk.io/)
    
2. Snyk Documentation: [https://docs.snyk.io/](https://docs.snyk.io/)
    
3. Snyk CLI Documentation: [https://docs.snyk.io/snyk-cli](https://docs.snyk.io/snyk-cli)
    
4. Snyk Open Source: [https://docs.snyk.io/scan-with-snyk/snyk-open-source](https://docs.snyk.io/scan-with-snyk/snyk-open-source)
    
5. Snyk Code: [https://docs.snyk.io/scan-with-snyk/snyk-code](https://docs.snyk.io/scan-with-snyk/snyk-code)
    
6. Snyk Container: [https://docs.snyk.io/scan-with-snyk/snyk-container](https://docs.snyk.io/scan-with-snyk/snyk-container)
    
7. Snyk IaC: [https://docs.snyk.io/scan-with-snyk/snyk-iac](https://docs.snyk.io/scan-with-snyk/snyk-iac)
    
8. Snyk CI/CD Integrations: [https://docs.snyk.io/integrate-with-snyk](https://docs.snyk.io/integrate-with-snyk)
    

---

## 16. Conclusion

Snyk is an application security platform that supports source code analysis, dependency scanning, container security and infrastructure-as-code assessment.

Its CLI and development integrations make it useful for identifying security weaknesses during the software development lifecycle.

Snyk should be used alongside manual code review, dynamic testing and security validation to build a more complete application security assessment process.