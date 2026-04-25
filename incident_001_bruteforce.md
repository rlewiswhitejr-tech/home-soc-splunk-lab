# Incident Report 001: Brute Force Login Activity

## Summary

Splunk detected repeated failed login attempts against a Windows endpoint. The activity matched the brute-force detection logic because several failed logons occurred within a short time window.

## Detection Source

- Data Source: Windows Security Event Logs
- Event Code: 4625
- SIEM: Splunk
- Search: `03_bruteforce_detection.spl`

## Analyst Findings

The failed logon activity may indicate an unauthorized user attempting to guess credentials. The key evidence includes repeated authentication failures against the same account or host.

## Risk

If the attacker successfully guesses a password, they could gain unauthorized access to the endpoint and attempt lateral movement, data theft, or privilege escalation.

## Recommended Actions

1. Confirm whether the activity came from a known user or approved system.
2. Check for successful login events after the failed attempts.
3. Reset the affected account password if suspicious.
4. Enable or verify account lockout policy.
5. Review endpoint activity after the attempted login period.

## Portfolio Note

This incident demonstrates SOC skills in authentication monitoring, event correlation, triage, and incident documentation.
