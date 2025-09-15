# Lab 03
## Lab Purpose

## Lab Notes / Commands
### Pre-lab setup for ALL **future** machines:
- Change machine hostname
- set IP address, gateway, DNS, domain
- Create a privileged user, separate from root. The wheel group in Rocky Linux's case
- domain join

### Network setup
'sudo nmtui' > edit a connection > ens18 > edit > change IPv4 to manual > show > IPv4 - 10.0.5.3 > gateway - 10.0.5.2 > DNS servers - 10.0.5.5 > Search domains - nicole.local
## Troubleshooting
I was stuck on setting up my network adaptors with nmtui. I would fill out the network information and hit ok but I would get the error "_unable to save connection error checking authorization gdbus.freedesktop.dbus.error. serviceunknown: the name is not activtable_".  Long story short I needed to do _'sudo nmtui'_ not just 'nmtui'.

Wks01 was blocking pings and ssh from dhcp01, go into Window’s firewall on WKS01 Windows defender firewall advanced > windows defender firewall properties > domain profile > inbound connections > allow
## New Technical Terms / Lab Steps
What is DHCP? -

Linux Kernel -

How does SSH work? -

### Linux Commands
touch - Create an empty file

cat - See contents of file

pwd - Show current working dir

chmod - Change file permissions

man <cmd name> - Manual page for specified command 


