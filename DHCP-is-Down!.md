My goat - [Microsoft Documentation](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=gui)

1. In PowerShell: Install-WindowsFeature DHCP -IncludeManagementTools

On Server Manager: 
1. ALl servers tab
- add roles and features for fs01
- mark DCHP box
2. Click new DHCP side tab, fs01 should be there
3. Right click on fs01 > DHCP Manager
4. fs01 > Right click on IPv4 > new scope
5. Complete config for wizard
6. Make sure default gateway is configured

On wks01:
1. get rid of that temp static IP address, 
- Obtain an IP address automatically
- Obstain DNS server address automatically

All done :)