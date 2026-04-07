##  Install nslookup
````
sudo apt update
sudo apt install dnsutils
````

<img width="645" height="340" alt="image" src="https://github.com/user-attachments/assets/1119be41-8c8f-499d-82ed-673715250c98" />

Restart Ubuntu Connection
````
sudo nmcli con down ens18
sudo nmcli con up ens18

#OR

sudo netplan apply
````

## How to Install OpenSSH
````
# open PS as admin
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

````

# SSHing in

````
ssh <username>@<domain>@<host>
# ex. nicole.amaral-adm@nicole.local@mgmt01-nicole
````

## Flush DNS Cache on Ubuntu
````
sudo resolvectl flush-caches
````