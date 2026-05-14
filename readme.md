# 3-Bit Binary Adder with 7-Segment Display Decoder

A complete digital logic project that adds two 3-bit binary numbers and displays the decimal result on a 7-segment display. The entire design was implemented using basic logic gates and simulated in Proteus.

---

## Project Overview

This project combines two major digital logic modules:

1. **3-Bit Ripple Carry Adder**
2. **BCD to 7-Segment Display Decoder**

The circuit accepts two 3-bit binary inputs:

* `A = A2 A1 A0`
* `B = B2 B1 B0`

It computes:

```text
SUM = A + B
```

The result ranges from:

* Minimum: `0 + 0 = 0`
* Maximum: `7 + 7 = 14`

The 4-bit output is then fed into a custom BCD-to-7-segment decoder to display the decimal result.

---

## Features

* Adds two 3-bit binary numbers.
* Implemented using cascaded Full Adders.
* Displays the output on a 7-segment display.
* Built entirely from:

  * XOR gates
  * AND gates
  * OR gates
  * NOT gates
* Simulated and verified in Proteus.

---

## System Architecture

```text
A[2:0] ──┐
         ├──> 3-Bit Ripple Carry Adder ───> 4-Bit Sum ───> 7-Segment Decoder ───> Display
B[2:0] ──┘
```

---

## Input and Output

### Inputs

| Signal   | Description         |
| -------- | ------------------- |
| A2 A1 A0 | First 3-bit number  |
| B2 B1 B0 | Second 3-bit number |

### Output

| Signal            | Description           |
| ----------------- | --------------------- |
| SUM[3:0]          | 4-bit result          |
| 7-Segment Display | Decimal output (0–14) |

---

## Full Adder Equations

### Sum

```text
S = A ⊕ B ⊕ Cin
```

### Carry Out

```text
Cout = AB + ACin + BCin
```

---

## Ripple Carry Structure

Three Full Adders are connected in series:

1. FA0 computes `S0`
2. FA1 computes `S1`
3. FA2 computes `S2`
4. Final carry becomes `S3`

---

## Truth Table Examples

|   A |   B | Result |
| --: | --: | -----: |
| 000 | 000 |      0 |
| 001 | 001 |      2 |
| 010 | 011 |      5 |
| 100 | 101 |      9 |
| 111 | 111 |     14 |

---

## 7-Segment Decoder

The 4-bit sum output is connected to a manually designed BCD-to-7-segment decoder using Karnaugh-map-optimized Boolean equations for segments `a` through `g`.

---

## Tools Used

* Proteus
* Boolean Algebra
* Karnaugh Maps
* Digital Logic Design

---

## Project Files

```text
3bit-adder-7segment-display/
├── README.md
├── 3bit_adder_7segment.pdsprj
├── 3bit_adder_7segment.dsn
├── images/
│   ├── full-adder-logic.png
│   ├── circuit.png
│   ├── simulation.png
│   └── block-diagram.png
└── docs/
    └── design-report.pdf
```

---

## Screenshots

### Full Adder Logic

![Full Adder Logic](images/full-adder-logic.png)

### Complete Proteus Circuit

![Proteus Circuit](images/circuit.png)

### Simulation Result

![Simulation Result](images/simulation.png)

---

## Design Methodology

1. Derived Full Adder equations using Boolean algebra.
2. Simplified equations using Karnaugh Maps.
3. Built a 3-bit ripple carry adder.
4. Connected the output to a custom 7-segment decoder.
5. Simulated all input combinations in Proteus.

---

## Skills Demonstrated

* Combinational Logic Design
* Full Adder Design
* Ripple Carry Adders
* Karnaugh Maps
* 7-Segment Display Interfacing
* Circuit Simulation

---

## Applications

* Digital calculators
* Embedded systems
* FPGA prototyping
* Arithmetic units
* Educational demonstrations

---

## Future Improvements

* Implement as a parameterized Verilog HDL module.
* Simulate using ModelSim.
* Deploy on FPGA using Vivado.
* Extend to 4-bit or 8-bit adders.

---

## CV Description

**3-Bit Binary Adder with 7-Segment Display**

* Designed and implemented a 3-bit ripple carry adder using Full Adders and logic gates.
* Integrated the adder with a custom BCD-to-7-segment decoder.
* Simulated and verified the complete design in Proteus.
* Tested all input combinations with results displayed in decimal form.

---

## Author

**Ahmed Mohamed Attia**

* GitHub: [https://github.com/Ahm3d0x](https://github.com/Ahm3d0x)
* LinkedIn: [https://www.linkedin.com/in/ahmed-m-attia-757aa6292/](https://www.linkedin.com/in/ahmed-m-attia-757aa6292/)
* Email: [ahm3d.m.attia@gmail.com](mailto:ahm3d.m.attia@gmail.com)

---

## License

This project is licensed under the MIT License.
