## Principles
DBGit is intended for support of DB development processes and methods as close to those of Git as possible:
* easy-to-create sandboxes, individual for each developer;
* easy-to-create branches for new features/fixes/developers/versions;
* CI/CD, and others.

Similar to Git, you can switch between commits as needed, and get the consistent DB state, including table structure and records, views, functions and other db objects. DB migrations between commits are automatic.

DBGit supports Oracle, PostgreSQL, and is intended to support other DBMS in the future. It even provides cross-DBMS features to some extent: you can migrate table structure and data between different DBMSs, if needed.

## Quick start

[Install](https://github.com/databasegit/dbgit/wiki/Installation) or [build from sources ](https://github.com/databasegit/dbgit/wiki/Build-DBGit-From-Source) DBGit (Windows / macOS / Linux).

First thing you need is a local Git repository, which you create as you would do it with Git:
* clone an existing remote repository locally:
> `dbgit clone https://login:password@example.com/repo.git`
* create an empty local repository and bind it with the remote one:
> `dbgit init` <br>
> `dbgit remote add origin https://login:password@example.com/repo.git`

Then bind the repository to DB:

> `dbgit link jdbc:oracle:thin:@192.168.1.1:1521:SCHEME user=username password=pass`<br>

DBGit is ready to use!

If you are using Oracle Database, make sure your **Oracle** user have select privileges to the next system views:

- DBA_ROLE_PRIVS<br>
- DBA_OBJECTS<br>
- DBA_SEQUENCES<br>
- DBA_TABLES<br>
- DBA_TAB_COLS<br>
- DBA_USERS<br>
- DBA_SEGMENTS

## More on all the commands

All commands have the general behaviour:

* You can run any command with `-v` option, it will show you full log of command execution then.
* You can create and config file `.dbignore` to ignore some of database objects `.dbignore` must be placed in repository `.dbgit` directory.

Lets you exclude any of db objects from the work process. If name of db object will be mathed of regular expression you will write in this file it will be missed by the dbgit. Also, if you will write ! as a first character of row, db object will be processed even if the one was excluded by previous expressions. `.dbignore` creates automatically when you run dbgit link command. 
> **By default `.dbignore` lets you work with your db user scheme only, and it ignores all table data. You can reconfigure it at any time.**


|  |  |
|----------|-----------------------------|
|  | **Start a working area** |
| [clone](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#clone)      | Clone a repository into a new directory       |
| [init](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#init)   | Create an empty Git repository or reinitialize an existing one |
|[link](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#link)| Establish connection with database|
|[synonym](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#synonym)|Specify synonym for db scheme|
|[remote](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#remote)|Let you bind your local repository with remote repository|
|[config](https://github.com/databasegit/dbgit/wiki/Start-a-working-area#config)|Let you configure DBGit|
| | **Work on the current change** |
|[status](https://github.com/databasegit/dbgit/wiki/Work-on-the-current-change#status)|Show current status of db objects|
|[add](https://github.com/databasegit/dbgit/wiki/Work-on-the-current-change#add)| Add db objects into the DBGit index|
|[reset](https://github.com/databasegit/dbgit/wiki/Work-on-the-current-change#reset)| Reset current HEAD to the specified state|
|[rm](https://github.com/databasegit/dbgit/wiki/Work-on-the-current-change#rm)| Remove objects from the DBGit index|
|[restore](https://github.com/databasegit/dbgit/wiki/Work-on-the-current-change#restore)| Restor db from the DBGit repository|
|[dump](https://github.com/databasegit/dbgit/wiki/Work-on-the-current-change#dump)| Dump db objects into the DBGit repository|
|   | **Grow, mark and tweak your common history** |
|[valid](https://github.com/databasegit/dbgit/wiki/Grow,-mark-and-tweak-your-common-history#valid)| Check if DBGit data files are valid|
|[checkout](https://github.com/databasegit/dbgit/wiki/Grow,-mark-and-tweak-your-common-history#checkout)| Switch branches or restore working tree files|
|[commit](https://github.com/databasegit/dbgit/wiki/Grow,-mark-and-tweak-your-common-history#commit)| Make Git commit|
|[merge](https://github.com/databasegit/dbgit/wiki/Grow,-mark-and-tweak-your-common-history#merge)| Join two or more development histories together|
|  | **Collaborate** |
|[pull](https://github.com/databasegit/dbgit/wiki/Collaborate#pull)| Fetch from and integrate with another repository or a local branch|
|[push](https://github.com/databasegit/dbgit/wiki/Collaborate#push)| Update remote refs along with associated objects|
|[fetch](https://github.com/databasegit/dbgit/wiki/Collaborate#fetch)| Download objects and refs from another repository|
          