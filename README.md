# windows-event-log-analysis
Windows Security Event Log investigation project focused on analysing authentication events, identifying suspicious login activity and documenting potential security incidents using Windows Event Viewer.  Tools - Windows Event Viewer - Windows Security Logs - PowerShell - Microsoft Sysmon (optional) - GitHub



# Windows Event Log Analysis

## Project Overview

This beginner-level cybersecurity project focuses on
investigating Windows Security Event Logs to identify
authentication activity and potentially suspicious behaviour.

The project uses Windows Event Viewer and PowerShell
to examine successful logins, failed login attempts,
account lockouts and privileged account activity.

## Objectives

- Understand Windows Security Event Logs.
- Investigate successful and failed logins.
- Identify repeated authentication failures.
- Examine account lockout events.
- Understand privileged logon activity.
- Document investigation findings.

## Tools Used

- Windows Event Viewer
- Windows PowerShell
- Windows Security Logs
- GitHub

## Event IDs Investigated

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logged off |
| 4672 | Special privileges assigned |
| 4740 | Account locked out |

## Repository Structure

- data/ - Synthetic sample security events.
- scripts/ - PowerShell investigation scripts.
- docs/ - Event ID references and investigation reports.
- screenshots/ - Evidence from practical investigations.

## Investigation Objectives

1. Identify failed login attempts.
2. Review successful authentication events.
3. Investigate repeated login failures.
4. Identify potential account lockouts.
5. Examine privileged logon events.
6. Document suspicious authentication patterns.

## Learning Outcomes

- Windows event log analysis.
- Authentication monitoring.
- PowerShell fundamentals.
- Security event investigation.
- Incident documentation.

## Disclaimer

This project is for educational purposes.
Sample data is fictional and does not represent
a real security incident.
