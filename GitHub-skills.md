This page will help you to manage your project using git commands, pleas in case need more information and you didn't find here use the resources section to help you.

:warning: information/data in < > should be changed :warning:

Table of contents

Prerequisites

Install git command

Config git globally

Config git locally

Create repo

Clone repo

Commit

Manage branches

Create branch

Create Branch from Tag

Delete branch locally

Delete branch remotely

Pull Request PR

Undo/Remove changes | Git reset

Stash

Different scenarios/cases

Cherry pick

Resources

Prerequisites

A good machine with self-respecting operating system ex. Linux (ubuntu), windows is not  recommended :smile:, also you will need a an installed tool for git command more.

Linux

$ sudo apt-get install git
$ sudo apt update

Windows & MacOS

general

mac

win

Config git globally

This will connect you git command with you GitHub repository globally and entirely on your machine but I don't recommend, to do that follow the steps below

$ git config --global user.name 'Your name or nickname'
$ git config --global user.email your.email@address.com

To print this information

$ git config --global user.name
$ git config --global user.email

Config git locally

This step we do when we a cone a new repo, and should be done in cloned repo directory not every where on your machine, then follow the steps below

$ git config --local user.name 'Your name or nickname'
$ git config --local user.email your.email@address.com

To print this information

$ git config --local user.name
$ git config --local user.email

Also check the .git folder, ex. vi .git/config

Create repo

There are many ways to create repo using git and host them on GitHub. You can do that directly on GitHub by logging into your account and follow the steps, since you have your amazing repo you can start adding files directly, but in case you have a big project for sure you want to have a local repo on your machine for developing, so here come for help command called clone

Clone repo

To make a copy of repo locally on your machine, you should make clone, to do that first you need a <REPO_URL> where you will find it in the main page of the repo on GitHub under the green button called clone ex., copy the URL and follow the steps bellow.

