Welcome to the zsh vcsh wiki!

bootstrap for macOS with zsh

```
brew install coreutils rbenv pygments vcsh
mkdir ~/bin
ln -sf `brew --prefix`/opt/coreutils/bin/gls ~/bin/ls
git clone https://github.com/scopatz/nanorc.git ~/.nano
ln -sf ~/.nano/nanorc .nanorc
vcsh clone https://github.com/jhgorse/zsh
```

