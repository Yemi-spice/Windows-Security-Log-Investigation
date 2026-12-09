# Security Event Log Assessment

## Assessment objective

Confirm that the Windows Security event log is enabled and accessible, and record its current event count and configured maximum size.

## Observed results

The following command was run in an elevated PowerShell session:

```powershell
Get-WinEvent -ListLog Security | Format-List LogName, RecordCount, IsEnabled, MaximumSizeInBytes
```

| Property | Observed result |
|---|---:|
| Log name | Security |
| Event records currently present | 1,304 |
| Log enabled | True |
| Maximum log size | 20,971,520 bytes (20 MiB) |

## Assessment

- The Security event log is enabled.
- The log currently contains 1,304 records.
- The configured maximum size is 20 MiB.
- These results confirm that the log is enabled and contains records. They do not, by themselves, establish which audit categories are enabled or whether particular event IDs are present.

## Next validation steps

1. Inspect the audit policy configuration.
2. Query the Security log for the authentication-related event IDs in this project's scope.
3. Review representative event details and correlate relevant fields before drawing conclusions.

## Evidence handling

This public report records the technical assessment results only. No raw event exports or identifying host details are included.
