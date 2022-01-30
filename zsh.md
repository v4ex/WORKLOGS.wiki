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

### Pipe `rm`
- https://stackoverflow.com/questions/20307299/linux-why-cant-i-pipe-find-result-to-rm

by `xargs`
