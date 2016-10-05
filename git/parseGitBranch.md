#parseGitBranch

## General info
After quite a while of using Git for various purposes, I was wondering if there was a way to add the current branch to the command prompt.

## About parseGitBranch
After some developing, I was able to get the branch name into the command prompt. I wanted more, so I went and extended the function to include the status of the branch. `parseGitBranch` will now tell you the amount of changed files, new files, conflicting files and deleted files

It did, however, slow down the loading of the prompt though, but I took that as a 'cope-with-it' problem

## Installing parseGitBranch

There are (at least) two ways of installing this function into the command prompt. 
- by using the following code in the `.bashrc`: `. [path-to-Bashstart]/git/parseGitBranch.sh` and adding `\$(parseGitBranch)` to into the PS1 definition.
- by putting the contents of parseGitBranch.sh into `.bashrc` and adding `\$(parseGitBranch)` to into the PS1 definition.