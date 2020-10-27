#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/Firewall-Evasion)
This is by no means an exhaustive list of every single potentially useful command and option combination nmap has, but here are a few generic scans that I have found incredibly useful during Cyber Defense Competition specifically. Remember to use CIDR notation when inputting network addresses! <br> <br>

## nmap -sL -oN hosts [ network address ]
This is a command that is useful for simply figuring out what systems are on a network. This scan does not send any packets to the targeted hosts, but instead uses ARP requests to figure out what systems are online because they will tell us who they are. All output in the terminal will be copied to the file "hosts" in the directory in which you ran nmap inside of, the file will be created if it does not exist, and overwritten if it does.

## nmap -sn -oN hosts [ network address ]
This command is useful for quick and dirty scans that you know won't be interrupted by an IDPS system or firewall. it will simply ping all hosts in the provided network. All output in the terminal will be copied to the file "hosts" in the directory in which you ran nmap inside of, the file will be created if it does not exist, and overwritten if it does.

## nmap --top-ports 100 -sV -O -oN services [ host ]
This command is a faster way to scan a host's services and gain as much information on a specific host within a relatively short amount of time. This set of options will only scan the top 100 most commonly used ports, figure out as much service information as it can from them, and attempt to figure out the host's operating system information. All output in the terminal will be copied to the file "services" in the directory in which you ran nmap inside of, the file will be created if it does not exist, and overwritten if it does. 

## nmap -Pn --script vuln -O -oN vulns [ host ] 
This set of options is used in vulnerability enumeration. This scan assumes the remote host is online, will list out all vulnerabilities and services found on a host, the OS information for easier identification later, and copies all terminal output to a text file called "vulns" in the directory from which you ran nmap from. 

#### You've reached the end of the wiki, if you didn't see a topic related to nmap that you'd like to see, _please_ [submit an issue through GitHub](https://github.com/JGundy64/using-nmap/blob/main/CONTRIBUTING.md) or message me on Discord. 