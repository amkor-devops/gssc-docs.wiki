# MSSQL by ODBC

Reference [https://www.zabbix.com/integrations/mssql](https://www.zabbix.com/integrations/mssql)

1.Setup db user and provide necessary permissions. TSQL to create and grant monitoring user appropriate permissions

Grant user read permissions to the sysjobschedules, sysjobhistory, sysjobs tables.

**___use msdb;___**
**___GRANT SELECT ON OBJECT::msdb.dbo.sysjobs TO zbx_monitor___**
**___GRANT SELECT ON OBJECT::msdb.dbo.sysjobservers TO zbx_monitor___**
**___GRANT SELECT ON OBJECT::msdb.dbo.sysjobactivity TO zbx_monitor___**
**___GRANT EXECUTE ON OBJECT::msdb.dbo.agent_datetime TO zbx_monitor___**

2.Request information to add MSSQL Server to Zabbix monitoring
        
***
**- Hostname/IP Address**
	* **- PORT (if non-default TCP used 1433)**
	* **- Instance Name**
	* **- User (e.g zbx_monitoring) with read permission (db_datareader)**


 
```
