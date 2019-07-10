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
You can reconfig `.dbignore` at any time, see Features for details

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
