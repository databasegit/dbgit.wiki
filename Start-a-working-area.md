## clone      
Clone a repository into a new directory

> usage: `dbgit clone [link] <remote_name> [-h] [-v]` <br>
> Example: <br>
>     `dbgit clone <link>` <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution


## init       
Create an empty Git repository or reinitialize an existing one
> usage: `dbgit init  [-h] [-v]` <br>
> Example: <br>
>     `dbgit init` <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution


## link       
Establishes connection with database
> usage: `dbgit link <connection_string> [-h] [-v]` <br>
> Example: <br>
>     `dbgit link jdbc:oracle:thin:@<SERVER_NAME>:<PORT>:<SID> user=<USER> password=<PASSWORD>` <br>
>  -h   Shows this help<br>
>  -v   Outputs full log of command execution


It binds `dbgit` with a database. 

This command creates `.dbignore` file that makes dbgit ignore all db objects except of user's scheme by default. 
You can reconfig `.dbignore` at any time.

## synonym    
Specifies synonym for db scheme

> usage: `dbgit synonym [synonym] [schema] [-d] [-h] [-s] [-v]` <br>
> Examples: <br>
>     `dbgit synonym <syn> <scheme>` <br>
>     `dbgit synonym <synonym> -d` <br>
>     `dbgit synonym -s` <br>
>  -d   Delete synonym <br>
>  -h   Shows this help <br>
>  -s   Show synonyms <br>
>  -v   Outputs full log of command execution

Will create synonym for database schemes, so you can use simple names if your db scheme has long or hard to writing name. 


## remote     
Let you bind your local repository with remote repository

> usage: `dbgit remote [command] [<params>...] [-h] [-v]`<br>
> Examples:<br>
>     `dbgit remote`<br>
>     `dbgit remote add rep https://login:password@example.com/rep.git`<br>
>     `dbgit remote remove rep`<br>
>  -h   Shows this help<br>
>  -v   Outputs full log of command execution

## config 
Lets you configure `dbgit`. Example:
> `dbgit config MAX_ROW_COUNT_FETCH=10000`

You can configure follow options:

> `LIMIT_FETCH` - if true `dbgit` will save table data when table has less then specific number of rows <br>
> `MAX_ROW_COUNT_FETCH` - specifies max number of rows for table to save table data, if `LIMIT_FETCH` is true<br>
> `LOG_ROTATE` - number of days of log rotation<br>
> `SCRIPT_ROTATE` - number of days of sql files rotation
