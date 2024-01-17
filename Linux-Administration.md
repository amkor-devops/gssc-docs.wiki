# Installation
Linux (RHEL/Oracle) can be installed using the Graphical install or automatically using Pykickstart.

## Graphical Installer
Boot using ISO image downloaded from this link [downloads](https://yum.oracle.com/oracle-linux-isos.html).

Choose appropriate keyboard layout and language.

Configure network.
- Use static configuration.
- Add hostname (optional).

Configure Time and Date.
- Choose appropriate location
- Change NTP depending on the location (*.ds.amkor.com).

In Software Selection, select "server".

Partition the Disk
- /boot/(efi) - at least 512MB
- /swap - 1.5 times the actual ram
- /var - will depend on the application (optional)
- /root - rest of the disk

Change root password
- Add admin user (optional)

## Automatic Installation
Check this link to get started 
[pykickstart](https://pykickstart.readthedocs.io/en/latest/).

# Backup - Recovery
Tool used for backup is [RCLONE](https://rclone.org/) which is  a fork of rsync.

# Setup 
Use the install script in [here](https://rclone.org/install/) or add repo and install package.  
Create a backup channel it can be local or cloud (aws), then edit cron depending on the backup frequency

```
#cron setup
* * * * * {local_dir} backup_channel:\{backup_dir}
```

Check backup weekly and perform backup integrity check. Simulate the backup in your local or in development invironment

# Logging

## Syslog
**_NOTE:_**  This process is still ongoing/development. 
[http://10.157.111.9:9000/](http://10.157.111.9:9000/)

## Log Rotation
Make sure that logrotate is installed every Linux provision.

Config can be set in /etc/logrotate.conf or /etc/logrotate.d
``` 
rotate 4 
weekly 
```

This config retains 4 file and frequency is every week.


# TLS/SSL
To generate CSR; Openssl tool will be use. 

`openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr `

Send CSR to signing authority. Then convert to necessary format.

```
#convert der to pem
openssl x509 -inform der -in server_DER.cer -out server_.pem
#convert pem to pkcs12 (keystore)
openssl pkcs12 -export -in server_.pem -inkey server_.key -out server_.p12 -name server_ -passin pass:Amkor123! -passout pass:Amkor123! 
#create js truststore (java_path/keytool)
/usr/bin/keytool -importkeystore -srckeystore server_.p12 -srcstoretype PKCS12   -alias server_ -deststorepass Amkor123! -destkeypass Amkor123! -destkeystore jktusftp01.jks # CHANGE PASSWORD "Amkor123!" TO STRONG PASSWORD
/usr/bin/keytool -importkeystore -srckeystore server_.jks -destkeystore server_.jks -deststoretype pkcs12
```

# Disk Extend
1. Shutdown VM and extend disk
2. Create new partition using tools like fdisk or gparted.
```
$ fdisk /dev/sdX
**p** to print the partition table
**n** create new partition 
**3** usually 3 but will depend on your setup
**t** choose 8e
**w** to write partition
```
3. Make the new partition as a physical volume
```
$ pvcreate /dev/sdaX
```
4. Extend the disk, used **vgdisplay** to check which Volume Group you want to extend.

`$ vgextend VolGroup00 /dev/sda3 `

5. Extend the Logical Volume, use **lvdisplay** to check the logical volume.

`$  lvextend -l +100%FREE /dev/VolGroup00/LogVol00`

6. Show size and file system type

`df -hT | grep mapper`

7. Change display to actual size

`sudo xfs_growfs /`

8. Check disk if extended.

```df -h```

# Logging and Monitoring

Syslog can enabled using **rsyslogd**. You can use existing logging of per site or you can deploy our existing dev instance.

Monitoring is enabled in Zabbix.

Template used:
1. ICMP ping
2. Linux Agent

# Linux Hardening
See this ansible script

[https://github.com/amkor-devops/ansible-linux-hardening](https://github.com/amkor-devops/ansible-linux-hardening)



