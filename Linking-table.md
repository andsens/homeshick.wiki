Numbers in parens is line number in fs.sh

       $HOME\repo        |   file            | directory         | file (symlink)   | directory (symlink) | dead symlink
-------------------------|-------------------|-------------------|------------------|---------------------|-------------
**file**                 | rm?(40)&link(48)  | rm?(40)&mkdir(45) | rm?(40)&link(48) | rm?(40)&link(48)    | rm?(40)&link(48)
**directory**            | rm?(40)&mkdir(45) | ignore(20)        | rm?(40)&link(48) | ignore(20)          | rm?(40)&link(45)
**symlink to repofile**  | identical(25)     | rm(18)&mkdir(45)  | identical(25)    | rm(18)&link(48)     | identical(25)
**file (symlink)**       | rm?(40)&link(48)  | rm?(40)&mkdir(45) | rm?(40)&link(48) | rm?(40)&link(48)    | rm?(40)&link(48)
**directory (symlink)**  | rm?(40)&link(48)  | **ignore(20)**    | rm?(40)&link(48) | **ignore(20)**      | rm?(40)&link(48)
**nonexistent**          | link(48)          | mkdir(45)         | link(48)         | link(48)            | link(48)

.git files/directories are ignored.