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

| Situation                           | Command                                   |
| ----------------------------------- | ----------------------------------------- |
| Undo uncommitted changes (all)      | `git restore .`                           |
| Undo uncommitted changes (one file) | `git restore filename`                    |
| Undo staged + unstaged changes      | `git restore --staged . && git restore .` |
| Fully reset to last commit          | `git reset --hard HEAD`                   |
