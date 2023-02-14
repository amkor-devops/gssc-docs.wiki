# Installation
## GoAnywhere MFT

Prerequisite
1. root access
2. change SSH default port
3. selinux enabled
4. iptable configured

To get started see link [https://my.goanywhere.com/webclient/Login.xhtml](https://my.goanywhere.com/webclient/Login.xhtml).

Documentations and installer/upgrade file can be found here.

As of this writing JAVA11 is the minimum requirement, consider using OpenJDK build [https://www.azul.com/downloads-new/?package=jdk#zulu](https://www.azul.com/downloads-new/?package=jdk#zulu)

For fresh install jre is bundled with the install script.


```
#make installer executable
$chmod +x gamft.sh 

#install gamft
$./gamft.sh

#start gamft
$./goanywhere.sh start

```

Init or systemd can also be used to start after reboot.
```
#gamft.service

[Unit]
Description=GoAnywhere Service
After=network.target

[Service]
Type=forking
User=root
Group=root
WorkingDirectory=/usr/local/HelpSystems/GoAnywhere

ExecStart=/bin/sh goanywhere.sh start
ExecStop=/bin/sh goanywhere.sh stop
Restart=on-abort

StandardOutput=null
StandardError=null
TimeoutSec=300
SuccessExitStatus=143

```



