# 🔢 Binary Counter – LED Blinking using Verilog HDL | Basys 3 FPGA

## 📌 Project Overview

This project implements a **Binary Counter using Verilog HDL** on the Digilent Basys 3 FPGA Development Board.

The binary counter uses the onboard 100 MHz clock and a clock divider to generate a slower counting interval. The counter output is connected to the onboard LEDs, which display the binary counting sequence.

As the counter increments, the LEDs turn ON and OFF according to the binary representation of the counter value, creating a blinking LED pattern.

## ✨ Features

- Binary counter implementation using Verilog HDL.
- LED blinking using a clock divider.
- Uses the onboard 100 MHz clock.
- Binary counting sequence displayed through onboard LEDs.
- Continuous counting operation.
- Implemented on Digilent Basys 3 FPGA board.

## 🛠️ Hardware Requirements

- Digilent Basys 3 FPGA Development Board
- USB Programming Cable
- Computer

## 💻 Software Requirements

- Xilinx Vivado Design Suite
- Verilog HDL

## ⚙️ Working Principle

1. The onboard 100 MHz clock is used as the main clock source.
2. A clock divider is implemented to reduce the clock frequency.
3. The binary counter increments at the divided clock interval.
4. The counter output is connected to the onboard LEDs.
5. Each LED represents one bit of the binary counter output.
6. The LEDs turn ON and OFF according to the binary counting sequence.
7. The counter continues counting, producing a repeating LED blinking pattern.

## 📂 Project Files

| File Name | Description |
|---|---|
| `binary_counter.v` | Verilog source code for binary counter and LED blinking |
| `binary_counters_constraints.xdc` | FPGA pin assignments and clock constraints for Basys 3 |

## 📸 Hardware Implementation

The binary counter design was implemented and tested on the Digilent Basys 3 FPGA Development Board.

### FPGA Board Implementation

![FPGA Board Implementation](WhatsApp%20Image%202026-12-17%20at%208.47.04%20PM.jpeg)

### LED Output

![LED Output](WhatsApp%20Image%202026-12-17%20at%208.47.02%20PM.jpeg)
## 🎥 Project Demonstration

The following video demonstrates the binary counter and LED blinking operation on the Basys 3 FPGA board.
[▶ Watch Binary Counter Hardware Demonstration](WhatsApp%20Image%202026-12-17%20at%208.47.19%20PM.mp4)

## 🚀 How to Run the Project

1. Open Xilinx Vivado Design Suite.
2. Create a new RTL project.
3. Select the Digilent Basys 3 FPGA board.
4. Add `binary_counter.v` as the Verilog source file.
5. Add `binary_counters_constraints.xdc` as the constraints file.
6. Run Synthesis.
7. Run Implementation.
8. Generate the Bitstream.
9. Connect the Basys 3 FPGA board to the computer.
10. Program the FPGA with the generated Bitstream.
11. Observe the binary counting sequence through the onboard LEDs.

## 🎯 Learning Outcomes

- Understanding binary counter design.
- Learning clock divider implementation.
- Understanding sequential logic circuits.
- Interfacing LEDs with FPGA.
- Learning Verilog HDL programming.
- FPGA synthesis and implementation using Vivado.
- Practical digital electronics and FPGA development experience.

## 🔧 Tools & Technologies

- **HDL:** Verilog
- **FPGA Board:** Digilent Basys 3
- **Software:** Xilinx Vivado Design Suite
- **Clock Frequency:** 100 MHz

## 👨‍💻 Author

**FPGA Design Project**

Designed and implemented using Verilog HDL on the Digilent Basys 3 FPGA Development Board.
