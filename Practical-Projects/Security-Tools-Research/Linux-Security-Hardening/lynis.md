# Lynis – Linux Security Auditing Tool

## Overview

**Lynis** is an open-source security auditing tool used to evaluate Unix-like systems, including Linux servers and workstations.

It performs a series of security checks and generates recommendations to help administrators identify weaknesses in system configuration, installed software, permissions, authentication, logging, and other security areas.

Lynis is commonly used during Linux hardening assessments and security configuration reviews.

## Purpose and Use Cases

Lynis is used to:

- Audit Linux server security.
    
- Identify configuration weaknesses.
    
- Review installed packages and services.
    
- Examine authentication and access-control settings.
    
- Assess system logging and auditing.
    
- Review firewall configuration.
    
- Identify potential hardening improvements.
    
- Support security baseline assessments.
    
- Compare security posture before and after hardening.
    

Lynis is an auditing and recommendation tool. Its findings do not automatically prove that a system is vulnerable or compliant with a particular security standard.

## How Lynis Works

1. Lynis runs a series of security tests.
    
2. It examines operating-system information and system configuration.
    
3. It checks selected security-related files, services, permissions, and packages.
    
4. It records warnings and suggestions.
    
5. It generates a report containing the audit results.
    
6. Administrators review the results and prioritize remediation.
    

Lynis generally performs local system checks. It is not a replacement for network vulnerability scanning or penetration testing.

## Important Assessment Areas

|Area|What Lynis Reviews|
|---|---|
|System information|Operating-system version, kernel, and hardware information.|
|Boot and services|Startup configuration and running services.|
|Kernel|Kernel configuration and security-related parameters.|
|Memory and processes|Selected process and memory security settings.|
|Users and groups|Accounts, privileges, and authentication configuration.|
|Authentication|Password policies and login-related settings.|
|File permissions|Permissions and ownership of important files.|
|Networking|Network settings and firewall configuration.|
|Logging|System logging and auditing configuration.|
|Malware protection|Presence of selected malware-detection tools.|
|Software|Installed packages and outdated components.|
|Hardening|Security improvement recommendations.|

## Installation

### Ubuntu and Debian

```
# Update package information
sudo apt update

# Install Lynis
sudo apt install lynis

# Check version
lynis show version
```

### Kali Linux

```
sudo apt update
sudo apt install lynis
```

Package versions may differ from the latest release provided by the official project.

For the latest installation instructions, follow the official Lynis documentation.

## Running a Security Audit

Run a standard system audit:

```
sudo lynis audit system
```

This starts a series of local security checks.

The audit can take time depending on the system, installed software, and number of checks performed.

### Run an Audit Without Root Privileges

```
lynis audit system
```

Some checks require elevated privileges. Running without root may result in incomplete information.

For a complete server assessment, use an appropriately authorized administrative account.

## Useful Lynis Commands

### Display Version

```
lynis show version
```

Displays the installed Lynis version.

### Display Available Commands

```
lynis show commands
```

Lists available Lynis commands.

### Display Audit Settings

```
lynis show settings
```

Displays configuration and audit settings.

### Run a Quick System Audit

```
sudo lynis audit system
```

Runs the system security audit.

### Run a Specific Test Category

Lynis supports test categories and groups. To identify available options:

```
lynis show tests
```

Review the supported syntax for the installed version before selecting specific test groups.

### Run an Audit in Quiet Mode

```
sudo lynis audit system --quiet
```

Reduces interactive output during an audit. Exact output behavior can depend on the installed version.

## Understanding Lynis Results

Lynis produces findings and recommendations that should be reviewed individually.

### Warnings

Warnings indicate issues that may require attention.

Examples may include:

- Weak or missing security configuration.
    
- Insecure service settings.
    
- Missing security-related controls.
    
- Configuration problems.
    

A warning should be investigated rather than automatically treated as a confirmed vulnerability.

### Suggestions

Suggestions identify potential improvements to system security.

Examples include:

- Enabling additional security controls.
    
- Improving authentication settings.
    
- Reviewing firewall policies.
    
- Improving logging configuration.
    
- Applying hardening recommendations.
    

### Hardening Index

Lynis may provide a hardening index based on its tests.

This is a tool-generated indicator of the checks performed and their outcomes. It is not a universal security score, certification, or guarantee that the system is secure.

## Report and Log Files

Common Lynis output locations include:

