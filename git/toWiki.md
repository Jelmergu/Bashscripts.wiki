#toWiki

## General info
After creating this wiki, I discovered that, although my wiki will not mingle with the code by using a different directory for all wiki's, I did need to switch between them sometimes.

## About toWiki
`toWiki` has the ability to switch between the wiki and the repository with just the simple command. 

## Made assumtions
- All of ones repos are share a parent somewhere up the tree. (ie `/repo1`, `/repo2` -> parent is `/`)
- The wikis for those repos are in in a folder called `wikis` with that same shared parent. (ie `/wikis) 
- The path to the wiki is the same from the folder `wikis` as it is to the repo from the parent. (ie `/repo` -> `/wikis/repo`)
- The path to the parent(`/` in aforementioned examples) is set in a variable called `root`

I recommend setting root in .bashrc or a file that gets autoloaded

## Usage
- `toWiki`: switches to the wiki and back to repo
- `toWiki -s <path-to-shared-parent>`: sets root to specified path
