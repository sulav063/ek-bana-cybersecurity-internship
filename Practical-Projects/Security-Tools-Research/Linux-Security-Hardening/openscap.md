# OpenSCAP

## Overview

**OpenSCAP** is an open-source framework for security compliance assessment, configuration evaluation, and vulnerability-related system analysis.

It implements standards and specifications from the Security Content Automation Protocol (SCAP) ecosystem. It allows administrators and security teams to evaluate systems against defined security policies and configuration benchmarks.

OpenSCAP is commonly used for Linux security compliance assessments, configuration auditing, and generating assessment reports.

## Purpose and Use Cases

OpenSCAP is used to:

- Evaluate Linux systems against security baselines.
    
- Assess configuration compliance.
    
- Identify insecure system settings.
    
- Check systems against supported security profiles.
    
- Generate compliance reports.
    
- Support security auditing and hardening activities.
    
- Evaluate selected vulnerability information.
    
- Automate repeatable configuration assessments.
    

OpenSCAP does not automatically guarantee that a system is compliant with every security standard. Results depend on the selected content, profile, platform, and assessment configuration.

## Understanding SCAP

SCAP stands for **Security Content Automation Protocol**.

It is a collection of specifications used to standardize security configuration assessment and vulnerability information.

Important SCAP-related standards include:

|Standard|Purpose|
|---|---|
|XCCDF|Defines security checklists, benchmarks, and assessment profiles.|
|OVAL|Describes machine-readable tests for evaluating system state.|
|CPE|Identifies platforms and software products.|
|CVE|Provides identifiers for publicly disclosed vulnerabilities.|
|CVSS|Provides a framework for rating vulnerability severity.|
|SCE|Supports script-based security checks in applicable content.|

OpenSCAP uses supported SCAP content to evaluate a system and generate results.

## OpenSCAP Components

### 1. OpenSCAP Scanner

The OpenSCAP command-line scanner evaluates a system using supported security content.

The main command-line utility is:

```
oscap
```

### 2. Security Content

Security content defines what should be checked.

Examples include:

- Operating-system security benchmarks.
    
- CIS-related security profiles where supported.
    
- DISA STIG content where available.
    
- Organizational security baselines.
    
- Vendor-provided compliance policies.
    

Content is commonly distributed in XCCDF, OVAL, or SCAP data-stream formats.

### 3. Security Profiles

A profile selects a particular set of security requirements from a benchmark.

Different profiles may have different levels of strictness and operational requirements.

### 4. Assessment Reports

OpenSCAP can generate assessment results in formats such as:

- XCCDF results.
    
- ARF (Asset Reporting Format).
    
- HTML reports through supported report-generation tools.
    

These reports help administrators identify passed checks, failed checks, and items that could not be evaluated.

## How OpenSCAP Works

1. An administrator obtains security content for the target operating system.
    
2. The administrator identifies the appropriate benchmark and profile.
    
3. OpenSCAP evaluates the system against the selected content.
    
4. The scanner executes the checks defined in the content.
    
5. Results are recorded in an assessment file.
    
6. A report is generated.
    
7. Administrators review failures and remediation guidance.
    
8. Approved configuration changes are applied.
    
9. The system is assessed again to verify improvements.
    

## Installation

### Ubuntu and Debian

```
# Update package information
sudo apt update

# Install OpenSCAP scanner
sudo apt install libopenscap8

# Install security content package if available
sudo apt install scap-security-guide
```

Package availability and security content coverage depend on the distribution and release.

### Verify Installation

```
oscap --version
```

Displays the installed OpenSCAP version.

Check available commands:

```
oscap --help
```

## Security Content and Profiles

OpenSCAP requires suitable security content for the target operating system.

On systems where the SCAP Security Guide package is available, content may be installed under a directory such as:

```
/usr/share/xml/scap/ssg/content/
```

List available content:

```
ls -lah /usr/share/xml/scap/ssg/content/
```

A common content filename pattern is:

