### Ping Scan
[Ping Scan Source Code](https://github.com/nicoleamaral37/Tech-Journal-NicoleAmaral/blob/main/EthHack/sweeper.sh)

### Fping Scan
[Fping Scan Source Code](https://github.com/nicoleamaral37/Tech-Journal-NicoleAmaral/blob/main/EthHack/fpingSweep.sh)

### Nmap Scan
[nmap Scan source code](https://github.com/nicoleamaral37/Tech-Journal-NicoleAmaral/blob/main/EthHack/nmapSweep.sh)

### Troubleshooting

I was stuck on two main things during this assignment: the regex for an IP address, and figuring out how to grep an fping scan.

**Regex IP**

I haven't used regex in a long time and I'm not particularly experienced with it, so it took me a bit to get it right. In the end I ended up mainly using regex for the last octet (the only variable part) of the IP range we were working with. I could easily adapt it to work for any IP range, though it would not have the correct edge cases in its simplest form. Here is the regex 10\.0\.5\.[0-9]+

**Grep fping**

This one took me longer than I would have liked to figure out, fping outputs to stderr and grep only filters from stdout. In order to get it working, I had to redirect the fping output to stdout with 2>&1 (send stderr '2' to the stream of stdout '1')