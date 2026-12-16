# Windows Security Log Investigation

## Project overview

A hands-on blue-team project focused on examining Windows Security event logs, understanding authentication activity, correlating evidence, and producing structured SOC investigation reports.

Findings are based on observed evidence; simulated activity is clearly labelled.

## Objectives

- Establish and document the Windows lab environment.
- Examine Windows authentication, account, process, and privilege events.
- Interpret relevant event fields and logon context.
- Build evidence-backed investigation timelines.
- Document findings, limitations, and appropriate defensive recommendations.

## Lab environment

See [Lab Environment](documentation/lab-environment.md).

## Project 1.1 — Windows Security Log Investigation

Investigation of authentication activity observed during a controlled SMB password-guessing simulation.

- [Event analysis](documentation/event-analysis.md)
- [Detection engineering](documentation/detection-engineering.md)
- [Investigation report](reports/investigation-report.md)

The evidence showed repeated failed network logons and successful network authentication for a lab test account. The successful logon used NTLM V1. Exact one-to-one timestamp correlation with each test execution was not established. This was a controlled lab simulation, not a real-world compromise. The proposed detection logic is a design specification and was not deployed in a SIEM.

## Project 1.2 — Windows Account Lifecycle Investigation

Review of local account creation, enablement, password-related changes, and local group membership.

- [Account lifecycle event analysis](documentation/account-lifecycle-analysis.md)
- [Account lifecycle timeline](documentation/account-lifecycle-timeline.md)
- [Proposed account lifecycle detection logic](documentation/account-lifecycle-detection.md)
- [SOC investigation report](reports/account-lifecycle-investigation-report.md)

The reviewed events (4720, 4722, 4724, 4732, and 4738) were associated with the same subject Logon ID. The test account was added to the local Users group. The evidence is consistent with controlled lab account setup and does not establish compromise or administrator privileges. The detection logic is a design specification, not a deployed SIEM rule.

## Project 1.3 — Windows Privilege and Process Activity

Review of process creation, special-privilege assignments, and service-installation telemetry.

- [Privilege and process analysis](documentation/privilege-process-analysis.md)
- [Investigation timeline](documentation/privilege-investigation-timeline.md)
- [Detection and monitoring considerations](documentation/privilege-detection-considerations.md)
- [SOC investigation report](reports/privilege-investigation-report.md)

The sampled 4688 records showed standard Windows processes and plausible parent-child relationships. The 4672 events related to SYSTEM and NETWORK SERVICE. No 4697 records were returned by the Security log query. The available evidence is consistent with benign operating-system/service activity; no suspicious process execution or privilege abuse was established. The 4697 result is a limitation of the reviewed data, not proof that no service was installed. Monitoring recommendations are proposals only and were not deployed in a SIEM.

## Project 1.4 — SOC Alert Triage and Process Investigation

A simulated alert-triage exercise using actual Sysmon Event ID 1 telemetry and a Windows process inventory query. The review examined a high-integrity PowerShell process and its reported RuntimeBroker parent relationship.

- [Case 004 alert triage record](documentation/case-004-alert-triage.md)
- [Process correlation analysis](documentation/case-004-process-correlation.md)
- [Evidence timeline](documentation/case-004-timeline.md)
- [SOC investigation report](reports/case-004-soc-investigation-report.md)

**Disposition:** Inconclusive; no malicious activity established. The PowerShell event was generated during the analyst's own lab investigation. RuntimeBroker was identified as the reported parent, and the current process query showed PID 2524 running from the expected System32 path. However, the corresponding RuntimeBroker creation event was not found in the 500 most recent Sysmon Event ID 1 records searched. No genuine EDR/SIEM alert was received; the alert hypothesis was created for this exercise. No containment or production response action was performed.

## Project 1.5 — Phishing Email Investigation & Threat Analysis

A controlled analysis of a fictional account-verification email. The exercise reviews social-engineering indicators, sender and routing fields, authentication-result interpretation, and a defanged URL.

- [Fictional email evidence](evidence/phishing-samples/case-005-fictional-email.md)
- [Phishing indicator and header assessment](documentation/case-005-phishing-analysis.md)
- [SOC investigation report](reports/case-005-phishing-investigation-report.md)

**Disposition:** Likely phishing within the fictional exercise. The message used urgency, account-restriction pressure, vague sign-in claims, and an unverified generic-looking destination. The supplied SPF, DKIM, and DMARC values were `none`, not explicit failures. Header domains shared the same parent domain or a subdomain; no unrelated-domain mismatch was established. No live URL, DNS, reputation, or threat-intelligence checks were performed. This was not a real incident.

## Repository structure

- `documentation/` — lab notes, event analysis, timelines, detection logic, and monitoring considerations
- `evidence/screenshots/` — project screenshots
- `evidence/exported-events/` — event exports used for analysis
- `evidence/phishing-samples/` — synthetic email artifacts used in phishing-analysis exercises
- `reports/` — final investigation reports

## Project status

- **Project 1.1:** Core investigation and detection logic documented; screenshot evidence and final quality review remain pending. Detection specification manually checked against the lab timeline; not deployed in a SIEM.
- **Project 1.2:** Account lifecycle analysis, timeline, proposed detection logic, and SOC report documented. Analytic not deployed or executed in a SIEM.
- **Project 1.3:** Process and privilege review, timeline, monitoring considerations, and SOC report documented. Findings are likely benign; no suspicious activity established. No SIEM analytic deployed or tested.
- **Project 1.4:** Case 004 triage record, process correlation, timeline, and SOC report documented. Simulated alert hypothesis; no malicious activity established. No genuine EDR/SIEM alert or production response action.
- **Project 1.5:** Fictional phishing email, indicator/header assessment, and SOC report documented. Likely-phishing exercise disposition; no live infrastructure checks or real-world incident response.

## Tools

- Windows Event Viewer
- Windows PowerShell
- Sysmon (service and Event IDs 1, 3, and 11 confirmed during this exercise)

## Author

Adeyemi — [GitHub profile](https://github.com/Yemi-spice)
