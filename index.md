---
layout: default
---

I am an adjunct professor at Pontificia Universidad Javeriana (Bogotá, Colombia) and an M.S. student in
Electronic Engineering. I work on neuromorphic hardware and bare-metal embedded systems.

## Research

**Neuromorphic Processor for Time-Series Analysis**: M.S. thesis, Pontificia Universidad Javeriana, 2025–2026.

- A 100-core spiking processor built on Ta₂O₅ memristor crossbars (128 × 256 per core, differential 1T1M cells
  with GF180MCU selectors) and analog DEXAT neurons, with time-to-first-spike input encoding.
- Designed and verified in SPICE simulation (Xyce). The crossbar reproduces the vector-matrix product on real
  samples, and the full core matches the spike count of the software model.
- The whole system draws 0.542 W. On nine time-series datasets, an NVIDIA RTX 3060 Ti uses 68.9 to 2465 times more
  energy per inference at batch size 1, and 1.13 to 77.9 times more at batch size 64. Mean accuracy is 79.81 %,
  against 81.47 % for the best digital network.

## Teaching

**Introduction to Embedded Programming**: from C fundamentals to bare-metal programming of APM32 (Arm Cortex-M3)
boards through direct register access.

- [APM32 Station](https://apm32-station.onrender.com): a browser IDE for the course. Students write C, compile it
  on a cloud ARM-GCC service and flash the board over WebUSB.
  Code: [frontend](https://github.com/CarlosAndresErazoGarzon/APM32-Baremetal-Frontend),
  [backend](https://github.com/CarlosAndresErazoGarzon/APM32-Baremetal-Backend),
  [bare-metal template](https://github.com/CarlosAndresErazoGarzon/APM32-Baremetal).

**Computer Organization and Architecture**: data representation, bit-level operations and assembly programming.

- [ArquiSim](https://github.com/CarlosAndresErazoGarzon/ArquiSim): a terminal simulator of a reduced 32-bit MIPS
  processor. It assembles a program, loads it into RAM and runs it instruction by instruction.
- [PDUA-Station](https://github.com/CarlosAndresErazoGarzon/PDUA-Station): a browser simulator of the PDUA teaching
  processor (16 instructions, accumulator architecture).

## Projects

- **Hydroponics controller board** (2026): a KiCad PCB in two versions, one with a Particle P2 and one with an
  ESP32-S3.
- [Hum_nodes](https://github.com/CarlosAndresErazoGarzon/Hum_nodes) (2026): soil-moisture monitoring with four
  WiFi nodes (Particle Argon and Photon 2) that publish over MQTT to a Particle Tachyon acting as local broker and
  server.
- [Particle Photon 2 DeviceOS explorer](https://github.com/CarlosAndresErazoGarzon/particle-deviceos-explorer) and
  [FTDI debugging](https://github.com/CarlosAndresErazoGarzon/particle-p2-ftdi-debug): a hybrid RTOS architecture
  on the Photon 2, and on-chip debugging with OpenOCD and an FT2232H programmer.
- Bare-metal on other microcontrollers:
  [STM32](https://github.com/CarlosAndresErazoGarzon/STM32-Baremetal),
  [STM32 Nucleo](https://github.com/CarlosAndresErazoGarzon/STM32NUCLEO-baremetal),
  [CH32](https://github.com/CarlosAndresErazoGarzon/CH32-Baremetal).
- **Nitrogen and water irrigation** (Purdue University, 2024): Particle P2 control of water injectors through
  multiplexers and relays, with a Python (Flet) app.
- [Automatic irrigation for coriander germination](https://github.com/CarlosAndresErazoGarzon/irrigacionInteligentePG)
  (B.S. degree project, 2023): Particle microcontrollers connected to Google Cloud (Pub/Sub, Functions,
  Datastore) feeding an LSTM model.

## Experience

- **Adjunct Professor**, Pontificia Universidad Javeriana, 2025–present.
- **Visiting Scholar**, Agricultural & Biological Engineering, Purdue University, 2024.
- **Junior Full-stack Developer**, Lineup, 2023.

## Education

- **M.S. Electronic Engineering**, Pontificia Universidad Javeriana, 2025–present.
- **B.S. Systems Engineering**, Pontificia Universidad Javeriana, 2018–2023.

## Skills

C (bare-metal), Python, C++, Arm development (APM32, STM32), Particle, KiCad, SPICE (Xyce), Linux, Git,
Google Cloud, LaTeX.
