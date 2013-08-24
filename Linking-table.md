Numbers in parens is line number in fs.sh

       $HOME\repo        | not directory | directory  | directory (symlink)
-------------------------|---------------|------------|--------------------
**file**                 | rm?&link      | rm?&mkdir  | rm?&link
**directory**            | rm?&link      | ignore     | rm?&link
**directory (symlink)**  | rm?&link      | rm?&link   | rm?&link
**symlink to repofile**  | identical     | rm!&mkdir  | identical
**nonexistent**          | link          | mkdir      | link

.git files/directories are ignored.