### Install from source

_tbd_

### Archlinux
Use this command in the terminal:
``` bash
pacman -S spectrwm
```
### Nixos
Add these lines to your `/etc/nixos/configuration.nix` file:
```
# Enable the X11 window system (in case you don't have this already)
services.xserver.enable = true;

# Enable spectrwm tiling window manager
services.xserver.windowManager.spectrwm.enable = true;
```
### macOS
Please see [here](https://github.com/conformal/spectrwm/wiki/OSX)