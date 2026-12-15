## 1. Introduction

### 1.1 What is Nmap?

Nmap, short for **Network Mapper**, is a free and open-source network discovery and security auditing tool. It is used to identify active devices, discover open network ports, identify services running on those ports, detect service versions, and estimate the operating system of remote systems.

Nmap helps security professionals understand what is exposed on a network. It can be used during vulnerability assessments, penetration testing, network inventory management, infrastructure troubleshooting, and security audits.

Nmap is available for Linux, Windows, and macOS.

Official website: [https://nmap.org/](https://nmap.org/)

Official reference manual: [https://nmap.org/book/man.html](https://nmap.org/book/man.html)

### 1.2 Why is Nmap used?

Every computer or server connected to a network may provide services through network ports. Examples include:

- SSH for remote administration.
    
- HTTP and HTTPS for web applications.
    
- DNS for domain name resolution.
    
- SMTP for email communication.
    
- FTP for file transfer.
    
- Database services for application data storage.
    

An organization needs to understand which systems are reachable and which services are exposed. Unknown or unnecessary exposed services can increase the organization's attack surface.

Nmap helps answer questions such as:

- Which devices are active on a network?
    
- Which TCP and UDP ports are accessible?
    
- Which services are listening on discovered ports?
    
- Which software and versions are running?
    
- What operating system might a remote host be using?
    
- Are there services that should not be publicly accessible?
    
- Have changes occurred in the network's exposed services?
    

Nmap provides technical information that can help administrators and security teams investigate these questions.

### 1.3 Nmap's role in cybersecurity

Nmap is primarily a network discovery and scanning tool. It is not a complete vulnerability management platform and does not automatically prove that a discovered service contains a vulnerability.

For example, discovering an HTTP service running Apache does not automatically mean that the server is vulnerable. The service version, configuration, patches, application behavior, and deployment environment must be evaluated separately.

Nmap is commonly used as an early information-gathering step in a security assessment.

A typical assessment workflow is:

1. Identify the authorized target systems.
    
2. Discover active hosts.
    
3. Identify exposed ports.
    
4. Determine the services running on those ports.
    
5. Identify service and operating system versions where possible.
    
6. Investigate discovered services for security weaknesses.
    
7. Validate findings using appropriate tools and methods.
    
8. Document the results and recommend remediation.
    

---

## 2. Network Scanning Fundamentals

Understanding networking is important before learning Nmap because the tool works by sending and analyzing network packets.

### 2.1 What is a network?

A network is a group of connected devices that communicate with each other.

Examples include:

- A home network containing laptops, mobile devices, and routers.
    
- An organization's internal network containing workstations and servers.
    
- A cloud network containing virtual machines and application services.
    
- A data center network containing application, database, and monitoring systems.
    

Nmap can scan individual hosts or multiple targets within an authorized network.

### 2.2 IP addresses

An Internet Protocol (IP) address identifies a device or network interface for communication over an IP network.

Two commonly used versions are:

|Version|Description|Example|
|---|---|---|
|IPv4|Uses 32-bit addresses.|`192.168.1.10`|
|IPv6|Uses 128-bit addresses.|`2001:db8::10`|

Nmap accepts IPv4 and IPv6 targets.

Example:

```
nmap 192.168.1.10
```

This requests a scan of the specified IPv4 host.

For an IPv6 target, Nmap uses the `-6` option:

```
nmap -6 2001:db8::10
```

### 2.3 Subnet and CIDR notation

A subnet represents a range of IP addresses belonging to a network.

CIDR notation describes the network prefix.

Example:

```
192.168.1.0/24
```

This represents an IPv4 network with 256 total addresses, including network and broadcast addresses.

Nmap can accept network ranges using CIDR notation:

```
nmap -sn 192.168.1.0/24
```

This performs host discovery without a port scan.

Only scan networks that are explicitly within the approved scope.

### 2.4 Ports

A port is a logical communication endpoint used by network services.

TCP and UDP each have their own port-number space, ranging from 0 to 65535.

Examples:

|Port|Common service|Purpose|
|---|---|---|
|20/21|FTP|File transfer|
|22|SSH|Secure remote administration|
|25|SMTP|Email transfer|
|53|DNS|Domain name resolution|
|80|HTTP|Web communication|
|443|HTTPS|Encrypted web communication|
|3306|MySQL|Database communication|
|5432|PostgreSQL|Database communication|
|3389|RDP|Remote desktop|

The port number alone does not prove which service is running. Administrators can configure services to use non-standard ports.

Nmap can perform service detection to investigate what is actually listening.

### 2.5 TCP and UDP

Nmap supports scanning both TCP and UDP services.

**TCP (Transmission Control Protocol)** is connection-oriented. It uses a handshake process to establish a connection between two endpoints.

A basic TCP handshake consists of:

1. SYN – The client requests a connection.
    
2. SYN-ACK – The server acknowledges the request.
    
3. ACK – The client acknowledges the server's response.
    

**UDP (User Datagram Protocol)** is connectionless. It does not establish a TCP-style connection before sending data.

UDP scanning can be more difficult to interpret because an unresponsive UDP port may be open, filtered, or simply not responding to the probe.

### 2.6 What is a socket?

A network socket represents a communication endpoint. It is commonly associated with an IP address, transport protocol, and port number.

For example:

```
192.168.1.10:443/TCP
```

This identifies a TCP endpoint on port 443 of the specified host.

Nmap investigates these endpoints to determine which services may be accessible.

---

## 3. How Nmap Works

### 3.1 Basic working principle

Nmap sends network probes to specified targets and analyzes the responses.

The probes may be TCP packets, UDP packets, ICMP messages, or application-specific requests, depending on the scan type and selected options.

The results are used to determine:

- Whether a host appears to be reachable.
    
- Whether a port appears open, closed, or filtered.
    
- Which service may be listening.
    
- Which software version may be running.
    
- Which operating system may be present.
    

The exact behavior depends on the scanning method, network environment, firewall rules, privileges, and target configuration.

### 3.2 Nmap scanning workflow

A simplified Nmap workflow is:

```
Target Specification
        |
        v
Host Discovery
        |
        v
Port Scanning
        |
        v
Service and Version Detection
        |
        v
Operating System Detection
        |
        v
Nmap Scripting Engine (Optional)
        |
        v
Result Processing and Reporting
```

Not every scan performs every stage. The selected options determine which operations Nmap performs.

### 3.3 Host discovery

Host discovery determines which target systems appear to be reachable.

Nmap can use different discovery probes depending on the network and privileges available.

Common discovery methods include:

- ICMP echo requests.
    
- TCP SYN probes.
    
- TCP ACK probes.
    
- UDP probes.
    
- ARP requests on local Ethernet networks.
    

A host that does not respond to one discovery method is not necessarily offline. Firewalls may block discovery traffic.

The `-Pn` option tells Nmap to skip ordinary host discovery and treat the specified targets as online for the requested scanning operations.

### 3.4 Port scanning

After identifying reachable hosts, Nmap can investigate their TCP and UDP ports.

The scan method determines which probes are sent and how responses are interpreted.

Nmap supports multiple port-scanning techniques, including:

- TCP SYN scanning.
    
- TCP connect scanning.
    
- UDP scanning.
    
- TCP ACK scanning.
    
- TCP window scanning.
    
- TCP Maimon scanning.
    
- SCTP scanning.
    
- IP protocol scanning.
    

The correct technique depends on the assessment requirements and the available privileges.

### 3.5 Service and version detection

A port number provides an initial indication of the service that might be running.

For example, TCP port 22 is commonly associated with SSH. However, another service could be configured to use that port.

Nmap's service detection probes discovered ports and compares responses with its service-probe database.

It may identify:

- Service protocol.
    
- Application name.
    
- Software version.
    
- Hostname.
    
- Device type.
    
- Operating system family.
    
- Common Platform Enumeration (CPE) information.
    

The `-sV` option enables service and version detection.

### 3.6 Operating system detection

Nmap can estimate the operating system of a remote device using TCP/IP stack fingerprinting.

It sends selected probes and analyzes characteristics of the responses, comparing them with known fingerprints.

The `-O` option enables OS detection.

OS detection is an estimate, not an absolute guarantee. Firewalls, network devices, virtualization, packet filtering, and customized network stacks can affect the result.

### 3.7 Nmap Scripting Engine (NSE)

The Nmap Scripting Engine extends Nmap's functionality through scripts written in Lua.

NSE scripts can perform tasks such as:

- Service information gathering.
    
- Network protocol checks.
    
- Configuration inspection.
    
- Service discovery.
    
- Certain vulnerability checks.
    
- Authentication-related auditing.
    
- Additional network diagnostics.
    

NSE scripts are organized into categories, including:

|Category|Purpose|
|---|---|
|`auth`|Authentication-related checks.|
|`broadcast`|Discovering hosts and services through broadcast requests.|
|`default`|A collection of commonly used scripts considered useful for general scanning.|
|`discovery`|Gathering additional information about hosts and services.|
|`dns`|DNS-related information gathering and checks.|
|`safe`|Scripts not expected to crash targets, consume excessive resources, or exploit vulnerabilities.|
|`version`|Additional service identification.|
|`vuln`|Vulnerability detection and related checks.|
|`intrusive`|Scripts that may affect target systems or services.|
|`exploit`|Scripts associated with exploitation.|

Script categories are not a substitute for reviewing individual script behavior. Even a script in a commonly used category should be evaluated before running it against an important system.

The `-sC` option runs the default script category.

The `--script` option selects specific scripts or categories.

---

## 4. Understanding Nmap Port States

One of the most important parts of Nmap output is the port-state classification.

Nmap does not simply label every port as open or closed. It uses several states to describe what its probes could determine.

|State|Meaning|Security interpretation|
|---|---|---|
|`open`|An application is listening and accepting relevant connections or packets.|Investigate whether the exposed service is required and properly secured.|
|`closed`|The port is reachable, but no application is listening.|The host responds, but no service is currently available on that port.|
|`filtered`|Nmap cannot determine whether the port is open because a filter or network obstacle prevents a clear result.|Firewall or packet-filtering behavior may be involved.|
|`unfiltered`|The port is accessible to Nmap's probes, but Nmap cannot determine whether it is open or closed.|Additional scanning may be needed.|
|`open\|filtered`|Nmap cannot distinguish between an open port and a filtered port.|Common with some UDP and other scan types.|
|`closed\|filtered`|Nmap cannot distinguish between a closed port and a filtered port.|The available responses are inconclusive.|

### 4.1 Open ports

An open port indicates that a service is listening.

Example:

```
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https
```

Possible security questions:

- Is SSH intended to be accessible from this network?
    
- Is administrative access restricted?
    
- Is HTTPS correctly configured?
    
- Is the web service patched?
    
- Is an exposed service required for business operations?
    

An open port is not automatically a vulnerability.

### 4.2 Closed ports

A closed port indicates that Nmap can determine that no application is listening on that port.

Closed ports are still useful during network analysis because they indicate that the host responded to the probe.

### 4.3 Filtered ports

A filtered port indicates that Nmap could not obtain enough information to determine whether the port is open or closed.

Possible reasons include:

- Firewall rules.
    
- Network access-control lists.
    
- Packet filtering.
    
- Routing restrictions.
    
- Security appliances.
    

A filtered port does not prove that the firewall is correctly configured. The effective security policy should be reviewed separately.

---

## 5. Nmap Architecture and Components

Nmap is a command-line network scanner with several supporting components and data files.

### 5.1 Main scanner engine

The scanner engine manages the scanning process.

Its responsibilities include:

- Processing target specifications.
    
- Selecting scan techniques.
    
- Creating and transmitting probes.
    
- Managing scan timing.
    
- Receiving responses.
    
- Determining host and port states.
    
- Producing scan results.
    

### 5.2 Target specification engine

This component interprets the targets supplied by the user.

Targets can include:

- Hostnames.
    
- IPv4 addresses.
    
- IPv6 addresses.
    
- Network ranges.
    
- Input files containing multiple targets.
    

### 5.3 Port scanning engine

The port scanning engine performs the selected TCP, UDP, or other supported scans.

It analyzes packet responses and determines the resulting port states.

### 5.4 Service detection database

Nmap uses service-probe information to identify applications and versions.

An important data file is:

```
nmap-service-probes
```

It contains probe definitions and response-matching information used by service detection.

### 5.5 Operating system fingerprint database

The `nmap-os-db` file contains known operating system fingerprints.

Nmap compares observed TCP/IP characteristics with these fingerprints to estimate the target's operating system.

### 5.6 NSE scripts and supporting files

NSE scripts are used to extend Nmap's capabilities.

They use Lua and Nmap's scripting libraries to perform additional network and service checks.

### 5.7 Service database

The `nmap-services` file maps common port numbers and transport protocols to service names.

This mapping is useful for initial service identification, but it should not be treated as definitive evidence of the application actually running.

---

## 6. Installation and Environment Setup

Nmap supports Linux, Windows, and macOS.

Always obtain installation packages from the official Nmap website or trusted operating-system repositories.

Official download page:

[https://nmap.org/download.html](https://nmap.org/download.html)

### 6.1 Kali Linux installation

Kali Linux commonly provides Nmap through its package repositories.

Update the package index:

```
sudo apt update
```

Install Nmap:

```
sudo apt install nmap
```

Check the installed version:

```
nmap --version
```

Display the command help:

```
nmap --help
```

### 6.2 Ubuntu installation

Update the package index:

```
sudo apt update
```

Install:

```
sudo apt install nmap
```

Verify:

```
nmap --version
```

### 6.3 Windows installation

Download the Windows installer from:

[https://nmap.org/download.html](https://nmap.org/download.html)

Run the installer and follow the installation instructions.

Nmap can then be executed from the command prompt or PowerShell if its installation directory is available through the system PATH.

Verify installation:

```
nmap --version
```

### 6.4 macOS installation

Use the official macOS installer from the Nmap download page.

After installation, verify:

```
nmap --version
```

### 6.5 Verify the installation

A successful installation should display the installed Nmap version and related build information.

Useful commands:

```
nmap --version
which nmap
nmap --help
```

On Windows, use:

```
where.exe nmap
```

---

## 7. Nmap Command Syntax

The general command structure is:

```
nmap [Scan Type] [Options] [Target]
```

|Component|Explanation|
|---|---|
|`nmap`|Starts the Nmap application.|
|Scan Type|Determines the type of network scan.|
|Options|Configure ports, detection, timing and output.|
|Target|Specifies the host, address, hostname or network.|

Example:

```
nmap -sV -p 22,80,443 192.0.2.10
```

Explanation:

- `nmap` starts the scanner.
    
- `-sV` enables service and version detection.
    
- `-p` specifies the ports to scan.
    
- `22,80,443` selects SSH, HTTP and HTTPS port numbers.
    
- `192.0.2.10` is the example target address.
    

The IP address `192.0.2.10` belongs to a documentation-only address range. Replace it only with an authorized lab or assessment target.

---

## 8. Host Discovery

### 8.1 List scan

```
nmap -sL 192.168.1.0/24
```

A list scan displays the targets Nmap would consider for the supplied network range without performing a normal port scan.

This is useful for reviewing a target list before conducting further assessment.

### 8.2 Ping scan

```
nmap -sn 192.168.1.0/24
```

The `-sn` option disables port scanning and performs host discovery.

It is useful for identifying systems that appear to be active on an authorized local network.

### 8.3 Skip host discovery

```
nmap -Pn 192.0.2.10
```

The `-Pn` option tells Nmap to treat the target as online and skip normal host discovery.

This is useful when discovery probes are blocked but the target is still expected to be reachable through other scan probes.

It can increase scan duration when used across large address ranges.

### 8.4 Discover a specific host

```
nmap -sn 192.168.1.10
```

This performs host discovery for one specified address without scanning its ports.

---

## 9. Port Scanning Techniques

### 9.1 Default TCP scan

```
nmap 192.0.2.10
```

When no specific scan type or port range is supplied, Nmap performs its default TCP port scan behavior for the target.

The default selection is based on Nmap's common-port database and scanning rules.

### 9.2 TCP SYN scan

```
sudo nmap -sS 192.0.2.10
```

The `-sS` option performs a TCP SYN scan.

It sends TCP SYN probes and interprets responses to determine port states without completing a normal TCP connection in the same way as a connect scan.

Raw packet privileges are generally required.

### 9.3 TCP connect scan

```
nmap -sT 192.0.2.10
```

The `-sT` option uses the operating system's connect system call to establish TCP connections.

This method is useful when raw packet scanning is unavailable.

### 9.4 UDP scan

```
sudo nmap -sU -p 53,123,161 192.0.2.10
```

The `-sU` option enables UDP scanning.

The example selects:

- UDP 53 – DNS.
    
- UDP 123 – NTP.
    
- UDP 161 – SNMP.
    

UDP scanning can take longer because many UDP services do not respond to unexpected probes.

### 9.5 Scan selected ports

```
nmap -p 22,80,443 192.0.2.10
```

The `-p` option selects specific ports.

### 9.6 Scan a port range

```
nmap -p 1-1000 192.0.2.10
```

This scans TCP ports 1 through 1000 using the default TCP scan technique.

### 9.7 Scan all TCP ports

```
nmap -p- 192.0.2.10
```

The `-p-` option selects all TCP ports from 1 through 65535.

Scanning all ports can take longer and should be planned according to the authorized scope and assessment limits.

### 9.8 Scan common ports

```
nmap --top-ports 100 192.0.2.10
```

This scans the 100 most common ports according to Nmap's port-frequency data.

It is useful for a quicker initial review, but it does not replace a complete assessment.

### 9.9 Scan TCP and UDP together

```
sudo nmap -sS -sU -p T:22,80,443,U:53,123,161 192.0.2.10
```

The `T:` and `U:` prefixes identify TCP and UDP port selections.

This can help investigate services that use different transport protocols.

---

## 10. Service and Version Detection

### 10.1 Enable service detection

```
nmap -sV 192.0.2.10
```

The `-sV` option attempts to identify services and their versions on discovered ports.

### 10.2 Combine port selection and service detection

```
nmap -sV -p 22,80,443 192.0.2.10
```

This limits service detection to the selected ports.

### 10.3 Version detection intensity

```
nmap -sV --version-intensity 5 192.0.2.10
```

Version detection intensity controls which service probes Nmap attempts.

The supported intensity range is 0 to 9.

Higher intensity may improve identification in some cases but can increase scan duration.

### 10.4 Light version detection

```
nmap -sV --version-light 192.0.2.10
```

This uses a lower version-detection intensity to reduce the number of probes.

### 10.5 Why version detection matters

Suppose Nmap identifies:

```
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH
80/tcp  open  http    Apache httpd
```

This information helps an assessor decide which services need further review.

However:

- Version identification may be incomplete.
    
- Services may conceal or customize their version information.
    
- Backported security patches may not be reflected in a simple version comparison.
    
- A version match does not prove exploitability.
    
- Vulnerability confirmation requires additional evidence.
    

---

## 11. Operating System Detection

### 11.1 Basic OS detection

```
sudo nmap -O 192.0.2.10
```

The `-O` option enables operating system detection.

### 11.2 Combined OS and service detection

```
sudo nmap -O -sV 192.0.2.10
```

This attempts both operating system identification and service/version detection.

### 11.3 Aggressive detection

```
sudo nmap -A 192.0.2.10
```

The `-A` option enables several advanced detection features, including:

- OS detection.
    
- Service and version detection.
    
- Default NSE script scanning.
    
- Traceroute.
    

It can generate more network traffic and should be used only when permitted by the assessment scope.

### 11.4 Limitations of OS detection

OS detection can be affected by:

- Firewalls.
    
- Network address translation.
    
- Packet filtering.
    
- Virtual machines.
    
- Customized operating system network stacks.
    
- Insufficient response information.
    

Treat the reported OS as a fingerprint-based estimate.

---

## 12. Nmap Scripting Engine (NSE)

### 12.1 What is NSE?

The Nmap Scripting Engine is a framework that allows Nmap to perform additional network and service checks through scripts.

NSE uses Lua scripts and Nmap libraries.

It is useful when basic port and version detection do not provide enough information.

### 12.2 Run default scripts

```
nmap -sC 192.0.2.10
```

The `-sC` option runs scripts in the default category.

### 12.3 Run a specific script

```
nmap --script http-title -p 80 192.0.2.10
```

This selects the `http-title` script for the specified HTTP port.

### 12.4 Review script information

```
nmap --script-help http-title
```

This displays information about the selected script.

### 12.5 Update the script database

```
sudo nmap --script-updatedb
```

This updates Nmap's local script database.

### 12.6 Important NSE safety considerations

NSE scripts can have different levels of impact.

Before running a script:

1. Read its official description.
    
2. Review its category.
    
3. Understand whether it sends requests that may change application state.
    
4. Confirm that the target is in scope.
    
5. Follow the assessment's rate and testing restrictions.
    
6. Avoid scripts that exploit vulnerabilities or disrupt services unless specifically authorized.
    

Do not assume that every NSE script is harmless.

---

## 13. Timing and Performance

Nmap provides timing options to control scan speed and resource usage.

### 13.1 Timing templates

Nmap supports six timing templates:

|Template|Name|General behavior|
|---|---|---|
|`-T0`|Paranoid|Extremely slow scanning behavior.|
|`-T1`|Sneaky|Very slow scanning behavior.|
|`-T2`|Polite|Slower scanning intended to reduce network impact.|
|`-T3`|Normal|Default timing template.|
|`-T4`|Aggressive|Faster scanning on reasonably reliable networks.|
|`-T5`|Insane|Very fast scanning that can sacrifice accuracy and reliability.|

Example:

```
nmap -T3 192.0.2.10
```

Timing templates should not be selected solely to make scans faster. Network reliability, monitoring requirements, target sensitivity, and authorization limits matter.

### 13.2 Maximum retries

```
nmap --max-retries 3 192.0.2.10
```

This limits the number of retransmissions for individual probes.

Reducing retries may shorten scans but can increase the chance of missing information on unreliable networks.

### 13.3 Host timeout

```
nmap --host-timeout 5m 192.0.2.10
```

This sets a maximum amount of time Nmap should spend scanning a host.

### 13.4 Scan delay

Nmap also supports scan-delay settings that control the time between probes.

Use timing and performance settings carefully. Aggressive settings may create unnecessary network load or lead to incomplete results.

---

## 14. Nmap Output and Reporting

Nmap can save results in several formats.

Saving results is important because assessment findings should be reproducible and available for later analysis.

### 14.1 Normal output

```
nmap -oN nmap-report.txt 192.0.2.10
```

The `-oN` option saves output in normal human-readable format.

### 14.2 XML output

```
nmap -oX nmap-report.xml 192.0.2.10
```

The `-oX` option saves results in XML.

XML is useful for automation, report processing, and integration with other security tools.

### 14.3 Grepable output

```
nmap -oG nmap-report.gnmap 192.0.2.10
```

The `-oG` option generates grepable output.

It is a legacy format and XML is generally preferable for structured integrations.

### 14.4 Save all major output formats

```
nmap -oA nmap-assessment 192.0.2.10
```

The `-oA` option saves normal, XML, and grepable output using the supplied base filename.

### 14.5 Verbose output

```
nmap -v 192.0.2.10
```

The `-v` option provides additional progress and scan information.

For more detailed output:

```
nmap -vv 192.0.2.10
```

### 14.6 Why XML output is important

XML output can be processed by scripts and reporting systems.

It includes structured information such as:

- Scan metadata.
    
- Target information.
    
- Host status.
    
- Port states.
    
- Service information.
    
- OS detection results.
    
- Script output.
    
- Scan completion details.
    

It is particularly useful when integrating Nmap with vulnerability management and asset inventory workflows.

---

## 15. Understanding Nmap Output

Example:

```
Starting Nmap
Nmap scan report for 192.0.2.10
Host is up.

PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH
80/tcp  open  http    Apache httpd
443/tcp open  https   Apache httpd

Nmap done.
```

### 15.1 Output interpretation

|Field|Explanation|
|---|---|
|`PORT`|The port number and transport protocol.|
|`STATE`|Nmap's determination of the port state.|
|`SERVICE`|The identified or probable service name.|
|`VERSION`|Service or software version information when detected.|

### 15.2 Example security analysis

Suppose an authorized assessment discovers:

```
22/tcp  open  ssh
80/tcp  open  http
3306/tcp open mysql
```

Possible investigation points:

**SSH**

- Is remote administration required?
    
- Is access restricted to approved source networks?
    
- Is the authentication configuration secure?
    

**HTTP**

- Is the application intended to support unencrypted HTTP?
    
- Is HTTPS configured?
    
- Does HTTP redirect to HTTPS where appropriate?
    

**MySQL**

- Does the database need to be reachable from the scanned network?
    
- Should database access be restricted to application servers?
    
- Are authentication and network access policies configured appropriately?
    

These are investigation questions, not confirmed vulnerabilities.

---

## 16. Real-World Use Cases

### 16.1 Network inventory

Organizations need to maintain an accurate inventory of systems connected to their networks.

Nmap can help discover hosts and identify exposed services.

The results can be compared with an organization's approved asset inventory.

### 16.2 External attack-surface assessment

An authorized external assessment can use Nmap to identify publicly reachable services.

Security teams can investigate whether exposed services are necessary and correctly configured.

### 16.3 Internal network assessment

Internal security assessments use Nmap to identify reachable systems and services within an approved network.

This can help detect:

- Unapproved services.
    
- Unexpected administrative ports.
    
- Exposed database services.
    
- Unnecessary network access.
    
- Differences between documented and observed assets.
    

### 16.4 Vulnerability assessment preparation

Nmap can provide service and version information that helps prioritize additional vulnerability checks.

For example, service identification can help determine whether a system requires further review using a vulnerability scanner such as Nessus.

### 16.5 Firewall validation

Nmap results can help administrators review whether network access controls appear to behave as expected.

However, a scan alone cannot prove that a firewall policy is correct. The intended rules and the observed results must be compared.

### 16.6 Incident response

During incident response, authorized Nmap scans can help identify systems and services in an affected network.

The results may support asset identification and investigation, but scans should be coordinated with incident responders to avoid interfering with evidence collection or containment.

---

## 17. Nmap in a Vulnerability Assessment Workflow

Nmap is frequently used alongside other security tools.

|Tool|Main responsibility|
|---|---|
|Nmap|Network discovery, port scanning and service identification.|
|Nessus|Vulnerability scanning and security configuration checks.|
|Gobuster|Web content and directory discovery.|
|Burp Suite|Manual web application security testing.|
|OWASP ZAP|Automated and manual web application security testing.|
|Wireshark|Network packet analysis.|
|Wazuh|Security monitoring and endpoint telemetry.|

A possible authorized workflow:

```
Approved Assessment Scope
          |
          v
Nmap Host Discovery
          |
          v
Nmap Port Scanning
          |
          v
Service and Version Identification
          |
          v
Additional Vulnerability Assessment
          |
          v
Manual Validation
          |
          v
Documentation and Remediation
```

Nmap provides the network-level information that helps guide the next stages of an assessment.

---

## 18. Nmap Advantages

1. **Open-source availability:** Nmap is freely available and widely used.
    
2. **Cross-platform support:** It supports Linux, Windows and macOS.
    
3. **Multiple scan techniques:** It supports different TCP, UDP and other scanning methods.
    
4. **Service identification:** It can identify services and versions rather than relying only on port numbers.
    
5. **OS fingerprinting:** It can estimate remote operating systems.
    
6. **NSE extensibility:** Its scripting engine supports additional network and service checks.
    
7. **Flexible output:** Results can be saved in normal, XML and grepable formats.
    
8. **Automation support:** Nmap can be integrated into authorized scripts and assessment workflows.
    
9. **Broad use cases:** It supports network inventory, troubleshooting and security auditing.
    

## 19. Nmap Limitations

1. **Not a complete vulnerability scanner:** Nmap does not replace dedicated vulnerability management platforms.
    
2. **Firewall interference:** Filtering can prevent accurate identification of ports and hosts.
    
3. **False or incomplete identification:** Service and OS detection can produce uncertain results.
    
4. **UDP scanning complexity:** UDP services may not respond to probes, creating ambiguous states.
    
5. **Network impact:** Large or aggressive scans can create significant traffic.
    
6. **Authorization requirements:** Scanning networks without permission can violate organizational policy or law.
    
7. **Manual interpretation:** Results need security knowledge to distinguish normal exposure from genuine risk.
    
8. **Version limitations:** A detected software version does not necessarily reveal its patch status or actual vulnerability exposure.
    

---

## 20. Security Best Practices

When using Nmap in a professional environment:

- Obtain written authorization before scanning.
    
- Define target IP ranges, hostnames and exclusions.
    
- Use only the scan types permitted by the assessment scope.
    
- Start with discovery and limited port scanning.
    
- Avoid unnecessary aggressive scanning.
    
- Coordinate scanning with infrastructure and SOC teams.
    
- Respect rate limits and maintenance windows.
    
- Store scan output securely.
    
- Record the scan date, target scope and command used.
    
- Validate service information before reporting a vulnerability.
    
- Avoid publishing sensitive IP addresses, hostnames or scan results.
    
- Do not interpret every open port as a security issue.
    

---

## 21. Troubleshooting

### 21.1 Nmap command not found

Error:

```
nmap: command not found
```

Possible solution on Debian-based systems:

```
sudo apt update
sudo apt install nmap
```

Verify:

```
nmap --version
```

### 21.2 Permission-related scan issues

Some scan techniques require elevated privileges.

For an authorized lab:

```
sudo nmap -sS 192.0.2.10
```

Alternatively, a TCP connect scan can be used:

```
nmap -sT 192.0.2.10
```

### 21.3 Host appears down

Possible causes:

- The host is offline.
    
- Discovery traffic is blocked.
    
- A firewall filters probes.
    
- The target address is incorrect.
    
- Routing is unavailable.
    

If permitted by the assessment scope, test whether skipping discovery is appropriate:

```
nmap -Pn 192.0.2.10
```

### 21.4 All ports appear filtered

Possible causes include firewall policies, network filtering, routing problems or security appliances.

Review the network path and authorization scope before changing scan options.

### 21.5 Service version not detected

Possible reasons:

- The service does not provide recognizable responses.
    
- The application uses a non-standard protocol.
    
- The service is behind a proxy.
    
- A firewall interferes with probes.
    
- The service conceals its version.
    

Try reviewing the specific port and service manually within the authorized assessment scope.

---

## 22. Nmap Practical Reference

This section provides example commands for an authorized lab or an explicitly approved assessment.

|Task|Example command|
|---|---|
|Check Nmap version|`nmap --version`|
|Display help|`nmap --help`|
|Discover active hosts|`nmap -sn 192.168.1.0/24`|
|Scan a single host|`nmap 192.0.2.10`|
|Scan selected ports|`nmap -p 22,80,443 192.0.2.10`|
|Scan all TCP ports|`nmap -p- 192.0.2.10`|
|Detect services|`nmap -sV 192.0.2.10`|
|Detect operating system|`sudo nmap -O 192.0.2.10`|
|Run default scripts|`nmap -sC 192.0.2.10`|
|Perform combined detection|`sudo nmap -A 192.0.2.10`|
|Scan UDP ports|`sudo nmap -sU -p 53,123,161 192.0.2.10`|
|Save normal output|`nmap -oN result.txt 192.0.2.10`|
|Save XML output|`nmap -oX result.xml 192.0.2.10`|
|Save all major formats|`nmap -oA assessment 192.0.2.10`|
|Show verbose output|`nmap -v 192.0.2.10`|
|Review a script|`nmap --script-help http-title`|

---

## 23. Practical Work and Evidence

This section is reserved for documenting actual Nmap work performed during security assessments and lab exercises.

Do not fill this section with invented scan results.

For each actual scan, record:

|Field|Information to record|
|---|---|
|Activity|What the scan was intended to investigate.|
|Date|When the scan was performed.|
|Environment|Lab, internal network or authorized assessment environment.|
|Target|Sanitized target identifier.|
|Authorization|Scope or approval reference.|
|Command|Exact command that was executed.|
|Result|Actual host, port and service results.|
|Analysis|What the results mean.|
|Follow-up|Additional validation or remediation work.|
|Evidence|Sanitized screenshots or output files.|

### Suggested evidence

- Nmap version output.
    
- Host discovery results.
    
- Port scan output.
    
- Service and version detection results.
    
- XML scan output.
    
- Sanitized screenshots of analysis.
    

### Evidence sanitization

Before publishing evidence:

- Remove public or private IP addresses when they are confidential.
    
- Remove internal hostnames and domain names.
    
- Remove credentials and tokens.
    
- Remove customer or production infrastructure details.
    
- Remove information that could expose an organization's attack surface.
    
- Confirm that screenshots do not contain unrelated confidential information.
    

### Actual implementation status

Update this section only when practical evidence is available.

Possible status labels:

- Researched.
    
- Installed.
    
- Practiced in a lab.
    
- Used in an authorized assessment.
    
- Integrated into a workflow.
    

---

## 24. Important Terms

|Term|Definition|
|---|---|
|Network Mapper|The full name represented by Nmap.|
|Host Discovery|The process of determining which target systems appear reachable.|
|Port Scanning|The process of checking network ports to determine their states.|
|TCP|A connection-oriented transport protocol.|
|UDP|A connectionless transport protocol.|
|Service Detection|Identifying the application or service associated with an open port.|
|Version Detection|Attempting to identify the software version running a service.|
|OS Fingerprinting|Estimating an operating system from network response characteristics.|
|NSE|Nmap Scripting Engine.|
|CIDR|Classless Inter-Domain Routing notation used to represent network ranges.|
|Firewall|A security control that allows or blocks network traffic according to rules.|
|Attack Surface|The set of exposed systems, services and interfaces that may be targeted.|
|CPE|Common Platform Enumeration, a standardized naming scheme for IT products.|
|XML|Extensible Markup Language, a structured format for storing scan results.|

---

## 25. Official Documentation and References

The following official Nmap resources should be treated as the primary technical references for this document.

1. **Nmap Official Website**  
    [https://nmap.org/](https://nmap.org/)
    
2. **Nmap Reference Guide**  
    [https://nmap.org/book/man.html](https://nmap.org/book/man.html)
    
3. **Nmap Network Scanning – Official Guide**  
    [https://nmap.org/book/](https://nmap.org/book/)
    
4. **Nmap Options Summary**  
    [https://nmap.org/book/man-briefoptions.html](https://nmap.org/book/man-briefoptions.html)
    
5. **Host Discovery**  
    [https://nmap.org/book/man-host-discovery.html](https://nmap.org/book/man-host-discovery.html)
    
6. **Port Scanning Techniques**  
    [https://nmap.org/book/man-port-scanning-techniques.html](https://nmap.org/book/man-port-scanning-techniques.html)
    
7. **Service and Version Detection**  
    [https://nmap.org/book/man-version-detection.html](https://nmap.org/book/man-version-detection.html)
    
8. **Operating System Detection**  
    [https://nmap.org/book/man-os-detection.html](https://nmap.org/book/man-os-detection.html)
    
9. **Nmap Scripting Engine**  
    [https://nmap.org/book/nse.html](https://nmap.org/book/nse.html)
    
10. **Nmap Output Formats**  
    [https://nmap.org/book/man-output.html](https://nmap.org/book/man-output.html)
    
11. **Nmap Download and Installation**  
    [https://nmap.org/download.html](https://nmap.org/download.html)
    
12. **Nmap Source Code**  
    [https://github.com/nmap/nmap](https://github.com/nmap/nmap)
    

---

## 26. Conclusion

Nmap is an important network discovery and security auditing tool. It helps security professionals identify active hosts, discover exposed ports, recognize network services, estimate operating systems and gather information about network infrastructure.

Its scanning capabilities and scripting engine make it useful in network administration, vulnerability assessment, penetration testing and security operations.

However, Nmap results must be interpreted carefully. An open port is not automatically a vulnerability, and a detected service version does not independently prove that a system is exploitable.

Professional use requires authorized scanning, careful scope management, technical validation, secure evidence handling and clear reporting.