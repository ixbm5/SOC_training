# SOC Intern Readiness Pack

This pack turns the 7-day plan into practical materials you can use for 2-3 hours per day.

## How to Use It

1. Read `grc-awareness.md` once before you start. One habit to carry through the whole week.
2. Start with `daily-schedule.md`.
3. Use `alert-triage-checklist.md` every time you practice an alert.
4. Study `log-cheat-sheet.md`, `network-web-template.md`, and `siem-query-starter.md`.
5. Use `splunk-practice-lab.md` with the CSV files in `mock-data/`.
6. Use `wireshark-practice.md` for network investigation practice.
7. Use `soc-l1-playbook.md` for common alert workflows.
8. Practice writing notes with `incident-note-templates.md`, including the Compliance flag line on every note.
9. Finish with `mock-soc-shift.md`.

## Mock Data Included

- `mock-data/windows_security_events.csv`: Windows login, account, and service events.
- `mock-data/edr_process_events.csv`: endpoint process and EDR-style alerts.
- `mock-data/proxy_dns_events.csv`: DNS, proxy, URL, and outbound traffic events.
- `mock-data/linux_auth.log`: SSH and sudo-style Linux authentication logs.
- `mock-data/answer-key.md`: expected findings after you finish practice.

## Your Target

By the end of the week, you should be able to:

- Explain what an alert is saying.
- Identify the affected user, host, IP, process, or mailbox.
- Collect enough evidence before escalating.
- Separate false positives from suspicious behavior.
- Flag when an alert touches personal data, a privileged account, or a recurring exception.
- Write clean incident notes.
- Ask useful first-day questions, including which compliance framework your SOC follows.
- Search or inspect mock SIEM data.
- Recognize basic Wireshark/network evidence.

Remember: as an intern, your strength is not knowing everything. Your strength is being careful, curious, documented, and calm.
