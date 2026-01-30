[nmap docs for flags](https://nmap.org/book/port-scanning-options.html)

[nmap cheatsheet](https://www.stationx.net/nmap-cheat-sheet/)

-sV : Service detection, tries to deteremine version of service on port

-sS : TCP SYN port scan, is the default

-sU : UDP scan

-sTU : TCP/UDP combo scan alias

-Pn : Disable host discovery, only port scan

-A : OS detection, version detection, scanning, traceroute, like a catch-all

-p : specifies port
  -p T:53,U:53 : scans both UDP and TCP port 53
