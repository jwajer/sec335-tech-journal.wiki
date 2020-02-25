[The Nmap Scripting Engine](https://nmap.org/book/nse-usage.html) allows users to execute a variety of Nmap scripts with multiple different parameters to perform a variety of functions.  These scripts vary widely in their function, such as Daytime, which tells the day and the time, or Dnsrecon, which provides useful DNS information to the user.  Here are some example scripts that I used during labs in my SEC 335 class along with their results.

First Target (192.168.135.xxx):
* Nmap -sC discovery 192.168.135.xxx
  * Failed to resolve “discovery”
  * Ports 21, 22, 23, 25, 53, 80, 139, 445, 3306, 5432, 8009, and 8180 were open
  * Trace is active on port 80
  * Telnet and SSH are both open

* nmap -Pn --script vuln 192.168.135.xxx
  * The scan took 5 minutes, but got quite a lot of results
  * SSL protocol 3.0 used on port 25 uses nondeterministic CBC padding that makes man-in-the-middle attackers more easily 
    able to obtain cleartext data via padding-oracle attacks
  * Apache server is vulnerable to a DoS attack when overlapping byte ranges are requested
  * Likely vulnerability on port 8180 to Slowloris DoS attack where it tries to keep as many connections to the web server open for as long as possible

Second Target (192.168.135.yyy):

* nmap -sC discovery 192.168.135.yyy
  * Failed to resolve “discovery”
  * Ports 80, 631, 3306, and 6000 were open
  * Warned of potentially risky trace method on port 80

* nmap -Pn --script vuln 192.168.135.yyy
  * The scan took 5 minutes, but got quite a lot of results
  * Found the following possible CSRF vulnerabilities:
    * Path: http://192.168.135.yyy/phpmyadmin
    * Form id: input_username
    * Form action: index.php
    * Path: http://192.168.135.yyy/manual
    * Form id: http://search.apache.org/
  * Found multiple possible entries for SQL injection attacks on port 80, at least two dozen
  * HTTP Trace is enabled
