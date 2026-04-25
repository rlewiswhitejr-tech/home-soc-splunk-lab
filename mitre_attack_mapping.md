# MITRE ATT&CK Mapping

| Detection | Technique | ATT&CK ID | Explanation |
|---|---|---|---|
| Brute-force login detection | Brute Force | T1110 | Repeated failed logons may indicate password guessing. |
| Suspicious PowerShell | PowerShell | T1059.001 | Attackers commonly use PowerShell for command execution. |
| Process creation monitoring | Command and Scripting Interpreter | T1059 | Process command lines can reveal suspicious execution. |
| Network connections via Sysmon | Application Layer Protocol | T1071 | Outbound connections may show command-and-control behavior. |
