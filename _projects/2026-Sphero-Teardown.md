---
layout: project
title: "Sphero Teardown: Electronics and Control Loop"
description: MAE 3260 System Dynamics final group work, teardown of a Sphero robot and its feedback control electronics
technologies: [MAE 3260, Block Diagrams, Feedback Control, PCB Teardown]
image: /assets/images/Sphero-PCB-top-annotated.png
imagealt: Top side of the Sphero main board (v5.5F, 2013) with the main chips labeled
---

<style>.sphero-page + table, table { margin-bottom: 1.5em; } table th, table td { padding: 4px 16px 4px 0; vertical-align: top; }</style>

### My role

I helped disassemble the charger and the Sphero body, and I looked at the electronics side of designs primarily. I investigated the primary ICs and discussed with teammates inferring different electronic parts' utility. I learned about the main ICs and proposed how the control loops are implemented.

### Main board

<img src="{{ site.baseurl }}/assets/images/Sphero-PCB-top-annotated.png" alt="Top side of the Sphero main board with the main chips labeled" width="100%">

<p><em>Top side of the Sphero main board (v5.5F, 2013), with the main chips labeled.</em></p>

### Main chips

| Part | Chip | Role in the loop |
|---|---|---|
| U1 | STM32F373 | Main controller |
| U13 | TB6552FNG (likely) | Dual motor driver |
| U4 | RDA5876A | Bluetooth radio, receives the command |
| U11 | Bosch BMI055 (likely) | Motion sensor (gyro + accelerometer) |
| Motor encoders | 2 Hall sensors per motor | Motor speed sensor |

### Control loop block diagram

<img src="{{ site.baseurl }}/assets/images/Sphero-control-block-diagram.png" alt="Sphero control loop block diagram" width="100%">

### Supporting parts

<img src="{{ site.baseurl }}/assets/images/Sphero-support-parts.png" alt="Board parts that support the loop" width="100%">
