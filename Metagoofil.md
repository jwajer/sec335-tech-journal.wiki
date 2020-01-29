[Metagoofil](https://tools.kali.org/information-gathering/metagoofil) is a Kali package that can be installed to extract metadata of public documents relating to a particular organization.

Metagoofil can be installed by running the command apt-get install metagoofil.

Basic Syntax: metagoofil -d (DOMAIN) -t (FILE TYPE) -l (LIMIT RESULTS) -n (NUMBER OF FILES TO DOWNLOAD) -o (SAVE LOCATION) -f (OUTPUT FILE)

An example of this would be metagoofil -d zenimax.com -t pdf,doc,ppt -l 200 -n 15 -o /root/Desktop/metagoofil/ -f /root/Desktop/metagoofil/results.html.  This command scours the internet for files 200 PDF, DOC, and PPT files related to zenimax.com and downloads 15 of them to the results.html file in the root/Desktop/metagoofil directory.

Opening the HTML report in the command line requires you to install w3m with apt-get install w3m and then run w3m (FILENAME).

[Helpful Google Doc with further Metagoofil instructions](https://docs.google.com/document/d/1pJ_2EzVwYsManMDPdf51jLZ4pbaqCtpINurKTLRdXIo/edit)