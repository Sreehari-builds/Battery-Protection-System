
# Battery Protection System for Hybrid Electric Vehicles

## Project Overview

A scaled-down battery protection circuit developed as
part of the Analog Electronics Laboratory coursework
at Amrita Vishwa Vidyapeetham, Bengaluru.

The project focuses on the protection stage of a
Battery Management System (BMS), providing undervoltage
cutoff and overcurrent limiting using analog electronic
components.

The circuit was initially assembled on a breadboard
and subsequently soldered onto a general-purpose
perforated PCB (zero board).

## Objectives

- Monitor battery supply voltage.
- Disconnect the load during undervoltage conditions.
- Limit excessive load current.
- Implement protection using analog circuitry without
  a microcontroller.
- Validate circuit operation through hardware testing.

## Components Used

| Component | Specification |
|---|---|
| Dual Comparator | LM393 |
| N-channel MOSFET | IRF540 |
| Zener Diode | 5.1 V |
| Zener Bias Resistor | 1 kOhm |
| Voltage Divider Resistor | 4.7 kOhm |
| Resistors | 10 kOhm |
| Undervoltage Preset | 10 kOhm |
| Overcurrent Preset | 5 kOhm |
| Current Sensing Resistor | 22 Ohm |
| LED Series Resistor | 1 kOhm |
| Additional Test Load | 200 Ohm |
| Demonstration Load | Red LED |
| Prototype Board | Perfboard |

## System Architecture

The system consists of five functional blocks:

1. Battery voltage sensing
2. Zener voltage reference
3. Undervoltage comparator
4. Overcurrent comparator
5. MOSFET-based load control

<p align="center">
  <img src="Schematics/Block_Diagram.png" width="700" alt="System Block Diagram">
</p>

## Circuit Diagram

### Initial Circuit Design

<p align="center">
  <img src="Schematics/Initial_Design.png" width="700" alt="Initial Circuit Design">
</p>

### Final Circuit Design

<p align="center">
  <img src="Schematics/Final_Circuit.jpeg" width="750" alt="Final Circuit Diagram">
</p>

## Working Principle

### Normal Operation

The LM393 comparator outputs remain in a
high-impedance state under normal operating conditions.

A pull-up resistor maintains the MOSFET gate voltage,
allowing current to flow through the load.

### Undervoltage Protection

A voltage divider scales the input supply voltage.

The undervoltage comparator compares this voltage
with the 5.1 V Zener reference.

When the supply falls below the configured threshold,
the comparator pulls the MOSFET gate low, disconnecting
the load.

### Overcurrent Protection

A shunt resistor generates a voltage proportional
to the load current.

The overcurrent comparator compares this sensed
voltage with an adjustable reference.

When the sensed voltage exceeds the reference,
the comparator reduces the MOSFET gate drive.

The implemented circuit demonstrated current-limiting
behaviour rather than latched overcurrent shutdown.

## Hardware Implementation

The circuit was assembled on a breadboard before
being soldered onto a general-purpose perfboard.

<p align="center">
  <img src="Hardware/Perfboard_Implementation.jpeg" width="400" alt="Hardware Prototype">
</p>

## Experimental Results

### Undervoltage Test

| Parameter | Result |
|---|---|
| Designed cutoff voltage | 10.5 V |
| Observed switch-off voltage | 7.5 V |
| Observed switch-on voltage | 7.6 V |

The implemented prototype demonstrated automatic
load disconnection and recovery during changes
in the supply voltage.

The difference between the designed and observed
thresholds requires further calibration.

### Overcurrent Test

| Test Condition | Supply | Current |
|---|---|---|
| Normal load | 7.9 V | 5.9 mA |
| Additional 200 Ohm parallel load | 7.9 V | 5.9 mA |

The measured current remained unchanged during
the additional-load test, indicating current-limiting
behaviour under the tested conditions.

## Working Demonstration

[Watch the hardware demonstration](Hardware/Working_Demonstration.mp4)

## Skills Developed

- Analog circuit design
- Comparator-based protection circuits
- MOSFET switching
- Voltage and current sensing
- Component selection
- Hardware prototyping and soldering
- Circuit testing and troubleshooting
- Experimental result analysis

## Limitations

- Designed as a low-power educational prototype.
- Not suitable for direct connection to an actual
  hybrid electric vehicle battery pack.
- The 22 Ohm shunt resistor limits its application
  to small loads.
- No latched overcurrent shutdown.
- Further threshold calibration and dynamic testing
  are required.

## Future Improvements

- Implement latched overcurrent shutdown.
- Improve voltage threshold accuracy.
- Introduce thermal protection.
- Evaluate MOSFET switching and thermal behaviour.
- Develop a dedicated PCB layout.
- Integrate battery monitoring and cell balancing.

## Academic Information

Institution: Amrita Vishwa Vidyapeetham, Bengaluru

Department: Electronics and Communication Engineering

Course: Analog Electronics Lab I (23ECE282)

Project Duration: November 2026

## Contributors

- Sreehari P
- Shyam
- Akaash

## Documentation

[Project Report](Documentation/Project_Report.pdf)
