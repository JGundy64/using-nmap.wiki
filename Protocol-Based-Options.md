#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/Host-Discovery)
Through nmap, you can use certain options to manipulate the flags set in a TCP packet or sending **only** UDP datagrams. These various options can be used to receive different responses depending on the system, service, or firewall type in place as explained below.
## TCP Packet Options
### NULL Packets (-sN)
A null packet is simply a TCP packet that has no flags set at all. Different combinations of services, firewalls, and sometimes operating systems produce different responses to these packets. This flag is useful for sometimes bypassing stateless firewalls that may only check if a packet _doesn't have_ a specific flag or set of flags set. As eluded to above, sometimes systems will mistakenly send response packets even if they shouldn't respond to any requests at all. 
### SYN (-sS)
A SYN packet is a TCP packet with _only_ the SYN flag set. This simulates the start of a TCP conversation, and will almost always start a TCP conversation with a system that responds to TCP connections. However, some stateless firewalls will filter packets like this originating from outside of their local network. This is the **default** port scanning option.
### Connect (-sT)
This is very similar to a SYN scan, but instead of nmap directly manipulating the packet's SYN flag on, it requests the scanning computer's OS to start a connection with the remote host on a specific port. This is the **alternate default** if SYN scanning is not available. 
### ACK (-sA)
ACK scans attempt to jump right into the middle of the TCP connection and cause the remote host to send an RST packet. This kind of scan is rejected or dropped by nearly all properly configured stateful firewalls and can lead to false results if a stateful firewall is encountered. However, most if not all stateless firewalls will not block these regardless of connection status and the service will send a TCP RST packet. 
### FIN (-sF)
FIN scans have a similar effect to ACK scans, but instead use the end of a conversation instead of the middle. This is likely dropped by most if not all stateful firewalls if no connection state proper to receiving a FIN packet is currently being used by the scanning system. 
### XMAS (-sX)
The XMAS Scan is a combination of strange flags set in a TCP packet, the FIN, PSH, and URG flags. These flags are the flags used to tell routers that this message is incredibly urgent and time sensitive while closing a non-existent conversation. Again this is a scan likely to be dropped by most stateful firewalls but also is able to be detected by stateless firewalls if configured to do so as this set of flags is incredibly rare amongst legitimate traffic. 
### Sliding Window Exploit (-sW)
This method of port scanning can sometimes be used to make the distinction between closed and filtered ports on some firewalls. This method of scanning relies on the fact that some firewalls will return a sliding window value of 1 on filtered ports, but a 0 on closed ports. This can be useful, sometimes, for detecting if your system is simply not able to connect to a port, but some other system might be. This scan uses 
## UDP Packet Options
### UDP Only (-sU)
This option causes nmap to **only** check ports using UDP datagrams. Some services, such as DNS queries, only need UDP to operate and indicate a running service on a target system or network. This flag can help evade some certain stateful firewalls as there is no connection established in communication when trying to check for some services. 

#### [Source](https://nmap.org/book/man-port-scanning-techniques.html)

#### [Next Page](https://github.com/JGundy64/using-nmap/wiki/Port-Specification-and-Scan-Order)