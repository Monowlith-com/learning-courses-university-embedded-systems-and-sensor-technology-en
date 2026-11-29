---
document_id: "university_embedded_systems_en:introduction"
series_id: "university_embedded_systems_en:_index"
series_part: 1
document_version: "0.1.1"
created: "2026-11-26"
updated: "2026-11-29"
title: "Introduction – Embedded Systems and Sensor Technology"
author: "Stephan Kühn"
document_type: "Companion material"
project_name: "Learning Courses"
course: "Embedded Systems and Sensor Technology"
language: "en"
group: "Companion materials"
study_level: "Bachelor/Master"
study_role: "Subject introduction"
categories: ["Education/Learning Courses", "University/Embedded Systems and Sensor Technology"]
keywords: ["Embedded Systems and Sensor Technology", "Introduction", "Embedded Systems and Sensor Technology"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-embedded-systems-and-sensor-technology-en"
license: "CC BY-NC-SA 4.0 International"
---
# Introduction – Embedded Systems and Sensor Technology {#introduction}

## Computers as part of the physical world {#S1}

An embedded system is a computer that performs a particular task as part of a technical device. Unlike a general-purpose desktop computer, its function is often closely connected to its surroundings. A temperature controller processes measurements, a machine monitors its operating conditions, and a portable measuring device must operate with limited battery energy. Sensors make physical quantities accessible to such computers. They connect an observed process with its digital description.

## Why reliable measurement systems matter {#S6}

Embedded systems make it possible to observe physical processes locally and enable devices to respond. In building automation this can help adapt operation to actual demand; in industry, measurements help identify deviations. Fast computation alone is not sufficient: incorrect or delayed data can lead to inappropriate decisions.

## From the microprocessor to the connected device {#S7}

An important step was integrating the central processing unit onto a single chip. The Intel 4004 of 1971 is an example; it still required additional components. Microcontrollers, by contrast, typically integrate a processor, memory and input/output functions for device tasks. Integration makes it easier to incorporate computing functions directly into technical devices.

## Design under constraints {#S3}

A sensor node might need to operate for a long period without a battery replacement while still detecting rare events in time. More frequent measurements provide more data but consume resources. Sending data across a network may introduce additional delays. An appropriate solution depends on the device's purpose and on the consequences of a delayed or incorrect notification.

Which quantity and measurement range are required? What response time must the system meet? How can faults be detected and limited resources allocated so that the intended function is performed reliably?

## From measurement to decision {#S2}

Consider a device that monitors room temperature. A sensing element converts a physical influence into an electrical signal. A circuit conditions this signal, and a converter provides a digital value. The firmware might average several values, detect a change or trigger a notification. Each of these stages affects what can ultimately be concluded about the temperature.

A number with many decimal places is therefore not necessarily an accurate measurement. The location of the measurement, response time, electrical disturbances and calibration can limit its meaning. Even a mathematically correct calculation can lead to an incorrect decision if the input data are unreliable. Developing embedded measurement systems consequently requires an understanding of both the measurement chain and the processing that takes place inside the computer.

Digital circuits and microcontrollers perform processing; sensing, analog signal conditioning and analog-to-digital conversion form the input path. Firmware, timing control and communication interfaces connect the subfunctions. A closed-loop control system can additionally use an actuator to influence the observed process.

## Methods: calibration and system evidence {#S8}

Systems engineering makes such tradeoffs visible. NASA's systems engineering handbook explains why technical requirements, interfaces and evidence must be considered together. Applied to an embedded measuring device, this means determining the required function, the conditions under which it must operate and how its performance will be checked before selecting a circuit or algorithm.

Calibration establishes, under specified conditions, a relationship between reference values and indications, including their uncertainties. It is not the same as adjustment (VIM 2.39). Simulations, measurements on the actual device, timing measurements and targeted fault tests provide different forms of evidence. Results must be assessed against the requirements established beforehand.

## Applications in real environments {#S9}

These questions arise in building automation, industrial measurement systems, transportation and scientific experiments. Requirements differ between applications. An experimental prototype and a safety-relevant production device, for example, require different forms of evidence. A successful test on a host computer alone does not establish reliable operation in real environmental conditions.

## How the disciplines interact {#S10}

The field developed through the combination of electronics, computer science, measurement science and systems engineering. As computing functions have become integrated into more devices, considering these disciplines together has become increasingly important. The perspective of cyber-physical systems broadens the view to include interactions between digital and physical components and the people who use them. The NIST framework identifies timing, data, trustworthiness and system boundaries among the concerns to be considered during analysis.

Physics describes the measured quantity and sensing principle, electrical engineering the circuitry and signal conditioning, and computer science the algorithms and software timing. Control engineering considers how control inputs affect the process. Systems engineering connects these perspectives through verifiable requirements and interfaces.

## Connectivity and device security {#S11}

For connected sensors, communication failures, unauthorized access and firmware maintenance must be considered alongside measurement functions. The NIST IoT device catalog describes capabilities including device identification, data protection, access restrictions and secure software updates. Which capabilities are necessary depends on the use case and its risks. Connectivity alone does not improve measurement accuracy or operational safety.

## Outlook: dependable embedded systems {#S4}

The discipline connects physical measurement, digital processing and demonstrable behavior under real constraints. Technical decisions must rely on suitable data, and functionality must remain verifiable under the intended conditions. The [course overview](20-Overview.md) presents the learning path that builds on these foundations; the [study path](50-Study-Path.md) offers further guidance.

## Sources (external) {#S5}

- [NIST – Framework for Cyber-Physical Systems: Volume 1, Overview](https://www.nist.gov/publications/framework-cyber-physical-systems-volume-1-overview) · Abstract: component interactions and analytical concerns · Last accessed: 2026-11-22 · Content verified: 2026-11-26
- [NASA – Fundamentals of Systems Engineering](https://www.nasa.gov/reference/2-0-fundamentals-of-systems-engineering/) · Chapter 2, introduction and 2.1: requirements, interfaces, integration and evidence · Last accessed: 2026-11-22 · Content verified: 2026-11-26
- [Computer History Museum – 1971: Microprocessor Integrates CPU Function onto a Single Chip](https://www.computerhistory.org/siliconengine/microprocessor-integrates-cpu-function-onto-a-single-chip/) · 4004 development and microcontrollers · Last accessed: 2026-11-29 · Content verified: 2026-11-29
- [NIST – Technical Device Cybersecurity Capabilities Catalog](https://pages.nist.gov/IoT-Device-Cybersecurity-Requirement-Catalogs/technical/) · Device identification, data and interface protection, secure updates · Last accessed: 2026-11-29 · Content verified: 2026-11-29
- [BIPM/JCGM – VIM 2.39: Calibration](https://jcgm.bipm.org/vim/en/2.39.html) · Definition and distinction from adjustment · Last accessed: 2026-11-29 · Content verified: 2026-11-29
