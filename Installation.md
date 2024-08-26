  > [!WARNING]
  > This is a step by step guide for installing my dotfiles which is designed based on Arch Linux (and other Arch-based distributions). If you are running any other system, install the following packages with your respective OS's package manager.

## Installation script 

<h4>Download the installation script</h4>
1. Install Using curl

To directly fetch and execute the installation script using `curl`, run the following command in your terminal:

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/NotMugil/dotfiles/main/installer.sh)"
```

2. Install Using wget

To directly fetch and execute the installation script using wget, run the following command in your terminal:

```sh
sh -c "$(wget -O - https://raw.githubusercontent.com/NotMugil/dotfiles/main/installer.sh)"
```

<h4>Running the installation script</h4>
  > [!CAUTION]
  > Do not run the script as sudo or root user

Make sure the `installer.sh` script is executable and run it:
```bash
chmod +x installer.sh
./installer.sh
```

## Manual Installation
  > [!NOTE]
  > Assuming that your AUR helper is [yay.](https://github.com/Jguer/yay)
  > To install yay on your arch based system, follow the instructions mentioned [here.](https://github.com/Jguer/yay?tab=readme-ov-file#installation) 
  1. Installing git version of Hyprland
     
   ```bash
   yay -Sy hyprland-git
   ```

  2. Installing required dependencies     

   ```bash
    pacman -S kitty nano rofi-wayland swaync swaync waybar playerctl mpv grim slurp \
    cliphist wl-clipboard pavucontrol hyprlock nwg-look blueman bluez bluez-utils \
    dictd pamixer brightnessctl thunar ranger python-ranger-fm python-pillow imv \
    tumbler webp-pixbuf-loader totem evince ffmpegthumbnailer pacman-contrib btop \
    nvtop fastfetch neovim nm-connection-editor xdg-desktop-portal-hyprland zsh \
    unzip zsh swww hypridle git eza
   ```

   ```bash
     yay -Sy cava hyprpicker wl-clip-persist-git wlogout jamesdsp anyrun  \
     catppuccin-gtk-theme-mocha nerd-fonts-sf-mono 
   ```

   ```bash
    pacman -S ttf-nerd-fonts-symbols ttf-nerd-fonts-symbols-mono ttf-space-mono-nerd \
    noto-fonts-cjk noto-fonts-emoji
   ```

  3. Finally, Installing the dotfiles
     
  > Cloning the repository into your local system.
  ```bash
    git clone --depth=1 https://github.com/NotMugil/dotfiles.git && cd dotfiles
  ```

  > Copy the configs to their respective directories. Make sure to backup your previous configs if needed. 
  ```bash
    cp -r .config/* ~/.config/
    cp -r .zshenv ~/
  ```

Congratulations, you are done installing the configurations! 🎉 