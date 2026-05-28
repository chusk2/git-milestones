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

## Loggin
- git log --oneline
- git log --oneline --all --graph

# Alias
- git config alias.log1l "log --oneline"
- git config alias.logg "log --oneline --all --graph"

## Fast forward merge
- git merge <branch>
If there are no conflicts, the commits will be placed after the last commit of the source branch.

## Solving conflicts
- solve conflict using editor
- after solved conflict:
  1. git add <conflictive_file>
  2. git commit

## Commit before switching: stashing or committing changes
When I switch to a branch, the working directory will be populated with the commited version of the files.
If I try to switch to a different branch, that has a commited version that differs from the current working version, a warning will be raised. The options are to commmit or stash the changes prior to switching branches. 

- git stash (basic)
- git stach push -m "message" (add a message)
- git stash pop (remove from stash stack and apply change to working directory)

## Amending a commit
- git commit --amend
If I forgot to make some additional changes or add a file, I can simply add it and then use *git commit --amend --no-edit* to add the file to the previous commit. *--no-edit* keeps the message of the previous commit.
- git commit --amend --no-edit

## Reverting commits
- git revert <commit hash>
- git revert HEAD (reverts the last commit, creating a new commit that reverts the changes applied in the reverted commit.

## Reset commits
- git reset --soft
- git reset --hard HEAD~1

# Finding deleted commits
- git reflog
After finding the deleted commit, I have several options:
1. Cherry pick it: *git cherry-pick HEAD@{1}* or *git cherry-pick <hash>
2. Create a new branch from that commit. This will create the new branch with the working directory in the same state of the deleted commit. Switch back to main (or wherever you want to apply the lost commit) and then merge the branch created from the lost commit.

# Cherry picking a commit from another branch
- git cherry-pick <hash>

# Working with remote repositories
- git remote add origin ...
- git push -u origin main


## Use of tags
- git tag v1.0
- git tag -a (annotated) v1.0 -m (message)
