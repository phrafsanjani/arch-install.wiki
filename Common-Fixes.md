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

go to brave://flags/#ozone-platform-hint and choose wayland

# Fixing VLC Black Screen

change the output module to OpenGL, you need to select "all" in options to see the advanced options, and this one is at: preferences->video->output module

source: https://superuser.com/questions/1091199/vlc-not-working-well-black-screen-with-sound-for-videos-while-other-playe