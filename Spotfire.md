# Installation
Prerequisite
1. Download from customer e-delivery the installation file.
2. TLS/SSL certificate/key - format is in PKCS12 or JKS

## Database
Current setup is Postgresql running in Windows Server and Linux.

### Windows Server
1. For Windows download and install the file [here](https://www.postgresql.org/download/windows/).
2. Navigate to spotfire DB scripts from the installer file.
3. Edit create_databases.bat
```
DB_HOST=<DB_HOST> *set to db server hostname ​
DBADMIN_NAME=postgres *default admin user​
DBADMIN_PASSWORD=<DBADMIN_PASSWORD> ​
SERVERDB_NAME=spotfire_server ​
SERVERDB_USER=<SERVERDB_USER>​
SERVERDB_PASSWORD=<SERVERDB_PASSWORD>
```
4. Run batch file. 

### Linux 
1. For Linux Postgresql can be install using package manager
2. Navigate to spotfire DB scripts from the installer file.
3. Edit create_databases.sh
```
DB_HOST=<DB_HOST> *set to db server hostname ​
DBADMIN_NAME=postgres *default admin user​
DBADMIN_PASSWORD=<DBADMIN_PASSWORD> ​
SERVERDB_NAME=spotfire_server ​
SERVERDB_USER=<SERVERDB_USER>​
SERVERDB_PASSWORD=<SERVERDB_PASSWORD>
```
4. Make script executable

`chmod +x create_databases.sh​`

5. Run sh file. 

## Spotfire Application/Web Server
1. Run the setup-win64.exe interactively or run silently. Use default ports and directory.​
```
Front-end Port: 80​
Back-end Communication Port: 9443​
Back-end Registration Port: 9080​
```

2. Check logs and warning and error​
3. Run spotfire configuration tool "uitool.bat" located in "<installation dir>\tomcat\bin"​
4. Under Connect to Database; create a new bootstrap file.​
5. Choose Postgresql in the driver template and supply needed credentials.​
```
Hostname​
Port​
Identifier (SID/database/service)​
Username​
Password​
Configuration tool password​
```
6. Save Bootstrap​
7. On Configuration tab, choose BASIC LDAP. then create new configuration file in Authentication: LDAP.​
8. Tick Enable Authentication, User Directory. Then add credentials to the following:​
```
Configuration type: Microsoft Active Directory​
LDAP username​
LDAP password​
LDAP server URL​
Context names​
```
9. In context names, add AD group that can access the Spotfire Server.​
10. Test Connection before saving configuration.​
11. Under Administration Tab, search AD of admin and promote to administrator.​

**_NOTE:_** Also create a local/generic admin in case LDAP encounter error.**​

12. Start service "TIBCO Spotfire Server".​
13. Open frontend in browser http://spotfire_server_hostname.​

## Node Manager
1. Run the nm-setup.exe interactively or run silently. Use default ports and directory.​
```
Node Manager Registration port: 9080​
Node Manager Communication port: 9443​
```

2. Check install log.​
3. Start service "TIBCO Spotfire Node Manager".​

**_NOTE:_** In a production environment, it is not advisable to run the node manager and the Spotfire Server on the same computer. However, if you are installing the node manager on the same computer as the server, this port must be different than the Spotfire Server backend communication port.​

# Web/App TLS/SSL Termination
1. Copy certificate and key to {install_dir}\tss\11.4.5\tomcat\certs.
2. Edit tomcat configuration {install_dir}\tss\11.4.5\tomcat\conf\server.xml
3. Uncomment Connector port="443"and comment Connector port="80".
4. Edit SSLHost Config
```
<Certificate certificateKeystoreFile="./certs/server.p12"
                     certificateKeystorePassword="strongpassword"
                     certificateKeystoreType="PKCS12"
                     certificateKeyAlias="server" />
```


Sample server.xml config file.
```
<?xml version="1.0" encoding="UTF-8"?>
<Server port="9005" shutdown="SHUTDOWN">
  <Listener className="com.spotfire.server.tomcat.StartupCheckListener" />
  <Service name="Spotfire">
<!--
    <Connector port="80"
               protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxHttpHeaderSize="65536"
               connectionTimeout="30000"
               enableLookups="false"
               URIEncoding="UTF-8"
               disableUploadTimeout="true"
               server="TIBCO Spotfire Server"
               compression="on"
               compressibleMimeType="text/html,text/xml,text/plain,text/css,application/json,application/javascript,image/svg+xml,application/xml"
               acceptorThreadCount="2"
               keepAliveTimeout="30000"
               maxKeepAliveRequests="-1"
               maxThreads="2000" />
-->
    <!-- Please note that if you add any other attributes to this connector these will not have effect -->
    <Connector port="9080"
               protocol="org.apache.coyote.http11.Http11NioProtocol"
               connectorType="registration"
               bindOnInit="false" />

    <!-- Please note that if you add any other attributes to this connector these will not have effect -->
    <Connector port="9443"
               protocol="org.apache.coyote.http11.Http11NioProtocol"
               connectorType="backend"
               bindOnInit="false" />

    <!-- Enable this connector if you want to use HTTPS -->
    
    <Connector port="443"
               protocol="org.apache.coyote.http11.Http11NioProtocol"	
               maxHttpHeaderSize="65536"
               connectionTimeout="30000"
               enableLookups="false"
               URIEncoding="UTF-8"
               disableUploadTimeout="true"
               server="TIBCO Spotfire Server"
               compression="on"
               compressibleMimeType="text/html,text/xml,text/plain,text/css,application/json,application/javascript,image/svg+xml,application/xml"
               acceptorThreadCount="2"
               keepAliveTimeout="30000"
               maxKeepAliveRequests="-1"
               maxThreads="2000"
               SSLEnabled="true"
               scheme="https"
               secure="true">
      <SSLHostConfig certificateVerification="none"
                     sslProtocol="TLS" -->
                     protocols="TLSv1.2+TLSv1.3"
                     honorCipherOrder="true"
                     ciphers="TLS_AES_128_GCM_SHA256,TLS_AES_256_GCM_SHA384,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384,TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384,TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256,TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256">
        <Certificate certificateKeystoreFile="./certs/server.p12"
                     certificateKeystorePassword="strongpassword"
                     certificateKeystoreType="PKCS12"
                     certificateKeyAlias="server" />
      </SSLHostConfig>
    </Connector>
   

    <Engine name="Spotfire" defaultHost="localhost" jvmRoute="server-srv" >

      <Host name="localhost"
            appBase="webapps"
            deployOnStartup="true"
            autoDeploy="false"
            unpackWARs="false">

        <Context docBase="ROOT"
                 path=""
                 reloadable="false" />

        <Valve className="org.apache.catalina.valves.ErrorReportValve" 
               showReport="false" 
               showServerInfo="false" />

      </Host>
    </Engine>
  </Service>
</Server>

```

# Package Deployment
1. Unzip deploy package "TIB_sfire_deploy_11.4.2".​
2. Login to Web Application https://hostname.​
3. Navigate to Deployments & Packages, click on "Add Package" and navigate to the file extracted "Spotfire.Dxp.sdn".​
4. Click "Save Area" and Tick "Force Client Update".​

# Logging and Monitoring
Spotfire is fully monitored in Zabbix.

Template used:
1. Windows Zabbix Agent 
2. ICMP Ping
3. HTTPS Check

# Upgrade
Prerequisite
1. Database Backup​
2. Server Snapshot​
3. Services set to manual start

## Database Backup

Using pg_dump in the server 
`$ pg_dump database_name > database_name.sql`

Or install Adminer that has a web interface.

## Spotfire App/Web and Node Manager
1. Download New version and unzip
2. Navigate to "tibco\tss\*version\tools\upgrade\upgradetool.bat"
3. Run upgrade tool.
4. Make sure to check logs and application is working before uninstalling the older version.
5. Run Service.


## Rollback
1. The database is altered every version upgrade.
2. Restore the database backup.
3. Uninstall the latest version installed.
4. Run Service.

