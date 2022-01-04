https://github.com/django/.github

# Hack

## 1. List Collaborators
https://stackoverflow.com/questions/37495745/how-can-i-get-the-number-of-collaborators-in-someone-elses-github-repository

`https://github.com/<owner>/<repo>/issues/show_menu_content?partial=issues/filters/authors_content`


# SSH

`~/.ssh/config`
```
Host github.com
	Port 22
		User git
			IdentityFile C:\Users\sunli\.ssh\dev@xuwei.li\github.com_ed25519
			IdentitiesOnly yes
			TCPKeepAlive yes
```


# GPG
- https://docs.releng.linuxfoundation.org/en/latest/gpg.html
- https://makandracards.com/makandra-orga/37763-gpg-extract-private-key-and-import-on-different-machine

```zsh
% gpg --import <Private Key>
```