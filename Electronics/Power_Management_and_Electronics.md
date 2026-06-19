# Power Management & Electronics (Robotics Focus)

## 1. Voltage Regulation & Decoupling
When building robots, you almost always deal with multiple power domains. For example, the Grabber project uses 5V/6V for the servos and 3.3V for the ESP32.

### The Problem: Brownouts
Servos draw massive current spikes (up to 2A each under load). If your ESP32 is powered from the exact same un-isolated power rail, these current spikes will cause the voltage to briefly dip (sag). If the voltage drops below ~2.8V, the ESP32 will trigger a "Brownout Reset" and reboot.

### The Solution: Capacitors
To prevent this, we use capacitors to "decouple" or "bypass" noise and provide local energy reserves.
- **Ceramic Capacitors (e.g., 0.1µF / 100nF):** Place these as close as possible to the VCC/GND pins of your ICs (like the PCA9685). They filter out high-frequency electrical noise.
- **Electrolytic Capacitors (e.g., 470µF - 1000µF):** Place these across the main power input to the servos. They act like tiny water towers, supplying instant current during sudden servo movements and smoothing out large voltage dips.

## 2. Common Grounds and Star Grounding
For any two electronic devices to communicate (like the ESP32 sending a signal to the PCA9685), they must agree on what "0 Volts" is. This means **all grounds in your system must be connected.**

### Ground Loops & Star Grounding
If you connect grounds in a large loop or daisy-chain them randomly, the high current returning from the motors can create tiny voltage drops along the ground wires. This "ground bounce" can corrupt I2C signals.
* **Best Practice:** Use "Star Grounding." Connect the ground of the ESP32, the ground of the PCA9685 logic, and the ground of the high-power servo supply directly back to one single central point (like the negative terminal of the main battery).

## 3. Pull-Up and Pull-Down Resistors
Digital inputs on microcontrollers read voltage levels (HIGH = 3.3V, LOW = 0V). If a pin is not connected to anything (like an open switch), it is "floating." It acts like an antenna and will randomly read HIGH and LOW due to ambient electromagnetic noise.

### How they work
- **Pull-Up:** A high-value resistor (e.g., 10kΩ) connects the pin to 3.3V. The pin reads HIGH by default. When the button is pressed, it connects the pin to GND, overriding the weak resistor, and the pin reads LOW.
- **Pull-Down:** Connects the pin to GND. Reads LOW by default, goes HIGH when pressed.

### Code Example (ESP32 Internal Pull-up)
```cpp
const int buttonPin = 4; // E-Stop button

void setup() {
  // Enables the ESP32's internal ~45kΩ pull-up resistor
  pinMode(buttonPin, INPUT_PULLUP); 
}

void loop() {
  // Because it's pulled up, LOW means the button is pressed!
  if (digitalRead(buttonPin) == LOW) {
    executeEmergencyStop();
  }
}
```

## 4. High-Side vs. Low-Side Current Sensing
To measure current (like the INA226 does), we measure the voltage drop across a small "shunt" resistor ($V = IR$).
- **Low-Side:** The shunt is placed between the load and Ground. *Problem:* This lifts the load's ground slightly above 0V, which can cause communication issues if the load has digital logic.
- **High-Side:** The shunt is placed between the Power Supply (VCC) and the load. The load's ground remains perfectly at 0V. *This is why the INA226 is used on the high side.*
