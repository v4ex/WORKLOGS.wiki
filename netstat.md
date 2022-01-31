- https://www.cyberciti.biz/faq/what-process-has-open-linux-port/
- https://www.tecmint.com/find-out-which-process-listening-on-a-particular-port/
- https://stackoverflow.com/questions/3855127/find-and-kill-process-locking-port-3000-on-mac

```zsh
% netstat -anpv tcp | grep <port>
```