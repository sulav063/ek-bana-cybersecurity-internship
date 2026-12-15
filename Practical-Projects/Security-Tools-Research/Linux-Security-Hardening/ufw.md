# UFW – Uncomplicated Firewall

## Overview

**UFW (Uncomplicated Firewall)** is a command-line firewall management tool commonly used on Ubuntu and other Linux distributions. It provides a simpler interface for managing firewall rules without requiring administrators to write complex low-level firewall commands.

UFW manages firewall rules through the underlying Linux firewall infrastructure, such as iptables or nftables, depending on the system configuration.

It is commonly used to control incoming and outgoing network traffic on Linux servers.

## Purpose and Use Cases

UFW is used to:

- Restrict unauthorized inbound connections.
    
- Allow access to required services.
    
- Restrict SSH access to trusted IP addresses.
    
- Control HTTP and HTTPS traffic.
    
- Apply default inbound and outbound policies.
    
- Manage port-specific firewall rules.
    
- Review and remove firewall rules.
    
- Reduce unnecessary network exposure.
    

## How UFW Works

1. An administrator defines firewall policies.
    
2. UFW translates the configuration into firewall rules.
    
3. The underlying Linux firewall framework processes network packets.
    
4. Traffic matching an allow rule is permitted.
    
5. Traffic matching a deny or reject rule is blocked or rejected.
    
6. Traffic that does not match an explicit rule is handled according to the configured default policies.
    

UFW is a host-based firewall. It controls traffic to and from the Linux system where it is configured.

## Installation

### Ubuntu and Debian

```
# Update package information
sudo apt update

# Install UFW
sudo apt install ufw

# Check installed version
ufw version

# Check firewall status
sudo ufw status verbose
```

### Kali Linux

```
sudo apt update
sudo apt install ufw
```

## Important UFW Concepts

### Default Policies

Default policies define how traffic is handled when no specific rule applies.

Common policies:

|Policy|Meaning|
|---|---|
|Allow|Permit matching traffic.|
|Deny|Drop matching traffic.|
|Reject|Block matching traffic and return a rejection response.|

A common server configuration is:

- Deny incoming connections by default.
    
- Allow outgoing connections by default.
    
- Explicitly allow only required inbound services.
    

### Firewall Rules

Rules define which traffic is permitted or blocked.

Rules can be based on:

- Application profiles.
    
- Port numbers.
    
- Protocols such as TCP and UDP.
    
- Source IP addresses.
    
- Destination addresses.
    
- Network interfaces.
    

## Basic Firewall Configuration

### Check Status

```
sudo ufw status
```

Displays whether UFW is active and lists configured rules.

For more details:

```
sudo ufw status verbose
```

### Set Default Policies

```
# Deny incoming connections
sudo ufw default deny incoming

# Allow outgoing connections
sudo ufw default allow outgoing
```

This is a common starting point for a server firewall, but the actual policy must match the system's operational requirements.

### Allow SSH

```
sudo ufw allow OpenSSH
```

Alternatively, allow a specific port:

```
sudo ufw allow 22/tcp
```

Before enabling UFW on a remote server, configure and verify the SSH rule. Otherwise, you may lose remote access.

### Allow HTTP and HTTPS

```
# Allow HTTP
sudo ufw allow 80/tcp

# Allow HTTPS
sudo ufw allow 443/tcp
```

### Enable UFW

```
sudo ufw enable
```

Enables the firewall and applies configured rules.

### Disable UFW

```
sudo ufw disable
```

Disables UFW. This should not be done on a production server without an approved operational reason.

## Restrict Access by Source IP

A firewall can restrict access to a service so that only a trusted source can connect.

Example:

```
sudo ufw allow from 192.0.2.10 to any port 22 proto tcp
```

This allows SSH connections from the specified source IP.

Replace the documentation IP with an authorized address from your actual network.

To allow a complete subnet:

```
sudo ufw allow from 192.0.2.0/24 to any port 80 proto tcp
```

This allows HTTP access from the specified subnet.

## Block Specific Traffic

Block a port:

```
sudo ufw deny 23/tcp
```

Block traffic from a source IP:

```
sudo ufw deny from 192.0.2.20
```

Use source blocking carefully, especially on networks with shared or dynamic public addresses.

## Application Profiles

UFW can use application profiles stored under:

```
/etc/ufw/applications.d/
```

List available application profiles:

```
sudo ufw app list
```

Display a profile's configuration:

```
sudo ufw app info OpenSSH
```

Allow a profile:

```
sudo ufw allow OpenSSH
```

## Managing Firewall Rules

### Display Numbered Rules

```
sudo ufw status numbered
```

Displays rules with numbers for easier management.

### Delete a Rule by Number

```
sudo ufw delete 2
```

Deletes the rule currently displayed as number 2.

Always check the numbered list immediately before deleting because rule numbers can change after deletion.

### Delete a Rule by Specification

```
sudo ufw delete allow 80/tcp
```

