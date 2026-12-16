## 1. Introduction

A Security Operations Center (SOC) provides centralized capabilities for monitoring, detecting, investigating, and responding to security-related activities across computer systems and networks. It collects security events from different sources, analyzes the information, and presents relevant activity to security personnel for investigation.

This project involved implementing a small SOC environment using open-source security and monitoring technologies. The environment consisted of a central SOC server, a separate application server hosting the ArtVibe demonstration application, and a Kali Linux workstation used for administration and security testing.

The implementation combined Security Information and Event Management (SIEM), endpoint monitoring, network intrusion detection, file integrity monitoring, Linux auditing, antivirus scanning, firewall protection, and centralized log management. Wazuh was used for endpoint security monitoring and event analysis, while Grafana, Loki, and Grafana Alloy provided log collection, storage, querying, and visualization.

The application server was also configured with security controls to reduce unnecessary network exposure and improve the protection of administrative access and application services.

## 2. Project Objectives

The primary objectives of the project were:

- To establish a centralized Security Operations Center using open-source security technologies.
    
- To monitor endpoint activity, authentication events, file changes, and network traffic.
    
- To deploy Wazuh for SIEM capabilities, endpoint monitoring, file integrity monitoring, and vulnerability information.
    
- To implement Suricata for network intrusion detection and structured network-event collection.
    
- To configure Grafana Alloy and Loki for centralized log collection and storage.
    
- To develop Grafana dashboards for security-event visualization and investigation.
    
- To strengthen the application server through firewall rules, SSH access restrictions, and network isolation.
    
- To use security auditing and compliance-assessment tools to identify configuration weaknesses.
    
- To integrate antivirus scanning, Linux auditing, and suspicious-activity detection into the monitoring environment.
    
- To provide a centralized view of relevant security events for investigation and operational monitoring.
    

## 3. Implementation Environment

The SOC environment consisted of three primary systems with separate responsibilities.

### 3.1 SOC Server

The SOC server acted as the central security monitoring and log-management system.

|Property|Recorded details|
|---|---|
|Hostname|`soc`|
|Operating system|Ubuntu 24.04.5 LTS|
|Previously recorded IP|`10.10.5.47`|
|Role|Central SOC and monitoring server|
|SIEM|Wazuh Manager|
|Log storage|Loki|
|Visualization|Grafana|
|Log collection|Grafana Alloy|
|Time zone|Asia/Kathmandu|
|Grafana URL|`http://10.10.5.47:3000`|
|Wazuh Dashboard URL|`https://10.10.5.47:5601`|
|Loki local endpoint|`127.0.0.1:3100`|

The SOC server hosted the central monitoring components. Wazuh Manager received endpoint information from the registered Wazuh Agent, while Loki stored log streams forwarded through the Alloy collection pipeline. Grafana provided the interface for querying and visualizing the collected information.

The listed addresses and service states represent previously recorded project information and should be rechecked before being treated as current operational values.
**![](../../Attachments/Security_Operations_Center_SOC_Implementation_Server_Hardening_and_Centralized_Security_Monitoring-01-embedded.png)**
**Figure 1 – SOC Server Operating System and System Information**

### 3.2 Portfolio Server

The portfolio server hosted the ArtVibe demonstration application and ran endpoint and network security components.

|Property|Recorded details|
|---|---|
|Hostname|`portfolio-server`|
|Network interface|`ens33`|
|Previously recorded network|`10.10.131.0/24`|
|Application|ArtVibe demonstration application|
|Frontend|Apache|
|Backend|Node.js|
|Wazuh Agent ID|`005`|
|Wazuh Agent name|`portfolio-server`|
|Endpoint monitoring|Wazuh Agent|
|Network monitoring|Suricata|
|Log collection|Grafana Alloy|
|Firewall|UFW|
|Additional security tools|Fail2ban, CrowdSec and ClamAV|

The project documentation contains different historical IP and operating-system values for this server. The quick evidence guide records a latest IP of `10.10.131.164`, while the technical project notes record `10.10.131.122` and Ubuntu 26.04.1 LTS. These values should not be combined into a single confirmed configuration without checking the server directly.

The portfolio server was responsible for generating application, authentication, network, and endpoint security events that could be collected and forwarded to the central monitoring environment.
**![](../../Attachments/Security_Operations_Center_SOC_Implementation_Server_Hardening_and_Centralized_Security_Monitoring-02-embedded.png)**
**Figure 2 – Portfolio Server and ArtVibe Application Environment**

