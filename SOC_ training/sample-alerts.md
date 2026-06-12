# Sample Alerts for Practice

Use the `alert-triage-checklist.md` for each alert.

## Alert 1: Multiple Failed Logins Followed by Success

- Time: 2026-06-08 09:19
- Source: SIEM
- User: `j.salem`
- Host: `WKST-044`
- Source IP: `203.0.113.45`
- Events:
  - 18 failed logins between 09:12 and 09:18
  - 1 successful login at 09:19
- Notes:
  - User usually logs in from corporate VPN IPs.
  - Source IP has not been seen for this user in the last 30 days.

Expected decision: Escalate.

## Alert 2: Suspicious PowerShell from Word

- Time: 2026-06-08 11:03
- Source: EDR
- User: `m.ali`
- Host: `WKST-032`
- Parent process: `winword.exe`
- Process: `powershell.exe`
- Command indicators: `-enc`, hidden window, external download pattern
- Notes:
  - User received an invoice email 5 minutes earlier.
  - No approved admin activity is known.

Expected decision: Escalate.

## Alert 3: Known Tool Used by IT

- Time: 2026-06-08 13:40
- Source: EDR
- User: `it.admin`
- Host: `SRV-APP-02`
- Process: `psexec.exe`
- Notes:
  - Activity occurred during approved maintenance window.
  - Source was the IT jump server.
  - Change ticket references server maintenance.

Expected decision: Likely benign or close with evidence.

## Alert 4: User Clicked Suspicious Link

- Time: 2026-06-08 14:26
- Source: Email gateway and proxy
- User: `a.hassan`
- URL: `https://micros0ft-security-check.example.com/login`
- Notes:
  - Email subject: "Urgent password verification"
  - URL was clicked once.
  - Credential entry is unknown.

Expected decision: Escalate or follow phishing playbook.

## Alert 5: Endpoint Contacted Known Bad IP

- Time: 2026-06-08 15:10
- Source: Firewall
- Host: `LAP-117`
- Destination IP: `198.51.100.27`
- Destination port: `443`
- Notes:
  - Reputation source marks IP as suspicious.
  - Connection was allowed.
  - Host downloaded `invoice_update.exe` 20 minutes earlier.

Expected decision: Escalate.
