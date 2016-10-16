#gitPull

## General info
Git allows users to pull changes from an online repository by using `git pull`. I now know that by setting a repo and branch as upstream I could use `git pull` without specifing a origin and branch, but did not do so when creating my version of it.

## About gitPull
`gitPull` selects the current branch you are on and pulls that branch from the remote called origin. It is still possible to specify a different branch and/or remote, though
When changes are detected, `gitPull` will stash the changes before pulling and pop the changes back afterwards

## Arguments

- `-r`: optional, expects the next argument to be the name of a remote
- `-b`: optional, expects the next argument to be the name of a branch