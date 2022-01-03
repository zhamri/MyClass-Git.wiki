### How to:

_**Listing Your Tags**_  
```diff
+  $ git tag
-  $ git tag --list "v2.7.5*"
   $ git show v2.7.7
```

---
_**Creating Lightweight Tags**_
```diff
  $ git tag <tag_name> 

eg: 
  $ git tag v1.0
```
_**Creating Annotated Tags**_
```
  $ git tag -a <tag_name> -m "<tag_message>"

eg: 
  $ git tag -a v1.0 -m "Version 1.0"
```
_**Tagging Later**_
```
  $ git tag -a <tag_name> <commit_checksum>

eg: 
  $ git tag -a v1.0 9fceb02
```
_**Sharing Tag**_  
```
  $ git push origin <tag_name>

eg:
  $ git push origin v1.0
```
_**Sharing All Tags**_  
```
  $ git push origin --tags
```

---
#### References:  
1. https://git-scm.com/book/en/v2/Git-Basics-Tagging  
1. https://git-scm.com/docs/git-tag
1. https://semver.org/
1. https://github.com/facebook/react
1. https://github.com/microsoft/vscode

