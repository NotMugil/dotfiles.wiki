## Execution

Download the install.sh script using `curl` or `wget`, and ensure that you have write and execute permissions for the script.

```shell
curl -O install.sh https://raw.githubusercontent.com/NotMugil/dotfiles/main/install.sh
```
```shell
wget install.sh https://raw.githubusercontent.com/NotMugil/dotfiles/main/install.sh
```
<br>

Once you have downloaded the installation script and set execution permission, you can execute it with the following command: 

```shell 
chmod +x install.sh
```

<br>

> [!CAUTION]
> Do not run the script as sudo or root user

<br>

Now the install script can be executed in different modes,

- for full installation of hyprland with configs
```shell
./install.sh
```

- for base installation without configs
```shell
./install.sh -b
```

- for just restoring config files
```shell
./install.sh -c
```

- for enabling system services (will be done in both full installation and base installation)
```shell
./install.sh -s
```
### Manual Installation Guide

> **Warning:**  
This guide is for installing my dotfiles on Arch Linux and Arch-based distributions. For other systems, install the equivalent packages using your OS's package manager.

1. **Install Hyprland (git version):**
   ```bash
   yay -Sy hyprland-git
   ```

2. **Install Required Dependencies:**
   ```bash
   pacman -S kitty nano git rofi-wayland swaync swaync waybar playerctl mpv grim slurp \
   cliphist wl-clipboard pavucontrol hyprlock nwg-look blueman bluez bluez-utils \
   dictd pamixer brightnessctl thunar ranger python-ranger-fm python-pillow imv \
   tumbler webp-pixbuf-loader totem evince ffmpegthumbnailer pacman-contrib btop \
   nvtop fastfetch neovim nm-connection-editor xdg-desktop-portal-hyprland zsh \
   unzip zsh swww hypridle 
   ```

   ```bash
   yay -Sy cava hyprpicker wl-clip-persist-git wlogout jamesdsp anyrun  \
   catppuccin-gtk-theme-mocha nerd-fonts-sf-mono 
   ```

   ```bash
   pacman -S ttf-nerd-fonts-symbols ttf-nerd-fonts-symbols-mono ttf-space-mono-nerd \
   noto-fonts-cjk noto-fonts-emoji
   ```

3. **Install Dotfiles:**
   ```bash
   git clone --depth=1 https://github.com/NotMugil/dotfiles.git && cd dotfiles
   cp -r .config/* ~/.config/
   cp -r .zshenv ~/
   ```

Congratulations! Your configurations are now installed! 🎉

<br>

