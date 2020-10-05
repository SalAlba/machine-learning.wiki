This page will help you to manage your project using git commands, pleas in case need more information and you did't find here use the [resources](#resources) section to help you.

> :warning: information/data in `<` `>` should be changed :warning:

## Table of contents
+ [Prerequisites](#prerequisites)
  - [Install git command](#prerequisites)
  - [Config git globally](#config-git-globally)
  - [Config git locally](#config-git-locally)
+ [Create repo](#create-repo)
+ [Clone repo](#clone-repo)
+ [Commit](#commit)
+ [Remove changes](#remove-changes)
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

# if you want to specific file
$ git add <file_name>

# ex.
$ git add a.txt
```
4. check the status just to see what happened `[this step is optional]`
``` bash
$ git status
```



## Remove changes
There are many ways to remove changes depending on situations and what actually you want to do, I will list most common situations.

### remove before commit
...



## Resources
* [[1.0.] Git Doc | also support polish language](https://git-scm.com/doc)
* [[1.1.] Kurs Git po polsku od podstaw.](https://www.youtube.com/playlist?list=PLjHmWifVUNMKIGHmaGPVqSD-L6i1Zw-MH)
* [[1.2.] Podstawy git](https://github.com/dataworkshop/dw-cracow-project/wiki/Podstawy-git)