```
ssg-<distribution>-ds.xml
```

The actual filename depends on the distribution and installed content package.

Do not assume that a benchmark for one Ubuntu release or another Linux distribution is suitable for the current system.

## Identify Available Profiles

Use the following command with the appropriate data-stream file:

```
oscap info /path/to/ssg-datastream.xml
```

This displays information about the content, including available profiles.

For example:

```
oscap info /usr/share/xml/scap/ssg/content/ssg-ubuntu2204-ds.xml
```

This example is appropriate only if that exact content file exists and matches the assessment target.

## Run a Compliance Assessment

A typical XCCDF evaluation command is:

```
sudo oscap xccdf eval \
  --profile PROFILE_ID \
  --results results.xml \
  --report report.html \
  /path/to/ssg-datastream.xml
```

Replace:

- `PROFILE_ID` with a profile identifier listed by `oscap info`.
    
- `results.xml` with the desired results output path.
    
- `report.html` with the desired report path.
    
- The data-stream path with the actual installed security content.
    

The command evaluates the system against the selected profile.

### Example Directory Preparation

```
mkdir -p ~/openscap-assessment
cd ~/openscap-assessment
```

Then run the assessment with the correct content and profile.

## Important Commands

### Display OpenSCAP Version

```
oscap --version
```

Displays the scanner version.

### Display Data-Stream Information

```
oscap info /path/to/ssg-datastream.xml
```

Shows information about available security content and profiles.

### Validate SCAP Content

```
oscap ds sds-validate /path/to/ssg-datastream.xml
```

Validates a source data-stream file.

### Evaluate XCCDF Content

```
sudo oscap xccdf eval \
  --profile PROFILE_ID \
  --results results.xml \
  /path/to/benchmark.xml
```

Performs an XCCDF evaluation and saves the results.

### Generate an HTML Report

```
oscap xccdf generate report results.xml > report.html
```

Generates an HTML report from XCCDF results.

### View Supported Commands

```
oscap --help
```

Displays available OpenSCAP commands and options.

## Understanding Assessment Results

OpenSCAP reports the outcome of individual security checks.

Common result states include:

|Result|Meaning|
|---|---|
|Pass|The evaluated system satisfies the check.|
|Fail|The system does not satisfy the check.|
|Error|The check could not be completed because of an execution or evaluation problem.|
|Unknown|The result could not be determined.|
|Not Applicable|The check does not apply to the evaluated system.|
|Not Checked|The check was not performed.|
|Not Selected|The check was not included in the selected profile.|

A failed check is an indication that a configuration requirement was not met. It does not automatically mean that an attacker has exploited the system.

Likewise, a pass result does not guarantee that the system is free from vulnerabilities.

## Security Profiles and Benchmarks

Profiles define which security requirements are evaluated.

Examples of benchmark families include:

- CIS security benchmarks, where compatible content is available.
    
- DISA STIG security guidance, where compatible content is available.
    
- Distribution-specific security baselines.
    
- Organization-defined hardening policies.
    

Always verify:

- The target operating system and release.
    
- The content version.
    
- The selected profile.
    
- The benchmark's intended environment.
    
- Any profile-specific operational requirements.
    

## Remediation and Hardening

OpenSCAP reports can provide remediation information for supported checks.

Some SCAP content supports generating remediation scripts.

An example workflow is:

```
sudo oscap xccdf generate fix \
  --profile PROFILE_ID \
  --output remediation.sh \
  /path/to/ssg-datastream.xml
```

This command generates a remediation script where supported by the content.

**Important:** Do not execute generated remediation scripts blindly. They can change system settings, affect network access, disable services, or interrupt applications. Review the script, test it in a lab, and obtain approval before using it on production systems.

## OpenSCAP vs Lynis

