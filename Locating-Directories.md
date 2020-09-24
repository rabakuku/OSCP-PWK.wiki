### GoBuster

GoBuster is a tool used to brute-force URIs (directories and files), DNS subdomains and virtual host names. For this machine, we will focus on using it to brute-force directories.

Download GoBuster [here](https://github.com/OJ/gobuster), or if you're on Kali Linux 2020.1+ run **sudo apt-get install gobuster**.

If you are using Kali Linux you can find many wordlists under /usr/share/wordlists.

Now lets run GoBuster with a wordlist: **gobuster dir -u http://<ip>:3333 -w <word list location>**

**GoBuster flag	Description**
* -e	Print the full URLs in your console
* -u	The target URL
* -w	Path to your wordlist
* -U and -P	Username and Password for Basic Auth
* -p <x>	Proxy to use for requests
* -c <http cookies>	Specify a cookie for simulating your auth

