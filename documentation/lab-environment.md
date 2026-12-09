# Lab Environment

## Purpose

Document the general environment used for the Windows Security Log Investigation.

## Host platform

| Attribute | Recorded information |
|---|---|
| Operating system | Microsoft Windows 10 Pro |
| PowerShell | Windows PowerShell |

Host-specific identifiers and detailed system configuration are not included in this public project documentation.

## Service status

The following command was used to check the relevant services:

```powershell
Get-Service EventLog, Sysmon*
```

| Service | Observed status |
|---|---|
| Windows Event Log (EventLog) | Running |
| Sysmon64 | Running |

A running Sysmon service confirms only that the service is active. Its configuration, event channel, and actual event generation must be validated before relying on Sysmon telemetry.

## Commands used

### Operating system identification

The Windows operating system was identified using built-in system information commands.

### Telemetry service status

```powershell
Get-Service EventLog, Sysmon*
```

Observed output:
- EventLog: Running
- Sysmon64: Running

## Validation status

**Completed:** general operating-system identification and Windows Event Log/Sysmon service-state checks.

**Pending:** confirm Security log accessibility, review audit policy and retention, inspect available authentication events, and validate Sysmon event collection.
