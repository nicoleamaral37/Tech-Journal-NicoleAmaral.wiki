# [Lab01](https://docs.google.com/document/d/1L8yKUL6daEkZbSZW0KXj9qnJSVdtQ0IQ-ShI2BNZjos/edit?usp=sharing)
## Lab Purpose
In this lab, we configured a pfSense firewall to our personal student LAN's, and then configured a win10 system that is connected to the internet.
***
## Lab Notes
### Cable Interfaces
- While looking at your VM summary page for the firewall, click on hardware > Network Device (net0/net1).
- net0 will be set to our WAN, net1 will be set to our LAN
![Network Devices](<img width="1143" height="445" alt="image" src="https://github.com/user-attachments/assets/09a1bc07-75a4-4c75-bc18-2fe40958f678" />)
- After powering our firewall on, it will show incorrect information that we will fix in the next section.
### Assign Interfaces
We will now set our interfaces to the correct ones, pfSense assumes that the first interface is our LAN, when it is actually our WAN
- Select 1 > insure that the MAC addresses displayed line up with your WAN for em0 and LAN for em1 > do not config VLANS > assign em0 to WAN > assign em1 to LAN > skip optional interface.
![Firewall Menu](<img width="1029" height="413" alt="image" src="https://github.com/user-attachments/assets/6518c1a1-9489-478d-8127-6db0152afab8" />)
### Set Interface IP Address
First we will set up our WAN's IP
- Select 2 > select 1 > pick WAN > do not use DHCP as IPv4 address > select /24 subnet mask > upsteam gateway is 10.0.17.2 > use 10.0.17.2 as IPv4 name sever, too > no IPv6 DHCP or HTTP for GUI.
Now we will set up out LAN's IP
- Select 2 > select 1 > do not use DHCP as IPv4 address > the LAN IP is 10.0.5.2 > select /24 subnet mask > no upstream gateway > no DHCP > no ipv6 > no LAN DHCP server > no HTTP.
### Set Hostname/Computer Name on our Workstation
- Open our wks, login with champuser creds > open file explorer > right click "This PC" > properties > change settings > change (next to rename this computer) > rename to wks01-Nicole
- You'll want to make sure this worked with whoami and hostname commands.
### Firewall (fw01) GUI Config
- Access pfSense homepage by typing your LAN's IP (10.0.5.2) into a browser on wks > login is default pfSense password > skip wizard and leave settings unchecked to override DNS server on WAN.
- System wizard info to fill out - hostname: fw1-nicole > domain: nicole.local > primary DNS: 8.8.8.8 > secondary DNS: 1.1.1.1 (cloudflare)
- Configure WAN interface
- Set root password - System > user manager

*** 
## Troubleshooting
Left wks01 ideling on pfsense login page, firewall would log an authentication error for user admin from 10.0.5.37 when I tried to login with porrect credentials. Ctrl+c on the firewall fixed it. 
***
## New Technical Terms / Lab Steps
- **What is pfSense?** - I’m pretty new to this side of computing so I didn’t really have an idea of what this service was besides it’s a firewall OS that we were using for routing between our LAN and WAN. Through their website, I found out that it is an open source project that is meant to be used as a firewall and router. It runs on FreeBSD because it offers wireless support, good network performance, and pfSense was already based off of it from the beginning.

- **Hops** - I had heard this previously in NET-150 but needed a bit of a refresher. Basically, it is the transfer of data between two network devices, like routers ([Lenovo](https://www.lenovo.com/us/en/glossary/what-is-a-hop/?orgRef=https%253A%252F%252Fwww.google.com%252F&srsltid=AfmBOoq29V7V2_28Y2p_Jl22p_Elh0NHCXepCr2Ouu2foH5L62eGxHCW)). Every router or node that the data reaches is another node. This route can change every time, depending on what is the fastest.

- **Adapter type/model** - When I was configuring my VM’s for this lab, I was unsure what I was looking at in the adapter model section of choosing  a network adapter. The default seems to be VirtIO, a virtual interface that uses the hosts devices which speeds things up a lot because there’s no emulation of physical devices ([libvirt](https://wiki.libvirt.org/Virtio.html))). I ended up using Intel e1000 because I saw it during the demonstration, but it just seems to be a way to emulate physical hardware, specifically an Intel NIC. 