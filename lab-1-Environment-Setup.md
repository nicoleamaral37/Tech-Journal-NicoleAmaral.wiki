# Lab Purpose
Recreate a similar environment to the one that we worked on in [SYS-265](https://github.com/nicoleamaral37/Tech-Journal-NicoleAmaral/wiki/SYS255). In this lab we configured 4 vms, FW01 (Firewall), WKS01 (workstation), AD01 (server core with active directory, domain controller), and MGMT01 (management server).
***

# Lab Notes

### How to install needed features on MGMT01 for this lab:
Select your server (mgmt01) > add roles and features > next > Role-based or feature-based installation (default) > next > select your server (mgmt01) > next > next > add remote server administration tools > if you get a popup for required features select “add features” > deselect “Feature Administration Tools” > Under “Role Administration Tools” only select “AD DS and AD LDS Tools”, “DHCP Server Tools”, “DNS Server Tools”, “File Services Tools”

***

# Troubleshooting
<img width="608" height="159" alt="image" src="https://github.com/user-attachments/assets/9353cae3-dfc1-448b-a2f1-cf3cfc265cdf" />

When I was trying to check the first three hops of the route, I kept getting an error saying that the name "champlain.edu" could not be resolved. Somehow I think I messed up the netwokring somewhere on AD01 and it was using ipv6 instead of ipv4 (nslookup showed ::1 as the address). I fixed this by going into the console on AD01 and switching the adapter over to ipv4 with **Disable-NetAdapterBinding -Name "Ethernet 2" -ComponentID ms_tcpip6**.

***

# Further Research

### What is lusrmgr.msc?
Local User Manager is a microsoft management console allowing you to see and edit all users and groups along with whatever permissions they have. Different from user accounts in control panel since it gives you more much more information. In this lab, we used it to create a local account for WKS01 with administrator membership.

<img width="494" height="318" alt="image" src="https://github.com/user-attachments/assets/88dd48ae-02f7-4520-8a04-d43cad6f33f9" />


### What is Windows Server Core and SConfig?
Server configuration came out with Windows Server 2008 R2 Core, a simplistic menu interface for an extremely light-weight version of Windows Server. ([Pronichkin](https://pronichkin.com/SConfig.html)). Windows Server Core
has no GUI and completely relies on both SConfig and PowerShell. It is also lacking quite a few of default roles and features that Windows Server has. And of course, it takes up a minimal amount of computing space

### When is the alternate/secondary DNS used?
Incase the primary DNS server is unreachable, there is a backup making your server still reachable. Good idea for critical infrastructure or if there is any money involved.
