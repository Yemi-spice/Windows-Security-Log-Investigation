# Case 004 — Process Correlation Analysis

## Objective

Examine the Sysmon process-creation evidence associated with PowerShell and Event Viewer, then assess the reported RuntimeBroker parent relationship without treating a PID as a permanent process identity.

## Evidence reviewed

### PowerShell process creation

Sysmon Event ID 1 recorded the following process:

| Field | Value |
|---|---|
| Event time | 2026-12-10 01:43:20.188 UTC |
| Image | `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` |
| Process ID | 3804 |
| Process GUID | `{6AED7083-03B8-6B1A-5503-000000000A00}` |
| User | `DESKTOP-93SEQ98\man` |
| Integrity level | High |
| Command line | `"C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe"` |
| Parent image | `C:\Windows\System32\RuntimeBroker.exe` |
| Parent PID | 2524 |
| Parent process GUID | `{6AED7083-1C95-6B19-3100-000000000A00}` |

The command line contains no additional arguments. This record was generated while the analyst was using PowerShell for lab investigation. It must therefore be treated as expected analyst activity, not as independent evidence of an attack.

### Event Viewer process creation

Two Event ID 1 records at approximately **2026-12-09 17:33:06** recorded `eventvwr.exe` processes:

- Process IDs: 2428 and 2480.
- Both images: `C:\Windows\System32\eventvwr.exe`.
- Both users: `DESKTOP-93SEQ98\man`.
- Both integrity levels: High.
- Both records reported RuntimeBroker as parent with PID 2524.
- Each event had a distinct Process GUID.

Earlier records at approximately 17:33:03 also showed Event Viewer process launches under the same user, with Medium integrity. The records show multiple launches, but do not establish why they occurred. The analyst later used Event Viewer during the investigation, so benign user activity is a plausible explanation; the exact historical user action was not independently verified.

## Parent-process validation

An initial search used the text pattern `ProcessId: 2524`. That pattern also matched the substring in `ParentProcessId: 2524`, so the results were child-process records rather than proof of RuntimeBroker's own process-creation event.

The search was corrected to match the actual `Image:` field for:

`C:\Windows\System32\RuntimeBroker.exe`

No matching RuntimeBroker Event ID 1 record was returned from the 500 most recent process-creation events searched.

A separate current-process query showed:

| Field | Current query result |
|---|---|
| PID | 2524 |
| Name | RuntimeBroker.exe |
| Executable path | `C:\Windows\System32\RuntimeBroker.exe` |
| Command line | `C:\Windows\System32\RuntimeBroker.exe -Embedding` |
| Creation time | 2026-12-09 09:17:09 (local time displayed by the query) |

The current process inventory supports the identity and path of PID 2524 at the time of the query. It does not independently reconstruct the process state at each historical child-process event.

## Correlation assessment

- Sysmon child-process records consistently report RuntimeBroker as the parent image and PID.
- The PowerShell record includes a parent Process GUID, which is more useful for distinguishing process instances than PID alone.
- The original RuntimeBroker process-creation event was not located in the sample searched.
- The current process path is the expected System32 location, but file signature and hash reputation were not independently checked.
- A process running from a standard Windows path is not automatically benign; context and integrity checks remain necessary.
- The evidence does not establish malicious execution, privilege abuse, or compromise.

## Conclusion

The PowerShell and Event Viewer process-creation events are confirmed. Their reported parent is RuntimeBroker. The current process query identifies PID 2524 as RuntimeBroker at the time of collection, but the historical parent process creation was not independently recovered from the reviewed Sysmon records.

**Assessment: Inconclusive parent-process history; no malicious activity established.**

## Analyst lesson

Use exact field matching when searching event messages. Distinguish `ProcessId` from `ParentProcessId`, correlate with Process GUIDs, and never assume a PID uniquely identifies a process across time.
