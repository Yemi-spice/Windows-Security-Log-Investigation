# Windows Audit Policy Assessment

## Objective

Review the existing Windows Advanced Audit Policy configuration and identify which security activities are currently audited.

## Assessment results

The following subcategories were observed as enabled:

| Category | Subcategory | Current setting |
|---|---|---|
| System | System Integrity | Success and Failure |
| System | Other System Events | Success and Failure |
| System | Security State Change | Success |
| Logon/Logoff | Logon | Success and Failure |
| Logon/Logoff | Logoff | Success |
| Logon/Logoff | Account Lockout | Success |
| Logon/Logoff | Special Logon | Success |
| Logon/Logoff | Network Policy Server | Success and Failure |
| Policy Change | Authentication Policy Change | Success |
| Policy Change | Audit Policy Change | Success |
| Account Management | User Account Management | Success |
| Account Management | Security Group Management | Success |

All other subcategories displayed in the captured command output were set to **No Auditing**.

## SOC-relevant observations

- Logon success and failure auditing is enabled, supporting review of interactive and other logon activity recorded by Windows.
- Logoff success, account lockout success, and special logon success auditing are enabled.
- User-account and security-group management success auditing is enabled, supporting review of selected account and group changes.
- Process Creation and Process Termination auditing are not enabled under Detailed Tracking.
- Credential Validation and Kerberos authentication-related subcategories are not enabled under Account Logon.
- Object Access and Privilege Use subcategories are not enabled in the observed policy.
- Several Policy Change and System subcategories are also not enabled.

## Assessment

The current policy provides a useful starting point for authentication and account-management investigations. However, the absence of process-creation auditing limits the process-execution evidence available in the Security log. The absence of selected Account Logon auditing also limits visibility into credential-validation and Kerberos-related activity.

These settings describe the configuration observed during this assessment. They do not establish that an incident occurred, nor do they prove that every relevant event is present in the Security log. Event availability must be validated by querying the log.

## Evidence source

Command executed in an elevated PowerShell session:

```powershell
auditpol /get /category:*
```

The results above are a structured summary of the command output. No host-specific identifiers or raw event records are included.

## Next steps

1. Query the Security log for representative authentication and account-management event IDs.
2. Review selected event fields and correlate related records.
3. Build an evidence-based timeline and investigation report from observed events.

## Status

Audit policy reviewed. No audit-policy settings were changed during this assessment.
