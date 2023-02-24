**_Note:_** Use WIldfly 26 - last version that support JAVA 8.
# Installation
Prerequisite
1. JRE
2. TLS/SSL Certificate - Truststore and Keystore

## Java Runtime Environment
1. Wildfly support from Java 8 to latest.
2. Download Latest Java 8 Build [JRE](https://www.azul.com/downloads/?package=jdk#download-openjdk).
3. Install Java.
4. Optional - add java directory to PATH.

## Wildfly - Jboss
1. Download and install latest Wildfly [link](https://www.wildfly.org/downloads/).
2. Unzip and extract the folder to /opt/.
3. Create symlink lder to /opt/.
3. Create symlinkm.
```
$ mkdir -p /opt/wildfly
$ ln -s /opt/wildfly-26.1.3 /opt/wildfly
```
4. Copy systemd file to /etc/systemd/system.
`$ cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.service /etc/systemd/system`

5. Copy wildfly launch script to /opt/wildfly/bin.

`$ cp /opt/wildfly/docs/contrib/scripts/systemd/launch.sh /opt/wildfly/bin/`

6. 
