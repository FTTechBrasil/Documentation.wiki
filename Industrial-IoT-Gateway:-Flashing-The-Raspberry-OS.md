# Table of Contents
- [Setting up the Gateway](#Setting-up-the-Gateway)
- [[Windows] RPi Boot](#Windows-RPi-Boot)
- [[OSX] RPi Boot](#[OSX]-RPi-Boot)
- [Writing to the eMMC](#Writing-to-the-eMMC)
- [Useful Links](#Useful-Links)


# Setting up the Gateway
Ensure that the **boot jumper** is set to **BOOT** instead of PI. You can find the boot jumper between the Power Input, HDMI, and USB. Also, you don't need to connect the power source, only the microUSB will be enough.

[[/images/fttech/IIoT_Gateway_Board.png | width = 450px]]

# [Windows] RPi Boot
## Install the necessary drivers and programs
Download and run the RPi Boot program to install the necessary drivers along with the program to allow boot mode on the board.

[RPi Boot](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe)  
[Raspberry Pi Imager for Windows](https://www.raspberrypi.org/downloads/)  

## Connect the Pi Board with the Pi Computer Module on it with the USB.
1. Make sure the pins 1 and 2 are connected like the picture below to enable the mode.

<kbd><img src="https://user-images.githubusercontent.com/59674949/77256056-95832100-6c4a-11ea-92a1-73bdb83b79a2.png" width="300" ></kbd>

2. Connect the USB and the Host PC
3. Open the program rpiboot.exe installed before to detect the board.
Before connecting the board:

<kbd><img src="https://user-images.githubusercontent.com/59674949/77256165-3f62ad80-6c4b-11ea-81a2-29a47c76adc3.png" width="200" ></kbd>

After detecting the connection:

<kbd><img src="https://user-images.githubusercontent.com/59674949/77256190-6620e400-6c4b-11ea-9f93-594eeea6d8fd.png" width="200" ></kbd>

4. The program will close itself and Windows will open the drive "boot".

# [OSX] RPi Boot
## Install the necessary drivers and programs
1. Install `libusb`
You can either do it using [homebrew](https://formulae.brew.sh/formula/libusb) with `brew install libusb` or do it manually by downloading the latest version [here](https://sourceforge.net/projects/libusb/files/latest/download) and installing it... But, how to install it? Ok, follow the steps below.
- Download and extract the `*.tar.bz2` file to a directory.
- On the Terminal window, enter that directory and run `./configure` to configure the package for your system.
- Then compile the package by typing `make`, and then `make install`.

2. Clone [this repository](https://github.com/raspberrypi/usbboot), then navigate to its repository and run `make`.

3. Connect your raspberry board to your computer (pay attention to the boot enable jumper) and in the `usboot` folder, run `sudo ./rpiboot`. After this, you should see something like this:
```bash
Waiting for BCM2835/6/7/2711...
Sending bootcode.bin
Successful read 4 bytes 
Waiting for BCM2835/6/7/2711...
Second stage boot server
File read: start.elf
Second stage boot server done
```
4. Download the [Raspberry Pi Imager for OSX](https://www.raspberrypi.org/downloads/) from the official website.

# Writing to the eMMC

If you are using the Raspberry Pi Imager, you can use this section regardless of your OS (Windows, OSX, Linux).

[[/images/fttech/flashing_emmc_oslite_steps.png | width = 450px]]

1. Open the Raspberry Pi Imager, select the [desired image](https://www.raspberrypi.org/downloads/raspberry-pi-os/). We recommend the Raspberry PI OS Lite to use with headless environments, tough for a quick trial the Raspberry PI OS Full might be easier.
2. Select the boot drive that we just mounted in the SD Card option.

[[/images/fttech/flashing_emmc_oslite_choose_sdcard.png | width = 450px]]

3. After checking if you have indeed selected the right drive, click **WRITE**.

[[/images/fttech/flashing_emmc_oslite_writing.png | width = 450px]]

4. Just wait for the process to finish. It might take a while as this will download the SO, write and then verify its integrity.

[[/images/fttech/flashing_emmc_oslite_finish.png | width = 450px]]

# Finish
Now that we have flashed the eMMC with a fresh OS, you can go to [First Use](https://github.com/FTTechBrasil/Documentation/wiki/Industrial-IoT-Gateway%3A-First-Use) and see if you can connect to it using SSH. If you're going to do this, don't remove the USB cable and the jumper. If don't but want to connect using SSH remember to create an `ssh` file before removing the USB and the jumper back to `PI`.

# Useful Links
[Raspberry Pi Tutorial](https://www.raspberrypi.org/documentation/hardware/computemodule/cm-emmc-flashing.md)  
[OSX Steps](https://www.jeffgeerling.com/blog/2020/flashing-raspberry-pi-compute-module-on-macos-usbboot)
[USB boot Library](https://github.com/raspberrypi/usbboot)  