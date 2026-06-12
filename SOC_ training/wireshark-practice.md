# Wireshark Practice

This is a practical Wireshark guide for SOC intern readiness. You do not need deep packet analysis for week one. You need to recognize common evidence and use filters confidently.

## What to Practice

Learn these actions:

- Open a `.pcap`.
- Filter by protocol.
- Filter by IP address.
- Filter by DNS name.
- Follow a TCP stream.
- Identify HTTP requests.
- Notice repeated connections or beacon-like timing.

## Core Filters

| Goal | Wireshark Filter |
|---|---|
| Show DNS traffic | `dns` |
| Show HTTP traffic | `http` |
| Show TCP traffic | `tcp` |
| Show traffic for one IP | `ip.addr == 192.168.1.10` |
| Show source IP | `ip.src == 192.168.1.10` |
| Show destination IP | `ip.dst == 198.51.100.27` |
| Show web traffic | `tcp.port == 80 or tcp.port == 443` |
| Show SSH | `tcp.port == 22` |
| Show RDP | `tcp.port == 3389` |
| Search for domain in packet details | Use Find Packet, search packet bytes/string |

## Practice Scenario 1: Suspicious DNS

Use this mock evidence from `mock-data/proxy_dns_events.csv`:

- Host: `WKST-088`
- User: `r.yousef`
- Domain: `cdn-update-check.example.com`
- Pattern: rare domain, followed by PowerShell download behavior

In Wireshark, you would:

1. Filter `dns`.
2. Search for the domain.
3. Identify the client IP that requested it.
4. Check what traffic followed the DNS query.
5. Look for HTTP/TLS connection to the resolved IP.

Decision logic:

- DNS request alone is not proof of compromise.
- DNS plus suspicious PowerShell plus external download is strong escalation evidence.

## Practice Scenario 2: Phishing URL

Mock evidence:

- User: `s.ibrahim`
- Domain: `mailbox-verify.example.com`
- URL: `/session`
- Multiple users received related email.

In Wireshark, you would:

1. Filter `dns` and search for `mailbox-verify`.
2. Filter `http` if traffic is unencrypted.
3. If HTTP exists, inspect Host header and request URI.
4. Use Follow TCP Stream only on safe lab traffic.
5. Record evidence without visiting the URL.

Decision logic:

- Lookalike login domain plus multiple recipients is enough to follow phishing playbook.

## Practice Scenario 3: Possible Beaconing

Mock evidence:

- Host: `LAP-117`
- Destination: `198.51.100.27`
- Port: `443`
- Pattern: repeated outbound connections

In Wireshark, you would:

1. Filter `ip.addr == 198.51.100.27`.
2. Sort by time.
3. Look for regular intervals.
4. Check destination port and protocol.
5. Correlate with process data from EDR.

Decision logic:

- Repeated TLS connections are not automatically malicious.
- Repeated connections plus suspicious executable and reputation hit should be escalated.

## Safe Public PCAP Practice

If you want real PCAPs later, use trusted training sources only, such as:

- Malware-Traffic-Analysis.net
- Wireshark sample captures
- TryHackMe rooms with provided lab PCAPs

Do not open unknown PCAPs from random sources on your main machine.

## Completion Standard

You are ready enough for intern level when you can:

- Use 5-8 filters without notes.
- Find DNS requests for a domain.
- Find traffic involving one IP.
- Follow an HTTP stream in a lab PCAP.
- Explain what packet evidence can and cannot prove.
