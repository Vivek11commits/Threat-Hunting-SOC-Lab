# Splunk Dashboard Queries

## Dashboard Overview

This dashboard monitors Windows Sysmon logs collected in Splunk to detect suspicious activities, visualize system events, and support SOC investigations.

---

# 1. Total Sysmon Events

### Purpose
Displays the total number of Sysmon events over time.

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| timechart count
```

Visualization:
- Line Chart

---

# 2. Top Running Processes

### Purpose
Shows the most frequently executed processes.

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex field=_raw "<Data Name='Image'>(?<Image>[^<]+)"
| stats count by Image
| sort - count
| head 10
```

Visualization:
- Bar Chart

---

# 3. PowerShell Activity

### Purpose
Detects PowerShell execution.

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
powershell.exe
```

Visualization:
- Statistics Table

---

# 4. Registry Persistence Detection

### Purpose
Detects persistence through Windows Run registry keys.

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
SOCTest
```

Visualization:
- Table

---

# 5. Network Connection Monitoring

### Purpose
Monitors outbound network connections.

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventID=3
```

Visualization:
- Table

---

# 6. Credential Access Detection

### Purpose
Detects potential credential dumping attempts.

### SPL Query

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
("mimikatz" OR "sekurlsa" OR "lsass")
```

Visualization:
- Table

---

# Dashboard Components

- Total Sysmon Events
- Top Running Processes
- PowerShell Activity
- Registry Persistence Detection
- Network Connection Monitoring
- Credential Access Detection

---

# Technologies Used

- Splunk Enterprise
- Sysmon
- Windows Event Logs
- Splunk SPL
- Windows PowerShell

---

# MITRE ATT&CK Coverage

| Detection | Technique |
|-----------|-----------|
| PowerShell | T1059.001 |
| Registry Persistence | T1547.001 |
| Credential Access | T1003 |
| Network Connection | T1049 |
| Process Creation | T1057 |