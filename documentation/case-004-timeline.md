# Case 004 — Evidence Timeline

## Scope

This timeline records only timestamps and observations present in the collected evidence. It combines Sysmon event times (UTC) with a Windows process inventory query whose displayed creation time is local system time. The time basis is stated for each entry; the values should not be treated as a perfectly normalized timeline.

## Timeline

| Date and time | Source | Observation |
|---|---|---|
| 2026-12-09 09:17:09 (local system time) | Current Win32_Process query | PID 2524 reported as RuntimeBroker.exe; this is the process creation time returned by the query. |
| 2026-12-09 17:33:03 (UTC) | Sysmon Event ID 1 | Two Event Viewer process launches recorded under account `DESKTOP-93SEQ98\man`, with Medium integrity. |
| 2026-12-09 17:33:06 (UTC) | Sysmon Event ID 1 | Two additional Event Viewer process launches recorded under the same account, with High integrity. Both records report RuntimeBroker PID 2524 as parent. |
| 2026-12-10 01:43:20.188 (UTC) | Sysmon Event ID 1 | PowerShell process PID 3804 created under `DESKTOP-93SEQ98\man`, High integrity. Parent image reported as RuntimeBroker.exe, PID 2524. |
| During investigation | Sysmon Event ID 1 query | No RuntimeBroker image creation event returned in the 500 most recent process-creation records searched. |
| During investigation | Current process inventory | PID 2524 reported as RuntimeBroker.exe at `C:\Windows\System32\RuntimeBroker.exe`, command line ending in `-Embedding`. |

## Correlation notes

- Sysmon event timestamps above are taken from the event's UTC time.
- The process creation time is presented as returned by the Windows process query and was not converted to UTC for this report.
- The current process query was performed after the historical Sysmon records. It is not a historical snapshot.
- Parent-process identity is reported by Sysmon in the child event, but the corresponding parent creation event was not found in the sample searched.
- Multiple Event Viewer process instances were observed; their distinct Process GUIDs show they were not the same process instance.
- The analyst's PowerShell investigation activity generated a PowerShell Event ID 1 record. This is expected activity within the investigation and must not be misclassified as attacker activity.

## Timeline conclusion

The records establish that Event Viewer and PowerShell processes were created and that Sysmon recorded RuntimeBroker as their parent. The evidence reviewed does not establish malicious activity or compromise. The missing RuntimeBroker creation event and mixed time bases are documented limitations.
