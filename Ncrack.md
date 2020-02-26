[Ncrack](https://tools.kali.org/password-attacks/ncrack) is a password cracking tool that was designed with similar design principles to Nmap.  Ncrack is very flexible and is able to be used with multiple different parameters and network protocols, including HTTP, SSH, and RDP.  Below is some sample syntax and output with a breakdown on what it all means.

ncrack -p 80 --user john.smith -P johnsmith.txt 192.168.1.1

Discovered credentials for http on 192.168.1.1:80/tcp:
192.168.1.1 80/tcp http: 'jsmith' 'cats1234'

Ncrack parameter breakdown
* -p specifies the port number for ncrack to test against, which in this case is 
  port 80 for HTTP
* --user is the user to check passwords against
* -P is a potential password list
* The IP address at the end is the IP address to test passwords on