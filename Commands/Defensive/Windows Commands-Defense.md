## Endpoint and account inventory (powershell)
```
Get-ComputerInfo
Get-CimInstance Win32_OperatingSystem
Get-CimInstance Win32_ComputerSystem
Get-Process
Get-Service
Get-ScheduledTask
Get-HotFix
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember -Group Administrators
whoami
whoami /groups
whoami /priv
Get-NetTCPConnection
Get-NetTCPConnection -State Listen
Get-NetUDPEndpoint
Get-Disk
Get-Volume
Get-BitLockerVolume
```
## Defender, firewall and auditing (powershell)
```
Get-MpComputerStatus
Get-MpPreference
Get-MpThreat
Get-MpThreatDetection
Get-NetFirewallProfile
Get-NetFirewallRule -Enabled True
Get-NetFirewallPortFilter
Get-NetFirewallAddressFilter
Get-WinEvent -ListLog *
Get-WinEvent -LogName System -MaxEvents 30
Get-WinEvent -LogName Application -MaxEvents 30
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624} -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4720} -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational';Id=4104} -MaxEvents 20
auditpol /get /category:*
wevtutil el
```
## File integrity, metadata and permissions
```
Get-Item .\sample.bin | Format-List *
Get-FileHash .\sample.bin -Algorithm SHA256
Get-FileHash .\sample.bin -Algorithm SHA512
Get-AuthenticodeSignature .\signed-file.exe
Get-Acl .\sample.bin | Format-List
Get-Item .\sample.bin -Stream *
Format-Hex .\sample.bin
```
