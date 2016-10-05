#gitPush

## General info
After committing changes, Git allows users to execute `git push` to push those commits to a repository. Just like with gitPull, I now know that by setting a repo and branch as upstream I could use `git pull` without specifing a origin and branch, but did not do so when creating my version of it.

## About gitPush
`gitPush` will get the current branch to use for a push to the remote that is called origin. It also has the possibility to perform a `git add .` and a `git commit -F gitCommit.txt` before pushing, so that all changes are pushed to the remote. `gitPush` will ask if the changes to commit are allowed to commit before doing so. 

## Arguments.
- `-r`: optional, expects next argument to be the name of a remote
- `-b`: optional, expects next argument to be the name of a branch, other than the current branch(though it is allowed to specify the current branch)
- `-ct`: optional, performs a `git add .` and a `git commit -F gitCommit.txt` before pushing