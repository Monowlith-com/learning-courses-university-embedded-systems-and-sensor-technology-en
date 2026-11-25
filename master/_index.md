---
document_id: "university_embedded_systems_en:_index"
series_id: "university_embedded_systems_en:_index"
series_part: 1
document_version: "0.1.2"
created: "2026-11-22"
updated: "2026-11-24"
title: "Course overview – Embedded Systems and Sensor Technology"
author: "Stephan Kühn"
document_type: "Support page"
project_name: "Learning Courses"
course: "Embedded Systems and Sensor Technology"
language: "en"
group: "Whole course"
study_level: "Bachelor/Master"
study_role: "Course introduction"
categories: ["Education/Learning Courses", "University/Embedded Systems and Sensor Technology"]
keywords: ["Embedded Systems", "Sensor Technology", "Study Path", "Sources", "Self Study"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-embedded-systems-and-sensor-technology-en"
license: "CC BY-NC-SA 4.0 International"
---

# Course overview – Embedded Systems and Sensor Technology {#kurseinstieg}

## Scope and Audience {#S1}

This bilingual self-study course combines hardware/firmware foundations, sensor principles, measurement chains, real-time behavior, systems verification and advanced topics. It contains **26 modules with five lessons each** (130 lessons per language) and an original teaching diagram per lesson. These remain working drafts without central subject approval.

## Prerequisites and Learning Goals {#S2}

Elementary mathematics, programming and electronics are recommended for M1–M11. M12 and M23–M25 require more advanced preparation; learners should close prerequisite gaps before proceeding. The goal is to model, implement, test and explain the limits of embedded measurement systems. This material does not replace laboratory qualifications, certification or an accredited degree.

## Modules and Direct Links {#S3}

### M1 – Systems Thinking and Embedded Systems

- [M1-L1 – Defining Cyber-Physical Systems](M1-L1.md)
- [M1-L2 – Defining Tasks and Constraints](M1-L2.md)
- [M1-L3 – Modeling Physical-to-Digital Chains](M1-L3.md)
- [M1-L4 – Sketching Interfaces and Architecture](M1-L4.md)
- [M1-L5 – Preparing Verification and Evidence](M1-L5.md)

### M2 – Electrical Foundations for Interfaces

- [M2-L1 – Voltage, Current, and Reference Potential](M2-L1.md)
- [M2-L2 – Resistor Networks and Voltage Dividers](M2-L2.md)
- [M2-L3 – Impedance, RC Time Constants, and Filters](M2-L3.md)
- [M2-L4 – Protection, Logic Levels, and Low-Voltage Boundaries](M2-L4.md)
- [M2-L5 – Reading Datasheets, Tolerances, and Measurement Logs](M2-L5.md)

### M3 – Digital Circuit Fundamentals

- [M3-L1 – Logic Levels and Boolean Functions](M3-L1.md)
- [M3-L2 – Combinational Logic and State Machines](M3-L2.md)
- [M3-L3 – Flip-Flops, Registers, and Counters](M3-L3.md)
- [M3-L4 – Clocks, Setup/Hold, and Metastability](M3-L4.md)
- [M3-L5 – Simulating and Testing Digital Logic](M3-L5.md)

### M4 – Microcontrollers and SoC Architecture

- [M4-L1 – CPU, Registers, and Instruction Path](M4-L1.md)
- [M4-L2 – Memory Spaces and Memory Maps](M4-L2.md)
- [M4-L3 – GPIO and Memory-Mapped Peripherals](M4-L3.md)
- [M4-L4 – Clock Trees, Reset, and Boot Sequence](M4-L4.md)
- [M4-L5 – Reading Datasheets and Reference Manuals](M4-L5.md)

### M5 – Firmware with C and C++

- [M5-L1 – Bit Operations and Fixed-Width Integers](M5-L1.md)
- [M5-L2 – Pointers and Register Access](M5-L2.md)
- [M5-L3 – Compilation, Linker, and Memory Segments](M5-L3.md)
- [M5-L4 – State-Based Firmware Architecture](M5-L4.md)
- [M5-L5 – Module Tests and Host Simulation](M5-L5.md)

### M6 – Interrupts, Timers, and Timebases

- [M6-L1 – Comparing Polling and Interrupts](M6-L1.md)
- [M6-L2 – ISR Execution and Event Sequences](M6-L2.md)
- [M6-L3 – Timers, Capture, and PWM](M6-L3.md)
- [M6-L4 – Timestamps, Overflow, and Jitter](M6-L4.md)
- [M6-L5 – Reproducing Interrupt Faults](M6-L5.md)

### M7 – Serial Interfaces and Buses

- [M7-L1 – UART Framing and Diagnostics](M7-L1.md)
- [M7-L2 – I²C Addressing, Acknowledgment, and Timing](M7-L2.md)
- [M7-L3 – SPI Modes and Chip Select](M7-L3.md)
- [M7-L4 – CAN Messages and Error Concepts](M7-L4.md)
- [M7-L5 – Simulating a Protocol Analyzer](M7-L5.md)

### M8 – Firmware Architecture and Drivers

- [M8-L1 – Hardware Abstraction and Driver Boundaries](M8-L1.md)
- [M8-L2 – State Machines and Event-Driven Structure](M8-L2.md)
- [M8-L3 – Error Signaling and Recovery](M8-L3.md)
- [M8-L4 – Testable Firmware Interfaces](M8-L4.md)
- [M8-L5 – Configuration Management and Reproducible Builds](M8-L5.md)

### M9 – RTOS and Concurrency

- [M9-L1 – Tasks and Scheduling Fundamentals](M9-L1.md)
- [M9-L2 – Semaphores, Mutexes, and Queues](M9-L2.md)
- [M9-L3 – Interrupt-to-Task Communication](M9-L3.md)
- [M9-L4 – Resource Contention and Priority Inversion](M9-L4.md)
- [M9-L5 – Deterministic Tests for Concurrent Workflows](M9-L5.md)

### M10 – Timing Behavior and Real-Time Analysis

- [M10-L1 – Distinguishing Deadlines and Periods](M10-L1.md)
- [M10-L2 – Estimating Response Time and WCET](M10-L2.md)
- [M10-L3 – Checking Fixed-Priority Scheduling](M10-L3.md)
- [M10-L4 – Comparing EDF and Utilization Bounds](M10-L4.md)
- [M10-L5 – Documenting Timing Measurements and Evidence](M10-L5.md)

### M11 – Energy, Robustness, and Resources

- [M11-L1 – Building Memory and Runtime Budgets](M11-L1.md)
- [M11-L2 – Power and Energy Accounting](M11-L2.md)
- [M11-L3 – Sleep Modes and Wake-Up Sources](M11-L3.md)
- [M11-L4 – Brownout, Watchdogs, and Fault States](M11-L4.md)
- [M11-L5 – Evaluating Energy–Latency Trade-Offs](M11-L5.md)

### M12 – System Modeling and HW/SW Partitioning

- [M12-L1 – Discrete State Models](M12-L1.md)
- [M12-L2 – Dataflow and Event Models](M12-L2.md)
- [M12-L3 – Comparing HW/SW Partitions](M12-L3.md)
- [M12-L4 – Checking Simulations Against Specifications](M12-L4.md)
- [M12-L5 – Verifying Modeled Properties](M12-L5.md)

### M13 – Measurement Chains and Measurands

- [M13-L1 – Measurands and Influence Quantities](M13-L1.md)
- [M13-L2 – From Transduction to Digital Readings](M13-L2.md)
- [M13-L3 – Transfer Functions and Sensitivity](M13-L3.md)
- [M13-L4 – Measurement Range, Resolution, and Dynamics](M13-L4.md)
- [M13-L5 – Designing a Temperature Sensor Measurement Chain](M13-L5.md)

### M14 – Physical Sensor Principles

- [M14-L1 – Resistive and Capacitive Sensing](M14-L1.md)
- [M14-L2 – Inductive and Magnetic Sensing](M14-L2.md)
- [M14-L3 – Thermal Measurement Principles](M14-L3.md)
- [M14-L4 – Optical and Photoelectric Sensing](M14-L4.md)
- [M14-L5 – Inertial and Pressure Sensors](M14-L5.md)

### M15 – Sensor Elements, MEMS, and Microsystems

- [M15-L1 – Semiconductor Sensors and Transduction](M15-L1.md)
- [M15-L2 – MEMS Structures and Mechanical Quantities](M15-L2.md)
- [M15-L3 – Packaging, Mounting, and Drift](M15-L3.md)
- [M15-L4 – Interference and Cross-Sensitivity](M15-L4.md)
- [M15-L5 – Choosing Sensors for a Measurement Scenario](M15-L5.md)

### M16 – Analog Signal Conditioning

- [M16-L1 – Source Impedance, Input Loading, and Buffers](M16-L1.md)
- [M16-L2 – Operational Amplifiers: Gain and Limits](M16-L2.md)
- [M16-L3 – Differential Amplification and Ratiometric Bridge Readout](M16-L3.md)
- [M16-L4 – Noise Sources, Bandwidth, and Error Budget](M16-L4.md)
- [M16-L5 – Analog Low-Pass Filters, Anti-Aliasing, and ADC Settling](M16-L5.md)

### M17 – Sampling and Data Conversion

- [M17-L1 – Sampling Theorem and Aliasing](M17-L1.md)
- [M17-L2 – Quantization, Resolution, and ENOB](M17-L2.md)
- [M17-L3 – ADC Architectures and References](M17-L3.md)
- [M17-L4 – DACs and Feedback Paths](M17-L4.md)
- [M17-L5 – Checking Clock and Sampling Errors](M17-L5.md)

### M18 – Digital Sensor Signal Processing

- [M18-L1 – Digital Signals and Difference Equations](M18-L1.md)
- [M18-L2 – Comparing FIR and IIR Filters](M18-L2.md)
- [M18-L3 – Spectra and the Discrete Fourier Transform](M18-L3.md)
- [M18-L4 – Offset Compensation and Outliers](M18-L4.md)
- [M18-L5 – Validating a Signal Chain with Test Data](M18-L5.md)

### M19 – Calibration and Measurement Uncertainty

- [M19-L1 – Calibration, Adjustment, and Traceability](M19-L1.md)
- [M19-L2 – Static and Dynamic Error Sources](M19-L2.md)
- [M19-L3 – Type A and Type B Uncertainty](M19-L3.md)
- [M19-L4 – Combining and Reporting Uncertainty](M19-L4.md)
- [M19-L5 – Writing a Measurement Report with Clear Limits](M19-L5.md)

### M20 – Multisensor Systems and Data Fusion

- [M20-L1 – Timestamps and Sensor Synchronization](M20-L1.md)
- [M20-L2 – Comparing Complementary Measurements](M20-L2.md)
- [M20-L3 – Weighted Estimators and Variance](M20-L3.md)
- [M20-L4 – A Linear Kalman Filter Example](M20-L4.md)
- [M20-L5 – Validating Fusion Against Independent References](M20-L5.md)

### M21 – Networked Sensor Systems

- [M21-L1 – Local Sensor Buses as a System](M21-L1.md)
- [M21-L2 – Packet Formats, CRC, and Error Rates](M21-L2.md)
- [M21-L3 – Wireless Nodes and Latency Budgets](M21-L3.md)
- [M21-L4 – Clock and Data Consistency Across Networks](M21-L4.md)
- [M21-L5 – Energy and Robustness in Data Transmission](M21-L5.md)

### M22 – Testing, Laboratory Methods, and EMC

- [M22-L1 – Measurement Setups, Instruments, and Logs](M22-L1.md)
- [M22-L2 – Oscilloscope and Logic Analyzer Interpretation](M22-L2.md)
- [M22-L3 – Testing Limits and Fault Scenarios](M22-L3.md)
- [M22-L4 – EMC Coupling Paths and Interference Resistance](M22-L4.md)
- [M22-L5 – Simulation, HIL, and Reproducibility](M22-L5.md)

### M23 – Technical Safety and Security

- [M23-L1 – Analyzing Hazards and Failure Modes](M23-L1.md)
- [M23-L2 – Distinguishing Fail-Safe and Fault-Tolerant Design](M23-L2.md)
- [M23-L3 – Secure Boot and Firmware Integrity](M23-L3.md)
- [M23-L4 – Threat Modeling for a Sensor Device](M23-L4.md)
- [M23-L5 – Limits of Evidence and Standards Application](M23-L5.md)

### M24 – Advanced Integrated and Specialized Sensing

- [M24-L1 – Noise-Limited Sensor Readout Circuits](M24-L1.md)
- [M24-L2 – Mixed-Signal Design and Converter Selection](M24-L2.md)
- [M24-L3 – Radar as a Time/Frequency Measurement](M24-L3.md)
- [M24-L4 – Ultrasound and Acoustic Methods](M24-L4.md)
- [M24-L5 – Biosensing Principles and Application Limits](M24-L5.md)

### M25 – Advanced Embedded System Design

- [M25-L1 – Distributed Real-Time and Resource Reservation](M25-L1.md)
- [M25-L2 – Design Models for Heterogeneous Platforms](M25-L2.md)
- [M25-L3 – Formal Properties and Verification](M25-L3.md)
- [M25-L4 – Co-Optimizing Performance, Energy, and Accuracy](M25-L4.md)
- [M25-L5 – Critically Reproducing Research Findings](M25-L5.md)

### M26 – Integration Projects and Scientific Evidence

- [M26-L1 – Project A: Simulated Environmental Meter](M26-L1.md)
- [M26-L2 – Project B: A Sensor Node with Fault Cases](M26-L2.md)
- [M26-L3 – Budgeting Measurement Uncertainty and Timing](M26-L3.md)
- [M26-L4 – Documenting Hardware and Software Tests](M26-L4.md)
- [M26-L5 – Final Report, Reproducibility, and Limits](M26-L5.md)

## Study Sequence and Evidence {#S4}

Begin at M1 or assess prerequisites first. For each lesson, complete the model, host check, self-assessment and source review. Distinguish executed simulations from physical measurements. Use the [Study Path](pages/study-path.md) and [Sources](pages/sources.md) for sequence and provenance. Bibliographic claims originate from both inherited drafts and newly reviewed sources; the complete set has not been independently reverified.
