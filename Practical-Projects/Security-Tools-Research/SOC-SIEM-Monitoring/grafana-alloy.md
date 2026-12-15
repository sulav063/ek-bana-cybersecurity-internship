# Grafana Alloy – Telemetry Collection and Processing

## 1. Introduction

### What is Grafana Alloy?

Grafana Alloy is an open-source telemetry collector developed by Grafana Labs.

It collects, processes and forwards telemetry such as logs, metrics, traces and profiles to supported destinations.

Alloy is built around configurable components and pipelines that allow administrators to define how telemetry is received, transformed and delivered.

Official website: [https://grafana.com/oss/alloy/](https://grafana.com/oss/alloy/)

### Why is Grafana Alloy used?

Organizations operate multiple servers, applications and monitoring systems that generate different types of telemetry.

Alloy helps teams:

- Collect system and application logs.
    
- Collect metrics.
    
- Process and transform telemetry.
    
- Forward logs to Loki.
    
- Forward metrics to Prometheus-compatible systems.
    
- Collect supported traces.
    
- Build configurable telemetry pipelines.
    
- Centralize monitoring data collection.
    

---

## 2. Grafana Alloy and Grafana Agent

Grafana Alloy is the successor to Grafana Agent.

Grafana Agent reached end of life on November 1, 2025. New deployments should generally use Grafana Alloy rather than starting a new Grafana Agent deployment.

Alloy provides a component-based approach to telemetry collection and processing.

Official migration documentation:

[https://grafana.com/docs/alloy/latest/set-up/migrate/](https://grafana.com/docs/alloy/latest/set-up/migrate/)

---

## 3. How Grafana Alloy Works

Alloy uses components connected together to form telemetry pipelines.

A simplified log pipeline:

```
Log Files
    |
    v
Log Source Component
    |
    v
Processing Components
    |
    v
Write / Export Component
    |
    v
Loki
    |
    v
Grafana
```

### Collection

Alloy reads or receives telemetry from configured sources.

### Processing

Data can be parsed, filtered, relabeled or transformed using supported components.

### Forwarding

Alloy sends processed telemetry to configured destinations.

### Monitoring

Alloy exposes information about its own operation so administrators can monitor its health.

---

## 4. Main Components

Alloy configuration uses components with defined inputs and outputs.

### Discovery Components

These identify or discover targets and sources that should be monitored.

### Source Components

Source components collect telemetry from supported locations or services.

### Processing Components

Processing components transform or filter collected data.

Examples include:

- Parsing structured log content.
    
- Adding or modifying labels.
    
- Filtering unwanted records.
    
- Extracting useful fields.
    

### Export Components

Export components send telemetry to supported destinations.

Examples include:

- Loki.
    
- Prometheus-compatible endpoints.
    
- OpenTelemetry-compatible services.
    

The available components depend on the Alloy version and supported integrations.

---

## 5. Installation

Alloy supports installation on Linux and other supported platforms.

Official installation documentation:

[https://grafana.com/docs/alloy/latest/set-up/install/](https://grafana.com/docs/alloy/latest/set-up/install/)

For Debian-based Linux systems, follow the official package repository instructions for the selected release.

After installation, check the service:

```
sudo systemctl status alloy
```

Start Alloy:

```
sudo systemctl start alloy
```

Enable automatic startup:

```
sudo systemctl enable alloy
```

Restart Alloy after configuration changes:

```
sudo systemctl restart alloy
```

Check recent service logs:

```
sudo journalctl -u alloy -n 50 --no-pager
```

---

## 6. Configuration

Alloy uses its own configuration language, known as River syntax.

A common Linux package configuration location is:

```
/etc/alloy/config.alloy
```

The exact path can differ by installation method.

Configuration consists of components that define data sources, processing steps and destinations.

### Example: Forwarding system logs to Loki

The following example demonstrates a basic file-based log collection pipeline.

```
local.file_match "system_logs" {
  path_targets = [
    {
      __path__ = "/var/log/syslog",
      job      = "system",
    },
  ]
}

loki.source.file "system_logs" {
  targets    = local.file_match.system_logs.targets
  forward_to = [loki.write.local.receiver]
}

loki.write "local" {
  endpoint {
    url = "http://localhost:3100/loki/api/v1/push"
  }
}
```

This example:

1. Identifies the selected log file.
    
2. Assigns a `job` label.
    
3. Reads log entries from the file.
    
4. Forwards the entries to the Loki write component.
    
5. Sends them to the configured Loki endpoint.
    

The file path must exist and be readable by the Alloy service account. On some systems, authentication, TLS, permissions and additional configuration are required.

---

## 7. Configuration Validation and Service Management

Before restarting Alloy, validate the configuration using the command supported by the installed version.

Check available command-line options:

```
alloy --help
```

Check service status:

```
sudo systemctl status alloy
```

View recent logs:

```
sudo journalctl -u alloy -n 100 --no-pager
```

Follow logs continuously:

```
sudo journalctl -u alloy -f
```

A successful service start does not necessarily prove that every pipeline is forwarding data correctly. Confirm delivery at the destination.

---

## 8. Collecting Security Logs

Alloy can collect logs from supported sources for centralized security monitoring.

Examples include:

- Linux system logs.
    
- Authentication logs.
    
- Apache access logs.
    
- Apache error logs.
    
- Application logs.
    
- Suricata EVE JSON.
    
- Other supported log files and endpoints.
    

### Example: Collecting authentication logs

A Linux authentication log may contain:

- Successful logins.
    
- Failed login attempts.
    
- SSH authentication activity.
    
- Account-related events.
    

The actual source file varies by distribution and logging configuration.

For example, Debian-based systems may use:

```
/var/log/auth.log
```

Some other distributions may use different files or journald-based collection.

### Example: Collecting Suricata logs

Suricata can write structured EVE JSON events.

A collector pipeline can read the EVE JSON file and forward its contents to Loki.

This allows security teams to search and visualize network detection events through Grafana.

---

## 9. Alloy in a SOC Architecture

A simplified centralized logging architecture:

```
Linux Server
    |
    +---- System Logs
    |
    +---- Authentication Logs
    |
    +---- Suricata EVE Logs
    |
    v
Grafana Alloy
    |
    v
Telemetry Processing
    |
    v
Loki
    |
    v
Grafana Dashboards
```

Alloy handles telemetry collection and forwarding.

Loki stores and queries the logs.

Grafana provides dashboards and visualization.

These are separate responsibilities within the monitoring pipeline.

### Alloy and Wazuh

Alloy and Wazuh Agent can collect overlapping categories of endpoint information, but they serve different architectures and workflows.

For example:

- Wazuh Agent sends supported security telemetry to the Wazuh Manager.
    
- Alloy can separately forward selected log streams to Loki.
    
- Grafana can visualize logs stored in Loki.
    

Do not assume that installing one automatically configures the other.

---

## 10. Troubleshooting

### Check service status

```
sudo systemctl status alloy
```

### Inspect logs

```
sudo journalctl -u alloy -n 100 --no-pager
```

### Check whether the service is listening

```
sudo ss -lntup
```

This lists listening TCP and UDP sockets.

### Test Loki readiness

```
curl http://localhost:3100/ready
```

### Common problems

|Problem|Possible Cause|
|---|---|
|Alloy fails to start|Invalid configuration or permissions.|
|No logs received|Incorrect source path or missing file access.|
|Loki push fails|Incorrect endpoint or network issue.|
|Missing fields|Parsing or processing configuration issue.|
|Duplicate logs|Multiple collection pipelines reading the same source.|
|Data stops after reboot|Service, network or persistent connectivity issue.|

When investigating missing data, check each stage independently: source, collector, processing pipeline, network delivery and destination.

---

## 11. Security Best Practices

- Run Alloy with appropriate permissions.
    
- Restrict access to configuration files.
    
- Protect credentials and tokens.
    
- Use TLS for remote telemetry delivery.
    
- Restrict destination endpoints.
    
- Avoid collecting unnecessary sensitive data.
    
- Monitor collector health.
    
- Configure suitable buffering and retry behavior.
    
- Review labels to avoid high cardinality.
    
- Keep Alloy updated.
    
- Test pipelines after configuration changes.
    

---

## 12. Advantages and Limitations

### Advantages

- Open-source telemetry collector.
    
- Supports logs, metrics and traces.
    
- Component-based configuration.
    
- Integrates with Loki and Prometheus-compatible systems.
    
- Supports filtering and transformation.
    
- Can collect telemetry from multiple sources.
    
- Suitable for centralized observability pipelines.
    

### Limitations

- Configuration requires understanding of River syntax and components.
    
- Incorrect pipelines can result in missing or duplicated telemetry.
    
- File permissions can prevent log collection.
    
- Network and destination availability affect delivery.
    
- High-volume collection requires resource planning.
    
- Alloy does not replace the storage or visualization capabilities of Loki and Grafana.
    

---

## 13. Practical Work and Evidence

For an Alloy deployment, document:

- Alloy version.
    
- Installation method.
    
- Service status.
    
- Configuration file.
    
- Log sources.
    
- Processing components.
    
- Destination endpoints.
    
- Successful forwarding tests.
    
- Loki query results.
    
- Grafana dashboard evidence.
    
- Troubleshooting and service logs.
    

Validate the entire collection pipeline. A running Alloy service alone does not prove that logs have reached Loki.

For public documentation, remove private IP addresses, internal hostnames, credentials and sensitive network details.

---

## 14. Official References

1. Grafana Alloy Website: [https://grafana.com/oss/alloy/](https://grafana.com/oss/alloy/)
    
2. Alloy Documentation: [https://grafana.com/docs/alloy/latest/](https://grafana.com/docs/alloy/latest/)
    
3. Installation Guide: [https://grafana.com/docs/alloy/latest/set-up/install/](https://grafana.com/docs/alloy/latest/set-up/install/)
    
4. Configuration Reference: [https://grafana.com/docs/alloy/latest/reference/](https://grafana.com/docs/alloy/latest/reference/)
    
5. Loki Components: [https://grafana.com/docs/alloy/latest/reference/components/loki/](https://grafana.com/docs/alloy/latest/reference/components/loki/)
    
6. Migration from Grafana Agent: [https://grafana.com/docs/alloy/latest/set-up/migrate/](https://grafana.com/docs/alloy/latest/set-up/migrate/)
    

---

## 15. Conclusion

Grafana Alloy is a telemetry collector that gathers, processes and forwards logs, metrics and other supported data.

When integrated with Loki and Grafana, it provides an effective pipeline for centralized logging, monitoring and SOC investigation.