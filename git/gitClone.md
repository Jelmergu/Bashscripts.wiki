# gitClone

## General info
Git has the function `git clone` to clone a existing repository. It defaults to a new directory that gets called the same as the repository.

## About gitClone
My `gitClone` defaults to cloning into the current working directory. It also adds the repository to a list of repositories on the machine.
If there is no .gitignore in the repository it will create one according to the gitIgnore template that is in the template directory. After performing that task it will delete the one that is copied along into the .git directory.

## Arguments
 - `$1`: required, contains the path to the repository
 - `$2`: optional, contains the destination folder, defaults to current working directory