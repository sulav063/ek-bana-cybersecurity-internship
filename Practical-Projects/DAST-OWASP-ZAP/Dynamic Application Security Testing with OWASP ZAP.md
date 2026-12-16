## Project Overview

This project documents the use of **OWASP ZAP (Zed Attack Proxy)** to assess web application security.

The practical work includes configuring automated scans, discovering application URLs, reviewing security alerts, and generating HTML security reports.

The project also includes a dedicated-server automation workflow that uses a command-line wrapper and Docker to run ZAP scans, organize reports, apply report retention, and send completion notifications.

## What is OWASP ZAP?

OWASP ZAP is an open-source web application security testing tool. It acts as an intercepting proxy and scanner between a browser or client and a web application.

It can discover application content, inspect HTTP requests and responses, passively identify security weaknesses, and actively test an authorized target for common web vulnerabilities.

ZAP is used for **DAST (Dynamic Application Security Testing)**. DAST tests an application while it is running, from the outside, rather than examining its source code. It can therefore identify issues visible through application behavior, HTTP traffic, server responses, and exposed functionality.

### What Does OWASP ZAP Do?

- Crawls websites to discover pages, links, forms, and endpoints.
    
- Observes HTTP requests and responses.
    
- Performs passive scanning to identify potential security weaknesses.
    
- Performs active scanning to test for vulnerabilities when explicitly configured and authorized.
    
- Groups security alerts by risk, confidence, and affected URL.
    
- Generates security reports, including HTML reports.
    
- Supports manual testing through its proxy, request editor, history, and alerts panels.
    

## What is DAST?

**Dynamic Application Security Testing (DAST)** is a security testing approach that evaluates an application while it is running.

Unlike Static Application Security Testing (SAST), which analyzes source code, DAST interacts with the running application and evaluates its externally observable behavior.

DAST can help identify:

- Cross-Site Scripting (XSS).
    
- SQL Injection.
    
- Security misconfigurations.
    
- Missing or incorrect security headers.
    
- Authentication and session-related weaknesses.
    
- Information disclosure.
    
- Other web application security issues.
    

## DAST Concepts Used in This Project

|Concept|Description|
|---|---|
|Target|The authorized web application or API being assessed.|
|Spider / Crawling|Automated discovery of application links, pages, and resources.|
|Traditional Spider|Crawls content discoverable through conventional HTML links and forms.|
|AJAX Spider|Uses browser-driven crawling to discover content in JavaScript-heavy applications.|
|Client Spider|Provides client-side crawling for modern web application behavior.|
|Passive Scan|Analyzes observed traffic for security indicators without deliberately sending attack payloads.|
|Active Scan|Sends test inputs to the target to check whether vulnerabilities can be triggered.|
|Alert|A potential security issue identified by ZAP.|
|Risk|ZAP's classification of an alert, such as High, Medium, Low, or Informational.|
|Confidence|Indicates how confident ZAP is that an alert represents a real issue.|
|Context / Scope|Defines the websites and URLs included in the security assessment.|

A spider result is not proof of a vulnerability. Similarly, an alert should be reviewed and validated before being reported as a confirmed security finding.

## OWASP ZAP Scan Types

The project includes different scan types to support different web application testing requirements.

### Traditional Spider

The Traditional Spider discovers conventional web pages and resources by following links and forms.

It is useful for applications with server-rendered pages and predictable navigation.

### AJAX Spider

The AJAX Spider uses browser automation to discover content generated or loaded through JavaScript.

It can discover routes, links, and application functionality that a traditional crawler may not identify.

### Client Spider

The Client Spider provides a client-side crawling option for modern web applications.

It is maintained as a separate scanning option in the automation workflow rather than being treated as identical to the Traditional Spider.

### High Pentest

The High Pentest profile is intended for comprehensive web application security testing.

It is designed to combine application discovery with passive analysis and active testing under a High-strength policy.

The final active-scan policy and execution sequence should be verified against the deployed configuration before describing a particular scan as a completed High Pentest.

### Baseline Scan

A Baseline Scan is intended for lower-impact and routine security assessments.

A baseline workflow generally focuses on crawling and passive analysis rather than active attack testing.

The exact behavior depends on the deployed YAML configuration.

### API Security Scan

The API Security Scan is intended for assessing API endpoints.

API scanning generally requires an API definition or a known set of API endpoints, together with the appropriate authentication and context configuration.

The exact supported import formats and implementation should be verified against the deployed API scan configuration.

## Proof of Concept (POC)

The supplied POC document contains practical evidence of OWASP ZAP usage.
**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-01-image.png)**

