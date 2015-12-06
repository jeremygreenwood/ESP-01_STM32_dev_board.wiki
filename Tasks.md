# Tasks


### Update 12-5-2015
Created breakout board for LMT70 temperature sensor and ordered.

![LMT70 breakout board](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/d77dfd6badc518a5497d6e3419dd2dfe.png)

### Update March 30
The 3.3V rail on the ST discovery board should be more than capable to supply current for the ESP-01 wifi module. This 3.3V rail pin is marked 3V3 and is on pin 3 of header P1 of the discovery board. The linear regulator is capable of supplying a maximum of 950mA and the wifi module should not be using more than 240mA. To connect the wifi module to the discovery board, this is probably easiest to do using female to female jumper wires and directly connect between the ST discovery board male headers and the ESP-01 wifi module male headers.

## Week March 26
* PK & MN buy discovery board & wifi module.
* JG Look into powering proto board.

### Update March 23
Successfully built on Linux Mint 17 using Linaro toolchain (download link above).

Successfully setup OpenOCD to talk to stlink v1 on ST discovery board.

Installed stlink using the following commands:

> sudo apt-get install autoconf automake libusb-1.0-0-dev

> cd ~/Documents/programming/stm32_toolchain

> ./autogen.sh

> ./configure

> make

> sudo install -s -m 775 st-util /usr/bin/st-util

> sudo install -m 644 49-stlinkv1.rules /etc/udev/rules.d/49-stlinkv1.rules

> sudo udevadm control --reload-rules

> st-util -1 -p 1234

Installed OpenOCD:

> - Extracted linux archive to ~/Documents/programming/stm32_toolchain/openocd-0.8.0

> cd ~/Documents/programming/stm32_toolchain/openocd-0.8.0

> ./configure

> make

> ./openocd -s ~/Documents/programming/stm32_toolchain/openocd-0.8.0/tcl -f ../tcl/interface/stlink-v1.cfg -f ../tcl/target/stm32f1x_stlink.cfg -c "init; reset halt"


### Update March 22
Successfully built on Windows 7 x64 using Linaro toolchain.

This has linux, mac, and windows installation archives:
* linux:   https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q1-update/+download/gcc-arm-none-eabi-4_9-2015q1-20150306-linux.tar.bz2
* windows: https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q1-update/+download/gcc-arm-none-eabi-4_9-2015q1-20150306-win32.zip
* mac:     https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q1-update/+download/gcc-arm-none-eabi-4_9-2015q1-20150306-mac.tar.bz2

To setup new toolchain:

1. Extract the archive to desired directory.

2. Setup Eclipse to reference the new toolchain **bin** directory path by navigating to **Window > Preferences > C/C++ > Build > Global Tools Paths > Toolchain folder**.
Note the default toolchain selected in the drop down menu is **GNU Tools for ARM Embedded Processors**.


### Update March 21
Settled on Discovery board for prototyping:
* [info](http://www.mouser.com/ds/2/389/CD00277245-492652.pdf)
* [purchase](http://www.mouser.com/ProductDetail/STMicroelectronics/STM32VLDISCOVERY/?qs=%2fha2pyFaduhaBkXK1Mdg6fhEJiV7Ccn%252bKCIXsndyxtCvXUoERNPLZw%3d%3d)

Successfully setup Eclipse cdt-8.6.0 Luna on Windows 7 x64 with toolchain, code upload, and debugging using [this tutorial](https://www.youtube.com/watch?v=kjvqySyNw20).

Used the following downloads (extracted to C:\stm32_toolchain):
* eclipse-cpp-luna-SR2-win32.zip
* ilg.gnuarmeclipse.repository-2.6.1-201502281154.zip
* gcc-arm-none-eabi-4_9-141220-win.7z
* openocd-0.8.0.7z
* Coreutils-090604.zip

Used the following Eclipse new project settings to setup project for Discovery board with STM32F100RB:
* setup for STM32F100RB with the following characteristics:
* value line
* medium density
* 128 KB flash
* 8 KB 
* 8 MHz external oscillator

Also set project to contain blink program by default.

Used the following external tools configuration in Eclipse for uploading code via STlink (v1) built into discovery board:
>     -f ../scripts/interface/stlink-v1.cfg
>     -f ../scripts/target/stm32f1x_stlink.cfg
>     -c "init; reset halt"
>     -c "flash write_image erase test_project.elf"
>     -c "reset run; shutdown"


## Week March 19
* Setup Eclipse and Toolchain. cdt-8.6.0 Luna from https://eclipse.org/cdt/downloads.php
* Settle on Discovery Board for prototyping

