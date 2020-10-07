Welcome to the OSCP-PWK wiki!

This is what I use to Scan:
## MSFvenom Payload Creator (MSFPC)
https://github.com/g0tmi1k/msfpc

## Nbtscan

**nbtscan** is a command-line NetBIOS scanner for Windows that is SUPER fast, it scans for open NetBIOS nameservers on a local or remote TCP/IP network, and this is the first step in the finding of open shares. `nbtscan 192.168.1.0/24`


## Enum4linux
**Enum4linux** is a tool for enumerating information from Windows and Samba systems. It attempts to offer similar functionality to enum.exe formerly available from www.bindview.com. It is written in Perl and is basically a wrapper around the Samba tools **smbclient**, **rpclient**, net and **nmblookup**. `enum4linux -U -o 192.168.1.200` https://tools.kali.org/information-gathering/enum4linux


## nikto
`./nikto.pl -h http://www.example.com`
https://github.com/sullo/nikto/blob/master/README.md

## onesixtyone
**onesixtyone** takes a different approach to SNMP scanning. It takes advantage of the fact that SNMP is a connectionless protocol and sends all SNMP requests as fast as it can. Then the scanner waits for responses to come back and logs them, in a fashion similar to Nmap ping sweeps.
https://github.com/trailofbits/onesixtyone


## whatweb
**WhatWeb** identifies websites. Its goal is to answer the question, "What is that Website?". WhatWeb recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices. WhatWeb has over 1800 plugins, each to recognise something different. WhatWeb also identifies version numbers, email addresses, account IDs, web framework modules, SQL errors, and more. https://github.com/urbanadventurer/WhatWeb  `./whatweb reddit.com`

## wkhtmltoimage
**wkhtmltopdf and wkhtmltoimage** are command line tools to render HTML into PDF and various image formats using the QT Webkit rendering engine. These run entirely "headless" and do not require a display or display service.


* oscanner
* smbclient
* smbmap
* smtp-user-enum
* snmpwalk
* sslscan
* svwar
* tnscmd10g

