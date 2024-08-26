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
      <td>Services</td>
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
              <td>brightnessctl</td>
              <td></td>
            </tr>
            <tr>
              <td>powerprofilesctl</td>
              <td></td>
            </tr>
            <tr>
              <td>playerctl</td>
              <td></td>
            </tr>
            <tr>
              <td>bluez</td>
              <td></td>
            </tr>
            <tr>
              <td>bluez-utils</td>
              <td></td>
            </tr>
            <tr>
              <td>pipewire</td>
              <td></td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td>Other Type 2</td>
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
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td>Other Type 3</td>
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
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>
