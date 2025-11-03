## Full reset (everything back to the last commit)

1. Check status
```
git status
git diff
```

2. Completely reset your working tree (both tracked and untracked changes)
```
git reset --hard HEAD
git clean -fd
```