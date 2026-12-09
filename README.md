# Windows Security Log Investigation

## Project overview

A hands-on blue-team project focused on examining Windows Security event logs, understanding authentication activity, correlating evidence, and producing a structured SOC investigation report.

Findings will be based on observed evidence; simulated activity will be clearly labelled.

## Objectives

- Establish and document the Windows lab environment.
- Examine Windows authentication and account-related events.
- Interpret relevant event fields and logon context.
- Build an evidence-backed incident timeline.
- Document findings, limitations, and appropriate recommendations.

## Lab environment

See [Lab Environment](documentation/lab-environment.md).

## Investigation scope

Initial event IDs of interest:

| Event ID | Description | Investigation purpose |
|---|---|---|
| 4624 | An account was successfully logged on | Establish successful logon context |
| 4625 | An account failed to log on | Review authentication failures |
| 4648 | A logon was attempted using explicit credentials | Examine explicit credential use |
| 4672 | Special privileges assigned to a new logon | Review privileged logon context |
| 4634 | An account was logged off | Correlate session activity |

An event ID alone does not prove malicious activity. Conclusions will require context and corroborating evidence.

## Detection engineering

See [Detection Engineering](documentation/detection-engineering.md) for the proposed repeated-failures-followed-by-success detection logic, correlation fields, threshold, false-positive considerations, and manual validation limitations.

## Project 1.2 — Windows Account Lifecycle Investigation

A focused investigation of local account creation, enablement, password-related changes, and local group membership.

- [Account lifecycle event analysis](documentation/account-lifecycle-analysis.md)
- [Account lifecycle timeline](documentation/account-lifecycle-timeline.md)
- [Proposed account lifecycle detection logic](documentation/account-lifecycle-detection.md)
- [SOC investigation report](reports/account-lifecycle-investigation-report.md)

The reviewed events (4720, 4722, 4724, 4732, and 4738) were associated with the same subject Logon ID. The test account was added to the local Users group. The evidence is consistent with controlled lab account setup and does not establish compromise or administrator privileges. The detection logic is a design specification, not a deployed SIEM rule.

## Repository structure

- `documentation/` — lab notes, event analysis, timelines, detection logic, and lessons learned for both investigations
- `evidence/screenshots/` — project screenshots
- `evidence/exported-events/` — event exports used for analysis
- `reports/` — final investigation report

## Project status

**Project 1.1:** Core investigation and detection logic documented; screenshot evidence and final quality review remain pending. The detection specification was manually checked against the lab timeline but was not deployed in a SIEM.\n\n**Project 1.2:** Account lifecycle event analysis, timeline, proposed detection logic, and SOC report documented. The analytic is a design specification and has not been deployed or executed in a SIEM.

## Tools

- Windows Event Viewer
- Windows PowerShell
- Sysmon (service confirmed running; event collection and configuration to be validated)

## Author

Adeyemi — [GitHub profile](https://github.com/Yemi-spice)
