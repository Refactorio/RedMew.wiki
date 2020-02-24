# Git Workflow for RedMew (WIP)

### Keywords
`upstream, origin, local, master`

## Steps to setup git for RedMew Development (Basic Dev)
* Make an account on Github.com
* Fork https://github.com/Refactorio/RedMew
* Download GitHub GUI
(Work In Progress...)

## Steps to setup git for RedMew Development (Advance Dev)
### Pre-Requisites
* Make an account on Github.com
* Fork https://github.com/Refactorio/RedMew
* Download and install git https://git-scm.com/downloads - Default options should be fine.
* Open git and change directory to your RedMew code location location
```
cd location-path
clone Your-Fork-URL
```

### Track origin branches with local
```
git fetch origin
git branch -a (shows all remote branches)
git checkout --track origin/develop
git branch (shows all local branches)
```

### Sync your fork with RedMew - using local as a buffer. (Don't add commits to develop)
```
git fetch upstream
git checkout master
git merge upstream/develop --ff-only
git push origin
```
(Confirm by going into your forked repo)

### Create New branch (Feature Branch)
```
git branch new-feature-branch
git checkout new-feature-branch
```
(Start work on your new branch)

### Update new branch from origin/develop (your commits are pushed to head) - Only for private feature branches.
```
git checkout feature
git fetch origin
git rebase origin/develop
git push origin
```

### Replace a branch with another branch.
```
git checkout branch-to-replace
git push --force origin branch
```