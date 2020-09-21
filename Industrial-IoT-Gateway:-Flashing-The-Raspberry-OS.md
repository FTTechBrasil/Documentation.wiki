# Setting up the Gateway
Ensure that the **boot jumper** is set to **USB** instead of PI. You can find the boot jumper between the Power Input, HDMI, and USB.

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
You can either do it using [homebrew](https://formulae.brew.sh/formula/libusb) with `brew install libusb` or do it manually by downloading the latest version [here](sourceforge.net/projects/libusb/files/latest/download) and installing it... But, how to install it? Ok, follow the steps below.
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


***


5. Check the disk number corresponding to the raspberry with `diskutil list`, should be an 'external, physical' ~8/16/32 GB device, like /dev/disk3.
```bash
/dev/disk3 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *7.8 GB     disk3
   1:             Windows_FAT_32 boot                    268.4 MB   disk3s1
   2:                      Linux                         7.5 GB     disk3s2
```

6. Unmount the unit. `diskutil unmountDisk /dev/disk3`.

7. Write the OS image to the card `sudo dd if=2020-08-20-raspios-buster-armhf-lite.img of=/dev/3disk3 bs=4m`. It will take a while to complete, so just wait. If you want to monitor the progress of the copy, use the `pv` command, like `pv 2020-08-20-raspios-buster-armhf-lite.img | sudo dd bs=4m of=/dev/3disk3`.

## Important Links
[Raspberry Pi Tutorial](https://www.raspberrypi.org/documentation/hardware/computemodule/cm-emmc-flashing.md)  
[OSX Steps](https://www.jeffgeerling.com/blog/2020/flashing-raspberry-pi-compute-module-on-macos-usbboot)  
[OSX Steps Option 2](http://www.uugear.com/portfolio/flashing-the-raspberry-pi-compute-module-emmc-under-mac-os/)  
[USB boot Library](https://github.com/raspberrypi/usbboot)  