# Event Analysis

## Objective

Analyze Windows Security authentication events collected during a controlled SMB password-guessing simulation in the lab. Supporting events were also reviewed to distinguish relevant session context from routine system activity.

## Primary authentication events

### Event ID 4625 — Failed logon

Observed characteristics:

- Logon Type 3, indicating a network logon.
- Target account: `labtarget` (lab test account).
- Status: `0xC000006D`, a general logon failure.
- SubStatus: `0xC000006A`, indicating an incorrect password.
- Authentication package: NTLM.
- Repeated attempts originated from the same lab source.

**Assessment:** The repeated failures are consistent with password-guessing activity. The event records alone do not identify the application or tool that generated each request.

### Event ID 4624 — Successful logon

Observed characteristics:

- Logon Type 3, indicating a network logon.
- Target account: `labtarget`.
- Source corresponds to the same lab system observed in the failed-logon records.
- Authentication package: NTLM.
- Package Name: NTLM V1.

**Assessment:** Windows created a successful network logon session for the test account. The NTLM V1 detail is a separate protocol-hardening concern.

## Supporting session and credential events

### Event ID 4648 — Explicit credentials

One reviewed event recorded an interactive user context attempting to use explicitly supplied credentials for a different local account. The target was the same computer. The process name was blank and no remote network address was recorded.

A search of the reviewed records did not identify a corresponding successful 4624 logon for that credential account.

**Assessment:** Explicit credential use was observed, but the initiating process and outcome could not be established. The event is inconclusive and was not treated as evidence of compromise.

### Event ID 4672 — Special privileges assigned

A reviewed event assigned a set of sensitive privileges to the built-in SYSTEM account. The Logon ID was `0x3E7`.

A separate local group-membership enumeration event was observed under the same Logon ID and identified the Wazuh agent process. This is consistent with endpoint-monitoring activity. The matching Logon ID links those records to the same session, but the reviewed evidence did not establish a need to treat this as suspicious.

**Assessment:** The SYSTEM privilege assignment is expected operating-system context in this lab. Event 4672 should be interpreted in relation to the account and session, not treated as an alert by itself.

### Event ID 4634 — Logoff

A detailed event recorded the `labtarget` account ending a Logon Type 3 network session. Its Logon ID was `0x21F907`, at 10:21:07 on 9 December 2026.

Other 4634 records were present in the event list, including entries at 11:02:42 and 11:19:05. Their detailed account/session fields were not all reviewed.

**Assessment:** The detailed record confirms termination of a network session for the test account. A matching 4624 Logon ID was not verified in the evidence supplied, so a definitive session-to-session correlation is not claimed.

## Correlation

Hydra was used twice in the controlled lab to perform a password-list test against SMB. Hydra output reported a valid credential for the test account. Windows recorded repeated failed logons and successful authentication for that account.

The combined evidence supports the overall test narrative. However, timestamp and time-zone differences mean that each individual Windows event cannot be mapped conclusively to a specific Hydra execution or password attempt.

## Analyst interpretation

- Repeated Event ID 4625 records should be reviewed for patterns involving account, source, logon type, status/substatus, and time.
- A subsequent Event ID 4624 for the same account and source increases the significance of the sequence and warrants investigation.
- Event ID 4624 does not by itself prove that an account was compromised.
- NTLM V1 should be reviewed as a legacy authentication configuration, independently of the password-guessing activity.
- Event IDs 4648, 4672, and 4634 require account, process, privilege, and session context; none should be treated as inherently malicious.

## Detection opportunities

A practical monitoring rule can identify:

1. Multiple Event ID 4625 failures for the same account over a defined time window.
2. Repeated failures from the same source against one or more accounts.
3. A successful Event ID 4624 for the same account and source shortly after repeated failures.
4. Network logons using legacy NTLM variants, where the relevant event details are available.

Thresholds should be tuned to the environment to reduce false positives from mistyped passwords, scheduled tasks, and applications using outdated stored credentials.

## Limitations

- The lab test was performed twice.
- Exact per-attempt timestamp correlation was not established.
- The selected event records do not prove that every failure in the observed time window was generated by Hydra.
- The 4648 initiating process was not identified, and a corresponding successful logon was not found in the reviewed records.
- The detailed 4634 record did not have a verified matching 4624 Logon ID in the evidence supplied.
- This was authorized lab activity, not a real-world incident.