### 3.3 Kali Linux Workstation

The Kali Linux workstation was used for remote administration, application access, and security testing.

|Property|Recorded details|
|---|---|
|Operating system|Kali Linux|
|Recorded hostname|`cadetX`|
|Previously recorded IP|`10.10.131.78`|
|Role|Administration and security testing workstation|
|Application URL|`http://artvibe.local`|

The workstation was used to connect to the portfolio server through SSH, access the ArtVibe application, perform network port checks, and validate firewall restrictions.


## 4. SOC Architecture and Log Collection

### 4.1 High-Level Architecture

The implementation separated application hosting from centralized security monitoring. The portfolio server generated endpoint and application telemetry, while the SOC server provided centralized analysis, storage, and visualization.

The principal communication and monitoring relationships were:

- Kali Linux connected to the portfolio server for administration and testing.
    
- The Wazuh Agent on the portfolio server communicated with Wazuh Manager on the SOC server.
    
- Grafana Alloy collected selected log files from the portfolio server.
    
- Alloy forwarded the selected logs through an SSH tunnel to the Loki service on the SOC server.
    
- Grafana queried Loki to display centralized log information.
    
- Wazuh provided its own security-event and endpoint-monitoring interface.
    

The Wazuh and Alloy pipelines served different purposes. Wazuh Agent communication delivered endpoint information to Wazuh Manager, whereas Alloy collected configured log files and forwarded them to Loki.
![](Pasted%20image%2020261216-220022.png)
**Figure 4 – High-Level SOC Infrastructure and Security Monitoring Architecture**

### 4.2 Centralized Log Collection Workflow

The portfolio server generated several categories of security and application logs.

|Log source|Host|Recorded path|
|---|---|---|
|Suricata EVE JSON|Portfolio server|`/var/log/suricata/eve.json`|
|Suricata fast log|Portfolio server|`/var/log/suricata/fast.log`|
|Linux audit records|Portfolio server|`/var/log/audit/audit.log`|
|SSH and authentication|Portfolio server|`/var/log/auth.log`|
|ClamAV scan results|Portfolio server|`/var/log/clamav/scan-results.log`|
|Fail2ban|Portfolio server|`/var/log/fail2ban.log`|
|Apache application access|Portfolio server|`/var/log/apache2/artvibe-access.log`|
|Wazuh operational log|SOC server|`/var/ossec/logs/ossec.log`|
|Wazuh alert records|SOC server|`/var/ossec/logs/alerts/alerts.json`|

Grafana Alloy collected configured endpoint log sources and forwarded them to Loki. The recorded forwarding architecture used a local SSH tunnel:

|Component|Recorded endpoint|
|---|---|
|Alloy local forwarding destination|`127.0.0.1:13100`|
|Loki local service|`127.0.0.1:3100`|
|Loki push endpoint used by Alloy|`http://127.0.0.1:13100/loki/api/v1/push`|

This arrangement allowed the portfolio server to forward selected logs through the tunnel rather than relying on direct access to the SOC server's local Loki endpoint.
![](Pasted%20image%2020261216-220103.png)
**Figure 5 – Grafana Alloy Log Collection and SSH Tunnel Architecture**

### 4.3 Log Collection and Processing

The log-collection workflow consisted of the following stages:

1. Security tools and application services generated logs on the portfolio server.
    
2. Grafana Alloy monitored the configured log sources.
    
3. Alloy processed the selected records and attached relevant stream labels.
    
4. The forwarding pipeline sent the records through the SSH tunnel.
    
5. Loki received and stored the log streams.
    
6. Grafana queried Loki to display the collected information.
    
7. Security events could be reviewed through Grafana dashboards and correlated with information available in Wazuh.
    

This approach provided centralized access to selected endpoint logs without requiring every monitoring tool to use the same collection mechanism.

## 5. Security Assessment and Hardening Tools

Several tools were included to assess Linux security configurations, identify weaknesses, and improve the security posture of the application server.

### 5.1 Lynis

Lynis is a Linux security auditing tool used to inspect system configuration, permissions, services, and other security-related settings. It provides recommendations that can help administrators identify areas requiring additional hardening.

In this project, Lynis was included for server security auditing and the identification of possible configuration improvements.

The documented audit command was:

```
sudo lynis audit system
```

