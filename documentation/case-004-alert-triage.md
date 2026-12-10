# Case 004 — SOC Alert Triage Record

## Case metadata

| Field | Value |
|---|---|
| Case ID | 004 |
| Exercise type | Simulated SOC alert-triage exercise |
| Endpoint | `DESKTOP-93SEQ98` |
| Telemetry source | Sysmon Operational log and Windows process inventory |
| Initial review priority | Medium (exercise classification; not an actual vendor alert severity) |
| Status | Initial investigation documented; no malicious activity established |

## Alert hypothesis

Review a high-integrity PowerShell process whose Sysmon Event ID 1 record identifies `RuntimeBroker.exe` as its parent. Validate the process identity and parent relationship before deciding whether escalation is warranted.

**Important provenance note:** No genuine EDR/SIEM alert was supplied or generated during this exercise. The alert hypothesis was created by the analyst for training. The evidence itself was collected from the endpoint's existing Sysmon telemetry and a current Windows process query.

## Triggering evidence

Sysmon Event ID 1 recorded a process creation at **2026-12-10 01:43:20.188 UTC**:

- Image: `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`
- Process ID: `3804`
- User: `DESKTOP-93SEQ98\man`
- Integrity level: `High`
- Command line: executable path only; no additional arguments recorded
- Parent image reported: `C:\Windows\System32\RuntimeBroker.exe`
- Parent process ID reported: `2524`
- Parent process GUID reported: `{6AED7083-1C95-6B19-3100-000000000A00}`

The event also recorded a SHA-256 hash for the PowerShell executable. The hash is retained in the original event evidence; it was not independently reputation-checked as part of this exercise.

## Initial triage

The PowerShell executable is located in the Windows `SysWOW64` directory and the recorded user is the interactive lab account. High integrity indicates an elevated process token; it does not, by itself, establish maliciousness.

The command line contains no additional arguments. The parent relationship warrants validation because process ancestry can provide useful context, but a parent-child relationship alone is not proof of abuse.

## Analyst actions

1. Confirmed the Sysmon service was running.
2. Confirmed recent Sysmon Operational events included Event IDs 1, 3, and 11.
3. Reviewed the latest Event ID 1 process-creation record.
4. Reviewed earlier Event ID 1 records for Event Viewer processes that also reported RuntimeBroker as parent.
5. Corrected an initial PID search that matched the `ParentProcessId` field rather than the process's own `ProcessId`.
6. Searched the 500 most recent Event ID 1 records for a RuntimeBroker image creation event; no matching record was returned.
7. Queried the current process inventory for PID 2524. It was `RuntimeBroker.exe` at `C:\Windows\System32\RuntimeBroker.exe`, with command line `C:\Windows\System32\RuntimeBroker.exe -Embedding`.
8. Retrieved the current process creation time for PID 2524: **2026-12-09 09:17:09** (local system time as displayed by the query).

## Triage decision

**Disposition: Inconclusive / no malicious activity established.**

The evidence confirms the PowerShell process creation and records RuntimeBroker as its parent. The current process query supports that PID 2524 was RuntimeBroker when queried. However, the original RuntimeBroker Sysmon creation event was not located in the reviewed 500-event sample, and the current process inventory is not a historical process snapshot.

The available evidence does not justify classifying this activity as malicious or claiming compromise.

## Recommended follow-up

- If this were an operational SOC case, obtain the complete process tree and endpoint telemetry around the event from the EDR platform, if available.
- Validate the PowerShell file's signature and hash against trusted local or organizational baselines.
- Review the user's activity and authorization context with the endpoint owner.
- Check related Windows Security events and any available application-control or endpoint-protection alerts.
- Preserve the relevant event records and timestamps before log rollover.

These are recommendations only; no containment, eradication, or production response action was performed.

## Evidence limitations

- No genuine EDR/SIEM alert was available; the alert hypothesis was simulated.
- The RuntimeBroker process-creation event was not found in the 500 most recent Sysmon Event ID 1 records searched.
- A current process query cannot prove the historical state of a PID at an earlier time.
- No independent hash reputation or signature validation was performed.
- No full endpoint process tree or EDR telemetry was available.
- No evidence of compromise, persistence, or data access was established.

## Learning outcome

This case demonstrates evidence-led triage: validate process identity, distinguish a process's own PID from its parent PID, use process GUIDs where available, account for PID reuse, and record uncertainty rather than escalating on a single event field.
