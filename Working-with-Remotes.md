### How to:

_**Show the Stored URLs**_  
`$ git remote`  
`$ git remote -v`

---
_**Adding Remote Repositories**_
```diff
  $ git remote add <remote_short_name> <url>

eg:
+  $ git remote add origin https://github.com/zhamri/MyClass-Git.git
-  $ git remote add myclass https://github.com/zhamri/MyClass-Git.git
```

_**Clone an Existing Remote Repository**_
```
  $ git clone <url>

eg:
  $ git clone https://github.com/zhamri/MyClass-Git.git
```
_**Fetching from Your Remotes**_
```diff
  $ git fetch <remote_short_name>

eg:
+  $ git fetch origin
-  $ git fetch myclass
```
_**Pulling from Your Remotes**_
```
  $ git pull
```
_**Pushing to Your Remotes**_
```diff
  $ git push <remote_short_name> <branch_name>

eg:
+  $ git push origin master
-  $ git push myclass master
-  $ git push myclass master --tags

  $ git push -u <remote_short_name> <branch_name>

eg:
+  $ git push -u origin master
```
>If you use -u in the command, it will remember your preferences for remote and branch and you can simply use the command git push next time.

_**Inspecting a Remote**_
```diff
  $ git remote show <remote_short_name>

eg:
+  $ git remote show origin
-  $ git remote show myclass
```
_**Renaming Remotes**_
```
  $ git remote rename <old_remote_short_name> <new_remote_short_name>

eg:
  $ git remote rename stiw3054 stiw3054-RT
```
_**Deleting/Removing Remotes**_
```diff
  $ git remote remove <remote_short_name>

+  $ git remote remove stiw3054-RT
-  $ git remote rm stiw3054-RT
```
_**Setting Upstream**_
```
  $ git push --set-upstream <remote_name> <branch_name>

eg:
  $ git push --set-upstream origin master
```

---
#### References:
https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes  
https://help.github.com/articles/removing-a-remote/  
