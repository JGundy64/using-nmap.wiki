#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/Port-Specification-and-Scan-Order)
Nmap comes with a powerful scripting engine built into it which has some very useful scripts installed by default. I've listed some commonly helpful scripts below in order of average execution time and severity when picked up by IDPS systems. <br> <br>

## Default (-sC)
The default set of scripts are described as "generally useful scripts" that are supposed to be non-intrusive, speedy, reliable and not incredibly verbose. This set of scripts is often a starting point for figuring out what services are on a host or a network, and is incredibly useful with very little user interaction or tuning needed. 

## Broadcast (-script broadcast)
This script helps nmap find hosts that will only respond to broadcast messages. I've found this acts similar to the default scan method using ARP requests. 

## Safe (--script safe)
The safe set of scripts are designed to augment a scan without being intrusive to the remote host. These scripts are mostly general network discovery similar to a system being connected to a network for the first time. These scripts also are designed to try to not crash or exploit anything on a remote host and are sometimes a little harder for IDS systems to detect, especially when used against a single host. 

## Discovery (-script discovery)
The discovery scripts are designed to augment the network discovery nmap can provide by querying public data in a network such as: SMB shares, HTML titles, SNMP system details, etc. This is also sometimes not picked up by IDS systems, and almost never will lead to a ban simply because all of this information should be public on a network. 

## Service Scanning (-sV)
The service scanning group of scripts will probe version and service information on a remote system. This script _does not_ enumerate vulnerabilities on a system, but enhances what information will be gathered by the scanner. This is oftentimes noticed by IDS/IPS systems and will generate an alert, but not always a ban. 

## Vulnerabilities (--script vuln)
The vulnerability detection scripts are a set of scripts that attempt to find and enumerate vulnerabilities on a system or network. These scripts are almost always picked up as a scan by IDS systems and sometimes will trigger an automated ban, but are incredibly useful in determining if a host is vulnerable and what exactly it is vulnerable to. This script can be almost too verbose at times, and comes with a lot of information and thus takes a comparatively long time to complete.  

## All Except ___ (-script "not ___")
This syntax combination will load all scripts except a specific script or list of scripts.

## Script A and Script B (-script "A and B" [or] -script A,B)
This syntax combination will load multiple scripts and only the scripts listed. <br> <br>

There are many more scripts and use cases, but do note that some scripts get incredibly specific and may not be as commonly useful. However, you can find all pre-installed scripts in the nmap data directory (dependent on your installation). Common locations are ```%appdata%\nmap``` on Windows and ```/usr/share/nmap``` on Linux with file extensions of ```.nse```. 

#### [Source](https://nmap.org/book/nse-usage.html#nse-categories)

#### [Next Page](https://github.com/JGundy64/using-nmap/wiki/OS-Detection)
