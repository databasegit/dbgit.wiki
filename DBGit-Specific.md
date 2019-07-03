
## link

It binds `dbgit` with a database. 

Example:

> dbgit link jdbc:oracle:thin:@192.168.1.1:1521:SCHEME user=username password=pass

This command creates `.dbignore` file that makes dbgit ignore all db objects except of user's scheme by default. 
You can reconfig `.dbignore` at any time, see Features for details

## synonym

Will create synonym for database schemes, so you can use simple names if your db scheme has long or hard to writing name. 

Example:

> dbgit synonym SYNONYM_NAME ACTUAL_SCHEME_NAME

## restore

Restores db from the dbgit repository. <br>
This command doesn't change database by default, it creates sql file in `<repo_folder>/.dbgit/scripts`. <br>
Add `-r` switch to make command change database. <br>
Switch `-s` lets you save sql script to a specific without of execution. 

Examples:

> dbgit restore <br>
> dbgit restore -r <br>
> dbgit restore -s c:\temp\script.sql

## dump

Dumps db objects into the dbgit repository. Runs without parameters

## valid

Checks if dbgit data files are valid. Runs without parameters