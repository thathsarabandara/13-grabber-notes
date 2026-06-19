# Servos (RC Servomotors)

## Overview
A servo is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity, and acceleration. In robotics and hobby electronics, the most common type is the standard RC (Radio Control) servo. It consists of a DC motor, a gear reduction unit, a position-sensing device (usually a potentiometer), and a control circuit.

## How They Work
Servos are controlled by sending them a PWM (Pulse Width Modulation) signal.
- **Frequency:** Standard analog servos expect a PWM frequency of 50 Hz (a pulse every 20 milliseconds).
- **Pulse Width:** The width of the high pulse determines the position of the servo shaft.
  - ~1.0 millisecond pulse: 0 degrees (minimum angle)
  - ~1.5 millisecond pulse: 90 degrees (center position)
  - ~2.0 millisecond pulse: 180 degrees (maximum angle)
  *(Note: Exact pulse widths for 0° and 180° vary by manufacturer and model; some accept ranges from 500us to 2500us).*

## Types of Servos
1. **Standard/Positional Servos:** Rotate over a limited angle (typically 0 to 180 degrees, or sometimes up to 270 degrees). They hold their commanded position.
2. **Continuous Rotation Servos:** Modified servos where the position control mechanism is disabled. The PWM signal instead controls the speed and direction of continuous rotation (e.g., 1.5ms is stop, 1.0ms is full speed reverse, 2.0ms is full speed forward). Usually used for wheels.
3. **Analog vs. Digital:** 
   - *Analog:* Updates the motor 50 times a second. Slower response, less holding torque.
   - *Digital:* Contains a microprocessor that updates the motor at a much higher frequency (e.g., 300Hz). Provides faster response, higher holding torque, and better precision, but consumes more power.

## Role in the Grabber Project
Servos act as the mechanical muscles for the robotic arm.
- Different servos are placed at each joint (Base, Shoulder, Elbow, Wrist, Gripper).
- High-torque servos (like the MG996R) are often used for the base and shoulder which have to lift the arm's weight.
- Lighter/smaller servos (like SG90 or MG90S) might be used for the gripper or wrist to reduce weight at the end of the arm.

## Important Considerations
- **Current Draw:** Servos, especially under load or when stalled, draw a significant amount of current (easily 1 to 2 Amps for high-torque models). Your power supply must be rated to handle the peak current of all servos moving simultaneously.
- **Stall Current:** If a servo is physically blocked from reaching its target position, it will draw maximum current (stall current) and can quickly overheat or damage the internal electronics.
- **Brownouts:** Voltage drops caused by high current draw can reset the microcontroller if they share a power supply. Always decouple logic power (ESP32) from motor power (Servos).
