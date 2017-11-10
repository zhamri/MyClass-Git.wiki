### How to:

_**List Your Tags**_  
```diff
+  $ git tag
-  $ git tag --list "v2.7.5*"
   $ git show v2.7.7
```
_**Create lightweight Tags**_
```
  $ git tag <tag_name> 

eg: 
  $ git tag v1.0
```
_**Create annotated Tags**_
```
  $ git tag -a <tag_name> -m "<tag_message>"

eg: 
  $ git tag -a v1.0 -m "Version 1.0"
```
_**Tag later**_
```
  $ git tag -a <tag_name> <commit_checksum>

eg: 
  $ git tag -a v1.0 9fceb02
```

---
#### References: