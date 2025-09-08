#  Lab 02
## Lab Purpose
Now that we have set up our firewall, our first workstation, and connectivity, it is time to set up our own DNS server/Active Directory (ADDS). This will be useful as we continue to grow our domain on the 10.0.5.0/24 network.
## Lab Notes
After creating our AD, We're going to been to join all prior and former boxes to it. This will look different on other OS's.
WKS01 as an example:
* Control panel > system and security > system > change settings > Change > domain box (nicole) > user - nicole.amaral-adm | pass - :)

## New Technical Terms / Lab Steps

DSRM - Directory Services Restore Mode, is for admins to repair, restore, or recover AD.    In order to use it (in case of emergency) you need to set up a DSRM local admin account. When things do go wrong, go to advanced boot options on start up and select DSRM. The password for your local admin account should be changed every so often because it can be a security risk since that account most likely won't be used often.  

What is an AD forest? - A forest is the top level of an AD environment. It is a collection of trees; trees are groups of one or more domains that share a contiguous namespace (like cool.example.com and awesome.example.com). There are a bunch of different forest models, we're creating the simplest which is single forest, single domain.

Local loopback adapter - It is a virtual network interface, it allows the host to communicate within itself. 127.0.0.1 (localhost) is the most common.