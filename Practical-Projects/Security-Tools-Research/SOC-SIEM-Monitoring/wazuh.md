# Wazuh – Open-Source Security Monitoring Platform

## 1. Introduction

### What is Wazuh?

Wazuh is an open-source security platform used for security monitoring, threat detection, endpoint monitoring and security operations.

It collects security-related information from monitored systems and analyzes events to identify suspicious activity, configuration problems and potential security incidents.

Wazuh is commonly used as a SIEM and XDR platform for centralized security visibility.

Official website: [https://wazuh.com/](https://wazuh.com/)

### Why is Wazuh used?

Organizations need visibility into activity occurring across servers, workstations and cloud workloads.

Wazuh helps security teams:

- Collect endpoint security events.
    
- Monitor system logs.
    
- Detect suspicious activity.
    
- Monitor file integrity.
    
- Identify vulnerabilities in monitored systems.
    
- Assess security configuration.
    
- Detect rootkit-related indicators.
    
- Investigate security alerts.
    
- Centralize security monitoring.
    

---

## 2. Wazuh Architecture

Wazuh uses a centralized architecture consisting of agents, a server and an indexing and visualization layer.

```
+------------------+
| Monitored System |
|   Wazuh Agent    |
+--------+---------+
         |
         | Security Events
         v
+------------------+
|  Wazuh Server    |
|  Analysis Engine |
+--------+---------+
         |
         | Alerts and Data
         v
+------------------+
| Wazuh Indexer    |
| Search / Storage |
+--------+---------+
         |
         v
+------------------+
| Wazuh Dashboard  |
| Visualization    |
+------------------+
```

### Wazuh Agent

The agent is installed on a monitored endpoint.

It collects configured security information, such as:

- System logs.
    
- File integrity events.
    
- Security configuration information.
    
- Software inventory.
    
- Vulnerability-related inventory data.
    
- Other supported endpoint telemetry.
    

### Wazuh Server

The server receives agent information and analyzes events using decoders, rules and configured security capabilities.

### Wazuh Indexer

The indexer stores and indexes security data so that it can be searched and analyzed.

### Wazuh Dashboard

The dashboard provides a graphical interface for monitoring alerts, endpoint information and security data.

---

## 3. Main Wazuh Capabilities

### Security Event Monitoring

Wazuh collects and analyzes system events to identify suspicious behavior.

Examples include:

- Authentication failures.
    
- Privilege-related events.
    
- Suspicious service activity.
    
- Unexpected system changes.
    
- Security-related application logs.
    

### File Integrity Monitoring (FIM)

FIM monitors selected files and directories for changes.

It can help detect:

- File creation.
    
- File modification.
    
- File deletion.
    
- Unexpected changes to sensitive files.
    

FIM is useful for monitoring configuration files, system directories and application files.

### Vulnerability Detection

Wazuh can use endpoint software inventory and vulnerability intelligence to identify software packages associated with known vulnerabilities.

A vulnerability inventory entry does not necessarily prove that the vulnerability is exploitable on the endpoint.

### Security Configuration Assessment (SCA)

SCA evaluates monitored systems against supported security configuration policies.

It can identify configuration settings that do not meet the selected policy requirements.

The correct policy must match the operating system and version being assessed.

### Rootkit Detection

Wazuh includes capabilities for detecting indicators associated with rootkits and suspicious system changes.

Such alerts require investigation and should not automatically be treated as proof of compromise.

### Log Analysis

Wazuh uses decoders and rules to interpret log events and generate security alerts.

---

## 4. Installation and Deployment

Wazuh supports several deployment methods.

The official installation guide should be used for the selected deployment architecture:

[https://documentation.wazuh.com/current/installation-guide/index.html](https://documentation.wazuh.com/current/installation-guide/index.html)

A deployment commonly includes:

- Wazuh server.
    
- Wazuh indexer.
    
- Wazuh dashboard.
    
- Wazuh agents on monitored endpoints.
    

### Installing an agent

Agent installation instructions depend on the endpoint operating system and the Wazuh version.

The official agent deployment guide provides the appropriate installation packages and configuration steps:

[https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html)

During deployment, configure the agent to communicate with the intended Wazuh server.

Do not expose management ports to untrusted networks. Use appropriate firewall restrictions and secure communications.

---

## 5. Agent Management on Linux

The following commands are common systemd service-management operations on Linux systems.

Check agent status:

```
sudo systemctl status wazuh-agent
```

Start the agent:

```
sudo systemctl start wazuh-agent
```

Restart the agent:

```
sudo systemctl restart wazuh-agent
```

Enable automatic startup:

```
sudo systemctl enable wazuh-agent
```

View recent service logs:

```
sudo journalctl -u wazuh-agent -n 50 --no-pager
```

The service name and installation paths may vary by operating system and package.

---

## 6. Wazuh Configuration

The Linux agent configuration is commonly stored at:

```
/var/ossec/etc/ossec.conf
```

The configuration can control:

- Manager connection.
    
- Log collection.
    
- File integrity monitoring.
    
- Security configuration assessment.
    
- System inventory.
    
- Other supported agent modules.
    

After changing configuration, validate the configuration where supported and restart the agent.

Protect configuration files because they may contain internal infrastructure details.

---

## 7. Understanding Wazuh Alerts

A Wazuh alert may contain:

|Field|Explanation|
|---|---|
|Timestamp|Time when the event was recorded.|
|Agent|Endpoint that generated or forwarded the event.|
|Rule ID|Identifier of the matching detection rule.|
|Rule Level|Severity level assigned by the rule.|
|Description|Explanation of the detected activity.|
|Location|Source log or event location.|
|Decoder|Component used to interpret the event.|
|Full Log|Original event information, where available.|

### Rule levels

Wazuh assigns rule levels to help prioritize alerts.

Higher levels generally indicate greater importance, but analysts should consider the event context and detection logic.

### Alert investigation

When reviewing an alert:

1. Identify the affected endpoint.
    
2. Review the timestamp.
    
3. Examine the rule ID and description.
    
4. Inspect the original event.
    
5. Compare related events.
    
6. Determine whether the activity is expected.
    
7. Assess impact and scope.
    
8. Record the investigation and response.
    

---

## 8. File Integrity Monitoring Example

FIM can monitor important directories and files.

For example, an administrator may configure monitoring for a selected application configuration directory.

After configuration, a controlled test can be performed:

1. Create a test file inside the monitored directory.
    
2. Wait for the configured scan or event collection.
    
3. Review the resulting Wazuh alert.
    
4. Modify the test file.
    
5. Review the modification event.
    
6. Delete the test file.
    
7. Review the deletion event.
    

Use a test directory rather than modifying important production files.

---

## 9. Vulnerability Monitoring

Wazuh can collect software inventory from monitored endpoints and compare package information with vulnerability data.

Analysts should review:

- Affected endpoint.
    
- Package name.
    
- Installed version.
    
- Vulnerability identifier.
    
- Severity information.
    
- Available fixed version.
    
- Package exposure and usage.
    
- Remediation status.
    

A large number of inventory records should not automatically be described as the same number of unique vulnerabilities. Review the actual records and deduplicate where appropriate.

---

## 10. Wazuh in SOC Operations

Wazuh can be used as a central source of endpoint security events.

Example SOC workflow:

```
Endpoint Activity
       |
       v
Wazuh Agent
       |
       v
Wazuh Server
       |
       v
Alert Generation
       |
       v
Security Analyst
       |
       v
Investigation
       |
       v
Response and Documentation
```

A SOC analyst can use Wazuh to:

- Monitor endpoint alerts.
    
- Investigate authentication events.
    
- Review file changes.
    
- Identify vulnerable software.
    
- Examine security configuration findings.
    
- Correlate events with other monitoring sources.
    
- Document incidents and remediation.
    

Wazuh can also be integrated with other monitoring and notification systems.

---

## 11. Advantages and Limitations

### Advantages

- Open-source security platform.
    
- Centralized endpoint monitoring.
    
- File integrity monitoring.
    
- Log analysis and alerting.
    
- Vulnerability inventory capabilities.
    
- Security configuration assessment.
    
- Useful dashboard and search capabilities.
    
- Supports multiple endpoint operating systems.
    

### Limitations

- Requires careful deployment and maintenance.
    
- Incorrect rules can generate false positives.
    
- Endpoint coverage depends on agent deployment and configuration.
    
- Policy compatibility must be checked.
    
- Vulnerability inventory requires contextual review.
    
- It does not replace network monitoring, penetration testing or incident response expertise.
    

---

## 12. Security Best Practices

- Keep Wazuh components updated.
    
- Protect agent-to-server communications.
    
- Restrict administrative access.
    
- Deploy agents only to authorized endpoints.
    
- Review rules and alert thresholds.
    
- Use appropriate SCA policies.
    
- Monitor important files and directories.
    
- Protect indexer and dashboard access.
    
- Back up configuration and required data.
    
- Review agent health and disconnected endpoints.
    
- Document incident investigations.
    

---

## 13. Practical Work and Evidence

For a Wazuh deployment or assessment, maintain:

- Deployment architecture.
    
- Wazuh component versions.
    
- Agent inventory.
    
- Agent connection status.
    
- FIM configuration and test evidence.
    
- Alert screenshots.
    
- Vulnerability inventory evidence.
    
- SCA policy and results.
    
- Relevant logs.
    
- Remediation and investigation notes.
    

When publishing evidence, remove private IP addresses, internal hostnames, usernames, tokens and confidential log information.

Clearly distinguish between installed capabilities, tested detections and tests that are still pending.

---

## 14. Official References

1. Wazuh Official Website: [https://wazuh.com/](https://wazuh.com/)
    
2. Wazuh Documentation: [https://documentation.wazuh.com/current/](https://documentation.wazuh.com/current/)
    
3. Installation Guide: [https://documentation.wazuh.com/current/installation-guide/index.html](https://documentation.wazuh.com/current/installation-guide/index.html)
    
4. Wazuh Agent Documentation: [https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html)
    
5. File Integrity Monitoring: [https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
    
6. Vulnerability Detection: [https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/index.html](https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/index.html)
    
7. Security Configuration Assessment: [https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html](https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html)
    

---

## 15. Conclusion

Wazuh is a useful open-source platform for centralized security monitoring and endpoint visibility.

Its agent-based architecture, alert analysis, file integrity monitoring, vulnerability inventory and security configuration assessment make it suitable for SOC labs and organizational security monitoring.

Effective use requires correct deployment, suitable policies, alert validation and a documented investigation process.