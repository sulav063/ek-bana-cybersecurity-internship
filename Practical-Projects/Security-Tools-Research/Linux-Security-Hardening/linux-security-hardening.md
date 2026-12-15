# Linux Security Hardening

## Overview

**Linux security hardening** is the process of securing a Linux operating system by reducing unnecessary services, restricting access, applying secure configurations, monitoring system activity, and protecting sensitive resources.

The objective is to reduce the attack surface and make unauthorized access, privilege escalation, malware activity, and system compromise more difficult.

Linux hardening is commonly performed on servers, workstations, cloud instances, and security monitoring systems.

## Objectives

- Prevent unauthorized access to Linux systems.
    
- Secure SSH and remote administration.
    
- Apply least-privilege access.
    
- Restrict unnecessary network services.
    
- Configure host-based firewalls.
    
- Protect system files and directories.
    
- Monitor authentication and system activity.
    
- Apply security updates.
    
- Detect suspicious changes and processes.
    
- Improve system resilience and recovery.
    

## Important Areas of Linux Hardening

### 1. System Updates and Patch Management

Keeping the operating system updated helps address known vulnerabilities in the kernel, libraries, applications, and installed packages.

For Ubuntu and Debian:

```
# Update package information
sudo apt update

# Upgrade installed packages
sudo apt upgrade

# Upgrade packages and handle dependency changes
sudo apt full-upgrade

# Check packages that can be upgraded
apt list --upgradable
```

For Kali Linux, use the package-management guidance appropriate to the installed release and repositories.

Regular updates should be tested before being applied to critical production systems.

### 2. User and Account Security

Linux systems should follow the principle of least privilege. Users should receive only the permissions required for their responsibilities.

Useful commands:

```
# List logged-in users
who

# Display current user
whoami

# Display user identity and groups
id

# List local user accounts
cut -d: -f1 /etc/passwd

# List groups
getent group

# Check account information
sudo passwd -S username

# Lock an account
sudo passwd -l username

# Unlock an account
sudo passwd -u username
```

Replace `username` with the actual account.

Important practices:

- Avoid sharing administrator accounts.
    
- Use individual accounts for users.
    
- Remove unused accounts after reviewing ownership and dependencies.
    
- Restrict administrative privileges through controlled sudo access.
    
- Review group membership regularly.
    
- Use strong authentication policies.
    

### 3. SSH Hardening

SSH provides secure remote access to Linux systems. Incorrect SSH configuration can expose servers to unauthorized access.

Main configuration file:

```
/etc/ssh/sshd_config
```

Review the effective SSH configuration:

```
sudo sshd -T
```

Check the configuration syntax:

```
sudo sshd -t
```

Important configuration settings to review include:

```
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
MaxAuthTries 3
X11Forwarding no
```

These are example hardening settings, not universal defaults. Confirm that key-based access works and that an alternative administrative session is available before disabling password authentication.

After changing SSH configuration:

```
# Validate configuration
sudo sshd -t

# Restart SSH service
sudo systemctl restart ssh
```

Use the correct service name for the installed distribution.

### 4. Firewall Configuration

A host-based firewall controls network traffic entering and leaving a system.

Common Linux firewall tools include:

- UFW
    
- iptables
    
- nftables
    
- firewalld
    

Example UFW configuration:

```
# Check firewall status
sudo ufw status verbose

# Set default incoming policy
sudo ufw default deny incoming

# Set default outgoing policy
sudo ufw default allow outgoing

# Allow SSH
sudo ufw allow OpenSSH

# Enable firewall
sudo ufw enable

# Display numbered rules
sudo ufw status numbered
```

Before enabling or changing firewall rules on a remote server, confirm that the required management connection will remain available.

### 5. Disable Unnecessary Services

Unnecessary services increase the system's attack surface.

Identify running services:

```
# List active services
systemctl list-units --type=service --state=running

# List enabled services
systemctl list-unit-files --type=service --state=enabled

# Check a particular service
systemctl status service-name
```

If a service is confirmed to be unnecessary:

```
# Stop the service
sudo systemctl stop service-name

# Disable automatic startup
sudo systemctl disable service-name
```

Do not disable services without understanding their dependencies and operational purpose.

### 6. File and Directory Permissions

Linux permissions control who can read, write, or execute files and directories.

View permissions:

```
ls -l
```

Change permissions:

```
chmod 640 filename
```

Change ownership:

```
sudo chown user:group filename
```

Find files with world-writable permissions:

```
sudo find / -xdev -type f -perm -0002 -print 2>/dev/null
```

Find files with SUID permissions:

```
sudo find / -xdev -type f -perm -4000 -print 2>/dev/null
```

SUID files execute with the file owner's effective privileges. Review unexpected SUID files carefully instead of removing permissions indiscriminately.

### 7. System Logging and Auditing

System logs help administrators investigate authentication attempts, service failures, and suspicious activity.

Useful commands:

```
# View system journal
sudo journalctl

# View recent system logs
sudo journalctl -n 100

# Follow logs in real time
sudo journalctl -f

# View SSH-related service logs
sudo journalctl -u ssh

# View authentication log on Ubuntu/Debian
sudo tail -f /var/log/auth.log
```

Additional monitoring tools include:

- auditd for system auditing.
    
- Fail2ban for responding to repeated authentication failures.
    
- Wazuh for centralized security monitoring.
    
- Suricata for network threat detection.
    

