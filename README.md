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

## 3d files

In Github, also


[board in case.step](https://cad.onshape.com/documents/a0d6862a44d8f1490d625181/w/d1c0a7312c428d017c629880/e/ddf40f8f2b0f957ec6e61953?renderMode=0&uiState=6b1c32278e857a7bb56cc98d)



[just case.step](https://cad.onshape.com/documents/1bec34c8911a5d5319a08632/w/62c4ae4e7b2c154147be3794/e/bc7fc1341d15b95ae2ca9c76?renderMode=0&uiState=6b1c33015f58123ffd82e143)



## BOM

| Part | Description | Qty | Unit | Total | Vendor | Link |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| ideaspark ESP32 Development Board 1.14" LCD | ESP32 board with integrated TFT display | 1 | $12.99 | $12.99 | Amazon | https://www.amazon.com/gp/product/B0D7S7YQMC |
| INMP441 I2S MEMS Microphone Module (3-Pack) | Voice recording microphone | 1 | $9.99 | $9.99 | Amazon | https://www.amazon.com/gp/product/B0H1D77BN8 |
| Micro SD TF Card SPI Module (6-Pack) | SD card storage interface | 1 | $6.99 | $6.99 | Amazon | https://www.amazon.com/gp/product/B0BV8ZQ81F |
| OCR 180pcs 6x6mm Tactile Push Button Kit | Go/Stop control buttons | 1 | $8.59 | $8.59 | Amazon | https://www.amazon.com/gp/product/B01MRP025V |
| JLCPCB PCB Order | Main PCB fabrication | 1 | $3.20 | $3.20 | JLCPCB | https://jlcpcb.com |
| **Tax & Shipping** | Amazon order shipping/tax | - | - | **$6.12** | - | - |
| **Grand Total** |  |  |  | **$47.88** |  |  |

# Schematic + PCB layout
PCB 

<img width="765" height="615" alt="image" src="https://github.com/user-attachments/assets/d45c034a-e717-4792-b5e9-6c780d24c52a" />

Schematic (with and without reference images)


<img width="1032" height="828" alt="Screenshot 2026-11-25 121656" src="https://github.com/user-attachments/assets/1fe56a90-8162-481a-8bbb-c84f8cc130a8" />
<img width="996" height="793" alt="Screenshot 2026-11-25 121643" src="https://github.com/user-attachments/assets/469eed9d-458e-4279-8808-4b4eb62ee82d" />