The actual audit date, hardening index, warnings, and recommendations must be taken from the corresponding audit output. The available project notes do not establish a complete set of Lynis findings or confirm that every recommendation was addressed.

### 5.2 OpenSCAP

OpenSCAP provides security-policy and compliance assessment capabilities using supported SCAP content. It can evaluate a system against selected security definitions and profiles.

The project included OpenSCAP as a security-policy assessment tool.

The documented command patterns were:

```
oscap --version
oscap info <SCAP-content-file>
```

A complete system assessment requires compatible SCAP content and a suitable profile. The actual content file, profile, execution result, and generated report must be recorded before making any compliance claim.

### 5.3 Wazuh Security Configuration Assessment

Wazuh Security Configuration Assessment (SCA) evaluates system configurations against policy checks and presents pass/fail results and related findings through Wazuh.

The project notes record that SCA was enabled in the Wazuh Agent configuration. However, the configured Ubuntu 22.04 policy did not match the recorded Ubuntu 26.04.1 operating-system version and was skipped.

Therefore, enabling the SCA module did not establish a completed compatible CIS assessment. A compatible policy must be selected and successfully executed before reporting SCA compliance results.

### 5.4 Comparison of Security Assessment Tools

|Tool|Primary role|Typical output|
|---|---|---|
|Lynis|Broad Linux security auditing and hardening recommendations|Audit findings and recommendations|
|OpenSCAP|Assessment against selected SCAP security content and profiles|Policy evaluation results and reports|
|Wazuh SCA|Policy-based configuration assessment integrated with Wazuh|Pass/fail checks and security findings|

These tools complement one another but are not interchangeable. A Lynis recommendation, an OpenSCAP evaluation result, and a Wazuh SCA check represent different forms of security-assessment evidence.
**![](../../Attachments/Security_Operations_Center_SOC_Implementation_Server_Hardening_and_Centralized_Security_Monitoring-03-embedded.png)**
![](Pasted%20image%2020261216-220322.png)
**Figure 6 – Linux Security Assessment and Configuration Audit Tools**

## 6. Firewall, Network Isolation, and SSH Hardening

### 6.1 UFW Firewall Configuration

Uncomplicated Firewall (UFW) was used to control inbound network access to the portfolio server.

The recorded firewall configuration was:

|Setting|Recorded value|
|---|---|
|Firewall status|Active|
|Default incoming policy|Deny|
|Default outgoing policy|Allow|
|Default routed policy|Deny|
|Logging|Low|

The documented inbound access rules were:

|Source|Destination port|Protocol|Action|
|---|---|---|---|
|Kali workstation (`10.10.131.78`)|22|TCP|Allow|
|Lab network (`10.10.131.0/24`)|80|TCP|Allow|
|Other inbound traffic|Other ports|Any|Deny by default|

This configuration restricted SSH administration to the designated Kali workstation and allowed HTTP access from the lab network.

The following commands were documented for checking the firewall:

```
sudo ufw status verbose
sudo ufw status numbered
```

The main configuration directory was:

```
/etc/ufw/
```

The recorded project results identified the firewall as active, with a default-deny inbound policy and the specified access restrictions.

### 6.2 Network Isolation of the Application Backend

The ArtVibe backend was configured to listen on:

```
127.0.0.1:5000
```

Binding the backend to the loopback interface restricted direct network access to the service. The Apache frontend could communicate with the backend locally, while external systems were prevented from connecting directly to the backend listener.

A network scan was performed from the Kali workstation using:

```
sudo nmap -Pn -sT --reason \
  -p 22,80,5000,1514,1515,1517,3000,5601 \
  10.10.131.122
```

The recorded results showed SSH and HTTP accessible from the testing workstation, while the backend and management ports were not exposed to that workstation.

This result describes the observed network exposure from the specified testing source. It does not establish that outbound communication from the portfolio server to the SOC server was blocked.
### 6.3 SSH Security

SSH was used for remote administration of the portfolio server over TCP port 22. UFW source restrictions were recorded as allowing SSH access from the designated Kali workstation.

Firewall restrictions and SSH daemon hardening are separate security controls. The project documentation identified the following effective SSH settings as items to inspect:

- Root login policy.
    
- Password authentication policy.
    
- Public-key authentication configuration.
    
- Authentication retry limits.
    
- Allowed users or groups, if configured.
    
- SSH configuration syntax and effective settings.
    

