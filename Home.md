Note: Development of this project is not active. The project direction has changed and a new repository is located at [esp8266_prototyping](https://github.com/jeremygreenwood/esp8266_prototyping)

# Overview
Welcome to the ESP-01_STM32_dev_board wiki!
The goal here is to have fun collaborating on a hardware/software project.

### Main objectives
* Gain experience with low-level programming, cross-compiling, etc.
* Familiarize with ESP wifi module.
* Implement simple http server to perform data I/O with wifi clients.

### Milestone 1
Create a wifi thermometer using STM32 discovery board.

##### Hardware
Only commercial off the shelf development boards will be used.

##### The wifi network:
The ESP wifi module will create an access point (AP) that at least one device (e.g. mobile phone or computer) may connect to via wifi. The wifi network will be open (unencrypted) and have an network name (SSID) of "temp probe".

##### Connecting to the webpage:
The device connected to the AP will use a web browser to establish a connection on a static IPv4 address and receive a webpage.

##### Webpage content:
The web page sent will be a static HTML page and include the temperature value determined from the board's temperature probe.
  
### References
* Good place to start:  http://www.esp8266.com/viewtopic.php?f=6&t=376
* http://www.esp8266.com/
* https://github.com/nodemcu/nodemcu-firmware & http://www.nodemcu.com/index_cn.html
* http://www.electrodragon.com/w/Wi07c
* https://github.com/esp8266/Arduino  (This looks really interesting. Even if you don't want to use Arduino, it will get a build environment up and running relatively painlessly.)
