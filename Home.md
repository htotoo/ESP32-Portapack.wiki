# Welcome to the **ESP32-Portapack** wiki!

This project is a HW Addon module for Portapack. If you don't know what PortaPack is, you can check it [here](https://github.com/portapack-mayhem/mayhem-firmware).

With this module you can add features to your PP, like GPS positioning.
For full feature list, check the sidebar menu.


### **For H4 / PortaRF it will give more features, if you connect to it via I2C interface. The reason is it has more communication possibilities.**
You can mod your H2 to have i2C interface too, so this stands for it too.



If you want to contribute, you can fork this repo, and open pull requests. If you are not a programmer, you can share your ideas / suggestions in the Issues menu.

## Features

_This device and it's firmware is under development, so features can change often!_

- **Web interface**
  - Can be Wifi AP or can connect to a Wifi router. (or phone share)
  - Remote control the Portapack. (has limitations)
  - Download / upload files to Portapack.
  - OTA update the ESP32S3. (from settings / ota)
  - OTA update the Portapack.
  - Configure ESP.

- **GPS**
  - See yourself in the maps, to know the relative positions. Great while hunting weather balloons.
  - Geotag the signals you save - wardriving -
  - Foxhunt helper. Can mark location of the signals.
  - Set time in Portapack based on GPS time (UTC)

- **Compass**
  - To see where the signal comes from especially while using a directional antenna. (eg for Foxhunt)

- **Temperature + humidity + pressure + light**
  - These sensors are not yet utilized in PP (can check them with EXT SENSOR TEST APP). You can check these values in the Web page of your ESP.
  - Depending on the conditions, it can be useful for adapting the environment.
  - In the future light sensor could set the brightness of the PP, or if it detects it is in a pocket (0 LUX) turn off the screen. (No support on PP side yet).


## Standalone apps
If you connect this module via I2c, the module sends the following apps:

- Utilities / SatTrack. With this, you can select one satellite, and check it's Elevation / Azimuth. For this, ESP needs internet connection, to sync the time, and download the latest TLE data.
More coming. Suggest in Issues if you get any ides.


# How to start

* Check the [supported modules](https://github.com/htotoo/ESP32-Portapack/wiki/Supported-modules) and get what you need
* [Build your module](https://github.com/htotoo/ESP32-Portapack/wiki/Build-your-module)
* -optional- [Compile your firmware](https://github.com/htotoo/ESP32-Portapack/wiki/How-to-compile) (precompiled firmware to download in the [Releases page](https://github.com/htotoo/ESP32-Portapack/releases))
* [Flash your device](https://github.com/htotoo/ESP32-Portapack/wiki/Flash-firmware)
* [First start setup](https://github.com/htotoo/ESP32-Portapack/wiki/First-start)
* Enjoy

* For H2 I2C mod see this page: [H2M I2C Mod](https://github.com/htotoo/ESP32-Portapack/wiki/I2C-Interface-in-H2-M)


# How it works

PP recognized as USB serial device while in PP mode. So ESP32S3 communicates with it over it's OTG port, and sends [serial commands](https://github.com/portapack-mayhem/mayhem-firmware/wiki/usb-serial-console) to it.

# H4 support.
The v0.10 now supports H4 / PortaRF I2C port too! Check the "How to build" page for details.

# Known issues
Won't play well with Firefox. Try using Chrome!