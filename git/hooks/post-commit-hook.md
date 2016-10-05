#post-commmit
## General info
This is one of git's hooks, fireing after every commit.

## About this post-commit
As I generally use a file called gitCommit.txt to setup my commit message on the fly, I needed a way to clear the file after committing. 
This hook check if there is a file called `gitCommit.txt` in the root of the current git repo, and clears it if the file exist.