Removes the matching rule.

### Reload UFW

```
sudo ufw reload
```

Reloads firewall rules.

### Reset UFW

```
sudo ufw reset
```

Resets UFW configuration. This can remove existing rules and should be used only when the consequences are understood.

## Logging

UFW supports firewall logging.

Enable logging:

```
sudo ufw logging on
```

Set logging level:

```
sudo ufw logging medium
```

Available levels commonly include:

- `off`
    
- `low`
    
- `medium`
    
- `high`
    
- `full`
    

Higher levels can produce substantial log volume. Choose a level suitable for the system.

View firewall logs:

```
sudo journalctl -k -f
```

On Ubuntu systems, firewall-related kernel messages may also appear in system logs.

Search for UFW messages:

```
sudo journalctl -k | grep UFW
```

Log location and message availability depend on the system's logging configuration.

## Verify Listening Services

Firewall configuration should be reviewed alongside the services listening on the system.

```
# Display listening TCP and UDP sockets
sudo ss -tulpen
```

This helps identify services that may be exposed to the network.

A firewall rule permitting a port does not necessarily mean an application is listening on it. Similarly, a service listening on a port does not automatically mean that the port is reachable externally.

## Testing Firewall Rules

A basic validation workflow:

1. Review existing firewall policies.
    
2. Confirm required management access.
    
3. Configure default policies.
    
4. Add rules for required services.
    
5. Enable UFW.
    
6. Check the active rule list.
    
7. Test allowed connectivity from an authorized machine.
    
8. Test that unauthorized connectivity is blocked.
    
9. Review firewall logs.
    

Useful commands:

```
sudo ufw status verbose
sudo ufw status numbered
sudo ss -tulpen
```

From an authorized test machine, connectivity can be checked using:

```
nc -vz TARGET_IP 22
```

Replace `TARGET_IP` with the approved test destination.

## Common Problems

|Problem|Possible Cause|Recommended Action|
|---|---|---|
|SSH access lost|SSH rule missing or incorrect|Use console access or an approved recovery method to restore access.|
|Application unreachable|Required port not allowed|Review the application port and firewall rules.|
|Rule does not work|Incorrect protocol or source range|Verify rule syntax and connection details.|
|Firewall inactive|UFW not enabled|Review service and firewall status.|
|Unexpected traffic blocked|Default policy too restrictive|Identify required traffic before changing policy.|
|Logs missing|Logging disabled or different logging configuration|Review UFW and system logging settings.|

## UFW in a SOC Environment

UFW provides host-level network access control and complements other security tools.

|Tool|Responsibility|
|---|---|
|UFW|Controls permitted and blocked host network traffic.|
|Fail2ban|Automatically applies configured bans after matching suspicious log activity.|
|auditd|Records selected system activities.|
|Wazuh|Collects and analyzes endpoint security information.|
|Suricata|Monitors network traffic for suspicious activity.|

For example, UFW can restrict SSH access to an administrative subnet while Fail2ban responds to repeated authentication failures.

## Advantages

- Simple command-line interface.
    
- Easy to configure common firewall policies.
    
- Supports source-based restrictions.
    
- Supports TCP and UDP rules.
    
- Provides application profiles.
    
- Useful for Ubuntu server hardening.
    
- Integrates with the Linux firewall infrastructure.
    

## Limitations

- Does not replace a dedicated network firewall.
    
- Does not provide full application-layer threat inspection.
    
- Incorrect rules can interrupt legitimate services.
    
- Complex network policies may require lower-level firewall management.
    
- Logging and visibility depend on system configuration.
    
- Does not independently identify malicious activity.
    

## Best Practices

- Apply default-deny inbound policies where appropriate.
    
- Allow only required services.
    
- Restrict SSH to trusted sources where practical.
    
- Review firewall rules periodically.
    
- Keep remote-access recovery available.
    
- Enable appropriate firewall logging.
    
- Document every rule and its purpose.
    
- Test rules after configuration changes.
    
- Avoid exposing administrative services publicly.
    
- Review UFW rules alongside listening services.
    

## Practical Work and Evidence

For a Linux firewall lab, retain:

- UFW installation and version.
    
- Firewall status before and after configuration.
    
- Default policy configuration.
    
- SSH and web-service rules.
    
- Source-restricted access rules.
    
- Numbered firewall rules.
    
- Controlled connectivity test results.
    
- Relevant firewall log entries.
    

Before publishing evidence, remove internal IP addresses, hostnames, and network details.

## References

- UFW project: [https://launchpad.net/ufw](https://launchpad.net/ufw)
    
- Ubuntu firewall documentation: [https://documentation.ubuntu.com/server/how-to/security/firewalls/](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
    
- UFW manual: [https://manpages.ubuntu.com/manpages/](https://manpages.ubuntu.com/manpages/)
    
- Linux networking documentation: [https://www.kernel.org/doc/html/latest/networking/](https://www.kernel.org/doc/html/latest/networking/)