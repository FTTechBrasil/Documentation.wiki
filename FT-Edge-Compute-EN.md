## Overview

The **FT Edge Compute** is a robust and versatile edge computing device specifically designed for Industry 4.0 and Industrial Internet of Things (IIoT) applications. It integrates local data processing, native connectivity, and extensive modular expandability within an IP65 aluminum industrial enclosure, ensuring reliable operation in challenging environments. With Linux OS support and a vast communication ecosystem, the FT Edge Compute is the ideal solution for IIoT gateways, remote telemetry, monitoring, and industrial automation.

### Product Showcase Video

Watch the video to see the FT Edge Compute in action and understand its key features and use cases.

[![FT Edge Compute Showcase](https://img.youtube.com/vi/AUFiYagPdAU/hqdefault.jpg)](<div className="video-container mb-3"><iframe width="100%" height="315" src="https://www.youtube.com/embed/572" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div> "Click to watch: FT Edge Compute - FTTech")

## Key Highlights

*   **Powerful Edge Computing:** Performs local storage (datalogger), timestamping (RTC), and on-device data analytics for real-time processing and rapid decision-making.
*   **Essential Native Connectivity:** Features integrated Gigabit Ethernet (with performance equivalent to Raspberry Pi 4), dual-band Wi-Fi (2.4 GHz and 5.0 GHz), and Bluetooth Low Energy (BLE) 5.0, requiring no additional modules.
*   **Advanced Modular Expandability:**
    *   **Up to 2 MikroBUS Slots:** Compatible with over 700 "Click Boards" for integrating industrial interfaces (RS485/RS232, 4-20 mA), analog and digital inputs/outputs, various sensors, and additional peripherals.
    *   **Up to 2 mPCIe Slots:** Allows integration of cellular modems (LTE, LTE-M, NB-IoT, GSM, LoRaWAN), extra storage, specific accelerators, or dedicated processing modules.
*   **Industrial Robustness:** Aluminum enclosure with IP65 protection and passive thermal dissipation, suitable for harsh environments.
*   **Flexible Power Options:** Operates on 12 VDC (power supply sold separately) and offers "Smart Power" options for compatibility with 110/220 VAC, Power over Ethernet (PoE - with external module), solar power, and batteries.
*   **Open and Flexible Software:** Runs Linux, supporting services, containers (Docker/Podman), and various IIoT stacks, including Python, Node-RED, Go, C/C++, MQTT, HTTPS/REST, Modbus, and OPC UA.

## Detailed Technical Specifications

### Processing and System
*   **CPU/SoC:** Based on an embedded computing module with a Broadcom BCM2711 quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz. Suitable for gateway, telemetry, and data analytics workloads.
*   **Operating System:** Linux (headless), with robust support for services and container technologies.
*   **Performance:** Varies depending on the specific variant of the embedded computing module.

### Memory and Storage
*   **RAM:** Options of 1GB, 2GB, 4GB, or 8GB LPDDR4-3200 SDRAM with ECC (Error-Correcting Code), depending on the variant.
*   **Internal Storage:** 8 GB, 16 GB, or 32 GB eMMC, or no eMMC, depending on the variant.
*   **Storage Expansion:** Dedicated slot for a microSD card, allowing for increased capacity and/or system recovery.

### Network and Communications (Native)
*   **Ethernet:** 10/100/1000 Mb/s (Gigabit Ethernet), compliant with IEEE 802.3u/ab standards, with performance equivalent to Raspberry Pi 4.
*   **Wi-Fi:** Supports 2.4 GHz and 5.0 GHz bands, compliant with IEEE 802.11 b/g/n/ac.
*   **Bluetooth:** Version 5.0 with Bluetooth Low Energy (BLE).

### Expansions and Advanced Connectivity
*   **MikroBUS Slots:** Up to 2 slots per unit.
    *   **Industrial Interfaces:** RS485/RS232 (with Modbus RTU support), 4-20 mA.
    *   **I/O:** Analog and digital inputs/outputs, signal conditioning, various sensors.
    *   **Others:** Additional Ethernet, specialized peripherals.
*   **mPCIe Slots:** Up to 2 slots per unit.
    *   **Modems:** LTE, LTE-M, NB-IoT, GSM, XBee, Zigbee, LoRaWAN for cellular and LPWAN connectivity.
    *   **Storage:** Options for additional high-speed storage.
    *   **Accelerators:** Modules for hardware acceleration (e.g., AI inference) or dedicated processing.

### Data and Time Features
*   **Datalogger:** Local data storage capability for continuous logging.
*   **RTC (Real-Time Clock):** Integrated real-time clock for precise and reliable timestamps, even during power loss.

### Power and Energy
*   **Input Voltage:** 12 VDC.
*   **Power Supply:** Sold separately.
*   **Typical Minimum Consumption:** Approximately 3W at idle and 8W in operation, varying with the variant and connected peripherals.
*   **Smart Power Options:**
    *   Modules for 110/220 VAC input.
    *   PoE (Power over Ethernet) support with an external module.
    *   Efficient operation with solar panels and batteries (lead-acid or Li-ion).
    *   Hibernation and power cut-off functionalities to maximize autonomy.

### Mechanical and Environmental
*   **Enclosure:** Robust aluminum with integrated heat sink.
*   **Protection Rating:** IP65 (total protection against dust and water jets).
*   **Dimensions (L x H x D):** 120 mm x 71.3 mm x 140 mm.
*   **Operating Temperature:** –20ºC to 75ºC.
*   **Operating Humidity:** Non-condensing.

## Software and Applications

Running Linux, the FT Edge Compute is a versatile platform for:
*   **IIoT Gateways:** Data collection, filtering, aggregation, and buffering before cloud transmission.
*   **Remote Telemetry:** Asset monitoring in hard-to-reach locations with cellular or LPWAN connectivity.
*   **Industrial Monitoring and Automation:** Integration with sensors and actuators for process control.
*   **Control and Supervision:** Actuation of motors and pumps via external actuators, with support for Click Board relays.
*   **Edge Analytics:** Local data processing for immediate insights and operational optimization.
*   **Flexible Development:** Support for various programming languages (Python, Go, C/C++) and environments like Node-RED for rapid prototyping.

## Contents and Included Items

*   FT EDGE COMPUTE Unit.
*   **Note:** The 12 VDC power supply is sold separately. Other accessories may vary depending on the chosen configuration.

## Important Notes

*   CPU, RAM, and eMMC specifications are dependent on the specific embedded computing module variant used.
*   The availability of exposed I/Os and environmental ranges may be influenced by additional modules installed.
*   Energy consumption varies with hardware configuration and connected peripherals.

## References and More Information

*   **Product Page:** [https://www.fttech.com.br/edge-compute/](https://www.fttech.com.br/edge-compute/) 

---