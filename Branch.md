### How to:

**List local branch**  
`$ git branch`

**List remote branch**  
`$ git remote show origin`   
 
---
_**Create a new branch**_
```
$ git branch <branch_name>

eg:
$ git branch stiw3054
```
_**Rename the current branch**_
```
$ git branch -m <branch_name>

eg:
$ git branch -m stiw3054-RT
```

_**Delete local branch**_
```
$ git branch -d <branch_name>

eg:
$ git branch -d stiw3054-RT
```

_**Delete remote branch**_
```
$ git push <remote_name> --delete <branch_name>

e.g:
$ git push https://zhamri@github.com/zhamri/STIW3054-RT-Programming.git --delete Exercise08
```

---
#### References:
https://git-scm.com/docs/git-branch

