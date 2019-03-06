### How to:

**List Git Configuration**  
`$ git config --global --list`

---

_**Add/Update User Name and Email**_
```
  $ git config --global user.name "Zhamri"
  $ git config --global user.email "user@gmail.com"
```

_**Update User Password**_
```
$ git config --global credential.helper osxkeychain
$ git push
```
>You'll then be prompted for your password again.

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

  # For Windows users:
  $ git config --global core.editor "\"C:\Users\<your username>\AppData\Local\atom\atom.exe\""
```
_**Using `Sublime Text` as your editor**_
```
  $ git config --global core.editor "subl -n -w"
```
_**Using `VS Code` as your editor**_
```
  $ git config --global core.editor "code --wait"
```
_**Using `Notepad++` as your editor**_
```
  # For Windows users:
  $ git config --global core.editor "\"c:\Program Files\Notepad++\notepad++.exe\""
  # or
  $ git config --global core.editor "\"c:\Program Files\Notepad++\notepad++.exe\" %*"
```
_**Test Git Default Editor**_
```
  $ git config --global -e
```

---
#### References:
1. https://git-scm.com/docs/git-config  
1. https://help.github.com/articles/associating-text-editors-with-git/  
1. http://www.sublimetext.com/docs/3/osx_command_line.html  
1. https://stackoverflow.com/questions/10564/how-can-i-set-up-an-editor-to-work-with-git-on-windows
1. https://stackoverflow.com/questions/20195304/how-do-i-update-the-password-for-git
