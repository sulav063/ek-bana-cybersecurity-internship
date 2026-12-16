
## 1. Introduction

Static Application Security Testing (SAST) is a software security testing approach that examines application source code to identify potentially insecure coding practices and vulnerabilities without executing the application.

This project used Snyk Code through the Snyk Command Line Interface (CLI) to perform static security analysis of the ArtVibe application. The assessment covered both the frontend and backend source code from the main project directory.

The objective was to identify potential security weaknesses in the source code, understand their severity and affected locations, and review the remediation guidance provided by Snyk.

## 2. Project Overview

ArtVibe is a web application organized into two primary application directories.

|Component|Description|
|---|---|
|Client|Frontend application source code|
|Server|Backend application source code|
|Testing platform|Kali Linux|
|Security tool|Snyk CLI|
|Analysis engine|Snyk Code|
|Assessment type|Static Application Security Testing|

The assessment was executed from the main ArtVibe project directory so that both the client and server components were included in the same source-code analysis.

The recorded project location was:

```
/run/media/cadet/Personal/ArtVibe
```

![](Pasted%20image%2020261216-214116.png)
**Figure 1 – ArtVibe Project Directory Structure**

## 3. Snyk CLI Installation and Configuration

### 3.1 Runtime Requirements

Snyk CLI uses Node.js and npm for installation and execution. Their availability was checked before installing Snyk.

The following commands were used:

```
node -v
npm -v
```

If the required runtime components are unavailable, they can be installed using the package manager:

```
sudo apt update
sudo apt install -y nodejs npm
```

The installed versions should be verified after installation.
![](Pasted%20image%2020261216-214138.png)
### 3.2 Snyk CLI Installation

Snyk CLI was installed globally through npm:

```
sudo npm install -g snyk
```

The installation was verified using:

```
snyk --version
```

The assessment evidence recorded Snyk CLI version `1.1308.4` during the initial setup.
![](Pasted%20image%2020261216-214158.png)

**Figure 2 – Node.js, npm and Snyk CLI Installation Verification**

### 3.3 Snyk Authentication

The CLI was authenticated with a Snyk account using:

```
snyk auth
```

This command initiated the authentication process through a browser. After signing in and authorizing the CLI, the available commands were checked using:

```
snyk --help
```

Authentication allowed the CLI to access the Snyk functionality required for the source-code assessment.


**Figure 3 – Snyk CLI Authentication and Command Verification**

## 4. Snyk Code – Static Application Security Testing

### 4.1 Overview

Snyk Code performs static analysis of application source code to identify potentially insecure coding patterns and vulnerabilities.

Unlike dynamic testing, which evaluates an application while it is running, SAST examines the source code itself. This helps developers identify security weaknesses during development and before deployment.

The assessment was intended to cover the complete ArtVibe application source tree rather than scanning the frontend and backend independently.

### 4.2 Project Root Verification

The terminal was navigated to the main project directory:

```
cd "/run/media/cadet/Personal/ArtVibe"
```

The current working directory and project contents were verified:

```
pwd
ls -la
```

The directory structure was checked to ensure that both `client` and `server` were present.

### 4.3 Execute the SAST Scan

The Snyk Code scan was executed from the ArtVibe project root:

```
snyk code test .
```

The dot (`.`) specified the current directory as the scan target. Running the command from the main project directory allowed the assessment to include the frontend and backend source code.

The initial scan was performed using normal terminal output. JSON and HTML report-generation options were not added to this initial command.

### 4.4 Review of Scan Results

The terminal output was reviewed to understand the security issues identified by Snyk.

The following information is important when examining each finding:

|Information|Description|
|---|---|
|Vulnerability|Name and description of the potential security issue|
|Severity|Reported severity, such as Critical, High, Medium or Low|
|Affected file|Source-code file associated with the finding|
|Line number|Location of the reported code|
|Data flow|Information about how potentially unsafe data moves through the application|
|Remediation|Recommended fix or security guidance|

The available scan screenshots show source-code findings, including Path Traversal and HTML-injection-related findings. Individual finding details should be taken from the original terminal output or generated report rather than reconstructed from screenshots.

