# Security Incident Investigation Report

## 1. Project Details

Project: SOC Log Monitoring and Security Incident Investigation Using Splunk Enterprise

Role: SOC Analyst Level 1 (Learning Lab)

Tool: Splunk Enterprise

Application: Search & Reporting

Environment: Local Lab

Dataset: Sample Windows Event Logs

Time Range: All Time

## 2. Investigation Objective

The objective was to investigate Windows security events using Splunk Enterprise and identify authentication activity, repeated failed login attempts, source IP patterns, and application errors.

## 3. Events Investigated

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4634 | Logoff |
| 1000 | Application Error |

## 4. Investigation Findings

The following results were observed in the available sample dataset:

| Activity | Count |
|---|---:|
| Successful Logins | 3 |
| Failed Logins | 5 |
| Logoffs | 1 |
| Application Errors | 1 |

### Failed Authentication Activity

- Username: administrator
- Source IP: 203.0.113.45
- Failed Attempts: 3

- Username: guest
- Source IP: 198.51.100.27
- Failed Attempts: 2

No successful login from these two source IP addresses was observed in the available sample events.

### Successful Authentication Activity

- Username: dev
- Source IP: 192.168.1.15
- Successful Logins: 3

## 5. Timeline Analysis

The failed login events were reviewed chronologically.

Administrator account:
- 09:14:21
- 09:14:28
- 09:14:35

Guest account:
- 09:26:51
- 09:27:03

The repeated failures indicate suspicious authentication activity that would require further investigation in a real SOC environment.

## 6. Analysis and Assessment

The investigation identified repeated failed login attempts against administrator and guest accounts.

However, the available sample events do not establish whether these attempts were caused by a brute-force attack or whether any account was compromised.

The IP addresses 203.0.113.45 and 198.51.100.27 belong to reserved documentation/test IP ranges. They must not be treated as confirmed real-world attacker IP addresses.

## 7. Dashboard

A SOC monitoring dashboard was created in Splunk to visualize:

- Failed Login Attempts
- Successful Login Activity
- Suspicious Source IP Activity
- Login Activity Over Time

The dashboard was also exported as a PDF for project evidence.

## 8. Conclusion

The investigation successfully demonstrated basic SOC Analyst L1 activities using Splunk Enterprise.

The practical work included event searching, authentication analysis, failed login investigation, source IP correlation, timeline review, and dashboard creation.

Based on the available sample data, no account compromise was established. Further investigation would be necessary to determine the cause and impact of the failed authentication activity.

## 9. Limitations

- The investigation used sample Windows event logs.
- The dataset was limited in size and scope.
- No real-world attacker attribution was performed.
- Findings are limited to the events available in the local lab.

## 10. Final Status

Investigation: Completed

Environment: Local Splunk Lab

Report Type: Educational SOC Analyst L1 Practical Investigation