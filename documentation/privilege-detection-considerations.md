# Project 1.3 — Detection and Monitoring Considerations

## Purpose

This document records defensive monitoring ideas derived from the process-creation and special-privilege review. These are recommendations only; no SIEM rule was deployed or tested for this project.

## Event ID 4688 — Unusual process creation

Prioritize investigation when multiple contextual indicators occur together, such as:

- A process executing from an unexpected user-writable or temporary location.
- An unusual or unexpected parent-child process relationship.
- A privileged account launching an unexpected executable.
- A command line inconsistent with the expected role of the process.
- A process with an unexpected signature, hash, or prevalence in the environment.

A process name or SYSTEM token alone should not trigger a malicious classification. Validate the executable path, publisher/signature, hash, parent process, command line, account, and surrounding events.

## Event ID 4672 — Special privileges

Use Event ID 4672 as context rather than a standalone alert. Prioritize review when:

- The account receiving privileges is unexpected for the host or workload.
- The Logon ID correlates with an unusual interactive or remote logon.
- The same session is associated with unexpected process execution or account/group changes.
- The activity conflicts with the account's normal role or approved administrative activity.

Correlate the Subject Logon ID with relevant 4624 records and process telemetry where available. Built-in SYSTEM and service identities commonly receive privileges required for operating-system functions.

## Event ID 4697 — Service installation

Where auditing is enabled, investigate unexpected service-installation events. Correlate Security Event ID 4697 with System Event ID 7045 and supporting process-creation telemetry, then validate the service name, executable path, service account, publisher, and approved change record.

No 4697 event was present in the records queried for this project. This detection opportunity was therefore not validated against a service-installation example.

## Validation status

| Analytic idea | Status |
|---|---|
| Contextual review of process creation (4688) | Manually reviewed against supplied records |
| Contextual review of privileged logons (4672) | Manually reviewed against supplied records |
| Service-installation monitoring (4697 / 7045) | Recommended; no matching 4697 example available |
| SIEM deployment and testing | Not performed |

## Limitations

The supplied event sample is limited. Command lines were blank in the reviewed 4688 records, binary signatures and hashes were not independently checked, and startup correlation was not confirmed. Thresholds or automated rules should not be inferred from this small sample.
