# Static Application Security Testing (SAST)

## 1. Introduction

### What is SAST?

Static Application Security Testing (SAST) is a security testing method that analyzes an application's source code, bytecode or other program representations to identify potentially insecure coding practices.

SAST examines software without requiring the application to be running.

It is commonly used during software development to identify security weaknesses before an application is deployed.

### Why is SAST used?

SAST helps development and security teams:

- Identify insecure coding patterns.
    
- Detect potential injection vulnerabilities.
    
- Review input validation and output handling.
    
- Identify insecure API usage.
    
- Detect hardcoded secrets when supported.
    
- Find security weaknesses early in development.
    
- Provide developers with source-code locations for remediation.
    

---

## 2. How SAST Works

A SAST tool analyzes source code using parsing, pattern matching, data-flow analysis and other static-analysis techniques.

A typical workflow is:

1. The scanner receives source code.
    
2. It identifies the programming language and project structure.
    
3. It parses code into an internal representation.
    
4. It applies security rules and analysis techniques.
    
5. It identifies potentially insecure code paths.
    
6. It reports findings with file locations and explanations.
    
7. Developers review and remediate the issues.
    

### Static analysis

Static analysis examines code without executing the application.

It can identify suspicious patterns such as unsafe function calls, missing validation and potentially dangerous data flows.

### Data-flow analysis

Data-flow analysis follows how information moves through an application.

For example:

```
Untrusted User Input
        |
        v
Application Variable
        |
        v
Processing Function
        |
        v
Sensitive Output Operation
```

If untrusted input reaches a sensitive operation without suitable validation or encoding, the scanner may report a potential security issue.

---

## 3. Common Vulnerabilities Detected by SAST

Depending on the tool, language and rules, SAST may identify:

|Vulnerability|Description|
|---|---|
|SQL Injection|Untrusted input may influence database queries.|
|Cross-Site Scripting|Unsafe handling of data may allow script injection.|
|Command Injection|Untrusted input may influence operating-system commands.|
|Path Traversal|User-controlled paths may access unintended files.|
|Hardcoded Secrets|Credentials or sensitive values may be stored in source code.|
|Insecure Cryptography|Weak or inappropriate cryptographic functions may be used.|
|Insecure Deserialization|Untrusted data may be deserialized unsafely.|
|Weak Input Validation|Application input may not be checked appropriately.|

A SAST finding is a potential weakness that requires review. It is not automatically a confirmed exploitable vulnerability.

---

## 4. SAST Tools

Common SAST tools include:

|Tool|Description|
|---|---|
|Snyk Code|Developer-focused source-code security analysis.|
|OpenGrep|Open-source rule-based source-code analysis.|
|Semgrep|Rule-based static analysis and security scanning.|
|SonarQube|Code-quality and security analysis platform.|
|CodeQL|Semantic code analysis and query-based vulnerability detection.|
|Checkmarx|Commercial application security testing platform.|
|Fortify Static Code Analyzer|Static application security testing solution.|

The supported languages, analysis depth and reporting features vary between tools.

---

## 5. SAST vs DAST vs SCA

|Basis|SAST|DAST|SCA|
|---|---|---|---|
|Full Form|Static Application Security Testing|Dynamic Application Security Testing|Software Composition Analysis|
|Main Focus|Application source code.|Running application behavior.|Third-party dependencies.|
|Application Required|Usually no running application is required.|Yes, a reachable running application is normally required.|No running application is usually required.|
|Testing Method|Analyzes code and program structures.|Sends requests and observes application responses.|Identifies components and checks vulnerability information.|
|Typical Findings|Insecure code patterns and data flows.|Runtime web application weaknesses.|Vulnerable or outdated packages.|
|Testing Stage|Development and code review.|Testing and pre-production environments.|Development and build stages.|
|Example Tools|Snyk Code, Semgrep, CodeQL.|OWASP ZAP, Burp Suite Scanner.|Snyk Open Source, Dependency-Check.|

These methods complement one another and should not be treated as replacements for each other.

---

## 6. SAST Testing Workflow

### Step 1: Identify the source code

Select the authorized repository, branch and commit to assess.

### Step 2: Understand the application

Review:

- Programming language.
    
- Framework.
    
- Application architecture.
    
- Entry points.
    
- Authentication and authorization logic.
    
- Sensitive data handling.
    
- External integrations.
    

### Step 3: Configure the scanner

Select the appropriate language rules, security policies and scan scope.

### Step 4: Run the scan

Execute the scanner against the project.

### Step 5: Review findings

Examine:

- Vulnerability category.
    
- Severity.
    
- File path.
    
- Line number.
    
- Source-code context.
    
- Data flow.
    
- Recommended remediation.
    

### Step 6: Validate findings

Determine whether the reported weakness is applicable and whether it creates a realistic security risk.

### Step 7: Remediate

Developers correct the affected code using secure coding practices.

