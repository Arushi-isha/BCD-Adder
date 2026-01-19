# BCD-Adder
A Binary-Coded Decimal (BCD) Adder implemented using digital logic design files (Logisim/Logic Simulator files). This project demonstrates how two BCD numbers are added together and corrected so the output remains valid in BCD format (0–9 per digit) by applying correction logic when needed (e.g., adding 6 if the raw sum exceeds 9).

# Overview
In digital systems, a BCD adder performs addition on decimal numbers represented in binary-coded decimal (BCD) — where each decimal digit (0–9) is encoded using 4 bits. When the binary sum of two BCD digits exceeds 9, additional logic corrects the result to maintain valid BCD output.
This repository includes logic design files for:
- 4-bit adders (full adders)
- BCD adder logic
- Multiplexer and correction logic blocks
(All implemented in ASCII circuit formats like .asc / .asy compatible with logic simulators.)

# How It Works
- 4-Bit Adder Logic adds the two BCD digits.
- Check Sum — if it’s > 9 or a carry exists, trigger correction.
- Correction Logic adds 6 (0110 in binary) to adjust result to valid BCD.
- Final Output gives corrected 4-bit BCD plus any carry to the next digit.

# Contents
├── 4bitadder.asc           # 4-bit binary adder circuit <br>
├── BCDadder.asc            # BCD adder design <br>
├── FAdder.asc              # Full adder component <br>
├── FULLADDER.asc           # Another full adder module <br>
├── MUx4.asc                # 4-input multiplexer block <br>
├── BCDadder.log/.raw       # Simulator output/log files <br>
└── README.md               # This document <br>

# What is a BCD Adder?

A BCD adder:
- Adds two 4-bit BCD digits.
- If the binary sum > 9 or a carry is generated, it adds a correction value (6 / 0110) to get a valid BCD result.
- Handles carry propagation to the next higher digit when performing multi-digit decimal addition.
 Example:
5 (0101) + 7 (0111) = 1100 → greater than 9, so add 6 → 1100 + 0110 = 1 0010 → BCD result 12.

# Tools & Setup
- To open and simulate the circuit files:
- Download Logisim (or a compatible digital logic simulator).
- Clone the repository:
   git clone https://github.com/Arushi-isha/BCD-Adder.git
   cd BCD-Adder
- Open the .asc logic files in the simulator to view and test the adder.
- You may also use other digital circuit editors that support .asc / .asy formats.

# Usage
- Launch your logic simulator.
- Load the main BCDadder.asc file.
- Use input pins to set two BCD digits.
- Observe the sum and carry outputs.
- Validate results against expected BCD arithmetic.