The documented checks were:

```
sudo sshd -T
sudo sshd -t
```

The primary configuration locations were:

```
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d/
```

Specific SSH daemon settings should only be reported as implemented after checking the effective configuration.

### 6.4 Fail2ban and CrowdSec

Fail2ban and CrowdSec were included as complementary suspicious-activity detection and response tools.

Fail2ban monitors configured logs or journals for repeated authentication failures and can apply firewall bans to source IP addresses. CrowdSec analyzes events through parsers and scenarios and can generate decisions that are enforced through a configured bouncer.

These tools operate differently from UFW and SSH daemon hardening:

|Control|Main function|
|---|---|
|UFW|Enforces network access rules based on configured sources, ports, and protocols.|
|Fail2ban|Detects repeated failures in monitored logs and can apply temporary bans.|
|CrowdSec|Analyzes suspicious activity and generates decisions that can be enforced through a bouncer.|
|SSH hardening|Reduces risk through the SSH service configuration and authentication methods.|

The project notes record an earlier verified Fail2ban test on the SOC server. They do not establish identical jail settings or a completed ban test on the portfolio server. CrowdSec was recorded as installed on the portfolio server, but its detection and response behavior still requires validation.
![](Pasted%20image%2020261216-220311.png)
**Figure 9 – SSH Access Restrictions, Fail2ban and CrowdSec Security Controls**

## 7. Wazuh SIEM and Endpoint Monitoring

### 7.1 Overview

Wazuh was used as the central SIEM and endpoint-monitoring platform. It provided capabilities for collecting endpoint information, monitoring file changes, reviewing security events, and accessing vulnerability inventory information.

The Wazuh Manager was hosted on the SOC server, while the Wazuh Agent was installed on the portfolio server.

### 7.2 Wazuh Agent Registration

The recorded agent information was:

|Property|Value|
|---|---|
|Agent name|`portfolio-server`|
|Agent ID|`005`|
|Manager|SOC server|
|Recorded status|Active|

The evidence guide notes that the agent's status must be checked again because historical checks showed both Active and Disconnected states. The recorded Active status should therefore not be treated as a guarantee of its current connectivity.

### 7.3 Wazuh Configuration and Log Locations

Important Wazuh paths included:

|Path|Purpose|
|---|---|
|`/var/ossec/etc/ossec.conf`|Agent or manager configuration, depending on the host|
|`/var/ossec/logs/ossec.log`|Wazuh operational log|
|`/var/ossec/logs/alerts/alerts.json`|Generated security alerts|
|`/var/ossec/logs/archives/archives.json`|Archived events, if archive collection is enabled|

The manager's alert records provided information that could be reviewed during security-event investigation.

### 7.4 File Integrity Monitoring

Wazuh File Integrity Monitoring (FIM) monitors selected files and directories for changes. It can identify events such as file creation, modification, and deletion.

The project notes record controlled tests in which Wazuh detected file creation and deletion on the portfolio server.

The recorded test alerts were:

|Rule ID|Description|Agent|
|---|---|---|
|554|File added to the system|`portfolio-server`|
|553|File deleted|`portfolio-server`|

These tests demonstrated that Wazuh detected the controlled file creation and deletion activities.
**![](../../Attachments/Security_Operations_Center_SOC_Implementation_Server_Hardening_and_Centralized_Security_Monitoring-04-embedded.png)**
**Figure 10 – Wazuh File Integrity Monitoring Events**

### 7.5 Vulnerability Detection

Wazuh Vulnerability Detection was enabled, and vulnerability inventory information was available for the portfolio server.

The project notes recorded 913 inventory records or hits at the time of inspection. This value should not be described as 913 unique vulnerabilities without confirming the meaning of the displayed dashboard count.

The vulnerability inventory provided additional information for reviewing the software and package security posture of the monitored endpoint.
**![](../../Attachments/Security_Operations_Center_SOC_Implementation_Server_Hardening_and_Centralized_Security_Monitoring-05-embedded.png)**
**Figure 11 – Wazuh Vulnerability Inventory and Security Monitoring Dashboard**

### 7.6 Threat Hunting and Security Event Investigation

Wazuh provided security-event and Threat Hunting views for investigating endpoint activity. The project dashboard evidence included event exploration for the portfolio server and views related to file integrity and vulnerability information.

Threat Hunting supported the review of recorded events using fields such as timestamps, agent names, rule descriptions, and severity information.

