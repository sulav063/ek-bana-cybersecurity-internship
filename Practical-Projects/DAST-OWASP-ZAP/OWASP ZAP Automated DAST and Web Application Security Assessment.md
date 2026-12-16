
**Task Category:** Web Application Security / DAST / VAPT

## 1. Task Description

Implemented an automated web application security testing environment using OWASP ZAP. The work involved configuring an interactive scanning workflow, executing automated security assessments, generating HTML reports, analyzing identified security alerts and integrating Mattermost notifications.

An authorized High Pentest – AJAX Spider assessment was performed against `https://ekbana.com/`.

## 2. Implementation Steps

### Step 1: ZAP Pentest Server Environment

Verified the server operating system, hostname, system resources and Docker installation to confirm the environment used for automated security testing.

**Command:**

```
hostnamectl
cat /etc/os-release
uname -a
uptime
docker --version
```
**![](../../Attachments/OWASP_ZAP_Automated_DAST_and_Web_Application_Security_Assessment-01-embedded.png)**
**![](../../Attachments/OWASP_ZAP_Automated_DAST_and_Web_Application_Security_Assessment-02-embedded.png)**
**Figure 1: OWASP ZAP Pentest Server Environment**
### Step 2: Interactive OWASP ZAP Pentest Interface

Implemented and used the interactive `zap-pentest` command to initiate new scans and access previous assessment reports.

**Command:**

```
sudo zap-pentest
```

The interface provides options for starting a new scan, viewing previous reports and exiting the application.

**Figure 2: Interactive OWASP ZAP Pentest Menu**
### Step 3: Scan Profile Selection

Configured and used different scan profiles according to assessment requirements, including Traditional Spider, AJAX Spider, Client Spider, High Pentest, API Security Scan and Baseline Scan.

The High Pentest option provides Traditional Spider, AJAX Spider and Client Spider assessment profiles combined with High Active Scanning.


**Figure 3: OWASP ZAP Scan Type and High Pentest Profile Selection**
### Step 4: Target Configuration and Authorization

Configured the assessment project and authorized target through the interactive workflow.

|Configuration|Value|
|---|---|
|Project|ekbana|
|Target|[https://ekbana.com/](https://ekbana.com/)|
|Scan Type|High Pentest – AJAX Spider|
|Active Scan Policy|Pentest-High|

The workflow requires the operator to confirm authorization before initiating the assessment.

**Figure 4: Authorized Target Configuration and Scan Confirmation**

[Insert Screenshot 4 Here]

### Step 5: Automated Security Assessment

Executed the High Pentest – AJAX Spider workflow using Docker-based OWASP ZAP automation.

The workflow performs application crawling, passive scanning, active scanning and report generation.

**Recorded Scan Information:**

|Field|Value|
|---|---|
|Project|ekbana|
|Scan Type|High Pentest – AJAX Spider|
|Scan ID|high-pentest-20261215-175050-85111|
|Duration|5,844 seconds|
|Recorded Exit Code|0|

**Figure 5: OWASP ZAP Automated High Pentest Execution and Completion**

[Insert Screenshot 5 Here]

### Step 6: HTML Assessment Report Generation

Generated and stored the HTML security assessment report after the scan completed.

**Report Location:**

```
/opt/zap-pentest/reports/ekbana/high-pentest/high-pentest-20261215-175050-85111/ekbana-high-pentest.html
```

The report provides identified alerts, risk classifications, affected URLs and remediation recommendations.

**Figure 6: Generated OWASP ZAP HTML Security Assessment Report**

[Insert Screenshot 6 Here]

### Step 7: Vulnerability Analysis and POC Documentation

Reviewed the generated assessment report to examine identified security alerts and document selected findings.

The analysis included reviewing alert names, risk levels, affected URLs, evidence, potential impact and recommended remediation.

Selected findings were documented as proof-of-concept records based on the actual assessment results.

**Figure 7: Selected Vulnerability Findings and POC Evidence**

[Insert Screenshot 7 Here]

### Step 8: Mattermost Notification Integration

Integrated a Python-based Mattermost notification mechanism with the ZAP scanning workflow to prepare notifications for scan lifecycle events, including started, succeeded, failed and interrupted statuses.

**Notifier Location:**

```
/opt/zap-pentest/scripts/notify-mattermost.py
```

**Figure 8: Mattermost Notification Integration with OWASP ZAP**

[Insert Screenshot 8 Here]

### Step 9: Notification Testing

Tested notification generation using the notifier's dry-run functionality to verify the generated completion message without sending an actual webhook request.

**Command:**

```
sudo python3 /opt/zap-pentest/scripts/notify-mattermost.py \
  --status succeeded \
  --project ekbana \
  --scan-type "High Pentest - AJAX Spider" \
  --scan-id high-pentest-20261215-175050-85111 \
  --target https://ekbana.com/ \
  --report-dir /opt/zap-pentest/reports/ekbana/high-pentest/high-pentest-20261215-175050-85111 \
  --duration 5844s \
  --dry-run
```

**Figure 9: Mattermost Scan Completion Notification Dry-Run**

[Insert Screenshot 9 Here]

### Step 10: Actual Mattermost Notification

If an actual completion notification was received, capture the Mattermost channel message showing the scan ID, completion status and report reference.
**![](../../Attachments/OWASP_ZAP_Automated_DAST_and_Web_Application_Security_Assessment-03-embedded.png)**
**![](../../Attachments/OWASP_ZAP_Automated_DAST_and_Web_Application_Security_Assessment-04-embedded.png)**
**Figure 10: Actual Mattermost Scan Completion Notification**
## 3. Task Outcome

Successfully implemented an automated OWASP ZAP DAST workflow with interactive scan selection, Docker-based execution, automated HTML report generation and Mattermost notification integration.

Conducted an authorized High Pentest – AJAX Spider assessment against EKbana.com and generated an HTML security assessment report for vulnerability analysis and documentation.

## 4. Tools and Technologies Used

|Tool|Purpose|
|---|---|
|OWASP ZAP|Automated web application security assessment|
|Docker|Containerized scan execution|
|Linux|Pentest server environment|
|Bash|Scan workflow automation|
|Python|Mattermost notification integration|
|ZAP Automation Framework|Automated scan orchestration|
|Nginx|HTML report access|
|Mattermost|Scan notifications|