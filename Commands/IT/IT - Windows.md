## User accounts and groups (Command Prompt)
```
net user                            List users on the computer
net user LabUser                    Show account properties and password dates
net user LabUser * /add             Create a user with a prompted password
net user LabUser *                  Reset the user's password interactively
net user Labuser newpassword        Reset the user's password AND creates new password
net user LabUser /passwordreq:yes   Require a password
net user LabUser /passwordchg:yes   Permit user to change own password
net user LabUser /active:no         Disable the account
net user LabUser /active:yes        Re-enable the account
net localgroup                      List local groups
net localgroup LabGroup /add        Create a standard local group
net localgroup LabGroup             Show group members
net localgroup LabGroup LabUser /add      Add user to the standard group
net localgroup LabGroup LabUser /delete   Remove user from the group
net user LabUser /delete            Delete the disposable test user
```
## Password policy and aging (Command Prompt)
```
net accounts                        View current account/password policies
net user LabUser                    Inspect password last set and expiration
net accounts /maxpwage:90           Set example maximum password age in days
net accounts /minpwage:1            Set minimum days before password change
net accounts /minpwlen:14           Set example minimum password length
net accounts /uniquepw:10           Set password history length
net help user                       Show NET USER documentation
net help accounts                   Show NET ACCOUNTS documentation
```
## User accounts and groups (PowerShell)
```
Get-LocalUser
Get-LocalUser -Name LabUser | Format-List *
Get-LocalGroup
Get-LocalGroupMember -Group LabGroup
$Password = Read-Host "Enter password" -AsSecureString
New-LocalUser -Name LabUser -Password $Password
Set-LocalUser -Name LabUser -Password $Password
Disable-LocalUser -Name LabUser
Enable-LocalUser -Name LabUser
New-LocalGroup -Name LabGroup
Add-LocalGroupMember -Group LabGroup -Member LabUser
Remove-LocalGroupMember -Group LabGroup -Member LabUser
```
