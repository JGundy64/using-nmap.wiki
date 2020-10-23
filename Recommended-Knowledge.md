# Recommended Knowledge
This is a section dedicated to explaining network fundamentals and acronyms used in the wiki. If you are comfortable with the topics listed below, feel free to move onto the next section of the wiki. 

## CIDR Notation
CIDR stands for Classless Inter-Domain Routing and was introduced by the [IETF](https://www.ietf.org/) in 1993 ([Original RFC](https://tools.ietf.org/html/rfc1518)) to replace classful networking on the internet. All modern IP addresses consist of two things; the host address (the address of the computer or endpoint) and the network address (or subnet). These two items tell a router or switch where a packet of information needs to go on a network or two another network. <br> <br>

CIDR notation is designed to make host and network address writing easier write down. For our purposes, a network address is what tells a router or computer what network a given host is on and the host IP is the address of the computer on the network you're attempting to communicate to. <br> <br>

The composition of a CIDR address is the network or host IP and the number of bits enabled in the subnet mask. IPv6 CIDR calculations will not be covered in this wiki at this time, but here is [a resource](https://www.calculator.net/ip-subnet-calculator.html) that can do so for you. In order to find the network address of a computer, you must figure out how many bits are turned on in the subnet mask, and then take those same leading bits (including those not enabled) in the host address and add them together in each octet provided. <br> <br> 

Now, using a binary table for 8 bits we can find the number of bits turned on in each octet of the address. If starting from a network mask, since 255 is all bits enabled in IPv4 subnet masking for each 255 in your mask simply represent it with an 8 until you have a mask with a value less than 255, then put that value into the binary table. If starting from a CIDR bit notation, simply divide by 8 until a remainder is reached, that remainder represents the number of bits enabled in series from left to right in the tables below.<br> <br> 

Two binary tables with examples have been included below for clarity.
#### If given a subnet: 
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

#### If given CIDR shorthand:
Given a subnet of /19: <br>
1. Divide by 8. <br>
2. Each division with no remainder is a full octet, we have two, so we know the first two octets of the subnet: 255.255.x.x. <br>
3. For the remainder, place that many 1s from left to right in the bits enabled table below:

Powers (base 2) | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
--------------- | --- | -- | -- | -- | - | - | - | - 
Value           | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 
Bits Enabled    |  1  |  1 |  1 |  0 |   |   |   |   

4. Add the number to the next empty octet (from left to right) to get 255.255.224.x <br>
5. Since no value after the first zero in a subnet can be enabled, do not add any more numbers. <br>
6. Adding 128 + 64 + 32 + 16 gives us 224
7. Our /19 subnet mask must be: 255.255.224.0

#### Example Network Address Problem:  
If a host has the address of 192.168.1.1 and a subnet mask of 255.255.255.0, we know the CIDR network address is 192.168.1.0/24 because all bits in the first 3 octets are turned on and none trailing. 
## TCP / UDP Networking
TCP and UDP are two ways of accomplishing the same goal: transmission of data. 
### TCP Flags
### UDP operation

## Common Firewall Configuration