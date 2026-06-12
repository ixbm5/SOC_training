# Day 7 Mock SOC Shift

Timebox: 2-3 hours.

## Rules

- Treat this like a real queue.
- Spend 10-20 minutes per alert.
- Use the triage checklist.
- Write a short case note for each.
- Decide: close, monitor, or escalate.
- Do not invent containment actions. Recommend them only if authorized staff should review.

## Alert Queue

### Case 1: Failed Login Burst

- Alert: Excessive failed logins
- User: `f.khan`
- Source IP: `203.0.113.88`
- Target: VPN
- Detail: 32 failures in 8 minutes, no success observed
- Extra clue: Same IP targeted 4 other users

Decision:

Case note:

### Case 2: Successful RDP Login

- Alert: RDP login from unusual source
- User: `svc_backup`
- Host: `SRV-FILE-01`
- Source IP: `10.20.8.14`
- Detail: Event ID `4624`, Logon Type `10`
- Extra clue: Source is an internal subnet, but service accounts normally should not use RDP

Decision:

Case note:

### Case 3: PowerShell Download

- Alert: Suspicious PowerShell
- User: `r.yousef`
- Host: `WKST-088`
- Parent: `chrome.exe`
- Command clue: `DownloadString`
- Extra clue: External domain is rare in DNS logs

Decision:

Case note:

### Case 4: Phishing Email

- Alert: User reported suspicious email
- Recipient: `s.ibrahim`
- Sender: `support@example-security-check.com`
- Subject: "Mailbox storage limit exceeded"
- Link: `https://mailbox-verify.example.com/session`
- Extra clue: 11 users received the same sender/subject

Decision:

Case note:

### Case 5: Possible Data Exfiltration

- Alert: Large outbound upload
- User: `l.nasser`
- Host: `LAP-205`
- Destination: personal cloud storage domain
- Detail: 4.8 GB uploaded outside business hours
- Extra clue: Several zip files created 15 minutes before upload

Decision:

Case note:

## Final Self-Review

Answer after the shift:

- Which alert was easiest?
- Which alert was hardest?
- Which logs did you wish you had?
- Which case note was clearest?
- What would you ask a senior analyst?
- What would you improve tomorrow?

## First-Day Questions

Bring these to your internship:

- What SIEM and EDR tools do we use?
- What alerts are interns allowed to close?
- What must always be escalated?
- What is the standard case note format?
- Which playbooks should I follow first?
- Who approves containment actions?
- How should I ask for help during a live investigation?

## First-Day Introduction

Use this:

> I have hands-on basics and I am focused on improving alert triage, log analysis, and documentation. I will ask before taking actions, document what I find clearly, and escalate when the evidence supports it.
