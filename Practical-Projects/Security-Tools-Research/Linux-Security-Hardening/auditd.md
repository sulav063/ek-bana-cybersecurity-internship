# auditd – Linux Audit System

## Overview

**auditd** is the userspace component of the Linux Audit System. It receives audit events from the Linux kernel and records them according to the configured audit rules.

It helps administrators monitor security-relevant activities, investigate system changes, and maintain an audit trail of selected events.

auditd is particularly useful for monitoring sensitive files, tracking command execution, recording authentication-related activity, and investigating changes to system configuration.

## Purpose and Use Cases

auditd is used to:

- Monitor access to sensitive files.
    
- Record changes to important system configuration.
    
- Track selected system calls.
    
- Monitor execution of specified commands.
    
- Investigate unauthorized file modifications.
    
- Support security auditing and compliance activities.
    
- Provide evidence during incident investigations.
    
- Monitor changes to user and authentication configuration.
    

## Architecture

The Linux Audit System contains several important components.

### 1. Linux Kernel Audit Subsystem

The kernel generates audit events for activities that match the active audit rules.

Examples include:

- File access.
    
- File modification.
    
- Process execution.
    
- Permission changes.
    
- Selected system calls.
    
- User and security-related events.
    

### 2. auditd Daemon

`auditd` receives audit events from the kernel and writes them to the configured audit log.

The usual log file is:

```
/var/log/audit/audit.log
```

### 3. Audit Rules

Audit rules determine which activities should be monitored.

Rules can monitor:

- Specific files and directories.
    
- System calls.
    
- User activity.
    
- Command execution.
    
- Changes to security configuration.
    

### 4. Audit Utilities

The Linux Audit package includes tools for managing and reviewing audit events.

|Utility|Purpose|
|---|---|
|`auditctl`|View and manage active audit rules.|
|`ausearch`|Search audit logs for specific events.|
|`aureport`|Generate audit summaries and reports.|
|`auditd`|Audit event collection daemon.|
|`augenrules`|Load rules from the audit rules directory.|

## How auditd Works

1. An administrator configures audit rules.
    
2. Rules are loaded into the Linux kernel audit subsystem.
    
3. A user or process performs an activity matching a rule.
    
4. The kernel generates an audit event.
    
5. The audit daemon receives the event.
    
6. The event is written to the audit log.
    
7. Administrators search and analyze the event using audit utilities.
    

## Installation

### Ubuntu and Debian

```
# Update package information
sudo apt update

# Install auditd and audit utilities
sudo apt install auditd audispd-plugins

# Enable auditd at startup
sudo systemctl enable auditd

# Start the service
sudo systemctl start auditd

# Check service status
sudo systemctl status auditd
```

Package names and service-management behavior can differ between distributions.

### Kali Linux

```
sudo apt update
sudo apt install auditd audispd-plugins
```

## Important Configuration Files

|Path|Purpose|
|---|---|
|`/etc/audit/auditd.conf`|Audit daemon configuration.|
|`/etc/audit/rules.d/`|Persistent audit rule files.|
|`/etc/audit/audit.rules`|Loaded or generated audit rules file, depending on distribution configuration.|
|`/var/log/audit/audit.log`|Audit event log.|

Persistent rules are commonly maintained in files ending in `.rules` under `/etc/audit/rules.d/`.

## Understanding Audit Rules

Audit rules define what the system should record.

### 1. Monitor File Changes

Example: monitor changes to the SSH server configuration.

```
sudo auditctl -w /etc/ssh/sshd_config -p wa -k ssh_config_changes
```

Explanation:

|Option|Meaning|
|---|---|
|`-w`|Watches the specified file or directory.|
|`-p`|Specifies the permissions or access types to monitor.|
|`wa`|Monitors write and attribute changes.|
|`-k`|Assigns a searchable key to the rule.|

This rule records matching changes to the SSH configuration file.

### 2. Monitor User Account Configuration

```
sudo auditctl -w /etc/passwd -p wa -k user_account_changes
```

This monitors write and attribute changes to `/etc/passwd`.

A related rule can monitor the shadow password file:

```
sudo auditctl -w /etc/shadow -p wa -k shadow_file_changes
```

Because these files are security-sensitive, monitoring their modification is useful during investigations.

### 3. Monitor the Sudoers Configuration

```
sudo auditctl -w /etc/sudoers -p wa -k sudoers_changes
```

This monitors modifications to the main sudoers configuration file.

