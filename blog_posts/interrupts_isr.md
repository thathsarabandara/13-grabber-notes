---
title: "Safety First: Interrupts & ISRs"
date: "2026-06-18"
author: "Grabber Team"
tags: ["Interrupts", "ISR", "Safety", "Firmware"]
---

# Safety First: Hardware Interrupts & ISRs in Robotics

![Hardware Hero](/home/thathsara/.gemini/antigravity/brain/7ca2dc5d-fbe1-43f1-943a-59f4b4dd2d43/hardware_hero_1781771816084.png)

In robotics, certain events demand immediate attention. If a human hits the Emergency Stop button, the robot cannot wait for the main loop to finish a blocking Wi-Fi connection attempt—it must halt instantly. This is achieved using Hardware Interrupts.

An interrupt is a hardware-level signal that tells the microcontroller to stop its current task, jump to a special function called an Interrupt Service Routine (ISR), execute it, and return.

## The Golden Rules of ISRs
ISRs disrupt the normal flow of the processor, so they have strict limitations:
1. **Keep it Fast:** Do the bare minimum. Set a boolean flag to `true` and let the main loop handle the heavy lifting.
2. **No Blocking Code:** NEVER use `delay()`, `Serial.print()`, or I2C/WiFi transmissions inside an ISR. They will crash your system.
3. **The `volatile` Keyword:** Any variable modified inside an ISR and read in the main loop MUST be declared as `volatile`. This ensures the compiler fetches it directly from RAM, not a cached register.
4. **RAM Allocation:** On the ESP32, use the `IRAM_ATTR` attribute to load the ISR into fast internal RAM.

## Debouncing
Mechanical switches bounce, causing the electrical signal to fluctuate rapidly upon pressing. This can trigger an ISR dozens of times for a single press. Use a hardware capacitor to smooth the noise, or implement software debouncing by ignoring interrupts that occur within milliseconds of each other. Properly implemented interrupts are the foundation of a safe robotic system.

```cpp
volatile unsigned long lastInterruptTime = 0;
const unsigned long debounceDelay = 50; // 50 milliseconds

void IRAM_ATTR buttonISR() {
  unsigned long interruptTime = millis();
  
  // If interrupts come faster than 50ms, assume it's a bounce and ignore
  if (interruptTime - lastInterruptTime > debounceDelay) {
    // Valid press, set flag
    buttonPressed = true;
  }
  lastInterruptTime = interruptTime;
}
```

