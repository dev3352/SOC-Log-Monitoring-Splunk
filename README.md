# SOC Log Monitoring and Security Incident Investigation Using Splunk Enterprise

## Project Overview

This project demonstrates hands-on SOC Analyst Level 1 activities using Splunk Enterprise. It focuses on Windows security log monitoring, authentication event investigation, suspicious login analysis, and security dashboard creation.

The project uses sample Windows event logs in a local Splunk environment for learning and investigation practice.

## Objectives

- Understand the Splunk Search & Reporting interface.
- Search and analyze Windows security events.
- Identify successful and failed login attempts.
- Investigate repeated authentication failures.
- Correlate usernames, source IP addresses, and event IDs.
- Build a SOC monitoring dashboard.
- Prepare an investigation summary based on log evidence.

## Tools and Technologies

- Splunk Enterprise
- Splunk Search & Reporting
- SPL (Search Processing Language)
- Windows Event Logs
- Windows Security Event IDs

## Investigation Activities

1. Explored the Splunk Search & Reporting interface.
2. Inspected indexed sample Windows events.
3. Identified successful login events (Event ID 4624).
4. Investigated failed login events (Event ID 4625).
5. Reviewed logoff events (Event ID 4634).
6. Identified an application error event (Event ID 1000).
7. Correlated login activity using usernames and source IP addresses.
8. Reviewed failed login activity over time.
9. Created a SOC security monitoring dashboard.
10. Generated a final investigation summary.

## Key Findings

| Activity | Observed Count |
|---|---:|
| Successful logins | 3 |
| Failed logins | 5 |
| Logoff events | 1 |
| Application errors | 1 |

### Failed Login Observations

- administrator: 3 failed login attempts from 203.0.113.45
- guest: 2 failed login attempts from 198.51.100.27

No successful login from these two source IP addresses was observed in the available sample events.

## Important Investigation Note

The IP addresses 198.51.100.27 and 203.0.113.45 belong to reserved documentation/test IP ranges. They are part of the sample dataset and must not be treated as confirmed real-world attacker IP addresses.

Repeated failed logins indicate suspicious authentication activity, but the available sample data alone does not prove a brute-force attack or account compromise.

## Project Evidence

- [Failed Login Investigation](Failed_Login_Investigation.png)
- [Login Correlation](Login_Correlation.png)
- [Final Investigation Summary](Final_Investigation_Summary.png)
- [Dashboard Top](Dashboard_Top.png)
- [Dashboard Bottom](Dashboard_Bottom.png)
- [SOC Dashboard PDF](SOC_Dashboard.pdf)

## Learning Outcomes

- Practical understanding of Splunk Search & Reporting.
- Basic SPL query writing and event filtering.
- Windows authentication event investigation.
- Login correlation and timeline analysis.
- Basic SOC dashboard creation.
- Evidence-based incident investigation and reporting.

## Disclaimer

This is a learning project conducted using sample log data in a local lab environment. It does not represent a real-world security incident or production SOC investigation.
