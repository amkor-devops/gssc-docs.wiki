# Installation
Linux (RHEL/Oracle) can be installed using the Graphical install or automatically using Pykickstart.

## Graphical Installer
1. Boot using ISO image downloaded from [download](https://yum.oracle.com/oracle-linux-isos.html).
2. Choose appropriate keyboard layout and language.
3. Configure network.
> - Use static configuration.
> - Add hostname (optional).
4. Configure Time and Date.
- Choose appropriate location
- Change NTP depending on the location (*.ds.amkor.com).
5. In Software Selection, select "server".
6. Partition the Disk
- /boot/(efi) - at least 512MB
- /swap - 1.5 times the actual ram
- /var - will depend on the application (optional)
- /root - rest of the disk
7. Change root password
- Add admin user (optional)