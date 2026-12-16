# Phishing Email Investigation & Threat Analysis

## SOC Investigation Report — Case 005

## 1. Executive summary

Case 005 was a controlled phishing-analysis exercise involving a fictional account-verification email. The message used a 24-hour deadline, threatened temporary account restrictions, made a vague unusual-sign-in claim, and directed the recipient to an unverified generic-looking domain.

The supplied header excerpt contained no positive SPF, DKIM, or DMARC result. These were reported as `none`, not as explicit failures. The sender and routing identifiers shared the same parent domain or a subdomain; therefore, the excerpt does not support a claim that they were unrelated domains.

**Final assessment: Likely phishing (exercise scenario).** The combined social-engineering indicators and unverified verification destination justify the assessment, but malicious intent was not independently confirmed. No real message, organisation, user, or live infrastructure was involved.

## 2. Case details

| Field | Value |
|---|---|
| Case ID | 005 |
| Title | Suspicious Account Verification Email |
| Category | Phishing analysis |
| Initial exercise priority | Medium |
| Final disposition | Likely phishing — fictional exercise |
| Status | Analysis completed |
| Analysis method | Static review of supplied email body and fabricated header excerpt |
| Environment | Controlled educational exercise |
| Date | 10 December 2026 |

The initial Medium priority was an exercise triage label, not a measured production incident severity. No recipient impact or business impact was established.

## 3. Scope and methodology

The review covered:

- Email subject, greeting, wording, urgency, and requested action.
- Visible From and Reply-To addresses.
- Supplied Return-Path and Message-ID values.
- The reported SPF, DKIM, and DMARC results.
- Static inspection of the displayed URL.

The review did not involve opening the URL, accessing a mailbox, querying live DNS, checking threat-intelligence services, inspecting a real mail gateway, or examining a real recipient's account.

## 4. Key findings

### Finding 1 — Urgency and account-restriction pressure

**Evidence:** The message imposed a 24-hour verification deadline and warned of temporary account restrictions.

**Analysis:** This creates pressure to act quickly and is consistent with common phishing social-engineering patterns. It is not conclusive in isolation.

### Finding 2 — Vague account-security claim

**Evidence:** The message referred to an unusual sign-in but supplied no specific time, device, location, or independently verifiable event reference.

**Analysis:** The recipient is given no useful detail with which to validate the claim. Independent verification would be appropriate.

### Finding 3 — Unverified sender and destination

**Evidence:** The visible sender and verification link use `secure-account.example`. No named organisation or verified official domain was supplied for comparison.

**Analysis:** The domain's legitimacy and relationship to the claimed service cannot be established from the message alone. It is not possible to confirm typosquatting without a legitimate comparison domain.

### Finding 4 — Authentication results are inconclusive

**Evidence:** The fabricated header excerpt reports SPF, DKIM, and DMARC as `none`.

**Analysis:** These are not explicit fail results. The excerpt does not demonstrate successful authentication, but it also does not prove that the checks failed or that DNS records are absent. A real case would require complete original headers and trusted receiving-system results.

### Finding 5 — Header-domain differences require context

**Evidence:** From and Reply-To use different mailbox names at `secure-account.example`; Return-Path and Message-ID use `mailer.secure-account.example`.

**Analysis:** These values are not wholly unrelated. The Return-Path and Message-ID use a subdomain of the From domain. This arrangement is not inherently malicious; ownership and authorisation would need to be validated in a real investigation.

## 5. Timeline

| Sequence | Activity |
|---|---|
| 1 | Fictional email sample presented for analysis. |
| 2 | Content reviewed for urgency, threats, generic wording, and vague claims. |
| 3 | Sender, Reply-To, Return-Path, and Message-ID fields reviewed. |
| 4 | SPF, DKIM, and DMARC excerpt assessed with the distinction between `none` and `fail`. |
| 5 | Defanged URL reviewed statically; no navigation or live lookup performed. |
| 6 | Evidence weighed and final exercise disposition recorded. |

The email's displayed date is part of the fabricated sample, not proof of a real delivery event.

## 6. Final disposition and confidence

**Disposition: Likely phishing — fictional exercise.**

The combined urgency, threat of account restriction, vague sign-in claim, and unverified destination support a likely-phishing assessment. The supplied authentication results do not independently confirm maliciousness, and no live domain or infrastructure validation was performed.

**Confidence:** Moderate for the exercise classification, limited by the deliberately synthetic evidence and absence of independent verification. This is not a confirmed real-world phishing incident.

## 7. Recommended actions in a real organisation

If an equivalent message were reported in a production environment:

1. Advise the recipient not to use the message's link or reply to the sender.
2. Verify the claimed security event through the organisation's known official website, application, help desk, or another independently verified channel.
3. Preserve the original message and full headers for analysis.
4. Submit the message to the organisation's approved phishing-reporting process.
5. Have the mail/security team review message trace, authentication results, URL/domain reputation, and other recipients.
6. If delivery is confirmed malicious, follow the organisation's approved process for searching for and removing matching messages, blocking indicators where justified, and assessing affected accounts.
7. If a user interacted with the message, follow the organisation's incident-response process to assess exposure and take proportionate account-protection steps.

These are recommendations only. No message quarantine, blocking, account reset, containment, or production response action was performed in this exercise.

## 8. Limitations

- The email body and all header values were fabricated for this exercise.
- The `.example` domain is reserved for documentation and is not a live phishing destination.
- No original raw email or complete Received chain was available.
- No SPF/DKIM/DMARC DNS validation or trusted mail-gateway verification was performed.
- No domain registration, DNS, certificate, hosting, reputation, or threat-intelligence checks were performed.
- No legitimate brand domain was supplied, so typosquatting was not established.
- No recipient interaction, delivery, compromise, or business impact occurred or was evidenced.
- The final verdict is an educational assessment of the fictional sample, not a finding about a real incident.

## 9. Lessons learned

1. Phishing assessments should be based on multiple indicators, not one suspicious-looking feature.
2. Header interpretation requires precision: `none` is not the same as `fail`.
3. A Reply-To difference or subdomain in a Return-Path is a reason to validate, not automatic proof of spoofing.
4. Message-ID values do not authenticate the sender.
5. Domain impersonation claims require a known legitimate domain for comparison.
6. A defensible report distinguishes observed evidence, analyst interpretation, confidence, limitations, and recommended actions.
7. A likely-phishing verdict can be appropriate even when the available evidence does not justify calling the case confirmed.

## 10. Case closure

The fictional sample has been reviewed and documented. The exercise is closed with a **likely phishing** disposition. No real-world incident response was initiated or required.
