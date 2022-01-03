### How to:

_**Basic Merging**_
```
  $ git checkout master
  Switched to branch 'master'
  $ git merge stiw3054
```
_**Basic Merging Conflicts**_
```
  $ git mergetool
```

## Merge conflicts locally from GitHub `Pull Request`
Example steps
```
  $ git fetch origin
  $ git switch new-branch
  $ git merge master
  (open the file, fix conflict)

  $ git switch master
  $ git merge new-branch
  $ git push origin master
```

---
#### References:  
https://www.atlassian.com/git/tutorials/git-merge  

