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
# for kickstart.nvim
dotfiles submodule update --init --recursive
```

In case of already having some stock dotfiles which might get overwritten, you
could use `dotfiles checkout -f` which will rewrite the already existing files.

## Dependencies

You can setup all dependencies with the Nix Flake provided in `nix/`. Make sure
you have [Nix](https://nixos.org/download/#nix-install-linux) installed, then
simply run the following command from your home directory:

```bash
nix develop ./nix/
```

This enters the Nix `devShell` with tmux as starting point. Enjoy!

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
