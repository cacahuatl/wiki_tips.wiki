### Export Database
* Extract Data-tier Application – to create DACPAC
* Export Data-tier Application – to create BACPAC

## User

**Get All Users**

`SELECT * FROM sysusers`

**This selects all the users in the SQL server that the administrator created**

`SELECT name FROM sys.database_principals WHERE
type_desc = 'SQL_USER' AND default_schema_name = 'dbo'`

### User Access
```
CREATE LOGIN [hattoriuser] WITH PASSWORD='Oticon2765!123'
GO

CREATE USER [hattoriuser] FOR LOGIN [hattoriuser];
GO

CREATE ROLE [hattorirole]
    AUTHORIZATION [dbo];
GO

GRANT CONNECT TO [hattorirole];
GO

ALTER ROLE [hattorirole] ADD MEMBER [hattoriuser];
GO 
```
```
CREATE LOGIN dbu_upp_temp WITH password='ThisIsTempPasswordForDatabase';
CREATE USER dbu_upp_temp FROM LOGIN dbu_upp_temp;
EXEC sp_addrolemember N'db_datawriter', N'dbu_upp_temp'
GO
```

_Login is added to master database, user is added to current one._

