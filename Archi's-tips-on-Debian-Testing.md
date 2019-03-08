# ISO

Latest Debian Testing URLs:
- **[With firmware](http://cdimage.debian.org/cdimage/unofficial/non-free/cd-including-firmware/daily-builds/sid_d-i/arch-latest/amd64/iso-cd/firmware-testing-amd64-netinst.iso)**
- **[Standard](https://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/iso-cd/debian-testing-amd64-netinst.iso)**

If you already have Linux, I recommend to burn the ISO on your usb drive using `dd if=/path/to/debian.iso of=/dev/sdX` where `X` is the identifier of your usb drive.

During installation, pick **console expert** mode. Graphical isn't always complete.

When asked if you want to use root account, type **no** in order to create user account and use `sudo`, which is more appropriate for desktop usage.

When asked which software you want to install, untick everything, then tick DE you want. You should pick just one of them to avoid conflicts, I suggest either KDE or LXDE, but up to you. Typically you don't want to tick anything else, including "standard system utilities".