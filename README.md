Basic Endpoint Security Monitoring Using Sysmon

Project Overview

This project demonstrates endpoint security monitoring using Microsoft Sysmon (System Monitor) on a Windows workstation. It focuses on collecting and analyzing system activity logs to identify potentially suspicious behavior and support security investigations.

Objectives

- Monitor Windows endpoint activities.
- Analyze process creation and execution.
- Monitor network connections and DNS queries.
- Detect registry modifications and file creation events.
- Understand how endpoint telemetry supports SOC investigations.

Tools & Technologies

- Microsoft Sysmon
- Windows Event Viewer
- Windows PowerShell
- Command Prompt

Activities Performed

Activity| Sysmon Event ID| Description
Process Creation| 1| Monitored PowerShell execution
Network Connection| 3| Observed outbound network connections
DNS Query| 22| Monitored domain lookup activity
Registry Modification| 13| Detected registry value changes
File Creation| 11| Monitored file creation activity

Implementation

1. Installed Sysmon on a Windows workstation.
2. Generated different system activities for monitoring.
3. Collected Sysmon logs through Windows Event Viewer.
4. Analyzed the recorded events.
5. Observed process execution, network communication, DNS queries, registry changes, and file creation.

Key Observations

- Identified hidden PowerShell execution through Event ID 1.
- Observed network communication through Event ID 3.
- Monitored DNS requests through Event ID 22.
- Detected registry modifications through Event ID 13.
- Observed file creation through Event ID 11.

Key Learnings

- Understanding Windows endpoint telemetry.
- Analyzing Sysmon event logs.
- Identifying potentially suspicious system activities.
- Understanding basic SOC monitoring and incident investigation.

Conclusion

This project provided practical exposure to Windows endpoint monitoring using Sysmon. Analyzing system activity logs helped demonstrate how endpoint telemetry improves visibility and supports threat detection and security investigations.

References

- "Microsoft Sysmon Documentation" (https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- "Microsoft Event Viewer Documentation" (https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/eventvwr)
- "MITRE ATT&CK Framework" (https://attack.mitre.org/)

---

Project Focus: Endpoint Security Monitoring | Windows Event Log Analysis | SOC Fundamentals
Project Documentation

Explore the supporting documentation and command references:

- "Project Overview" (documentation/project-overview.md)
- "Sysmon Event ID Reference" (documentation/sysmon-event-reference.md)
- "Monitoring Commands" (commands/monitoring-commands.md)

Skills Demonstrated

- Windows Endpoint Monitoring
- Sysmon Event Log Analysis
- PowerShell Fundamentals
- Windows Security Monitoring
- Basic SOC Investigation
