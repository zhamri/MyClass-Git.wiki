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

---
### Associating Text Editors with Git
_**Using `TextMate` as your editor**_
```
  $ git config --global core.editor "mate -w"
```
_**Using `Atom` as your editor**_
```
  $ git config --global core.editor "atom --wait"
```
_**Using `Sublime Text` as your editor**_
```
  $ git config --global core.editor "subl -n -w"
```
_**Test Git Default Editor**_
```
  $ git config --global -e
```

---
#### References:
https://git-scm.com/docs/git-config  
https://help.github.com/articles/associating-text-editors-with-git/  
http://www.sublimetext.com/docs/3/osx_command_line.html
