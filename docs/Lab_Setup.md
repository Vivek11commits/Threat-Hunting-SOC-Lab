# Lab Setup

## Objective

The objective of this lab is to build a Security Operations Center (SOC) environment for detecting and investigating suspicious activities using Splunk and Sysmon.

---

## Lab Environment

| Component | Details |
|----------|---------|
| Operating System | Windows 11 Pro |
| SIEM | Splunk Enterprise |
| Log Forwarder | Splunk Universal Forwarder |
| Endpoint Monitoring | Sysmon |
| Log Source | Windows Event Logs + Sysmon Logs |

---

## Architecture

Windows 11
│
├── Windows Event Logs
├── Sysmon Logs
│
▼

Splunk Universal Forwarder

▼

Splunk Enterprise

▼

Detection Rules

▼

Dashboard

▼

Alerts

---

## Installed Components

- Splunk Enterprise
- Splunk Universal Forwarder
- Sysmon
- Sysmon Configuration
- Windows Event Logging

---

## Log Sources

### Windows Security Logs

- Successful Login (4624)
- Failed Login (4625)
- Logoff (4634)

### Sysmon Logs

- Process Creation (Event ID 1)
- Network Connection (Event ID 3)
- File Creation (Event ID 11)
- Registry Modification (Event ID 13)

---

## Data Flow

Windows Machine

↓

Sysmon

↓

Windows Event Log

↓

Universal Forwarder

↓

Splunk Enterprise

↓

Search & Detection

↓

Alert

↓

Investigation

---

## Verification

Verify logs using:

source="WinEventLog:Microsoft-Windows-Sysmon/Operational"

Verify Windows Logs:

index=*

---

## Expected Outcome

- Windows logs successfully ingested
- Sysmon events visible in Splunk
- Ready for threat detection and investigation