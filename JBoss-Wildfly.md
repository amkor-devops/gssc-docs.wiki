**_Note:_** Use WIldfly 26 - last version that support JAVA 8.
# Installation
Prerequisite
1. JRE
2. TLS/SSL Certificate - Truststore and Keystore

## Java Runtime Environment
1. Wildfly support from Java 8 to latest.
2. Install Java 8 using package manager.
3. Optional - add java directory to PATH.

## Wildfly - Jboss
1. Download and install latest Wildfly [link](https://www.wildfly.org/downloads/).
2. Unzip and extract the folder to /opt/.
3. Create symlink.
```
$ mkdir -p /opt/wildfly
$ ln -s /opt/wildfly-26.1.3 /opt/wildfly
```
4. Copy systemd file to /etc/systemd/system.

`$ cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.service /etc/systemd/system`

5. Copy wildfly launch script to /opt/wildfly/bin.

`$ cp /opt/wildfly/docs/contrib/scripts/systemd/launch.sh /opt/wildfly/bin/`

6. Navigate to /opt/wilfly/bin and run add-user.sh to create a admin user.

`$ ./add-user.sh`

7. Start Wildfly service.
`$ systemctl enable --now widlfly.service`

8. Access Web UI and Admin Console using;

```
http:///hostname:8080
http:///hostname:9990
```

# TLS/SSL Termination
1. Add cert

# Backup
Setup rclone/rsync and backup wildfly directory to a backup location.

# Upgrade - Migration
1. Make sure to backup current running wildfly instance.
2. Clone migration [tool](https://github.com/wildfly/wildfly-server-migration).

`git clone https://github.com/wildfly/wildfly-server-migration`

3. Download latest version and unzip in /opt/.
4. Make sure to upgrade JRE if needed.
5. Run migration tool.

`$ ./jboss-server-migration.sh -s /opt/wildfly-old -t /opt/wildfly-new`

6. Run service and check logs.

# Monitoring and Logging
Logs can be found in /opt/wildfly/standalone/log. But this logs mostly process of tomcat.

Syslog or additional log would need additional tweak from the application owner.

Monitoring is enabled in Zabbix, please make sure Zabbix Java Gateway is enabled.

Template used:
1. Linux Zabbix Agent
2. ICMP Ping
3. Wildfly by JMX
