# Lessons Learned

## Technical lessons

- Event ID 4625 provides useful authentication-failure context, especially when status and substatus values are reviewed.
- Logon Type 3 identifies network logon activity and helps distinguish it from interactive sign-ins.
- Event ID 4624 provides the context needed to review successful authentication after failures.
- Authentication package details matter: the successful event identified NTLM V1, a legacy protocol that should be assessed separately.
- Correlating account, source, logon type, result codes, and timestamps is more reliable than interpreting an event ID in isolation.

## Investigation lessons

- A sequence of failed logons followed by a success deserves investigation, but is not automatic proof of compromise.
- Tool output and endpoint telemetry provide complementary evidence.
- Time-zone differences and clock alignment can complicate correlation. Record the time zone and preserve uncertainty rather than forcing an exact match.
- Different source ports can occur across separate connections; they should not be used alone to identify an actor.
- Findings should distinguish directly observed facts from analyst interpretation.

## Improvements for a future investigation

- Record synchronized timestamps and time zones before testing.
- Capture the exact start and end times of each test run.
- Preserve selected event details with relevant fields for repeatable analysis.
- Validate the audit policy needed for the event types under investigation.
- Develop and test alert logic for repeated failures followed by a successful logon.
- Review legacy authentication use and document compatibility requirements before recommending protocol changes.

## Project outcome

This exercise demonstrated how controlled password-guessing activity against SMB can be investigated using Windows Security events and supporting tool output. It improved the ability to interpret authentication telemetry, correlate evidence, document limitations, and write a defensible SOC investigation report.
