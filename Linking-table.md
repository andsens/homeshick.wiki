Numbers in parens is line number in fs.sh

       $HOME\repo        |   file            | directory         | file (symlink)   | directory (symlink)
-------------------------|-------------------|-------------------|------------------|--------------------
**file**                 | rm?(40)&link(48)  | rm?(40)&mkdir(45) | rm?(40)&link(48) | rm?(40)&link(48)
**directory**            | rm?(40)&mkdir(45) | ignore(20)        | rm?(40)&link(48) | ignore(20)
**symlink to repofile**  | identical(25)     | rm(18)&mkdir(45)  | identical(25)    | rm(18)&link(48)
**file (symlink)**       | rm?(40)&link(48)  | rm?(40)&mkdir(45) | rm?(40)&link(48) | rm?(40)&link(48)
**directory (symlink)**  | rm?(40)&link(48)  | **ignore(20)**    | rm?(40)&link(48) | **ignore(20)**
**nonexistent**          | link(48)          | mkdir(45)         | link(48)         | link(48)           

.git files are ignored.