# SOC Investigation Report: Windows Account Lifecycle Activity

## 1. Executive summary

A controlled review of Windows Security logs identified a sequence of local account-management events involving creation, activation, password-related changes, and local group membership assignment for a test account.

The events were associated with the same subject Logon ID. The account was added to the local **Users** group, not the local Administrators group. The activity is consistent with test-account setup in the lab. No conclusion of malicious activity or compromise is supported by the reviewed evidence.

## 2. Investigation details

- **Environment:** Controlled Windows lab
- **Date:** 9 December 2026
- **Activity window:** Around 10:18:42 AM
- **Log source:** Windows Security
- **Events reviewed:** 4720, 4722, 4724, 4732, 4738
- **Target:** Generalized test account

## 3. Key findings

| Event ID | Finding | Assessment |
|---|---|---|
| 4720 | Account created initially disabled, with Password Not Required enabled | Notable initial configuration |
| 4722 | Account enabled | Account activation confirmed |
| 4724 | Password reset attempt recorded | Reset attempt observed |
| 4732 | Account added to BUILTIN\Users | Standard local group membership; not administrator membership |
| 4738 | Password Last Set updated; account enabled; Password Not Required disabled | Supports an account/password configuration change |

All five records contained the same subject Logon ID, supporting attribution to the same subject logon session. Event 4738 recorded Password Last Set as 9 December 2026, 10:18:42 AM.

## 4. Impact assessment

The records demonstrate that the test account was created and configured for use. The initial Password Not Required setting was a security concern, although the later 4738 event showed that setting disabled.

No reviewed event in this evidence set shows that the account was added to the local Administrators group. The reviewed records also do not establish unauthorized use, data access, persistence, or compromise.

## 5. Recommended actions

For an equivalent event sequence in a production environment:

1. Confirm that account creation and configuration were authorized.
2. Verify that the account has a legitimate owner and business purpose.
3. Confirm that password requirements align with organizational policy.
4. Review all group memberships, especially privileged local groups.
5. Review subsequent logon events and source systems for unexpected activity.
6. Disable or remove an account only when its unauthorized status has been established and the response is approved.

## 6. Detection opportunity

A proposed analytic is documented in [Account Lifecycle Detection Logic](../documentation/account-lifecycle-detection.md). It correlates account creation, enablement, password-related changes, and local group membership events within a suggested 10-minute window.

The analytic is a design specification only. It has not been deployed or tested in a SIEM.

## 7. Conclusion and disposition

**Disposition: Informational — controlled lab activity.**

The observed events form a consistent account-provisioning sequence. The evidence is suitable for demonstrating Windows account lifecycle investigation and event correlation. It does not support classifying the activity as a confirmed security incident.

## 8. Evidence limitations

- The event records share a timestamp and subject Logon ID, but do not establish a reliable ordering among every individual action.
- Event 4724 records a reset attempt. Event 4738's Password Last Set field provides supporting evidence of a password-state update.
- Only the local Users group addition was observed in the supplied event.
- No SIEM deployment, automated alert, or production validation was performed.
