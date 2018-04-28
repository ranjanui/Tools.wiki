* [Git Everyday Command](https://git-scm.com/docs/giteveryday)
* some time it showing you are not able to push as you switched git user and while pushing the code it still taking your old user name, in that case you need to update your ssh user
```
git remote set-url origin https://yourUser@github.com/yourUser/gitRepo
``` 

# Git Tutorials

![git story](https://i.stack.imgur.com/caci5.png)
[https://medium.freecodecamp.org/git-cheat-sheet-and-best-practices-c6ce5321f52](https://medium.freecodecamp.org/git-cheat-sheet-and-best-practices-c6ce5321f52)

* git config --global http.proxy 127.0.0.1:8087 -> proxy setup
* git config --global https.proxy 127.0.0.1:8087 -> proxy setup
* git config --global --unset http.proxy
* git config --global --unset https.proxy

* the current branch is called HEAD<br>
**adding ssh key**
* ssh-keygen -t rsa -C "your@email.com"
* it is ask for file in which you save your key
* it ask for you passphrase - enter your password
* It created two files - id_rsa and id_rsa.pub (user/.ssh)
* open id_rsa.pub, copy all content and paste in github ssh field in setting area with some meaningful title
* ssh -T git@github.com - it will add permanently to its known host file


### git --version
### git config - Git configuration 
global -  for a user account on machine
 * git config --global color.ui "auto"

local - 
can be connect using ssh 

 * git config --global user.name "Your Name"
 * git config --global user.email "you@email.com"

### git clone <url>

### git init - create empty git/to reinitialise
* git init newProj
* If you don’t initialize Git, you cannot run any other Git commands within that repo.
* default name of remote repo is origin
* 


### git add
 * git add newFile.txt
 * git add . // current directory and down the directory, stage all (new modified deleted files)
 * git add -A  ~ git add --all // stage all (new modified deleted files)
 * git add -u  ~ git add --update // stage modified and deleted files only
 * git add -v // verbose
 * git add -i  ~ git add --interactive// interactive staging
 * git add -f ~ git add --force
 * git add -p ~ git add --patch 
 * git add -e ~ git add --edit 


### git rm
 remove from staging area
 * git rm -cached <file_to_remove_from_statging>


### git commit
 commit to local repository
 * git commit -m "message for the commit"
 * git commit -a -m "message" // -a for adding everything in current directory


### git status
 * git status //for blank folder is same as initial
 * git status -s // -s for shorthand, show what is modified in shorthand


### git reset
if your changes at your local repo, that is not pushed to remote
 * git reset
 * git reset --hard // permanently delete history
 * git reset --hard <commit_hash> //go back to commit hast given 


### git revert
when you have shared your project to remote repo
it creates new commits(history)  for reverting changes
 * git revert <commit_hash1> <commit_hash2> <commit_hash3> //revert to 3 commit back


### git clean
remove untracked files from working tree
 * git clean -n // which file would removing just inform nothing do anything
 * git clean -f 

### git fetch
download the changes from remote repo to local repo at temporary branch


### git rebase
rebase care about the order of commit and rewrite the commit history  
 * git rebase
 * git rebase --continue


### git merge
* create new branch using git branch, add some commit, switched to master branch, git merge <branch_name>, it will merge to master branch.
* git merge <branch_name>
 

### git pull
* Recent changes from remote 
* the combination of git fetch and git merge
* git pull --rebase //combination of git fetch and git rebase

### git log
* git log // see list of commit
* for exit Shift + zz if it is too long
* git log --oneline // show commits in one line format
* git checkout commit_id
* git push -f origin master

### git diff
compare between local changes to remote changes
* git diff //compare between local commit and workspace
* git diff --cached //compare between staging area and workspace 
* git diff --stat

### git remote
* git remote -v // current configured remote repository
* git remote add origin https://github.com/githubuser/project_on_git.git // origin is alias for url
* git remote set-url origin <url>

### git push
 * git push origin master //push to origin @ master branch

### git checkout
* switched to an existing branch
* git checkout <branch_name> //switched to <branch_name>
* git checkout -b <branch_name> //create a new branch and switched to it
* git checkout <commit_hash> // switched to partiular commit hash
* git checkout <tag_annotation> // switched to particular tag id
 

### git branch
* shows all branches on your local machine

 * git branch //show list of branch
 * git branch <branch_name> //create new branch
 * git branch -d <branch_name> // delete branch


### git stash
hide changes to temporary location with stash id
carry over branch to branch, if you change something on master branch and then you realise you should do that at some other branch, then stash those changes from master branch and pops out on other branch.
 * git stash save "msg to identify" //hide changes to temporary location with stash id
 * git stash list // list out stash list with their id
 * git stash apply stash@{0}// apply id, changes comes but stash still there if we check using git stash list
 * git stash pop
 * git stash drop stash@{id} //
 * git stash clear


## Fork a repo
A fork is a copy of repository. for example bug fixes of someone else's project.
fork a repo -> fix the bug -> submit a pull request to project owner

use someone else project as starting point
forking simply means cloning a repo under your github username

**Upstream** refers to original repo where you have forked
**Origin** your own repo on github, clone of the original repo at github

# Tagging

after commit
git tag -a "annotation" -m "message"
eg: git tag -a "v1.0" -m " release version 1.0 ready"

* git tag
* git show v1.0 //v1.0 is annotation in previous command

tag do not 