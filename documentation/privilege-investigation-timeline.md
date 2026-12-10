# Project 1.3 — Investigation Timeline

**Date reviewed:** 9 December 2026  
**Log source:** Windows Security  
**Time basis:** Event Viewer timestamps as supplied by the lab operator

| Approximate time | Event ID | Observation | Analyst assessment |
|---|---:|---|---|
| 10:16:36 | 4688 | `autochk.exe` created by `smss.exe` under SYSTEM context | Consistent with Windows initialization |
| 10:16:36–10:16:51 | 4688 | Additional `csrss.exe`, `lsass.exe`, `services.exe`, and `winlogon.exe` process-creation records | Supplied paths and parent relationships appear consistent with standard Windows components |
| 10:16:52 | 4672 | Special privileges assigned to NETWORK SERVICE; Logon ID `0x3E4` | Built-in service identity; no misuse established |
| 10:16:52 | 4672 | Special privileges assigned to SYSTEM; Logon ID `0x3E7` | Expected highly privileged operating-system identity |
| Review period | 4697 | No matching service-installation records found in the Security log query | No service installation established from this event source |

## Correlation notes

- The process-creation cluster and privilege-assignment events occur within the same short time window.
- The process events use SYSTEM context; the 4672 records identify SYSTEM and NETWORK SERVICE.
- A System log Event ID 12 record was not found in the records checked. Therefore, the activity was not conclusively correlated with a recorded startup event.
- The absence of Event ID 4697 in the reviewed query is not proof that a service was never installed.

## Timeline conclusion

The available records form a short cluster of process creation and service-account privilege assignment that is consistent with routine Windows activity. No confirmed malicious sequence was identified.
