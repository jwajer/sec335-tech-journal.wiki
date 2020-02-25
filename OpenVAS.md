[OpenVAS](https://www.openvas.org/), or the Open Vulnerability Assessment Scanner, is a software framework that provides a variety of tools to conduct vulnerability scanning.  It is also Open Source and all plugins for OpenVAS are written in NASL, which is the Nessus Attack Scripting Language.

For the labs we conducted, we had two target VMs with the local IP addresses 192.168.135.xxx (Target 1) and 192.168.135.yyy (Target 2).  These VMs and the OpenVAS VM have to be on the same host-only VM network for everything to work properly.  Target 1 has multiple vulnerabilities ready as soon as the user logs into the VM.  Target 2 needs said vulnerabilities enabled before testing can begin.  To properly configure Target 2, type startx into the command line, which will start the GUI, where a user can enable more services such as Apache, SSHD, and TFTPD.

OpenVAS requires some configuration in order to begin using it properly.  Here are the steps to use OpenVAS to scan remote targets:
1. Ensure the OpenVAS VM and the Target VM(s) are on the same host-only network
2. Log into the OpenVAS VM and type openvas-start into the command prompt
3. Run netstat -ntlp to show that gsad, openvasd, and openvasmd services are running
4. Take note of the gsad port (likely 9392), as that's needed to get into Iceweasel

At this point, OpenVAS will be running, but additional steps are needed to conduct a remote scan.  This is done with the tool known as Iceweasel, which is a web browser used to access the OpenVAS web portal to conduct scans.
1. Type iceweasel to open it from command prompt
2. Navigate to https://127.0.0.1:gsad_port from_above and login with user: admin password: VM password
3. Go to Configuration -> Targets and create a target entry for each vulnerable VM
    * Name each target
    * Use Manual and enter the IP information
    * Select useful port options
4. Go to Configuration -> Scan Configs and look at the default options

To conduct a scan using OpenVAS, follow the below steps:
1. Go to Tasks -> Add New Task
2. Name the task (ex. Target 1 Scan)
3. Select the target
4. Save and run

At least on my VM setup, I got a 503 Error, which was related to the OpenVAS self-signed cert being expired.  An easy fix to this would be to change the date on the Kali VM to a date when the cert isn't expired and restart the openvas and Iceweasel services.