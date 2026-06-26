# Advanced Threat Hunting SOC Lab using Splunk + Sysmon

## Project Overview

This project demonstrates a complete SOC Threat Hunting Lab using Splunk Enterprise and Microsoft Sysmon. It focuses on detecting Windows-based attacks, monitoring process creation, PowerShell activity, registry persistence, network connections, and performing incident investigations using Splunk Search Processing Language (SPL).

The lab simulates real SOC analyst workflows and maps detections to the MITRE ATT&CK Framework.

---

# Objectives

* Monitor Windows Sysmon logs
* Detect suspicious PowerShell execution
* Detect Registry Persistence
* Detect Process Creation
* Detect Network Connections
* Create Splunk Dashboard
* Perform Incident Investigation
* Map detections to MITRE ATT&CK

---

# Technologies Used

* Splunk Enterprise
* Splunk Universal Forwarder
* Microsoft Sysmon
* Windows Event Logs
* PowerShell
* SPL (Search Processing Language)
* GitHub

---

# Project Structure

```text
docs/
splunk_queries/
dashboard/
screenshots/
README.md
LICENSE
.gitignore
```

---

# Detection Use Cases

* Process Creation Monitoring
* PowerShell Detection
* Encoded PowerShell Detection
* Registry Persistence Detection
* Credential Access Detection
* Network Connection Monitoring
* Threat Hunting Timeline

---

# Dashboard

The Splunk Dashboard includes:

* Total Sysmon Events
* Top Running Processes
* PowerShell Activity
* Registry Persistence Detection
* Network Connections
* Latest Sysmon Events

---

# MITRE ATT&CK Mapping

| Detection           | Technique |
| ------------------- | --------- |
| Process Creation    | T1057     |
| PowerShell          | T1059.001 |
| Registry Run Keys   | T1547.001 |
| Credential Access   | T1003     |
| Network Connections | T1049     |

---

# Screenshots

* Sysmon Logs
* PowerShell Detection
* Encoded Command Detection
* Registry Persistence
* Credential Access Detection
* Network Connections
* Splunk Dashboard

---

# Skills Demonstrated

* SOC Monitoring
* Threat Hunting
* Windows Log Analysis
* Splunk SPL
* Sysmon Analysis
* MITRE ATT&CK Mapping
* Incident Investigation
* Dashboard Development

---

# Future Improvements

* Sigma Rules
* Splunk Alerts
* Correlation Searches
* SOAR Integration
* IOC Management
* YARA Integration

---

## Author

**Vivek Kandpal**

SOC Analyst | Threat Hunter | Blue Team Enthusiast
