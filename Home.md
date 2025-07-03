# Arch Linux Installation Wiki
**Welcome to the arch-installer wiki!**

This documentation provides a comprehensive guide for:
- Manual installation of Arch Linux
- System configuration and optimization

All reference materials and sources used in creating this wiki are documented in the project's README. For additional details, please consult those resources.

**NOTE:** This wiki is not detailed by any means. Research and additional reading is needed from anyone using this. 

# Downloading the ISO File

First, `archlinux-2025.05.01-x86_64.iso` is downloaded from a worldwide mirror, `https://geo.mirror.pkgbuild.com/iso/2025.05.01/`.
The corresponding `iso.sig` is also downloaded and the itergrity is verified:
```bash
$ gpg --keyserver-options auto-key-retrieve --verify archlinux-2025.05.01-x86_64.iso.sig
```

# Writing ISO File into USB

It is not hard to detect the USB device, but here I have done so using `lsblk` command.

Before inserting USB:
```
$ lsblk
NAME          MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINTS
loop0           7:0    0     4K  1 loop  /snap/bare/5
loop1           7:1    0  55.4M  1 loop  /snap/core18/2846
loop2           7:2    0  55.4M  1 loop  /snap/core18/2855
loop3           7:3    0 164.8M  1 loop  /snap/gnome-3-28-1804/198
loop4           7:4    0  91.7M  1 loop  /snap/gtk-common-themes/1535
loop5           7:5    0  44.4M  1 loop  /snap/snapd/23771
loop6           7:6    0  50.9M  1 loop  /snap/snapd/24505
sda             8:0    0 931.5G  0 disk  
├─sda1          8:1    0   498M  0 part  /boot/efi
├─sda2          8:2    0     4G  0 part  /recovery
├─sda3          8:3    0   923G  0 part  /
└─sda4          8:4    0     4G  0 part  
  └─cryptswap 252:0    0     4G  0 crypt [SWAP]
zram0         251:0    0   7.7G  0 disk  [SWAP]
```
After insertion:
```
$ lsblk
NAME          MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINTS
loop0           7:0    0     4K  1 loop  /snap/bare/5
loop1           7:1    0  55.4M  1 loop  /snap/core18/2846
loop2           7:2    0  55.4M  1 loop  /snap/core18/2855
loop3           7:3    0 164.8M  1 loop  /snap/gnome-3-28-1804/198
loop4           7:4    0  91.7M  1 loop  /snap/gtk-common-themes/1535
loop5           7:5    0  44.4M  1 loop  /snap/snapd/23771
loop6           7:6    0  50.9M  1 loop  /snap/snapd/24505
sda             8:0    0 931.5G  0 disk  
├─sda1          8:1    0   498M  0 part  /boot/efi
├─sda2          8:2    0     4G  0 part  /recovery
├─sda3          8:3    0   923G  0 part  /
└─sda4          8:4    0     4G  0 part  
  └─cryptswap 252:0    0     4G  0 crypt [SWAP]
sdb             8:16   1   3.7G  0 disk  
└─sdb1          8:17   1   3.7G  0 part  /media/<user>/4GB
zram0         251:0    0   7.7G  0 disk  [SWAP]
```
Unmounting `/dev/sdb1`:
```
$ umount /dev/sdb1
```
We then have:
```
$ lsblk
NAME          MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINTS
loop0           7:0    0     4K  1 loop  /snap/bare/5
loop1           7:1    0  55.4M  1 loop  /snap/core18/2846
loop2           7:2    0  55.4M  1 loop  /snap/core18/2855
loop3           7:3    0 164.8M  1 loop  /snap/gnome-3-28-1804/198
loop4           7:4    0  91.7M  1 loop  /snap/gtk-common-themes/1535
loop5           7:5    0  44.4M  1 loop  /snap/snapd/23771
loop6           7:6    0  50.9M  1 loop  /snap/snapd/24505
sda             8:0    0 931.5G  0 disk  
├─sda1          8:1    0   498M  0 part  /boot/efi
├─sda2          8:2    0     4G  0 part  /recovery
├─sda3          8:3    0   923G  0 part  /
└─sda4          8:4    0     4G  0 part  
  └─cryptswap 252:0    0     4G  0 crypt [SWAP]
sdb             8:16   1   3.7G  0 disk  
└─sdb1          8:17   1   3.7G  0 part  
zram0         251:0    0   7.7G  0 disk  [SWAP]
```
Writing to the USB:
```
$ sudo cp archlinux-2025.05.01-x86_64.iso /dev/sdb
```
Then we have:
```
$ lsblk
NAME          MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINTS
loop0           7:0    0     4K  1 loop  /snap/bare/5
loop1           7:1    0  55.4M  1 loop  /snap/core18/2846
loop2           7:2    0  55.4M  1 loop  /snap/core18/2855
loop3           7:3    0 164.8M  1 loop  /snap/gnome-3-28-1804/198
loop4           7:4    0  91.7M  1 loop  /snap/gtk-common-themes/1535
loop5           7:5    0  44.4M  1 loop  /snap/snapd/23771
loop6           7:6    0  50.9M  1 loop  /snap/snapd/24505
sda             8:0    0 931.5G  0 disk  
├─sda1          8:1    0   498M  0 part  /boot/efi
├─sda2          8:2    0     4G  0 part  /recovery
├─sda3          8:3    0   923G  0 part  /
└─sda4          8:4    0     4G  0 part  
  └─cryptswap 252:0    0     4G  0 crypt [SWAP]
sdb             8:16   1   3.7G  0 disk  
├─sdb1          8:17   1  1013M  0 part  
└─sdb2          8:18   1   173M  0 part  
zram0         251:0    0   7.7G  0 disk  [SWAP]
```

