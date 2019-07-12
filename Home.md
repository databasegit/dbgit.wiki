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