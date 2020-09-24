### Find SSH Keyphrase with John

First we’ll need to convert the ssh key using ssh2john with this command
* `python ssh2john.py SecretKey > SecretKey.hash`

After give it to john…
* `sudo john SecretKey.hash -wordlist=INSERTWORDLIST `



### Bruteforce the Administrator account's password!

We have used SQL Injection to log into the Administrator account but we still don't know the password. Let's try a brute-force attack! We will once again capture a login request, but instead of sending it through the proxy, we will send it to Intruder.
Goto Positions and then select the Clear § button. In the password field place two § inside the quotes. It should look like the image below. 

For the payload, we will be using the **best1050.txt from Seclists**. (Which can be installed: **apt-get install seclists**)
You can load the list from** /usr/share/seclists/Passwords/Common-Credentials/best1050.txt**
Once the file is loaded into Burp, start the attack. You will want to filter for the request by status. admin@juice-sh.op

![](https://portswigger.net/support/images/owasp_authandsessionmanagement_4.png)


You can load the list from /usr/share/seclists/Passwords/Common-Credentials/best1050.txt
Once the file is loaded into Burp, start the attack. You will want to filter for the request by status. admin@juice-sh.op

**A failed request will receive a 401 Unauthorized**

**Whereas a successful request will return a 200 OK.**

Once completed, login to the account with the password.
