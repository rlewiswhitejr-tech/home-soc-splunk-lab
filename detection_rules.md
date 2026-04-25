# Detection Rules

## Detection 1: Brute Force Login Attempt

**Objective:** Identify repeated failed login attempts against a Windows endpoint.

**SPL:**
```spl
index=main sourcetype=WinEventLog:Security EventCode=4625
| bucket _time span=10m
| stats count by _time Account_Name host src_ip
| where count>=5
| sort - count
```

**Why it matters:** Multiple failed logons in a short period can indicate password guessing, credential stuffing, or unauthorized access attempts.

**Triage Steps:**
1. Identify target account.
2. Identify source IP or hostname.
3. Compare failed logons with successful logons.
4. Determine whether activity is expected or suspicious.
5. Escalate if successful login follows repeated failures.

---

## Detection 2: Suspicious PowerShell

**Objective:** Detect PowerShell commands commonly associated with malware, download cradles, or evasion.

**SPL:**
```spl
index=main powershell ("-enc" OR "EncodedCommand" OR "IEX" OR "DownloadString" OR "Invoke-WebRequest" OR "bypass")
| table _time host user CommandLine Message
```

**Why it matters:** Attackers often use PowerShell because it is built into Windows and can execute commands directly in memory.

**Triage Steps:**
1. Review command line content.
2. Identify user context.
3. Check parent process.
4. Determine whether the command downloaded or executed remote content.
5. Escalate if command is encoded, obfuscated, or unauthorized.

---

## Detection 3: Unusual Process Creation

**Objective:** Use Sysmon Event ID 1 to review process creation events.

**SPL:**
```spl
index=main sourcetype=XmlWinEventLog:Microsoft-Windows-Sysmon/Operational EventCode=1
| table _time host Image CommandLine ParentImage User
| sort - _time
```

**Why it matters:** Process creation data helps analysts understand what ran, who ran it, and what parent process launched it.

**Triage Steps:**
1. Review process name and command line.
2. Check parent-child process relationship.
3. Look for suspicious paths such as Temp, AppData, or Downloads.
4. Determine whether the process should exist.
5. Document findings in an incident report.
