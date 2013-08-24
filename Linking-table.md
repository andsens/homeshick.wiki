Numbers in parens is line number in fs.sh

       $HOME\repo        | not directory | directory
-------------------------|---------------|----------
**file**                 | rm?&link      | rm?&mkdir
**directory**            | rm?&link      | identical
**directory (symlink)**  | rm?&link      | identical
**symlink to repofile**  | identical     | rm!&mkdir
**nonexistent**          | link          | mkdir

.git files/directories are ignored.