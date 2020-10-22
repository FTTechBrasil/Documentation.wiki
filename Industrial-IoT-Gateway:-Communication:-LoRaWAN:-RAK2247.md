[[/images/lorawan/RN2247.png | width = 300px]]
 
# About

The RAK2247 WisLink LPWAN Concentrator is a LoRa Concentrator module with mini-PCIe form factor based on the SX1301. This enables easy integration into routers and other networking equipment, adding gateway capabilities. The module can be used in any embedded platform offering a mini-PCIe slot with an SPI or USB connection.

Despite its small size this is an 8 channel concentrator module. By integrating it together with a computing core a fully fledged gateway solution can easily be created.

- Mini PCIe form factor, mounted heat-sink.
- SX1301 base band processor emulates 49 x LoRa demodulators, 10 parallel demodulation paths. It supports 8 uplinks channel and 1 downlink channel.
- 2 x SX125x Tx/Rx front-ends high/low frequency.
- Built-in FT2232H for SPI to USB 2.0 conversion (optional).
- Operates at 3.3 V, making it compatible with standard 3G/LTE card slots of Mini PCI-e type.
- Tx power up to 25 dBm, Rx sensitivity down to -139 dBm @ SF12, BW 125 kHz.
- Supports the LoRaWAN 1.0.2 protocol.
- Supports global license-free frequency band (EU433, CN470, IN865, EU868, US915, AU915, KR920, AS920 and AS923).

LoRa® and LoRaWAN® are registered trademark of Semtech Corporation.

# How to use

Here we are going to explain on how to use it with our script, but as it was build just to shorten the instalation proccess, feel free to access [their documentation](https://docs.rakwireless.com/Product-Categories/WisLink/RAK2247/Quickstart/#quick-start-guide).

## Local Configuration
- Log into your device, in this case a board running Raspberry OS Lite.
- Install git so you can clone the repository.
```sh
sudo apt-get install git
```
- Clone this rep.
```sh
git clone https://github.com/FTTechBrasil/RAK2247.git
```

- Go to the cloned rep and change the `.sh` files to executables.
```sh
chmod +x *.sh
```

- Run the installation script and wait for it to complete.
```sh
sudo ./install.sh
```

By the end of this script you should see a message with your gateway's EUID, like this:
```sh
 #################################################################

                  GATEWAY EUID = B724EBFFFE80F5D5

    Open TTN console and register your gateway using your EUI: 
         https://console.thethingsnetwork.org/gateways 

 #################################################################
```

If this message didn't show up, you can check it by running `./showeui.sh`

- Check if your package fowarder is running.
```sh
service ttn-gateway status
```

## The Things Network
After the installation you can go to [TTNs Console](https://console.thethingsnetwork.org/gateways) and register your gateway using the legacy package fowarder with the `GATEWAY EUID` that you found before.

If you have any questions on how to register your gateway, please follow [TTNs tutorial](https://www.thethingsnetwork.org/docs/gateways/registration.html).

**BE AWARE** that it may take some minutes to your gateway to show as connected on TTN.

