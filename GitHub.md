https://github.com/django/.github

# macOS Shortcuts
1. Tab indent in Editor `Control + Option + Tab`


# Hack

## 1. List Collaborators
https://stackoverflow.com/questions/37495745/how-can-i-get-the-number-of-collaborators-in-someone-elses-github-repository

`https://github.com/<owner>/<repo>/issues/show_menu_content?partial=issues/filters/authors_content`


# Sign Commit

## SSH

### `~/.ssh/config`
```
Host github.com
	Port 22
		User git
			IdentityFile ~/.ssh/<Email>/<Private Key>
			IdentitiesOnly yes
			TCPKeepAlive yes
```

### `../<Repository>/.git/config`
```
[core]
	sshCommand = ssh -i ~/.ssh/<Email>/<Private Key>
[user]
	name = <Name>
	email = <Email>
	signiingkey = <GPG Secret Key ID>
[commit]
	gpgSign = true
[tag]
	gpgSign = true
```

```zsh
% gpg -K
```


## GPG
- https://docs.releng.linuxfoundation.org/en/latest/gpg.html
- https://makandracards.com/makandra-orga/37763-gpg-extract-private-key-and-import-on-different-machine
- https://superuser.com/questions/520980/how-to-force-gpg-to-use-console-mode-pinentry-to-prompt-for-passwords

```zsh
% gpg --import <Private Key>
```

```zsh
% brew install gpg-agent
```

```zsh
% echo "use-agent" > ~/.gnupg/gpg.conf

% cat > ~/.gnupg/gpg-agent.conf << EOF
use-standard-socket
enable-ssh-support
default-cache-ttl 600
max-cache-ttl 7200
pinentry-program /usr/local/bin/pinentry-tty
EOF

% killall gpg-agent
```

### UI Passphrase Input

```zsh
% brew install gpg-agent pinentry-mac
```

```zsh
% echo "use-agent" > ~/.gnupg/gpg.conf

% cat > ~/.gnupg/gpg-agent.conf << EOF
use-standard-socket
enable-ssh-support
default-cache-ttl 600
max-cache-ttl 7200
pinentry-program /usr/local/bin/pinentry-mac
EOF

% killall gpg-agent
```
