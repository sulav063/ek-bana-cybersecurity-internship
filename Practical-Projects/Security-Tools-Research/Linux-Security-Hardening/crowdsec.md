# CrowdSec

## Overview

**CrowdSec** is an open-source collaborative security platform that detects suspicious behavior by analyzing system and application logs. It identifies patterns associated with attacks and can share threat intelligence through its community network.

CrowdSec separates threat detection from traffic enforcement. The detection engine analyzes events, while a remediation component such as a firewall bouncer applies blocking decisions.

It is commonly used to protect Linux servers, web applications, SSH services, and other internet-facing infrastructure.

## Purpose and Use Cases

CrowdSec can be used to:

- Detect repeated SSH authentication failures.
    
- Identify suspicious web requests.
    
- Detect scanning and brute-force behavior.
    
- Analyze logs from supported services.
    
- Block malicious IP addresses through compatible bouncers.
    
- Share and consume community threat intelligence.
    
- Centralize security decisions across multiple systems.
    
- Integrate with firewalls and reverse proxies.
    

## Architecture

### 1. CrowdSec Security Engine

The CrowdSec engine reads configured log sources and analyzes events using scenarios.

It identifies behavior that matches known suspicious activity patterns.

### 2. Parsers

Parsers extract structured information from raw log entries.

For example, a parser may extract:

- Source IP address.
    
- Timestamp.
    
- HTTP request path.
    
- Authentication result.
    
- Service information.
    

### 3. Scenarios

Scenarios define behavioral patterns that may indicate malicious activity.

Examples include:

- SSH brute-force attempts.
    
- HTTP probing.
    
- Web application scanning.
    
- Repeated authentication failures.
    

### 4. Local API (LAPI)

The Local API manages decisions and communication between CrowdSec components.

It stores and provides security decisions to authorized components such as bouncers.

### 5. Bouncers

Bouncers enforce decisions made by CrowdSec.

Depending on the integration, they can block traffic through:

- Firewall rules.
    
- Reverse proxies.
    
- Web servers.
    
- Other supported enforcement systems.
    

The engine detects suspicious behavior; a compatible bouncer is generally required to enforce network blocking.

### 6. Community Blocklists

CrowdSec can use community threat intelligence to identify IP addresses associated with suspicious activity.

Community intelligence should be evaluated in context because shared IP addresses, proxies, and compromised hosts can produce false positives.

## How CrowdSec Works

1. A service generates logs.
    
2. CrowdSec reads the configured log source.
    
3. Parsers extract relevant information.
    
4. Scenarios evaluate activity patterns.
    
5. The engine identifies suspicious behavior.
    
6. A decision is created when a scenario is triggered.
    
7. A bouncer retrieves the decision.
    
8. The bouncer applies the configured enforcement action.
    
9. Administrators review alerts, decisions, and system activity.
    

## Installation

CrowdSec installation methods vary by distribution and release. Use the official repository and installation instructions for the target operating system.

On supported Debian-based systems, a typical package workflow is:

```
# Update package information
sudo apt update

# Install CrowdSec
sudo apt install crowdsec

# Check service status
sudo systemctl status crowdsec

# Enable service at startup
sudo systemctl enable crowdsec
```

If the package is not available in the configured repositories, follow the official installation guide instead of downloading packages from untrusted sources.

## Important Directories and Files

Common locations include:

|Path|Purpose|
|---|---|
|`/etc/crowdsec/`|Main configuration directory.|
|`/etc/crowdsec/config.yaml`|Main CrowdSec configuration.|
|`/etc/crowdsec/acquis.yaml`|Log acquisition configuration on installations using this file.|
|`/etc/crowdsec/parsers/`|Parser configuration and installed parsers.|
|`/etc/crowdsec/scenarios/`|Scenario definitions.|
|`/var/log/crowdsec.log`|CrowdSec log file where file logging is configured.|

Exact locations and configuration structure can vary by version and installation method.

## Log Acquisition

CrowdSec must know which logs to analyze.

For example, an acquisition configuration may identify an SSH authentication log:

```
filenames:
  - /var/log/auth.log
labels:
  type: syslog
```

This is an illustrative configuration. Confirm that the selected log exists, that CrowdSec can read it, and that the appropriate parser and scenarios are installed.

After changing configuration, validate it using the supported CrowdSec tools and reload or restart the service as required by the installed version.

## Useful Commands

### Check CrowdSec Version

```
sudo cscli version
```

Displays the installed version.

### Check Service Status

```
sudo systemctl status crowdsec
```

Displays the service state.

### View CrowdSec Metrics

```
sudo cscli metrics
```

Displays metrics about processed events, parsers, and scenarios.

### List Installed Collections

```
sudo cscli collections list
```

Displays installed collections.

### List Installed Parsers

```
sudo cscli parsers list
```

Displays installed parsers.

### List Installed Scenarios

```
sudo cscli scenarios list
```

Displays installed scenarios.

### List Active Decisions

```
sudo cscli decisions list
```

Displays active security decisions.

### List Alerts

```
sudo cscli alerts list
```

Displays alerts generated by CrowdSec.

### Inspect an Alert

```
sudo cscli alerts inspect ALERT_ID
```

Replace `ALERT_ID` with the actual alert identifier.

### View Bouncers

```
sudo cscli bouncers list
```

Displays registered bouncers.

### View CrowdSec Logs

```
sudo journalctl -u crowdsec -f
```

