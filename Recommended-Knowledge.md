#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/What-is-Nmap)
This is a section dedicated to explaining network fundamentals and acronyms used in the wiki. If you are comfortable with the topics listed below, feel free to move onto the [next section of the wiki](https://github.com/JGundy64/using-nmap/wiki/Nmap-Syntax-Basics). 

#### Topics listed below:
1. [CIDR Notation](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#cidr-notation)
1. [Basic TCP/IP and UDP Networking](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#tcp--udp-networking)
1. [Basic Stateful / Stateless Firewall Operation](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#common-firewall-types-and-operation)
1. [Port States](https://github.com/JGundy64/using-nmap/wiki/Recommended-Knowledge#port-states-supported-by-nmap)

## CIDR Notation
CIDR stands for Classless Inter-Domain Routing and was introduced by the [IETF](https://www.ietf.org/) in 1993 ([Original RFC](https://tools.ietf.org/html/rfc1518)) to replace classful networking on the internet. All modern IP addresses consist of two things: the host address (the address of the computer or endpoint) and the network address (or subnet). These two items tell a router or a switch where a packet of information needs to go within a network, or if it needs to be moved to a different network. <br> <br>

CIDR notation is designed to make host and network addressing easier write down. For our purposes, a network address tells a router or computer what network a given host is located on.  The host's IP is the address of the computer located on the network that you're attempting to connect to. <br> <br>

A CIDR address is made up of an IP address and the number of bits enabled in the subnet mask. IPv6 CIDR calculations will not be covered in this wiki at this time, but [here](https://www.calculator.net/ip-subnet-calculator.html) is a tool that can do so for you. In order to find the network address of a computer you will need to identify how many bits are on within the subnet mask.  Then, take all leading bits (including inactive bits) in the address and add them together in each [octet](https://www.techopedia.com/definition/1046/octet-computing). <br> <br> 

Now, using a binary table set up for 8 bits, we can find the number of bits turned on in each octet of the address. <br> <br>

When starting with an IPv4 network mask, the decimal value of all bits enabled within one octet is 255. This is represented by an 8 in CIDR notation because all 8 of the bits are enabled. All IPv4 subnets are made up of 4 octets, each separated by a period. <br> <br>

When starting from a CIDR bit notation, divide by 8 until a remainder is reached, that remainder represents the number of bits enabled in series from left to right in the final octet of the subnet mask. You can then calculate the value of these bits using a table similar to the ones below. <br> <br> 

Two completed examples of subnet mask to CIDR and vice versa have been provided below. 

#### If given a raw subnet value: 
Given: 255.255.248.0 <br> 
1. Since 255 will always equal 8 bits enabled, we know the subnet to be at least 8 + 8 + x + 0. <br> 
2. For the third octet, subtract the left most value in the table below until you have no remainder. <br> 
3. Every time you subtract, place a one in the "bits enabled" row. <br>

Powers (base 2) | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
--------------- | --- | -- | -- | -- | - | - | - | - 
Value           | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 
Bits Enabled    |  1  |  1 | 1  | 1  | 1 | 0 | 0 | 0 

4. Now count how many 1s are in the table. <br>
5. Next replace x in the addition problem in step 1.  <br>
6. The subnet in CIDR is written with a "/" in front, so your subnet is /21!

#### If given CIDR shorthand value:
Given a subnet of /19: <br>
1. Divide by 8. <br>
2. Each division with no remainder is a full octet, we have two, so we know the first two octets of the subnet: 255.255.x.x. <br>
3. For the remainder, place that many 1s from left to right in the bits enabled table below:

Powers (base 2) | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
--------------- | --- | -- | -- | -- | - | - | - | - 
Value           | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 
Bits Enabled    |  1  |  1 |  1 |  0 | 0 | 0 | 0 | 0 

4. Add the number to the next empty octet (from left to right) to get 255.255.224.x <br>
5. Since no value after the first zero in a subnet can be enabled, do not add any more numbers. <br>
6. Adding 128 + 64 + 32 + 16 gives us 224
7. Our /19 subnet mask must be: 255.255.224.0
<br> <br> 
### Now that we have figured out how to calculate subnets
How do we use the subnet information to determine a network address? We do a similar process as mentioned above, but instead of comparing against a binary table, we compare against our subnet first. A step by step walkthrough is provided below: <br>

#### Example
Given: **Host** = 10.10.216.120 and **Subnet** = /20
1. Find which octet the subnet mask ends in (divide the CIDR by 8, rounded up to next whole number, in this case 20 / 8 = 3)
2. Calculate the number of bits in the last octet of the subnet (As demonstrated above)
3. Calculate the number of bits enabled in the host address' corresponding octet (octet 3)

Powers (base 2)              |  7  |  6 |  5 |  4 | 3 | 2 | 1 | 0
---------------------------- | --- | -- | -- | -- | - | - | - | - 
Value                        | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 
Bits Enabled in Host Address |  1  |  1 |  0 |  1 | 1 | 0 | 0 | 0
Bits Enabled in Subnet Mask  |  1  |  1 |  1 |  1 | 0 | 0 | 0 | 0

4. To calculate the network address, find all cells where there is both a 1 in the host address AND a 1 in the subnet mask's enabled bits 
5. Add the corresponding values. 
6. Place this value in the octet that we are focused on
7. Ignore all octets after the octet we just performed our math on
8. Write the new IP address all together and add our original CIDR notation
9. In this example, our network address is 10.10.208.0/20

### Common Subnets and their CIDR Values:
Subnet Mask   | CIDR Value
------------- | ----------
255.0.0.0     | /8 
255.255.0.0   | /16 
255.255.255.0 | /24 
## TCP / UDP Networking
TCP and UDP are two ways of accomplishing the same goal; transmission of data.<br> <br>

The main difference between TCP and UDP network protocols is that TCP guarantees data transmission, whereas UDP does not guarantee data transmission.  Simply put: TCP cares if your data is received, UDP doesn't. <br> <br>

### TCP Operation
One of the big advantages of TCP over UDP is the guarantee that all information is received and is unaltered during transmission. This is accomplished with checksums and sequence numbers embedded into every packet's header. <br> <br>

In order to start a TCP connection, both ends must perform what's commonly referred to as the TCP 3-way handshake using bits set in certain places, called flags. <br>
This handshake from a client to a server consists of 3 packets containing certain flags set in the packet in this order:
1. SYN (to server)
2. SYN ACK (to client)
3. ACK (to server then alternating)

After this process has been performed, the computers simply continue to communicate with ACK messages containing various information inside of them and may set other special flags covered elsewhere in the wiki. <br> <br> 

Ending a TCP connection is done through the use of the FIN flag and a very similar process as was just shown above:
1. FIN (to server)
2. ACK FIN (to client)
3. ACK (to server, connection is now closed)

_Closing_ can be performed at any time by _either side,_ but _opening must be done by the client_. <br> <br>

If a TCP connection drops a packet, a rebroadcast request is sent to the host which the packet should have originated from asking the host to send, starting from the dropped packet, in sequence again. <br>
If a TCP connection closes suddenly, and/or communication is sent out of sequence, the server will respond with an RST (reset) flag set in a packet, telling the client to restart the conversation over again with the TCP 3-way handshake. 

### UDP Operation
The advantage that UDP provides over TCP is speed. A UDP packet is much smaller and faster to both process and transmit, but may not be received in order, intact, or at all. <br> <br>

The only things carried by a UDP packet are the source port, destination port, data, and (optionally in IPv4) a checksum. <br>
There is no connection established in UDP communication, data is simply sent from client to server and visa-versa on a certain port and is hopefully processed.  

## Common Firewall Types and Operation
There are two types of firewalls, Stateful and Stateless. <br>
Some key differences between them are speed, resource usage, and ability to fine-tune rules.  
### Stateful
Stateful firewalls provide the following key things:
1. Constant analysis of all connections in a network
1. Contextual packet filtering based on connection status
1. Data contained within a connection

A stateful firewall keeps a log of all current connections on a network.  This can include what _state_ those connections are in and what kind of data is being transmitted. The biggest downside to stateful firewalls are that they're slower, are dramatically more resource intensive, and oftentimes must be placed on their own dedicated system to operate quickly without impacting users. Another upshot to stateful firewalls is that they detect when TCP packets are sent out of sequence, and can stop some specific kinds of attacks as mentioned elsewhere on the wiki. <br> <br>

Common examples of stateful firewalls are:
1. pfSense
1. Sophos XG
1. Windows Defender Firewall
1. Watchguard

### Stateless 
Stateless firewalls provide the following:
1. Speedy firewall rulings 
1. Resource efficient firewall actions 
1. Low impact to latency behind the firewall

The key benefits of using stateless firewalls are that they take very little resources to run, are comparatively very fast when enforcing their rules, and simple to make rules for. Even a system as small as a raspberry pi can handle running a stateless firewall without seeing a dramatic performance impact. However, they are sometimes vulnerable to some very specific TCP-based workarounds that may allow scans around a firewall. <br> <br>

Common examples of stateless firewalls are:
1. UFW / iptables
1. Cisco Meraki

## Port States Supported by Nmap
According to the nmap website, nmap supports 6 different port states. <br>
The states nmap recognizes are: 
### Open:
An application is actively accepting TCP connections, UDP datagrams, or some other form of connection on the port. Every open port can be considered an avenue of attack. 
### Closed:
An accessible port, but no application is listening on it for connections. Closed ports can still a valuable source of information in determining if a host is online. 
### Filtered:
Filtered ports are ports that nmap can not determine is open or closed. This happens for two main reasons: the nmap probe does not reach the port or is not replied to in any way. This is also sometimes referred to as a packet being "dropped."
### Unfiltered:
This port state is specific to ACK scans and means that a port is accessible. Scanning these ports with other scan types can help to provide better information such as open, closed, or filtered. 
### Open|Filtered:
> Nmap places ports in this state when it is unable to determine whether a port is open or filtered. This occurs for scan types in which open ports give no response. The lack of response could also mean that a packet filter dropped the probe or any response it elicited. So Nmap does not know for sure whether the port is open or being filtered. The UDP, IP protocol, FIN, NULL, and Xmas scans classify ports this way.

[source](https://nmap.org/book/man-port-scanning-basics.html)
### Closed|Filtered:
> This state is used when Nmap is unable to determine whether a port is closed or filtered. It is only used for the IP ID idle scan.

[source](https://nmap.org/book/man-port-scanning-basics.html)

This information is covered in more depth on the official nmap site. For more information, follow [this link.](https://nmap.org/book/man-port-scanning-basics.html) if you have doubts of what those terms mean. 

#### [Next Page](https://github.com/JGundy64/using-nmap/wiki/Nmap-Syntax-Basics)