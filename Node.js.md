* [docs](https://nodejs.org/en/docs/)

# Install
* https://github.com/nvm-sh/nvm


# Server Management
- https://www.npmjs.com/package/pm2
- https://www.npmjs.com/package/serve
- https://www.npmjs.com/package/nodemon


# Run
```bash
# curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
# nvm install 17
# ufw allow <Port>
# npm i -g pm2
# cd <Project path>
# npm i
# pm2 start npm --name "<Name>" -- start
# pm2 save
```

- https://stackoverflow.com/questions/49997987/where-is-the-profile-file-on-mac

```zsh
% echo $SHELL
% vim ~/.zshrc
```

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
```

```zsh
% source ~/.zshrc
```
