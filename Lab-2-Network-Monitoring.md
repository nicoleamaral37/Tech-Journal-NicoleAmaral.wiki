## Lab Notes
### Enabling SNMP in PfSense

On the PfSense web GUI: Services > SNMP

<img width="551" height="443" alt="image" src="https://github.com/user-attachments/assets/da3a3225-2fb2-43b6-b5f2-188885abc30f" />

Restart the server

<img width="1160" height="69" alt="image" src="https://github.com/user-attachments/assets/6f2f27b0-9795-42f8-b2e0-d240d6db6552" />

### Installing nslookup on Linux
sudo dnf install bind-utils -y

### snmpd.conf
in /etc/snmp/snmpd.conf (after moving original .conf to a bak, snmp.conf should be blank)
<img width="525" height="70" alt="image" src="https://github.com/user-attachments/assets/b1cc8a03-59e8-471a-bb46-2a23ea593224" />

sudo systemctl enable snmpd && systemctl start snmpd
sudo firewall-cmd --add-service=snmp --permanent
sudo firewall-cmd --reload

### Installing SNMP on windows server

On ad01: Install-WindowsFeature SNMP-Service -IncludeAllSubFeature -Verbose

-OR-

on the dashboard: manage > Add Roles and Features > select ad01 as server > find SNMP Service on the features tab > install

### Installing SNMP-tools Remote Admin
on the dashboard: manage > Add Roles and Features > select mgmt01 as server > find remote server admin tools  in features > select SNMP Tools > install

### Installing OpenSSH on ad01 (Windows Server Core)
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'


***


## Troubleshooting

I forgot to add nicole.local to the search domain in nmtui. Then restart with 'sudo systemctl restart NetworkManager'

When I was trying to enable remote event log management through ssh on ad01, I forgot to open a powershell instance and I kept having errors


***

## Further Research

_Breakdown of 'snmpwalk -Os -c SYS265 -v2c web01-nicole system'_

_How does the snmpd.conf file we wrote work?_

<img width="711" height="131" alt="image" src="https://github.com/user-attachments/assets/4c3b36ef-0a74-4acf-88d3-f08aff54430f" />



_TCPdump_

It is a command line packet analyzer, like wireshark w/o the GUI.

