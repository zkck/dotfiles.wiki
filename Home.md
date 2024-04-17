Welcome to my dotfiles wiki!

# Installation

This dotfiles repository is meant to be used as described in the
[ArchWiki](https://wiki.archlinux.org/title/Dotfiles#Tracking_dotfiles_directly_with_Git),
i.e. directly with git. The instructions are given below for convenience.

To install this dotfiles repository, use the following commands:

```bash
git clone --bare https://github.com/zkck/dotfiles $HOME/.dotfiles
alias dotfiles='/usr/bin/git --git-dir="$HOME/.dotfiles/" --work-tree="$HOME"'
dotfiles checkout
dotfiles config --local status.showUntrackedFiles no
```

In case of already having some stock dotfiles which might get overwritten, you
could use `dotfiles checkout -f` which will rewrite the already existing files.

## Dependencies

Below is the list of software I use, together with the version that I use it
with. Before using this repository, make sure all of the below is installed.

| Tool                                                | Version                     |
| --------------------------------------------------- | --------------------------- |
| [lazygit](https://github.com/jesseduffield/lazygit) |                             |
| [alacritty](https://github.com/alacritty/alacritty) | 0.13.0-dev                  |
| [tmux](https://github.com/tmux/tmux)                | 3.4                         |
| [fish](https://github.com/fish-shell/fish-shell)    | 3.6.1                       |
| [zoxide](https://github.com/ajeetdsouza/zoxide)     | 0.9.2                       |
| [neovim](https://github.com/neovim/neovim)          | v0.10.0-dev-2543+gade1b12f4 |

If you don't use NeoVim, the terminal setup works without it, you'll just have
an additional `~/config/` folder and a `fish` abbreviation.

# Usage

## Opening the current directory in lazygit

The tmux configuration includes a binding for opening the directory of the
current pane in lazygit with `ctrl-b` then `g`. Works anywhere, whether you're
in NeoVim or still in the shell.

![](images/lazygit.png)

## Changing directory with zoxide

Run the `zi` command in your shell.

![](images/zoxide.png)

## Edit current shell command with Vim

Type `alt-e` when in your shell.
