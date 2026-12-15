## 1. Introduction

### What is Nessus?

**Nessus** is a vulnerability assessment and security scanning tool developed by Tenable. It identifies known security vulnerabilities, missing patches, insecure configurations, exposed services and other security weaknesses in systems and network infrastructure.

Nessus is commonly used by vulnerability assessment teams, penetration testers, system administrators and security operations teams.

Official website: [https://www.tenable.com/products/nessus](https://www.tenable.com/products/nessus)

Official documentation: [https://docs.tenable.com/nessus/](https://docs.tenable.com/nessus/)

### Why is Nessus used?

Organizations operate servers, workstations, databases, network devices and applications. These systems may contain security weaknesses caused by:

- Outdated software.
    
- Missing security patches.
    
- Insecure configurations.
    
- Weak encryption.
    
- Exposed network services.
    
- Unsupported operating systems.
    
- Known software vulnerabilities.
    
- Configuration weaknesses.
    

Nessus helps identify these issues so organizations can prioritize remediation.

### Nessus and Nmap

|Nmap|Nessus|
|---|---|
|Primarily discovers hosts and network services.|Primarily identifies vulnerabilities and configuration weaknesses.|
|Focuses on ports, services and network information.|Focuses on vulnerability detection and security assessment.|
|Uses network probes and service detection.|Uses vulnerability plugins and assessment checks.|
|Does not replace a vulnerability management scanner.|Provides structured vulnerability findings and reports.|

Nmap can help identify exposed services, while Nessus can investigate whether systems have known vulnerabilities associated with those services.

---

## 2. How Nessus Works

Nessus uses a plugin-based scanning engine.

A scanner sends assessment requests to target systems, analyzes responses and evaluates available information against vulnerability detection logic.

### Basic workflow

```
Define Authorized Targets
          |
          v
Select Scan Template
          |
          v
Configure Scan Settings
          |
          v
Configure Credentials (Optional)
          |
          v
Select Plugins and Checks
          |
          v
Execute Vulnerability Scan
          |
          v
Analyze Scan Results
          |
          v
Generate Report
          |
          v
Remediation and Retesting
```

### 2.1 Plugin-based architecture

Plugins are individual checks used by Nessus to identify security issues.

A plugin may investigate:

- A known software vulnerability.
    
- A missing operating system patch.
    
- An insecure service configuration.
    
- An outdated application.
    
- A weak cryptographic configuration.
    
- A compliance requirement.
    

Each plugin contains detection logic and associated vulnerability information.

Plugin details can include:

- Plugin ID.
    
- Plugin name.
    
- Description.
    
- Severity.
    
- Detection output.
    
- Remediation recommendation.
    
- References and vulnerability identifiers.
    

Nessus regularly updates its plugins so that the scanner can identify newly documented security issues.

### 2.2 Credentialed and uncredentialed scanning

**Uncredentialed scanning**

The scanner assesses the target without logging into the operating system.

It generally relies on network-accessible information, service responses and remote checks.

Advantages:

- Represents what an external or unauthenticated scanner may observe.
    
- Does not require administrative credentials.
    
- Useful for reviewing exposed services.
    

Limitations:

- Cannot access many local system details.
    
- May miss missing patches or local configuration weaknesses.
    
- Results may be less comprehensive.
    

**Credentialed scanning**

The scanner uses authorized credentials to access the target system and perform local checks.

Common authentication methods include SSH for Linux systems and SMB-based authentication for Windows systems.

Credentialed scans can investigate:

- Installed software.
    
- Missing security updates.
    
- Local configuration settings.
    
- Operating system details.
    
- Security policies.
    
- Local vulnerability conditions.
    

Credentialed scans can provide more complete results, but the account needs appropriate permissions.

Tenable recommends protecting privileged scanning accounts with controls such as monitoring, restricted use and appropriate credential management.

### 2.3 Scan policies

A scan policy defines how Nessus performs an assessment.

Policy settings may control:

- Target discovery.
    
- Port scanning.
    
- Service detection.
    
- Vulnerability assessment.
    
- Credentials.
    
- Plugin selection.
    
- Compliance checks.
    
- Performance and timing.
    
- Reporting options.
    

Policies allow organizations to standardize recurring assessments.

### 2.4 Vulnerability plugins

Plugins are grouped into plugin families according to their purpose.

Examples include checks associated with:

- Operating systems.
    
- Web servers.
    
- Databases.
    
- Network services.
    
- General vulnerabilities.
    
- Compliance.
    
- Malware-related checks.
    

A plugin result should be examined individually. The presence of a plugin finding does not automatically mean that exploitation has been demonstrated.

---

## 3. Important Nessus Concepts

### 3.1 Vulnerability

A vulnerability is a weakness in software, hardware or configuration that may affect confidentiality, integrity or availability.

Examples include:

- Missing security patches.
    
- Remote code execution weaknesses.
    
- Weak authentication.
    
- Insecure default configurations.
    
- Outdated libraries.
    

### 3.2 CVE

CVE means **Common Vulnerabilities and Exposures**.

It is a standardized identifier assigned to publicly disclosed cybersecurity vulnerabilities.

Example format:

```
CVE-2021-44228
```

A CVE helps security professionals identify and discuss a particular vulnerability consistently.

### 3.3 CVSS

CVSS means **Common Vulnerability Scoring System**.

It provides a standardized method for describing vulnerability severity.

|CVSS score|Severity|
|---|---|
|0.0|None|
|0.1–3.9|Low|
|4.0–6.9|Medium|
|7.0–8.9|High|
|9.0–10.0|Critical|

CVSS is useful for prioritization, but organizations should also consider asset importance, exposure, exploitability and business impact.

### 3.4 False positives and false negatives

A **false positive** occurs when a scanner reports a vulnerability that is not actually present or applicable.

A **false negative** occurs when a real vulnerability is not detected.

Possible reasons include:

- Incomplete authentication.
    
- Incorrect version identification.
    
- Firewall filtering.
    
- Unsupported systems.
    
- Incomplete scan coverage.
    
- Plugin detection limitations.
    

Security professionals should validate important findings before reporting them as confirmed vulnerabilities.

### 3.5 Severity and prioritization

Nessus findings can be grouped by severity.

However, severity alone should not determine remediation order.

For example, a high-severity issue on an isolated test system may require a different response from a high-severity issue on an internet-facing production server.

---

## 4. Nessus Scan Types and Templates

Nessus provides scan templates for different assessment objectives. Availability varies by product edition and version.

Common examples include:

|Scan type/template|Purpose|
|---|---|
|Host Discovery|Identifies systems that appear reachable.|
|Basic Network Scan|Performs a general vulnerability assessment.|
|Advanced Scan|Allows detailed customization of scanning settings.|
|Credential Validation|Checks whether supplied credentials can authenticate successfully.|
|Policy Compliance Auditing|Checks system configurations against selected policies or audit files.|
|Malware Scan|Performs supported malware-related checks.|

A scan template provides a starting configuration. It should be selected according to the assessment requirements.

---

## 5. Installation and Initial Configuration

### 5.1 Download Nessus

Download the appropriate package from Tenable:

[https://www.tenable.com/downloads/nessus](https://www.tenable.com/downloads/nessus)

Select the package for the operating system and architecture.

Nessus installation and licensing options depend on the selected edition.

### 5.2 Linux installation

For a downloaded Debian package:

```
sudo dpkg -i Nessus-*.deb
```

If package dependencies need to be resolved:

```
sudo apt-get install -f
```

Start the Nessus service:

```
sudo systemctl start nessusd
```

Enable it at boot:

```
sudo systemctl enable nessusd
```

Check service status:

```
sudo systemctl status nessusd
```

The exact package filename and service configuration depend on the downloaded version.

### 5.3 Access the web interface

The default local web interface commonly uses:

```
https://localhost:8834/
```

For remote access, use the authorized server address and ensure network access to the management interface is restricted.

Complete the initial setup and activate the selected Nessus edition according to Tenable's instructions.

### 5.4 Verify service status

```
sudo systemctl status nessusd
```

Check whether the service is listening:

```
sudo ss -tulnp | grep 8834
```

---

## 6. Creating a Vulnerability Scan

A general workflow through the Nessus web interface is:

1. Open the Nessus interface.
    
2. Navigate to **Scans**.
    
3. Select **New Scan**.
    
4. Choose an appropriate scan template.
    
5. Enter a scan name.
    
6. Enter authorized target IP addresses or hostnames.
    
7. Configure discovery and assessment settings.
    
8. Configure credentials if required.
    
9. Review the scan configuration.
    
10. Save and launch the scan.
    

Only scan targets included in the approved assessment scope.

### 6.1 Target configuration

A scan can target an individual system or multiple approved systems.

Examples of target formats:

```
192.0.2.10
```

```
192.0.2.10,192.0.2.11
```

```
192.0.2.0/24
```

These are documentation examples. Use only authorized addresses.

### 6.2 Credential configuration

For Linux systems, Nessus commonly supports SSH authentication.

For Windows systems, it supports relevant Windows authentication methods, including SMB-based checks.

Credentialed scanning should use a dedicated account with appropriate permissions and security controls.

Never place real passwords, private keys or tokens in public documentation.

### 6.3 Plugin selection

Nessus allows plugin families and individual plugins to be configured in supported scan templates.

Disabling plugins can reduce scan coverage. Changes should be based on assessment requirements rather than simply trying to reduce the number of findings.

---

## 7. Understanding Nessus Results

After a scan finishes, Nessus displays the discovered vulnerabilities and affected hosts.

Important information includes:

|Field|Meaning|
|---|---|
|Host|The system where the finding was detected.|
|Plugin ID|Unique identifier for the Nessus plugin.|
|Name|Vulnerability or security issue title.|
|Severity|Assigned severity classification.|
|CVE|Associated vulnerability identifier, when available.|
|CVSS|Vulnerability severity score, when available.|
|Description|Explanation of the detected issue.|
|Solution|Suggested remediation.|
|Output|Evidence collected by the plugin.|

### 7.1 Investigating a finding

When reviewing a finding:

1. Read the vulnerability description.
    
2. Check the affected host and service.
    
3. Review the plugin output.
    
4. Examine associated CVEs and references.
    
5. Check whether the affected software or configuration is actually present.
    
6. Determine whether the issue is exploitable or applicable.
    
7. Record the business impact.
    
8. Recommend remediation.
    
9. Retest after the fix.
    

### 7.2 Understanding scan authentication results

A credentialed scan should be checked to confirm whether authentication succeeded.

A scan may finish successfully but still have authentication failures for some targets or protocols.

This matters because missing authentication can result in incomplete vulnerability coverage.

### 7.3 Reporting

Nessus supports different result export and reporting formats depending on the edition.

Common formats include:

- PDF.
    
- HTML.
    
- CSV.
    
- Nessus XML.
    
- Nessus DB.
    

The `.nessus` XML export can contain scan configuration and result information. Password credentials are stripped from this export, but scan data may still be sensitive.

Reports should be stored securely and sanitized before public sharing.

---

## 8. Practical Command Reference

Nessus is primarily managed through its web interface. The following commands are useful for administration and service management on Linux.

|Task|Command|
|---|---|
|Check service status|`sudo systemctl status nessusd`|
|Start Nessus|`sudo systemctl start nessusd`|
|Stop Nessus|`sudo systemctl stop nessusd`|
|Restart Nessus|`sudo systemctl restart nessusd`|
|Enable at startup|`sudo systemctl enable nessusd`|
|Check listening port|`sudo ss -tulnp \| grep 8834`|
|Inspect service logs|`sudo journalctl -u nessusd`|
|Follow service logs|`sudo journalctl -u nessusd -f`|

Nessus also provides command-line utilities for specific administrative operations. Consult the documentation for the installed version before using them.

---

## 9. Real-World Applications

### Vulnerability management

Organizations use Nessus to identify vulnerabilities across servers, endpoints and network devices.

Recurring scans help security teams track security weaknesses over time.

### Infrastructure security audits

Nessus can identify:

- Missing patches.
    
- Insecure configurations.
    
- Unsupported software.
    
- Exposed network services.
    
- Configuration compliance issues.
    

### Penetration testing preparation

Nessus results can help assessors identify systems requiring further investigation.

Manual validation is still necessary for important findings.

### Compliance assessment

Nessus supports configuration auditing using selected compliance checks and audit files.

Depending on the assessment and configuration, it can help evaluate systems against security baselines such as CIS Benchmarks and DISA STIG requirements.

A scan result alone does not establish organizational compliance.

---

## 10. Advantages and Limitations

### Advantages

1. Broad vulnerability detection through its plugin ecosystem.
    
2. Credentialed and uncredentialed scanning.
    
3. Support for multiple operating systems and infrastructure types.
    
4. Detailed vulnerability information and remediation guidance.
    
5. Reporting and export capabilities.
    
6. Support for compliance and configuration auditing.
    
7. Integration into vulnerability assessment workflows.
    

### Limitations

1. Plugin findings may include false positives.
    
2. Credential failures can reduce scan coverage.
    
3. Large scans may consume network and system resources.
    
4. Some advanced features depend on the Nessus edition.
    
5. Vulnerability severity does not automatically reflect business risk.
    
6. Scanning does not prove that a vulnerability can be exploited.
    
7. Reports may contain sensitive infrastructure information.
    

---

## 11. Security Best Practices

- Obtain authorization before scanning.
    
- Maintain an accurate target scope.
    
- Use credentialed scans when appropriate.
    
- Protect scanning credentials.
    
- Restrict access to the Nessus management interface.
    
- Keep Nessus and its plugins updated.
    
- Avoid disruptive scan settings on sensitive systems.
    
- Review authentication status and scan coverage.
    
- Validate critical findings manually.
    
- Prioritize remediation using severity and business context.
    
- Retest vulnerabilities after remediation.
    
- Protect scan exports and reports.
    

---

## 12. Practical Work and Evidence

Use this section to document actual Nessus activities supported by scan results or screenshots.

Record:

|Field|Details|
|---|---|
|Activity|Purpose of the assessment.|
|Date|Actual scan date.|
|Environment|Lab or authorized assessment environment.|
|Target|Sanitized target identifier.|
|Scan template|Template selected.|
|Authentication|Credentialed or uncredentialed.|
|Results|Actual findings and severity.|
|Validation|Manual validation performed.|
|Remediation|Recommended or completed fixes.|
|Evidence|Sanitized screenshots and reports.|

Suggested evidence:

- Nessus installation and service status.
    
- Scan configuration.
    
- Scan completion screen.
    
- Vulnerability summary.
    
- Individual finding details.
    
- Exported report.
    

Do not invent findings or claim a scan was completed without evidence.

---

## 13. Important Terms

|Term|Meaning|
|---|---|
|Nessus|Tenable vulnerability assessment scanner.|
|Plugin|Individual vulnerability or configuration detection check.|
|CVE|Common Vulnerabilities and Exposures identifier.|
|CVSS|Common Vulnerability Scoring System.|
|Credentialed Scan|Scan using authorized system credentials.|
|Uncredentialed Scan|Scan without logging into the target system.|
|Scan Policy|Configuration controlling scan behavior.|
|False Positive|Incorrectly reported vulnerability.|
|False Negative|Vulnerability that was not detected.|
|Compliance Audit|Assessment against a defined security baseline.|
|Remediation|Action taken to correct a security weakness.|

---

## 14. Official Documentation and References

1. Nessus Official Website: [https://www.tenable.com/products/nessus](https://www.tenable.com/products/nessus)
    
2. Nessus User Guide: [https://docs.tenable.com/nessus/](https://docs.tenable.com/nessus/)
    
3. Getting Started: [https://docs.tenable.com/nessus/Content/GetStarted.htm](https://docs.tenable.com/nessus/Content/GetStarted.htm)
    
4. Scan Management: [https://docs.tenable.com/nessus/Content/Scans.htm](https://docs.tenable.com/nessus/Content/Scans.htm)
    
5. Scan Policies: [https://docs.tenable.com/nessus/10_10/Content/Policies.htm](https://docs.tenable.com/nessus/10_10/Content/Policies.htm)
    
6. Credentialed Scanning: [https://docs.tenable.com/nessus/compliance-checks-reference/Content/CredentialedScanningandPrivilegedAccountUse.htm](https://docs.tenable.com/nessus/compliance-checks-reference/Content/CredentialedScanningandPrivilegedAccountUse.htm)
    
7. Managing Vulnerabilities: [https://docs.tenable.com/nessus/Content/manage-vulnerabilities.htm](https://docs.tenable.com/nessus/Content/manage-vulnerabilities.htm)
    
8. Scan Reports and Exports: [https://docs.tenable.com/nessus/Content/ScanReportFormats.htm](https://docs.tenable.com/nessus/Content/ScanReportFormats.htm)
    

---

## 15. Conclusion

Nessus is a vulnerability assessment tool that helps organizations identify known vulnerabilities, missing patches, insecure configurations and other security weaknesses.

Its plugin-based scanning engine, credentialed assessment capabilities, scan policies and reporting features make it useful for vulnerability management and infrastructure security assessments.

Effective use of Nessus requires correct scan configuration, sufficient target coverage, careful interpretation of results and validation before reporting findings.