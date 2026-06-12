# Splunk or SIEM Practice Lab

You can do this in Splunk, another SIEM, Excel, or by reading the CSV files. Splunk is best if available, but the skill is the same: filter, group, compare, and explain.

## Data Files

- `mock-data/windows_security_events.csv`
- `mock-data/proxy_dns_events.csv`
- `mock-data/edr_process_events.csv`

## If You Use Splunk

1. Open Splunk.
2. Add data.
3. Upload each CSV file.
4. Set source types as CSV if Splunk does not detect them.
5. Search each source separately first.

Suggested source names:

- `soc_windows`
- `soc_proxy_dns`
- `soc_edr`

## Exercise 1: Failed Logins

Goal: find the user with repeated failed logins and determine whether a success followed.

Questions:

- Which user was targeted?
- What source IP was used?
- How many failures occurred?
- Was there a successful login afterward?
- Should this be closed, monitored, or escalated?

Splunk pattern:

```spl
source="windows_security_events.csv" (event_id=4625 OR event_id=4624)
| stats count values(event_id) as event_ids by user, src_ip, host
```

## Exercise 2: Suspicious PowerShell

Goal: find PowerShell activity that looks risky.

Questions:

- Which host ran PowerShell?
- Who was the user?
- What parent process launched it?
- Which command-line indicators are suspicious?
- What should be checked next?

Splunk pattern:

```spl
source="edr_process_events.csv" process="powershell.exe"
| table _time host user parent_process process command_line destination
```

## Exercise 3: Phishing Click

Goal: identify whether a user clicked a suspicious URL.

Questions:

- Which user clicked the suspicious link?
- What was the URL?
- Was it allowed or blocked?
- Did multiple users receive or access similar domains?
- Should you escalate?

Splunk pattern:

```spl
source="proxy_dns_events.csv" (url="*verify*" OR domain="*security*" OR domain="*mailbox*")
| table _time user host domain url action bytes_out
```

## Exercise 4: Possible Data Exfiltration

Goal: identify unusual large outbound transfer.

Questions:

- Which user and host uploaded a large amount of data?
- Which destination domain was used?
- Was this outside normal hours?
- What nearby endpoint activity would support escalation?

Splunk pattern:

```spl
source="proxy_dns_events.csv"
| stats sum(bytes_out) as total_out by user, host, domain
| sort - total_out
```

## Exercise 5: Malware or EDR Alert

Goal: connect process execution, file path, and network activity.

Questions:

- Which file or process looks suspicious?
- Was it launched from Downloads, Temp, or AppData?
- Did it make a network connection?
- Was there a related alert or suspicious URL before it?

Splunk pattern:

```spl
source="edr_process_events.csv" ("Downloads" OR "Temp" OR "AppData")
| table _time host user parent_process process file_path command_line destination
```

## Completion Standard

You are done when you can explain:

- What happened.
- Who or what was affected.
- What evidence supports your decision.
- Whether to close, monitor, or escalate.
