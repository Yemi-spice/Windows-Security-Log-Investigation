# Windows Security Log Investigation

## Project overview

A hands-on blue-team project focused on examining Windows Security event logs, understanding authentication activity, correlating evidence, and producing a structured SOC investigation report.

This project is conducted in a controlled personal lab. Findings will be based on observed evidence; simulated activity will be clearly labelled.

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

## Planned repository structure

- `documentation/` — lab notes, event analysis, timeline, and lessons learned
- `evidence/screenshots/` — sanitized screenshots
- `evidence/exported-events/` — sanitized event exports where appropriate
- `reports/` — final investigation report

## Evidence and safety

- Do not publish passwords, tokens, personal data, or other secrets.
- Review exported event logs before publishing; logs may contain usernames, machine names, IP addresses, and other identifying details.
- Preserve original evidence privately and publish only appropriately sanitized copies.
- Distinguish observed events from activity intentionally generated for testing.
- Record uncertainties and limitations rather than guessing.

## Project status

**In progress — environment baseline established.** Authentication event collection and analysis have not yet been completed.

## Tools

- Windows Event Viewer
- Windows PowerShell
- Sysmon (service confirmed running; event collection and configuration to be validated)

## Author

Adeyemi — [GitHub profile](https://github.com/Yemi-spice)