```
/var/log/lynis.log
/var/log/lynis-report.dat
```

The actual paths can be changed through configuration.

Review the main log:

```
sudo less /var/log/lynis.log
```

Review the report:

```
sudo less /var/log/lynis-report.dat
```

Search for warnings:

```
sudo grep -i warning /var/log/lynis.log
```

Search for suggestions:

```
sudo grep -i suggestion /var/log/lynis.log
```

The exact log format can vary by version.

## Reviewing Findings

A useful review process is:

1. Run a system audit.
    
2. Record the warnings and suggestions.
    
3. Identify the affected configuration or service.
    
4. Determine whether the finding applies to the system.
    
5. Evaluate the operational impact of remediation.
    
6. Apply approved configuration changes.
    
7. Run Lynis again.
    
8. Compare the results.
    

Not every recommendation should be applied automatically. Some systems require specialized services or configurations that differ from general hardening guidance.

## Lynis and Linux Hardening

Lynis can help identify areas requiring improvement, including:

- SSH configuration.
    
- Firewall policies.
    
- Password and authentication settings.
    
- File permissions.
    
- System logging.
    
- Audit configuration.
    
- Kernel parameters.
    
- Installed services.
    
- Security updates.
    

For example, if Lynis recommends reviewing SSH configuration, an administrator can inspect the effective configuration:

```
sudo sshd -T
```

If a firewall-related recommendation appears:

```
sudo ufw status verbose
```

If audit configuration needs review:

```
sudo auditctl -l
```

These commands are examples of follow-up investigation, not automatic Lynis remediation commands.

## Lynis in a Security Assessment Workflow

A practical workflow:

1. Identify the target Linux system and operating-system version.
    
2. Confirm authorization to perform the audit.
    
3. Record the current system configuration.
    
4. Run Lynis.
    
5. Review warnings and suggestions.
    
6. Categorize findings by security impact.
    
7. Verify findings manually.
    
8. Document recommended actions.
    
9. Apply approved changes.
    
10. Run a follow-up audit.
    
11. Compare results and retain evidence.
    

## Common Problems

|Problem|Possible Cause|Recommended Action|
|---|---|---|
|Permission warnings|Audit executed without sufficient privileges|Run with appropriate privileges.|
|Missing checks|Unsupported system or unavailable software|Review the Lynis version and platform support.|
|Large number of suggestions|General recommendations may not match the environment|Validate each suggestion individually.|
|Report not found|Different report path or audit configuration|Check Lynis settings and output.|
|Different hardening index|System or configuration changed|Compare individual test results rather than only the score.|

## Advantages

- Open-source security auditing.
    
- Supports multiple Unix-like operating systems.
    
- Provides practical hardening recommendations.
    
- Helps identify configuration weaknesses.
    
- Generates logs and reports.
    
- Useful for repeated security assessments.
    
- Can support baseline comparisons.
    

## Limitations

- Does not replace penetration testing.
    
- Does not guarantee that a system is secure.
    
- Findings may require manual interpretation.
    
- Recommendations may not fit every environment.
    
- It does not automatically remediate all issues.
    
- Results depend on system permissions and supported checks.
    

## Best Practices

- Run audits with appropriate privileges.
    
- Keep Lynis updated.
    
- Review individual findings.
    
- Verify recommendations before changing production systems.
    
- Maintain a baseline report.
    
- Repeat audits after major configuration changes.
    
- Track remediation status.
    
- Do not use the hardening index as the only measure of security.
    
- Protect reports if they contain sensitive system information.
    

## Practical Work and Evidence

For a Linux hardening exercise, retain:

- Lynis version.
    
- Audit execution output.
    
- Audit log.
    
- Report data.
    
- Important warnings and suggestions.
    
- Verified security gaps.
    
- Remediation records.
    
- Follow-up audit results.
    

Do not claim that a system passed a security audit merely because Lynis completed successfully. Completion means the checks ran; the findings still require review.

## References

- Lynis official website: [https://cisofy.com/lynis/](https://cisofy.com/lynis/)
    
- Lynis GitHub repository: [https://github.com/CISOfy/lynis](https://github.com/CISOfy/lynis)
    
- Lynis documentation: [https://cisofy.com/documentation/lynis/](https://cisofy.com/documentation/lynis/)
    
- Lynis manual: [https://manpages.debian.org/](https://manpages.debian.org/)