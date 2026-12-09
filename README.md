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

## Repository structure

- `documentation/` — lab notes, event analysis, timeline, detection logic, and lessons learned
- `evidence/screenshots/` — project screenshots
- `evidence/exported-events/` — event exports used for analysis
- `reports/` — final investigation report

## Project status

**Investigation and detection logic documented — screenshot evidence and final quality review pending.** Environment baseline, audit-policy review, authentication-event analysis, timeline, investigation report, and a platform-neutral detection specification are documented. Detection logic was manually checked against the lab timeline; it has not been deployed or executed in a SIEM.

## Tools

- Windows Event Viewer
- Windows PowerShell
- Sysmon (service confirmed running; event collection and configuration to be validated)

## Author

Adeyemi — [GitHub profile](https://github.com/Yemi-spice)