$ git clone <REPO_URL>`

# ex.
$ git clone <https://github.com/SalAlba/machine-learning.git>

nice you should info. like bellow which mean you cloned the repo successfully.

Cloning into 'machine-learning'...
remote: Enumerating objects: 61, done.
remote: Counting objects: 100% (61/61), done.
remote: Compressing objects: 100% (51/51), done.
remote: Total 417 (delta 20), reused 28 (delta 7), pack-reused 356
Receiving objects: 100% (417/417), 6.97 MiB | 4.79 MiB/s, done.
Resolving deltas: 100% (160/160), done.

when you have cloned the repo you can visit the repo/dir/project/etc.

$ ls
$ cd <REPO_NAME>

# ex.
$ cd machine-learning
$ ls

:warning:  ATTENTION If you didn't configure your git command globally as shown here, I suppose you want to make it locally so now it's the good moment to follow this steps.

$ git config --local user.name 'Your name or nickname'
$ git config --local user.email your.email@address.com

Commit

Time to make some changes on our repo, let's create a new file and try to add them into main repo on GitHub.

create some changes on repo.

$ vi a.txt

check the status, this command is very helpful always will tell us what to do. [this step is optional]

$ git status

add the changes into stage.

# if you want add everything
$ git add .

# if you want to specific file
$ git add <FILE_NAME>

# ex.
$ git add a.txt

check the status just to see what happened [this step is optional]

$ git status

time now to commit the changes, this step is very important because you will describe your changes, there are tow ways to do that

first way

$ git commit -m 'your massage'

second way, this will open an editor where asking for title of the commit and extra description if you want to add.

$ git commit

Please try both

push the changes into GitHub, there are tow ways

first

$ git push -u origin <BRANCH_NAME>

# ex.
$ git push -u origin master

second

$ git push

see the logs and history [this step is optional]

$ git status

$ git log
$ git log --oneline
$ git log --decorate --oneline --graph --all 

example above is the best senior, because sometimes when it come to push your changes could be happen by others developers to this situation follow the the steps below.

Someone make changes

when you make you changes and you want to push

$ git add .
$ git commit -m 'my new commit message'
$ git push -u origin master

you may see this message

To <https://github.com/SalAlba/machine-learning.git>
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to '<https://github.com/SalAlba/machine-learning.git'>
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

this your local version of repo is old (because some make new changes on repo), to fix that you should pull the changes (get the new changes)

get the new changes

$ git pull

here will be two scenarios, one without any conflicts or one with conflicts, and conflicts appear when you and another developer make changes on the same file so we should fix that,

example of conflict

remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 674 bytes | 674.00 KiB/s, done.
From <https://github.com/SalAlba/machine-learning>
   70f0055..243c32e  master     -> origin/master
Auto-merging a.txt
CONFLICT (content): Merge conflict in a.txt
Automatic merge failed; fix conflicts and then commit the result.
salem@SalAlba:~/WorkSpaces/tmp/machine-learning$ 

:warning: fix the files which make conflicts

add fixed files to stage

$ git add .

make commit

$ git commit

now time for push

$ git push

see the logs and history [this step is optional]

$ git status

$ git log
$ git log --oneline
$ git log --decorate --oneline --graph --all 

Manage branches

to see all branches

$ git branch --list

to see current branch

$ git branch

# or

$ git status

Create branch

$ git checkout -b <BRANCH_NAME>

# ex,
$ git checkout -b issue-000

Create branch from TAG

There are tow ways to do that

git checkout tags/<tag> -b <branch>

git branch <tag>

Delete branch locally

$ git checkout -D <BRANCH_NAME>

# ex.
$ git checkout -D issue-000

Delete branch remotely

$ git push -d <remote_name> <branch_name>
$ git branch -d <branch_name>

# ex.
$ git push -d origin issue-000
$ git branch -d  issue-000

Pull Request PR

...

Undo/Remove changes | Git reset

There are many ways to remove changes depending on situations and what actually you want to do, I will list most common situations.

Just made some changes

We start our day, we edit some files or create some files etc. we want do many stuff as bellow :

Undo changes done to edited files

$ git checkout -- <FILE_NAME>

Delete files created form indexing

$ git checkout -- <FILE_NAME>

Undo everything and delete every new created files

$ git checkout -- .

Undo changes after git add

$ git reset

Undo Changes after git commit [[src1]](https://www.git-tower.com/learn/git/faq/undo-last-commit/)

There are two cases :

Undo changes to stage before commit, after running the command, you'll find the changes as uncommitted local modifications in your working copy.

$ git reset --soft HEAD~1

Undo changes and don't want them. Be sure to only do this when you're sure you don't need these changes anymore. [see also]

$ git reset --hard HEAD~1

jump in history

...

Stash

Some times you start your changes on master branch (or another branch) and you don't want to make changes on current branch, so we use git stash to push this changes into stash (stack) and then checkout to desired branch, and finally pull this changes from stash (stack).

$ git stash
$ git checkout <DESIRED_BRANCH> # or create this branch
$ git stash pop

⚠️ to do every thing in one command

$ git stash branch <BRANCH_NAME>

if you want to add message to stash

$ git stash push -m 'Your message'

if create new fill for first time use flag -u to add your changes

$ git stash push -m 'Your message' -u

if you want to pull specific changes from stash

$ git stash pop <STASH_ID> # use git stash list to see id

if you want to see stash list

$ git stash list

Different scenarios/cases

Scenario 1 [[src1]]( 

Say you do git add,git commit and then git reset --hard HEAD~1 and want back to stage of git commit  do this :

$ git reflog
$ git reset --hard <HASH_NUMBER_OF_DESIRED_STAGE>

Cherry pick [[src]]( )

If you want to add specific commit to your branch you have to use this command below

git cherry-pick <commit-hash>

Resources

[[1.0.] Git Doc | also support polish language](https://git-scm.com/doc)

[[1.1.] Kurs Git po polsku od podstaw.](https://www.youtube.com/playlist?list=PLjHmWifVUNMKIGHmaGPVqSD-L6i1Zw-MH)

[[1.2.] Podstawy git]( 