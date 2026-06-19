# Analog Joysticks

## Overview
Analog joysticks, similar to those found on console game controllers (like PlayStation or Xbox), provide proportional two-dimensional input. Unlike simple directional pads (which are just digital switches), analog joysticks allow for fine-grained control over speed and direction by providing continuous value ranges across their axes.

## Hardware Construction
A typical analog joystick module consists of:
1. **Two Potentiometers:** One mounted for the X-axis (horizontal) and one for the Y-axis (vertical). As the stick is moved, the wipers inside the potentiometers rotate, changing their resistance.
2. **Push Button (Optional):** Many joysticks include a momentary push-button switch that activates when the stick is pressed straight down (Z-axis).
3. **Centering Spring:** A mechanical spring mechanism that returns the joystick to the center position when released.

## How It Works (Electrical)
The potentiometers act as voltage dividers.
- **Pins:** Usually 5 pins: `VCC` (Power), `GND` (Ground), `VRx` (X-axis analog output), `VRy` (Y-axis analog output), `SW` (Switch digital output).
- **Output:** If powered by 3.3V, resting the joystick in the center outputs approximately 1.65V on both VRx and VRy. Moving the stick to the extremes will output near 0V or 3.3V depending on the direction.
- **Reading Data:** The microcontroller (e.g., ESP32) reads these varying voltages using its Analog-to-Digital Converter (ADC). For a 12-bit ADC, the reading will be a value from 0 to 4095.

## Role in the Grabber Project
Joysticks provide the intuitive, human-in-the-loop manual control interface for the robotic arm.
- **Mapping:** 
  - One joystick (Left) might control the Base rotation (X-axis) and the Shoulder elevation (Y-axis).
  - The second joystick (Right) might control the Elbow extension (Y-axis) and the Wrist/Gripper (X-axis and Button).
- **Control Schemes:**
  - *Absolute Positioning:* The joystick position directly translates to a specific servo angle (e.g., joystick all the way up means servo at 180 degrees). This can cause sudden, jerky movements.
  - *Incremental/Velocity Control:* Pushing the joystick increases or decreases the target angle over time. The further you push, the faster the angle changes. Centering the joystick stops movement, holding the current position. This is usually smoother and better for robotic arms.

## Implementation Details & Gotchas
- **Deadzone:** Due to mechanical wear and imperfect centering springs, a joystick rarely returns to the *exact* same center analog value. You must implement a "deadzone" in software—a small threshold around the center value where input is ignored, preventing the robot from drifting when the stick is released.
- **ADC Linearity:** The ESP32's ADC is not perfectly linear, particularly near the 0V and 3.3V extremes. For simple joystick control, this is usually acceptable, but it's worth keeping in mind if precise mapping is required.
- **Pull-up Resistor:** The `SW` (button) pin usually requires an internal or external pull-up resistor. When pressed, it connects to ground (Active Low).
