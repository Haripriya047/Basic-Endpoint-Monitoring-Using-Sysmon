Sysmon Event ID Reference

This document explains the Sysmon event IDs monitored in the endpoint security project.

Event ID| Event Name| Security Purpose
1| Process Creation| Monitors newly created processes and execution details.
3| Network Connection| Records network connections initiated by processes.
11| File Create| Monitors file creation activities.
13| Registry Value Set| Records registry value modifications.
22| DNS Query| Records DNS queries made by processes.

Security Relevance

- Event ID 1: Helps investigate suspicious process execution.
- Event ID 3: Helps investigate unexpected network communication.
- Event ID 11: Helps identify unusual file creation activity.
- Event ID 13: Helps investigate potentially unauthorized registry changes.
- Event ID 22: Helps investigate suspicious domain lookup activity.

SOC Investigation

Security analysts can correlate these events with other endpoint logs and investigate suspicious activities.

Note: An event alone does not confirm malicious activity. Further investigation is required.
