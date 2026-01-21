# DARCH Claude's Guide

A step-by-step guide for installing Arch Linux with Hyprland and building a minimal, development-focused desktop environment.

## Install Arch Linux

### Pre-installation

1. Download the Arch ISO from https://archlinux.org/download/
2. Create bootable USB with `dd` or a tool like Ventoy
3. Boot from USB, select Arch Linux

### Using archinstall (Recommended)

The guided installer handles most complexity:

```bash
archinstall
```

Key selections:
- **Disk configuration**: Use best-effort partition layout
  - 512 MB EFI partition (if UEFI)
  - Remainder as ext4 or btrfs root
  - Swap: Use a swapfile (easier to resize later)
- **Bootloader**: systemd-boot (simpler than GRUB for UEFI systems)
- **Profile**: Minimal (we'll add Hyprland manually)
- **Audio**: pipewire
- **Network**: NetworkManager
- **Additional packages**: `git base-devel`

### Manual Partitioning (If Needed)

```bash
# List disks
lsblk

# Partition with fdisk or cfdisk
cfdisk /dev/nvme0n1

# Create:
# - 512M EFI System partition
# - Remainder Linux filesystem

# Format
mkfs.fat -F32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2

# Mount
mount /dev/nvme0n1p2 /mnt
mount --mkdir /dev/nvme0n1p1 /mnt/boot

# Install base system
pacstrap -K /mnt base linux linux-firmware

# Generate fstab
genfstab -U /mnt >> /mnt/etc/fstab

# Chroot and configure
arch-chroot /mnt
```

### Post-installation

```bash
# Enable services
systemctl enable NetworkManager
systemctl enable bluetooth

# Create user
useradd -m -G wheel david
passwd david

# Enable sudo for wheel group
EDITOR=nvim visudo
# Uncomment: %wheel ALL=(ALL:ALL) ALL

# Reboot
exit
reboot
```

## Install Hyprland

### Base Installation

```bash
# Install Hyprland and essentials
sudo pacman -S hyprland xdg-desktop-portal-hyprland qt5-wayland qt6-wayland
```

### Essential Companion Packages

```bash
sudo pacman -S \
    hypridle \      # Idle daemon (triggers lock on timeout)
    hyprlock \      # Lock screen
    hyprpaper \     # Wallpaper (alternative: swww)
    wl-clipboard \  # Clipboard support
    grim \          # Screenshots
    slurp \         # Region selection
    brightnessctl \ # Brightness control
    playerctl       # Media controls
```

### Starting Hyprland

Add to `~/.bash_profile` or `~/.zprofile`:

```bash
if [ -z "$DISPLAY" ] && [ "$XDG_VTNR" = 1 ]; then
    exec Hyprland
fi
```

### Basic Configuration

Config location: `~/.config/hypr/hyprland.conf`

```bash
# Monitor setup (get names with: hyprctl monitors)
monitor = eDP-1, 1920x1080@60, 0x0, 1
monitor = HDMI-A-1, 1920x1080@60, 1920x0, 1

# Workspace assignments
workspace = 1, monitor:eDP-1
workspace = 2, monitor:eDP-1
workspace = 6, monitor:HDMI-A-1
workspace = 7, monitor:HDMI-A-1

# Input settings
input {
    kb_layout = us
    follow_mouse = 1
    sensitivity = 0
    accel_profile = flat
    touchpad {
        natural_scroll = true
        disable_while_typing = true
    }
}

# Appearance
general {
    gaps_in = 5
    gaps_out = 10
    border_size = 2
    col.active_border = rgba(7aa2f7ff)
    col.inactive_border = rgba(414868ff)
}

decoration {
    rounding = 8
    blur {
        enabled = true
        size = 8
        passes = 2
    }
}

# Autostart
exec-once = hypridle
exec-once = hyprpaper
exec-once = nm-applet --indicator

# Key bindings
$mod = SUPER

bind = $mod, Return, exec, ghostty
bind = $mod, Q, killactive
bind = $mod, D, exec, walker
bind = $mod, F, fullscreen
bind = $mod, Space, togglefloating

# Workspaces
bind = $mod, 1, workspace, 1
bind = $mod, 2, workspace, 2
bind = $mod SHIFT, 1, movetoworkspace, 1
bind = $mod SHIFT, 2, movetoworkspace, 2

# Screenshots
bind = , Print, exec, grim - | wl-copy
bind = SHIFT, Print, exec, grim -g "$(slurp)" - | wl-copy
```

## Terminal

### Ghostty (Recommended)
Fast GPU-accelerated terminal with good defaults.

```bash
# Install from AUR
yay -S ghostty
```

Config: `~/.config/ghostty/config`
```
theme = tokyonight
font-family = JetBrainsMono Nerd Font
font-size = 12
window-padding-x = 10
window-padding-y = 10
```

### Alternatives
- **kitty** - Feature-rich, good image support
- **foot** - Minimal, fast, Wayland-native
- **alacritty** - Simple, well-documented

## Shell Prompt

### Starship (Recommended)
Cross-shell, fast, customizable.

```bash
sudo pacman -S starship
```

Add to `~/.bashrc` or `~/.zshrc`:
```bash
eval "$(starship init bash)"
```

Config: `~/.config/starship.toml`
```toml
palette = "tokyonight"

[palettes.tokyonight]
foreground = "#c0caf5"
blue = "#7aa2f7"
green = "#9ece6a"
red = "#f7768e"

[character]
success_symbol = "[❯](blue)"
error_symbol = "[❯](red)"

[directory]
style = "blue"
truncation_length = 3

[git_branch]
style = "green"
```

## Application Launcher

### Walker (Your Choice)
Wayland-native, highly customizable.

```bash
yay -S walker
```

### Alternatives
- **rofi-wayland** - More themes available, well-documented
- **fuzzel** - Minimal, fast
- **wofi** - Simple, GTK-based

## Notification Daemon

### mako (Recommended for Minimal Setup)
Lightweight, simple configuration.

```bash
sudo pacman -S mako
```

Config: `~/.config/mako/config`
```ini
font=JetBrainsMono Nerd Font 10
background-color=#1a1b26
text-color=#c0caf5
border-color=#7aa2f7
border-radius=8
default-timeout=5000
```

Add to Hyprland autostart:
```bash
exec-once = mako
```

### Alternatives
- **dunst** - More features, extensive customization
- **swaync** - Notification center with history

## Status Bar / Widgets

### Quick Shell (Your Choice)
QML-based, highly customizable, modern.

Good for building from scratch if you want full control.

### Alternatives
- **waybar** - Most popular, JSON config, many modules
- **AGS (Aylur's GTK Shell)** - JavaScript/TypeScript, excellent documentation
- **eww** - Yuck config language, widget-focused

### Waybar Quick Start

```bash
sudo pacman -S waybar
```

Config: `~/.config/waybar/config`
```json
{
    "layer": "top",
    "modules-left": ["hyprland/workspaces"],
    "modules-center": ["clock"],
    "modules-right": ["pulseaudio", "network", "battery"],
    "clock": {
        "format": "{:%H:%M}"
    },
    "battery": {
        "format": "{icon} {capacity}%",
        "format-icons": ["", "", "", "", ""]
    }
}
```

## Lock Screen

### hyprlock (Recommended)
Native Hyprland lock screen.

```bash
sudo pacman -S hyprlock hypridle
```

Config: `~/.config/hypr/hyprlock.conf`
```
background {
    path = ~/.config/hypr/wallpaper.png
    blur_passes = 2
}

input-field {
    size = 250, 50
    outline_thickness = 2
    outer_color = rgba(7aa2f7ff)
    inner_color = rgba(1a1b26ff)
    font_color = rgba(c0caf5ff)
    fade_on_empty = false
    placeholder_text =
    position = 0, -100
    halign = center
    valign = center
}
```

Config: `~/.config/hypr/hypridle.conf`
```
listener {
    timeout = 300
    on-timeout = hyprlock
}

listener {
    timeout = 600
    on-timeout = hyprctl dispatch dpms off
    on-resume = hyprctl dispatch dpms on
}
```

## File Manager

### yazi (Recommended)
Terminal-based, fast, vim keybindings, image previews.

```bash
sudo pacman -S yazi ffmpegthumbnailer unarchiver jq poppler fd ripgrep fzf
```

Fits the keyboard-driven workflow perfectly.

### Alternatives
- **lf** - Simpler, also terminal-based
- **nautilus** - GUI, GNOME file manager (heavier)
- **thunar** - GUI, lighter than nautilus

## Browser

### Zen Browser (Recommended)
Firefox fork, minimal UI, privacy-focused, popular in ricing community.

```bash
yay -S zen-browser-bin
```

### Alternatives
- **Firefox** - Solid default, extensive customization with userChrome.css
- **qutebrowser** - Vim keybindings, keyboard-driven
- **Brave** - Chromium-based, built-in ad blocking

## Wallpaper

### swww (Your Choice)
Animated wallpaper transitions, efficient.

```bash
yay -S swww
```

Usage:
```bash
# Start daemon
swww init

# Set wallpaper
swww img ~/wallpapers/tokyo.png --transition-type grow
```

### Alternatives
- **hyprpaper** - Native Hyprland, simpler, no animations
- **swaybg** - Basic, lightweight

## Screen Sharing

Required for Discord, video calls, etc.

```bash
sudo pacman -S pipewire wireplumber xdg-desktop-portal-hyprland
```

For screen sharing in browsers, you may need:
```bash
sudo pacman -S xdg-desktop-portal-gtk
```

## Network / Bluetooth

### Network
```bash
sudo pacman -S networkmanager nm-applet
sudo systemctl enable --now NetworkManager
```

Add to Hyprland autostart:
```bash
exec-once = nm-applet --indicator
```

### Bluetooth
```bash
sudo pacman -S bluez bluez-utils blueman
sudo systemctl enable --now bluetooth
```

Add to Hyprland autostart:
```bash
exec-once = blueman-applet
```

**Note:** blueberry is another option but blueman has better Wayland support.

## Audio

### pipewire (Recommended)
Modern audio server, handles both audio and video streams.

```bash
sudo pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber pavucontrol
```

pavucontrol provides a GUI for audio management.

## Aesthetics

### Color Scheme
**TokyoNight** - Your choice, excellent support across applications.

Key colors:
```
background: #1a1b26
foreground: #c0caf5
blue:       #7aa2f7
green:      #9ece6a
red:        #f7768e
purple:     #bb9af7
```

### Fonts

```bash
sudo pacman -S ttf-jetbrains-mono-nerd noto-fonts noto-fonts-emoji
```

- **JetBrains Mono Nerd Font** - Coding, terminal
- **Noto Sans** - UI elements
- **Noto Color Emoji** - Emoji support

### Icons

```bash
yay -S papirus-icon-theme
```

Alternatives:
- **reversal** (your choice)
- **whitesur-icon-theme** (your choice)
- **bibata-cursor-theme** - For cursor

### GTK Theme

```bash
yay -S tokyonight-gtk-theme-git
```

Set in `~/.config/gtk-3.0/settings.ini`:
```ini
[Settings]
gtk-theme-name=tokyonight
gtk-icon-theme-name=Papirus-Dark
gtk-cursor-theme-name=Bibata-Modern-Classic
```

## Editor

### Neovim (Your Choice)
For your TODO items (LSP setup):

```bash
sudo pacman -S neovim
```

Consider a preconfigured distribution to start:
- **LazyVim** - Modern, lazy.nvim based
- **AstroNvim** - Feature-rich, good defaults
- **NvChad** - Fast, minimal

Or configure from scratch with lazy.nvim and:
- **nvim-lspconfig** - LSP configurations
- **mason.nvim** - LSP/formatter installer
- **nvim-treesitter** - Syntax highlighting
- **markdown-preview.nvim** - Markdown preview (your TODO)

## Summary: Minimal Install Commands

```bash
# Core
sudo pacman -S hyprland xdg-desktop-portal-hyprland hypridle hyprlock

# Terminal & Shell
sudo pacman -S ghostty starship

# Utilities
sudo pacman -S wl-clipboard grim slurp brightnessctl playerctl

# Apps
sudo pacman -S yazi neovim

# Notifications
sudo pacman -S mako

# Network/Bluetooth
sudo pacman -S networkmanager nm-applet bluez bluez-utils blueman

# Audio
sudo pacman -S pipewire pipewire-pulse wireplumber pavucontrol

# Fonts & Theming
sudo pacman -S ttf-jetbrains-mono-nerd noto-fonts noto-fonts-emoji

# AUR packages (with yay)
yay -S walker swww zen-browser-bin tokyonight-gtk-theme-git papirus-icon-theme
```
