## AD PS Commands
Make an OU in the domain root
````
New-ADOrganizationalUnit "Software Deploy"
````
OR

Create an OU in a specfic domain
````
New-ADOrganizationalUnit "Software Deploy" -path "DC=nicole,DC=local"
````
Move Users
````
Move-ADObject -Identity "CN=John Smith,CN=Users,DC=nicole,DC=local"  -TargetPath "OU=NewOU,DC=nicole,DC=local"
````

Move Computers
````
Move-ADObject -Identity "CN=PC001,CN=Computers,DC=nicole,DC=local" -TargetPath "OU=NewOU,DC=nicole,DC=local"
````

Remove protection from accidental deletion (Because I accidentally set it)
````
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=nicole,DC=local" -ProtectedFromAccidentalDeletion $false
````

Delete an OU
````
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=nicole,DC=local" -Confirm:$false
````

## Search for Event Logs in Powershell

````
Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Application Management Group Policy';Level=4} | Where-Object {$_.Message -like "*install*" -and $_.Message -like "*PuTTY*"}
````