## Packages list
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Packages</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Shell</td>
      <td>
        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Usage</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>zsh</td>
              <td>Shell</td>
            </tr>
            <tr>
              <td>eza</td>
              <td>Alternative to ls</td>
            </tr>
            <tr>
              <td>oh-my-zsh</td>
              <td>Plugin manager for zsh</td>
            </tr>
            <tr>
              <td>starship</td>
              <td>Custom prompts for zsh</td>
            </tr>
            <tr>
              <td>fastfetch</td>
              <td>Fetch tool</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td>Applications</td>
      <td>
        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Usage</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>kitty</td>
              <td>Terminal emulator</td>
            </tr>
            <tr>
              <td>nano</td>
              <td>Text editor</td>
            </tr>
            <tr>
              <td>rofi-wayland</td>
              <td>Application launcher</td>
            </tr>
            <tr>
              <td>swaync</td>
              <td>Notification daemon</td>
            </tr>
            <tr>
              <td>waybar</td>
              <td>Status bar for Wayland</td>
            </tr>
            <tr>
              <td>playerctl</td>
              <td>Media player control</td>
            </tr>
            <tr>
              <td>mpv</td>
              <td>Media player</td>
            </tr>
            <tr>
              <td>grim</td>
              <td>Screenshot utility</td>
            </tr>
            <tr>
              <td>slurp</td>
              <td>Selection tool for screenshots</td>
            </tr>
            <tr>
              <td>cliphist</td>
              <td>Clipboard manager</td>
            </tr>
            <tr>
              <td>wl-clipboard</td>
              <td>Clipboard utilities for Wayland</td>
            </tr>
            <tr>
              <td>pavucontrol</td>
              <td>PulseAudio volume control</td>
            </tr>
            <tr>
              <td>hyprlock</td>
              <td>Screen locker</td>
            </tr>
            <tr>
              <td>nwg-look</td>
              <td>Theme and icon manager for Wayland</td>
            </tr>
            <tr>
              <td>blueman</td>
              <td>Bluetooth manager</td>
            </tr>
            <tr>
              <td>bluez</td>
              <td>Bluetooth protocol stack</td>
            </tr>
            <tr>
              <td>bluez-utils</td>
              <td>Bluetooth utilities</td>
            </tr>
            <tr>
              <td>dictd</td>
              <td>Dictionary server</td>
            </tr>
            <tr>
              <td>pamixer</td>
              <td>PulseAudio mixer</td>
            </tr>
            <tr>
              <td>brightnessctl</td>
              <td>Brightness control</td>
            </tr>
            <tr>
              <td>thunar</td>
              <td>File manager</td>
            </tr>
            <tr>
              <td>ranger</td>
              <td>Console file manager</td>
            </tr>
            <tr>
              <td>python-ranger-fm</td>
              <td>Python bindings for Ranger</td>
            </tr>
            <tr>
              <td>python-pillow</td>
              <td>Python Imaging Library</td>
            </tr>
            <tr>
              <td>imv</td>
              <td>Image viewer</td>
            </tr>
            <tr>
              <td>tumbler</td>
              <td>Thumbnail generator</td>
            </tr>
            <tr>
              <td>totem</td>
              <td>Video player</td>
            </tr>
            <tr>
              <td>evince</td>
              <td>Document viewer</td>
            </tr>
            <tr>
              <td>ffmpegthumbnailer</td>
              <td>Thumbnail generator for video files</td>
            </tr>
            <tr>
              <td>btop</td>
              <td>System monitor</td>
            </tr>
            <tr>
              <td>nvtop</td>
              <td>GPU monitoring</td>
            </tr>
            <tr>
              <td>fastfetch</td>
              <td>System information tool</td>
            </tr>
            <tr>
              <td>neovim</td>
              <td>Text editor</td>
            </tr>
            <tr>
              <td>nm-connection-editor</td>
              <td>Network manager editor</td>
            </tr>
            <tr>
              <td>xdg-desktop-portal-hyprland</td>
              <td>Desktop portal for Hyprland</td>
            </tr>
            <tr>
              <td>unzip</td>
              <td>Archive extraction tool</td>
            </tr>
            <tr>
              <td>cava</td>
              <td>Audio visualizer</td>
            </tr>
            <tr>
              <td>hyprpicker</td>
              <td>Color picker for Wayland</td>
            </tr>
            <tr>
              <td>wl-clip-persist-git<sup>aur</sup></td>
              <td>Clipboard history manager</td>
            </tr>
            <tr>
              <td>wlogout<sup>aur</sup></td>
              <td>Wayland logout utility</td>
            </tr>
            <tr>
              <td>jamesdsp<sup>aur</sup></td>
              <td>DSP effects for audio</td>
            </tr>
            <tr>
              <td>anyrun<sup>aur</sup></td>
              <td>Security analysis tool</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td>Fonts</td>
      <td>
        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Usage</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>ttf-nerd-fonts-symbols</td>
              <td>Nerd Fonts Symbols</td>
            </tr>
            <tr>
              <td>ttf-nerd-fonts-symbols-mono</td>
              <td>Nerd Fonts Symbols (Monospace)</td>
            </tr>
            <tr>
              <td>ttf-space-mono-nerd</td>
              <td>Space Mono Nerd Font</td>
            </tr>
            <tr>
              <td>noto-fonts-cjk</td>
              <td>Noto Fonts for CJK Characters</td>
            </tr>
            <tr>
              <td>noto-fonts-emoji</td>
              <td>Noto Fonts for Emojis</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td>System Utilities</td>
      <td>
        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Usage</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>pacman-contrib</td>
              <td>Pacman utilities</td>
            </tr>
            <tr>
              <td>python-pillow</td>
              <td>Python Imaging Library</td>
            </tr>
            <tr>
              <td>xdg-desktop-portal-hyprland</td>
              <td>Desktop portal for Hyprland</td>
            </tr>
            <tr>
              <td>swww</td>
              <td>Simple Wayland wallpaper setter</td>
            </tr>
            <tr>
              <td>hypridle</td>
              <td>Idle detection for Hyprland</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td>Themes and Icon Packs</td>
      <td>
        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Usage</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>catppuccin-gtk-theme-mocha</td>
              <td>GTK theme</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>
