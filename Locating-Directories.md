### Enumerating usernames
`wpscan --url https://target.tld/ --enumerate u`


### GoBuster

GoBuster is a tool used to brute-force URIs (directories and files), DNS subdomains and virtual host names. For this machine, we will focus on using it to brute-force directories.

Download GoBuster [here](https://github.com/OJ/gobuster), or if you're on Kali Linux 2020.1+ run **sudo apt-get install gobuster**.

If you are using Kali Linux you can find many wordlists under /usr/share/wordlists.

Now lets run GoBuster with a wordlist: 

**gobuster dir -u http://<ip>:3333 -w <word list location>**

**gobuster -e -u http://192.168.0.155/ -w /usr/share/wordlists/dirb/common.txt -x .php .txt .zip**


**GoBuster flag	Description**
* -e	Print the full URLs in your console
* -u	The target URL
* -w	Path to your wordlist
* -U and -P	Username and Password for Basic Auth
* -p <x>	Proxy to use for requests
* -c <http cookies>	Specify a cookie for simulating your auth



### Dirb

**dirb http://192.168.1.224/ /usr/share/wordlists/dirb/common.txt**

### WFUZZ

**Below is shown an example of wfuzz looking for common directories:**

`wfuzz -w wordlist/general/common.txt http://testphp.vulnweb.com/FUZZ`

**Below is shown an example of wfuzz looking for common files:**

`wfuzz -w wordlist/general/common.txt -Z --hc 404 http://testphp.vulnweb.com/FUZZ.php`


**Fuzzing Parameters In URLs**

**[SecLists For LFI](https://github.com/danielmiessler/SecLists)**

You often want to fuzz some sort of data in the URL’s query string, this can be achieved by specifying the FUZZ keyword in the URL after a question mark:

`wfuzz -z range,0-10 --hl 97 http://testphp.vulnweb.com/listproducts.php?cat=FUZZ`


**Recursion**

The -R switch can be used to specify a payload recursion’s depth. For example, if you want to search for existing directories and then fuzz within these directories again using the same payload you can use the following command:

`wfuzz -z list,"admin-CVS-cgi\-bin"  -R1 http://testphp.vulnweb.com/FUZZ`



**Writing to a file**

Wfuzz supports writing the results to a file in a different format. This is performed by plugins called “printers”. The available printers can be listed executing:

`wfuzz -e printers`

**For example, to write results to an output file in JSON format use the following command:**

`wfuzz -f /tmp/outfile,json -w wordlist/general/common.txt http://testphp.vulnweb.com/FUZZ`

**Different output**

**Wfuzz supports showing the results in various formats. This is performed by plugins called “printers”. The available printers can be listed executing:**

`wfuzz -e printers`

**For example, to show results in JSON format use the following command:**

`wfuzz -o json -w wordlist/general/common.txt http://testphp.vulnweb.com/FUZZ`
