"not directory" can be a regular file or a symlink to either a file or a directory

       $HOME\repo        | not directory | directory
-------------------------|---------------|----------
**file**                 | rm?&link      | rm?&mkdir
**directory**            | rm?&link      | identical
**directory (symlink)**  | rm?&link      | identical
**symlink to repofile**  | identical     | rm!&mkdir
**nonexistent**          | link          | mkdir

.git files/directories are ignored.