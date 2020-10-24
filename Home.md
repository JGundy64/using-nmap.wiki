# Welcome to the wiki!
## Disclaimer
This wiki **is not** maintained by or intended to replace the nmap project documentation.  This _is_ meant to act as a basic learning reference for those new to cyber security, penetration testing, and general nmap usage.  Not to mention less daunting than looking through man pages.

### Official nmap documentation can be found on their website [here.](https://nmap.org/book/man.html#man-description)

# Legal Notices

The _nmap reference guide_ (C) 2005–2020 Insecure.Com LLC is licensed using the [Creative Commons Attribution License v3.0](https://creativecommons.org/licenses/by/3.0/) and was originally created by Gordon "Fyodor" Lyon in 1997 and has since then been developed by hundreds of people. David Fifield and Daniel Miller especially for their multi-year contributions. The original guide can be found [here.](https://nmap.org/book/man.html)

Please note that in some states and countries performing scans on networks you do not own or have **EXPLICIT, WRITTEN** permission from is considered **illegal.** While this guide will show how to perform scans that are difficult to detect, do know that these scans are still visible and can still be tracked. 

### Even in states or countries where network scans are legal, your ISP can and at at times may be legally compelled to terminate your services. 
### Do _NOT_ under any circumstances scan machines or networks that are not yours. 

I take no responsibility for the actions of others who may have used this guide. 

# Table of Contents
1. [What is Nmap?](https://github.com/JGundy64/using-nmap/wiki/What-is-Nmap)
1. [Recommended Knowledge](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge)
    1. [CIDR notation](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#cidr-notation)
        1. [Converting to CIDR](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#if-given-a-raw-subnet-value)
        1. [Converting from CIDR](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#now-that-we-have-figured-out-how-to-calculate-subnets)
    1. [TCP / UDP Networking](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#tcp--udp-networking)
        1. [TCP Operation](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#tcp-operation)
        1. [UDP Operation](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#udp-operation)
    1. [Common Firewall Types](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#common-firewall-types-and-operation)
    1. [Port States](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#port-states-supported-by-nmap)
1. [Nmap Syntax Basics](https://github.com/JGundy64/using-nmap/wiki/Nmap-Syntax-Basics)
1. [Host Discovery](https://github.com/JGundy64/using-nmap/wiki/Host-Discovery)
1. [Protocol Based Options](https://github.com/JGundy64/using-nmap/wiki/Protocol-Based-Options)
    1. [TCP Options](https://github.com/JGundy64/using-nmap/wiki/Protocol-Based-Options#tcp-packet-options)
    1. [UDP Options](https://github.com/JGundy64/using-nmap/wiki/Protocol-Based-Options#udp-packet-options)
1. [Port Specification and Scan Order](https://github.com/JGundy64/using-nmap/wiki/Port-Specification-and-Scan-Order)
1. [Nmap Scripts and Service Scanning](https://github.com/JGundy64/using-nmap/wiki/Nmap-Scripts-and-Service-Scanning)
1. [OS Detection](https://github.com/JGundy64/using-nmap/wiki/OS-Detection)
1. [Output Options](https://github.com/JGundy64/using-nmap/wiki/Nmap-Output-Options)
1. [Firewall Evasion](https://github.com/JGundy64/using-nmap/wiki/Firewall-Evasion)
    1. [Timing](https://github.com/JGundy64/using-nmap/wiki/Firewall-Evasion#timing--t--0-5--or---max-rate--number-)
    1. [Spoofing](https://github.com/JGundy64/using-nmap/wiki/Firewall-Evasion#ip-decoys-or-spoofs--d--ip1---ip2---me--etc-)
1. [Useful Pre-made commands](https://github.com/JGundy64/using-nmap/wiki/Pre-Made-Commands)
1. Special Thank-Yous and acknowledgements (coming soon)