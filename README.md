# Simple voice recorder - ESP32-based



<img width="722" height="581" alt="image" src="https://github.com/user-attachments/assets/3a161db8-a267-40c3-ae14-c5142762b3e8" />


## Why
Making a durable, easy-to-use voice recorder for my mom's classroom with a cool UI screen. No loose wires for small children to break.

## Parts
* Ideaspark ESP32 with 1.14" ST7789 TFT
* INMP441 I2S Mic Breakout
* SPI Micro SD Module + Card
* Big home limit switches
* Sockets, resistors, caps
<img width="564" height="701" alt="image" src="https://github.com/user-attachments/assets/8f2ad14d-2a28-4a2b-bf9c-86e6f9d1879d" />

## Plan
1. Route SPI/I2S once the JLCPCB KiCad board gets here
2. Plug modules into 2.54mm sockets
3. Solder switches via wires
4. Do code stuff in Arduino IDE


## BOM

| Part | Description | Qty | Unit | Total | Vendor | Link |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| Ideaspark ESP32 board with screen | Code running, breakout pins, and the small screen | 1 | $12.99 | $12.99 | Amazon/Ideaspark | https://www.amazon.com/s?k=ideaspark+esp32+display |
| Mic | Voice recording | 1 | $9.99 | $9.99 | Amazon | https://www.amazon.com/s?k=inmp441+microphone |
| SD card slot | File storage | 1 | $6.99 | $6.99 | Amazon | https://www.amazon.com/s?k=micro+sd+card+module+spi |
| Push buttons | Go/stop control | 1 | $8.59 | $8.59 | Amazon | https://www.amazon.com/s?k=6x6mm+tactile+push+button+kit |
| JLCPCB PCB order | Main PCB to put all components on it | 1 | $3.20 | $3.20 | JLCPCB | https://jlcpcb.com |
| **Tax & shipping** | For the whole order | - | - | **$6.12** | - | - |
| **Grand Total** |  |  |  | **$47.88** |  |  |

# Schematic + PCB layout
PCB 

<img width="765" height="615" alt="image" src="https://github.com/user-attachments/assets/d45c034a-e717-4792-b5e9-6c780d24c52a" />

Schematic (with and without reference images)


<img width="1032" height="828" alt="Screenshot 2026-11-25 121656" src="https://github.com/user-attachments/assets/1fe56a90-8162-481a-8bbb-c84f8cc130a8" />
<img width="996" height="793" alt="Screenshot 2026-11-25 121643" src="https://github.com/user-attachments/assets/469eed9d-458e-4279-8808-4b4eb62ee82d" />


