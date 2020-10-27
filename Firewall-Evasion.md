#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/Nmap-Output-Options)

Oftentimes, the methods that nmap uses to scan are blocked by a firewall in various places. This can be by a router's built-in firewall, the remote host's firewall, a dedicated firewall, and anything in between. For this reason, it may be necessary to perform some more invasive methods to evasion than discussed previously to get an accurate scan result. 

## Timing (-T [ 0-5 ] or --max-rate [ number ])
One general thing that most firewall and IDPS systems look for when determining what is and is not good traffic is the rate at which data is coming in. Sometimes, nmap's default setting is fast enough to trigger small rate-limiting bans on your scanning system. The "-T" Option is used to tell nmap a relative speed to send packets at, by default 3. The "--max-rate" option is used to set the exact rate at which nmap will send packets per second to the remote host. Although slowing down the rate at which the scan completes, this can help us avoid banning our network scanner. 

## Packet Fragmentation (-f)
Packet fragmentation refers to, in this case, splitting up the nmap's packet header amongst multiple packets instead of one. Since stateful firewalls do sometimes inspect packet headers, this can help in avoiding some firewall bans. 

## IP Decoys or Spoofs (-D [ IP1 ], [ IP2 ], [ ME ], etc... )
Using the decoy option creates fake scans originating from either fake or legitimate IP addresses against a network. This can be helpful for network stress testing or causing some firewall systems to not ban your real IP for a little while. Using "ME" allows you to set the position in the scan in which your real IP will be used. Doing so at later numbers makes it less likely to be detected or treated as the real scanner. <br> <br>

**Sources:** <br>
[Timing](https://nmap.org/book/man-performance.html) <br>
[Fragmentation and Decoys](https://nmap.org/book/man-bypass-firewalls-ids.html)

#### [Next Page](https://github.com/JGundy64/using-nmap/wiki/Pre-Made-Commands)