### Step 8: Retest

Run the scanner again and preserve evidence of the updated results.

---

## 7. Example SAST Commands

The commands below are examples using commonly available SAST tools.

### Snyk Code

```
snyk code test
```

Runs source-code security analysis using Snyk Code.

### Semgrep

```
semgrep scan --config auto .
```

Runs Semgrep using automatic rule selection.

### OpenGrep

```
opengrep scan --config auto .
```

Runs OpenGrep using the configuration supported by the installed version.

### CodeQL

CodeQL commonly uses a workflow involving database creation, analysis and result export. The exact commands depend on the CodeQL CLI version and language configuration.

Official documentation:

[https://codeql.github.com/docs/](https://codeql.github.com/docs/)

---

## 8. Understanding SAST Results

A typical SAST finding includes:

|Field|Meaning|
|---|---|
|Rule ID|Identifier of the security rule.|
|Severity|Reported importance of the finding.|
|File|Source-code file containing the finding.|
|Line|Location of the relevant code.|
|Description|Explanation of the issue.|
|Code Context|Relevant source-code section.|
|Data Flow|How data may reach a sensitive operation.|
|Recommendation|Suggested remediation.|

### Severity

Common severity labels include:

- Critical.
    
- High.
    
- Medium.
    
- Low.
    
- Informational.
    

Severity classification differs between tools and should be interpreted using the tool's scoring methodology and organizational risk criteria.

### False positives

A false positive occurs when the scanner reports an issue that is not actually a security vulnerability in the application's context.

Reviewing the code path, input controls and application behavior helps determine whether a finding is valid.

---

## 9. SAST in CI/CD

SAST can be integrated into CI/CD pipelines to identify security weaknesses during development.

```
Developer Commit
       |
       v
Source Code Checkout
       |
       v
SAST Scan
       |
       v
Finding Evaluation
       |
       v
Security Policy
       |
       v
Build / Release Decision
```

A CI/CD process can:

- Run scans on pull requests.
    
- Scan selected branches.
    
- Store scan reports.
    
- Notify developers.
    
- Block releases based on agreed security thresholds.
    
- Track remediation over time.
    

Security teams should define how findings are prioritized and how exceptions are approved.

---

## 10. Advantages and Limitations

### Advantages

- Identifies potential security issues early.
    
- Does not require a running application.
    
- Provides source-code locations.
    
- Supports automated testing.
    
- Can be integrated into CI/CD.
    
- Helps developers learn secure coding practices.
    
- Can be repeated after code changes.
    

### Limitations

- May produce false positives.
    
- May miss runtime-only vulnerabilities.
    
- Analysis quality depends on language and framework support.
    
- Some findings require manual validation.
    
- A clean result does not prove that the application is secure.
    
- Static analysis cannot replace penetration testing.
    

---

## 11. SAST Best Practices

- Scan code throughout development.
    
- Use rules appropriate to the programming language.
    
- Keep scanners and rule sets updated.
    
- Prioritize serious and exploitable findings.
    
- Review data flow and source-code context.
    
- Avoid ignoring recurring findings without justification.
    
- Protect scan reports and source code.
    
- Integrate checks into pull requests and CI/CD.
    
- Retest after remediation.
    
- Combine SAST with DAST and SCA.
    

---

## 12. Practical Work and Evidence

For a SAST assessment, record:

- Project and branch.
    
- Programming language.
    
- Scanner and version.
    
- Scan date.
    
- Configuration and rules.
    
- Findings and severity.
    
- File and line references.
    
- Validation notes.
    
- Recommended remediation.
    
- Retest results.
    

Keep screenshots and reports sanitized before adding them to a public portfolio.

A finding should only be described as fixed when a change has been made and the remediation has been validated.

---

## 13. Official References

1. OWASP Static Code Analysis: [https://owasp.org/www-community/Source_Code_Analysis_Tools](https://owasp.org/www-community/Source_Code_Analysis_Tools)
    
2. Snyk Code Documentation: [https://docs.snyk.io/scan-with-snyk/snyk-code](https://docs.snyk.io/scan-with-snyk/snyk-code)
    
3. Semgrep Documentation: [https://semgrep.dev/docs/](https://semgrep.dev/docs/)
    
4. OpenGrep Repository: [https://github.com/opengrep/opengrep](https://github.com/opengrep/opengrep)
    
5. CodeQL Documentation: [https://codeql.github.com/docs/](https://codeql.github.com/docs/)
    
6. NIST Secure Software Development Framework: [https://csrc.nist.gov/Projects/ssdf](https://csrc.nist.gov/Projects/ssdf)
    

---

## 14. Conclusion

SAST is an important application security testing method because it identifies potentially insecure coding practices before software is deployed.

It gives developers and security teams visibility into source-code weaknesses and supports early remediation.

For effective application security, SAST should be combined with dependency scanning, dynamic testing, manual code review and secure development practices.