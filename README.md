Task 3: DFT and Basic Physical Verification (LVS/DRC Concepts)

Objective

To understand the basics of Design for Testability (DFT) and Physical Verification concepts used in VLSI design.

DFT Implementation

A Scan D Flip-Flop was implemented using Verilog HDL. The design supports:

- Functional Mode
- Scan Mode

The functionality was verified through simulation using EDA Playground and EPWave.

Files Included

- "scan_dff.v" – Design Module
- "scan_dff_tb.v" – Testbench
- "waveform.png" – Simulation Waveform Screenshot

Physical Verification Concepts

DRC (Design Rule Check)

DRC verifies that the layout follows the manufacturing rules specified by the semiconductor foundry.

Examples:

- Minimum metal width
- Minimum metal spacing
- Via enclosure rules

LVS (Layout Versus Schematic)

LVS compares the schematic netlist with the extracted layout netlist to ensure both are functionally identical.

Checks:

- Connectivity
- Device count
- Pin matching
- Net matching

Tools Used

- Verilog HDL
- EDA Playground
- EPWave

Result

The Scan D Flip-Flop was successfully simulated and verified. Basic concepts of DRC and LVS were studied as part of physical verification in the VLSI design flow.

VLSI Design Flow

RTL Design → Synthesis → DFT Insertion → Placement → Routing → DRC → LVS → Tape-Out
# Task-3-DFT-and-Physical-Verification
Implemented a Scan D Flip-Flop using Verilog HDL and studied basic Physical Verification concepts including DRC and LVS.
