> # drop CONSTRAINT


DECLARE @sql NVARCHAR(MAX) = N'';

SELECT @sql += N'
ALTER TABLE ' + QUOTENAME(OBJECT_SCHEMA_NAME(parent_object_id))
    + '.' + QUOTENAME(OBJECT_NAME(parent_object_id)) + 
    ' DROP CONSTRAINT ' + QUOTENAME(name) + ';'
FROM sys.foreign_keys;

PRINT @sql;


***

> drop table



USE [db_name]

declare @cmd varchar(4000)
declare cmds cursor for 
select 'drop table [' + Table_Name + ']'
from INFORMATION_SCHEMA.TABLES
where Table_Name like 'prefix%'

open cmds
while 1=1
begin
    fetch cmds into @cmd
    if @@fetch_status != 0 break
    exec(@cmd)
end
close cmds;
deallocate cmds

***




DECLARE @sql NVARCHAR(MAX) = N'';

SELECT @sql += N'
DROP TABLE ' + QUOTENAME(OBJECT_SCHEMA_NAME(parent_object_id))
    + '.' + QUOTENAME(OBJECT_NAME(parent_object_id))+ ';'
FROM sys.foreign_keys;

PRINT @sql;





***


DECLARE @sql NVARCHAR(MAX) = N'';

SELECT @sql += N'
DROP TABLE ' + TABLE_SCHEMA
    + '.' + TABLE_NAME+ ';'
FROM INFORMATION_SCHEMA.TABLES;

PRINT @sql;




***

drop table
use "DB name"

DECLARE @sql NVARCHAR(MAX) = N'';

SELECT @sql += N'
DROP TABLE  ' + TABLE_SCHEMA
    + '.' + TABLE_NAME + ';'
FROM INFORMATION_SCHEMA.TABLES;

PRINT @sql;



