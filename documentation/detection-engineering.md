# Detection Engineering — Repeated Failed Logons Followed by Success

## 1. Detection objective

Identify a possible password-guessing pattern in which multiple failed network logons are followed shortly by a successful network logon for the same account from the same source.

This is a behavioural detection. A match is an investigation lead, not proof of compromise.

## 2. Data sources and event IDs

| Event ID | Use |
|---|---|
| 4625 | Count failed logon attempts |
| 4624 | Identify a subsequent successful logon |
| 4648 | Optional context: explicit credentials were supplied |
| 4672 | Optional context: sensitive privileges were assigned to a logon session |
| 4634 | Optional context: a logon session ended |

Primary detection logic uses 4625 and 4624. The other events provide context and should not be mandatory conditions.

## 3. Detection logic

**Proposed starting threshold (lab use):**

1. Collect Event ID 4625 records with Logon Type 3 (network logon).
2. Group failures by target account and source IP address.
3. Trigger the first-stage condition when at least **3 failures occur within 5 minutes** for the same account and source.
4. Look for Event ID 4624 with Logon Type 3 for that same account and source within **10 minutes after the failure threshold is reached**.
5. Raise a higher-priority alert when both conditions are met.

The threshold is a starting point for this lab, not a universal production standard. Production thresholds should be tuned against the organisation's normal authentication volume and risk tolerance.

## 4. Required fields for correlation

| Field | Purpose |
|---|---|
| Event ID | Distinguish failure from success |
| Target account name | Correlate the account being authenticated |
| Source IP address | Correlate the origin of network logons |
| Logon Type | Restrict this analytic to network logons (Type 3) |
| Timestamp | Apply the counting and correlation windows |
| Computer / host | Identify the system receiving the logon |

Field names can differ between Windows event XML, collectors, and SIEM data models. Confirm field mapping before implementing the rule. If the source IP is missing, do not silently correlate unrelated events using account name alone; handle that case separately.

## 5. Platform-neutral pseudologic

```text
FOR each target_account + source_ip:
    COUNT EventID 4625
      WHERE LogonType = 3
      WITHIN rolling 5-minute window

    IF failed_count >= 3:
        SEARCH for EventID 4624
          WHERE LogonType = 3
            AND target_account matches
            AND source_ip matches
            AND timestamp is within 10 minutes
              after the threshold is reached

        IF matching success exists:
            ALERT: Repeated failed network logons
                   followed by successful network logon
```

This is a detection specification, not executable SPL, KQL, or a deployed SIEM rule.

## 6. Validation against this lab

The collected Windows event timeline contains three clusters of failed network logons followed by successful network logons for the test account. The recorded clusters are:

- 10:20:56–10:21:07
- 11:02:29–11:02:42
- 11:18:50–11:19:05

The evidence summary records 11 failed logons across these clusters, followed by successful logons. The investigation also identified the same lab source address and test account in the relevant authentication records.

**Validation result:** The observed sequence is consistent with the proposed detection conditions.

**Validation limitation:** This was a manual comparison against collected event evidence. The logic has not been executed in a SIEM, tested against a representative benign dataset, or performance-tested. The precise relationship between every Kali test action and every Windows event is not claimed.

## 7. False positives and tuning

Potential benign causes include:

- A user repeatedly entering an incorrect password before a successful login.
- A misconfigured service or scheduled task.
- A legitimate administrator or support workflow.
- Shared systems or NAT environments where many users appear behind one source address.

Tuning considerations:

- Establish a baseline for normal failed logon volume.
- Consider account criticality and destination system sensitivity.
- Maintain carefully reviewed exceptions for known services or automation; do not broadly suppress accounts or source addresses.
- Alert separately on high-volume failures without a subsequent success, because the absence of a success does not make the activity harmless.

## 8. Analyst triage

When the detection fires:

1. Confirm the target account, source address, destination host, and time window.
2. Review the individual 4625 records and their failure status/substatus.
3. Confirm that the 4624 matches the same account and source, and inspect its logon type and authentication package.
4. Check whether the activity is expected for the user, host, and business process.
5. Review related events such as 4648, 4672, and 4634 where they add useful context.
6. Escalate according to the organisation's incident-response process if the activity is unauthorised or affects a sensitive account.

Do not conclude that an account was compromised from this pattern alone.

## 9. ATT&CK mapping

- **T1110 — Brute Force**
- **T1110.001 — Password Guessing**

This mapping describes the simulated behaviour represented in the lab evidence; it does not imply malicious intent by the lab operator.

## 10. Current status

- Detection objective and logic documented.
- Threshold manually checked against the lab timeline.
- No SIEM deployment or automated rule execution performed.
- Screenshot evidence and final repository quality review remain pending.