**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-02-image.png)**
OWASP ZAP welcome screen and Automated Scan interface

**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-03-image.png)**
Automated Scan policy selection and target configuration

**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-04-image.png)**
Discovered URLs and crawling activity displayed in ZAP

**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-05-image.png)**
**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-06-image.png)**
Scan activity and Alerts panel

**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-07-image.png)**
Generated ZAP HTML scanning report

**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-08-image.png)**
**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-09-image.png)****![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-10-image.png)**Report summary, alert distribution, and alert-count tables

**![](../../Attachments/Dynamic_Application_Security_Testing_with_OWASP_ZAP-11-image.png)**
Alert details grouped by risk, confidence, and affected URLs.

## Dedicated OWASP ZAP Pentest Server

In addition to the desktop POC, a dedicated server automation workflow was developed to make web application scanning more repeatable and organized.

The automation is launched using:

```
sudo /usr/local/bin/zap-pentest
```

The script presents an interactive menu and asks the operator to provide the target URL.

The operator should confirm authorization and testing scope before starting a scan.

### Available Scan Menu

The developed menu contains the following options:

1. Traditional Spider
    
2. AJAX Spider
    
3. Client Spider
    
4. High Pentest
    
5. API Security Scan
    
6. Baseline Scan
    

Each option is intended to provide a separate scanning workflow.

## Docker-Based Scan Execution

The automation uses Docker to execute OWASP ZAP in a controlled environment.

The container mounts the required ZAP home directory, runtime YAML configuration, and reports directory.

The known execution pattern is:

```
docker run --rm --network host --user 1000:1000 \
  ... \
  zap.sh -cmd -autorun /zap/wrk/runtime.yaml
```

The runtime configuration is provided through:

```
/zap/wrk/runtime.yaml
```

The actual Docker mount and environment arguments are maintained in the deployed automation script.

## Project Directory Structure

The dedicated server uses the following directory structure:

```
/opt/zap-pentest/
├── configs/
├── logs/
├── reports/
└── zap-home/
    └── policies/
```

### Configuration Directory

Stores scan configuration files and YAML definitions used by the automation.

### Logs Directory

Stores scan execution logs for troubleshooting and monitoring.

### Reports Directory

Stores generated HTML reports organized by project and scan.

### ZAP Home Directory

Stores ZAP-related configuration and policy files.

## Report Organization

Reports are organized using the following structure:

```
/opt/zap-pentest/reports/<PROJECT_NAME>/<REPORT_CATEGORY>/<SCAN_ID>/
```

The generated HTML report names include:

```
<project>-web-application.html
<project>-api-security.html
<project>-baseline.html
```

The exact report filename depends on the selected scan category.

This structure makes it easier to identify reports by project, scan type, and scan ID.



## Recorded Execution Evidence

### Portfolio Web Application Scan

A `portfolio` web application scan was recorded on 15 December 2026.

The recorded execution used the historical `Pentest-Medium` profile.

The scan included:

- Traditional Spider.
    
- AJAX Spider.
    
- Active scanning.
    
- HTML report generation.
    

The recorded scan completed with exit code `0` and generated an HTML report.

This was a historical Medium-policy execution and should not be described as a completed High Pentest.


## How to Interpret OWASP ZAP Results

ZAP alerts are potential security findings that require review.

For each alert:

1. Review the alert name, risk, and confidence.
    
2. Inspect the affected URL and parameter.
    
3. Review the evidence and HTTP request/response details.
    
4. Reproduce the issue safely within the authorized testing scope.
    
5. Determine whether the issue is valid, a false positive, or requires further investigation.
    
6. Record confirmed findings in the vulnerability register.
    
7. Recommend remediation and perform retesting after the fix.
    


## Limitations and Verification Notes

- The supplied POC demonstrates the desktop Automated Scan workflow and report evidence.
    
- The POC does not independently prove that every server-side scan menu option was executed.
    
- The exact final High policy, API configuration, and Baseline configuration must be verified against the deployed files.
    
- A successful ZAP process exit does not mean that the target is free of vulnerabilities.
    
- Spider coverage depends on authentication, application state, JavaScript behavior, scope, and crawl configuration.
    
- Active scanning can affect an application and must only be performed against systems for which explicit authorization and scope are available.
    

## Project Outcome

The supplied evidence demonstrates practical use of OWASP ZAP to configure automated web scans, discover application URLs, review security alerts, and generate HTML security reports.

The dedicated-server automation extends this workflow into repeatable, project-organized scanning using Docker execution, separate scan options, report generation, report retention, logging, and Mattermost notifications.