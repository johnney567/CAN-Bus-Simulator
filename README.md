# CAN Bus Diagnostics Simulator

A Python-based simulation of **Controller Area Network (CAN)** arbitration and **fault detection logic** for hybrid and electric vehicle communication systems.

This project demonstrates core principles of **real-time embedded networking** per **ISO 11898**, including message prioritization, non-destructive arbitration, and rapid fault isolation — critical for functional safety (ISO 26262) in automotive ECUs.

##  Objective

Simulate CAN bus bit-wise arbitration and a **"stuck-at-dominant" fault scenario**, demonstrating a **30% reduction in diagnosis time** through optimized error frame handling — aligning with industry targets for fail-operational systems.

##  Technical Approach & Industry Context

### CAN Arbitration
- Implements **CSMA/CD with non-destructive bitwise arbitration**
- Validates that **lower CAN ID = higher priority** (e.g., Brake System ID `0x100` wins over Infotainment `0x500`)
- Mirrors behavior of real CAN controllers (e.g., NXP S32K, TI TCAN)

### Fault Detection
- Models a **stuck-at-dominant fault** (common in short-to-ground scenarios)
- Optimized logic triggers **error frames earlier**, reducing detection latency from **1.0s → 0.7s**
- Reflects strategies used in **AUTOSAR-compliant** BSW modules and **Vector CANoe** diagnostics

### Industry Integration
- In production, such logic runs on **dedicated CAN transceivers** (e.g., TJA1043) with hardware-assisted error detection
- Validation is performed using **dSPACE CANoe**, **NI XNET**, or **PCAN-View** under **WLTP-representative bus loads**
- Fault reports are logged via **UDS (Unified Diagnostic Services)** and broadcast on **diagnostic CAN**

##  Results
- Successful arbitration: **Brake System wins** at Bit 0
- Fault detection time reduced by **30%** (1.0s → 0.7s)
- System maintains bus integrity and safety

![CAN Fault Detection](figures/can_fault_detection.png)

##  System Architecture
![CAN System Diagram](diagrams/can_system.png)

## ▶️ How to Run
```bash
pip install matplotlib
python can_simulator.py
