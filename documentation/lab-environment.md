# Lab Environment

## Purpose

Record the host and telemetry services used for the Windows Security Log Investigation. This baseline reflects command output observed during project setup.

## Host details

| Attribute | Observed value |
|---|---|
| Hostname | `DESKTOP-93SEQ98` |
| Operating system | Microsoft Windows 10 Pro |
| OS version | `10.0.10240` |
| OS build | `10240` |
| PowerShell context | Windows PowerShell; `Get-ComputerInfo` was unavailable |

## Service status

The following output was observed from:

```powershell
Get-Service EventLog, Sysmon*
```

| Service | Display name | Observed status |
|---|---|---|
| EventLog | Windows Event Log | Running |
| Sysmon64 | Sysmon64 | Running |

Sysmon being running confirms the service state only. Its configuration, event channel, and actual event generation still need to be checked before relying on Sysmon telemetry.

## Commands used

### Hostname

```powershell
hostname
```

Observed output: `DESKTOP-93SEQ98`

### OS version

```powershell
[System.Environment]::OSVersion.Version
```

Observed output: Major `10`, Minor `0`, Build `10240`, Revision `0`.

### OS caption and build

```powershell
wmic os get Caption,Version,BuildNumber
```

Observed output:
- Caption: `Microsoft Windows 10 Pro`
- Version: `10.0.10240`
- BuildNumber: `10240`

### Telemetry service status

```powershell
Get-Service EventLog, Sysmon*
```

Observed output:
- EventLog: Running
- Sysmon64: Running

## Environment limitations and precautions

- Build 10240 is an early Windows 10 release and is obsolete. Keep this lab isolated from sensitive accounts, files, and everyday activity.
- The `Get-ComputerInfo` cmdlet was not recognized in this environment; OS details were obtained using .NET and WMIC instead.
- No conclusion is made yet about audit policy, log retention, Sysmon configuration, or whether the relevant events are present.
- Before publishing event exports or screenshots, review and sanitize usernames, host identifiers, IP addresses, and other potentially sensitive data.

## Baseline status

**Completed:** hostname, OS caption/version/build, Windows Event Log service state, and Sysmon service state.

**Pending:** confirm Security log accessibility, review audit policy and retention, inspect available authentication events, and validate Sysmon event collection.
