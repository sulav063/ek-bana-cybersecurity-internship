## Project Overview

This project documents the use of **Snyk CLI** and **Snyk Code** to perform static application security testing and generate security reports.

The practical work demonstrates a command-line scanning workflow, review of Snyk test results, and analysis of a Cross-Site Scripting (XSS) alert in a generated Snyk Code report.

The purpose of this project is to understand how static code analysis can identify potential security weaknesses in source code before an application is deployed.

## What is Snyk?

Snyk is a developer security platform that helps identify security vulnerabilities in application source code, open-source dependencies, container images, and infrastructure-as-code configurations.

For this project, the focus is on **Snyk CLI** and **Snyk Code**.

Snyk CLI allows developers and security engineers to run security tests from a terminal. The results can be reviewed through command-line output and supported report formats.

Snyk Code performs Static Application Security Testing (SAST) by analyzing source code to identify potential security issues without requiring the application to be running.

## What is Static Application Security Testing (SAST)?

Static Application Security Testing is a security testing approach that analyzes an application's source code or other supported code artifacts to identify potential vulnerabilities.

Unlike Dynamic Application Security Testing (DAST), SAST does not require the application to be running during the analysis.

SAST can help identify security weaknesses during development, allowing developers to investigate and correct problems before the application reaches production.

### How SAST Works

1. The source code is selected for analysis.
    
2. The SAST tool examines the code and its structure.
    
3. The analysis identifies potentially unsafe code patterns and data flows.
    
4. Potential security issues are presented as findings.
    
5. Developers or security engineers review the findings.
    
6. Confirmed issues are prioritized and remediated.
    
7. The code is tested again to verify the changes.
    

## Snyk Components Relevant to This Project

### Snyk CLI

Snyk CLI is a command-line interface used to run security tests against supported projects.

It allows users to perform security analysis from a terminal and integrate security checks into development workflows.

### Snyk Code

Snyk Code is the SAST component used to analyze application source code.

It identifies potential security issues and provides information that helps developers understand where an issue occurs and how data flows through the application.

### Snyk Open Source

Snyk Open Source focuses on identifying known vulnerabilities in open-source dependencies.

It analyzes supported dependency manifests and package information to identify vulnerable libraries and packages.

**Important:** Dependency scanning and source-code analysis are different security testing activities. The POC screenshots demonstrate Snyk Code analysis and a test summary. They do not establish a complete dependency vulnerability assessment.

## SAST and SCA

Two important application security testing concepts are:

|Area|SAST|SCA|
|---|---|---|
|Full form|Static Application Security Testing|Software Composition Analysis|
|Main focus|Application source code|Third-party and open-source dependencies|
|Analysis|Examines source code for potential security weaknesses|Identifies vulnerable or outdated dependencies and related package risks|
|Common issues|XSS, insecure input handling, and other code-level weaknesses|Known vulnerabilities in third-party libraries|
|Main purpose|Improve the security of internally developed code|Reduce risks introduced by external packages|

Snyk provides capabilities for both areas, but the findings documented in this README are limited to the evidence shown in the supplied POC.

## Practical Implementation

### Snyk CLI Workflow

The POC demonstrates a terminal-based Snyk scanning and report-generation workflow.

The general workflow consists of:

1. Opening the terminal in the project directory.
    
2. Running the relevant Snyk CLI security test.
    
3. Reviewing the test summary.
    
4. Generating or opening the HTML report.
    
5. Reviewing the reported security issues.
    
6. Investigating the affected code and understanding the potential impact.
    

### Common Snyk CLI Commands

The following commands are useful references for reproducing the workflow. They are documented as general CLI examples and should not be interpreted as proof that every command was executed in the supplied POC.

Check the CLI installation:

```
snyk --version
```

Authenticate the CLI:

```
snyk auth
```

Check authentication:

```
snyk whoami
```

Run an open-source dependency test:

```
snyk test
```

Run a Snyk Code source-code analysis:

```
snyk code test
```

Generate an HTML report for Snyk Code using a supported CLI version:

```
snyk code test --html-file-output=snyk-code-report.html
```

Save Snyk Code results in JSON format:

```
snyk code test --json-file-output=snyk-code-results.json
```

These commands are examples for future use. The actual commands and options used in a particular assessment should be recorded alongside its evidence.

## Understanding the Snyk Code Report

A Snyk Code report provides details about security issues identified during source-code analysis.

Depending on the finding and report format, the report can provide information such as:

- Vulnerability or issue category.
    
- Severity or risk classification.
    
- Affected source-code location.
    
- Description of the potential security weakness.
    
- Data-flow information.
    
- Guidance for investigating and fixing the issue.

## Proof of Concept (POC) Evidence

The supplied POC contains screenshots demonstrating the Snyk CLI workflow and report review.

