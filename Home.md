# Welcome to the **ESP32-Portapack** wiki!

This project is a HW Addon module for Portapack. If you don't know what PortaPack is, you can check it [here](https://github.com/portapack-mayhem/mayhem-firmware).

With this module you can add features to your PP, like GPS positioning.
For full feature list, check the sidebar menu.

If you want to contribute, you can fork this repo, and open pull requests. If you are not a programmer, you can share your ideas / suggestions in the Issues menu.

## Features

_This device and it's firmware is under development, so features can change often!_

- **Web interface**
 - Can be Wifi AP or can connect to a Wifi router (or phone share).
  - Built in mini web server to remote control the Portapack.
  - Configure ESP from the Wifi AP. (If you use AP mode, the STA mode will stop, till you disconnect from AP)
  - Default url in AP mode: http://192.168.4.1/ (in AP mode, you should turn off mobile data, to be able to connect to it). Default AP SSID: ESP32PP, Pass: 12345678
  - OTA update the ESP32S3 (from settings / ota)
  - OTA update the Portapack.
  - Download / upload files to Portapack from a browser via WiFi.

- **GPS**
  - See yourself in the maps, to know the relative positions. Great while hunting weather balloons.
  - Mark the location of the signals you saw - wardriving -
  - Help with the Foxhunt.
  - Set time in Portapack based on GPS time (UTC)

- **Compass**
  - To see where the signal comes from while using a directional antenna. (eg for Foxhunt)
  - Helps find satellites. (NIY)

- **Temperature + humidity + pressure + light**
  - These sensors are not yet utilized in PP (can check them with EXT SENSOR TEST APP). You can check these values in the Web page of your ESP.
  - Depending on the environmental conditions, it can be useful for adapting the game strategy or adding complexity to the foxhunt.
  - In the future light sensor could set the brightness of the PP, or if it detects it is in a pocket (0 LUX) turn off the screen. (No support on PP side yet).

# How to start

* Check the [supported modules](https://github.com/htotoo/ESP32-Portapack/wiki/Supported-modules) and get what you need
* [Build your module](https://github.com/htotoo/ESP32-Portapack/wiki/Build-your-module)
* -optional- [Compile your firmware](https://github.com/htotoo/ESP32-Portapack/wiki/How-to-compile) (there are precompiled firmwares to download in the [Releases page](https://github.com/htotoo/ESP32-Portapack/releases))
* [Flash your device](https://github.com/htotoo/ESP32-Portapack/wiki/Flash-firmware)
* [First start setup](https://github.com/htotoo/ESP32-Portapack/wiki/First-start)
* Enjoy