A reported finding represents a potential security weakness that should be reviewed in the context of the application. It should not automatically be treated as a confirmed exploitable vulnerability without validation.
![](Pasted%20image%2020261216-214304.png)

**Figure 4 – Snyk Code Source-Code Analysis Execution**
![](Pasted%20image%2020261216-214313.png)

**Figure 5 – Snyk SAST Terminal Findings and Severity Information**

## 5. Scan Completion and Exit Status

Snyk CLI uses exit codes to indicate the result of a scan.

|Exit code|Meaning|
|---|---|
|0|Scan completed without reported vulnerabilities|
|1|Scan completed and vulnerabilities were found|
|2|Scan failed; the execution problem requires investigation|
|3|No supported projects were detected|

The exit code must be interpreted together with the terminal output. An exit code of `1` does not mean that the scan failed; it indicates that findings were identified.

The scan output should be retained for review and documentation.

## 6. Snyk Code Report

### 6.1 Report Generation

The initial assessment was performed using terminal output. The source document identified report generation as a later activity.

The planned report directory was:

```
~/artvibe-snyk/reports/
```

The planned output structure was:

```
reports/
├── sast-results.json
└── sast-results.html
```

The JSON and HTML files were not generated by the initial `snyk code test .` command. They should only be described as completed outputs after their actual generation and validation.

### 6.2 Report Review

A Snyk Code report provides a more structured way to review findings. It can help organize information about affected files, code locations, vulnerability descriptions, severity, and data-flow context.

The report should be reviewed to determine whether each finding is relevant to the application and what changes are required to address it.

The available PDF includes a Snyk Code report screenshot showing a Path Traversal finding and its associated code context. The full report should be used for any detailed finding-by-finding analysis.

![](Pasted%20image%2020261216-214342.png)
**Figure 6 – Snyk Code Report and Detailed Finding View**

## 7. Remediation and Secure Development Considerations

SAST findings should be reviewed and prioritized according to their severity, potential impact, affected application component, and exploitability.

The following secure-development practices are relevant when addressing source-code weaknesses:

- Validate and normalize user-controlled file paths before using them in file operations.
    
- Prevent user-controlled input from accessing files outside approved application directories.
    
- Apply context-aware output encoding when handling untrusted data in HTML.
    
- Avoid constructing executable queries or commands directly from untrusted input.
    
- Apply input validation at appropriate application boundaries.
    
- Review data flows from external input sources to sensitive operations.
    
- Retest the affected code after remediation to determine whether the reported issue has been addressed.
    

These are general remediation considerations. The actual corrective action for each finding must be selected after reviewing the affected source code.

## 8. Assessment Limitations

The assessment was focused on Snyk Code source-code analysis.

The following limitations should be considered:

- SAST findings require technical review and may include false positives or issues that are not exploitable in the application's actual context.
    
- The initial scan did not generate the planned JSON and HTML files.
    
- The available evidence does not provide a fully verified finding inventory with all severity totals and remediation statuses.
    
- The assessment does not replace dynamic application testing, dependency analysis, infrastructure assessment, or manual code review.
    
- The available screenshots do not establish that every identified issue was fixed and retested.
    

Snyk Code findings should therefore be treated as assessment results requiring review and remediation, rather than proof that the application is either fully secure or fully vulnerable.

## 9. Conclusion

Snyk Code was used to perform static security analysis of the ArtVibe application from its main project directory. The assessment covered the frontend and backend source-code structure and provided terminal findings for review.

The implementation demonstrated how Snyk CLI can be integrated into a source-code security assessment workflow. Its findings provided information about potentially insecure coding patterns, affected source files, code locations, and remediation guidance.

The results can support secure software development by helping developers identify and address security weaknesses before application deployment. Further review, remediation, report generation, and retesting are required to establish the final status of individual findings.

## 10. References

1. Snyk Documentation – [https://docs.snyk.io/](https://docs.snyk.io/)
    
2. Snyk Code – [https://snyk.io/product/snyk-code/](https://snyk.io/product/snyk-code/)
    
3. Snyk CLI Documentation – [https://docs.snyk.io/snyk-cli](https://docs.snyk.io/snyk-cli)
    
4. OWASP Secure Coding Practices – [https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)