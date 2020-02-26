[Cewl](https://tools.kali.org/password-attacks/cewl) is an included Kali tool that crawls websites and creates custom wordlists that can be used with tools such as rsmangler and ncrack to create password lists.  Some example syntax is below, along with an explanation of what the syntax does.

cewl -m 5 -w wordlist.txt https://testpage.com
* -m 5 means that the minimum word length will be 5 characters
* -w is the output file