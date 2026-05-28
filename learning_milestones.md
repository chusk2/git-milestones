# Learning Git

## Initialize

- Initialize git (*git init*)
- Config git (*git config --global*)
  - git config --global user.name
  - git config --global user.email
  - git config --global core.editor nano
  - git config --list --global / --local
- config .gitignore

## Basic commiting
- git add .
- git commit -m
- git status

## Restore
- git restore <file> (restore file to commited version)
- git restore --staged <file> (remove from staging area)

# Diff
- compare files usind git diff <file>
- compare branches using git diff <branch1> <branch2>

# Switch
- git switch
- git switch -c <new_branch>
