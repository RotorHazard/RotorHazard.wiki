![RH-remote-panel](https://user-images.githubusercontent.com/7169527/118281127-e717ec00-b49a-11eb-89f1-951762bfa994.jpg)

## Parts

### Electronics
* [LED Panel](https://www.amazon.com/CHINLY-Flexible-Programmed-Individually-addressable/dp/B07417BRFN)*
* [Raspberry Pi Zero W](https://www.adafruit.com/product/3400)
* SD card (minimum 4GB)
* 2-port 2.1A USB Power bank: [5000mAh](https://www.adafruit.com/product/4288) or [10000mAh](https://www.adafruit.com/product/1566)
* [USB DIY connector](https://www.adafruit.com/product/1827)
* (Optional) [JST SM 3-pin connectors](https://www.adafruit.com/product/1663)
* Wire, ~20ga.

*An LED strip or panel of any size and length may be substituted for the linked panel. Adjust assembly, configuration, and power requirements accordingly.

### Case (optional as shown)
* 1/2" PVC pipe with 2 elbows and 2 "T" connectors
* Free-standing plastic 8"×10" photo frame
* Hot glue
* Black tape

## Assembly

* Construct case as desired. Using PVC and leaving "T" connectors open toward the bottom allows for using leftover PVC pipe to create an elevated stand. Affix panel into case. (Panel rotation can later be accounted for with software configuration.)
* Solder USB connector either directly to panel 5V and GND, or to a JST SM connector. See (USB A Pinout)[https://en.wikipedia.org/wiki/USB#/media/File:USB.svg] for proper wiring. If using a JST SM connector, removing the signal wire from the connector is recommended.
* Connect the Pi Zero W to the signal and ground of LED panel. Use [GPIO10 on the Pi Zero W](https://www.raspberrypi.org/documentation/usage/gpio/) for the signal wire. You can use a JST SM connector for this or solder directly. If using a JST SM connector, removing the 5V wire from the connector is recommended.
* To operate, plug in panel and Pi Zero W to USB power bank.

## Software

### Remote display
* Use [Raspberry Pi Imager](https://www.raspberrypi.org/software/) to burn Raspberry Pi OS to SD card. Choose 'Other' and then 'Lite' for a minimal install that will fit on a 4GB card, otherwise a larger SD card may be needed.
* Set up your Pi Zero to connect to your network and gain access to it via SSH. See [https://core-electronics.com.au/tutorials/raspberry-pi-zerow-headless-wifi-setup.html](https://core-electronics.com.au/tutorials/raspberry-pi-zerow-headless-wifi-setup.html)
* [Install RotorHazard](https://github.com/RotorHazard/RotorHazard/blob/main/doc/Software%20Setup.md#2-configure-interface-options). The Pi Zero W may pause during the OS update/upgrade steps; restart and try again as needed.
* Skip any setup of nodes.
* Set up [LED configuration](https://github.com/RotorHazard/RotorHazard/blob/main/doc/Software%20Setup.md#ws2812b-led-support) and [Start on Boot](https://github.com/RotorHazard/RotorHazard/blob/main/doc/Software%20Setup.md#start-on-boot).
* Start the server and test that the LEDs work correctly. Adjust LED configuration as needed, such as correcting for panel rotation or inverted rows.
* Connect to the RotorHazard user interface. From `Settings` > `LED Effects`, choose desired behaviors.

Using [RH-OTA](https://github.com/szafranski/RH-ota) can greatly simplify the RotorHazard installation and configuration.

### Primary timer setup
* [Set your primary timer to listen for the the LED controller as a `mirror`.](https://github.com/RotorHazard/RotorHazard/blob/main/doc/Cluster.md)
* Start up all remote displays before starting the primary timer.

## Notes
* Currently, even if you do not connect hardware, enabling LEDs on the primary timer will enable additional options such as per-pilot colors.
* A small number of effects may not behave as intended on the remote display. For example, the `RSSI Graph` effect displays the RSSI of nodes that are directly connected. As there are none, it will not produce any output on a remote display.
* Effects may not be perfectly synchronized with the primary timer. Hard-wiring LEDs instead is recommended when used as a race start signal.