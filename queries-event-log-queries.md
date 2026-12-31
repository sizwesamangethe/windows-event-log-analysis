
# Windows Event Log Investigation Queries

## 1. Open Windows Event Viewer

Press:

Windows + R

Enter:

eventvwr.msc

Navigate to:

Windows Logs > Security

## 2. Filter Authentication Events

Select Filter Current Log.

Enter the following Event IDs:

4624, 4625, 4634

## 3. Investigate Failed Logins

Event ID: 4625

Look for:
- Account name
- Timestamp
- Logon type
- Failure reason
- Source network address

## 4. Investigate Successful Logins

Event ID: 4624

Look for:
- Account name
- Logon type
- Workstation
- Source network address
- Authentication package

## 5. Investigate Logoffs

Event ID: 4634

Look for:
- Account name
- Logon ID
- Timestamp
- Logon type

## 6. PowerShell Investigation

Run PowerShell:

Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624,4625,4634
    StartTime = (Get-Date).AddDays(-1)
} -MaxEvents 100 |
Select-Object TimeCreated, Id, Message |
Format-List

This retrieves recent authentication events.

Note: Security log access may require administrator privileges.
