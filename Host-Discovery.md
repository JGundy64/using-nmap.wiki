#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/Nmap-Syntax-Basics)
Nmap uses 3 main methods of discovering if a host is online. The default way is by sending out an ARP request to all addresses, in a random order, within a range supplied, or at a single host IP address. Another way is to simply use ICMP Echo requests (aka ping) against the target system or network and see who replies. Alternatively, you can tell nmap to treat a host as online and do your own port analysis by seeing what ports are open at a given IP. 

### ARP Scanning (-sL or no options)
In order to use an ARP request scan, use the -sL option or no option as -sL is the default scan option. This scan, after finding a host that is online, will also scan the top 1000 most commonly used ports on a host to see if any respond to TCP or UDP packets on those ports. Some modern IDS/IPS systems will create an alert for this kind of activity, but it is not instantly suspect activity due to all routers and some switches using ARP requests to build internal network maps. 

### Ping Scanning (-sn)
In order to ping all hosts and not use an ARP request, use to -sn option. This option _does not_ scan an online host's ports and can be blocked by certain firewall rules. This is a very fast scan as it does not perform port scanning afterwards, but may not see every single system. Many IDS/IPS systems will detect this instantly if not whitelisted and will raise an alarm instantly if not outright banning of the scanning system. However, some networks have heartbeat detection on hosts in the form of pings, so ping scanning may actually be more stealthy than ARP scanning. 

### Port Analysis _Only_ (-Pn)
In order to skip the host discovery step completely and assume all hosts supplied are online, you must use the -Pn flag. This flag can be useful if the previous two methods are blocked or getting your system banned, but you know a host is online at a certain address and has at least some service running.

#### [Source](https://nmap.org/book/man-host-discovery.html) 

#### [Next Page](https://github.com/JGundy64/using-nmap/wiki/Protocol-Based-Options)