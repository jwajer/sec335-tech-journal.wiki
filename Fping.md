[Fping](https://fping.org/fping.1.html) is a program similar to ping that uses ICMP echo requests to determine if a target host is responding.  Fping allows for a user to specify any number of targets on the command line or through a designated host list file.

Basic syntax: Fping -f (FILENAME), can restrict to IPv4 or IPv6 with -4 or -6 respectively

In the lab, we used Fping to ping a list of servers that were on a local subnet to determine if they were up or not