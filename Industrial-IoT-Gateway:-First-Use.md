# Table of Contents
- [Introduction](#Introduction)
- [Boot Mode](#Boot-Mode)
- [Find the board`s IP address](#Find-the-boards-IP-address)
  - [Angry IP Scanner](#Angry-IP-Scanner)
  - [Command Line](#Command-Line)
- [SSH Connection](#SSH-Connection)

# Introduction
Here we are going to show you how to connect to your gateway in a headless manner, meaning that you won't need a monitor to use as it's head, neither keyboard and mouse. By following the instructions below you will be able to connect to it using SSH, so you can code, configure, upload and download files, etc.

You will need:
* Raspberry Pi Compute Module
* Micro USB cable
* Ethernet Cable
* 5V/12V DV Power Source (Check internal connection)

# Boot Mode
You need to set the board into boot mode to read the pi compute module, like we [instructed here](https://github.com/FTTechBrasil/Documentation/wiki/Industrial-IoT-Gateway:-Flashing-The-Raspberry-OS#Windows-RPi-Boot). 

[[/images/fttech/IIoT_Gateway_Board.png | width = 450px]]

Now that you are able to see a `boot` drive in your computer, create a file named "ssh", without any extension's format or content.

[[https://hackernoon.com/hn-images/0*z9-QmlW-rVcKeWCq.png | width = 700px]]

If you're using Linux/OSX, you can just replace the PATH_TO_DRIVE variable and run: 
```bash
echo >> PATH_TO_DRIVE/boot/ssh
```

Then remove your USB, change the jumper back to PI, and connect the power source and ethernet cable.

[[/images/fttech/Industrial iot Gateway_External_Connected.png | width = 500px]]

# Find the board`s IP address
We are going to go through two options on how to find it.

## [Angry IP Scanner](https://angryip.org/download)
Although we prefer to use this program, use it at your own risk. Angry IP Scanner pings each IP address to check if it’s alive, then optionally it is resolving its hostname, determines the MAC address, scans ports, etc.

After those steps, just press Start and it will show you all the devices. Then you can easily find the Gateway board named Raspberry.

[[/images/fttech/ssh_angryipscanner_raspberry_ip.png | width = 450px]]

In the image we can see at the board's ip address, the MAC Vendor "Raspberry Pi Foundation" and also the hostname: "raspberrypi.local", from this we can confirm that it's pretty easy to find the needed ip address.

## Command Line
To find the correct device, we are going to scan all things connected to the local network looking for the right MAC address. All raspberry devices MAC addresses start with B8:27:EB (check image above - red line). So, if you have many of them, you may want to run the command before you connect your board with the Ethernet cable and power it on, to find the new device after it.

**[Windows]** `arp -a | findstr b8-27-eb`  
**[OSX]** `arp -na | grep -i b8:27:eb`

[[/images/fttech/ssh_terminal_raspberry_ip.png | width = 450px]]

❗ If you can't find your board when using the CL, try the Angry IP Scanner.

# SSH Connection
Basically, that is all that is to do. Just connect to your device with the program that you want or just use the terminal. If you want some recommendations, we do use [Visual Studio Code](https://code.visualstudio.com/).

# [OSX | Linux] Terminal

The basic syntax of connecting to SSH is as follows:
```bash
ssh user@IP-Address
```
Replace `user` and `IP-Address` with the username and IP on the board. Hit return/enter to execute the command.

[[/images/fttech/ssh_terminal_raspberry_connection.png | width = 500px]]

The first time you connect to the server, you will be asked to verify the public key of the server. On future connections, the client will reference this verified public key to ensure that you are still connecting to the same server by referencing the known_hosts file.

# VSCode
1. Go to the extensions marketplace, search for [ms-vscode-remote.remote-ssh](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) and install the one made by Microsoft.
1. Press F1, type SSH and chose the option "Add new SSH Host".
    1. "Enter SSH Connection Command": `ssh user@ipaddress`. If not changed before, the user is `pi`.
1. Press F1, type SSH and chose the option "Connect to Host".
    1. Type your password. The default password is `raspberry`.

[[/images/fttech/ssh_vscode_addnewhost.png | width = 400px]]

[[/images/fttech/ssh_vscode_in.png | width = 500px]]

For further information about the procedure using VSCode, please check [Microsoft official guide](https://code.visualstudio.com/docs/remote/ssh-tutorial).

Now that you are connected to your raspberry, you can run programs, update it, change the configuration, navigate through files, etc.
