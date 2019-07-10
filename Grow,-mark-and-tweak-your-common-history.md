## valid      
Checks if dbgit data files are valid

> usage: `dbgit valid  [-h] [-v]` <br>
> Example: <br>
>     `dbgit valid -v` <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution


## checkout   
Switch branches or restore working tree files

> usage: `dbgit checkout <branch> <commit> [-b] [-h] [-r] [-v]` <br>
> Example: <br>
>     `dbgit checkout master` <br>
>  -b   create and checkout a new branch <br>
>  -h   Shows this help <br>
>  -r   Updates database <br>
>  -v   Outputs full log of command execution


## commit     
Makes git commit

> usage: `dbgit commit <pathspec> [-a] [-h] [-m <arg>] [-v]` <br>
> Examples: <br>
>     `dbgit commit -m <Message>` <br>
>     `dbgit commit -a -m <Message>` <br>
>     `dbgit commit <file_name> -m <Message>` <br>
>  -a         dumps db changes to the dbgit repository and adds them to the git index <br>
>  -h         Shows this help <br>
>  -m <arg>   adds message to commit. You must add message as parameter <br>
>  -v         Outputs full log of command execution


## merge      
Join two or more development histories together

> usage: `dbgit merge [<commit>...] [-h] [-v]` <br>
> Example: <br>
>     `dbgit merge master` <br>
>  -h   Shows this help <br>
>  -v   Outputs full log of command execution

