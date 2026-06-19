---
title: "The Muscles of the Machine: RC Servomotors"
category: "Hardware"
date: "2026-06-04"
---

![RC Servo Motor](/home/thathsara/.gemini/antigravity/brain/5cdeb679-89ce-4ad7-8f8d-32fae5fca36e/servo_blog_cover_1780543505602.png)

## Overview
A servo is the mechanical muscle behind most hobbyist and educational robotics projects. It is a rotary or linear actuator that allows for precise control of angular position, velocity, and acceleration. A standard RC (Radio Control) servo packs a DC motor, a gear reduction unit, a position-sensing potentiometer, and a control circuit into a single compact housing.

## How They Work
Servos listen for a specific language: a **PWM (Pulse Width Modulation)** signal.
- **Frequency:** Standard analog servos expect a PWM frequency of 50 Hz (one pulse every 20 milliseconds).
- **Pulse Width:** The width of the high pulse dictates the target angle.
  - ~1.0 ms pulse: 0 degrees
  - ~1.5 ms pulse: 90 degrees (center)
  - ~2.0 ms pulse: 180 degrees

## Varieties of Servos
- **Standard (Positional) Servos:** Rotate over a limited angle (typically 0 to 180 degrees) and hold their commanded position against external forces.
- **Continuous Rotation Servos:** Modified to rotate continuously in either direction based on the PWM signal (often used for driving wheels).
- **Analog vs. Digital:** Analog servos update the motor 50 times a second. Digital servos use a microprocessor to update at a much higher frequency (e.g., 300Hz), offering faster response times and higher holding torque, though they draw more power.

---

## Servos in the Grabber Project
In our robotic arm, servos are placed at every articulating joint:
- **Heavy Lifters:** High-torque metal gear servos (like the MG996R) are deployed at the base and shoulder to lift the arm's entire weight.
- **Precision Actors:** Lighter servos (like the SG90 or MG90S) actuate the wrist and gripper, minimizing the weight suspended at the end of the arm.

> [!WARNING]
> **Power and Stall Currents:** Servos can draw significant current—easily 1 to 2 Amps for high-torque models under load. If a servo is physically blocked (stalled), it will draw maximum current, which can quickly overheat the motor or reset your microcontroller if you are sharing power sources.
