# Primary Documentation Location
For instructions on how to build and operate the current version of RotorHazard, follow the [Documentation](https://github.com/RotorHazard/RotorHazard/releases/latest#documentation) link on the [lastest-release page](https://github.com/RotorHazard/RotorHazard/releases/latest).

See the [RotorHazard Build Resources](https://github.com/RotorHazard/RotorHazard/blob/main/resources/README.md) page for information on race-timer circuit boards and 3D-printable cases.

This wiki contains some resources that have not yet been merged into the main documentation that may still be of use, but is not necessarily up to date.

# Resources

## Installation and Setup Tool
Paweł Fabiszewski developed a tool that can install or upgrade the server, flash the proper code to the nodes, and even help with network and Raspberry Pi setup tasks. Some wiring is required for node flashing.<br />
[Full description and tutorial](https://www.instructables.com/id/RotorHazard-Updater/?fbclid=IwAR0d9w6a4B-tHQFbaKbMjtv1zfdtELCGmKbggA5IK6KKnB8VeXiQv170KaM)<br />
[Project GitHub Repository](https://github.com/RotorHazard/RH_Install-Manager)

## Alternate Installation Script
Aaron Smith has a script which can be added to your SD card immediately after flashing, before inserting in the Pi, which will install RH on first boot. <br />
[Install Script Github Repository](https://github.com/Aaronsss/RH-Setup)

## Construction, Installation and Basic Usage Tutorial
Dean Fourie covers hardware purchasing, PCB population, and software setup in this very detailed multi-page article. Dean also mantains pre-built SD-card image files for the latest stable and beta releases and makes them available for download.<br />
[https://deanfourie.me/delta5-lap-timer/](https://deanfourie.me/delta5-lap-timer/)

## Marshal Demonstration Video
Klaus Michael Schneider provides a video walkthrough of the Marshal page, explaining post-race recalibration and lap recovery.<br />
[https://www.youtube.com/watch?v=xLMa-gRObHI](https://www.youtube.com/watch?v=xLMa-gRObHI)

## AcroBaix Team Video Series:
The AcroBaix Team has produced a series of videos in Spanish covering the timer, calibration, marshaling, and other relevant topics.<br />
[https://www.youtube.com/channel/UCLn014XZdAuH_ZFa6KC9ksw](https://www.youtube.com/channel/UCLn014XZdAuH_ZFa6KC9ksw)

## ET's RotorHazard Pages
ET maintains information about the RotorHazard project, covering technical details and build notes.<br />
http://www.etheli.com/rotorhazard

## Testing RX5808 utility
An app for Arduino Nano or STM32 Blue Pill board to troubleshoot the RX5808 modules inside your Timer box, especially for testing if the "SPI mod" has been made and the RX5808 module is working.<br />
https://github.com/martinglass/Testing-RX5808-module