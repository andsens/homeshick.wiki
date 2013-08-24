Numbers in parens is line number in fs.sh

       $HOME\repo        | not directory    | directory         | directory (symlink)
-------------------------|------------------|-------------------|--------------------
**file**                 | rm?(40)&link(48) | rm?(40)&mkdir(45) | rm?(40)&link(48)   
**directory**            | rm?(40)&link(48) | ignore(20)        | ignore(20)         
**directory (symlink)**  | rm?(40)&link(48) | **ignore(20)**    | **ignore(20)**     
**symlink to repofile**  | identical(25)    | rm(18)&mkdir(45)  | **ignore(20)**     
**nonexistent**          | link(48)         | mkdir(45)         | link(48)           

.git files/directories are ignored.