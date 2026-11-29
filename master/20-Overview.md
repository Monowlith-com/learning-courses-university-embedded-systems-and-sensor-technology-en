---
document_id: university_embedded_systems_en:_index
series_id: university_embedded_systems_en:_index
series_part: 2
document_version: 0.1.3
created: '2026-11-22'
updated: '2026-11-27'
title: Course overview – Embedded Systems and Sensor Technology
author: Stephan Kühn
document_type: Support page
project_name: Learning Courses
course: Embedded Systems and Sensor Technology
language: en
group: Whole course
study_level: Bachelor/Master
study_role: Course introduction
categories:
- Education/Learning Courses
- University/Embedded Systems and Sensor Technology
keywords:
- Embedded Systems
- Sensor Technology
- Study Path
- Sources
- Self Study
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-embedded-systems-and-sensor-technology-en
license: CC BY-NC-SA 4.0 International
---

# Course overview – Embedded Systems and Sensor Technology {#kurseinstieg}

## Scope and Audience {#S1}

This bilingual self-study course combines hardware/firmware foundations, sensor principles, measurement chains, real-time behavior, systems verification and advanced topics. It contains **26 modules with five lessons each** (130 lessons per language) and an original teaching diagram per lesson. These remain working drafts without central subject approval.

## Prerequisites and Learning Goals {#S2}

Elementary mathematics, programming and electronics are recommended for M1–M11. M12 and M23–M25 require more advanced preparation; learners should close prerequisite gaps before proceeding. The goal is to model, implement, test and explain the limits of embedded measurement systems. This material does not replace laboratory qualifications, certification or an accredited degree.

## Modules and Direct Links {#S3}

### M1 – Systems Thinking and Embedded Systems

System boundaries, requirements and interfaces are connected in testable models.

- [M1-L1 – Defining Cyber-Physical Systems](30-M01-L01.md)
- [M1-L2 – Defining Tasks and Constraints](30-M01-L02.md)
- [M1-L3 – Modeling Physical-to-Digital Chains](30-M01-L03.md)
- [M1-L4 – Sketching Interfaces and Architecture](30-M01-L04.md)
- [M1-L5 – Preparing Verification and Evidence](30-M01-L05.md)

### M2 – Electrical Foundations for Interfaces

Electrical quantities, protection and tolerances establish the basis for reliable interfaces.

- [M2-L1 – Voltage, Current, and Reference Potential](30-M02-L01.md)
- [M2-L2 – Resistor Networks and Voltage Dividers](30-M02-L02.md)
- [M2-L3 – Impedance, RC Time Constants, and Filters](30-M02-L03.md)
- [M2-L4 – Protection, Logic Levels, and Low-Voltage Boundaries](30-M02-L04.md)
- [M2-L5 – Reading Datasheets, Tolerances, and Measurement Logs](30-M02-L05.md)

### M3 – Digital Circuit Fundamentals

Logic, stored states and digital circuit timing are modeled.

- [M3-L1 – Logic Levels and Boolean Functions](30-M03-L01.md)
- [M3-L2 – Combinational Logic and State Machines](30-M03-L02.md)
- [M3-L3 – Flip-Flops, Registers, and Counters](30-M03-L03.md)
- [M3-L4 – Clocks, Setup/Hold, and Metastability](30-M03-L04.md)
- [M3-L5 – Simulating and Testing Digital Logic](30-M03-L05.md)

### M4 – Microcontrollers and SoC Architecture

Processors, memory and peripherals are examined from the perspective of microcontroller architecture.

- [M4-L1 – CPU, Registers, and Instruction Path](30-M04-L01.md)
- [M4-L2 – Memory Spaces and Memory Maps](30-M04-L02.md)
- [M4-L3 – GPIO and Memory-Mapped Peripherals](30-M04-L03.md)
- [M4-L4 – Clock Trees, Reset, and Boot Sequence](30-M04-L04.md)
- [M4-L5 – Reading Datasheets and Reference Manuals](30-M04-L05.md)

### M5 – Firmware with C and C++

Hardware-oriented programming, build processes and testable firmware are central.

