[README.md](https://github.com/user-attachments/files/36617885/README.md)
<div align="center">

# 🕷️ SPIDER

### Open-source 6-layer Ethernet development board · STM32H723 · KiCad

![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)
![MCU](https://img.shields.io/badge/MCU-STM32H723-03234B?logo=stmicroelectronics&logoColor=white)
![Layers](https://img.shields.io/badge/PCB-6%20layers-2E7D32)
![License](https://img.shields.io/badge/License-MIT-yellow)
[![YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20video-FF0000?logo=youtube&logoColor=white)](https://youtu.be/tD5FhxQOqb8)

</div>

---

**SPIDER** is an open-source Ethernet development board built around the **STM32H723**. It packs 10/100 Ethernet, external PSRAM and Flash, a microSD slot and three sensors into a small 6-layer board, ready for networked, data-logging and smart-home projects.

## 🎬 Video

The whole design is explained step by step, from the schematic to the PCB layout and the first test:

<div align="center">
<a href="https://youtu.be/tD5FhxQOqb8">
  <img src="images/video-thumbnail.jpg" alt="Watch the SPIDER design walkthrough on YouTube" width="70%">
</a>
<br>
<sub>▶️ Click the image to watch on YouTube</sub>
</div>

## ✨ Features

| | |
|---|---|
| **MCU** | STM32H723ZGT6 (Arm Cortex-M7, up to 550 MHz) |
| **Ethernet** | LAN8742A 10/100 PHY (RMII), RJ45 with integrated magnetics |
| **Memory** | 8 MB QSPI PSRAM + 16 MB QSPI Flash on the two OctoSPI interfaces (memory-mapped) |
| **Storage** | microSD slot (push-push, card detect) |
| **Sensors** | BME280 (temperature, humidity, pressure) · SGP40 (air quality) · ST digital microphone |
| **USB** | USB 2.0 Full Speed (device), USB-C |
| **Power** | USB powered, low-dropout 3.3 V regulator |
| **User I/O** | 3 LEDs, 2 user buttons with hardware debouncing |
| **Boot / reset** | Reset button, BOOT button and BOOT jumper for USB programming |
| **Expansion** | SPI connector (e.g. for a display) and a shared I2C / UART connector |

## 📸 Gallery

<div align="center">
<table>
  <tr>
    <td align="center"><img src="images/spider-top.jpg" alt="SPIDER top side" width="100%"><br><sub>Top side</sub></td>
    <td align="center"><img src="images/spider-bottom.jpg" alt="SPIDER bottom side" width="100%"><br><sub>Bottom side</sub></td>
  </tr>
</table>
</div>

## 🧩 PCB

- **6 layers:** Signal – GND – Power – GND – GND – Signal. Every signal layer has a ground plane right next to it.
- **Controlled impedance:**
  - 50 Ω single-ended for RMII, QSPI memories and microSD
  - 90 Ω differential for USB
  - 100 Ω differential for the Ethernet RX/TX pairs
- **Length matching** within each high-speed interface. The memories sit directly under the MCU, so every data line has the same number of vias.
- Ground vias next to every signal via for a continuous return path.
- Gold (ENIG) finish, hand-soldered prototype.

## 📄 Documentation

- [Schematic (PDF)](docs/Schematic.pdf)
- [PCB layout (PDF)](docs/PCB.pdf)

## 🤝 Sponsor

The networking demo in the video runs on **[Mongoose](https://mongoose.ws/u/yalper5)**, an open-source embedded networking library. Thanks to Mongoose for sponsoring the video!

## ⚖️ License

Released under the [MIT License](LICENSE). Feel free to use, modify and build on it.

---

<div align="center">
Made by <b>Alper Uyanık</b> · <a href="https://www.youtube.com/@bitofelectronics">Bit of Electronics on YouTube</a>
</div>
