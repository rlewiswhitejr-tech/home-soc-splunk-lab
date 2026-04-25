# Incident Report 002: Suspicious PowerShell Activity

## Summary

Splunk detected PowerShell activity containing suspicious command patterns such as encoded commands, execution policy bypass, web download behavior, or script execution indicators.

## Detection Source

- Data Source: Windows PowerShell Logs and/or Sysmon
- SIEM: Splunk
- Search: `04_suspicious_powershell.spl`

## Analyst Findings

PowerShell is often used by administrators, but attackers also use it for stealthy execution. Commands involving encoded content, `IEX`, `DownloadString`, or execution bypass should be reviewed carefully.

## Risk

Suspicious PowerShell may indicate malware execution, credential theft, persistence activity, or remote command execution.

## Recommended Actions

1. Review the full command line.
2. Identify the user who executed the command.
3. Check parent process using Sysmon process creation logs.
4. Verify whether the activity was approved.
5. Isolate the endpoint if malicious behavior is confirmed.

## Portfolio Note

This incident demonstrates endpoint investigation, command-line analysis, and escalation decision-making.
