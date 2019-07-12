## Quick start

[Install](https://github.com/databasegit/dbgit/wiki/Installation) or [build from sources ](https://github.com/databasegit/dbgit/wiki/Build-DBGit-From-Source) DBGit.

First thing you need to do is to create git repository and bind `dbgit` with database. To create repository you can use one of next options:

> `dbgit clone https://login:password@example.com/repo.git`

It does the same as `git clone`, it clones remote repository to your computer. Or you can run

> `dbgit init` <br>
> `dbgit remote add origin https://login:password@example.com/repo.git`

These commands will create empty local repository and after that will bind it with remote repository. 

To bind your database with `dbgit` you need to run `dbgit link` with command like this:

> `dbgit link jdbc:oracle:thin:@192.168.1.1:1521:SCHEME user=username password=pass`<br>
> `dbgit` is ready to use!

Make sure your **Oracle** user have grants to next tables:

> - DBA_ROLE_PRIVS<br>
> - DBA_OBJECTS<br>
> - DBA_SEQUENCES<br>
> - DBA_TABLES<br>
> - DBA_TAB_COLS<br>
> - DBA_USERS<br>
> - dba_segments

## More on all the commands

These are common Dbgit commands used in various situations:

### Start a working area
|  |  |
| ----------- | ----------- |
| [clone](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#clone)      | clone a repository into a new directory       |
| [init](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#init)   | create an empty Git repository or reinitialize an existing one |
|[link](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#link)|establishes connection with database|
|[synonym](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#synonym)|specifies synonym for db scheme|
|[remote](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#remote)|let you bind your local repository with remote repository|

### work on the current change
    status     shows current status of db objects
    add        adds db objects into the dbgit index
    reset      reset current HEAD to the specified state
    rm         removes objects from the dbgit index
    restore    restores db from the dbgit repository
    dump       dumps db objects into the dbgit repository

### grow, mark and tweak your common history
    valid      checks if dbgit data files are valid
    checkout   switch branches or restore working tree files
    commit     makes git commit
    merge      join two or more development histories together

### collaborate
    pull       fetch from and integrate with another repository or a local branch
    push       update remote refs along with associated objects
    fetch      download objects and refs from another repository