- [M5-L1 – Bit Operations and Fixed-Width Integers](30-M05-L01.md)
- [M5-L2 – Pointers and Register Access](30-M05-L02.md)
- [M5-L3 – Compilation, Linker, and Memory Segments](30-M05-L03.md)
- [M5-L4 – State-Based Firmware Architecture](30-M05-L04.md)
- [M5-L5 – Module Tests and Host Simulation](30-M05-L05.md)

### M6 – Interrupts, Timers, and Timebases

Events, timers and timestamps are studied with their runtime constraints.

- [M6-L1 – Comparing Polling and Interrupts](30-M06-L01.md)
- [M6-L2 – ISR Execution and Event Sequences](30-M06-L02.md)
- [M6-L3 – Timers, Capture, and PWM](30-M06-L03.md)
- [M6-L4 – Timestamps, Overflow, and Jitter](30-M06-L04.md)
- [M6-L5 – Reproducing Interrupt Faults](30-M06-L05.md)

### M7 – Serial Interfaces and Buses

Serial buses are compared through transmission, addressing and error behavior.

- [M7-L1 – UART Framing and Diagnostics](30-M07-L01.md)
- [M7-L2 – I²C Addressing, Acknowledgment, and Timing](30-M07-L02.md)
- [M7-L3 – SPI Modes and Chip Select](30-M07-L03.md)
- [M7-L4 – CAN Messages and Error Concepts](30-M07-L04.md)
- [M7-L5 – Simulating a Protocol Analyzer](30-M07-L05.md)

### M8 – Firmware Architecture and Drivers

Drivers and abstracted interfaces support maintainable, testable firmware.

- [M8-L1 – Hardware Abstraction and Driver Boundaries](30-M08-L01.md)
- [M8-L2 – State Machines and Event-Driven Structure](30-M08-L02.md)
- [M8-L3 – Error Signaling and Recovery](30-M08-L03.md)
- [M8-L4 – Testable Firmware Interfaces](30-M08-L04.md)
- [M8-L5 – Configuration Management and Reproducible Builds](30-M08-L05.md)

### M9 – RTOS and Concurrency

Tasks, synchronization and resource conflicts are examined in real-time operation.

- [M9-L1 – Tasks and Scheduling Fundamentals](30-M09-L01.md)
- [M9-L2 – Semaphores, Mutexes, and Queues](30-M09-L02.md)
- [M9-L3 – Interrupt-to-Task Communication](30-M09-L03.md)
- [M9-L4 – Resource Contention and Priority Inversion](30-M09-L04.md)
- [M9-L5 – Deterministic Tests for Concurrent Workflows](30-M09-L05.md)

### M10 – Timing Behavior and Real-Time Analysis

Timing budgets, response times and scheduling models make real-time requirements testable.

- [M10-L1 – Distinguishing Deadlines and Periods](30-M10-L01.md)
- [M10-L2 – Estimating Response Time and WCET](30-M10-L02.md)
- [M10-L3 – Checking Fixed-Priority Scheduling](30-M10-L03.md)
- [M10-L4 – Comparing EDF and Utilization Bounds](30-M10-L04.md)
- [M10-L5 – Documenting Timing Measurements and Evidence](30-M10-L05.md)

### M11 – Energy, Robustness, and Resources

Memory, energy and fault handling define operating limits.

- [M11-L1 – Building Memory and Runtime Budgets](30-M11-L01.md)
- [M11-L2 – Power and Energy Accounting](30-M11-L02.md)
- [M11-L3 – Sleep Modes and Wake-Up Sources](30-M11-L03.md)
- [M11-L4 – Brownout, Watchdogs, and Fault States](30-M11-L04.md)
- [M11-L5 – Evaluating Energy–Latency Trade-Offs](30-M11-L05.md)

### M12 – System Modeling and HW/SW Partitioning

System models help allocate functions between hardware and software.

- [M12-L1 – Discrete State Models](30-M12-L01.md)
- [M12-L2 – Dataflow and Event Models](30-M12-L02.md)
- [M12-L3 – Comparing HW/SW Partitions](30-M12-L03.md)
- [M12-L4 – Checking Simulations Against Specifications](30-M12-L04.md)
- [M12-L5 – Verifying Modeled Properties](30-M12-L05.md)

### M13 – Measurement Chains and Measurands

Measurands and signal chains are described with their error sources.

- [M13-L1 – Measurands and Influence Quantities](30-M13-L01.md)
- [M13-L2 – From Transduction to Digital Readings](30-M13-L02.md)
- [M13-L3 – Transfer Functions and Sensitivity](30-M13-L03.md)
- [M13-L4 – Measurement Range, Resolution, and Dynamics](30-M13-L04.md)
- [M13-L5 – Designing a Temperature Sensor Measurement Chain](30-M13-L05.md)

### M14 – Physical Sensor Principles

Physical operating principles of different sensors are compared.

- [M14-L1 – Resistive and Capacitive Sensing](30-M14-L01.md)
- [M14-L2 – Inductive and Magnetic Sensing](30-M14-L02.md)
- [M14-L3 – Thermal Measurement Principles](30-M14-L03.md)
- [M14-L4 – Optical and Photoelectric Sensing](30-M14-L04.md)
- [M14-L5 – Inertial and Pressure Sensors](30-M14-L05.md)

### M15 – Sensor Elements, MEMS, and Microsystems

Microsystems and sensing elements connect physical effects to electrical signals.

- [M15-L1 – Semiconductor Sensors and Transduction](30-M15-L01.md)
- [M15-L2 – MEMS Structures and Mechanical Quantities](30-M15-L02.md)
- [M15-L3 – Packaging, Mounting, and Drift](30-M15-L03.md)
- [M15-L4 – Interference and Cross-Sensitivity](30-M15-L04.md)
- [M15-L5 – Choosing Sensors for a Measurement Scenario](30-M15-L05.md)

### M16 – Analog Signal Conditioning

Amplification, filtering and disturbances in analog signals are examined.

- [M16-L1 – Source Impedance, Input Loading, and Buffers](30-M16-L01.md)
- [M16-L2 – Operational Amplifiers: Gain and Limits](30-M16-L02.md)
- [M16-L3 – Differential Amplification and Ratiometric Bridge Readout](30-M16-L03.md)
- [M16-L4 – Noise Sources, Bandwidth, and Error Budget](30-M16-L04.md)
- [M16-L5 – Analog Low-Pass Filters, Anti-Aliasing, and ADC Settling](30-M16-L05.md)

### M17 – Sampling and Data Conversion

Sampling and conversion connect continuous measurement signals with digital data.

- [M17-L1 – Sampling Theorem and Aliasing](30-M17-L01.md)
- [M17-L2 – Quantization, Resolution, and ENOB](30-M17-L02.md)
- [M17-L3 – ADC Architectures and References](30-M17-L03.md)
- [M17-L4 – DACs and Feedback Paths](30-M17-L04.md)
- [M17-L5 – Checking Clock and Sampling Errors](30-M17-L05.md)

### M18 – Digital Sensor Signal Processing

Digital filters and analysis methods are applied to sensor data.

- [M18-L1 – Digital Signals and Difference Equations](30-M18-L01.md)
- [M18-L2 – Comparing FIR and IIR Filters](30-M18-L02.md)
- [M18-L3 – Spectra and the Discrete Fourier Transform](30-M18-L03.md)
- [M18-L4 – Offset Compensation and Outliers](30-M18-L04.md)
- [M18-L5 – Validating a Signal Chain with Test Data](30-M18-L05.md)

### M19 – Calibration and Measurement Uncertainty

Calibration and uncertainty models make measurement results traceable.

- [M19-L1 – Calibration, Adjustment, and Traceability](30-M19-L01.md)
- [M19-L2 – Static and Dynamic Error Sources](30-M19-L02.md)
- [M19-L3 – Type A and Type B Uncertainty](30-M19-L03.md)
- [M19-L4 – Combining and Reporting Uncertainty](30-M19-L04.md)
- [M19-L5 – Writing a Measurement Report with Clear Limits](30-M19-L05.md)

### M20 – Multisensor Systems and Data Fusion

Multiple measurement signals are combined while accounting for their limitations.

