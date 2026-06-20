# Incident Note Templates

Keep notes factual. Avoid guessing. Separate what you know from what you suspect.

## Blank Template

### Summary

One or two sentences describing what happened.

### Affected User or Host

- User:
- Host:
- IP:
- Alert source:

### Timeline

- Time 1:
- Time 2:
- Time 3:

### Evidence Observed

- Log evidence:
- Process evidence:
- Network evidence:
- Email evidence:
- Reputation evidence:

### Initial Assessment

False positive / benign / suspicious / likely malicious / confirmed malicious.

Reason:

Compliance flag: none / personal data / privileged access / recurring exception

### Recommended Next Step

Close / monitor / escalate.

Reason:

## Example 1: Failed Login Alert

### Summary

Multiple failed login attempts were observed against `j.salem` from `203.0.113.45`, followed by one successful login to `WKST-044`.

### Evidence Observed

Windows Event ID `4625` appeared 18 times between 09:12 and 09:18. Event ID `4624` occurred at 09:19 from the same source IP. The user does not commonly authenticate from that IP based on available history.

### Initial Assessment

Suspicious. The successful login after repeated failures may indicate credential guessing or compromised credentials.

### Recommended Next Step

Escalate for senior review and validation with the user or identity team.

## Example 2: Suspicious URL Clicked

### Summary

User `a.hassan` clicked a suspicious URL from an email claiming to be a Microsoft password verification notice.

### Evidence Observed

The domain used a lookalike spelling and was newly seen in proxy logs. The URL was accessed once from the user's workstation. No file download was observed in the available proxy data.

### Initial Assessment

Suspicious phishing attempt. Credential entry is unknown.

### Recommended Next Step

Escalate or follow phishing playbook to confirm whether credentials were entered and whether additional users received the email.

## Example 3: Malware or EDR Alert

### Summary

EDR generated a malware alert on `LAP-117` for file `invoice_update.exe` in the user's Downloads folder.

### Evidence Observed

EDR reported the file as quarantined. Process telemetry shows the file attempted execution shortly after a browser download. No confirmed outbound connection was observed in the checked time window.

### Initial Assessment

Suspicious, possibly contained by EDR. More endpoint review is needed to confirm no additional activity occurred.

### Recommended Next Step

Escalate if required by EDR policy, especially to confirm containment and review browser/email source.

## Example 4: Suspicious PowerShell

### Summary

PowerShell was executed on `WKST-032` by `m.ali` with encoded command indicators.

### Evidence Observed

Event ID `4688` showed `powershell.exe` launched with `-enc`. The parent process was `winword.exe`, which may indicate document-based execution. Command details require deeper decoding.

### Initial Assessment

Suspicious. Encoded PowerShell launched from Word is a common malicious pattern.

### Recommended Next Step

Escalate for endpoint review, command decoding, and containment decision by authorized staff.

## Example 5: Impossible Travel Login

### Summary

User `n.omar` had two successful logins from distant countries within 12 minutes.

### Evidence Observed

Identity logs show successful login from Riyadh followed by successful login from Frankfurt. The second login used a new device/browser. No approved travel context is known from available notes.

### Initial Assessment

Suspicious possible account compromise.

### Recommended Next Step

Escalate to identity/security team for user verification and account review.
