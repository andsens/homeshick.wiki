### Linking table ###

"not directory" can be a regular file or a symlink to either a file or a directory

       $HOME\repo        | not directory | directory
-------------------------|---------------|----------
**nonexistent**          | link          | mkdir
**symlink to repofile**  | identical     | rm!&mkdir
**file**                 | rm?&link      | rm?&mkdir
**directory**            | rm?&link      | identical
**directory (symlink)**  | rm?&link      | identical

.git files/directories are ignored.

### Deep symlinking vs. flat symlinking ###