If the system uses additional configuration under `/etc/sudoers.d/`, those files should also be considered.

### 4. Monitor a Directory

```
sudo auditctl -w /etc/ -p wa -k etc_directory_changes
```

This can generate a large number of events because `/etc/` contains many configuration files.

For production systems, consider monitoring specific high-value files or directories instead of applying broad rules without evaluating the event volume.

### 5. Monitor Program Execution

Example rule for tracking execution of a particular executable:

```
sudo auditctl -a always,exit -F arch=b64 \
  -S execve -F path=/usr/bin/sudo -k sudo_execution
```

This is an illustrative rule. Validate the executable path, architecture, and rule syntax for the target system. A broad execution rule can produce a large volume of events.

## Persistent Audit Rules

Rules added through `auditctl` are generally runtime rules and may not survive a reboot.

Create a persistent rule file:

```
sudo nano /etc/audit/rules.d/custom-security.rules
```

Example contents:

```
-w /etc/ssh/sshd_config -p wa -k ssh_config_changes
-w /etc/passwd -p wa -k user_account_changes
-w /etc/shadow -p wa -k shadow_file_changes
-w /etc/sudoers -p wa -k sudoers_changes
```

Load the persistent rules:

```
sudo augenrules --load
```

Review the active rules:

```
sudo auditctl -l
```

Persistent rule loading and rule syntax should be validated against the installed audit package version.

## Useful Commands

### Check auditd Status

```
sudo systemctl status auditd
```

Displays the daemon's service status.

### Start or Stop auditd

```
sudo systemctl start auditd
sudo systemctl stop auditd
```

Some distributions restrict how the audit daemon can be stopped or restarted when audit locking is enabled. Follow the distribution's audit service guidance.

### View Active Audit Rules

```
sudo auditctl -l
```

Lists currently loaded audit rules.

### View Audit Status

```
sudo auditctl -s
```

Displays audit subsystem status, including enabled state and event counters.

### Search by Rule Key

```
sudo ausearch -k ssh_config_changes
```

Searches audit events associated with the specified key.

### Search Recent Events

```
sudo ausearch -ts recent
```

Displays recent audit events.

### Search by User ID

```
sudo ausearch -ua 1000
```

Searches events associated with the specified user ID. Replace `1000` with the relevant UID.

### Generate a Summary Report

```
sudo aureport
```

Generates a general audit report.

### Authentication Report

```
sudo aureport -au
```

Displays an authentication-related report.

### Executable Report

```
sudo aureport -x
```

Displays information about executable-related audit events.

### Read Audit Logs Directly

```
sudo tail -f /var/log/audit/audit.log
```

Follows the audit log in real time.

## Understanding Audit Events

Audit records can contain several fields.

|Field|Meaning|
|---|---|
|`type`|Type of audit record.|
|`msg`|Event metadata, often including a timestamp and audit event ID.|
|`audit`|Audit event information.|
|`uid`|User ID associated with the event.|
|`auid`|Login or audit user ID, where available.|
|`exe`|Executable associated with an event, where recorded.|
|`comm`|Command name associated with an event, where recorded.|
|`key`|Rule key used to identify matching events.|
|`success`|Indicates whether a monitored operation succeeded, where applicable.|

A single audit event may contain multiple records sharing the same event ID. Use `ausearch` to interpret related records together rather than treating every log line as an independent action.

## Testing and Validation

A controlled file-monitoring test can be performed as follows:

1. Add a watch rule for a test file.
    
2. Confirm that the rule appears in `auditctl -l`.
    
3. Modify the test file.
    
4. Search the audit log using the assigned key.
    
5. Review the recorded event and associated user information.
    
6. Confirm that the event corresponds to the expected change.
    

Example:

```
# Create a test file
sudo touch /tmp/audit-test.txt

# Add a watch rule
sudo auditctl -w /tmp/audit-test.txt -p wa -k audit_test

# Modify the file
echo "Audit validation" | sudo tee -a /tmp/audit-test.txt

# Search for the event
sudo ausearch -k audit_test -i
```

The `-i` option interprets certain numeric fields into human-readable values.

Remove the runtime test rule when finished:

```
sudo auditctl -W /tmp/audit-test.txt -k audit_test
```

## Common Problems

