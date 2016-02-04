
**Useful Links:**
* [GIT Branching model](http://nvie.com/posts/a-successful-git-branching-model/),
* [GIT reference](https://git-scm.com/docs)


## Pushing release to master ##
**THIS BRANCH IS ONLY FOR FULL PUBLIC RELEASE!**

* Follow all preperation rules in the wiki (under construction).
* When release preperation is completely finished.
* Create a commit, tag it and push it to master.

## Pushing development to release ##
* Continue only if build has been fully tested
* If a new release is planned, create new branch (ie. release-1.2)
* (a) Commit to existing release
* (b) Start a new release branch 
* Push to branch


## HOWTO: FeatureBranch pull requests ##
* Check if branch is up-to-date with development
* Push commits to remote feature branch
* Create pull request in Bitbucket
* Wait for approval and process feedback
* Check if branch is up-to-date with development
* Merge development into feature branch
* Merge feature branch into development
* Never close a branch! Archive it when done.


# Git Shell Commands #
## New featureBranch ##

```
#!git

git checkout development
git pull development
git branch <branchname>
git checkout <branchname>
```


## Updating a feature branch ##
**Lots of commits!**

```
#!git

git status
(a) git add <file or dir>
(b) git add --all
git commit -m "message"
```



## Push local to remote ##

```
#!git

git status
**Is the branch local only?**
git push --set-upstream origin <branchnaam>
**Or does it exist remotely?**
git push
```

## Archiving your branch ##

```
#!git

git tag archive/<branchname> <branchname>
git branch -d <branchname>
git push origin :<branchname>
git push --tags
```


## Other commands ##

```
#!git
# View history of changes in current branch
$ git log v2.5..v2.6            # commits between v2.5 and v2.6
$ git log v2.5..                # commits since v2.5
$ git log --since="2 weeks ago" # commits from the last 2 weeks
$ git log v2.5.. Makefile       # commits since v2.5 which modify Makefile

# Show a commit, branch or point in branch
$ git show HEAD                 # show top of branch
$ git show HEAD^1               # show parent branch
$ git show HEAD^1               # show grandparent
$ git show <branch>             # show branch by name


# Search for string in a branch
$ git grep <string> <branch>


# Tag a commit with a tag
$ git tag <tag> <commit> 


# Revert commitname in current branch
$ git revert <commit>


# Merge branchname into current branch
$ git merge <branch>


# Reset local changes to branch
$ git stash 
```






![GIT Feature branching example](http://1.bp.blogspot.com/-ct9MmWf5gJk/U2Pe9V8A5GI/AAAAAAAAAT0/0Y-XvAb9RB8/s1600/gitflow-orig-diagram.png)