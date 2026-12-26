# Dotfiles instructions

## 1. Homebrew

Install from https://brew.sh/

## 2. Dotfiles

```shell
git init --bare $HOME/.dotfiles
alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
dotfiles config --local status.showUntrackedFiles no
dotfiles remote add origin https://github.com/fshowalter/dotfiles.git
dotfiles fetch origin
dotfiles checkout -b main --track origin/main
```

If checkout says files would be overwritten, move them aside and run it again.

## 3. Packages

```shell
/opt/homebrew/bin/brew bundle --file=$HOME/Brewfile
```

Then open a new terminal to load the new config.

## 4. Node

```shell
fnm install <version>
fnm default <version>
```

## 5. Fonts and terminal theme

```shell
cp ~/.fonts/*.ttf ~/Library/Fonts/
open ~/.terminal-theme/SolarizedDark-patched.terminal
```

## 6. macOS settings

```shell
~/.macos
```

## 7. Claude

https://code.claude.com/docs/en/setup
