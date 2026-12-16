# Project 1.5 — Phishing Email Investigation & Threat Analysis

## Case 005 — Fictional Email Evidence

> **Exercise artifact:** Synthetic email created for a controlled SOC phishing-analysis exercise. It is not a real message and was not delivered to or received from any organisation.

## Case metadata

| Field | Value |
|---|---|
| Case ID | 005 |
| Case title | Suspicious Account Verification Email |
| Case type | Phishing analysis |
| Initial exercise priority | Medium |
| Status | Analysis completed |
| Evidence type | Fictional email body and fabricated header excerpt |
| Exercise date | 10 December 2026 |

## Email body

**Subject:** Account Verification Required

**From:** Account Support <support@secure-account.example>  
**To:** employee@company.example  
**Date:** 10 December 2026, 09:42 UTC

> Hello,
>
> We detected an unusual sign-in attempt on your account. To prevent temporary account restrictions, please complete your account verification.
>
> **Verification deadline: 24 hours.**
>
> Verify Your Account: `hxxps://secure-account.example/verify`
>
> If you have already verified your account, you can ignore this message.
>
> Regards,  
> Account Security Team

The URL is deliberately defanged. Do not attempt to visit it.

## Fabricated header excerpt

The following values were invented for the exercise. They are not extracted from a real message.

```text
From: Account Support <support@secure-account.example>
Reply-To: account-help@secure-account.example
Return-Path: bounce@mailer.secure-account.example
Message-ID: <verify-83921@mailer.secure-account.example>
Received-SPF: None
Authentication-Results:
  spf=none
  dkim=none
  dmarc=none
```

## Handling notes

- The `.example` top-level domain is reserved for documentation and examples.
- All mailbox names, domains, message content, timestamps, and header values above are fictional.
- No live URL, attachment, executable, credential-harvesting page, or real recipient was used.
- The sample does not establish that a real organisation was impersonated.
- The header excerpt is illustrative, not a complete raw RFC 5322 message with a trustworthy Received chain.

## Evidence integrity and scope

This artifact records exactly what was presented during the exercise. It must not be represented as an original email, a captured phishing message, or evidence from a production mailbox.
