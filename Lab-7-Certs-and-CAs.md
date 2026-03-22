## Installing RSAT for CA
Add Roles and Features > Click Next until you reach Features > Expand Remote Server Administration Tools > Expand Role Administration Tools > Select Active Directory Certificate Services Tools > Click Next > Install


## Need to redirect CA from local to ad01
<img width="424" height="343" alt="image" src="https://github.com/user-attachments/assets/991fc2a7-84a1-452b-8b61-c46752a40ca1" />


## Adding snap-in
File > add/remove snap-in > add “Certificates” > “My user account” > ok

## Windows Admin Center not installing
Error:
"Register-WACLocalCredSSP: Failed to register CredSSP session configuration. 
Error: Service 'Windows Remote Management (WS-Management) (winrm)' stop failed."
````
# Restart WinRM service
Stop-Service WinRM -Force
Start-Service WinRM

# Verify it's running
Get-Service WinRM

#uninstall any left over components
Get-WmiObject -Class Win32_Product | Where-Object { $_.Name -like "*Admin Center*" } | ForEach-Object { $_.Uninstall() }

Restart-computer
````

## How to install AD and DNS settings on WAC

Settings (gear icon) > extensions

To get WKS01 to connect on WAC
````
# Enable WinRM
Enable-PSRemoting -Force

# Restart WinRM
Restart-Service WinRM
````
