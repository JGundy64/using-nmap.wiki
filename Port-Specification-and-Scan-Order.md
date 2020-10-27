#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/Protocol-Based-Options)
Nmap allows you to not only specify what ports to scan, but also the order that they are scanned in. <br>
By default, nmap will scan the top 1000 most commonly used ports and in a random order. This is oftentimes the best balance between complete scanning and time investment, as well as the randomization helping to avoid IDS/IPS systems by default. 

## Port Range (-P)
You can specify a port range by hand using the -P option. This is useful for only scanning for a limited set of services that are known to operate on a specific few ports. Using this to narrow down how many ports are scanned can drastically speed up the scan process. 

## Fewer Ports (-F)
The -F option acts similar to the -P option, but will only scan [IANA assigned ports.](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)

## Top ports (--top-ports [ number ])
This option is a tunable version of nmap's default configuration and is a great way to speed up scans without needing to know in advance exactly what range of ports a system's services are running in.

## Do _Not_ Randomize (-r)
This option stops nmap from randomizing the order in which port scans are performed. Do note that even _without_ this option enabled, all results will be in order from lowest to highest. 

#### [Source](https://nmap.org/book/man-port-specification.html)
#### [Next Page](https://github.com/JGundy64/using-nmap/wiki/Nmap-Scripts-and-Service-Scanning)