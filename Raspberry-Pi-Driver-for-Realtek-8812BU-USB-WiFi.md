An external WiFi dongle can be useful for having a good WiFi connection when the timer is in a shielded enclosure.  Cheap Realtek-8812BU-based dongles like this one can work well:

1200Mbps Wireless USB Wifi Adapter Dongle Dual Band 2.4G/5GHz W/Antenna 802.11AC<br>
https://www.ebay.com/itm/383287842207

![Realtek8812BUs](https://github.com/RotorHazard/RotorHazard/assets/3822131/83575609-dca8-4e46-a55e-e37454262016)

To get it to work well with the Raspberry Pi, install the driver found here:

GitHub - morrownr / 88x2bu-20210702<br>
https://github.com/morrownr/88x2bu-20210702

There are installation instructions in that GitHub repository.  I found that it boiled down to doing these commands:
```
sudo apt update && sudo apt upgrade
sudo apt install -y raspberrypi-kernel-headers build-essential bc dkms git
git clone https://github.com/morrownr/88x2bu-20210702.git
cd 88x2bu-20210702
sudo sh install-driver.sh
```
One thing to be aware of is the RF signal from our UAV video transmitters and R/C controllers can interfere with the WiFi signals.  If you have administrator access to the router you're connecting too, you can configure the router to use a frequency that is outside of the ranges that our R/C equipment uses (for instance 5.2GHz channel 40).