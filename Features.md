- You can run any command with `-v` option, it will show you full log of command execution then.

- `dbgit` can backup your db objects before it will change them. You can config backup settings, see __config__ command description for details.

- You can create and config file `.dbignore` to ignore some of database objects

`.dbignore` must be placed in repository `.dbgit` directory

Lets you exclude any of db objects from the work process. If name of db object will be mathed of regular expression you will write in this file it will be missed by the `dbgit`. Also, if you will write `!` as a first character of row, db object will be processed even if the one was excluded by previous expressions. `.dbignore` creates automatically when you run `dbgit link` command. By default `.dbignore` lets you work with your db user scheme only, and it ignores all table data. You can reconfigure it at any time.