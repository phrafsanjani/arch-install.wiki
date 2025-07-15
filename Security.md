# Firewall

We use `firewalld`:
```
$ sudo pacman -S firewalld
$ sudo systemctl enable firewalld.service
$ sudo systemctl start firewalld.service
```
Then go to KDE Plasma Firewall settings and make sure it is enabled and that the default incoming policy is set to Reject.

# SSH Hardening

[Force public key authentication](https://wiki.archlinux.org/title/OpenSSH#Force_public_key_authentication)

[Deny root login](https://wiki.archlinux.org/title/OpenSSH#Deny)