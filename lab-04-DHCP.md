# Lab 03
## Lab Purpose
It is crucial to have a DHCP server if you are going to manage a whole domain. DHCP allows for IP addresses to be automatically assigned to devices, instead of a sys admin assigning each one manually. DHCP comes with a scope of available IP addresses, and a lease so no one device keeps one address to itself; especially if its not using it. 
## Lab Notes / Commands

Setting lease: Be in root > Add to dhcpd.conf > Systemctl restart dhcpd > go to wks01, cmd > ipconfig /release > ipconfig /renew > ipconfig /all (to see updated lease times).

## New Technical Terms / Lab Steps
LDAP - Lightweight Directory Access Protocol is an industry standard protocol for accessing and managing directory services, AD in our case. It uses TCP or UDP on port 389. [This](https://wiki.wireshark.org/LDAP) Wireshark article shows various examples of LDAP traffic

Rogue Detection - Validates whether or not a DHCP server is authorized to lease addresses to DHCP clients

Rogue Authorized Server - A DHCP server that implements rogue detection and is thus authorized by rogue detection. This is to prevent against rogue DHCP attacks. [This Website](https://www.golinuxcloud.com/detect-rogue-dhcp-server-wireshark/) shows the process of finding a rogue DHCP server through Wireshark.