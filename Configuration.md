### How to:

**List Git Configuration**  
`$ git config --global --list`

---

_**Add/Update User Name and Email**_
```
  $ git config --global user.name "Zhamri"
  $ git config --global user.email "user@gmail.com"
```

_**Create/Update Alias**_
```
  $ git config --global alias.hist "log --oneline --graph --decorate --all"
```
_**Setting TextMate & git**_
```
  $ git config --global core.editor "mate -w"
```
_**Test Git Default Editor**_
```
  $ git config --global -e
```

---
#### References:
https://git-scm.com/docs/git-config
