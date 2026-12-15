# Elastic Security – Security Analytics and Threat Detection

## 1. Introduction

### What is Elastic Security?

Elastic Security is a security analytics solution built on the Elastic Stack.

It provides capabilities for security monitoring, threat detection, investigation and endpoint security.

It helps security teams collect and analyze data from endpoints, servers, applications and network sources.

Official website: [https://www.elastic.co/security](https://www.elastic.co/security)

### Why is Elastic Security used?

Organizations need centralized visibility into security events across their infrastructure.

Elastic Security helps teams:

- Collect and search security data.
    
- Detect suspicious activity.
    
- Investigate security alerts.
    
- Monitor endpoint activity.
    
- Analyze network and application logs.
    
- Perform threat hunting.
    
- Build security dashboards.
    
- Correlate events from different sources.
    

---

## 2. Elastic Stack Architecture

Elastic Security uses components from the Elastic Stack.

```
Data Sources
     |
     v
Elastic Agent / Integrations
     |
     v
Logstash / Ingestion Pipelines
     |
     v
Elasticsearch
     |
     v
Kibana
     |
     v
Elastic Security
     |
     v
Detection and Investigation
```

Not every deployment requires every component. Elastic Agent, integrations, Logstash and other ingestion options are selected according to the environment.

### Elasticsearch

Elasticsearch is a distributed search and analytics engine that stores and searches indexed data.

### Kibana

Kibana provides the user interface for searching, visualizing and managing Elasticsearch data.

Elastic Security is accessed through Kibana.

### Elastic Agent

Elastic Agent collects and forwards telemetry from endpoints and other supported sources.

### Logstash

Logstash is a data processing pipeline that can collect, transform and forward data.

### Integrations

Integrations provide predefined ways to collect data from supported technologies and services.

---

## 3. Main Elastic Security Capabilities

### Security Analytics

Elastic Security analyzes collected data to identify suspicious activity.

### Detection Rules

Detection rules evaluate events and generate alerts when configured conditions are met.

### Endpoint Security

Elastic Defend provides endpoint security capabilities, subject to deployment and licensing requirements.

### Threat Hunting

Analysts can search collected data to investigate suspicious activity that may not have generated an alert.

### Timeline Investigation

The investigation interface helps analysts examine related events and understand activity over time.

### Dashboards

Dashboards provide visual representations of security events, alerts and endpoint information.

### Cases

Case management capabilities help organize investigation details and track security issues.

---

## 4. Installation and Deployment

Elastic provides official installation methods for different operating systems and deployment models.

Official documentation:

[https://www.elastic.co/guide/index.html](https://www.elastic.co/guide/index.html)

Deployment options include:

- Self-managed Elastic Stack.
    
- Elastic Cloud.
    
- Supported container deployments.
    
- Other supported installation methods.
    

For a self-managed deployment, plan the following:

- Elasticsearch nodes.
    
- Kibana access.
    
- Data storage.
    
- Network access.
    
- Authentication and authorization.
    
- Data ingestion.
    
- Backup and recovery.
    

Follow the official documentation for the selected Elastic version. Do not mix configuration instructions from different major versions.

---

## 5. Data Collection

Elastic Security relies on useful and correctly collected data.

Common data sources include:

- Linux system logs.
    
- Windows Event Logs.
    
- Authentication logs.
    
- Web server logs.
    
- Firewall logs.
    
- Network monitoring events.
    
- Endpoint telemetry.
    
- Cloud security events.
    

### Elastic Agent

Elastic Agent can collect endpoint data and send it to Elasticsearch directly or through Fleet-managed infrastructure.

### Integrations

Integrations simplify the collection of supported data sources by providing predefined configurations, data streams and dashboards.

After configuring an integration, verify that the expected data is arriving and that fields are being parsed correctly.

---

## 6. Searching Data with KQL

Kibana Query Language (KQL) is used in Kibana to filter and search data.

### Search by host

```
host.name: "server01"
```

Filters events associated with the specified host name.

### Search failed authentication events

```
event.category: authentication and event.outcome: failure
```

Searches for authentication events marked as failures, where these fields exist in the indexed data.

### Search by source IP

```
source.ip: "192.0.2.10"
```

Filters records with the specified example source address.

### Search by event type

```
event.category: network
```

Filters events categorized as network events.

### Important note

KQL filters documents; it is not a general-purpose aggregation or transformation language.

Available fields depend on the data source, integration and index mapping. Inspect actual event fields before relying on a query.

---

## 7. Detection Rules

Detection rules identify activity that may indicate a security threat.

Elastic supports different rule types, including:

- Custom query rules.
    
- Threshold rules.
    
- Event correlation rules.
    
- Indicator match rules.
    
- Other supported detection types.
    

### Example detection concept

A security team may create a rule to identify repeated failed authentication attempts from one source.

The rule should define:

- Relevant data source.
    
- Event conditions.
    
- Time range.
    
- Threshold.
    
- Severity.
    
- Risk score.
    
- Investigation guidance.
    

Detection rules should be tested and tuned to avoid excessive false positives.

---

## 8. Alert Investigation

When a detection rule matches, Elastic Security can generate an alert.

An analyst can investigate:

1. Open the Alerts view.
    
2. Select an alert.
    
3. Review the detection rule.
    
4. Identify the affected host or user.
    
5. Inspect related events.
    
6. Review the event timeline.
    
7. Search for additional activity.
    
8. Determine whether the behavior is expected.
    
9. Document the investigation.
    
10. Escalate or close the alert according to policy.
    

### Important alert information

- Alert name.
    
- Severity.
    
- Risk score.
    
- Timestamp.
    
- Host information.
    
- User information.
    
- Source and destination details.
    
- Detection rule.
    
- Related events.
    

An alert indicates that a detection condition was met. It does not automatically confirm a security incident.

---

## 9. Elastic Security in a SOC

A typical workflow is:

```
Endpoints and Log Sources
          |
          v
     Data Collection
          |
          v
    Elasticsearch
          |
          v
   Elastic Security
          |
          v
    Detection Rules
          |
          v
        Alerts
          |
          v
     SOC Analyst
          |
          v
 Investigation and Response
```

Elastic Security can support:

- Endpoint monitoring.
    
- Log analysis.
    
- Threat detection.
    
- Security alert investigation.
    
- Threat hunting.
    
- Incident documentation.
    

---

## 10. Elastic Security and Other Elastic Components

|Component|Main Purpose|
|---|---|
|Elasticsearch|Stores and searches indexed data.|
|Kibana|Provides the user interface and visualization.|
|Elastic Agent|Collects endpoint and integration data.|
|Fleet|Centrally manages enrolled Elastic Agents.|
|Logstash|Processes and forwards data.|
|Elastic Security|Provides security analytics and investigation capabilities.|

These components work together, but they are not interchangeable.

For example, Fleet manages agents; it is not itself a SIEM detection engine.

---

## 11. Advantages and Limitations

### Advantages

- Integrates with the Elastic Stack.
    
- Supports centralized log analysis.
    
- Provides security detection and investigation capabilities.
    
- Supports multiple data sources.
    
- Provides search and visualization.
    
- Supports endpoint monitoring.
    
- Offers threat-hunting workflows.
    
- Can scale across distributed environments.
    

### Limitations

- Requires careful data and index management.
    
- Storage requirements can grow rapidly.
    
- Detection rules require tuning.
    
- Some capabilities depend on subscription and licensing.
    
- Incorrect field mappings can affect searches.
    
- Large environments require infrastructure planning.
    
- Analysts need familiarity with Kibana, KQL and event investigation.
    

---

## 12. Security Best Practices

- Secure Elasticsearch and Kibana access.
    
- Use role-based access control.
    
- Protect endpoint enrollment credentials.
    
- Keep components updated.
    
- Monitor agent health.
    
- Review data ingestion and retention.
    
- Test detection rules.
    
- Tune alerts to reduce noise.
    
- Protect sensitive logs.
    
- Document investigation and response procedures.
    

---

## 13. Practical Work and Evidence

For an Elastic Security evaluation, document:

- Elastic Stack version.
    
- Deployment architecture.
    
- Elasticsearch and Kibana status.
    
- Data sources.
    
- Agent enrollment status.
    
- Enabled integrations.
    
- Sample KQL searches.
    
- Detection rules.
    
- Alert screenshots.
    
- Investigation evidence.
    
- Data retention and access settings.
    

Clearly identify which components were installed, configured and tested. Do not claim an alert was successfully detected unless there is supporting evidence.

---

## 14. Official References

1. Elastic Security: [https://www.elastic.co/security](https://www.elastic.co/security)
    
2. Elastic Documentation: [https://www.elastic.co/guide/index.html](https://www.elastic.co/guide/index.html)
    
3. Elastic Security Documentation: [https://www.elastic.co/guide/en/security/current/index.html](https://www.elastic.co/guide/en/security/current/index.html)
    
4. Elasticsearch Documentation: [https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
    
5. Kibana Documentation: [https://www.elastic.co/guide/en/kibana/current/index.html](https://www.elastic.co/guide/en/kibana/current/index.html)
    
6. Elastic Agent Documentation: [https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html)
    
7. KQL Reference: [https://www.elastic.co/guide/en/kibana/current/kuery-query.html](https://www.elastic.co/guide/en/kibana/current/kuery-query.html)
    

---

## 15. Conclusion

Elastic Security provides security analytics, detection and investigation capabilities through the Elastic Stack.

Its integration with Elasticsearch, Kibana, Elastic Agent and Fleet makes it useful for centralized monitoring and SOC operations.

Successful deployment depends on reliable data collection, appropriate detection rules, secure access and continuous investigation.