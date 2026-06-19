# ESP32-CAM Module

## 1. Overview
The ESP32-CAM is a very small, low-cost development board that pairs an ESP32-S chip with a 2-Megapixel OV2640 camera module and a microSD card slot. It is incredibly popular in IoT and robotics for adding vision capabilities (like live streaming or taking snapshots) over Wi-Fi without needing a bulky Raspberry Pi.

## 2. Key Hardware Features
- **Processor:** Same powerful dual-core ESP32 chip (Wi-Fi & Bluetooth).
- **Camera:** Usually comes with the OV2640 (2MP) sensor. It supports resolutions up to UXGA (1600x1200).
- **Memory (PSRAM):** This is critical. Video processing requires a lot of memory. The ESP32-CAM includes an extra 4MB of "PSRAM" (Pseudo-Static RAM). Without this PSRAM, the ESP32 wouldn't have enough memory to handle anything larger than tiny thumbnail images.
- **Storage:** Built-in microSD card slot for saving images or video locally.
- **Flash:** A ridiculously bright onboard LED connected to GPIO 4 (often used as a flash).

## 3. Role in the Grabber Project
In the Grabber robotic arm, the ESP32-CAM provides the "eyes" of the robot:
1. **Live Feed:** It captures frames and streams them as an MJPEG (Motion JPEG) stream over HTTP to the `grabber-telemetry-service`, which then relays it to the web and mobile dashboards.
2. **AI Vision Base:** By sending these frames to the `grabber-ai-service`, the system can perform YOLOv8 object detection, allowing the robotic arm to locate, identify, and pick up objects automatically.

## 4. The 3 Biggest "Gotchas" (Crucial for Robotics)

### 1. Power Supply Issues (Brownouts)
This is the #1 reason ESP32-CAMs fail. Turning on Wi-Fi and initializing the camera simultaneously causes a massive spike in current draw. 
- **Symptom:** You see `Brownout detector was triggered` repeatedly in the serial monitor, and the board keeps rebooting.
- **Solution:** Never power it directly from a computer's USB port if you are streaming video. Use a dedicated 5V power supply (like a Buck Converter) capable of delivering at least 2 Amps.

### 2. Flashing/Programming
Unlike a standard NodeMCU ESP32, the cheap ESP32-CAM modules **do not have a built-in USB port or USB-to-Serial converter**.
- **How to program it:** You must use an external FTDI (USB-to-TTL) programmer.
- **The Trick:** To put it into "Flash Mode", you must use a jumper wire to connect **GPIO 0 to GND** while powering it on. Remember to remove the wire before rebooting to run your code!
- *(Note: Newer versions called "ESP32-CAM-MB" come with a small USB "shield" that snaps onto the bottom and handles this automatically).*

### 3. Pin Starvation
The camera and the SD card slot monopolize almost every single GPIO pin on the ESP32.
- If you are using the camera, you have almost no pins left to control servos or read sensors.
- **Robotics Solution:** This is exactly why the Grabber architecture uses a separate standard ESP32 to control the motors (via the PCA9685 I2C driver) and uses the ESP32-CAM *exclusively* for video.

## 5. Basic Code Snippet (Camera Initialization)
When using the official `esp_camera.h` library, you have to configure the specific pins internally wired to the camera sensor. For the standard AI-Thinker model, it looks like this:

```cpp
#include "esp_camera.h"

// Pin definitions for the standard AI-Thinker ESP32-CAM
#define PWDN_GPIO_NUM     32
#define RESET_GPIO_NUM    -1
#define XCLK_GPIO_NUM      0
#define SIOD_GPIO_NUM     26
#define SIOC_GPIO_NUM     27
#define Y9_GPIO_NUM       35
#define Y8_GPIO_NUM       34
#define Y7_GPIO_NUM       39
#define Y6_GPIO_NUM       36
#define Y5_GPIO_NUM       21
#define Y4_GPIO_NUM       19
#define Y3_GPIO_NUM       18
#define Y2_GPIO_NUM        5
#define VSYNC_GPIO_NUM    25
#define HREF_GPIO_NUM     23
#define PCLK_GPIO_NUM     22

void setupCamera() {
  camera_config_t config;
  config.ledc_channel = LEDC_CHANNEL_0;
  config.ledc_timer = LEDC_TIMER_0;
  config.pin_d0 = Y2_GPIO_NUM;
  config.pin_d1 = Y3_GPIO_NUM;
  config.pin_d2 = Y4_GPIO_NUM;
  config.pin_d3 = Y5_GPIO_NUM;
  config.pin_d4 = Y6_GPIO_NUM;
  config.pin_d5 = Y7_GPIO_NUM;
  config.pin_d6 = Y8_GPIO_NUM;
  config.pin_d7 = Y9_GPIO_NUM;
  config.pin_xclk = XCLK_GPIO_NUM;
  config.pin_pclk = PCLK_GPIO_NUM;
  config.pin_vsync = VSYNC_GPIO_NUM;
  config.pin_href = HREF_GPIO_NUM;
  config.pin_sscb_sda = SIOD_GPIO_NUM;
  config.pin_sscb_scl = SIOC_GPIO_NUM;
  config.pin_pwdn = PWDN_GPIO_NUM;
  config.pin_reset = RESET_GPIO_NUM;
  config.xclk_freq_hz = 20000000;
  
  // Use JPEG format for streaming
  config.pixel_format = PIXFORMAT_JPEG; 
  
  // If PSRAM is found, use higher resolution and more buffers
  if(psramFound()){
    config.frame_size = FRAMESIZE_UXGA; // 1600x1200
    config.jpeg_quality = 10;
    config.fb_count = 2; // Double buffering
  } else {
    config.frame_size = FRAMESIZE_SVGA;
    config.jpeg_quality = 12;
    config.fb_count = 1;
  }

  // Initialize the camera
  esp_err_t err = esp_camera_init(&config);
  if (err != ESP_OK) {
    Serial.printf("Camera init failed with error 0x%x", err);
    return;
  }
  Serial.println("Camera initialized perfectly!");
}
```
