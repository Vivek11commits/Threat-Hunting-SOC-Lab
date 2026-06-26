# Detection Rules

## Objective

This document contains Splunk detection rules used to identify suspicious activities collected from Sysmon logs.

---

# Rule 1 – PowerShell Execution Detection

## Description

Detect execution of PowerShell on Windows endpoints.

### SPL Query

```spl
source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
Image="*powershell.exe*"
| table _time host User Image ParentImage CommandLine
```

### Expected Event

* Sysmon Event ID: 1

### Severity

Medium

### MITRE ATT&CK

T1059.001 – PowerShell

---

# Rule 2 – Command Prompt Execution

## Description

Detect execution of cmd.exe.

### SPL Query

```spl
source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
Image="*cmd.exe*"
| table _time host User Image ParentImage CommandLine
```

### Expected Event

* Sysmon Event ID: 1

### Severity

Low

### MITRE ATT&CK

T1059.003 – Windows Command Shell

---

# Rule 3 – Registry Persistence Detection

## Description

Detect changes to Windows Run and RunOnce registry keys.

### SPL Query

```spl
source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=13
(TargetObject="*\\Run\\*" OR TargetObject="*\\RunOnce\\*")
| table _time host User TargetObject Details
```

### Expected Event

* Sysmon Event ID: 13

### Severity

High

### MITRE ATT&CK

T1547.001 – Registry Run Keys / Startup Folder

---

# Rule 4 – Network Connection Detection

## Description

Detect outbound network connections initiated by processes.

### SPL Query

```spl
source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=3
| table _time host User Image DestinationIp DestinationPort
```

### Expected Event

* Sysmon Event ID: 3

### Severity

Medium

### MITRE ATT&CK

T1071 – Application Layer Protocol

---

# Rule 5 – Suspicious Parent Process

## Description

Identify PowerShell launched from unusual parent processes.

### SPL Query

```spl
source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
Image="*powershell.exe*"
| table _time host User ParentImage Image CommandLine
```

### Severity

High

### MITRE ATT&CK

T1059.001 – PowerShell

---

# Detection Summary

| Rule                      | Event ID | Severity | MITRE Technique |
| ------------------------- | -------- | -------- | --------------- |
| PowerShell Execution      | 1        | Medium   | T1059.001       |
| Command Prompt            | 1        | Low      | T1059.003       |
| Registry Persistence      | 13       | High     | T1547.001       |
| Network Connection        | 3        | Medium   | T1071           |
| Suspicious Parent Process | 1        | High     | T1059.001       |

---

# SOC Analyst Workflow

1. Receive alert in Splunk.
2. Verify the affected host and user.
3. Review the process and command line.
4. Check parent-child process relationships.
5. Review network activity (if present).
6. Map the activity to the MITRE ATT&CK framework.
7. Determine if the event is malicious or a false positive.
8. Document findings and create an incident report.
