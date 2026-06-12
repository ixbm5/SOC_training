# SOC Log Cheat Sheet

## Windows Event Logs

| Event ID | Meaning | Why It Matters | What to Check Next |
|---|---|---|---|
| 4624 | Successful login | Confirms access occurred | Logon type, source IP, user, time, host |
| 4625 | Failed login | May indicate brute force or user mistake | Count failures, source IP, target account, success afterward |
| 4740 | Account lockout | Often follows repeated failures | Lockout source, affected account, pattern |
| 7045 | New service installed | Can indicate persistence | Service name, path, account, parent activity |
| 4688 | Process creation | Shows what executed | Parent process, command line, user, path |
| 4104 | PowerShell script block | Useful for script investigation | Encoded commands, download commands, obfuscation |

## Windows Logon Types

| Type | Meaning | SOC Notes |
|---|---|---|
| 2 | Interactive | User logged in at keyboard |
| 3 | Network | Common for SMB/network access |
| 7 | Unlock | Workstation unlock |
| 10 | Remote interactive | RDP login; important for remote access alerts |
| 11 | Cached interactive | Login using cached credentials |

## Linux Logs

| Log Source | Meaning | Why It Matters | What to Check Next |
|---|---|---|---|
| `/var/log/auth.log` | Authentication activity on Debian/Ubuntu | SSH, sudo, login failures | User, source IP, success after failures |
| `/var/log/secure` | Authentication/security on RHEL/CentOS | SSH, sudo, auth events | Same as above |
| `last` output | Login history | Shows recent sessions | Unknown users, strange times, remote IPs |
| `sudo` logs | Privileged command use | Shows elevated activity | Command run, user, timestamp |
| cron files | Scheduled tasks | Persistence can use cron | New or unusual jobs |
| process list | Running processes | Shows active behavior | Unknown binaries, strange paths, network tools |

## Red Flags

- Successful login immediately after many failed attempts.
- Admin login from an unusual IP or country.
- PowerShell with `-enc`, `IEX`, `DownloadString`, or hidden windows.
- New service running from a user-writable path.
- SSH login by an unexpected user.
- Sudo command that changes users, permissions, firewall rules, cron, or SSH keys.

## Good First Questions

- Is this normal for this user or host?
- Did this happen before?
- Was there a successful login after failures?
- Is the source internal or external?
- Is the process signed and in a normal path?
- Is there a known business reason?
