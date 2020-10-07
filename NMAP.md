## Threader3000
Threader3000 is a script written in Python3 that allows multi-threaded port scanning. The program is interactive and simply requires you to run it to begin. Once started, you will be asked to input an IP address or a FQDN as Threader3000 does resolve hostnames. A full port scan can take as little as 15 seconds, but at max should take less than 1 minute 30 seconds depending on your internet connection.
https://github.com/dievus/threader3000
## NMAP

**nmap -sV -O -F --version-light 10.10.10.3**

**nmap -A -v 10.10.10.3**

**nmap -A -p- --script vuln 10.10.10.3**




nmap is an free, open-source and powerful tool used to discover hosts and services on a computer network. In our example, we are using nmap to scan this machine to identify all services that are running on a particular port. nmap has many capabilities, below is a table summarising some of the functionality it provides.

![](https://hackt.nl/wp-content/uploads/2018/06/nmap-1024x704.png)

![](https://media.cheatography.com/storage/thumb/romelsan_nmap-basics.750.jpg)