# Radio Telemetry System PCB Designs

## Editing the design
The board designs are made using [KiCad](https://www.kicad.org/), wich you can download on their home page. This repository contains designs for the entire board but also a library of individual components used in this project.

In order to assist with routing, we used the [freerouting](https://www.freerouting.app/) plugin, which you can install if you wish from the KiCad plugin manager.

## Building the board

### Required components
Prices are estimates and may have changed. Many parts only come in multi-packs. "Qty used on boards" is how many get soldered on, and "Order" is how many listings to buy.

#### Board components
| Component | Qty used on boards | Order | Used on | Est. price | Link |
|---|---|---|---|---|---|
| HiLetgo ESP32-DevKitC (ESP32-WROOM-32U), 2 pack | 1 | 1 pack | Data board (the other one will be the receiver) | $15.19 | [Amazon](https://www.amazon.com/HiLetgo-ESP32-DevKitC-ESP32-WROOM-32U-ESP-WROOM-32U-Development/dp/B09KLS2YB3) |
| Adafruit Ultimate GPS FeatherWing | 1 | 1 | Data board | $24.95 | [Adafruit](https://www.adafruit.com/product/3133) |
| Adafruit 10-DOF IMU (L3GD20H + LSM303 + BMP180)* | 1 | 1 | Data board | $29.95 | [Adafruit](https://www.adafruit.com/product/1604) |
| ADS1115 16-bit ADC board, 2 pack | 2 | 1 pack | Data board | $8.99 | [Amazon](https://www.amazon.com/ACEIRMC-Converter-Programmable-Amplifier-Development/dp/B07W6481Y2) |
| MicroSD card SPI module, 6 pack | 1 | 1 pack | Data board | $6.99 | [Amazon](https://www.amazon.com/WWZMDiB-Module-Adapter-Memory-Shield/dp/B0BV8ZQ81F) |
| RJ45 PCB mount Ethernet jack, 10 pack | 2 | 1 pack | Both boards (1 each) | $9.99 | [Amazon](https://www.amazon.com/Willwin-Shielded-Network-Modular-Connector/dp/B07547DSN2) |
| 5.5x2.1mm PCB mount barrel jack, 100 pack | 1 | 1 pack | Data board | $12.99 | [Amazon](https://www.amazon.com/gp/product/B0BJ1SN1NQ) |
| Female 2.54mm pin headers (to socket the modules), 10x 40 pin | Cut to length | 1 pack | Data board | $5.99 | [Amazon](https://www.amazon.com/HiLetgo-Single-Female-2-54mm-Vertical/dp/B00VVI1L1W) |
| 5mm pitch screw terminals, 2 & 3 pin (60 pcs) | 3x 2 pin, 2x 3 pin | 1 pack | Both boards | $8.99 | [Amazon](https://www.amazon.com/KeeYees-60pcs-Terminal-Connector-Arduino/dp/B07H5G7GC6) |
| 1/4W through-hole resistor kit (includes 220Ω, 1KΩ, 2KΩ) | 3x 220Ω, 3x 1KΩ, 6x 2KΩ | 1 kit | Both boards | $9.99 | [Amazon](https://www.amazon.com/dp/B08FD1XVL6) |
| 3mm through-hole LED assortment (red, green, white, etc.) | 3 (red, green, white) | 1 kit | Control board | $5.98 | [Amazon](https://www.amazon.com/dp/B0GKF59CQ4) |
| 12mm tactile push button, 15 pack | 1 | 1 pack | Control board | $5.95 | [Adafruit](https://www.adafruit.com/product/1009) |
| M3 standoff & screw kit | 5 (one per mounting hole) | 1 kit | Both boards | $14.99 | [Amazon](https://www.amazon.com/M3-Motherboard-Standoffs-Raspberry-Electronic/dp/B0G3SSFCL9) |
| | | | | **~$160.94** | |

**\*Note:** The Adafruit 10-DOF IMU is out of production. Next year's design will switch to a different IMU.

#### Additional Components
| Component | Order | Est. price | Link |
|---|---|---|---|
| High gain WiFi antennas, 2 pack | 1 pack | $9.99 | [Amazon](https://www.amazon.com/Wireless-Bluetooth-Security-Surveillance-PC%EF%BC%8811-4in%EF%BC%89/dp/B07YRSPRK6) |
| IPEX to SMA adapter cables, 5 pack | 1 pack | $9.99 | [Amazon](https://www.amazon.com/Rydocyee-Bulkhead-Connecting-Wireless-Motherboard/dp/B0CS64GHTX) |
| GPS antenna | 1 | $8.99 | [Amazon](https://www.amazon.com/Bingfu-Waterproof-Navigation-Connector-Tracking/dp/B07R7RC96G) |
| 3ft SMA cable, 2 pack | 1 pack | $7.99 | [Amazon](https://www.amazon.com/uxcell-Male-Coaxial-Cable-RG174/dp/B07SZ24TQD) |
| 8ft Ethernet cable (connects the two boards) | 1 | $8.79 | [Amazon](https://www.amazon.com/Cable-Matters-Ethernet-Patch-Black/dp/B0CP9XVVZX) |
| CR1220 coin cell for the GPS module (optional) | 1 | $0.95 | [Adafruit](https://www.adafruit.com/product/380) |
| USB to 5.5x2.1mm barrel jack power cable | 1 | $7.99 | [Amazon](https://www.amazon.com/Charging-Universal-5-5x2-1mm-Connector-Compatible/dp/B0BXPXZMSP) |
| 4GB microSD card | 1 | $8.67 | [Amazon](https://www.amazon.com/Lerdisk-Wholesale-4GB-Produced-Authorized/dp/B0D3D33YV7) |
| | | **~$63.36** | |

### Ordering the PCB
We had [JLCPCB](https://jlcpcb.com/) fabricate our boards, which for this design costs around $10.

Head over to their website for instuctrions on how to export the design from KiCad.

## When you've built the board
Head back to [Radio-Telemetry](https://github.com/HHS-EVGP/Radio-Telemetry) for instructions on running the whole data system. If you have any other questions, feel free to ask us!

**Looking for a way to mount the boards to your car?** Check out our public mounting designs [here](https://cad.onshape.com/documents/24c5353d445b6bde530ad9ff).
