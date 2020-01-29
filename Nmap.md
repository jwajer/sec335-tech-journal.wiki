[Nmap](https://nmap.org/) is an incredibly useful tool for network scanning that is widely used in penetration testing for active recon.  It allows for users to can IP addresses for open ports, services, and operating system information among other things.

Basic Syntax: nmap  -TX (0-5 Slow to Fast) (IP ADDRESS or SUBNET)

We used nmap in the lab in various different ways.  Listed below are some examples and some of the parameters and what they mean.

[Nmap Help Page](https://nmap.org/book/man-briefoptions.html)

Nmap -Pn -sS -T5 (IP SUBNET)
* Pn: Skip ping, assume all hosts are discovered
* sS: TCP SYN scan
* T5: Insane speed scan

Nmap -sN -PS80 -iL hosts.txt
* sN: Ping scan, disables port scanning
* PS80: Specifies scanning on port 80
* iL: A file to pull IP addresses from

Nmap -Pn -sS -T5 -PS1-10000 -sV -iL hosts.txt
* PS1-10000: Scans ports 1-10000
* sV: Version detection for services discovered on open ports

Nmap -Pn -T5 -O (IP ADDRESS)
* O: Operating system information