[John](https://www.openwall.com/john/doc/EXAMPLES.shtml) is an open source password cracking tool that can be used in Linux.  Through the /etc/passwd and /etc/shadow files, John is able to create a separate file to crack passwords with.  In order to run John on Kali Linux, please follow the below steps.

1. Get the /etc/passwd and /etc/shadow files from the desired machine onto the Kali machine
2. Navigate to the directory you moved the /etc/passwd and /etc/shadow files to and elevate to root
3. As root, execute: umask 077
4. As root, execute: unshadow /etc/passwd /etc/shadow > mypasswd (directories are dependent on file location)
5. john mypasswd