# Virtual Machine Setup (if you're using a VM)

To interact with Virtual Box machine throguh SSH, run this command from the host machine:
```
$ VBoxManage modifyvm "<VM Name>" --natpf1 "SSH,tcp,127.0.0.1,2522,10.0.2.15,22"
```
Then we check the `ssh` status from VM:

![Screenshot from 2025-05-31 14-58-58](https://github.com/user-attachments/assets/ed5b4a93-050e-486c-b848-774267e2e58d)

Choose a password in VM:

![Screenshot from 2025-05-31 15-04-28](https://github.com/user-attachments/assets/cf97d273-c429-4b91-8d01-1ab9dbddba1a)

Then from host terminal run:
```
$ ssh -p 2522 root@127.0.0.1
```
If we have already ssh'd, we may get this warning:
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:<CODE>.
Please contact your system administrator.
Add correct host key in /home/<user>/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/<user>/.ssh/known_hosts:5
  remove with:
  ssh-keygen -f '/home/<user>/.ssh/known_hosts' -R '[127.0.0.1]:2522'
Host key for [127.0.0.1]:2522 has changed and you have requested strict checking.
Host key verification failed.
```
Resolve this by:
```
$ ssh-keygen -f '/home/<user>/.ssh/known_hosts' -R '[127.0.0.1]:2522'
```
Check the internet connection (which should be on since we are running in the virtual machine):
```
$ ping archlinux.org
```

# Booting the Laptop

Secure boot was on in the new laptop. While trying to disable it from BIOS, I got an error like this:
```
warning Formset (Platform Information Menu) Failed to load storage: Setup. Status: Write Protected
```
I unplugged the charger and successfully disabled secure boot.
Next, we officially start the installation!
We first enlarge the font (if it's too small):
```
# setfont ter-132b
```
We check the UEFI bitness:
```
# cat /sys/firmware/efi/fw_platform_size
64
```
The MAC addresses are shown in `# ip link` and `[iwd]# device list`.
Also make sure everything in `unblocked` with `# rfkill` command.

Use `# iwctl` to enter the `iwd` command prompt.
Then connect to a network:
```
[iwd]# device list
[iwd]# station wlan0 scan
[iwd]# station wlan0 get-networks
[iwd]# station wlan0 connect <SSID>
```
After exiting `iwd`, we can check internet connection:
```
# ping archlinux.org
```

# Getting Battery Status

```
# cat /sys/class/power_supply/BAT0/capacity
```

# SSH Into Arch Iso

After changing specific line in `/etc/ssh/sshd_config` to `PermitRootLogin yes`, do this:
```
# systemctl restart ssh
```
and set the password by
```
# passwd
```
and on the  local machine, do this:
```
$ ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@archiso.local
```

# System Clock

ensure the system clock is synchronized:
![img2](https://github.com/user-attachments/assets/6dd2590a-cfe0-45c3-85d2-8459c89a3040)

# Partitioning

Check the current scheme:
```
# fdisk -l
```
![20250527_175007](https://github.com/user-attachments/assets/3ac2f953-0bc2-4302-ae6b-47f2b2d1e3f3)

If formatting and overwriting an existing disk:
```
# wipefs --all /dev/nvme0n1
```
For good measure, I also clear the partition data and create a new GPT table in `gdisk` with the `o` option.

## Partition Layout

Using `gdisk`:

`/boot`: 1G (ef00)

`/`: the rest! (8300)

As to why use swaps, refer to [this](https://chrisdown.name/2018/01/02/in-defence-of-swap.html).

The codes are from [this Arch Wiki's page](https://wiki.archlinux.org/title/GPT_fdisk).

The partitioning in the image below is done on a VM, but for the rest, we replace `sda1` with `<partition1>` and `sda2` with `<partition2>`.
![img3](https://github.com/user-attachments/assets/1ffd4ac3-c0a9-433e-a6e1-e729fc5b055d)

# Formatting Partitions

We first make sure `dm_crypt` module is loaded:
```
# lsmod | grep "dm_crypt"
```
However, I found out it's not. To load it:
```
# modprobe dm_crypt
```
Encrypting File System:
```
# cryptsetup -v luksFormat /dev/<partition2>
```
Opening and naming it:
```
# cryptsetup open /dev/<partition2> main
```
Formatting:
```
# mkfs.btrfs /dev/mapper/main
```
Formatting EFI partition:
```
# mkfs.fat -F 32 /dev/<partition1>
```
# Mounting
```
# mount /dev/mapper/main /mnt
# btrfs subvolume create /mnt/@
# btrfs subvolume create /mnt/@home
# btrfs subvolume create /mnt/@snapshots
# btrfs subvolume create /mnt/@var_log
# btrfs subvolume create /mnt/@swap
# ls /mnt
@  @home  @snapshots  @swap  @var_log
# umount /mnt
# cryptsetup close main
# cryptsetup open /dev/<partition2> main
Enter passphrase for /dev/<partition2>:
# mount -o noatime,compress=zstd,space_cache=v2,subvol=@ /dev/mapper/main /mnt
# mount -o noatime,compress=zstd,space_cache=v2,subvol=@home --mkdir /dev/mapper/main /mnt/home
# mount -o noatime,compress=zstd,space_cache=v2,subvol=@snapshots --mkdir /dev/mapper/main /mnt/.snapshots
# mount -o noatime,compress=zstd,space_cache=v2,subvol=@var_log --mkdir /dev/mapper/main /mnt/var/log
# mount --mkdir /dev/<partition1> /mnt/boot
# mount -o noatime,subvol=@swap --mkdir /dev/mapper/main /mnt/swap
```

# Creating Swap File

```
# btrfs filesystem mkswapfile --uuid clear /mnt/swap/swapfile
# swapon /mnt/swap/swapfile
```
The default size of the created swap is 2GiB.
# Install Essential Packages
```
# reflector --latest 10 --download-timeout 60 --sort rate --save /etc/pacman.d/mirrorlist
```
On VM, do not install `amd-ucode`. For AMD CPU, `amd-ucode` should be installed instead of `intel-ucode`:
```
# pacstrap -K /mnt base linux linux-firmware neovim networkmanager intel-ucode zsh sudo git openssh
```

# Next Steps...

```
# genfstab -U /mnt >> /mnt/etc/fstab
# arch-chroot /mnt
# ln -sf /usr/share/zoneinfo/Iran /etc/localtime
# hwclock --systohc
```
Edit `/etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8`:
```
# nvim /etc/locale.gen
```
Then:
```
# locale-gen
# echo "LANG=en_US.UTF-8" >> /etc/locale.conf
```
Setting the host name:
```
# echo "<hostname>" >> /etc/hostname
```
Add the last line to `/etc/hosts`:
```
127.0.0.1 localhost
::1 localhost
127.0.1.1 <hostname>
```
Here is `/etc/hosts` on Linux Mint:
```
127.0.0.1	localhost
127.0.1.1	<hostname>

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
Set the root password:
```
# passwd
New password: 
Retype new password: 
passwd: password updated successfully
```
Add a new user:
```
# useradd -mG wheel <user>
# passwd <user>
New password: 
Retype new password: 
passwd: password updated successfully
```
The command below is a one line command that will open the `/etc/sudoers` file with your favourite editor. Once opened, you have to look for a line which says something like `## Uncomment to allow members of group wheel to execute any command`, and uncomment exactly the line BELOW it, which is `%wheel ALL=(ALL:ALL) ALL`. This will grant superuser priviledges to your user.
```
# EDITOR=nvim visudo
```
Edit `/etc/mkinitcpio.conf`. Add `btrfs` to `MODULES` and add `encrypt` to `HOOKS`:
```
MODULES=(btrfs)
```
and:
```
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block encrypt filesystems fsck)
```
Regenerate your initramfs:
```
# mkinitcpio -P
```
Configuring GRUB bootloader:
```
# pacman -S grub efibootmgr
# grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```
Note that if you have mounted the ESP on a location other than `\boot`, you should specify that location as the `efi-directory`.

Obtain the UUID of the partition that the system was installed on. You can see this with the `blkid` command. It should look something like `5f5b0b02-318c-4980-bcb5-793d44fe4387`, which is followed by `/dev/<partition2>: UUID=`.
Edit `/etc/default/grub` and at the line beginning with `GRUB_CMDLINE_LINUX_DEFAULT`, insert at the end with a space after `quiet`. Replace the UUID with the one on your system partition:
```
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet root=/dev/mapper/main cryptdevice=UUID=5f5b0b02-318c-4980-bcb5-793d44fe4387:main
```
Regenerate `grub.cfg`:
```
# grub-mkconfig -o /boot/grub/grub.cfg
```
# Enable Nwtwork Manager
```
# systemctl enable NetworkManager.service
```

# Enable periodic (weekly) TRIM

To verify TRIM support, run:
```
$ lsblk --discard
```
And check the values of `DISC-GRAN `(discard granularity) and `DISC-MAX `(discard max bytes) columns. Non-zero values indicate TRIM support.
Then:
```
# systemctl enable fstrim.timer
```
# Finish Installation
```
# swapoff /swap/swapfile
# exit
# umount -R /mnt
# reboot
```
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



