## clone      
Clone a repository into a new directory

> usage: dbgit clone [link] <remote_name> [-h] [-v] <br>
> Example: <br>
>     dbgit clone <link> <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution


## init       
create an empty Git repository or reinitialize an existing one

## link       
Establishes connection with database

It binds `dbgit` with a database. 

Example:

> dbgit link jdbc:oracle:thin:@192.168.1.1:1521:SCHEME user=username password=pass

This command creates `.dbignore` file that makes dbgit ignore all db objects except of user's scheme by default. 
You can reconfig `.dbignore` at any time, see Features for details

## synonym    
Specifies synonym for db scheme

Will create synonym for database schemes, so you can use simple names if your db scheme has long or hard to writing name. 

Example:

> dbgit synonym SYNONYM_NAME ACTUAL_SCHEME_NAME

## remote     
let you bind your local repository with remote repository