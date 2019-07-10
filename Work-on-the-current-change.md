## status     
Shows current status of db objects

> usage: `dbgit status  [-h] [-v]` <br>
> _ <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution


## add        
Adds db objects into the dbgit index

> usage: `dbgit add <file_mask> [-h] [-v]` <br>
> Examples: <br>
>     `dbgit add <SCHEME>/TEST_TABLE*` <br>
>     `dbgit add <SCHEME>/TEST_VIEW.vw` <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution


## reset      
Reset current HEAD to the specified state

> usage: `dbgit reset [-soft | -mixed [-N] | -hard | -merge | -keep] [-h] 
>                     [-hard] [-keep] [-merge] [-mixed] [-soft] [-v]` <br>
> Examples: <br>
>     `dbgit reset` <br>
>     `dbgit reset -hard` <br>
>  -h       Shows this help <br>
>  -hard    reset HEAD, index and working tree <br>
>  -keep    reset HEAD but keep local changes <br>
>  -merge   reset HEAD, index and working tree <br>
>  -mixed   reset only HEAD <br>
>  -soft    reset HEAD and index <br>
>  -v       Outputs full log of command execution


## rm         
Removes objects from the dbgit index

> usage: `dbgit rm <object> [-db] [-h] [-v]` <br>
> Example: <br>
>     `dbgit rm <object_name>` <br>
>  -db   Removes objects from index and from database <br>
>  -h    Shows this help <br>
>  -v    Outputs full log of command execution


## restore    
Restores db from the dbgit repository

> usage: `dbgit restore  [-h] [-r] [-s <arg>] [-v]` <br>
> Examples: <br>
>     `dbgit restore -s <file_name>` <br>
>     `dbgit restore` <br>
>  -h         Shows this help <br>
>  -r         Updates database <br>
>  -s <arg>   Save command restore to file <br>
>  -v         Outputs full log of command execution

Restores db from the dbgit repository. <br>
This command doesn't change database by default, it creates sql file in `<repo_folder>/.dbgit/scripts`. <br>
Add `-r` switch to make command change database. <br>
Switch `-s` lets you save sql script to a specific without of execution. 

More Examples:

> dbgit restore <br>
> dbgit restore -r <br>
> dbgit restore -s c:\temp\script.sql


## dump       
Dumps db objects into the dbgit repository

> usage: `dbgit dump  [-a] [-f] [-h] [-v]` <br>
> Examples: <br>
>     `dbgit dump` <br>
>     `dbgit dump -a` <br>
>  -a   adds files to git <br>
>  -f   dumps all objects that exist in index even there didn't changes in database <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution
