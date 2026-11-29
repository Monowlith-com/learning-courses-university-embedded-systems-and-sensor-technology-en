---
document_id: "university_embedded_systems_en:introduction"
series_id: "university_embedded_systems_en:_index"
series_part: 1
document_version: "0.1.0"
created: "2026-11-26"
updated: "2026-11-26"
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

The field developed through the combination of electronics, computer science, measurement science and systems engineering. As computing functions have become integrated into more devices, considering these disciplines together has become increasingly important. The perspective of cyber-physical systems broadens the view to include interactions between digital and physical components and the people who use them. The NIST framework identifies timing, data, trustworthiness and system boundaries among the concerns to be considered during analysis.

## From measurement to decision {#S2}

Consider a device that monitors room temperature. A sensing element converts a physical influence into an electrical signal. A circuit conditions this signal, and a converter provides a digital value. The firmware might average several values, detect a change or trigger a notification. Each of these stages affects what can ultimately be concluded about the temperature.

A number with many decimal places is therefore not necessarily an accurate measurement. The location of the measurement, response time, electrical disturbances and calibration can limit its meaning. Even a mathematically correct calculation can lead to an incorrect decision if the input data are unreliable. Developing embedded measurement systems consequently requires an understanding of both the measurement chain and the processing that takes place inside the computer.

## Design under constraints {#S3}

A sensor node might need to operate for a long period without a battery replacement while still detecting rare events in time. More frequent measurements provide more data but consume resources. Sending data across a network may introduce additional delays. An appropriate solution depends on the device's purpose and on the consequences of a delayed or incorrect notification.

Systems engineering makes such tradeoffs visible. NASA's systems engineering handbook explains why technical requirements, interfaces and evidence must be considered together. Applied to an embedded measuring device, this means determining the required function, the conditions under which it must operate and how its performance will be checked before selecting a circuit or algorithm.

These questions arise in building automation, industrial measurement systems, transportation and scientific experiments. Requirements differ between applications. An experimental prototype and a safety-relevant production device, for example, require different forms of evidence. A successful test on a host computer alone does not establish reliable operation in real environmental conditions.

## What the course develops {#S4}

Learners gain an understanding of digital circuits, microcontrollers, hardware-oriented software and timing behavior. They then examine sensor principles, measurement signals, calibration, uncertainty and the combination of multiple sensors. They learn to account for limited memory and energy resources when making technical decisions and to model the interactions between components.

The emphasis is not on memorizing individual product names, but on connecting requirements and results in a traceable way. This involves interpreting a measurement, checking a timing requirement and deliberately investigating a fault case. Integration exercises allow learners to combine these abilities in a documented simulation. Those who later work in development, testing or research can build on this approach; in everyday life, it also supports a critical understanding of technical measurements and automated decisions.

[Course overview](20-Overview.md) · [Study path](50-Study-Path.md)

## Sources (external) {#S5}

- [NIST – Framework for Cyber-Physical Systems: Volume 1, Overview](https://www.nist.gov/publications/framework-cyber-physical-systems-volume-1-overview) · Abstract: component interactions and analytical concerns · Last accessed: 2026-11-22 · Content verified: 2026-11-26
- [NASA – Fundamentals of Systems Engineering](https://www.nasa.gov/reference/2-0-fundamentals-of-systems-engineering/) · Chapter 2, introduction and 2.1: requirements, interfaces, integration and evidence · Last accessed: 2026-11-22 · Content verified: 2026-11-26
