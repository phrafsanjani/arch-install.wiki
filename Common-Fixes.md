# Brightness and Audio

Brightness is handled by `brightnessctl`:
```
$ brightnessctl set 100+
$ brightnessctl set 100-
```
For volume:
```
$ sudo pacman -S pipewire pipewire-pulse wireplumber
```
To solve problems related to swaywm not detecting F keys for brightness and volume:
```
$ sudo pacman -S sof-firmware
```

# Brave

Go to brave://flags/#ozone-platform-hint and choose wayland

# Fixing VLC Black Screen

Change the output module to OpenGL, you need to select "all" in options to see the advanced options, and this one is at: preferences->video->output module

source: https://superuser.com/questions/1091199/vlc-not-working-well-black-screen-with-sound-for-videos-while-other-playe

# Blinking Screen

Go to Display Configuration in KDE and set Adaptive sync to Never.

# [Disable Bluetooth on Startup](https://wiki.archlinux.org/title/Bluetooth#Default_adapter_power_state)

Edit the `/etc/bluetooth/main.conf` file as root:
```bash
$ sudo nvim /etc/bluetooth/main.conf
```

Find `#AutoEnable=true`, uncomment it and change it to `false`.

Then reboot.

# KDE Connect No Device Found Issue

After configuring `firewalld` (or any other firewall), this issue may occur. For `firewalld`, do the following:
```bash
$ sudo firewall-cmd --permanent --zone=public --add-service=kdeconnect
$ sudo firewall-cmd --reload
```
source: https://userbase.kde.org/KDEConnect#I_have_two_devices_running_KDE_Connect_on_the_same_network.2C_but_they_can.27t_see_each_other