# OWASP ZAP – Web Application Security Testing

## 1. Introduction

### What is OWASP ZAP?

**OWASP ZAP (Zed Attack Proxy)** is a free, open-source web application security testing tool maintained by the OWASP community.

It acts as an intercepting proxy between a browser and a web application. It can inspect HTTP and HTTPS traffic, discover application resources, identify potential security weaknesses and perform automated or manual security testing.

Official website: [https://www.zaproxy.org/](https://www.zaproxy.org/)

Documentation: [https://www.zaproxy.org/docs/](https://www.zaproxy.org/docs/)

### Why is ZAP used?

Web applications may contain security weaknesses involving:

- Authentication and session management.
    
- Input validation.
    
- Access control.
    
- Security headers.
    
- Cross-site scripting.
    
- Injection vulnerabilities.
    
- Insecure application configurations.
    
- Exposed application resources.
    

ZAP helps developers and security professionals identify potential issues during development and security assessments.

---

## 2. How ZAP Works

ZAP primarily operates as an intercepting proxy.

```
Browser / Client
       |
       v
   OWASP ZAP
       |
       v
 Web Application
       |
       v
 HTTP Response
       |
       v
   OWASP ZAP
       |
       v
 Browser / Client
```

ZAP can inspect requests and responses, record application traffic and use discovered resources to support further testing.

### Main testing methods

**Passive scanning**

Passive scanning examines requests and responses without intentionally modifying the target application or sending additional attack payloads.

It can identify issues such as:

- Missing security headers.
    
- Cookie configuration weaknesses.
    
- Information disclosure.
    
- Certain insecure response patterns.
    

Passive scanning is generally less intrusive than active scanning.

**Active scanning**

Active scanning sends additional requests containing test inputs to investigate potential vulnerabilities.

It may identify issues such as:

- Injection vulnerabilities.
    
- Cross-site scripting.
    
- Server-side security weaknesses.
    
- Input validation problems.
    

Active scanning can affect application data or behavior. It must only be performed against authorized targets under an approved test plan.

**Manual testing**

A tester can inspect requests, modify inputs and investigate application behavior using ZAP's proxy and request-editing capabilities.

---

## 3. Main ZAP Components

### 3.1 Proxy

The proxy intercepts and records HTTP and HTTPS traffic.

It allows testers to inspect requests, responses, cookies, headers and parameters.

### 3.2 Sites Tree

The Sites Tree displays discovered application hosts, directories and resources.

It helps organize the application attack surface.

### 3.3 Spider

The traditional Spider discovers links and resources by following links found in application responses.

It is useful for applications where resources are accessible through ordinary HTML links.

### 3.4 AJAX Spider

The AJAX Spider uses a browser-based crawling approach to discover resources in JavaScript-heavy applications.

It is useful when normal crawling cannot discover dynamically generated links or application routes.

### 3.5 Client Spider

The Client Spider is designed to discover application resources using modern browser-based crawling capabilities.

It can help investigate applications that rely heavily on client-side JavaScript.

Capabilities and configuration depend on the installed ZAP version and available add-ons.

### 3.6 Passive Scanner

The passive scanner analyzes traffic observed by ZAP and produces alerts when it identifies potential security issues.

It does not intentionally attack the application.

### 3.7 Active Scanner

The active scanner sends test requests to identify potential vulnerabilities.

Scan policies and rules determine which checks are performed.

### 3.8 Alerts

Alerts are ZAP's reported security observations.

An alert can include:

- Alert name.
    
- Risk level.
    
- Confidence.
    
- Affected URL.
    
- Parameter.
    
- Evidence.
    
- Description.
    
- Remediation guidance.
    
- References.
    

An alert is not automatically a confirmed vulnerability. Manual validation is important.

### 3.9 Contexts

A Context represents a defined group of application resources and associated configuration.

Contexts can be used to configure:

- Included URLs.
    
- Excluded URLs.
    
- Authentication.
    
- Session management.
    
- User information.
    
- Technology-specific settings.
    

Contexts help ensure that scanning is performed against the intended application scope.

---

## 4. Scan Types and Automation

### Traditional Spider

Discovers application links and resources using conventional crawling.

### AJAX Spider

Uses browser automation to explore JavaScript-driven applications.

### Client Spider

Provides client-side crawling for modern web applications.

### Baseline Scan

The ZAP Baseline Scan is designed for passive scanning and crawling without performing active attacks.

It is useful for relatively low-impact security checks.

### Full Scan

The Full Scan automation option combines crawling with active scanning.

It can be more intrusive and should only be used when explicitly authorized.

### API Scan

ZAP supports API testing workflows using API definitions such as OpenAPI documents.

The API definition helps ZAP understand available endpoints and request structures.

### Automation Framework

The ZAP Automation Framework allows repeatable security testing using YAML-based plans.

Plans can define jobs such as:

- Spidering.
    
- AJAX Spidering.
    
- Passive scanning.
    
- Active scanning.
    
- Authentication configuration.
    
- Report generation.
    

Official documentation: [https://www.zaproxy.org/docs/automate/automation-framework/](https://www.zaproxy.org/docs/automate/automation-framework/)

---

## 5. Installation

### Linux

On supported Linux environments, ZAP can be installed using the official packages or installation instructions.

Official download page:

[https://www.zaproxy.org/download/](https://www.zaproxy.org/download/)

ZAP also provides Docker images.

### Docker

Pull the stable image:

```
docker pull ghcr.io/zaproxy/zaproxy:stable
```

Check the available command-line options:

```
docker run --rm ghcr.io/zaproxy/zaproxy:stable zap.sh -help
```

For persistent reports and configuration, mount appropriate host directories into the container.

### Desktop application

Download the installer for the required operating system from the official ZAP download page.

Start ZAP and configure the browser to use the ZAP proxy.

### Verify installation

Check the installed version through the desktop application's About section or the command-line version information.

---

## 6. Basic ZAP Usage

### Launch the desktop application

Open ZAP and select an appropriate project configuration.

### Configure the browser

1. Start ZAP.
    
2. Check the proxy listener address and port.
    
3. Configure the browser to use the ZAP proxy.
    
4. Install the ZAP CA certificate in the dedicated testing browser if HTTPS inspection is needed.
    
5. Visit an authorized application.
    
6. Review discovered resources in the Sites Tree.
    

Use a dedicated browser profile for testing.

### Quick Start

ZAP provides a Quick Start interface for launching common testing workflows.

A user can enter an authorized target URL and select an appropriate scan option.

Review the scope and scan impact before starting.

---

## 7. Command-Line and Docker Usage

ZAP provides command-line tools and Docker images for automation.

### Display command help

```
zap.sh -help
```

### Run a baseline scan

```
docker run --rm \
-v "$(pwd):/zap/wrk:rw" \
ghcr.io/zaproxy/zaproxy:stable \
zap-baseline.py \
-t https://example.com \
-r baseline-report.html
```

Explanation:

- `docker run`: Starts a container.
    
- `--rm`: Removes the container after execution.
    
- `-v`: Mounts a host directory for report output.
    
- `zap-baseline.py`: Runs the baseline scan script.
    
- `-t`: Specifies the target.
    
- `-r`: Specifies the HTML report filename.
    

### Run an API scan

```
docker run --rm \
-v "$(pwd):/zap/wrk:rw" \
ghcr.io/zaproxy/zaproxy:stable \
zap-api-scan.py \
-t https://example.com/openapi.json \
-f openapi \
-r api-report.html
```

The example uses an OpenAPI definition. Confirm that the API and all referenced endpoints are included in the approved scope.

### Run a full scan

```
docker run --rm \
-v "$(pwd):/zap/wrk:rw" \
ghcr.io/zaproxy/zaproxy:stable \
zap-full-scan.py \
-t https://example.com \
-r full-report.html
```

A Full Scan performs active testing and may affect application behavior. Do not use it on production systems without explicit authorization and agreed testing limits.

Check the official Docker documentation for current script options and supported arguments.

---

## 8. Understanding ZAP Risk and Confidence

ZAP alerts commonly include risk and confidence classifications.

### Risk levels

|Risk|Meaning|
|---|---|
|High|Potentially serious security issue.|
|Medium|Security weakness requiring investigation.|
|Low|Lower-severity security observation.|
|Informational|Information that may assist security analysis.|

### Confidence

Confidence describes how certain ZAP is that an alert is accurate.

A high-risk alert with low confidence still requires validation.

### False positives

A false positive occurs when an alert is reported but the suspected vulnerability is not actually present.

Validation may require:

- Reviewing the affected request.
    
- Examining the response.
    
- Reproducing the behavior.
    
- Checking application logic.
    
- Confirming security impact.
    

Do not report every alert as a confirmed vulnerability.

---

## 9. Scan Policies

A scan policy determines which active scanning rules are enabled and how they behave.

Policies can be used to establish different assessment profiles.

Examples include:

- Baseline or passive assessment.
    
- Medium-intensity assessment.
    
- High-intensity assessment.
    
- API-focused assessment.
    

A policy may control:

- Enabled rules.
    
- Rule strength.
    
- Rule threshold.
    
- Scan behavior.
    
- Testing intensity.
    

The exact rule configuration depends on ZAP's installed add-ons and version.

A higher scan intensity may increase testing coverage but also increase traffic and application impact.

---

## 10. Reports and Results

ZAP supports report generation through its reporting capabilities and automation workflows.

Reports can include:

- Scan summary.
    
- Alert counts.
    
- Risk classifications.
    
- Affected URLs.
    
- Alert descriptions.
    
- Evidence.
    
- Remediation recommendations.
    

A report should distinguish between confirmed findings and scanner-generated alerts requiring validation.

### Report review workflow

1. Confirm the scan completed successfully.
    
2. Check target scope.
    
3. Review scan coverage.
    
4. Examine high-risk alerts first.
    
5. Validate important findings.
    
6. Remove false positives with documented justification.
    
7. Record remediation recommendations.
    
8. Retest corrected issues.
    

Reports may contain sensitive URLs, parameters, tokens and application information. Protect them accordingly.

---

## 11. ZAP in CI/CD

ZAP can be integrated into automated development pipelines.

A typical workflow:

```
Code Commit
    |
    v
Application Build
    |
    v
Deploy Test Environment
    |
    v
Run ZAP Scan
    |
    v
Generate Report
    |
    v
Review Findings
    |
    v
Development Remediation
```

Baseline scans are commonly suitable for lower-impact automated checks.

Active scanning requires a suitable test environment and explicit approval.

A pipeline should define how scan failures, warnings and severity thresholds affect deployment decisions.

---

## 12. Advantages and Limitations

### Advantages

- Free and open-source.
    
- Supports manual and automated testing.
    
- Provides proxy and crawling functionality.
    
- Supports passive and active scanning.
    
- Includes API testing capabilities.
    
- Provides Docker and automation options.
    
- Can integrate into CI/CD pipelines.
    
- Produces security reports.
    

### Limitations

- Automated scanning cannot identify every vulnerability.
    
- JavaScript-heavy applications may require additional crawling configuration.
    
- Active scanning can affect application data and availability.
    
- False positives require manual validation.
    
- Authentication and session setup may be complex.
    
- Scan coverage depends on application access and crawling quality.
    

---

## 13. Security Best Practices

- Define the authorized target scope.
    
- Use separate testing environments when possible.
    
- Start with passive checks where appropriate.
    
- Review active scan policies.
    
- Configure authentication correctly.
    
- Exclude sensitive or destructive application functions when required.
    
- Set appropriate request limits.
    
- Validate alerts manually.
    
- Secure reports and logs.
    
- Keep ZAP and its add-ons updated.
    

---

## 14. Practical Work and Evidence

Document actual ZAP implementation using:

|Field|Information|
|---|---|
|Assessment|Name of the lab or authorized assessment.|
|Target|Sanitized application URL.|
|ZAP version|Installed version.|
|Scan type|Baseline, API, Traditional Spider, AJAX Spider, Client Spider or Full Scan.|
|Policy|Actual policy used.|
|Crawling|Actual crawling method and result.|
|Active scan|Whether active scanning was performed.|
|Results|Actual alerts and validation status.|
|Reports|Generated report formats and locations.|
|Evidence|Sanitized screenshots and logs.|

For an automated deployment, additionally document:

- Docker image and version.
    
- Configuration files.
    
- Automation plan.
    
- Report storage.
    
- Logging.
    
- Notifications.
    
- Retention policy.
    
- Failure handling.
    

Do not claim a scan type or testing stage was completed unless supported by execution evidence.

---

## 15. Important Terms

|Term|Meaning|
|---|---|
|DAST|Dynamic Application Security Testing.|
|Proxy|Intermediary that inspects application traffic.|
|Spider|Tool that discovers application resources.|
|AJAX Spider|Browser-based crawler for dynamic applications.|
|Passive Scan|Analysis of observed traffic without active attack probes.|
|Active Scan|Sends test requests to investigate vulnerabilities.|
|Context|Configuration and scope associated with an application.|
|Alert|Potential security issue reported by ZAP.|
|Confidence|How certain the scanner is about an alert.|
|Automation Framework|YAML-based framework for repeatable ZAP workflows.|
|API Scan|Testing based on API definitions and endpoints.|

---

## 16. Official Documentation

1. OWASP ZAP: [https://www.zaproxy.org/](https://www.zaproxy.org/)
    
2. ZAP Documentation: [https://www.zaproxy.org/docs/](https://www.zaproxy.org/docs/)
    
3. Download: [https://www.zaproxy.org/download/](https://www.zaproxy.org/download/)
    
4. Getting Started: [https://www.zaproxy.org/getting-started/](https://www.zaproxy.org/getting-started/)
    
5. Desktop Tools: [https://www.zaproxy.org/docs/desktop/](https://www.zaproxy.org/docs/desktop/)
    
6. Spider: [https://www.zaproxy.org/docs/desktop/addons/spider/](https://www.zaproxy.org/docs/desktop/addons/spider/)
    
7. AJAX Spider: [https://www.zaproxy.org/docs/desktop/addons/ajax-spider/](https://www.zaproxy.org/docs/desktop/addons/ajax-spider/)
    
8. Active Scan: [https://www.zaproxy.org/docs/desktop/start/features/ascan/](https://www.zaproxy.org/docs/desktop/start/features/ascan/)
    
9. Automation Framework: [https://www.zaproxy.org/docs/automate/automation-framework/](https://www.zaproxy.org/docs/automate/automation-framework/)
    
10. Docker: [https://www.zaproxy.org/docs/docker/](https://www.zaproxy.org/docs/docker/)
    
11. API Scan: [https://www.zaproxy.org/docs/docker/api-scan/](https://www.zaproxy.org/docs/docker/api-scan/)
    

---

## 17. Conclusion

OWASP ZAP is a versatile DAST tool for discovering and investigating web application security weaknesses. Its proxy, spiders, passive scanner, active scanner and automation framework support both manual assessments and repeatable security testing.

Effective use requires correct scope configuration, appropriate scan policies, careful result validation and secure report handling.