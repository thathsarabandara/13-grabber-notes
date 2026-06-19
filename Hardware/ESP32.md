# ESP32 Microcontroller

## Overview
The ESP32 is a low-cost, low-power system on a chip (SoC) microcontroller with integrated Wi-Fi and dual-mode Bluetooth. Developed by Espressif Systems, it is widely used in IoT, robotics, and smart home applications due to its powerful processing capabilities and extensive peripheral support.

## Key Specifications
- **Processor:** Tensilica Xtensa Dual-Core 32-bit LX6 microprocessor, operating at 160 or 240 MHz.
- **Memory:** 520 KB SRAM, with external flash memory support (commonly 4MB or 8MB on development boards).
- **Wireless Connectivity:** 
  - Wi-Fi: 802.11 b/g/n
  - Bluetooth: v4.2 BR/EDR and BLE (Bluetooth Low Energy)
- **Power:** Operating voltage of 3.3V (Note: Inputs are NOT 5V tolerant).
- **Peripherals:** Capacitive touch, ADCs (Analog-to-Digital Converters), DACs (Digital-to-Analog Converters), I2C, UART, SPI, I2S, CAN bus 2.0, PWM (Pulse Width Modulation), etc.

## Role in the Grabber Project
In the context of the Grabber project, the ESP32 serves as the "brain" or the central orchestrator:
1. **Communication:** It handles wireless communication (via Wi-Fi or Bluetooth) to receive commands from the mobile app or web dashboard, and sends back telemetry data.
2. **Peripheral Control:** It interfaces with various sensors, motor drivers, and I2C modules (like the PCA9685) to execute physical actions.
3. **Processing:** It processes incoming joystick data or predefined autonomous scripts to determine the required servo angles.

## Best Practices & Tips
- **Power Supply:** The ESP32 can draw significant current spikes during Wi-Fi transmission (up to 500mA+). Ensure a robust 3.3V regulator is used; relying solely on a PC's USB port might lead to brownout resets.
- **Pin Limitations:** Not all pins are equal. Some are input-only (pins 34-39), and some are used for strapping (boot mode selection) and should not be pulled high/low unexpectedly during boot.
- **ADC Constraints:** The ADC on the ESP32 is somewhat non-linear. Software calibration or look-up tables might be needed for high-precision analog readings.
- **I2C Interface:** For connecting external modules like the PCA9685, any GPIO pins can be assigned as SDA/SCL, but default pins are usually GPIO 21 (SDA) and GPIO 22 (SCL).
