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

## Fast forward merge
- git merge <branch>
If there are no conflicts, the commits will be placed after the last commit of the source branch.

## Solving conflicts
- solve conflict using editor
- after solved conflict:
  1. git add <conflictive_file>
  2. git commit

