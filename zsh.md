# Install zsh
copy `.zshrc` file to `$HOME`
```
sudo apt install zsh zsh-autosuggestions zsh-syntax-highlighting
chsh -s `which zsh`
```

# Install autojump
see [https://github.com/wting/autojump](https://github.com/wting/autojump)

```
sudo apt install autojump
```

## Use autojump in bash
add the following line in `.bashrc`
```
source /usr/share/autojump/autojump.sh on startup
```

## Use autojump in zsh
see .zshrc