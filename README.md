# nfc-advent

Hello,everyone this is a custom NFC business card PCB designed in **EasyEDA**

## Features
- **Built-in PCB Antenna:** 13.56 MHz spiral coil footprint 
- **Two-Layer Design:** Routed on Top and Bottom copper layers using vias.

<img width="1388" height="734" alt="image" src="https://github.com/user-attachments/assets/1789da22-7f06-4853-9d24-f895cd3458fe" />
<img width="1016" height="788" alt="image" src="https://github.com/user-attachments/assets/da800021-ae8c-496a-a71c-c8734dd218d5" />

## Schematic Connections
- **Antenna (`U2`):** Connected to `LA` (pin 1) and `LB` (pin 8) of `U1`.
- **Power:** `VCC` (pin 6) and `VOUT` (pin 7) tied together; `VSS` (pin 2) connected to `GND`.