|Basis|OpenSCAP|Lynis|
|---|---|---|
|Main purpose|Standards-based security compliance assessment.|General security auditing and hardening recommendations.|
|Assessment content|Uses SCAP content and profiles.|Uses built-in security tests and checks.|
|Compliance|Supports evaluation against defined security benchmarks.|Helps identify security weaknesses but is not itself a formal compliance certification.|
|Reporting|Produces structured assessment results and reports.|Produces audit logs and hardening recommendations.|
|Configuration checks|Evaluates checks defined by selected content.|Performs a broad set of system security checks.|
|Remediation|Some content supports remediation generation.|Primarily provides recommendations for administrators.|

Both tools can be used together during Linux security assessments.

## Common Problems

|Problem|Possible Cause|Recommended Action|
|---|---|---|
|Content file not found|Security content package is missing or path is incorrect|Check installed content and file locations.|
|No suitable profile|Incorrect benchmark or unsupported platform|Inspect content with `oscap info`.|
|Many failed checks|System configuration differs from benchmark|Review each failure and operational requirements.|
|Assessment errors|Incompatible content or unsupported checks|Verify content version and platform compatibility.|
|Report generation fails|Invalid or missing results file|Confirm that evaluation produced the expected output.|
|Remediation causes issues|Script applied without review|Test remediation in a controlled environment first.|

## OpenSCAP in a Security Assessment Workflow

1. Identify the target operating system and release.
    
2. Install OpenSCAP.
    
3. Obtain compatible security content.
    
4. Inspect the available profiles.
    
5. Select an appropriate benchmark.
    
6. Run an assessment.
    
7. Generate and review the report.
    
8. Verify failed checks manually.
    
9. Prioritize security gaps.
    
10. Apply approved remediation.
    
11. Run a second assessment.
    
12. Document remaining failures and exceptions.
    

## Advantages

- Open-source security assessment framework.
    
- Supports standardized security content.
    
- Helps automate configuration compliance checks.
    
- Produces structured assessment results.
    
- Supports repeatable assessments.
    
- Can assist with security hardening and compliance reporting.
    
- Supports remediation generation for compatible content.
    

## Limitations

- Requires compatible security content.
    
- Profiles may not support every operating-system release.
    
- Results depend on content quality and version.
    
- Failed checks require technical interpretation.
    
- Remediation can affect system availability.
    
- A compliance assessment does not replace penetration testing or vulnerability management.
    
- Passing a benchmark does not guarantee complete security.
    

## Best Practices

- Use security content that matches the target operating system.
    
- Check benchmark and profile compatibility.
    
- Keep OpenSCAP and security content updated.
    
- Review assessment failures individually.
    
- Do not treat every failed check as an exploitable vulnerability.
    
- Test remediation scripts before production deployment.
    
- Document approved exceptions.
    
- Repeat assessments after major system changes.
    
- Keep reports protected if they contain internal system details.
    

## Practical Work and Evidence

For an OpenSCAP lab, retain:

- OpenSCAP version.
    
- Operating-system version.
    
- Security content filename and version.
    
- Selected profile.
    
- Assessment command.
    
- Generated results file.
    
- HTML report.
    
- Failed and passed check summaries.
    
- Remediation notes.
    
- Follow-up assessment results.
    

If no compatible security profile is available for the target operating-system release, document that limitation instead of claiming a completed compliance assessment.

## References

- OpenSCAP official website: [https://www.open-scap.org/](https://www.open-scap.org/)
    
- OpenSCAP documentation: [https://www.open-scap.org/resources/documentation/](https://www.open-scap.org/resources/documentation/)
    
- OpenSCAP GitHub repository: [https://github.com/OpenSCAP/openscap](https://github.com/OpenSCAP/openscap)
    
- SCAP Security Guide: [https://github.com/ComplianceAsCode/content](https://github.com/ComplianceAsCode/content)
    
- NIST SCAP: [https://csrc.nist.gov/projects/security-content-automation-protocol](https://csrc.nist.gov/projects/security-content-automation-protocol)
    
- Ubuntu security documentation: [https://ubuntu.com/security](https://ubuntu.com/security)