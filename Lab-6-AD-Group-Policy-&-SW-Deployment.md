Make an OU in the domain root
````
New-ADOrganizationalUnit "Software Deploy"
````
OR

Create an OU in a specfic domain
````
New-ADOrganizationalUnit "Software Deploy" -path "DC=nicole,DC=local"
````

Remove protection from accidental deletion
````
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=nicole,DC=local" -ProtectedFromAccidentalDeletion $false
````

delete
````
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=nicole,DC=local" -Confirm:$false
````