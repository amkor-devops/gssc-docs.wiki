# Installation
Linux (RHEL/Oracle) can be installed using the Graphical install or automatically using Pykickstart.

### Graphical Installer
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

### Automatic Installation
Check this link to get started 
[pykickstart](https://pykickstart.readthedocs.io/en/latest/).



