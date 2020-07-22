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

Add user from AAD
```
CREATE USER [user@email.here] FROM EXTERNAL PROVIDER; -- this may be subject to commenting if the user is already in the database
GRANT CONNECT TO [user@email.here];
ALTER ROLE db_datareader ADD MEMBER [user@email.here]; -- db_datareader role or another role if requested
```

Grant Access, another way. Worked if something with AAD go wrong
```
GRANT SELECT TO [user@demant.com];
GRANT INSERT TO [user@demant.com];
GRANT UPDATE TO [user@demant.com];
GRANT DELETE TO [user@demant.com];
```

select roles with users
```
SELECT 
	roles.[name] as role_name,
	members.[name] as user_name
FROM sys.database_role_members 
    JOIN sys.database_principals roles ON database_role_members.role_principal_id = roles.principal_id
    JOIN sys.database_principals members ON database_role_members.member_principal_id = members.principal_id
ORDER BY 
	roles.[name],
	members.[name]
```

```
CREATE LOGIN Mary WITH PASSWORD = '<strong_password>';
CREATE USER Mary FROM LOGIN Mary;
ALTER ROLE dbmanager ADD MEMBER Mary;
ALTER ROLE loginmanager  ADD MEMBER Mary;
```