The usefulness of these views depended on the availability of actual event records and the selected time range.
**![](../../Attachments/Security_Operations_Center_SOC_Implementation_Server_Hardening_and_Centralized_Security_Monitoring-06-embedded.png)**
**Figure 12 – Wazuh Threat Hunting and Endpoint Security Events**

## 8. Suricata Network Intrusion Detection

### 8.1 Overview

Suricata was included as the network intrusion detection component of the SOC environment. It monitors network traffic and generates structured events that can be used to investigate network activity and potential security threats.

Relevant event information can include:

- Source and destination IP addresses.
    
- Source and destination ports.
    
- Network protocols and flow information.
    
- DNS, HTTP, and TLS activity.
    
- Intrusion detection alerts and signatures.
    
- Network traffic patterns.
    

Suricata generated structured event information on the portfolio server for use in the monitoring pipeline.

### 8.2 Configuration and Log Files

The main Suricata configuration file was:

```
/etc/suricata/suricata.yaml
```

The principal log files were:

```
/var/log/suricata/eve.json
/var/log/suricata/fast.log
```

The EVE JSON file provided structured network-event information and was used as a source for the Alloy and Loki pipeline. The fast log provided human-readable alert entries.

The presence of network events does not automatically mean that an intrusion was detected. An alert should only be reported when the corresponding event type or signature is visible in the actual output.

### 8.3 GeoIP Enrichment

The project included a GeoIP enrichment pipeline using the DB-IP City Lite database.

The recorded database path was:

```
/var/lib/GeoIP/dbip-city-lite.mmdb
```

Grafana Alloy was configured to access the GeoIP database and enrich eligible public-IP events with available location metadata.

Private and multicast IP addresses should not be assigned fabricated geographic information.

The recorded implementation progress included:

- Suricata service and EVE event generation verified.
    
- Alloy configuration validation passed.
    
- Alloy access to the GeoIP database verified.
    
- Suricata event ingestion into Loki verified.
    

The remaining validation was to confirm that a captured public-IP event appeared in Loki with the expected GeoIP fields and that the corresponding Grafana visualization displayed the enriched information.
![](Pasted%20image%2020261216-220619.png)
**Figure 13 – Suricata Network Events and Intrusion Detection Logs**

## 9. Grafana Alloy and Loki Centralized Logging

### 9.1 Grafana Alloy

Grafana Alloy was used to collect, process, and forward selected security and application logs from the portfolio server.

Its configuration file was:

```
/etc/alloy/config.alloy
```

The documented administration and validation commands included:

```
sudo alloy validate /etc/alloy/config.alloy
sudo systemctl is-active alloy
sudo journalctl -u alloy
```

The project notes record that Alloy configuration validation passed and that the configured pipeline could access the GeoIP database.

### 9.2 SSH Tunnel for Log Forwarding

The portfolio server used an SSH tunnel to reach the SOC server's local Loki endpoint.

The recorded local forwarding address was:

```
127.0.0.1:13100
```

The remote Loki endpoint was:

```
127.0.0.1:3100
```

The Alloy push endpoint was:

```
http://127.0.0.1:13100/loki/api/v1/push
```

The tunnel was tested and returned a Loki readiness response. The project documentation also records that Suricata events reached Loki.

Automatic restart and boot persistence of the tunnel remained items requiring confirmation.

### 9.3 Loki Log Storage

Loki was hosted on the SOC server and provided centralized storage and querying for the forwarded log streams.

The recorded local endpoint was:

```
127.0.0.1:3100
```

The readiness endpoint was checked using:

```
curl -sS http://127.0.0.1:3100/ready
```

The available label names could be inspected using:

```
curl -sS http://127.0.0.1:3100/loki/api/v1/labels
```

The recorded project results state that the Loki readiness check returned ready and that Suricata event ingestion into Loki was verified.

### 9.4 Grafana Log Querying

Grafana provided the interface for querying the logs stored in Loki.

The documented query for the portfolio server was:

```
{server="portfolio-server"}
```

The query could be used in Grafana Explore with a recent time range to review forwarded endpoint log records.

The log stream labels and selected time range were important when investigating events. An empty result should not be treated as proof that the source service was inactive; it may also indicate that no matching records were ingested during the selected period.

**Figure 14 – Grafana Explore and Centralized Portfolio Server Logs**