|Problem|Possible Cause|Recommended Action|
|---|---|---|
|No audit events appear|Rule not loaded or activity did not match|Check `auditctl -l` and perform a controlled test.|
|auditd is not running|Service or configuration issue|Check service status and system logs.|
|Rules disappear after reboot|Rules were added only at runtime|Store them under `/etc/audit/rules.d/`.|
|High log volume|Rules are too broad|Narrow the monitored files and events.|
|Audit log is full|Insufficient retention or storage configuration|Review `auditd.conf` and log rotation.|
|Rule loading fails|Unsupported syntax or conflicting rules|Review the rule file and package documentation.|

## Security Considerations

- Restrict access to audit logs.
    
- Protect audit configuration files.
    
- Monitor changes to audit rules.
    
- Configure suitable log retention.
    
- Forward important audit events to a centralized monitoring platform.
    
- Avoid collecting excessive unnecessary events.
    
- Monitor disk space used by audit logs.
    
- Review audit records regularly.
    
- Consider audit rule integrity and protection against tampering.
    

For higher-assurance environments, administrators may configure audit rules to make the audit configuration immutable until reboot. This can prevent runtime rule changes, but it also makes troubleshooting and rule updates more restrictive. Apply such settings only after validating the complete ruleset.

## auditd in a SOC Environment

auditd can provide host-level visibility into activities that may be relevant to security investigations.

Examples include:

- Changes to SSH configuration.
    
- Modifications to user accounts.
    
- Changes to sudo permissions.
    
- Execution of selected administrative commands.
    
- Access to sensitive configuration files.
    

Audit events can be forwarded to centralized monitoring platforms such as Wazuh or a SIEM, provided the required collection and parsing configuration is in place.

### auditd and Wazuh

These tools have different responsibilities:

|Tool|Responsibility|
|---|---|
|auditd|Generates and records selected Linux audit events.|
|Wazuh Agent|Collects configured endpoint logs and security data.|
|Wazuh Manager|Analyzes received data and applies detection rules.|
|Wazuh Dashboard|Provides monitoring and investigation interfaces.|

Using auditd does not automatically mean that all audit events are visible in Wazuh. The relevant log collection must be configured and validated.

## Advantages

- Provides detailed records of selected system activities.
    
- Supports file, command, and system-call monitoring.
    
- Helps investigate unauthorized changes.
    
- Supports persistent audit rules.
    
- Integrates with Linux security monitoring tools.
    
- Useful for security auditing and compliance requirements.
    

## Limitations

- Requires careful rule configuration.
    
- Broad rules can generate substantial log volume.
    
- Audit logs require storage and retention management.
    
- Events may be difficult to interpret without experience.
    
- It does not independently determine whether every recorded action is malicious.
    
- Protection against tampering depends on the overall system configuration.
    

## Best Practices

- Monitor high-value configuration files.
    
- Use meaningful rule keys.
    
- Keep persistent rules organized.
    
- Test rules before deploying them.
    
- Monitor audit log storage.
    
- Protect audit logs and configuration.
    
- Review important events regularly.
    
- Forward relevant records to centralized monitoring.
    
- Document exceptions and expected administrative changes.
    
- Review audit rules after operating-system or application changes.
    

## Practical Work and Evidence

For an auditd lab, retain evidence of:

- auditd installation and service status.
    
- Active audit rules.
    
- Persistent rule configuration.
    
- Controlled file modification.
    
- `ausearch` results.
    
- `aureport` output.
    
- Events forwarded to a central monitoring platform, if configured.
    

Sanitize usernames, internal IP addresses, hostnames, and sensitive file contents before publishing evidence.

## References

- Linux Audit project: [https://github.com/linux-audit/audit-userspace](https://github.com/linux-audit/audit-userspace)
    
- Linux Audit documentation: [https://github.com/linux-audit/audit-documentation](https://github.com/linux-audit/audit-documentation)
    
- auditctl manual: [https://man7.org/linux/man-pages/man8/auditctl.8.html](https://man7.org/linux/man-pages/man8/auditctl.8.html)
    
- ausearch manual: [https://man7.org/linux/man-pages/man8/ausearch.8.html](https://man7.org/linux/man-pages/man8/ausearch.8.html)
    
- aureport manual: [https://man7.org/linux/man-pages/man8/aureport.8.html](https://man7.org/linux/man-pages/man8/aureport.8.html)
    
- auditd manual: [https://man7.org/linux/man-pages/man8/auditd.8.html](https://man7.org/linux/man-pages/man8/auditd.8.html)
    
- Ubuntu documentation: [https://documentation.ubuntu.com/server/](https://documentation.ubuntu.com/server/)