# HOWTO

## Count files

### Total files and directories
- https://tldp.org/HOWTO/Bash-Prompt-HOWTO/x700.html
```zsh
% ls -1 | wc -l
```

### Only files
- https://askubuntu.com/questions/811210/how-can-i-make-ls-only-display-files

```zsh
% ls -p1 | grep -v / | wc -l
```

## Delete all files but not directories
- https://stackoverflow.com/questions/246215/how-can-i-generate-a-list-of-files-with-their-absolute-path-in-linux
- https://stackoverflow.com/questions/20307299/linux-why-cant-i-pipe-find-result-to-rm

```zsh
% ls -1dp "$PWD/"**/* | grep -v /$ | xargs rm
```
