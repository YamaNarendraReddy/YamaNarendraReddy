# ⚡ Yama Narendra Reddy (Indra)

**Embedded Systems · Linux Internals · Baremetal Robotics · Physical AI**  
*B.Tech CSE (IoT), Expected 04/2027 · Building toward Systems & Robotics Engineering Roles in Japan (JLPT Track)*

[![Portfolio](https://img.shields.io/badge/Portfolio-yamanarendrareddy.github.io-0f172a?style=flat-square&logo=githubpages&logoColor=white)](https://yamanarendrareddy.github.io)
[![IndraOS-Light Image](https://img.shields.io/badge/IndraOS--Light-Download_Image-10b981?style=flat-square&logo=linux&logoColor=white)](https://yamanarendrareddy.github.io/IndraOS-Light)
[![Upwork](https://img.shields.io/badge/Upwork-Freelancer-14a800?style=flat-square&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~0128349d60b91cf315)

> *"Software is great, but software that moves the physical world is better."*

> [!TIP]
> **No monitor or keyboard required.** IndraOS-Light boots fully headless: connect power and network, then open **`http://indra.local`** (or the board's IP address) from your **laptop or phone** and use the full **Maya** desktop in your browser. No HDMI display, USB keyboard, or mouse is needed on the board.

---

## 🏆 Flagship Embedded & Systems Projects

### 1. [IndraOS-Light](https://github.com/YamaNarendraReddy/IndraOS-Light) — Minimal Headless `aarch64` Linux OS *(GPL-2.0-only)*
> **Download & Docs:** [yamanarendrareddy.github.io/IndraOS-Light](https://yamanarendrareddy.github.io/IndraOS-Light)

- Reproducible from-scratch 64-bit ARM OS built around **Mainline Linux 6.18 LTS** + **Ubuntu 24.04 (`noble`) arm64 glibc** + **BusyBox `init`**.
- Boots across **Raspberry Pi 3/4/5/Zero 2 W**, **UEFI (`systemd-boot` `BOOTAA64.EFI`)**, and **U-Boot SBCs** without X11/Wayland/systemd overhead.
- Includes **`indrad`** (zero-dependency C++17 HTTP/SSE/WebSocket desktop on port 80), web terminal (`ttyd`), `gpiod` hardware GPIO control, USB tethering (`usb0`), Wi-Fi (`wpa_supplicant`), and `indra-install-ros2` for ROS 2 Jazzy.

### 2. [Core-IDS](https://github.com/YamaNarendraReddy/core-ids) — Baremetal-First Cyber-Physical IDS & STO Guard *(Apache-2.0)*
> **Single-Header Drop-In SDK:** `#include <core-ids.h>` for **C11 · C++20 · ESP-IDF · Arduino IDE · PlatformIO**

- Zero-heap, deterministic **Intrusion Detection & Active Safe-Stop (`STO`)** engine engineered for **ESP32 / ESP32-S3**, **no-OS RPi3 AArch64 (`BCM2837` MMIO)**, Linux edge gateways (IndraOS-Light / RPi / Jetson), and **ROS 2 Jazzy**.
- Detects **17 attack & fault classes** across 4 tiers: COBS/CRC-32/HMAC-SHA256 & AEAD v2 wire auth + anti-replay, CAN/TWAI E2E guard, 2-DOF **Kalman innovation $\chi^2$**, two-sided **CUSUM drift**, DDS GID pinning, and hardware STO readback fault latching.
- **Measured on real `ESP32-D0WDQ6` (`240 MHz`):** `5,792 B` engine state, `0 B` heap leaked, **`~9.7 us` (`2,325–2,343` cycles)** steady-state tick latency, driving hardware motor `STO_EN` (`GPIO 4`) + active intrusion DC buzzer (`GPIO 2` / `D2`).

---

## 🛠️ Other Engineering Work & Active Research

| Project | Focus & Status |
| :--- | :--- |
| **[Tarka-C](https://github.com/YamaNarendraReddy/Tarka-C)** | Logic-oriented diagnostic teaching compiler inspired by *Tarka-shastra* (formal memory-safety & UB proof architecture under re-design) |
| **[Telugu-Japanese-OCR](https://github.com/YamaNarendraReddy/Telugu-Japanese-OCR)** | Multilingual OCR and translation pipeline extracting Telugu and Japanese script *(Python)* |
| **Goodix 501C-SPI Linux Driver** | Custom Linux kernel SPI driver & low-level protocol reverse engineering *(research completed; paused pending sensor docs)* |
| **Sim-to-Real Dexterous Manipulation** | Vision-Language-Action (VLA) policy training in simulation for physical industrial manipulation *(Research)* |
| **MCAP File Analysis (MCP)** | Telemetry and kinematic extraction from ROS 2 `.mcap` recordings using the Model Context Protocol *(Planned)* |

---

## 🗺️ Current 6-Month Engineering Focus

1. **Linux System Internals & Custom Syscalls** — Kernel internals, character/SPI drivers, low-level diagnostics (`gdb`, `strace`, `perf`, `bpftrace`, `valgrind`).
2. **Zephyr RTOS** — Deterministic real-time threads, DeviceTree bindings, MCU firmware architecture (`v4.5` SDK).
3. **Edge ML & Computer Vision** — Lightweight on-device inference & hardware quantization for constrained edge targets.
4. **Hardware–Software Integration & Control** — End-to-end bus debugging (**CAN / SocketCAN**, **SPI**, **I2C**, **MQTT**, **CoAP**) across **ESP32**, **Raspberry Pi 3**, **STM32**, and **ROS 2 Jazzy**.

---

## 🧰 Technical Stack

**Languages & Low-Level**
<p>
  <img src="https://img.shields.io/badge/C-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/C++20-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++20" />
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/Rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
</p>

**Embedded, OS & Robotics**
<p>
  <img src="https://img.shields.io/badge/Linux_Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu Linux" />
  <img src="https://img.shields.io/badge/Zephyr_RTOS-78290F?style=for-the-badge" alt="Zephyr RTOS" />
  <img src="https://img.shields.io/badge/ROS_2_Jazzy-%230A0FF9.svg?style=for-the-badge&logo=ros&logoColor=white" alt="ROS 2 Jazzy" />
  <img src="https://img.shields.io/badge/ESP32_%2F_ESP--IDF-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32 / ESP-IDF" />
  <img src="https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=Raspberry-Pi&logoColor=white" alt="Raspberry Pi" />
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white" alt="Arduino" />
</p>

**Edge AI, Buses & Tooling**
<p>
  <img src="https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/CAN_%7C_SPI_%7C_I2C-334155?style=for-the-badge" alt="CAN SPI I2C" />
  <img src="https://img.shields.io/badge/MQTT_%7C_CoAP-660066?style=for-the-badge" alt="MQTT CoAP" />
</p>

**Spoken Languages**
<p>
  <img src="https://img.shields.io/badge/Telugu-Native-brightgreen?style=for-the-badge" alt="Telugu Native" />
  <img src="https://img.shields.io/badge/English-Professional-blue?style=for-the-badge" alt="English Professional" />
  <img src="https://img.shields.io/badge/Hindi-Conversational-orange?style=for-the-badge" alt="Hindi Conversational" />
  <img src="https://img.shields.io/badge/Japanese-Learning_(JLPT)-red?style=for-the-badge" alt="Japanese Learning" />
</p>
