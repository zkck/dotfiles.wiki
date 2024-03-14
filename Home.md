Welcome to my dotfiles wiki!

# Installation

This dotfiles repository is meant to be used as described in the [https://wiki.archlinux.org/title/Dotfiles#Tracking_dotfiles_directly_with_Git](ArchWiki), i.e. directly with git. The instructions are given below for convenience.

To install this dotfiles repository, use the following commands:

```bash
git clone --bare https://github.com/zkck/dotfiles $HOME/.dotfiles
alias dotfiles='/usr/bin/git --git-dir="$HOME/.dotfiles/" --work-tree="$HOME"'
dotfiles checkout
dotfiles config --local status.showUntrackedFiles no
```

In case of already having some stock dotfiles which might get overwritten, you could use `dotfiles checkout -f` which will rewrite the already existing files.

## Dependencies

TODO