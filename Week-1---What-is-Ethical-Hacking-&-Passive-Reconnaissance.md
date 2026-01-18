**Definition of Penetration Testing**

“defined as a legal and authorized attempt to locate and successfully
exploit computer systems for the purpose of making those systems
more secure” - Engebretson

***

**Types of Security Assessments**
* Vulnerability Scanning/Assessment
  * Identifying and fixing _potential__ vulnerabilities 
* Penetration Testing
  * Identifying, exploiting, and fixing __proven__ vulnerabilities with the targets knowledge
* Red Teaming
  * Evading detection (unlike pen testing)
* Adversary Emulation
  * Attempting to recreate a specific adversary/threat

***

**Phases of Pen Testing**

**_1. Reconnaissance_**
  * Identify potential targets without interacting with their environment
  * Passive - using OSINT
  * Active - Interacting with the target, anything beyond public access
  * Potential Info gathered with Recon
    * Network Info
    * Systems
    * Web Apps
    * Security Tools
    * People
    * Partners
  * Passive Recon sources
    * Domain Registration
    * IP Address Registration With IANA
    * Google Dorking
    * Shodan
      * Search engine for servers
  * Passive Recon Tools
    * TheHarvester
      * Used to query multiple search engines (Google is picky)
    * Netcraft
    * Metagoofil
      * For extracting metadata from public documents
  * DNS Recon
    * DNS can provide systems to target in phase 2 (scanning)
    * Nslookup and Dig (Domain Info Groper)
    * Dnsrecon is a Python tool for further data collection
    * Mxtoolbox for finding email providers, DNS info, whois info


2. Scanning
  * Scan for live hosts while trying to identify potential vulnerabilities
  *

3. Exploitation
  * Attempt to exploit the vulnerabilities found during scanning

4. Post-Exploitation & Maintaining Access
  * Maintain persistence, pivot, escalate privileges

5. Reporting