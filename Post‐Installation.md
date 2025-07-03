Enable and start the time synchronization service:
```
$ timedatectl set-ntp true
```
If we don't `swapoff` the swapfile, we get this error:
```
umount: /mnt/swap: target is busy.
```
Reboot the system, and remove the Arch Linux install USB. You should be prompted to enter a password for your encrypted partition before logging in! If not, something in the process didn’t go quite right (e.g. UUID wasn’t typed correctly). With the install USB, you can remount all the partitions and arch-chroot to fix this.
# Connecting to Wireless Internet
Get the name:
```
$ ip link
$ ip link set <interface> up
$ nmcli device wifi list
$ nmcli device wifi connect <SSID> password <password>
```
We’re now going to set up `snapper`:
```
$ sudo pacman -S snapper
```
When we create a snapshot configuration with snapper, it will also create a subvolume and folder called `/.snapshots`, even though we created the snapshots subvolume mounted on `/.snapshots` earlier. To remedy this we will:
Unmount our snapshots subvolume mounted at `/.snapshots` and delete the `/.snapshots` folder:
```
$ sudo umount /.snapshots
$ sudo rm -r /.snapshots
```
Create our snapper config and let `snapper` do its weird thing:
```
$ sudo snapper -c root create-config /
```
Confirm that snapper did its weird thing and delete the newly created subvolume and folder.
````
$ sudo btrfs subvolume list /
$ sudo btrfs subvolume delete /.snapshots
````
Here's how it's done in VM:

![img4](https://github.com/user-attachments/assets/c17f54c5-fa2e-49f4-bd09-7d054e420a05)


Recreate the folder and remount it to our snapshots subvolume:
```
$ sudo mkdir /.snapshots
$ sudo mount -a
```
Change frequency to that listed on the Snapper wiki page by editing `/etc/snapper/configs/root`:
```
# limits for timeline cleanup
TIMELINE_MIN_AGE="1800"
TIMELINE_LIMIT_HOURLY="5"
TIMELINE_LIMIT_DAILY="7"
TIMELINE_LIMIT_WEEKLY="0"
TIMELINE_LIMIT_QUARTERLY="0"
TIMELINE_LIMIT_MONTHLY="0"
TIMELINE_LIMIT_YEARLY="0"
```
Enable the snapper services:
```
$ sudo systemctl enable --now snapper-timeline.timer
$ sudo systemctl enable --now snapper-cleanup.timer
```
If on an SSD and you are able to run TRIM (see previous sections), run:
```
$ sudo systemctl enable fstrim.timer
```
Edit `/etc/mkinitcpio.conf` and add `grub-btrfs-overlayfs` to the end of `HOOKS`, and then regenerate your `initramfs`. We did something like this earlier. This step enables booting from our snapshots from GRUB.
```
$ sudo pacman -S grub-btrfs
$ sudo mkinitcpio -P
```
# Connect to VM via SSH
To connect via ssh after installation, make sure the `sshd` daemon is active:
```
$ systemctl status sshd
```
and if not, activate it:
```
$ sudo systemctl start sshd
```
Then on the local machine (not the VM), run:
```
$ ssh -p 2522 <user>@127.0.0.1
```

# Installing AUR Helper

```
$ sudo pacman -S --needed git base-devel && git clone https://aur.archlinux.org/yay.git && cd yay && makepkg -si
$ cd .. && rm -rf yay
```
# Backing Up `/boot`
We need `rsync`:
```
$ yay -S rsync
```
Our BTRFS snapshots will not backup `/boot` as it is on a different partition. If an update to a newer kernel version causes instability, we will want to restore the older kernel image. Create the folder `/etc/pacman.d/hooks` and in it, create a first hook which will sync `/boot` before a kernel update.
```
$ sudo mkdir /etc/pacman.d/hooks
$ sudo nvim /etc/pacman.d/hooks/55-bootbackup_pre.hook
```
and add:
```
[Trigger]
Operation = Upgrade
Operation = Install
Operation = Remove
Type = Path
Target = usr/lib/modules/*/vmlinuz

[Action]
Depends = rsync
Description = Backing up pre /boot...
When = PreTransaction
Exec = /usr/bin/bash -c 'rsync -a --mkpath --delete /boot/ "/.bootbackup/$(date +%Y_%m_%d_%H.%M.%S)_pre"/'
```
Duplicate this hook and name it `95-bootbackup_post.hook`, this time to copy the new kernel after updating.
```
$ sudo cp /etc/pacman.d/hooks/55-bootbackup_pre.hook /etc/pacman.d/hooks/95-bootbackup_post.hook
$ sudo nvim /etc/pacman.d/hooks/95-bootbackup_post.hook
````
And add the following content to it:
```
[Trigger]
Operation = Upgrade
Operation = Install
Operation = Remove
Type = Path
Target = usr/lib/modules/*/vmlinuz

[Action]
Depends = rsync
Description = Backing up post /boot...
When = PostTransaction
Exec = /usr/bin/bash -c 'rsync -a --mkpath --delete /boot/ "/.bootbackup/$(date +%Y_%m_%d_%H.%M.%S)_post"/'
```

# Installing Pacman Cache Cleaner

```
$ sudo pacman -S pacman-contrib
$ sudo systemctl enable paccache.timer
```

# Installing Fonts

```
$ sudo pacman -S noto-fonts noto-fonts-emoji noto-fonts-cjk
```