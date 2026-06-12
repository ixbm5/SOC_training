# Network and Web Investigation Template

Use this for IP, domain, and URL alerts.

## Entity

- Type: IP / domain / URL / email sender / file hash
- Value:
- First seen:
- Last seen:
- Source user/host:
- Destination:
- Port/protocol:

## Context

- Was this inbound or outbound?
- How many connections?
- How many hosts contacted it?
- Was the connection allowed or blocked?
- Was there data transferred?
- Is the domain newly seen or rare in the environment?

## Reputation

Use safe reputation tools when allowed by your organization.

- VirusTotal result:
- AbuseIPDB result:
- URLScan result:
- Internal threat intel result:
- Known business service?

## Suspicious Signs

- Newly registered domain
- Random-looking domain
- URL uses IP address directly
- Unusual top-level domain
- Login page asking for credentials
- File download after click
- Many repeated connections
- Regular beacon-like timing
- Connection to unusual country
- Known malicious reputation
- High outbound data volume

## Classification

- Likely benign:
- Suspicious:
- Likely malicious:

## Decision

- Close / Monitor / Escalate:
- Reason:
- Recommended next step:

## Sample Practice Entities

Do not visit suspicious links directly. Treat these as practice strings.

| Entity | Practice Classification Hint |
|---|---|
| `login.microsoftonline.com` | Often legitimate, but check full URL and context |
| `micros0ft-security-check.example.com/login` | Suspicious lookalike pattern |
| `198.51.100.27` | Documentation IP range; practice as unknown external IP |
| `example-update-cdn.com/download.exe` | Suspicious if rare and tied to executable download |
| `github.com` | Usually legitimate, but can host malicious content |
