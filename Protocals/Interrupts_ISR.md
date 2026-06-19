# Interrupts & ISRs (Interrupt Service Routines)

## 1. Overview
An Interrupt is a hardware-level signal that tells the microcontroller (like the ESP32) to immediately stop whatever it is currently doing in its main loop, jump to a special function called an Interrupt Service Routine (ISR), execute it, and then return to exactly where it left off.

In robotics, this is strictly required for safety features. For example, if the ESP32 is busy establishing a Wi-Fi connection (which blocks the CPU), and a human presses the Emergency Stop button, the robot must halt *instantly*. You cannot wait for the main `loop()` to finish and check `digitalRead()`.

## 2. Core Rules of Writing an ISR
ISRs interrupt the normal flow of the processor, so they have strict limitations:
1. **Keep it Fast:** Do the bare minimum. Set a flag (a boolean variable) to `true`, and let the main `loop()` handle the heavy processing.
2. **No Blocking Code:** NEVER use `delay()`, `Serial.print()`, or I2C/WiFi transmissions inside an ISR. These functions rely on other interrupts (which are disabled while your ISR runs) and will crash the microcontroller.
3. **Use the `volatile` Keyword:** Any variable modified inside an ISR and read in the main loop MUST be declared as `volatile`. This tells the compiler not to cache the variable in a CPU register, but to fetch it from RAM every single time, ensuring the main loop always sees the latest value updated by the ISR.
4. **RAM Allocation (ESP32 Specific):** On the ESP32, ISRs should ideally be loaded into internal RAM (IRAM) rather than external Flash memory to ensure they execute as fast as possible. This is done using the `IRAM_ATTR` attribute.

## 3. Practical Implementation: Emergency Stop (ESP32 C++)

Here is how you wire a hardware E-Stop button (connected between GPIO 4 and GND) to trigger an immediate shutdown.

```cpp
const int ESTOP_PIN = 4;

// 1. Must use the volatile keyword!
volatile bool emergencyStopTriggered = false;

// 2. The ISR function. Note the IRAM_ATTR attribute.
void IRAM_ATTR eStopISR() {
  // 3. Keep it extremely short. Just set a flag.
  emergencyStopTriggered = true;
}

void setup() {
  Serial.begin(115200);
  
  // Configure pin with internal pull-up (reads HIGH normally)
  pinMode(ESTOP_PIN, INPUT_PULLUP);
  
  // Attach the interrupt to the pin. 
  // FALLING means the interrupt fires the moment the pin goes from HIGH to LOW (when pressed).
  attachInterrupt(digitalPinToInterrupt(ESTOP_PIN), eStopISR, FALLING);
}

void loop() {
  // The main loop constantly checks the flag
  if (emergencyStopTriggered) {
    // 4. Do the heavy/blocking work here, outside the ISR
    Serial.println("CRITICAL: EMERGENCY STOP PRESSED!");
    
    // Shut down PWM driver, cut power, etc.
    // ...
    
    // Halt the program
    while(true) {
      delay(1000); 
    }
  }

  // Normal robot operations here (reading joystick, MQTT, etc.)
  // ...
}
```

## 4. Hardware Debouncing vs. Software Debouncing
Physical switches are mechanical. When you press a button, the metal contacts literally bounce against each other for a few milliseconds. To the microcontroller, it looks like you pressed the button 50 times very quickly, causing the ISR to fire 50 times.

- **Hardware Debounce:** Place a small capacitor (e.g., 0.1µF) across the switch. The capacitor smooths out the electrical noise.
- **Software Debounce:** In the ISR, check the current time (`millis()`). If the time since the last interrupt is less than 50ms, ignore it.
