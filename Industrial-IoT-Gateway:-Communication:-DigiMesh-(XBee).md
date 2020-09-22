# Table of Contents
- [Introduction](#Introduction)
- [Common Steps](#Common-Steps)
  - [Program your XBee](#Program-your-XBee)
  - [[Optional] Update and Upgrade the Raspberry](#Optional-Update-and-Upgrade-the-Raspberry)
  - [Install Python3 pip](#Install-Python3-pip)
  - [Install digi-xbee python](#Install-digi-xbee-python)
- [Using primary UART or secondary UART](#Using-primary-UART-or-secondary-UART)
  - [Disable the Serial input/output Interface](#Disable-the-Serial-inputoutput-Interface)
  - [Check the changes above](#Check-the-changes-above)
- [Through USB](#Through-USB)
- [Running a Simple Program](#Running-a-Simple-Program)
- [Useful Commands](#Useful-Commands)
- [Useful Links](#Useful-Links)
- [Known Issues](#warning-known-issues)

# Introduction
Here we will see some basics on how to get started with DigiMesh with our **Industrial IoT Gateway**, but you can use any XBee devices and protocols supported by the [XBee Python Library](https://xbplib.readthedocs.io/en/latest/index.html).

Here we are going to explore two possibilities.
* XBee connect through `primary UART` or `secondary UART`
* XBee connect through USB
The first one needs some configuration while the second is pretty straightforward.

# Common Steps
These first steps are common for both solutions.

## Program your XBee
Remember to set the API to 1 or 2 and pay attention to the **baudrate** because you'll need it later.

## [Optional] Update and Upgrade the Raspberry
Although isn't a good practice to always update deployed and running devices, we do recommend doing it while testing, so when the solution is deployed you will have the latest updates.  
```bash
$ sudo apt-get update && sudo apt full-upgrade -y
$ sudo reboot 
```

## Install Python3 pip
Check if it is installed 
```bash
$ pip3 --version
```
and install it if not
```bash
$ apt install python3-pip
```

## Install [digi-xbee python](https://github.com/digidotcom/xbee-python)
**by Digi International:** an easy-to-use API developed in Python that allows you to interact with Digi International's XBee radio frequency (RF) modules.
```
$ pip3 install digi-xbee
```

# Using primary UART or secondary UART
You will have to use this option **ONLY** if you're using the 20 pin click slot instead of the mPCIe card. Here we need some configuration before the XBee and the board can actually use the UART.

## Disable the Serial input/output Interface
The Serial input/output Interface is enabled by default and we need it disabled to run our program.
To do this you should, first, run the command below.
```
$ sudo raspi-config
```
1. Use the arrow keys to go down and select `5 Interfacing Options`. Once this option has been selected, you can press Enter.  

2. With the next screen you will want to use the arrow keys again to select `P6 Serial`, press Enter once highlighted to select this option.  

3. You will now be prompted as to whether you want the `login shell to be accessible over serial`, select `No` with your arrow keys and press Enter to proceed.

4. Immediately after you will be asked if you want to make use of the `Serial Port Hardware`, make sure that you select `Yes` with your arrow keys and press Enter to proceed.

5. Once the Raspberry Pi has made the changes, you should see the following text appear on your screen.
```
The serial login shell is disabled
The serial interface is enabled.
```

Before these changes fully take effect, we must first restart the Raspberry Pi. To do this first get back to the terminal by pressing `Enter` and then `ESC`.
```bash
$ sudo reboot 
```

## Check the changes above
To make sure that the needed changes are working we need to run some basic commands:
```
$ dmesg | grep tty
```
You shouldn't see `console [ttyAMA0] enabled` or `console [ttyS0] enabled`.  
You should be able to find something like this `ttyAMA0 at MMIO 0x3f201000` or `ttyS0 at MMIO 0x3f201000`
```
$ ls /dev/serial*
```
You should see `serial0` and/or `serial1`
```
$ ls /dev/tty*
```
You should find `/dev/ttyS0` and/or `/dev/ttyAMA0`


# Through USB
Nothing to be done here if you have done the Common Steps. You just need to run your code.

# Running a Simple Program
Here were going to run a simple python program called [SendBroadcastDataSample](https://github.com/digidotcom/xbee-python/tree/master/examples/communication/SendBroadcastDataSample) to test if this is working.  

Therefore, you need to download the code mentioned above and, before running it, do some minor changes.
Change the variable `PORT` to what you need. In my case: `PORT = "/dev/ttyAMA0"`.
Also change yout `BAUD_RATE` according to your XBee. If you don't know what it is, check using XCTU. My case: `BAUD_RATE = 115200`.

Now you should be able run the code and see it on your XCTU or other XBee devices. 
```
$ python3 SendBroadcastDataSample.py
```

**Remember** to check if both your XBee are set to the same network.

# Useful Commands
Some commands that might be useful:
```bash
ls -lh /dev/ttyUSB*
ls -lh /dev/serial*
sudo systemctl stop serial-getty@ttyAMA0.service
sudo systemctl disable serial-getty@ttyAMA0.service
```

# Useful Links
[Setting up the Raspberry Pi for Serial Read and Write](https://pimylifeup.com/raspberry-pi-serial/)

# :warning: Known Issues
Sometimes you can get `digi.xbee.exception.InvalidOperatingModeException: Could not determine operating mode` for different reasons. It might be related to something wrong when Disabling the Serial input/output Interface or some problem with your XBee.
You might try to redo that step and/or power your XBee on and off (believe me) and check if it works.