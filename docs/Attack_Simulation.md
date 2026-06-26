# Attack Simulation

## Objective

The objective of this document is to generate safe Windows events that can be detected in Splunk using Sysmon logs. These simulations are performed in a controlled lab environment for learning and SOC detection purposes only.

---

# Scenario 1 – PowerShell Execution

## Description

Execute a basic PowerShell command to generate a Process Creation event.

### Command

```powershell
powershell.exe -Command "Write-Host 'SOC Lab Test'"
```

### Expected Sysmon Event

* Event ID: 1 (Process Creation)

### Detection Goal

Detect PowerShell execution in Splunk.

---

# Scenario 2 – Command Prompt Execution

## Description

Launch Command Prompt to generate another Process Creation event.

### Command

```cmd
cmd.exe
```

### Expected Sysmon Event

* Event ID: 1

### Detection Goal

Monitor execution of cmd.exe.

---

# Scenario 3 – Notepad Execution

## Description

Open Notepad to generate a normal application execution event.

### Command

```cmd
notepad.exe
```

### Expected Sysmon Event

* Event ID: 1

### Detection Goal

Compare normal application execution with suspicious processes.

---

# Scenario 4 – Registry Run Key Modification

## Description

Create a registry Run key entry to simulate a persistence-related event in a lab.

### Command

```cmd
reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v SOCTest /t REG_SZ /d "notepad.exe" /f
```

### Expected Sysmon Event

* Event ID: 13 (Registry Value Set)

### Detection Goal

Detect persistence-related registry modifications.

---

# Scenario 5 – Network Connection

## Description

Generate a simple outbound network connection using PowerShell.

### Command

```powershell
Test-NetConnection example.com -Port 80
```

### Expected Sysmon Event

* Event ID: 3 (Network Connection)

### Detection Goal

Identify outbound network connections.

---

# Summary

| Scenario             | Sysmon Event ID | Detection Purpose     |
| -------------------- | --------------- | --------------------- |
| PowerShell Execution | 1               | Process Monitoring    |
| CMD Execution        | 1               | Process Monitoring    |
| Notepad Execution    | 1               | Baseline Activity     |
| Registry Run Key     | 13              | Persistence Detection |
| Network Connection   | 3               | Network Monitoring    |

---

## Notes

* Perform all simulations only in your personal lab.
* Verify each event in Splunk before moving to the detection phase.
* Capture screenshots of the generated events for project documentation.