### Evidence 1 – Snyk CLI and HTML Test Report

The screenshot shows a terminal-based Snyk workflow and a Snyk Test Report opened in a browser.

The report displays an Open Issues value of zero for that particular report.

This is a result from the displayed test report only. It should not be interpreted as proof that every scan or every security testing category was free of vulnerabilities.
**![](../../Attachments/Snyk___Static_Application_Security_Testing__SAST_-01-image.png)**

### Evidence 2 – Snyk CLI Test Summary

The POC shows a Snyk CLI test summary containing project and test information.

The displayed terminal output includes a test summary for Snyk Code analysis and a zero-issue result for that particular execution.

This result should be associated with that specific test execution rather than treated as a global result for all source-code analysis.

**![](../../Attachments/Snyk___Static_Application_Security_Testing__SAST_-02-image.png)**
**![](../../Attachments/Snyk___Static_Application_Security_Testing__SAST_-03-image.png)**
**![](../../Attachments/Snyk___Static_Application_Security_Testing__SAST_-04-image.png)**
### Evidence 3 – Snyk Code Report: Cross-Site Scripting

The POC also shows a generated Snyk Code Report containing a Cross-site Scripting (XSS) alert.

The report presents the finding as High Risk and includes a source-code data-flow section.

This demonstrates how Snyk Code can present a potential security issue together with code-level context for further investigation.

**Evidence interpretation:** The zero-issue test summary and the separate XSS report are preserved as separate pieces of evidence. The screenshots do not establish that they represent the same scan execution, the same project state, or a remediation and retest sequence.
**![](../../Attachments/Snyk___Static_Application_Security_Testing__SAST_-05-image.png)**
## Results and Observations

|Test / Evidence|Observation|
|---|---|
|Snyk CLI workflow|A terminal-based Snyk testing and report workflow is demonstrated.|
|Snyk Test Report|The displayed report shows zero open issues for that report.|
|Snyk Code test summary|The displayed test summary shows a zero-issue result for that execution.|
|Snyk Code HTML report|A Cross-Site Scripting alert is displayed.|
|Finding risk classification|The XSS alert is marked High Risk.|
|Code analysis context|The report includes a data-flow section for investigating the issue.|

### Key Learning Outcomes

Through this practical work, the following concepts were explored:

- Using Snyk CLI for command-line security testing.
    
- Understanding the purpose of SAST.
    
- Understanding the difference between SAST and dependency scanning.
    
- Reviewing Snyk test summaries.
    
- Generating and reviewing HTML security reports.
    
- Understanding how Snyk Code reports potential XSS vulnerabilities.
    
- Interpreting security findings and their risk classifications.
    
- Using source-code and data-flow information to investigate potential vulnerabilities.
    

## Limitations and Scope

The documentation is based on the screenshots supplied in the POC.

The following limitations should be considered:

- The POC does not establish a complete inventory of all scanned source-code files.
    
- The screenshots do not provide enough information to identify every project or repository involved.
    
- The zero-issue test summary and the XSS report are not proven to be from the same scan execution.
    
- The POC does not demonstrate a completed remediation and retest for the XSS alert.
    
- The supplied screenshots do not establish a complete Software Composition Analysis (SCA) assessment.
    
- No CI/CD integration or automated pipeline result is demonstrated by this evidence.
    

## Conclusion

This project demonstrates the use of Snyk CLI and Snyk Code for application security testing.

The practical evidence includes a command-line scanning workflow, a Snyk test summary, and a generated Snyk Code report containing a High Risk Cross-Site Scripting alert.

The work illustrates how SAST tools can help identify potentially insecure code and provide developers and security engineers with information to investigate security issues during the software development lifecycle.

Snyk can be used as part of a broader application security process alongside dependency scanning, manual code review, dynamic application testing, and remediation verification.

## References

- Snyk Documentation: [https://docs.snyk.io/](https://docs.snyk.io/)
    
- Snyk CLI Documentation: [https://docs.snyk.io/developer-tools/snyk-cli](https://docs.snyk.io/developer-tools/snyk-cli)
    
- Snyk Code CLI Test: [https://docs.snyk.io/developer-tools/snyk-cli/commands/code-test](https://docs.snyk.io/developer-tools/snyk-cli/commands/code-test)
    
- Snyk Test Command: [https://docs.snyk.io/developer-tools/snyk-cli/commands/test](https://docs.snyk.io/developer-tools/snyk-cli/commands/test)
    
- Snyk HTML Reporting: [https://docs.snyk.io/developer-tools/snyk-cli/scan-and-maintain-projects-using-the-cli/cli-tools/snyk-to-html](https://docs.snyk.io/developer-tools/snyk-cli/scan-and-maintain-projects-using-the-cli/cli-tools/snyk-to-html)
    
