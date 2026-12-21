# Splunk SPL Queries – SOC Analyst L1 Project

Tool: Splunk Enterprise
App: Search & Reporting
Time Range: All Time
Sourcetype: learning pratical

---

## 1. Sourcetype Event Count

index=*
| stats count by sourcetype
| sort -count

Purpose: Counts events available under each sourcetype.

---

## 2. Sample Event Inspection

index=* sourcetype="learning pratical"
| table _time host source sourcetype _raw
| sort -_time

Purpose: Inspects sample events and their details.

---

## 3. Failed Login Investigation

index=* sourcetype="learning pratical" event_id=4625
| stats count by username source_ip
| sort -count

Purpose: Identifies failed login attempts by username and source IP.

---

## 4. Successful vs Failed Login Correlation

index=* sourcetype="learning pratical"
| stats count(eval(event_id=4625)) as failed_logins count(eval(event_id=4624)) as successful_logins by username source_ip

Purpose: Compares successful and failed login activity.

---

## 5. Failed Login Timeline

index=* sourcetype="learning pratical" event_id=4625
| table _time username source_ip event_id
| sort _time

Purpose: Displays failed login events chronologically.

---

## 6. Source IP and Event Pattern Analysis

index=* sourcetype="learning pratical"
| stats count by source_ip event_id username
| sort source_ip

Purpose: Analyzes event patterns by source IP and username.

---

## 7. Final Investigation Summary

index=* sourcetype="learning pratical"
| stats
    count(eval(event_id=4624)) as successful_logins
    count(eval(event_id=4625)) as failed_logins
    count(eval(event_id=4634)) as logoffs
    count(eval(event_id=1000)) as application_errors
| eval investigation_status="Completed"

Purpose: Summarizes successful logins, failed logins, logoffs, and application errors.

---

## Windows Event ID Reference

4624 - Successful Logon
4625 - Failed Logon
4634 - Logoff
1000 - Application Error

## Note

These queries were executed against sample Windows event data in a local Splunk lab environment. Findings are limited to the available dataset.