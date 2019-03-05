### How to:

_**Listing Local Branch**_  
`$ git branch`  
`$ git branch -a`

_**Switching between Local Branch**_  
`$ git checkout branch1`  
`$ git checkout -b newBranch`

_**Listing Remote Branch**_  
`$ git remote show origin`   
 
---
_**Creating New Branch**_
```
  $ git branch <branch_name>

eg:
  $ git branch stiw3054
```
_**Rename Current Branch**_
```
  $ git branch -m <branch_name>

eg:
  $ git branch -m stiw3054-RT
```

_**Delete Local Branch**_
```
  $ git branch -d <branch_name>

eg:
  $ git branch -d stiw3054-RT
```

_**Delete Remote Branch**_
```
  $ git push <remote_name> --delete <branch_name>

e.g:
  $ git push https://zhamri@github.com/zhamri/STIW3054-RT-Programming.git --delete Exercise08
```

---
#### References:
https://git-scm.com/docs/git-branch

