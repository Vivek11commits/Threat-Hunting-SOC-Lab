# MITRE ATT&CK Mapping

## Objective

This document maps the detection rules used in this project to the MITRE ATT&CK framework. The mapping helps analysts understand which attacker techniques are being detected and improves investigation and threat hunting.

---

# MITRE ATT&CK Overview

The MITRE ATT&CK framework is a globally recognized knowledge base of adversary tactics and techniques. It helps SOC analysts classify attacker behavior and build effective detections.

---

# Detection Mapping

| Detection Rule                | Sysmon Event ID | MITRE Technique                    | Technique ID | Tactic              |
| ----------------------------- | --------------- | ---------------------------------- | ------------ | ------------------- |
| PowerShell Execution          | 1               | PowerShell                         | T1059.001    | Execution           |
| Command Prompt Execution      | 1               | Windows Command Shell              | T1059.003    | Execution           |
| Registry Run Key Modification | 13              | Registry Run Keys / Startup Folder | T1547.001    | Persistence         |
| Network Connection            | 3               | Application Layer Protocol         | T1071        | Command and Control |
| Suspicious Parent Process     | 1               | PowerShell                         | T1059.001    | Execution           |

---

# ATT&CK Tactics Covered

## Execution

* Detect PowerShell execution.
* Detect Command Prompt execution.
* Monitor process creation events.

---

## Persistence

* Monitor Windows Run and RunOnce registry keys.
* Detect unauthorized startup persistence.

---

## Command and Control

* Monitor outbound network connections.
* Review destination IP addresses and ports.

---

# Threat Hunting Use Cases

### Hunt for PowerShell Activity

* Search for PowerShell executions across all endpoints.
* Review parent-child process relationships.
* Analyze command-line arguments.

---

### Hunt for Persistence

* Search for registry Run key modifications.
* Identify newly created startup entries.

---

### Hunt for Network Activity

* Review unusual outbound connections.
* Correlate network events with suspicious processes.

---

# Coverage Summary

| Category            | Status  |
| ------------------- | ------- |
| Execution           | Covered |
| Persistence         | Covered |
| Command and Control | Covered |

---

# Future Enhancements

The following techniques can be added in future versions of this project:

* Encoded PowerShell Detection
* Scheduled Task Creation
* WMI Event Subscription
* Credential Dumping Detection
* Service Creation Monitoring
* File Creation Monitoring
* Lateral Movement Detection
* Brute Force Detection
* Ransomware Behavior Detection

---

# Conclusion

This project demonstrates how Splunk and Sysmon can be used to detect attacker techniques by aligning detection rules with the MITRE ATT&CK framework. Mapping detections to ATT&CK improves SOC investigations, threat hunting, and incident response while providing standardized detection coverage.