Follows service logs through systemd.

## Installing a Firewall Bouncer

A firewall bouncer applies blocking decisions to network traffic.

The exact package and setup depend on the firewall backend and distribution.

A common Debian-based installation example is:

```
sudo apt install crowdsec-firewall-bouncer-iptables
```

This package is appropriate only when the selected firewall integration is supported by the system. Other environments may use nftables or a different bouncer.

After installation:

```
sudo systemctl status crowdsec-firewall-bouncer
```

Check registered bouncers:

```
sudo cscli bouncers list
```

Verify that the bouncer is connected and receiving decisions before relying on it for enforcement.

## Understanding CrowdSec Results

|Item|Meaning|
|---|---|
|Alert|A detected event or suspicious activity matching a scenario.|
|Decision|An action recommendation, such as a temporary IP ban.|
|Scenario|Defines behavior that triggers detection.|
|Parser|Extracts structured fields from logs.|
|Collection|Groups parsers, scenarios, and related configuration.|
|Bouncer|Enforces decisions.|
|Acquisition|Defines the logs or data sources CrowdSec reads.|

An alert does not necessarily mean that a system was compromised. It indicates that activity matched a detection rule and should be investigated.

## Testing and Validation

A safe validation workflow is:

1. Confirm CrowdSec is running.
    
2. Verify that the required log sources are configured.
    
3. Check that parsers and scenarios are installed.
    
4. Generate controlled test activity on an authorized lab service.
    
5. Review CrowdSec metrics and alerts.
    
6. Confirm that the expected decision is created.
    
7. Verify that the bouncer receives the decision.
    
8. Confirm the enforcement behavior using a controlled test.
    
9. Review logs for errors or false positives.
    

Do not generate repeated authentication attempts against public or third-party systems without explicit authorization.

## Common Problems

|Problem|Possible Cause|Recommended Action|
|---|---|---|
|No alerts generated|Logs are not being acquired|Check acquisition configuration and file permissions.|
|Parser does not process events|Incorrect log format or missing parser|Review parser compatibility.|
|No blocking occurs|Bouncer missing or disconnected|Check bouncer status and firewall integration.|
|False positives|Scenario thresholds are unsuitable|Review scenarios and trusted sources.|
|Service fails to start|Configuration error|Review service logs and configuration syntax.|
|Decisions are not enforced|Firewall backend mismatch|Verify the installed bouncer and firewall rules.|

## CrowdSec vs Fail2ban

|Basis|CrowdSec|Fail2ban|
|---|---|---|
|Detection|Uses parsers and behavioral scenarios.|Uses filters matching log patterns.|
|Threat intelligence|Supports community threat intelligence.|Primarily uses locally observed log activity.|
|Enforcement|Uses separate bouncers.|Uses configured actions, commonly firewall rules.|
|Architecture|Engine, LAPI, scenarios, and bouncers.|Daemon, filters, jails, and actions.|
|Integrations|Supports multiple services and enforcement integrations.|Supports many log-based services through filters and actions.|
|Use case|Collaborative detection and remediation.|Local response to repeated suspicious log activity.|

Both tools can be useful, but their detection and enforcement configurations should be reviewed to avoid duplicate or conflicting firewall actions.

## Advantages

- Open-source security platform.
    
- Supports behavioral log analysis.
    
- Separates detection from enforcement.
    
- Supports multiple parsers and scenarios.
    
- Offers community threat intelligence.
    
- Integrates with multiple enforcement systems.
    
- Can protect different services from repeated suspicious activity.
    

## Limitations

- Requires correct log acquisition and parsing.
    
- Detection quality depends on scenarios and configuration.
    
- Bouncers must be configured for enforcement.
    
- Community intelligence can produce false positives.
    
- Misconfigured enforcement can block legitimate users.
    
- Requires monitoring and maintenance.
    

## Best Practices

- Monitor only relevant log sources.
    
- Keep CrowdSec and its collections updated.
    
- Review alerts before changing enforcement policies.
    
- Protect LAPI credentials and bouncer credentials.
    
- Use an appropriate firewall bouncer.
    
- Configure trusted sources carefully.
    
- Monitor false positives and blocked traffic.
    
- Test changes in a controlled environment.
    
- Document detection and remediation settings.
    

## Practical Work and Evidence

For a CrowdSec lab, retain:

- CrowdSec version and service status.
    
- Log acquisition configuration.
    
- Installed parsers and scenarios.
    
- Metrics output.
    
- Generated alerts and decisions.
    
- Bouncer registration and status.
    
- Controlled enforcement test results.
    
- Relevant logs and troubleshooting records.
    

Do not claim that an IP was blocked unless the decision and enforcement were both verified. Remove private IP addresses, hostnames, and credentials from public evidence.

## References

- CrowdSec official website: [https://www.crowdsec.net/](https://www.crowdsec.net/)
    
- CrowdSec documentation: [https://docs.crowdsec.net/](https://docs.crowdsec.net/)
    
- CrowdSec GitHub: [https://github.com/crowdsecurity/crowdsec](https://github.com/crowdsecurity/crowdsec)
    
- CrowdSec Hub: [https://hub.crowdsec.net/](https://hub.crowdsec.net/)
    
- CrowdSec Firewall Bouncer: [https://github.com/crowdsecurity/cs-firewall-bouncer](https://github.com/crowdsecurity/cs-firewall-bouncer)