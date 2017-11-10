### How to:

_**Listing All Aliases**_  
```
  $ git config --get-regexp alias
```
---
_**Creating Aliases**_  
```
  $ git config --global alias.st status
  $ git config --global alias.last 'log -1 HEAD'
  $ git config --global alias.unstage 'reset HEAD '
```
_**Using Aliases**_  
```
  $ git st
  $ git last
  $ git unstage <file_name>
```

---
#### References:
https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases  
https://git-scm.com/docs/git-config  
[Advanced Examples](http://durdn.com/blog/2012/11/22/must-have-git-aliases-advanced-examples/ "Advanced Examples")