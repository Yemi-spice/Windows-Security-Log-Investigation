# Account Lifecycle Detection Logic

## Detection objective

Identify a burst of account-management activity that may indicate unexpected local account provisioning or modification.

This is a proposed, platform-neutral analytic based on Windows Security events. It has not been deployed or executed in a SIEM.

## Relevant events

| Event ID | Activity |
|---|---|
| 4720 | Account created |
| 4722 | Account enabled |
| 4724 | Password reset attempted |
| 4732 | Member added to a security-enabled local group |
| 4738 | Account changed |
| 4725 | Account disabled |
| 4726 | Account deleted |
| 4733 | Member removed from a security-enabled local group |
| 4740 | Account locked out |

## Proposed analytic

Generate an account-lifecycle review alert when the same target account has multiple account-management events within a short period, especially when:

1. Event 4720 creates the account.
2. Event 4722 enables the account.
3. Event 4724 records a password-reset attempt or Event 4738 records a password-last-set change.
4. Event 4732 records addition to a local security-enabled group.

**Suggested initial correlation window:** 10 minutes.

Correlate using the target account SID or normalized target account name, host, event timestamp, and subject Logon ID where available. Do not rely on the account name alone.

## Context and severity

- Treat this as an investigation lead, not proof of compromise.
- A local Users group addition is not equivalent to local Administrators membership.
- Raise priority when the destination group is privileged, the account creator is unexpected, the activity occurs outside an approved change window, or the account subsequently authenticates from an unusual source.
- Reduce priority when the sequence matches documented provisioning or an approved lab exercise.

## Analyst triage

1. Confirm the target account and the actor responsible for the change.
2. Correlate the event IDs using host, target account, subject, and Logon ID.
3. Identify the exact destination group and determine whether it grants elevated privileges.
4. Review account attributes, including enabled state and Password Not Required.
5. Check for subsequent successful logons, unusual source systems, and related privilege changes.
6. Validate the activity against an approved request or change record.
7. Document the evidence and disposition.

## Validation status and limitations

The observed lab sequence included events 4720, 4722, 4724, 4732, and 4738 for one test account. The events shared the same subject Logon ID. The destination group was BUILTIN\Users.

This validates that the proposed correlation pattern can describe the observed event sequence. It does **not** validate a running detection rule, alert delivery, SIEM query syntax, or production performance. Thresholds and time windows require tuning against normal account-provisioning activity.

## ATT&CK context

The event sequence is account-management activity. Map to an ATT&CK technique only when the surrounding behavior supports a specific adversarial interpretation; these events alone do not establish an ATT&CK tactic or technique.
