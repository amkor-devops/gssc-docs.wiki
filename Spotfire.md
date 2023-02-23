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
1. 

# Package Deployment
1. Unzip deploy package "TIB_sfire_deploy_11.4.2".​
2. Login to Web Application http://hostname.​
3. Navigate to Deployments & Packages, click on "Add Package" and navigate to the file extracted "Spotfire.Dxp.sdn".​
4. Click "Save Area" and Tick "Force Client Update".​