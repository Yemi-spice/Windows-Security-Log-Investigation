# Authentication Event Timeline

## Case

Controlled SMB password-guessing simulation against a Windows lab system.

## Primary authentication timeline

All times below are Windows Event Viewer local times on 9 December 2026.

| Time | Event ID | Count | Observation |
|---|---:|---:|---|
| 10:20:56–10:21:04 | 4625 | 3 | Failed network logons |
| 10:21:07 | 4624 | 1 | Successful logon |
| 10:21:07 | 4634 | 1 | Network session for `labtarget` logged off; Logon ID `0x21F907` |
| 11:02:29–11:02:39 | 4625 | 4 | Failed network logons |
| 11:02:42 | 4624 | 1 | Successful logon |
| 11:02:42 | 4634 | 1 | Additional logoff event listed; detailed session fields not reviewed |
| 11:18:50–11:19:01 | 4625 | 4 | Failed network logons |
| 11:19:05 | 4624 | 1 | Successful logon |
| 11:19:05 | 4634 | 1 | Additional logoff event listed; detailed session fields not reviewed |
| 11:22:39 | 4624 | 1 | Additional successful logon |

## Supporting event review

- **4648:** An explicit-credentials event recorded one local account context supplying credentials for another local account. The process name was blank. No corresponding successful 4624 for that credential account was identified in the records reviewed.
- **4672:** Sensitive privileges were assigned to the built-in SYSTEM account under Logon ID `0x3E7`. A separate local group-membership enumeration event from the Wazuh agent shared that Logon ID. This was assessed as consistent with monitoring activity, not as a confirmed security incident.

## Sequence summary

The selected event list contains 11 failed network logons across three clusters, followed by successful logon events. The detailed failure records identify the test account and show incorrect-password substatus. A successful logon record identifies NTLM V1.

Hydra was run twice during the lab exercise and reported a valid credential. Its terminal timestamps and the Windows event timestamps were not perfectly aligned, so this timeline records the Windows observations without assigning every event to a specific Hydra run.

## Correlation notes

- Correlate by account, source, logon type, authentication package, status/substatus, and time.
- Different source ports are expected across separate network connections and should not be treated as unique identities.
- The presence of a 4624 after 4625 failures is noteworthy, but does not alone establish compromise.
- The detailed 4634 record confirms termination of a network session for `labtarget`; a matching 4624 Logon ID was not verified, so exact session pairing is not claimed.
- The 11:22:39 success is recorded as an additional event; its relationship to the earlier failure cluster is not assumed.
- The reviewed 4648 and 4672 events provide supporting context but do not change the primary investigation conclusion.

## Analyst conclusion

The Windows event sequence is consistent with repeated password failures and successful network authentication during the controlled lab exercise. Exact event-to-tool correlation and some session-level correlations remain limitations.
