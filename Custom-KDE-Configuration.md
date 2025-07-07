# Installation
```
$ sudo pacman -S plasma-desktop plasma-pa plasma-nm plasma-systemmonitor plasma-firewall plasma-browser-integration kscreen kwalletmanager kwallet-pam bluedevil powerdevil power-profiles-daemon kdeplasma-addons xdg-desktop-portal-kde kde-gtk-config breeze-gtk cups print-manager konsole dolphin ffmpegthumbs kate okular gwenview ark spectacle
```

# Scaling

Go to Display Configuration and change Scale to something else (like 125%)

# Power Management

Go to Advanced Power Settings:

Low level: 20%

Critical level: 10%

Stop charging at: 80%

Start charging once below: 30%

# User Settings

Set Name in Users settings

# Fonts

Change fixed width font to Maple Mono 11pt

# [Disable Bluetooth on Startup](https://wiki.archlinux.org/title/Bluetooth#Default_adapter_power_state)

Edit the `/etc/bluetooth/main.conf` file as root:
```
$ sudo nvim /etc/bluetooth/main.conf
```

Find `#AutoEnable=true`, uncomment it and change it to `false`.

Then reboot.