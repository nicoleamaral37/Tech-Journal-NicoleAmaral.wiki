# [Lab01](https://docs.google.com/document/d/1L8yKUL6daEkZbSZW0KXj9qnJSVdtQ0IQ-ShI2BNZjos/edit?usp=sharing)
## Lab Purpose
In this lab, we configured a pfSense firewall to our personal student LAN's, and then configured a win10 system that is connected to the internet.
***
## Lab Notes
### Assigning Interfaces
### Set Interfcae IP Address
 
***
## Troubleshooting
Left wks01 ideling on pfsense login page, firewall would log an authentication error for user admin from 10.0.5.37 when I tried to login with porrect credentials. Ctrl+c on the firewall fixed it. 
***
## New Technical Terms / Lab Steps
- **What is pfSense?** - I’m pretty new to this side of computing so I didn’t really have an idea of what this service was besides it’s a firewall OS that we were using for routing between our LAN and WAN. Through their website, I found out that it is an open source project that is meant to be used as a firewall and router. It runs on FreeBSD because it offers wireless support, good network performance, and pfSense was already based off of it from the beginning.

- **Hops** - I had heard this previously in NET-150 but needed a bit of a refresher. Basically, it is the transfer of data between two network devices, like routers ([Lenovo](https://www.lenovo.com/us/en/glossary/what-is-a-hop/?orgRef=https%253A%252F%252Fwww.google.com%252F&srsltid=AfmBOoq29V7V2_28Y2p_Jl22p_Elh0NHCXepCr2Ouu2foH5L62eGxHCW)). Every router or node that the data reaches is another node. This route can change every time, depending on what is the fastest.

- **Adapter type/model** - When I was configuring my VM’s for this lab, I was unsure what I was looking at in the adapter model section of choosing  a network adapter. The default seems to be VirtIO, a virtual interface that uses the hosts devices which speeds things up a lot because there’s no emulation of physical devices ([libvirt](https://wiki.libvirt.org/Virtio.html))). I ended up using Intel e1000 because I saw it during the demonstration, but it just seems to be a way to emulate physical hardware, specifically an Intel NIC. 