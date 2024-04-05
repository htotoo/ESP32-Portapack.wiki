# Welcome to the **ESP32-Portapack** wiki!

This project is a HW Addon module for Portapack. If you don't know what PortaPack is, you can check it [here](https://github.com/portapack-mayhem/mayhem-firmware).

With this module you can add features to your PP, like GPS positioning.
For full feature list, check the sidebar menu.

If you want to contribute, you can fork this repo, and open pull requests. If you are not a programmer, you can share your ideas / suggestions in the Issues menu.

## Features

_This device and it's firmware is under development, so features can change often!_

### Web interface
From it, you can remote control your PP, can upload and download files, flash. You can also OTA update the ESP too.

### GPS
Adds a GPS feature to PP, so you can see yourself in the maps. Can help with finding sondes for example.

Adds a GEOTAG to your recordings, so wardriving is easier.

Can play Foxhunt where you can mark your current location so finding a node is easy.

It also keeps your PP's clock in sync with UTC time.

### Orientation

If you assembled the module with one of the supported magnetometers (and accelerometer) it can determinate your orientation. Adding this data to your current position can help you more while looking for a signal source.

### Sensors

You can attach bunch of sensors to ESP32PP, like Temperature, humidity, pressure, light sensors.

These sensors are not yet utilized in PP (can check them with EXT SENSOR TEST APP). You can check these values in the Web page of your ESP.


# How to start

* Check the [supported modules](https://github.com/htotoo/ESP32-Portapack/wiki/Supported-modules) and get what you need
* [Build your module](https://github.com/htotoo/ESP32-Portapack/wiki/Build-your-module)
* -optional- [Compile your firmware](https://github.com/htotoo/ESP32-Portapack/wiki/How-to-compile) (there are precompiled firmwares to download in the [Releases page](https://github.com/htotoo/ESP32-Portapack/releases))
* [Flash your device](https://github.com/htotoo/ESP32-Portapack/wiki/Flash-firmware)
* [First start setup](https://github.com/htotoo/ESP32-Portapack/wiki/First-start)
* Enjoy
