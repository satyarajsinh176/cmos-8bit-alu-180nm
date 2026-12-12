# cmos-8bit-alu-180nm
Transistor-level 8-bit add/subtract ALU in Cadence Virtuoso (180 nm SCL PDK): ripple-carry adder, XOR-based 2's complement, tri-state outputs, custom layout with DRC/LVS, 0.68 ns post-layout delay.
# CMOS 8-Bit ALU (Add/Subtract): Transistor-Level Design and Layout

A transistor-level 8-bit arithmetic unit that performs addition and subtraction, designed and laid out in **Cadence Virtuoso** on a **180 nm SCL PDK**. It uses a ripple-carry adder with XOR-based 2's complement logic and tri-state output buffers.

Team project with Jaitra Solanki and Parth Patel.

## Highlights

| Item | Result |
|---|---|
| Function | 8-bit addition and subtraction |
| Adder style | Ripple-carry adder (RCA) |
| Subtraction | XOR-based 2's complement (B is XORed with the select signal, which also drives Cin) |
| Output stage | 8 tri-state buffers controlled by an enable signal |
| Verification | Custom layout verified with DRC and LVS |
| Post-layout propagation delay | **0.68425 ns** |
| Maximum output current | **535 uA**; charges a 50 pF capacitor in 0.2 us |

## Architecture

The ALU computes `A + B` when `SU = 0` and `A - B` when `SU = 1`. Each bit of B passes through an XOR gate with `SU`, and `SU` is also applied as the carry-in, so subtraction is performed as `A + (~B) + 1`.

```
A[7:0] ------------------------------+
                                      +--> 8-bit ripple-carry adder --> 8 tri-state buffers --> Y[7:0]
B[7:0] --> XOR with SU (x8) ---------+          ^ Cin = SU                    ^ E
                                                |
                                                +--> Cout
```

- The 8-bit adder is built from **two 4-bit adders**, and each 4-bit adder is built from **four 1-bit full adders**.
- **Eight XOR gates** invert B for subtraction.
- **Eight tri-state buffers** drive the outputs `Y0` to `Y7` when the ALU is enabled.

## Pins

| Pin | Description |
|---|---|
| `A0`-`A7` | 8-bit input A |
| `B0`-`B7` | 8-bit input B |
| `SU` | Select: 0 for addition, 1 for subtraction |
| `E` | Enable for the ALU (active high) |
| `Y0`-`Y7` | 8-bit output result |
| `Cout` | Carry-out (addition) or borrow (subtraction) |

## Design flow

The layout was built bottom-up:

1. 1-bit full adder layout
2. 4-bit adder layout (four 1-bit full adders)
3. Full ALU layout (two 4-bit adders, XOR gates, tri-state buffers)


## Results

After post-layout simulation, the propagation delay of the ALU is **0.68425 ns**. The maximum current the ALU can provide is **535 uA**, and it can charge a 50 pF capacitor in **0.2 us**.

## Repository layout

```
docs/         architecture sketch
schematics/   top-level schematic and symbol
layout/       1-bit adder, 4-bit adder and ALU layout screenshots
```

## Possible extensions

- Replace the ripple-carry adder with a carry-lookahead structure to reduce delay.
- Add an overflow flag.
- Add logic operations (AND, OR) to the ALU.

## License

MIT
