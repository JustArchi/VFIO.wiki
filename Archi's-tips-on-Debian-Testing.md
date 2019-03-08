# ISO

Latest Debian Testing URLs (for x64):
- **[Standard](https://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/iso-cd/debian-testing-amd64-netinst.iso)**
- **[With firmware](http://cdimage.debian.org/cdimage/unofficial/non-free/cd-including-firmware/daily-builds/sid_d-i/arch-latest/amd64/iso-cd/firmware-testing-amd64-netinst.iso)** (use this one if you can't finish installation e.g. due to missing network drivers)

If you already have Linux, I recommend to burn the ISO on your usb drive using `dd if=/path/to/debian.iso of=/dev/sdX` where `X` is the identifier of your usb drive.

During installation, pick **console expert** mode. Graphical isn't always complete. You use space for ticking/unticking options, and enter for next page.

When asked if you want to use root account, type **no** in order to create user account and use `sudo`, which is more appropriate for desktop usage.

When asked which software you want to install, untick everything, then tick DE you want. You should pick just one of them to avoid conflicts, I suggest either KDE or LXDE, but up to you. Typically you don't want to tick anything else, including "standard system utilities".

# First boot

Type `sudo -i` to get into root account. Prefer to execute root commands directly from root account.

`nano /etc/apt/sources.list`, ensure that your file looks similar to below and replace `fr` with your country, or delete it altogether:

```
deb http://ftp.fr.debian.org/debian testing main contrib non-free
deb http://ftp.fr.debian.org/debian testing-updates main contrib non-free
deb http://security.debian.org/debian-security testing/updates main contrib non-free

deb http://ftp.fr.debian.org/debian stable main contrib non-free
deb http://ftp.fr.debian.org/debian stable-updates main contrib non-free
deb http://security.debian.org/debian-security stable/updates main contrib non-free
```

Afterwards, execute:

```sh
apt-get update
apt-get dist-upgrade
apt-get install firmware-linux
apt-get autoremove --purge
apt-get autoclean # optional
reboot
```

You don't need `dist-upgrade` and `autoremove` on clean system, but we execute it to be sure that your OS is up-to-date. `firmware-linux` package will ensure that proper non-free (if needed) firmware will be used for your hardware.

# Second boot

```sh
dpkg --add-architecture i386
apt-get update
```

This will allow you to install 32-bit software. You can now e.g. `apt-get install steam` to get Steam client.

You may now decide whether to use third-party non-free drivers.

NVIDIA:

```sh
# More info: https://wiki.debian.org/NvidiaGraphicsDrivers
apt-get install nvidia-driver
```

Radeon:

```sh
# More info: https://wiki.debian.org/ATIProprietary
apt-get install fglrx-driver
```

In nvidia case it's obvious that you want `nvidia-driver` since the performance of open-source driver is awful. In radeon case it depends, you may want to use what you already have, or try proprietary for even more performance. Reboot after installation of the driver.