### How to:

_**Show the Stored URLs**_  
`$ git remote`  
`$ git remote -v`

---
_**Adding Remote Repositories**_
```
  $ git remote add <short_name> <url>

eg:
  $ git remote add myclass https://github.com/zhamri/MyClass-Git.git
```

_**Clone an Existing Remote Repository**_
```
  $ git clone <url>

eg:
  $ git clone https://github.com/zhamri/MyClass-Git.git
```
_**Fetching from Your Remotes**_
```
  $ git fetch <remote>

eg:
  $ git fetch origin
```
_**Pulling from Your Remotes**_
```
  $ git pull
```
_**Pushing to Your Remotes**_
```
  $ git push <remote> <branch>

eg:
  $ git push origin master
```
_**Inspecting a Remote**_
```
  $ git remote show <remote>

eg:
  $ git remote show origin
```
_**Renaming and Removing Remotes**_
```
  $ git remote rename stiw3054 stiw3054-RT
  $ git remote remove stiw3054-RT
```
