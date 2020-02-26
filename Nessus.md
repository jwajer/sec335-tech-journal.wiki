[Nessus](https://www.tenable.com/products/nessus/nessus-essentials) is a vulnerability assessment program that is managed and updated by Tenable.  It is currently closed-source and requires a paid licence, but there is a free version called Nessus Essentials, formerly known as Nessus Home, that can be used for small environments.

Nessus Home can be downloaded from [HERE](https://www.tenable.com/products/nessus-home) and accessed via a web browser on port 8834 and ensure that the VM is on Host-Only networking.

In order to create a Nessus scan that finds vulnerabilities on a target VM, follow the below steps in the Nessus web interface:
1. Go to Policies -> New -> Advanced Scan
2. Name the scan
3. Go to Discovery and under Host Discovery, uncheck "Test the local host", which means the scan won't scan its host machine
4. Go to Assessment and review options, which should be able to remain default
5. Click on Plugins and Disable all of the "Local Security Checks" plugins
6. Save the polic
7. Go to Scans and select the newly created scan as a template
8. Add the host-only network as the target and name the scan
9. Launch the scan, which should take around 5 to 10 minutes to complete

Once the scan is complete, the results can be filtered and exported in multiple formats, including CSV and XML