## 10. Grafana Security Dashboards

### 10.1 Dashboard Overview

Grafana was used to visualize centralized logs and monitoring information. It connected to Loki as a data source and provided dashboards for reviewing endpoint and network activity.

The documented Grafana address was:

```
http://10.10.5.47:3000
```

The recorded dashboard navigation was:

`Dashboards → SOC Server Monitoring → Portfolio Server - CrowdSec Security Monitoring`

The dashboard was intended to provide a centralized view of selected portfolio-server security information.

### 10.2 Suricata Network Monitoring

The network monitoring goals included displaying:

- Source and destination IP addresses and ports.
    
- Protocol and flow activity.
    
- Alert signatures and event counts.
    
- GeoIP fields for eligible public IP addresses.
    

These fields could support the investigation of network events and provide context about the observed traffic.

### 10.3 Portfolio Server Monitoring

The portfolio monitoring dashboard was intended to provide visibility into:

- Apache access and error logs.
    
- ArtVibe backend activity.
    
- Fail2ban and CrowdSec events.
    
- ClamAV scan results.
    
- Selected server security events.
    

### 10.4 Authentication and Access Monitoring

Authentication monitoring focused on SSH failures, successful logins, Fail2ban bans and unbans, and relevant auditd authentication or privilege-related events.

The dashboard's displayed data should be checked against the selected time range and actual query results before drawing conclusions about the activity.

### 10.5 Time Zone

The SOC server was recorded as using the `Asia/Kathmandu` time zone. Dashboard timestamps should be checked to ensure that the displayed event times are consistent with Nepal local time.

**Figure 15 – Grafana SOC Server Monitoring Dashboard**

## 11. Additional Endpoint Security Components

### 11.1 ClamAV Antivirus

ClamAV was included as the antivirus and malware-scanning component of the environment. It scans files against known malware signatures and can generate scan results for review.

The documented service names included:

```
clamav-daemon
clamav-freshclam
```

The configuration directory was:

```
/etc/clamav/
```

The common log directory was:

```
/var/log/clamav/
```

The project documentation identified a harmless EICAR test as a planned validation activity. The test was intended to verify detection, log generation, and forwarding without using real malware.

A completed EICAR detection test should only be reported after the actual test result and corresponding log records are available. The engine version alone does not establish that the signature database is current.

### 11.2 Linux Audit Framework

The Linux Audit Framework (`auditd`) was included to collect security-relevant Linux activity.

Depending on the configured rules, audit records can provide information about authentication, sessions, privilege-related activity, system identity changes, and selected kernel or file operations.

The principal configuration and log locations were:

```
/etc/audit/auditd.conf
/etc/audit/rules.d/
/etc/audit/audit.rules
/var/log/audit/audit.log
```

The documented checks included:

```
sudo systemctl status auditd --no-pager
sudo auditctl -l
```

The project focused on useful security events rather than unnecessary raw file-activity noise. Alloy could collect audit logs when the relevant source and processing pipeline were enabled.

### 11.3 CrowdSec

CrowdSec was included on the portfolio server as a suspicious-activity detection component. It analyzes security events using parsers and scenarios and can generate decisions for enforcement through a configured bouncer.

The documented commands for inspecting its state included:

```
sudo systemctl status crowdsec --no-pager
sudo cscli version
sudo cscli decisions list
sudo cscli collections list
sudo cscli scenarios list
```

The project documentation records CrowdSec as installed. Detection, response, and forwarding of relevant events still require validation through safe test activity.

**Figure 16 – Endpoint Antivirus, Linux Audit and Additional Security Controls**

## 12. ArtVibe Application Security and Monitoring

### 12.1 Application Architecture

The portfolio server hosted the ArtVibe demonstration application using Apache as the frontend web server and Node.js as the backend runtime.

The documented application structure was:

|Component|Recorded details|
|---|---|
|Frontend|Apache|
|Frontend directory|`/var/www/artvibe`|
|Apache configuration|`/etc/apache2/`|
|Backend|Node.js|
|Backend directory|`/opt/artvibe/server`|
|Backend service|`artvibe-backend.service`|
|Backend listener|`127.0.0.1:5000`|

The backend was configured to listen on the loopback interface, reducing direct network exposure. Apache provided the frontend web service.

### 12.2 Application Log Monitoring

The documented Apache log paths included:

```
/var/log/apache2/access.log
/var/log/apache2/error.log
```

