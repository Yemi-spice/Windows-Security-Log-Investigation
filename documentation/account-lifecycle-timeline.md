# Account Lifecycle Investigation Timeline

**Date:** 9 December 2026  
**Environment:** Controlled Windows lab  
**Target:** Generalized test account

## Timeline

The following account-management events were recorded around 10:18:42 AM. The events share the same subject Logon ID, linking them to the same subject logon session.

| Event ID | Recorded activity | Evidence-based interpretation |
|---|---|---|
| 4720 | Account created | New test account created. Initial state: disabled; Password Not Required enabled. |
| 4722 | Account enabled | Test account changed to enabled state. |
| 4724 | Password reset attempted | A reset attempt was recorded against the test account. |
| 4732 | Added to local group | Test account added to BUILTIN\Users. |
| 4738 | Account changed | Password Last Set updated; account enabled; Password Not Required disabled. |

## Correlation notes

- The subject account and subject Logon ID are consistent across all five events.
- Event 4738 records Password Last Set as 9 December 2026, 10:18:42 AM.
- The shared timestamp does not justify claiming a precise ordering between all actions.
- The 4732 destination is the local Users group, not the local Administrators group.

## Timeline conclusion

The records show a coherent account-provisioning sequence: creation, activation, password-related configuration, and standard local group membership. In this lab, the activity is consistent with test-account setup. If encountered unexpectedly in an enterprise environment, it should be checked against an approved change or account-provisioning request.
