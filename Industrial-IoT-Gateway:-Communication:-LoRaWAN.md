# Table of Contents
- [Introduction](#Introduction)
- [Installing Dependencies](#Installing-Dependencies)
- [Gateway Setup](#Gateway-Setup)
  - [n-Fuse LRWCCx-MPCIE](#n-fuse-lrwccx-mpcie)
    - [About](#about)
    - [How to use](#how-to-use)
  - [RAK2247](#rak2247)
    - [About](#about-1)
    - [How to use](#how-to-use-1)
- [Testing your gateway](#Testing-your-gateway)
  - [Setup](#setup)
  - [Testing](#testing)

# Introduction
We will be going through on how to set your Gateway to receive the packages and forward them to [The Things Network](https://www.thethingsnetwork.org/) backend service.

# Installing Dependencies
We are going to use git to clone some packages, so be sure to install it.
```bash
apt-get install git
```
# Gateway Setup
First, while the Gateway is off, connect your mPCIe LoRaWAN card to it and check the locks to see if it's secured. Then, connect a UFL antenna according to your protocol.

If you want to configure one concentrator that isn't in the list below, you will need to know the reset and the enable pin.  
**mPCIe Reset Pin:** 39  
**mPCIe Enable Pin:** 45

## n-Fuse LRWCCx-MPCIE
<img src="https://www.n-fuse.co/assets/products/lrwccx/lrwccx-mpcie_w_shield_w_label_500.png" width="300"/>

### About

The LRWCCx-MPCI is a family of LoRaWAN® concentrator cards in mini PCIe form factor based on Semtechs SX1301 or SX1308 chipset. An LRWCC card enables OEMs and system integrators to build high-performance, certified LoRaWAN® gateway solutions. Moreover, it allows to retrofit existing routers and other edge-level network equipment with LoRaWAN® gateway capabilities.

- Output power level up to 21 dBm
- Firmware upgradeable via USB DFU
- External U.FL connector 50 Ω impedance
- Up to -139dBm sensitivity with SX1257 or SX1255 Tx/Rx front-end
- Simultaneously receive 8 LoRa® channels multi-data rates (SF7 ~ SF12 / 125 kHz) + 2 mono-data rate (LoRa® 250 / 500 kHz and FSK 50 kbps)

LoRa® and LoRaWAN® are registered trademark of Semtech Corporation.

### How to use

To use the n-fuse mPCIe Lora concentrator, we recommend you to follow [these instructions](https://github.com/SWoto/nfuse-lora). However, if you want to do it in another way, we suggest you take a look at [picoGW_packet_forwarder](https://github.com/Lora-net/picoGW_packet_forwarder) and [picoGW_hal](https://github.com/Lora-net/picoGW_hal).

After following the instructions mentioned above, we assume that you also did the [TTN console](https://console.thethingsnetwork.org/gateways) configuration, so we can start testing.

## RAK2247
[[/images/lorawan/RN2247.png | width = 300px]]
 
### About

The RAK2247 WisLink LPWAN Concentrator is a LoRa Concentrator module with mini-PCIe form factor based on the SX1301. This enables easy integration into routers and other networking equipment, adding gateway capabilities. The module can be used in any embedded platform offering a mini-PCIe slot with an SPI or USB connection.

Despite its small size this is an 8 channel concentrator module. By integrating it together with a computing core a fully-fledged gateway solution can easily be created.

- Mini PCIe form factor, mounted heat-sink.
- SX1301 base band processor emulates 49 x LoRa demodulators, 10 parallel demodulation paths. It supports 8 uplinks channels and 1 downlink channel.
- 2 x SX125x Tx/Rx front-ends high/low frequency.
- Built-in FT2232H for SPI to USB 2.0 conversion (optional).
- Operates at 3.3 V, making it compatible with standard 3G/LTE card slots of Mini PCI-e type.
- Tx power up to 25 dBm, Rx sensitivity down to -139 dBm @ SF12, BW 125 kHz.
- Supports the LoRaWAN 1.0.2 protocol.
- Supports global license-free frequency band (EU433, CN470, IN865, EU868, US915, AU915, KR920, AS920, and AS923).

LoRa® and LoRaWAN® are registered trademark of Semtech Corporation.

### How to use

Rak has good documentation built on top of its products and this one isn't an exception. [Here](https://docs.rakwireless.com/Product-Categories/WisLink/RAK2247/Quickstart/#quick-start-guide) you can find how to start using it but we will explain it.

You can follow their documentation linked before or [our guide](https://github.com/FTTechBrasil/Documentation/wiki/Industrial-IoT-Gateway:-Communication:-LoRaWAN:-RAK2247) to help you. What we did is shorten the steps by using a script, so you have less work to do.

# Testing your gateway
To test if our gateway is working we used an [Arduino DUE](https://store.arduino.cc/usa/due), mainly because of the 3.3v logic, and an [RN2903 from microchip](https://www.microchip.com/wwwproducts/en/RN2903), both with US frequency bands (US902-928).

## Setup

1. You only need to connect four pins from the RN2903 to the Arduino Due.  
  
| RN2903 | Due |
|:------:|:---:|
| 3.3    | 3.3 |
| GND    | GND |
| UARTRX | TX1 |
| UARTTX | RX1 |

2. Install the Arduino Due board by going to `Tools>Board>Board Manager` and searching for `Arduino SAM Boards (32-bits ARM Cortex-M3)` and hitting install. If you have further questions, please check [Getting started with the Arduino Due](https://www.arduino.cc/en/Guide/ArduinoDue).

3. Install [TTN's library](https://www.thethingsnetwork.org/docs/devices/arduino/ide.html#setup).

4. [Add an application on TTN](https://www.thethingsnetwork.org/docs/applications/add.html).

5. [Register a new device](https://www.thethingsnetwork.org/docs/devices/registration.html). Here, let the default Over The Air Activation, and use the RN2903 EUI when registering. If you don't know your Device EUI and don't have any easy way to send an AT Commands to it, you can upload a TTNs library example and just replace the defined freqPlan, then it will print your Device EUI.

[[/images/lorawan/rn2903_deviceeui.png | width = 400px]]

6. Use a basic code to test the end-node connecting with the LoRa network and the gateway forwarding these messages to TTN's backend. We are going to use the [TheThingsMessage Example](https://github.com/TheThingsNetwork/arduino-device-lib/blob/master/examples/TheThingsMessage/Send/Send.ino) that uses OTAA and sends some simulated sensors data. For further reading go to [TTN Arduino Library Usage Guide](https://www.thethingsnetwork.org/docs/devices/arduino/usage.html).  

    - Change the `appEui` and `appKey` variables accordingly to the values found on your console.  

    - Change the spreading factor (SF) and frequency subband (FSB) in the object declaration: `TheThingsNetwork ttn(loraSerial, debugSerial, freqPlan, sf, fsb);`. Here we used sf=8 and fsb=1. Remember to check the used FSB on your gateway's `global_config.json` file.  

    - Change the `freqPlan`.  

In the end, you should have something like this:
```cpp
// Set your AppEUI and AppKey
const char *appEui = "70B3D57ED00350DB";
const char *appKey = "0E9CA79F5ECB12FAEDEFF8790CB9A491";

#define loraSerial Serial1
#define debugSerial Serial

// Replace REPLACE_ME with TTN_FP_EU868 or TTN_FP_US915
#define freqPlan TTN_FP_US915

TheThingsNetwork ttn(loraSerial, debugSerial, freqPlan, 8, 1);

devicedata_t data = api_DeviceData_init_default;
```

## Testing

1. Check if your gateway's Status on TTN is connected.
2. Upload the code to your Due board and open the console.
3. After configuring the channels, it will try to join through OTAA. If you failed to join, check the object parameters (`fsb` and `sf`), `appEui` and `appKey`.

[[/images/lorawan/arduino_ttn_joinstatus.png | width = 400px]]

4. Go to your device on TTN Console and check its status/frames up. You may also check the Data tab.

[[/images/lorawan/ttn_application_Data.png | width = 550px]]