The backend service logs could be reviewed using:

```
sudo journalctl -u artvibe-backend.service
sudo journalctl -u artvibe-backend.service -f
```

The project also identified an ArtVibe-specific Apache access-log path:

```
/var/log/apache2/artvibe-access.log
```

The exact active virtual-host log configuration should be checked when documenting application-specific log sources.

Monitoring these records provided a way to review application access, errors, and backend service activity alongside other endpoint security information.

**Figure 17 – ArtVibe Application Server and Backend Service Monitoring**

## 13. Network Ports and Exposure

The project documentation recorded the following service listeners and intended exposure. These values should be rechecked using the current listening-port output before being treated as a live port inventory.

|Address or port|Service|Intended exposure|
|---|---|---|
|TCP/22|SSH|Allowed from the designated Kali source IP|
|TCP/80|Apache|Allowed from the lab subnet|
|`127.0.0.1:5000`|ArtVibe backend|Localhost only|
|`127.0.0.1:12345`|Alloy|Localhost only|
|`127.0.0.1:13100`|Loki SSH tunnel|Localhost only|
|`127.0.0.1:6060`|CrowdSec API|Localhost only, as recorded|
|`127.0.0.1:8080`|CrowdSec API/bouncer-related listener|Localhost only, as recorded|

The portfolio server's Wazuh and dashboard-related ports were recorded as not exposed to the Kali workstation during the documented port scan. This does not mean that outbound connections from the portfolio server to the SOC server were blocked.

The Wazuh Manager ports previously identified were TCP 1514 and 1515. Port 1517 was not confirmed as listening and should not be reported as operational without fresh evidence.

## 14. Implementation Results

The project documentation recorded the following work as completed or verified at the time of the respective checks.

|Implementation area|Recorded result|
|---|---|
|Separate application server|Completed|
|ArtVibe frontend hosting|Verified|
|ArtVibe backend service|Active|
|Backend restricted to localhost|Verified|
|Wazuh Agent registration|Active, ID 005|
|Wazuh FIM file creation test|Detected|
|Wazuh FIM file deletion test|Detected|
|Wazuh vulnerability inventory|Available|
|Suricata service and EVE collection|Verified|
|Alloy configuration validation|Passed|
|Alloy access to GeoIP database|Verified|
|Alloy-to-Loki SSH tunnel|Working during test|
|Loki readiness check|Returned ready|
|Suricata event ingestion into Loki|Verified|
|UFW firewall|Active|
|Default inbound firewall policy|Deny|
|SSH restricted to Kali source IP|Verified|
|HTTP restricted to lab subnet|Verified|
|Backend external access|Blocked in recorded scan|
|Application response after updates|HTTP 200|
|Failed systemd unit check after updates|Zero failed units, as recorded|

These results describe the recorded implementation and tests. They should not be interpreted as proof that every service remains active or that every security control has passed a current validation.

## 15. Challenges and Remaining Validation

Several implementation areas required additional verification before they could be considered fully validated.

### 15.1 Wazuh Agent Connectivity

Historical checks showed different Wazuh Agent states for agent ID `005`. The agent was reported as Active in one check and Disconnected in another. Its current status should be confirmed before reporting continuous connectivity.

### 15.2 Wazuh SCA Policy Compatibility

The configured Ubuntu 22.04 SCA policy did not match the recorded Ubuntu 26.04.1 operating-system version and was skipped. A compatible policy must be selected and successfully executed before reporting a completed SCA assessment.

### 15.3 Lynis and OpenSCAP Results

The available project notes do not contain detailed Lynis findings or a completed OpenSCAP compliance result. Actual audit output, selected SCAP content, profile, and evaluation reports are required before reporting assessment outcomes.

### 15.4 SSH Daemon Hardening

The firewall-based SSH source restriction was recorded as verified. However, individual SSH daemon settings such as root login and password authentication must be checked through the effective SSH configuration before being reported as hardened.

### 15.5 Fail2ban and CrowdSec Validation

The project notes contain an earlier Fail2ban test on the SOC server, but equivalent behavior on the portfolio server must be checked independently. CrowdSec detection and response also require safe validation.

### 15.6 ClamAV Signature and Detection Validation

ClamAV installation or engine version information alone does not prove that the signature database is current. The planned harmless EICAR test and its corresponding logs are required to establish detection behavior.

### 15.7 GeoIP Visualization

