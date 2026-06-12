# 7-Day SOC Internship Schedule

Each day is designed for 2-3 hours and now includes practical SIEM and Wireshark-style practice.

## Day 1: SOC Workflow and Alert Triage

### Study
- L1 triage, L2 investigation, incident response, threat hunting.
- Alert lifecycle: detection, triage, enrichment, escalation, closure.
- Terms: SIEM, EDR, IDS/IPS, IOC, TTP, false positive, true positive, severity, priority.

### Practice
- Review the three sample alerts in `sample-alerts.md`.
- Complete the checklist in `alert-triage-checklist.md` for each one.
- Open `mock-data/windows_security_events.csv` and find the related failed-login and successful-login events manually.
- Write one case note using `incident-note-templates.md`.

### Finish When
- You can explain each alert in plain language.
- You can say whether you would close, monitor, or escalate.

## Day 2: Windows and Linux Log Confidence

### Study
- Windows Event IDs: 4624, 4625, 4740, 7045, 4688, 4104.
- Linux auth logs, SSH logins, sudo usage, cron jobs, unusual processes.

### Practice
- Use `log-cheat-sheet.md`.
- Investigate one failed-login scenario.
- Investigate one suspicious PowerShell scenario.
- Investigate one SSH brute-force scenario.
- Use `mock-data/windows_security_events.csv` for Windows events.
- Use `mock-data/linux_auth.log` for Linux SSH practice.

### Finish When
- You know which logs to check for authentication, process, and PowerShell activity.

## Day 3: Network and Web Investigation

### Study
- DNS, HTTP/HTTPS, TLS, SMTP, SSH, RDP, SMB.
- Common ports: 53, 80, 443, 22, 25, 587, 3389, 445.
- Indicators: rare domains, beaconing, unusual countries, repeated failures, large outbound traffic.

### Practice
- Use `network-web-template.md`.
- Review 5 domains, URLs, or IPs from the sample list.
- Classify each as likely benign, suspicious, or malicious.
- Use `mock-data/proxy_dns_events.csv` to practice DNS, URL, and proxy investigation.
- Complete `wireshark-practice.md` to learn the exact filters and packet evidence you should recognize.

### Finish When
- You can explain why a URL, domain, or IP looks suspicious.

## Day 4: SIEM Search and Query Thinking

### Study
- Time filtering, user filtering, host filtering, IP filtering, grouping, baseline comparison.
- Use either Splunk SPL or Microsoft Sentinel KQL.

### Practice
- Use `siem-query-starter.md`.
- Rewrite the searches using your own field names if needed.
- Import or inspect these files as SIEM-style data:
  - `mock-data/windows_security_events.csv`
  - `mock-data/proxy_dns_events.csv`
  - `mock-data/edr_process_events.csv`
- Complete the exercises in `splunk-practice-lab.md`.

### Finish When
- You can write basic searches for login failures, PowerShell, suspicious process activity, and outbound connections.

## Day 5: Common SOC Alerts

### Study
- Phishing, failed logins, unusual login, malware/EDR, suspicious PowerShell, clicked link, brute force, data exfiltration, new admin account, known bad IP.

### Practice
- Use `soc-l1-playbook.md`.
- Pick 5 scenarios and write the first 5 actions you would take.
- Match the playbook scenarios to the mock data:
  - Failed logins: `windows_security_events.csv`
  - Suspicious PowerShell: `edr_process_events.csv`
  - Phishing click: `proxy_dns_events.csv`
  - Malware alert: `edr_process_events.csv`
  - Data exfiltration: `proxy_dns_events.csv`

### Finish When
- You know what evidence to collect and when to escalate.

## Day 6: Incident Notes and Communication

### Study
- Difference between facts, assumptions, and recommendations.
- Escalation wording.

### Practice
- Use `incident-note-templates.md`.
- Write 5 short notes:
  - Failed login alert
  - Suspicious URL clicked
  - Malware alert
  - Suspicious PowerShell
  - Impossible travel login
- Use evidence from the mock data, not imagination.
- Compare your notes with `mock-data/answer-key.md` after you finish.

### Finish When
- Your notes are short, factual, and easy for a senior analyst to continue from.

## Day 7: Mock SOC Shift

### Practice
- Use `mock-soc-shift.md`.
- Triage 5 alerts.
- Write a case note for each.
- Decide: close, monitor, or escalate.
- Use all mock data files as your evidence source.
- Time yourself: 15 minutes per alert, then 15 minutes for self-review.

### Finish When
- You can triage 3 alerts in under 45 minutes.
- You can explain your reasoning out loud.
- You have first-day questions ready.
