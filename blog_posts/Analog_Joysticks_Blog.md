---
title: "Human in the Loop: Analog Joysticks"
category: "Hardware"
date: "2026-06-04"
---

![Analog Joystick](/home/thathsara/.gemini/antigravity/brain/5cdeb679-89ce-4ad7-8f8d-32fae5fca36e/joystick_blog_cover_1780543521982.png)

## Overview
When you want intuitive, proportional control over a robot, digital buttons don't cut it. Analog joysticks—identical to the thumbsticks found on console game controllers—provide fine-grained, two-dimensional input. They allow a user to control not just the direction of movement, but the speed as well.

## Under the Hood
A typical analog joystick module is remarkably simple, consisting of:
1. **Two Potentiometers:** One for the X-axis (horizontal) and one for the Y-axis (vertical). Moving the stick changes their internal resistance.
2. **Push Button:** A momentary tactile switch activated by pressing the stick straight down.
3. **Centering Spring:** A mechanical return-to-center mechanism.

Electrically, the potentiometers act as voltage dividers. When powered by 3.3V, a centered stick outputs approximately 1.65V on its `VRx` and `VRy` pins. Moving the stick sweeps this voltage toward 0V or 3.3V, which the microcontroller reads via an ADC (Analog-to-Digital Converter).

---

## Role in the Grabber Project
Joysticks provide the manual override and human-in-the-loop control interface for our robotic arm. By mapping these inputs correctly, the operator feels connected to the machine.

- **Dual-Stick Control:** 
  - The Left joystick typically handles Base rotation (X-axis) and Shoulder elevation (Y-axis).
  - The Right joystick controls Elbow extension (Y-axis) and the Wrist/Gripper.

- **Incremental Control Scheme:** Instead of mapping the joystick's absolute position directly to a servo angle (which is jerky), we use the joystick's deflection to control the *velocity* of the joint. Pushing slightly moves the arm slowly; pushing all the way moves it quickly. Releasing the stick halts movement, holding the arm steady.

> [!NOTE]
> **Implementing Deadzones:** Because the mechanical springs are never perfect, a released joystick rarely returns to the exact mathematical center. It is critical to implement a software "deadzone"—a threshold around the center value where input is ignored—to prevent the robotic arm from drifting on its own.
