# Requirements
To compile and upload firmware for AVR chips, the following packages are required:
```sh
sudo apt install gcc-avr avr-libc  avrdude
```
A AVR programmer, e.g. [this one](https://www.olimex.com/Products/AVR/Programmers/AVR-ISP-MK2/open-source-hardware) is required.

# Download, compile and upload the code
```sh
git clone https://github.com/formicidae-tracker/hardware.git
git submodule init
git submodule update
```
The folder `hardware/firmware` contains the following firmware subfolders. Check the respective link to the board for how to continue with code compilation and programming the chip:
* [arke](https://github.com/formicidae-tracker/hardware/tree/master/firmware/arke)
* [celeano](https://github.com/formicidae-tracker/hardware/tree/master/firmware/celeano)
* [helios](https://github.com/formicidae-tracker/hardware/tree/master/firmware/helios)
* [zeus](https://github.com/formicidae-tracker/hardware/tree/master/firmware/zeus)