### 8. File Integrity Monitoring

File Integrity Monitoring (FIM) helps detect unauthorized modifications to important files.

Commonly monitored locations include:

- `/etc`
    
- SSH configuration files.
    
- System authentication configuration.
    
- Critical application configuration.
    
- Important service directories.
    

Tools include:

- Wazuh FIM.
    
- AIDE.
    
- Tripwire.
    

A baseline should be created from a trusted system state. Changes should be reviewed because legitimate software updates also modify monitored files.

### 9. Automatic Security Updates

On supported Ubuntu systems, unattended upgrades can help install security updates automatically.

Install the package:

```
sudo apt install unattended-upgrades
```

Configure it:

```
sudo dpkg-reconfigure unattended-upgrades
```

Review the configuration:

```
sudo cat /etc/apt/apt.conf.d/50unattended-upgrades
```

Automatic updates should be monitored to identify failed upgrades and unexpected service interruptions.

### 10. Kernel and Network Security

Linux provides kernel parameters that control networking and other system behavior.

Review current parameters:

```
sysctl -a
```

Example network hardening settings:

```
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
```

These settings can be placed in a dedicated configuration file under `/etc/sysctl.d/`.

Apply settings:

```
sudo sysctl --system
```

Review application and network requirements before changing kernel parameters, especially on systems that use routing or specialized networking.

## Security Assessment Tools

|Tool|Purpose|
|---|---|
|Lynis|Audits Linux security configuration and provides hardening recommendations.|
|OpenSCAP|Evaluates systems against supported security policies and compliance profiles.|
|UFW|Manages host firewall rules.|
|Fail2ban|Blocks or restricts sources associated with repeated suspicious authentication attempts.|
|auditd|Records selected system and security events.|
|Wazuh|Provides centralized monitoring, detection, and file integrity monitoring.|
|ClamAV|Scans files for known malware signatures.|
|rkhunter|Checks for indicators associated with rootkits and other suspicious system changes.|

## Linux Hardening Assessment Workflow

A practical hardening assessment can follow this sequence:

1. Identify the Linux distribution and version.
    
2. Review installed packages and running services.
    
3. Review local users, groups, and administrative privileges.
    
4. Inspect SSH configuration and authentication methods.
    
5. Review firewall policies and exposed network services.
    
6. Inspect important file permissions.
    
7. Check update and patch status.
    
8. Review logging and auditing configuration.
    
9. Run a security assessment using an appropriate tool.
    
10. Document identified gaps and recommended remediation.
    
11. Apply approved changes.
    
12. Recheck the system and record evidence.
    

## Useful Assessment Commands

```
# Operating system information
cat /etc/os-release

# Kernel information
uname -a

# Listening network ports
sudo ss -tulpen

# Running services
systemctl list-units --type=service --state=running

# Firewall status
sudo ufw status verbose

# SSH effective configuration
sudo sshd -T

# Failed login information
sudo lastb

# Recent login history
last

# Disk usage
df -h

# Memory usage
free -h
```

## Common Security Gaps

|Security Gap|Risk|Recommended Action|
|---|---|---|
|Root SSH login enabled|Direct privileged remote access may be exposed.|Disable root login where operationally appropriate.|
|Weak authentication|Accounts may be compromised.|Apply strong authentication and key-based SSH access.|
|Unnecessary services|Increases attack surface.|Disable services after dependency review.|
|Missing security updates|Known vulnerabilities may remain exploitable.|Apply tested security updates.|
|Unrestricted firewall rules|Unnecessary network exposure.|Restrict inbound access to required services and sources.|
|Excessive file permissions|Sensitive files may be modified or exposed.|Apply least-privilege permissions.|
|Insufficient logging|Security incidents may be difficult to investigate.|Enable and centralize relevant logs.|

## Best Practices

- Maintain a documented hardening baseline.
    
- Use least privilege for users and services.
    
- Restrict remote administrative access.
    
- Keep security updates current.
    
- Review firewall rules periodically.
    
- Monitor authentication and system events.
    
- Protect backups and test recovery procedures.
    
- Use configuration management where possible.
    
- Validate changes before applying them to production.
    
- Record exceptions and operational requirements.
    

## Practical Work and Evidence

For a Linux hardening exercise, maintain evidence such as:

- Operating-system and kernel information.
    
- SSH configuration review.
    
- Firewall status and approved rules.
    
- Running service review.
    
- User and privilege review.
    
- Security audit reports.
    
- Audit logs and authentication events.
    
- Before-and-after configuration validation.
    

Do not publish private IP addresses, usernames, hostnames, passwords, private keys, or internal infrastructure details in a public repository.

## References

- Ubuntu Server Security: [https://ubuntu.com/server/docs/security](https://ubuntu.com/server/docs/security)
    
- Ubuntu OpenSSH documentation: [https://documentation.ubuntu.com/server/how-to/security/openssh-server/](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
    
- Linux manual pages: [https://man7.org/linux/man-pages/](https://man7.org/linux/man-pages/)
    
- UFW documentation: [https://manpages.ubuntu.com/manpages/](https://manpages.ubuntu.com/manpages/)
    
- Lynis: [https://cisofy.com/lynis/](https://cisofy.com/lynis/)
    
- OpenSCAP: [https://www.open-scap.org/](https://www.open-scap.org/)
    
- Wazuh documentation: [https://documentation.wazuh.com/](https://documentation.wazuh.com/)