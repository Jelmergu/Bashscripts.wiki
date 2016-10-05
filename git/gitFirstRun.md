#gitFirstRun

## General info
Git has a lot of default configuration settings. When starting with git on a new machine I like to set up a couple of settings for default.

## About gitFirstRun
gitFirstRun is the goto function when starting with git. It automatically sets the following global configuration options:
- `init.templatedir => ~/.git_template`
- `core.excludefiles => ~/.gitignore`
- `alias.a => add .`
- `alias.st => status`
- `alias.ct => commit -F gitCommit.txt`
- `alias.ci => commit`