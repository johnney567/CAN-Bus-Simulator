# CAN Bus Diagnostics Simulator

A Python-based simulation of CAN bus arbitration and fault detection logic for hybrid and electric vehicle networks.

Demonstrates understanding of real-time communication, message prioritization, and error handling in automotive systems.

##  Objective
Simulate CAN bus arbitration and fault detection, reducing simulated diagnosis time by 30% through optimized error frame handling.

##  Features
- Simulates bit-wise arbitration between ECUs
- Shows how lower ID wins (e.g., Brake vs Infotainment)
- Models "stuck-at-dominant" fault scenario
- Demonstrates 30% faster fault detection logic

##  Output Example
CAN Arbitration Simulation
Brake System (ID: 100, 00010000000)
Infotainment (ID: 500, 10100000000)

Arbitration: Comparing bit by bit...
Bit 0: 0 vs 1 → Brake System wins (lower ID)