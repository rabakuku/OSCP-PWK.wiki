### Find SSH Keyphrase with John

First we’ll need to convert the ssh key using ssh2john with this command
* `python ssh2john.py SecretKey > SecretKey.hash`

After give it to john…
* `sudo john SecretKey.hash -wordlist=INSERTWORDLIST `

