### How to:
_**Listing Remotes**_  
`$ git remote`

_**Showing Remote Branches**_  
```
  $ git remote show <remote_name>

eg: 
  $ git remote show origin   
```
 
---

_**Tracking a Remote Branch**_
> Scenario 1: Let's say one of your colleagues has already started and published a branch on your remote server. You now want to start working on that topic too.
```
  $ git checkout --track <remote_name>/<remote_branch_name>
eg:
  $ git checkout --track origin/DrunkenMaster
```
_**Publishing a Local Branch to Your Remotes**_
> Scenario 2: You started a new local branch and now want to publish it on the remote for the first time.
```
  $ git push -u <remote_name> <local_branch_name>

eg:
  & git push -u origin MyNewBranch
```

_**Cloning Remote Branches**_ 
```
$ git branch -a
$ git checkout -b mvn-repo origin/mvn-repo
```


---
#### References:
https://www.git-tower.com/learn/git/faq/track-remote-upstream-branch  
