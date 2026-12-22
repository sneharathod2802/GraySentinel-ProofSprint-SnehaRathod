# Alert Triage & Incident Report

## 1. Title and Metadata

- **Name:** Sneha Rathod
- **Domain:** Blue Team
- **Mission:** Alert Triage & Incident Report
- **Date of Investigation:** 22 December 2026

## 2. Objective

The objective of this investigation is to analyse security alerts, identify suspicious login activities, examine Indicators of Compromise (IOCs), and classify the alert as True Positive or False Positive.

## 3. Tools Used

- Python - For processing security logs.
- Security Log Dataset - For analysing authentication events.
- Visual Studio Code / Text Editor - For viewing log files.
- Microsoft Word - For documenting investigation findings.

## 4. Alert Summary

A critical security alert was generated after eight failed login attempts against the administrator account from the same source IP address within a short period.

A successful login was subsequently recorded from the same IP address.

- **Alert Name:** Brute Force Attack with Successful Login
- **Severity:** Critical
- **Source IP:** 203.0.113.42
- **Target Account:** administrator
- **Target Host:** SRV-FS01
- **Attack Technique:** Password Guessing

## 5. Indicators Observed

| Indicator | Value |
|---|---|
| Source IP | 203.0.113.42 |
| Target Account | administrator |
| Target Host | SRV-FS01 |
| Failed Attempts | 8 |
| Successful Login | Yes |
| Event IDs | 4625, 4624 |
| MITRE ATT&CK | T1110.001 |

## 6. Investigation and Analysis

The Windows Security logs were examined to investigate the suspicious login activity.

Eight failed login events (Event ID 4625) were identified from the same IP address targeting the administrator account.

After these failed attempts, a successful login event (Event ID 4624) was recorded from the same source IP.

This behaviour indicates a possible password-guessing attack followed by successful authentication.

The available logs establish the suspicious authentication pattern, but further investigation is required to confirm whether the successful login was authorised.

## 7. Classification Verdict

**Verdict: TRUE POSITIVE**

The alert is classified as True Positive because the logs confirm repeated failed login attempts followed by a successful login from the same IP address.

However, unauthorised account access has not yet been conclusively established.

## 8. Recommended Next Steps

1. Investigate the successful administrator login.
2. Verify whether the login was authorised.
3. Review activities performed after authentication.
4. Reset the administrator password if compromise is confirmed.
5. Restrict suspicious access where appropriate.
6. Enable Multi-Factor Authentication (MFA).
7. Monitor further login attempts.

## 9. Challenges Faced

Understanding and analysing security logs and identifying suspicious authentication patterns were the main challenges during the investigation.

## 10. Conclusion

This investigation helped identify a suspicious password-guessing pattern through Windows Security logs.

Eight failed login attempts followed by a successful login indicated a potential security incident.

The alert was classified as True Positive, and further investigation was recommended to determine whether the account was compromised.