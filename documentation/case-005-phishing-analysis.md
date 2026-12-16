# Project 1.5 — Phishing Email Investigation & Threat Analysis

## Case 005 — Indicator and Header Assessment

## 1. Purpose and scope

This document records the static analysis of a fictional account-verification email. The objective was to identify suspicious characteristics, assess what the supplied header excerpt can establish, and reach a proportionate analyst disposition.

This was a learning exercise. No real mailbox, organisation, user, sender infrastructure, or live URL was investigated.

## 2. Email-content assessment

| Observation | Assessment | Evidential weight / limitation |
|---|---|---|
| A 24-hour verification deadline | Creates urgency and may pressure a recipient into acting without independent verification. | Suspicious social-engineering indicator; urgency alone is not proof. |
| Threat of temporary account restrictions | Uses a potential negative consequence to encourage compliance. | Suspicious, particularly because the message gives no verifiable incident details. |
| Generic greeting and signature | The message does not identify the recipient or a specific service/account. | Weak-to-moderate contextual indicator; legitimate bulk notices can also use generic greetings. |
| Vague unusual-sign-in claim | No device, location, time, or independently verifiable sign-in reference is provided. | Reduces credibility and makes independent validation necessary. |
| Verification link | The link directs to a generic-looking domain not tied to a verified organisation in the exercise. | Requires domain ownership and brand relationship checks; no live infrastructure lookup was performed. |
| Awkward / unclear wording | The message uses broad, non-specific language rather than a clear account-security notice. | Supporting indicator, not decisive by itself. |

## 3. Sender and header assessment

### From and Reply-To

- From: `support@secure-account.example`
- Reply-To: `account-help@secure-account.example`

The local parts differ, but both addresses use the same domain, `secure-account.example`. This is a difference worth noting, not proof of a domain mismatch. A separate Reply-To address can be legitimate; its ownership and authorisation would need independent verification.

### Return-Path and Message-ID

- Return-Path: `bounce@mailer.secure-account.example`
- Message-ID domain: `mailer.secure-account.example`

Both use the `mailer.secure-account.example` subdomain. This is not, by itself, an inconsistency with the From domain: it is a subdomain of `secure-account.example`. Return-Path and Message-ID values can be useful context, but neither independently authenticates the visible sender. Message-ID values can also be constructed by the sending system and should not be treated as proof of legitimacy.

### SPF, DKIM, and DMARC

The supplied excerpt reports:

- SPF: `none`
- DKIM: `none`
- DMARC: `none`

These values mean that the excerpt provides no positive pass or explicit fail result for these mechanisms. **They must not be described as SPF, DKIM, and DMARC failures.** A `none` result does not, by itself, prove that the domain lacks DNS records or that the message is malicious.

A real investigation would preserve the complete raw headers and inspect the trusted receiving system's Authentication-Results, relevant Received chain, and contemporaneous DNS/authentication configuration. Those checks were not available in this exercise.

## 4. URL assessment

Supplied defanged URL:

`hxxps://secure-account.example/verify`

Static observations:

- The hostname is generic and has no verified relationship to a named organisation in the exercise.
- The `/verify` path is consistent with the account-verification story, but path wording alone is not evidence of maliciousness.
- The hostname uses the reserved `.example` domain, so it is not a live public destination.
- No DNS, registration, certificate, hosting, reputation, redirect, or page-content checks were performed.

The domain cannot be labelled confirmed typosquatting: there is no verified legitimate brand domain in the evidence against which to compare it. The defensible description is **unverified, generic sender/link domain**.

## 5. Evidence-based assessment

The strongest indicators are the combination of pressure to act within 24 hours, a threat of account restriction, vague claims about an unusual sign-in, and a verification destination with no established relationship to a named service.

The header excerpt adds uncertainty rather than authentication proof. In particular, the reported `none` values are not failures, and the From, Reply-To, Return-Path, and Message-ID domains are not wholly unrelated: they share the same parent domain or its subdomain.

No single observation proves phishing. The combined message design and unverified destination support a **likely phishing** assessment within the fictional scenario.

## 6. What would be required to increase confidence in a real case

1. Obtain the original message as an attached `.eml` or equivalent export from the mail platform, preserving full headers.
2. Validate the claimed organisation's official domain using a trusted source independent of the message.
3. Review the trusted mail gateway's authentication results and message trace.
4. Check domain registration, DNS, certificate, hosting, and reputation using approved defensive sources, without visiting a suspicious destination from a normal user workstation.
5. Correlate with mail-gateway detections, other recipients, user reports, and any verified sign-in/security events.
6. Record each result with its source, timestamp, and limitations.

None of these additional checks is claimed to have been performed for this fictional exercise.

## 7. Analyst learning points

- Separate observations from conclusions.
- Do not treat `none` as equivalent to `fail` in SPF, DKIM, or DMARC.
- Compare domains accurately; a different local part or subdomain is not automatically a domain mismatch.
- A Message-ID is not a sender-authentication mechanism.
- Do not claim typosquatting without a verified legitimate domain for comparison.
- Keep the verdict proportionate to the evidence and clearly state unperformed checks.
