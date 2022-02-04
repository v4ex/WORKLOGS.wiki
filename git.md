https://stackoverflow.com/questions/4475457/add-all-files-to-a-commit-except-a-single-file


## Undo the Last Commit
- https://www.git-tower.com/learn/git/faq/undo-last-commit

### Keep Changes
```zsh
$ git reset --soft HEAD~1
```

### Remove Changes
```zsh
$ git reset --hard HEAD~1
```

### When the Last Commit is the Initial Commit
- https://stackoverflow.com/questions/6632191/how-to-revert-initial-git-commit/6637891

```zsh
% git update-ref -d HEAD
```

## Get Detail Error Trace
`$ GIT_TRACE=1 git`


## .gitignore
- https://github.com/github/gitignore

