# Darch Checklist 
This is a document to list the steps needed to install arch and hyprland
This is an opiniated build by me, and meant for experimentation of Arch Linux, Hyprland, and other building blocks of a Desktop Environment (DE).
This repository will also contain dotfiles meant to contain all my opinions on my preferred DE. I still need to figure out how to do this...
This file also lives to document what I have learned as I progress through arch linux and ricing.
Mostly following https://namishh.com/blog/ricing/

<u>TODO/u>
- Figure out a way to source my dotfiles so that this is easily reproducible. 
    - I have no idea where to start with this
- Configure Hyprland for multiple monitors (managing workspaces)
- Configure nvim with lsp's for python, markdown, html, typescript, javascript.
- Configure nvim with plugin for viewing markdown (to preview this document)

## Dotfile Management (Git Bare Repository)

A bare git repo stores only metadata with no working directory - you tell it where to look for files separately. This lets configs stay in their native locations without symlinks.

### Setup

```bash
# Create the bare repo
git init --bare $HOME/.dotfiles

# Create an alias to interact with it
alias dotfiles='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'

# Hide untracked files (otherwise git status shows your entire home dir)
dotfiles config --local status.showUntrackedFiles no

# Add the alias to your shell config (.bashrc or .zshrc)
echo "alias dotfiles='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'" >> ~/.bashrc
```

### Usage

Works just like git, but use `dotfiles` instead:

```bash
# Add config files
dotfiles add ~/.config/hypr/hyprland.conf
dotfiles add ~/.config/ghostty/config

# Commit and push
dotfiles commit -m "add hyprland config"
dotfiles remote add origin <your-repo-url>
dotfiles push -u origin main

# Check status
dotfiles status
```

### On a New Machine

```bash
# Clone as bare repo
git clone --bare <your-repo-url> $HOME/.dotfiles

# Define the alias
alias dotfiles='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'

# Checkout the files into your home directory
dotfiles checkout
```

If checkout fails due to existing files, back them up first or delete them.

## Inspo
- https://github.com/namishh/crystal
- https://github.com/namishh/crystal/tree/aura
- https://www.reddit.com/r/unixporn/comments/1l5ll27/hyprland_i_3_quickshell/ 

## Install Arch Linux
- 100 MB for boot loader
- 4 GB swap space
- The rest is disk space
- Set up arch with a GRUB as the boot loader

## Install Ghostty
- TokyoNight theme was my preference

## Install Hyprland
- Figure out how to disable cursor, without disabling scrolling or touchpad features.

## Install Quick Shell 
- After discovering that my favorite rice is with Quickshell, I don't want to use any of their dot files, but would like to create things from scratch using QS.

## Install Walker 
- I'm not sure about this, but it seems like there are a lot of options with customizing this one.

## Install <browser>
- Currently, I have firefox, but I am exploring other browsers

## Notification Daemon
- For notifications, I haven't figured out what I want to do with this since I don't use notifications often

## Screen Sharing
Not really sure what I need this for, but it says I need it if I want to screen share (thinking discord)
- pipewire
- wireplumber 
- xdg-desktop-portal-hyprland

## File Manager
- I no longer think this is necessary
- yazi seems like a good choice
- nautilus 

## Hyprlock
- Needs a config
- This will be the lockscreen as soon as I startup the machine.

## Wireless
- may make a qt wrapper for this
- nm-applet
- blueberry
- blueberry

## Aesthetics
For the most part, I would like to be minimalist in my setup. 
This setup is specifically for getting to develop as fast as possible with minimal distractions. 

For colors, I plan on implementing something similar to OMARCHY where they create a selection of sensible wallpapers and color schemes.
This will be at the end of my adventure with ricing. Planning an entire DE is time consuming.

### Icons
Options:

- reversal
- whitesur icon theme
- phinger 
-bibata

### Wallpaper
Add some sensible wallpapers, may go for a theme
-swww

### Install starship
Went with a basic configuration, using tokyo night, but I think exploring this a little more to live on the command line is probably best
- configure starship

### Widgets
- Music widget (spotify)
- Calendar widget (can switch between different calendars)
    - Would like to be able to have a sunsama experience for my different tasks
- Wifi
    - I do not know where to go here
- Bluetooth
- Diagnostics (RAM, disk, battery)
- Brightness

### Terminal
- Starship for terminal aesthetics
