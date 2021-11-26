This page will help you to manage your project using git commands, pleas in case need more information and you didn't find here use the [resources](#resources) section to help you.

> :warning: information/data in `<` `>` should be changed :warning:
## Table of contents
+ [Prerequisites](#prerequisites)
  - [Install git command](#prerequisites)
  - [Config git globally](#config-git-globally)
  - [Config git locally](#config-git-locally)
+ [Create repo](#create-repo)
+ [Clone repo](#clone-repo)
+ [Commit](#commit)
+ [Manage branches](#manage-branches)
  - [Create branch](#create-branch)
  - [Create branch from tag](#create-branch-from-tag)
  - [Delete branch locally](#delete-branch-locally)
  - [Delete branch remotely](#delete-branch-remotely)
+ [Pull Request PR](#pull-request-pr)
+ [Undo/Remove changes | Git reset](#undo-remove-changes)
+ [Stash](#stash)
+ [Different scenarios/cases](#different-scenarios-cases)
+ [Cherry pick](#cherry-pick)
+ [Resources](#resources)

## Prerequisites
A good machine with self-respecting operating system ex. linux (ubuntu), windows is not  recommended :smile:, also you will need a an installed tool for git command [more](https://git-scm.com/).

### Linux

``` bash
$ sudo apt-get install git
$ sudo apt update
```
### Windows & MacOS
[general](https://git-scm.com/downloads)

[mac](https://git-scm.com/download/mac)

[win](https://git-scm.com/download/win)

### Config git globally
This will connect you git command with you Github repository globally and entirely on your machine `but I don't recommend`, to do that follow the steps below

``` bash
$ git config --global user.name 'Your name or nickname'
$ git config --global user.email your.email@address.com
```
To print this information 

``` bash
$ git config --global user.name
$ git config --global user.email
```

### Config git locally
This step we do when we a cone a new repo, and should be done in cloned repo directory not every where on your machine, then follow the steps below

``` bash
$ git config --local user.name 'Your name or nickname'
$ git config --local user.email your.email@address.com
```
To print this information 

``` bash
$ git config --local user.name
$ git config --local user.email
```
> Also check the .git folder, ex. vi .git/config

## Create repo
There are many ways to create repo using git and host them on Github. You can do that directly on Github by logging into your account and follow the [steps](https://docs.github.com/en/enterprise/2.15/user/articles/create-a-repo),since you have your amazing repo you can start adding files directly, but in case you have a big project for sure you want to have a local repo on your machine for developing, so here come for help command called [clone](#clone-repo)

## Clone repo
To make a copy of repo locally on your machine, you should make clone, to do that first you need a `<REPO_URL>` where you will find it in the main page of the repo on github under the green button called clone [ex.](https://github.com/SalAlba/machine-learning), copy the URL and follow the steps bellow.

``` bash
$ git clone <REPO_URL>`

# ex.
$ git clone https://github.com/SalAlba/machine-learning.git
```
nice you should info. like bellow which mean you cloned the repo successfully.

``` bash
Cloning into 'machine-learning'...
remote: Enumerating objects: 61, done.
remote: Counting objects: 100% (61/61), done.
remote: Compressing objects: 100% (51/51), done.
remote: Total 417 (delta 20), reused 28 (delta 7), pack-reused 356
Receiving objects: 100% (417/417), 6.97 MiB | 4.79 MiB/s, done.
Resolving deltas: 100% (160/160), done.
```
when you have cloned the repo you can visit the repo/dir/project/etc. 

``` bash
$ ls
$ cd <REPO_NAME>

# ex.
$ cd machine-learning
$ ls
```

:warning:  **ATTENTION** If you didn't configure your git command globally as shown [here](#config-git-globally), I suppose you want to make it locally so now it's the good moment to follow this steps.

``` bash
$ git config --local user.name 'Your name or nickname'
$ git config --local user.email your.email@address.com
```

## Commit
Time to make some changes on our repo, let's create a new file and try to add them into main repo on github.

1. create some changes on repo.
``` bash
$ vi a.txt
```

2. check the status, this command is very helpful always will tell us what to do. `[this step is optional]`
``` bash
$ git status
```

3. add the changes into stage.
``` bash
# if you want add everything
$ git add .

	@@ -129,257 +142,245 @@ $ git add <FILE_NAME>

# ex.
$ git add a.txt
```
4. check the status just to see what happened `[this step is optional]`
``` bash
$ git status
```

5. time now to commit the changes, this step is very important because you will describe your changes, there are tow ways to do that

* first way
``` bash
$ git commit -m 'your massage'
```

* second way, this will open an editor where asking for title of the commit and extra description if you want to add.
``` bash
$ git commit
```
> Please try both

6. push the changes into github, there are tow ways

* first
``` bash
$ git push -u origin <BRANCH_NAME>

# ex.
$ git push -u origin master
```

* second
``` bash
$ git push
```

7. see the logs and history `[this step is optional]`

``` bash
$ git status

$ git log
$ git log --oneline
$ git log --decorate --oneline --graph --all 
```

example above is the best senior, because sometimes when it come to push your changes could be happen by others developers to this situation follow the the steps below.

### Someone make changes

1. when you make you changes and you want to push 

``` bash
$ git add .
$ git commit -m 'my new commit message'
$ git push -u origin master
```
you may see this message

```
To https://github.com/SalAlba/machine-learning.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'https://github.com/SalAlba/machine-learning.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

this your local version of repo is old (because some make new changes on repo), to fix that you should pull the changes (get the new changes)

2. get the new changes

``` bash
$ git pull
```
here will be two scenarios, one without any conflicts or one with conflicts, and conflicts appear when you and another developer make changes on the same file so we should fix that,

example of conflict
``` bash
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 674 bytes | 674.00 KiB/s, done.
From https://github.com/SalAlba/machine-learning
   70f0055..243c32e  master     -> origin/master
Auto-merging a.txt
CONFLICT (content): Merge conflict in a.txt
Automatic merge failed; fix conflicts and then commit the result.
salem@SalAlba:~/WorkSpaces/tmp/machine-learning$ 
```

> :warning: fix the files which make conflicts
3. add fixed files to stage
``` bash
$ git add .
```
4. make commit
``` bash
$ git commit
```
5. now time for push
``` bash
$ git push
```

6. see the logs and history `[this step is optional]`

``` bash
$ git status

$ git log
$ git log --oneline
$ git log --decorate --oneline --graph --all 
```
## Manage branches

to see all branches
``` bash
$ git branch --list
```

to see current branch
```
$ git branch

# or

$ git status
```

### Create branch
``` shell
$ git checkout -b <BRANCH_NAME>

# ex,
$ git checkout -b issue-000
```
### Create branch from tag
There are tow ways to do that

``` shell
$ git checkout tags/<tag> -b <branch>

$ git branch <tag>
``` 
### Delete branch locally
``` shell
$ git checkout -D <BRANCH_NAME>

# ex.
$ git checkout -D issue-000
```

### Delete branch remotely
``` shell
$ git push -d <remote_name> <branch_name>
$ git branch -d <branch_name>

# ex.
$ git push -d origin issue-000
$ git branch -d  issue-000
```

## Pull Request PR
...


## Undo/Remove changes | Git reset
There are many ways to remove changes depending on situations and what actually you want to do, I will list most common situations.

### Just made some changes
We start our day, we edit some files or create some files etc. we want do many stuff as bellow :

* Undo changes done to edited files
```
$ git checkout -- <FILE_NAME>
```

* Delete files created form indexing
```
$ git checkout -- <FILE_NAME>
```

* Undo everything and delete every new created files
```
$ git checkout -- .
```

### Undo changes after ```git add```

```
$ git reset
```

### Undo Changes after ```git commit``` [[src1]](https://www.git-tower.com/learn/git/faq/undo-last-commit/)
There are two cases :

1. Undo changes to stage before commit, after running the command, you'll find the changes as uncommitted local modifications in your working copy.
```
$ git reset --soft HEAD~1
```

2. Undo changes and don't want them. Be sure to only do this when you're sure you don't need these changes anymore. [[see also]](#scenario-1)
```
$ git reset --hard HEAD~1
```


### jump in history
...

## Stash
Some times you start your changes on master branch (or another branch) and you don't want to make changes on current branch, so we use git stash to push this changes into stash (stack) and then checkout to desired branch, and finally pull this changes from stash (stack).

``` shell
$ git stash
$ git checkout <DESIRED_BRANCH> # or create this branch
$ git stash pop
```

> ⚠️ to do every thing in one command
``` shell
$ git stash branch <BRANCH_NAME>
```

if you want to add message to stash
``` shell
$ git stash push -m 'Your message'
```

if create new fill for first time use flag `-u` to add your changes
``` shell
$ git stash push -m 'Your message' -u
```

if you want to pull specific changes from stash
``` shell
$ git stash pop <STASH_ID> # use git stash list to see id
```
if you want to see stash list
``` shell
$ git stash list
```

## Different scenarios/cases

### Scenario 1 [[src1]](https://stackoverflow.com/questions/5473/how-can-i-undo-git-reset-hard-head1)
Say you do ```git add```,```git commit``` and then ```git reset --hard HEAD~1``` and want back to stage of ```git commit```  do this :

```
$ git reflog
$ git reset --hard <HASH_NUMBER_OF_DESIRED_STAGE>

```

###  Cherry pick [[src]](Git cherry pick tutorial. How to use git cherry-pick. )
If you want to add specific commit to your branch you have to use this command below
``` shell
git cherry-pick <commit-hash>
```

## Resources
* [[1.0.] Git Doc | also support polish language](https://git-scm.com/doc)
* [[1.1.] Kurs Git po polsku od podstaw.](https://www.youtube.com/playlist?list=PLjHmWifVUNMKIGHmaGPVqSD-L6i1Zw-MH)
* [[1.2.] Podstawy git](https://github.com/dataworkshop/dw-cracow-project/wiki/Podstawy-git)