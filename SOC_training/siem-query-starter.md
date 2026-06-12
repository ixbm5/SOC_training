# SIEM Query Starter

Use these as learning patterns. Field names differ between SIEMs, so adapt them to your environment.

## Splunk SPL Examples

### 1. Failed logins by user

```spl
index=windows EventCode=4625 earliest=-24h
| stats count by Account_Name, src_ip, host
| sort - count
```

### 2. Successful login after failed logins

```spl
index=windows (EventCode=4625 OR EventCode=4624) earliest=-24h
| stats values(EventCode) as events count by Account_Name, src_ip, host
| search events=4625 events=4624
```

### 3. Account lockouts

```spl
index=windows EventCode=4740 earliest=-24h
| table _time Account_Name Caller_Computer_Name host
```

### 4. PowerShell execution

```spl
index=windows (EventCode=4688 OR EventCode=4104) earliest=-24h
("powershell" OR "pwsh")
| table _time host user parent_process process command_line
```

### 5. Suspicious PowerShell keywords

```spl
index=windows (EventCode=4688 OR EventCode=4104) earliest=-24h
("IEX" OR "DownloadString" OR "-enc" OR "FromBase64String")
| table _time host user command_line
```

### 6. New service installed

```spl
index=windows EventCode=7045 earliest=-7d
| table _time host Service_Name Service_File_Name Account_Name
```

### 7. RDP logins

```spl
index=windows EventCode=4624 Logon_Type=10 earliest=-24h
| table _time Account_Name src_ip host
```

### 8. Outbound connection to suspicious IP

```spl
index=network earliest=-24h dest_ip="X.X.X.X"
| stats count by src_ip, dest_ip, dest_port, action
```

### 9. Rare destination domains

```spl
index=dns earliest=-24h
| stats dc(src_host) as host_count count by query
| where host_count < 3
| sort - count
```

### 10. Process launched from user-writable path

```spl
index=windows EventCode=4688 earliest=-24h
("AppData" OR "Temp" OR "Downloads")
| table _time host user parent_process process command_line
```

## Microsoft Sentinel KQL Examples

### Failed logins by user

```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625
| summarize Count=count() by Account, IpAddress, Computer
| order by Count desc
```

### Successful login after failed logins

```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID in (4624, 4625)
| summarize Events=make_set(EventID), Count=count() by Account, IpAddress, Computer
| where Events has 4624 and Events has 4625
```

### Suspicious PowerShell keywords

```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID in (4688, 4104)
| where CommandLine has_any ("IEX", "DownloadString", "-enc", "FromBase64String")
| project TimeGenerated, Computer, Account, CommandLine
```

### New service installed

```kql
SecurityEvent
| where TimeGenerated > ago(7d)
| where EventID == 7045
| project TimeGenerated, Computer, Account, ServiceName, ServiceFileName
```

### RDP logins

```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4624 and LogonType == 10
| project TimeGenerated, Account, IpAddress, Computer
```
