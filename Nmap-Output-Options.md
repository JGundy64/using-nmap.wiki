#### [Previous Page](https://github.com/JGundy64/using-nmap/wiki/OS-Detection)
Nmap only has 3 (serious) output methods. I **strongly** recommend that, when performing a scan, you _always_ output your results to a file just in case something strange happens. 

## Normal (-oN [ filename ])
The "Normal" output is the same exact output and formatting that is displayed in the terminal window that nmap was run inside of. This option outputs a raw text file. 
## XML (-oX [ filename ])
The XML output format creates an xml file that holds the same information as a normal file, just formatted as an XML sheet to be viewed in a compatible program at a later date. 
## Grepable (-oG [ filename ])
The grepable output format outputs the same information as normal, is still as raw text, but is able to be more easily searched using the grep command on Linux. This can be helpful for command line environments or those of us who enjoy using grep to sort through files quickly. It also helps when trying to create a script to read your outputted file and tell you relevant information quickly. 

#### [Source](https://nmap.org/book/man-output.html)
#### [Next Page](https://github.com/JGundy64/using-nmap/wiki/Firewall-Evasion)