# Test Commands for Generating Lab Events

## Failed Login Simulation
Use Windows lock screen or a test local account and intentionally enter the wrong password several times.

## PowerShell Test Event
Run PowerShell as a normal user and execute:

```powershell
Write-Host "SOC Lab PowerShell Test"
```

## Suspicious PowerShell Simulation
For safe lab-only detection testing, run a harmless command containing suspicious keywords:

```powershell
powershell.exe -ExecutionPolicy Bypass -Command "Write-Host 'SOC lab test only'"
```

## Sysmon Process Creation Test
Open Command Prompt and run:

```cmd
whoami
ipconfig
net user
```

Then search Sysmon EventCode=1 in Splunk.
