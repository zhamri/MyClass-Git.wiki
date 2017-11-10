### How to:

_**Check Git Version**_  
`$ git version`

_**Check Git Status**_  
`$ git status`  
`$ git status --short`  
`$ git status --long`   

---
_**Getting Help**_ 
```
  $ git help <verb>

eg:
  $ git help config
```

_**Create New Git Local Repository**_
```diff
  $ git init <repository_name>

eg:
+ $ git init demo
- $ git init . 
```

_**Add New File(s) to Local Repository**_
```diff
  $ git add <file_name>

eg:
+ $ git add README.md
- $ git add .
+ $ git add *.java
```
_**Commit Changes**_
```
  $ git commit -m "<commit_message>"

eg:
  $ git commit -m "Version 1.0"
```
_**Amending Your Last Commit**_
```
  $ git commit -m 'initial commit'
  $ git add forgotten_file.java
  $ git commit --amend
```

_**Clone an Existing Repository**_
```
  $ git git clone <url>

eg:
  $ git clone https://github.com/zhamri/MyClass-Git.git
```

---
#### References:
https://git-scm.com/docs/git  
https://git-scm.com/docs/git-log  
https://git-scm.com/docs/git-help  
https://git-scm.com/docs/git-init  
https://git-scm.com/docs/git-add  
https://git-scm.com/docs/git-commit  

