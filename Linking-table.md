       $HOME/repo       |   file     | directory | file (symlink) | directory (symlink) | nonexistent
------------------------|------------|-----------|----------------|---------------------|------------
**file**                | overwrite? |           |                |                     | no action
**directory**           | overwrite? | no action |                |                     | no action
**symlink to repo**     | no action  | rm&mkdir  |                |                     | no action
**file (symlink)**      | overwrite? |           |                |                     | no action
**directory (symlink)** | overwrite? |           |                |                     | no action
**nonexistent**         |  symlink   |   mkdir   |    symlink     |       symlink       | no action
