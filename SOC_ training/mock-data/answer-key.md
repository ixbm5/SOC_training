# Mock Data Answer Key

Use this only after you finish the exercises.

## Case: `j.salem` Failed Logins Followed by Success

- Evidence: multiple `4625` failures from `203.0.113.45`, followed by `4624` success.
- Decision: Escalate.
- Why: success after repeated failures from a source not normally seen for this user.

## Case: `m.ali` Suspicious PowerShell

- Evidence: `winword.exe` launched `powershell.exe` with hidden and encoded indicators; related domain `cdn-invoice-update.example.com`.
- Decision: Escalate.
- Why: Office parent process plus encoded PowerShell plus external download pattern.

## Case: `it.admin` PsExec

- Evidence: PsExec and service installation occurred during approved maintenance from IT jump source.
- Decision: Likely benign if change ticket is confirmed.
- Why: admin tool use can be legitimate when source, user, timing, and ticket match.

## Case: `a.hassan` Suspicious URL

- Evidence: lookalike domain `micros0ft-security-check.example.com`, URL `/login`, allowed proxy action.
- Decision: Escalate or follow phishing playbook.
- Why: possible credential phishing; credential entry is unknown.

## Case: `user117` Malware or C2

- Evidence: executable from Downloads, quarantined by EDR, connection to `198.51.100.27`, repeated check-ins to suspicious domain.
- Decision: Escalate.
- Why: malware execution attempt plus network activity and reputation concern.

## Case: `r.yousef` PowerShell Download

- Evidence: Chrome parent process, PowerShell `DownloadString`, rare external domain.
- Decision: Escalate.
- Why: script download behavior from a browser-triggered context is suspicious.

## Case: `l.nasser` Possible Data Exfiltration

- Evidence: archive creation with `7z.exe`, followed by multi-GB upload to personal cloud storage outside normal hours.
- Decision: Escalate.
- Why: staging plus large outbound upload to personal cloud storage.

## Case: `svc_backup` RDP Login

- Evidence: service account used RDP logon type 10 to file server from internal source.
- Decision: Escalate or validate with system owner.
- Why: service accounts normally should not perform interactive RDP logins.

## Case: `unknown.admin` New Admin Account

- Evidence: account created and added to Administrators by `unknown.admin`.
- Decision: Escalate.
- Why: new privileged account requires approval confirmation and source validation.

## Case: `n.omar` Impossible Travel

- Evidence: successful logins from distant locations within 12 minutes and new browser.
- Decision: Escalate.
- Why: possible account compromise unless travel/VPN context explains it.
