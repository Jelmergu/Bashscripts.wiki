# addAlias

## General info
After using aliases for a while, I wanted to be able to quickly add an alias on the fly, so that I could immediately use. Because it was quite a hussle to got to my alias folder, I created `addAlias`.

## About addAlias
`addAlias` is a function which checks where the aliasses are stored, using the default locations for .bash_aliases. After which it will append a new alias definition to that file, finally executing `rebash` to reload the shell and make the new alias usable

## Usage
- `addAlias aliasname aliasvalue`: The syntax for this command is the same as the syntax for [`alias`](http://ss64.com/bash/alias.html), except for the options.