
# Windows Authentication Investigation Report

## 1. Investigation Overview

Project: Windows Event Log Analysis

Tool: Windows Event Viewer

Investigation Type: Authentication Monitoring

Environment: Home Lab

## 2. Objective

Investigate Windows authentication events
to identify potentially suspicious login
activity and understand user authentication
behaviour.

## 3. Methodology

1. Opened Windows Event Viewer.
2. Navigated to Windows Security Logs.
3. Filtered authentication Event IDs.
4. Examined successful and failed logins.
5. Reviewed timestamps and account activity.

## 4. Findings

### Finding 1: Failed Authentication

Event ID: 4625

Account: admin

Source IP: 192.0.2.23

Observed failures: 4

Assessment: Repeated failed authentication
attempts require further investigation.

### Finding 2: Successful Authentication

Event ID: 4624

Account: admin

Source IP: 192.0.2.23

Assessment: A successful login was recorded
after the failed attempts.

Further validation is required.

## 5. Recommendations

- Verify account ownership.
- Investigate the source address.
- Review related authentication events.
- Check for unusual account activity.
- Escalate suspected unauthorised access.

## 6. Conclusion

The investigation identified repeated failed
authentication attempts and a subsequent
successful login.

Additional evidence is required to determine
whether the activity was legitimate or malicious.

## 7. Skills Practised

- Windows Event Viewer
- Windows Security Logs
- Event ID Analysis
- Authentication Monitoring
- Security Investigation
- Incident Documentation
