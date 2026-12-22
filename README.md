# DotFiles

## Requirements

* git
* python3
* ansible (see http://docs.ansible.com/ansible/intro_installation.html)


## Overview
Configuration files for editors and other UNIX tools. This is to make it easier to setup programming environment for me. Actually it is a  [mokevnin/dotfiles](https://github.com/mokevnin/dotfiles) fork.

## New Mac setup

Install Homebrew and clone this repo to a location you plan to keep. Run these commands from its root:

```sh
brew bundle install --no-upgrade
git config --local core.hooksPath .githooks
make
```

`make` installs Oh My Zsh if needed and links `~/.zshrc`. The add-on and editor playbooks are older standalone setups. To use the shared Git ignore rules, set `core.excludesFile` to `"$PWD/files/gitignore_global"` in your global Git config after checking for an existing value.

The [Gitleaks](https://github.com/gitleaks/gitleaks) pre-commit hook scans staged changes and redacts detected values in its output. It also refuses to commit `.zshrc.local` even if it is force-added. Enable the hook in each clone.

## Zsh and private settings

The shared Zsh config lives in `files/zshrc`. It loads Oh My Zsh and local tool integrations when installed. Keep API credentials, work-specific paths, and host shortcuts in `${ZDOTDIR:-$HOME}/.zshrc.local`, which loads at the end of startup. Keep that file private with mode `600`.

On an existing machine, back up your current `.zshrc` and move any private settings you still need into `.zshrc.local` before replacing it. Copy `.zshrc.local` separately to the new Mac over a private channel or recreate its settings there from your password manager.

If Oh My Zsh is already installed or you use a custom `ZDOTDIR`, you can link the shared config manually from the repository root after moving the original out of the way.

```sh
ln -s "$PWD/files/zshrc" "${ZDOTDIR:-$HOME}/.zshrc"
```

For the default `~/.zshrc` location, you can also run `ansible-playbook dotfiles.yml -i local --tags zsh`. The Zsh task refuses to replace an existing regular file.

If you install RVM, you can also link `files/zlogin` to `${ZDOTDIR:-$HOME}/.zlogin` to load RVM in login shells. If you already have a `.zlogin`, merge the RVM block into it.
