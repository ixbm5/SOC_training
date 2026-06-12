# Alert Triage Checklist

Use this checklist for every alert.

## Quick Triage

- Alert name:
- Alert time:
- Detection source: SIEM / EDR / IDS / email gateway / firewall / other
- Severity:
- Affected user:
- Affected host:
- Source IP:
- Destination IP/domain/URL:
- Process name/path:
- Command line:
- File hash:

## What Is the Alert Saying?

Write one plain-language sentence:

> This alert means...

## Evidence Collected

- Related logs:
- Authentication activity:
- Process activity:
- Network activity:
- Email evidence:
- Endpoint evidence:
- Reputation checks:
- Historical activity:

## Suspicious Indicators

Mark all that apply:

- New or unusual login location
- Many failed logins
- Success after many failures
- Suspicious PowerShell or script
- New admin or privilege change
- Known bad IP/domain/hash
- Rare parent-child process relationship
- Large outbound transfer
- User clicked suspicious link
- EDR malware detection
- Activity outside business hours

## Decision

- Classification: False positive / Benign true positive / Suspicious / Confirmed malicious / Unknown
- Action: Close / Monitor / Escalate
- Escalation reason:
- Recommended next step:

## Case Note

Summary:

Evidence:

Assessment:

Next step:
