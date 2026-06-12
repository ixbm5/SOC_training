# SOC L1 Playbook

Use this as your first 5 investigation steps for common intern-level alerts.

## 1. Phishing Email Reported

1. Collect sender, recipient, subject, time, links, attachments, and headers if available.
2. Check whether other users received the same email.
3. Check URL/domain/file reputation using approved tools.
4. Check whether the user clicked, downloaded, or entered credentials.
5. Escalate if malicious link, credential entry, malware attachment, or multiple affected users.

## 2. Multiple Failed Logins

1. Identify user, source IP, destination host, and time window.
2. Count failures and check whether there was a successful login afterward.
3. Compare source IP/location to normal user behavior.
4. Check whether other accounts were targeted by the same source.
5. Escalate if success after failures, privileged account, external source, or many targets.

## 3. Successful Login from Unusual Location

1. Identify user, IP, country, device, and time.
2. Compare with recent normal login locations.
3. Check for impossible travel or new device/browser.
4. Look for post-login activity: mailbox rules, downloads, admin actions, VPN access.
5. Escalate if location/device is abnormal and no business reason is known.

## 4. Malware or EDR Alert

1. Record host, user, file path, process, hash, and EDR action taken.
2. Check if the file was blocked, quarantined, or executed.
3. Review parent process and nearby process activity.
4. Check network connections from the host around the alert time.
5. Escalate if execution occurred, persistence exists, lateral movement appears, or EDR action failed.

## 5. Suspicious PowerShell

1. Capture full command line and script block if available.
2. Identify user, host, parent process, and execution time.
3. Look for `-enc`, `IEX`, `DownloadString`, hidden windows, or base64.
4. Check whether it downloaded files or contacted external hosts.
5. Escalate if obfuscated, downloading payloads, run by unusual user, or tied to phishing/malware.

## 6. User Clicked Suspicious Link

1. Identify URL, user, click time, and source email/chat/site.
2. Check reputation and whether the URL redirects.
3. Check browser/download/proxy logs if available.
4. Ask whether credentials were entered, through the approved process.
5. Escalate if credentials entered, file downloaded, or URL is malicious.

## 7. RDP or SSH Brute Force

1. Identify source IP, target host, target account, and time range.
2. Count failures and look for successful login.
3. Check whether the source is internal, VPN, cloud, or external.
4. Check if multiple hosts/accounts were targeted.
5. Escalate if success occurred, privileged accounts were targeted, or activity is broad.

## 8. Possible Data Exfiltration

1. Identify source host/user, destination, protocol, and amount transferred.
2. Compare transfer size to normal activity.
3. Check file names, cloud uploads, email attachments, or external connections if available.
4. Look for compression tools, staging folders, or unusual access before transfer.
5. Escalate if sensitive data, unusual destination, large volume, or suspicious pre-transfer behavior.

## 9. New Admin Account Created

1. Identify account created, creator account, host/domain, and time.
2. Check whether change was approved or part of admin work.
3. Review group membership and privileges.
4. Check creator account for suspicious login or compromise signs.
5. Escalate if unapproved, created outside change window, or tied to suspicious login.

## 10. Endpoint Communicating with Known Bad IP

1. Identify host, user, destination IP, port, protocol, and time range.
2. Check reputation source and confidence level.
3. Determine whether connection was allowed or blocked.
4. Review processes and DNS activity on the endpoint around that time.
5. Escalate if connection was allowed, repeated, tied to suspicious process, or confirmed malicious reputation.

## Escalation Sentence Starters

- "Escalating due to successful authentication after repeated failures from an unusual source."
- "Escalating because the PowerShell command is obfuscated and attempted external download."
- "Escalating because the user clicked a suspicious URL and may have entered credentials."
- "Escalating because EDR detected malware execution and additional process activity requires review."
- "Escalating because destination IP has malicious reputation and endpoint connections were allowed."