- [M20-L1 – Timestamps and Sensor Synchronization](30-M20-L01.md)
- [M20-L2 – Comparing Complementary Measurements](30-M20-L02.md)
- [M20-L3 – Weighted Estimators and Variance](30-M20-L03.md)
- [M20-L4 – A Linear Kalman Filter Example](30-M20-L04.md)
- [M20-L5 – Validating Fusion Against Independent References](30-M20-L05.md)

### M21 – Networked Sensor Systems

Communication and timing in networked sensor systems are examined.

- [M21-L1 – Local Sensor Buses as a System](30-M21-L01.md)
- [M21-L2 – Packet Formats, CRC, and Error Rates](30-M21-L02.md)
- [M21-L3 – Wireless Nodes and Latency Budgets](30-M21-L03.md)
- [M21-L4 – Clock and Data Consistency Across Networks](30-M21-L04.md)
- [M21-L5 – Energy and Robustness in Data Transmission](30-M21-L05.md)

### M22 – Testing, Laboratory Methods, and EMC

Test planning, laboratory limits and electromagnetic compatibility complement modeling.

- [M22-L1 – Measurement Setups, Instruments, and Logs](30-M22-L01.md)
- [M22-L2 – Oscilloscope and Logic Analyzer Interpretation](30-M22-L02.md)
- [M22-L3 – Testing Limits and Fault Scenarios](30-M22-L03.md)
- [M22-L4 – EMC Coupling Paths and Interference Resistance](30-M22-L04.md)
- [M22-L5 – Simulation, HIL, and Reproducibility](30-M22-L05.md)

### M23 – Technical Safety and Security

Safety requirements and protection against manipulation are systematically distinguished.

- [M23-L1 – Analyzing Hazards and Failure Modes](30-M23-L01.md)
- [M23-L2 – Distinguishing Fail-Safe and Fault-Tolerant Design](30-M23-L02.md)
- [M23-L3 – Secure Boot and Firmware Integrity](30-M23-L03.md)
- [M23-L4 – Threat Modeling for a Sensor Device](30-M23-L04.md)
- [M23-L5 – Limits of Evidence and Standards Application](30-M23-L05.md)

### M24 – Advanced Integrated and Specialized Sensing

Specialized sensing principles and integrated measurement systems extend the foundations.

- [M24-L1 – Noise-Limited Sensor Readout Circuits](30-M24-L01.md)
- [M24-L2 – Mixed-Signal Design and Converter Selection](30-M24-L02.md)
- [M24-L3 – Radar as a Time/Frequency Measurement](30-M24-L03.md)
- [M24-L4 – Ultrasound and Acoustic Methods](30-M24-L04.md)
- [M24-L5 – Biosensing Principles and Application Limits](30-M24-L05.md)

### M25 – Advanced Embedded System Design

Advanced design and evidence methods connect architecture and research.

- [M25-L1 – Distributed Real-Time and Resource Reservation](30-M25-L01.md)
- [M25-L2 – Design Models for Heterogeneous Platforms](30-M25-L02.md)
- [M25-L3 – Formal Properties and Verification](30-M25-L03.md)
- [M25-L4 – Co-Optimizing Performance, Energy, and Accuracy](30-M25-L04.md)
- [M25-L5 – Critically Reproducing Research Findings](30-M25-L05.md)

### M26 – Integration Projects and Scientific Evidence

Two simulation projects integrate requirements, measurement models, testing and final evidence.

- [M26-L1 – Project A: Simulated Environmental Meter](30-M26-L01.md)
- [M26-L2 – Project B: A Sensor Node with Fault Cases](30-M26-L02.md)
- [M26-L3 – Budgeting Measurement Uncertainty and Timing](30-M26-L03.md)
- [M26-L4 – Documenting Hardware and Software Tests](30-M26-L04.md)
- [M26-L5 – Final Report, Reproducibility, and Limits](30-M26-L05.md)

## Study Sequence and Evidence {#S4}

Begin at M1 or assess prerequisites first. For each lesson, complete the model, host check, self-assessment and source review. Distinguish executed simulations from physical measurements. Use the [Study Path](50-Study-Path.md) and [Sources](60-Sources.md) for sequence and provenance. Bibliographic claims originate from both inherited drafts and newly reviewed sources; the complete set has not been independently reverified.
- [Introduction](10-Introduction.md)
