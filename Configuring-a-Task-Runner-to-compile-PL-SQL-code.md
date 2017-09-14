To compile PL/SQL code from Visual Studio Code you must do the following steps:
* Create file `.vscode/start.sql` with content:
```sql
@&1

SET PAGESIZE 9999
SET LINESIZE 9999
SET HEADING OFF
SET TRIM ON
SET VERIFY OFF

SELECT LOWER(ATTRIBUTE) -- error or warning
      || ' '
      || LINE || '/' || POSITION -- line and column
      || ' '
      || LOWER(REPLACE(NAME, '$', '_')) -- file name
      || CASE -- file extension
         WHEN TYPE = 'PACKAGE' THEN '.pks'
         WHEN TYPE = 'PACKAGE BODY' THEN '.pkb'
         WHEN TYPE = 'TYPE' THEN '.typ'
         WHEN TYPE = 'TYPE BODY' THEN '.tyb'
         ELSE '.sql'
         END
      || ' '
      || REPLACE(TEXT, chr(10), ' ') -- remove line breaks from error text
   AS USER_ERRORS
FROM SYS.USER_ERRORS
WHERE ATTRIBUTE IN ('ERROR', 'WARNING')
   AND (REPLACE(NAME, '$', '_')) = UPPER('&2')
ORDER BY TYPE, NAME, LINE, POSITION;

EXIT
```
* Copy the following text and paste it into the `tasks.json` file (Tasks -> Configure tasks), then adjust the connection string as appropriate to your environment:
```
{
   "version": "2.0.0",   
   "tasks": [
      {
         "taskName": "Development: dev1",
         "args": [
            "dev1/dev1@server.dev",
            "@\".vscode/start.sql\"",
            "${file}",
            "${fileBasenameNoExtension}"
         ],
         "group": "build",
         "type": "shell",
         "command": "sqlplus",
         "presentation": {"reveal": "silent"},
         "problemMatcher": "$sqlplus"
      }
   ]
}
```