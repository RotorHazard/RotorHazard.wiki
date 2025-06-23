An external WiFi dongle can be useful for having a good WiFi connection when the timer is in a shielded enclosure.  Cheap Realtek-8812BU-based dongles like this one can work:

1200Mbps Wireless USB Wifi Adapter Dongle Dual Band 2.4G/5GHz W/Antenna 802.11AC<br>
https://www.ebay.com/itm/383287842207

![Realtek8812BUs](https://github.com/RotorHazard/RotorHazard/assets/3822131/83575609-dca8-4e46-a55e-e37454262016)

**Update:** With newer versions of Raspberry Pi OS ("Bookworm" with Linux kernel 6.12 or later) it is no longer necessary to install an additional driver, the [Realtek-8812BU-based dongles](https://www.ebay.com/itm/383287842207) should just work.  If you're using an older version of the OS, see the notes below.

***

To get it to work well with the Raspberry Pi (if using an older version of the RPi OS), install the driver found here:

GitHub - morrownr / 88x2bu-20210702<br>
https://github.com/morrownr/88x2bu-20210702

There are installation instructions in that GitHub repository.  I found that it boiled down to doing these commands:
```
sudo apt install -y raspberrypi-kernel-headers build-essential bc dkms git
git clone https://github.com/morrownr/88x2bu-20210702.git
cd 88x2bu-20210702
sudo sh install-driver.sh
```
One thing to be aware of is the RF signal from our UAV video transmitters and R/C controllers can interfere with the WiFi signals.  If you have administrator access to the router you're connecting too, you can configure the router to use a frequency that is outside of the ranges that our R/C equipment uses (for instance 5.2GHz channel 40).

The Network Manager is an improved way to manage network adapters and connections on the Pi.  See these instructions for enabling Network Manager (if needed) and for setting up the Pi as a WiFi hotspot (optional): https://www.tomshardware.com/how-to/raspberry-pi-access-point

Update:  There can be issues when trying to use this driver with the newer 64-bit versions of Raspberry Pi OS (with the failure message "Your kernel header files aren't properly installed"); see [issue #136 here](https://github.com/morrownr/88x2bu-20210702/issues/136) for info.  What worked for me was to do a fresh install using the '[2023-02-21-raspios-bullseye-arm64.img.xz](https://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2023-02-22/2023-02-21-raspios-bullseye-arm64.img.xz)' image, do "sudo apt update && sudo apt upgrade" to update the OS, and then installation of the '88x2bu-20210702' driver worked (in 64-bit mode).

The alternate fix is to configure the OS to run in 32-bit mode by adding "arm_64bit=0" to the "/boot/config.txt" file -- after doing that and rebooting, the installation of the '88x2bu-20210702' driver should work.

See [here](https://raspberrypi.stackexchange.com/questions/6974/how-can-i-determine-which-os-image-i-am-running) for how to determine what version of OS your Pi is running.  If the output of the "uname -a" command contains "aarch64" then you are running the 64-bit version.

Update 2:  If the driver is installed, it's best to do "sudo sh remove-driver.sh" before doing an OS upgrade, and then repeat the driver installation after the upgrade.  If getting "Error! DKMS tree already contains:..." when attempting to reinstall the driver after an OS upgrade (and "sudo sh remove-driver.sh" doesn't help), try removing the "/var/lib/dkms/rtl88x2bu" directory.