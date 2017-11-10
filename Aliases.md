### How to:

_**Create aliases**_  
```
  $ git config --global alias.st status
  $ git config --global alias.last 'log -1 HEAD'
  $ git config --global alias.unstage 'reset HEAD '
```

_**Use aliases**_  
```
  $ git st
  $ git last
  $ git unstage <file_name>
```

---
#### References:
https://git-scm.com/docs/git-config