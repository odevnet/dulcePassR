# dulcePassR

**dulcePassR** is a lightweight tool for recovering user passwords when system access has been lost. It is designed for Debian/Ubuntu-based systems (MX Linux, Mint, Debian, Ubuntu).

## Features

- Reset the password of any local user.
- Works entirely offline.
- Simple text-based guided interface.
- Installs cleanly via '.deb' package.
- Can be executed directly from GRUB using **init=/usr/local/sbin/dulcePassR**

## Installation

If packaged as a '.deb', install it with:
```bash
sudo apt install ./dulcepassr.deb
```

Or directly with dpkg:
```bash
sudo dpkg -i dulcepassr.deb
```

## How to Use (from GRUB)

1. Reboot your system and access the **GRUB menu**.
2. Highlight your Linux entry and press **e** to edit.
3. Find the line starting with:
```bash
linux /boot/vmlinuz...
```
At the end of the line, remove *quiet splash* and add:
```bash
init=/usr/local/sbin/dulcePassR
```
5. Press **Ctrl + X** or **F10** to boot.
6. dulcePassR will launch automatically.
7. Select the user and enter the new password.
8. Reboot normally.

## Security Warning

Anyone with physical access to your machine and access to GRUB can reset your password, with or without this tool.  

Protect your device with:
- BIOS/UEFI password  
- GRUB password  
- Full disk encryption  

## License

MIT License – freely usable and modifiable for personal or professional use.