Alloy access to the GeoIP database was verified, but the final public-IP enrichment and Grafana visualization still required confirmation.

### 15.8 SSH Tunnel Persistence

The Alloy-to-Loki SSH tunnel worked during the recorded test. Automatic restart and persistence after reboot remained to be confirmed.

### 15.9 Dashboard Data Validation

Grafana dashboards should be checked to ensure that the selected time range contains actual query results for Suricata, application, authentication, Fail2ban, CrowdSec, and ClamAV logs.

These remaining tasks are important because a tool being installed is not the same as it being configured, running, receiving data, or successfully tested.

## 16. Security Considerations

The implementation involved multiple security-sensitive components and internal network services. The following considerations were relevant to the environment:

- Administrative access should remain restricted to authorized systems and users.
    
- Firewall rules should follow the principle of allowing only required inbound connections.
    
- Application backend services should not be exposed directly when local communication is sufficient.
    
- SSH configuration should be reviewed independently of firewall restrictions.
    
- Security logs should be protected from unauthorized access and unnecessary modification.
    
- Log-forwarding tunnels and monitoring services should be checked for restart and persistence behavior.
    
- Credentials, tokens, private keys, and passwords should not be included in technical documentation or screenshots.
    
- Security alerts should be interpreted using actual event records rather than assumptions based on tool availability.
    
- Private and multicast IP addresses should not receive fabricated GeoIP information.
    
- Security assessment results should be documented according to the actual reports generated.
    

## 17. Conclusion

The project established a small SOC environment combining centralized security monitoring, endpoint protection, network intrusion detection, server hardening, and centralized log management.

Wazuh provided SIEM and endpoint-monitoring capabilities, including recorded file integrity monitoring tests and vulnerability inventory information. Suricata generated structured network events, while Grafana Alloy collected selected endpoint logs and forwarded them through an SSH tunnel to Loki. Grafana provided the interface for querying and visualizing the collected information.

The portfolio server was configured to host the ArtVibe application with the backend restricted to the local interface. UFW firewall rules were recorded as active, with inbound access restricted to the designated administration workstation and lab network. Additional controls included Fail2ban, CrowdSec, ClamAV, and auditd.

The project also incorporated Lynis, OpenSCAP, and Wazuh SCA as security-assessment technologies. Some assessment and validation activities remained incomplete, including compatible Wazuh SCA policy execution, detailed Lynis and OpenSCAP results, endpoint-specific Fail2ban and CrowdSec testing, ClamAV detection validation, GeoIP visualization, and SSH tunnel persistence.

Overall, the implementation demonstrated how open-source technologies can be combined to build a centralized monitoring environment while improving the visibility and security posture of a separate application server. The distinction between implemented controls, recorded test results, and outstanding validation remains essential for accurately assessing the project's effectiveness.

## 18. References

1. Wazuh Documentation. [https://documentation.wazuh.com/](https://documentation.wazuh.com/)
    
2. Suricata Documentation. [https://docs.suricata.io/](https://docs.suricata.io/)
    
3. Grafana Documentation. [https://grafana.com/docs/grafana/latest/](https://grafana.com/docs/grafana/latest/)
    
4. Grafana Loki Documentation. [https://grafana.com/docs/loki/latest/](https://grafana.com/docs/loki/latest/)
    
5. Grafana Alloy Documentation. [https://grafana.com/docs/alloy/latest/](https://grafana.com/docs/alloy/latest/)
    
6. UFW Documentation. [https://help.ubuntu.com/community/UFW](https://help.ubuntu.com/community/UFW)
    
7. Lynis Documentation. [https://cisofy.com/documentation/lynis/](https://cisofy.com/documentation/lynis/)
    
8. OpenSCAP Documentation. [https://www.open-scap.org/](https://www.open-scap.org/)
    
9. Fail2ban Documentation. [https://github.com/fail2ban/fail2ban](https://github.com/fail2ban/fail2ban)
    
10. CrowdSec Documentation. [https://docs.crowdsec.net/](https://docs.crowdsec.net/)
    
11. ClamAV Documentation. [https://docs.clamav.net/](https://docs.clamav.net/)
    
12. Linux Audit Documentation. [https://github.com/linux-audit/audit-userspace](https://github.com/linux-audit/audit-userspace)
    
13. Nmap Reference Guide. [https://nmap.org/book/man.html](https://nmap.org/book/man.html)