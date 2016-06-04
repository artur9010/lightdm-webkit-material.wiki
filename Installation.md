## Arch Linux users (and other Arch based distros like Manjaro, Antergos)
Download from AUR `lightdm-webkit-theme-material-git`
Enable the theme in your `/etc/lightdm/lightdm-webkit2-greeter.conf`
Search for `greeter` section
Set webkit-theme to `material`

## Other GNU/Linux distros (like Ubuntu, Debian, OpenSUSE, Fedora)
Instructions will differ for every distribution:

- Install and enable `lightdm` and `lightdm-webkit2-greeter`
- In the terminal, cd to `/usr/share/lightdm-webkit/themes/`
- Clone this repository (`git clone https://github.com/artur9010/lightdm-webkit-material.git material`)
- Enable the theme in your `/etc/lightdm/lightdm-webkit2-greeter.conf`
- Search for `greeter` section
- Set `webkit-theme` to `material`