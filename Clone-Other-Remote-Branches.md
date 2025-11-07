## Clone Other Remote Branches

### 1. Check what remote branches exist
```
git branch -r
```
You’ll see something like:
```
origin/HEAD -> origin/master
origin/master
origin/tutorial-1
origin/tutorial-2
```

### 2. Checkout one of them locally
```
git checkout -b tutorial-1 origin/tutorial-1
```
>→ This creates a local branch called tutorial-1 that tracks the remote origin/tutorial-1.

### 3. Verify
```
git branch
```

