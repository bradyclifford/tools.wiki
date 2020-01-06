## Squash
Squash all changes on a feature branch up to that of `master`.
```
git reset $(git merge-base master yourBranch)
```