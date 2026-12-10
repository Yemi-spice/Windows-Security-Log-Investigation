# SOC Investigation Report — Case 004

## 1. Executive summary

This report documents a simulated SOC alert-triage exercise using actual Windows Sysmon telemetry and a current Windows process inventory query from the lab endpoint `DESKTOP-93SEQ98`.

The review focused on a high-integrity PowerShell process whose Sysmon Event ID 1 record reported `RuntimeBroker.exe` as its parent. Earlier Event Viewer process launches reported the same parent image and PID.

The process executions and parent relationship are present in the collected records. A current process query identified PID 2524 as `RuntimeBroker.exe` running from the expected System32 directory. However, the corresponding RuntimeBroker process-creation event was not found in the 500 most recent Sysmon Event ID 1 records searched.

**Final assessment: Inconclusive; no malicious activity or compromise established.**

No genuine EDR/SIEM alert was supplied. The alert hypothesis and initial priority were created for this training exercise. No containment or production response action was performed.

## 2. Case details

| Field | Value |
|---|---|
| Case | 004 — Suspicious Process Activity Review |
| Endpoint | `DESKTOP-93SEQ98` |
| Account observed | `DESKTOP-93SEQ98\man` |
| Evidence sources | Sysmon Operational log; Win32_Process query |
| Initial exercise priority | Medium |
| Final disposition | Inconclusive / no malicious activity established |
| Exercise status | Investigation documented |

## 3. Scope and objectives

- Validate the process-creation record for PowerShell.
- Review earlier Event Viewer process-creation records.
- Correlate the reported parent process.
- Distinguish process IDs from parent process IDs and use Process GUIDs where available.
- Record evidence limitations and reach a defensible analyst disposition.

## 4. Evidence and analysis

### 4.1 PowerShell execution

Sysmon Event ID 1 recorded PowerShell at **2026-12-10 01:43:20.188 UTC**.

- Image: `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`
- PID: 3804
- User: `DESKTOP-93SEQ98\man`
- Integrity: High
- Command line: executable path only, with no additional arguments
- Parent image: `C:\Windows\System32\RuntimeBroker.exe`
- Parent PID: 2524

The event was generated while the analyst was using PowerShell to query the lab. It is therefore known analyst activity and should not be treated as independent evidence of attacker execution.

### 4.2 Event Viewer launches

Sysmon recorded multiple Event Viewer process launches on 9 December at approximately 17:33 UTC. The records included Medium- and High-integrity instances, all under the lab account. Two High-integrity records reported RuntimeBroker PID 2524 as parent.

These observations establish process creation but do not independently explain the user's intent or prove malicious behaviour.

### 4.3 Parent process

The child events report RuntimeBroker as the parent image and PID. An initial text search was corrected after it was found to match `ParentProcessId` as well as `ProcessId`.

A corrected image-field search across the 500 most recent Event ID 1 records returned no RuntimeBroker creation event.

A current process inventory query identified PID 2524 as:
- Name: `RuntimeBroker.exe`
- Path: `C:\Windows\System32\RuntimeBroker.exe`
- Command line: `C:\Windows\System32\RuntimeBroker.exe -Embedding`
- Creation time: 9 December 2026, 09:17:09 (local system time as displayed)

This supports the current identity of the process but does not replace the missing historical Sysmon creation record.

## 5. Findings

| ID | Finding | Assessment |
|---|---|---|
| F-01 | PowerShell process creation was recorded under the lab user with High integrity. | Confirmed; known analyst activity during this investigation. |
| F-02 | Multiple Event Viewer process creations were recorded. | Confirmed; intent not independently established. |
| F-03 | Child events reported RuntimeBroker.exe, PID 2524, as parent. | Confirmed as recorded parent metadata. |
| F-04 | Current PID 2524 was RuntimeBroker.exe at the expected System32 path. | Confirmed at query time only. |
| F-05 | RuntimeBroker's corresponding Event ID 1 creation record was not found in the 500 records searched. | Evidence limitation; not proof that no creation event exists. |
| F-06 | Malicious execution, privilege abuse, or compromise. | Not established by the evidence reviewed. |

## 6. Response and recommendations

No containment or remediation was performed because the available evidence did not establish malicious activity.

For a real operational case, the next steps would be:

1. Obtain the full process tree and historical endpoint telemetry from the EDR platform, if available.
2. Validate the PowerShell executable's digital signature and hash against trusted baselines.
3. Review the account owner's activity and authorization context.
4. Correlate related Windows Security, application-control, and endpoint-protection events.
5. Preserve relevant logs and timestamps before retention limits remove them.

These are recommended investigative actions, not actions completed in this lab exercise.

## 7. Limitations

- The alert was simulated; no genuine EDR/SIEM alert was received.
- The RuntimeBroker creation event was not found in the 500 most recent Sysmon Event ID 1 records searched.
- The current process query cannot prove the historical state of PID 2524 at every earlier event time.
- File signature and hash reputation were not independently validated.
- The complete process tree and full EDR telemetry were not available.
- The timeline includes UTC Sysmon event times and a local-time process creation value; they were not normalized into a single time zone.

## 8. Final analyst disposition

**Inconclusive — no malicious activity established.**

The available telemetry confirms the observed process executions and the parent metadata recorded by Sysmon. It does not provide sufficient evidence to classify the activity as malicious or to declare the endpoint compromised. Additional historical process telemetry and independent file validation would be required before making a stronger determination.

## 9. Skills demonstrated

- Windows Sysmon Event ID 1 review
- Process and parent-process correlation
- Process GUID versus PID interpretation
- Evidence validation and query correction
- Timeline construction
- Alert triage and defensible disposition
- Documentation of uncertainty and evidence limitations
