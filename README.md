<img width="1600" height="1600" alt="image" src="https://github.com/user-attachments/assets/36f01d8a-65f0-4d85-94a7-4f976a635d13" /><img width="1600" height="1600" alt="image" src="https://github.com/user-attachments/assets/b478ba7c-9c4f-460f-b727-72fdb353fb77" /># HamGeek PLUTO+ / PLUTO Pro+

**A 2TX / 2RX Software-Defined Radio Hardware Platform**

HamGeek PLUTO+ and PLUTO Pro+ are hardware platforms developed from the ADALM-PLUTO design concept, featuring dual-channel transmission and reception, Gigabit Ethernet connectivity, and MicroSD card support.

Designed for radio enthusiasts, engineers, researchers, and developers, the platform provides flexible hardware capabilities for SDR experimentation, signal processing, and communication system development.

**Official Website:** [HamGeek](https://www.hgeek.com/)

**Product Page:** [HamGeek PLUTO+ / PLUTO Pro+](https://www.hgeek.com/products/pluto-sdr-transceiver-radio-70mhz-6ghz-software-defined-radio-for-ethernet)

---

## Product Overview

![HamGeek PLUTO+ Product Overview](images/pluto-plus-product-overview.jpg)

The HamGeek PLUTO+ family provides a flexible hardware platform with two transmit channels and two receive channels.

Key hardware features include:

- 70 MHz–6 GHz operating range
- 2 Transmit / 2 Receive channels
- AD9363 transceiver
- Xilinx Zynq 7010 SoC
- 512 MB RAM
- 32 MB Flash
- Gigabit Ethernet connectivity
- USB 2.0 OTG
- MicroSD card boot support
- 40 MHz VCTCXO reference clock
- External reference clock input

## Key Features

### 1. Dual-Channel Architecture

The platform supports two transmit channels and two receive channels, providing flexible configurations for multi-channel radio experiments and development.

### 2. Wide Operating Range

The hardware supports an operating range of 70 MHz to 6 GHz, making it suitable for a variety of radio frequency research and experimentation applications.

### 3. Gigabit Ethernet Connectivity

Gigabit Ethernet provides a network interface for supported host and software configurations.

### 4. MicroSD Card Support

The hardware supports MicroSD card boot functionality through the appropriate jumper configuration.

### 5. Reference Clock Options

The onboard 40 MHz VCTCXO provides a reference clock with a specified stability of 0.5 ppm.

An external reference clock can also be connected through the dedicated IPEX interface.

## Hardware Specifications

| Parameter | Specification |
|---|---|
| Product Family | HamGeek PLUTO+ / PLUTO Pro+ |
| Operating Range | 70 MHz – 6 GHz |
| Transmit Channels | 2 |
| Receive Channels | 2 |
| Transceiver | AD9363 |
| FPGA / SoC | Xilinx Zynq 7010 |
| FPGA Logic | 28K LUTs |
| RAM | 512 MB |
| Flash | 32 MB |
| Reference Clock | 40 MHz VCTCXO |
| Clock Stability | 0.5 ppm |
| Ethernet | Gigabit Ethernet |
| USB | USB 2.0 OTG |
| Storage | MicroSD card boot support |
| Power Input | 5V ± 0.5V, 2A |
| Power Connector | Micro USB |

*Specifications are based on the published hardware documentation. Please check the selected hardware revision for version-specific details.*

## Hardware Interfaces

![PLUTO+ Hardware Interfaces](images/02-pluto-interfaces.jpg)

The board provides several hardware interfaces and configuration jumpers.

### Jumper Configuration

Please note that all I/O signal levels are 1.8V.

| Function | Configuration |
|---|---|
| Official ADI PlutoSDR firmware | Connect URST to MIO52 |
| Ethernet support with Pluto+ firmware | Connect URST to MIO46 |
| MicroSD boot | Connect SD-H to 1V8 |
| JTAG debugging | Connect JTAG# to GND |
| External reference clock | Connect EXCLK to GND |

*Verify the jumper labels and hardware revision before changing any configuration.*

### PTT Interface

The PTT interface drives optocouplers through GPIO0 (MIO0). An external relay or control circuit is required.

### External Reference Clock

An external reference clock can be connected through the IPEX interface.

- Maximum specified input signal level: 3.3V
- Connect the EXCLK jumper to GND to disable the onboard reference clock when using an external clock.

### DFU Mode

The DFU function provides a recovery method for supported firmware configurations.

Refer to the appropriate firmware documentation for the recovery procedure.

## Product Versions

HamGeek offers multiple hardware and package configurations.

| Version | Description |
|---|---|
| PLUTO+ V0.32 | PLUTO+ hardware with enclosure |
| PLUTO+ V0.32 | Enclosure with four antennas |
| PLUTO Pro+ V0.37 | PLUTO Pro+ hardware with enclosure |
| PLUTO Pro+ V0.37 | Enclosure with four antennas |

Please refer to the official product page for current configuration and availability information.

## Product Gallery

### Product Appearance

![PLUTO+ Angled Front View](images/01-pluto-product.jpg.jpg)

![PLUTO+ SMA Connectors](images/pluto-plus-sma-connectors-view,jpg.jpg)

![PLUTO+ Front Angle](images/pluto-plus-angle-front-view.jpg)

![PLUTO+ Rear Ports](images/pluto-plus-rear-ports-view.jpg)

![PLUTO+ Interface Details](images/pluto-plus-angled-front-view.jpg.jpg)

![PLUTO+ Top View](images/pluto-plus-top-view.jpg)

(images/05-pluto-pcb.jpg)

### PCB and Hardware Details

![PLUTO+ PCB Details](images/05-pluto-pcb.jpg)

### Software Interface

![Software Interface](images/06-pluto-software.jpg)

## Documentation

This repository is intended to provide product information and hardware documentation for HamGeek PLUTO+ and PLUTO Pro+.

Additional technical documents and resources may be added as they become available.

- Hardware specifications
- Hardware interface references
- Jumper configuration information
- Product photographs
- User documentation

## Applications

The platform can be used in a range of development and research environments, including:

- SDR hardware experimentation
- Radio communication research
- Multi-channel signal processing
- Embedded hardware development
- RF system prototyping
- Engineering education and laboratory projects

Actual functionality depends on the firmware, software, host system, and hardware configuration being used.

## Official Product & Support

For product details, purchasing information, and additional support, please visit:

**Official Website:**  
https://www.hgeek.com/

**Product Page:**  
https://www.hgeek.com/products/pluto-sdr-transceiver-radio-70mhz-6ghz-software-defined-radio-for-ethernet

**Contact:**  
hamgeek@163.com

---

*HamGeek is committed to providing hardware platforms and technical resources for radio enthusiasts, engineers, and developers.*

© HamGeek. All rights reserved.
