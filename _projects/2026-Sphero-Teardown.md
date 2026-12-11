---
layout: project
title: "Sphero Teardown: Electronics and Control Loop"
description: MAE 3260 System Dynamics final group work, teardown of a Sphero robot and its feedback control electronics
technologies: [MAE 3260, Block Diagrams, Feedback Control, PCB Teardown]
image: /assets/images/Sphero-PCB-top-annotated.png
imagealt: Top side of the Sphero main board (v5.5F, 2013) with the main chips labeled
---

<p><em>Top side of the Sphero main board (v5.5F, 2013), with the main chips labeled.</em></p>

### My role

I helped disassemble the charger and the Sphero body, and I looked at the electronics side of designs primarily. I investigated the primary ICs and discussed with teammates inferring different electronic parts' utility. I learned about the main ICs and proposed how the control loops are implemented.

### Main chips

| Part | Chip | Role in the loop |
|---|---|---|
| U1 | STM32F373 | Main controller |
| U13 | TB6552FNG (likely) | Dual motor driver |
| U4 | RDA5876A | Bluetooth radio, receives the command |
| U11 | Bosch BMI055 (likely) | Motion sensor (gyro + accelerometer) |
| Motor encoders | 2 Hall sensors per motor | Motor speed sensor |

### Control loop block diagram

![Sphero control loop block diagram]({{ site.baseurl }}/assets/images/Sphero-control-block-diagram.png)

### Supporting parts

![Board parts that support the loop]({{ site.baseurl }}/assets/images/Sphero-support-parts.png)
