---
title: "MQTT: The IoT Standard"
date: "2026-06-18"
author: "Grabber Team"
tags: ["MQTT", "IoT", "Messaging", "Protocols"]
---

# MQTT: The Lightweight IoT Standard

![Protocol Hero](/home/thathsara/.gemini/antigravity/brain/7ca2dc5d-fbe1-43f1-943a-59f4b4dd2d43/protocol_hero_1781771861014.png)

MQTT (Message Queuing Telemetry Transport) is the backbone of modern IoT communications. It's a lightweight, publish-subscribe protocol designed for low-bandwidth networks and small code footprints, making it perfect for microcontroller-based robotics like the Grabber project.

## Core Concepts
Unlike traditional client-server architecture, MQTT relies on a **Broker** (like Mosquitto or HiveMQ) that routes messages. Clients connect to the broker and can:
- **Publish:** Send data to a specific *Topic* (e.g., `grabber/telemetry/battery`).
- **Subscribe:** Tell the broker they want to receive all messages published to a specific Topic.

```mermaid
sequenceDiagram
    participant P as Publisher (Robot)
    participant B as Broker (Mosquitto)
    participant S as Subscriber (Dashboard)
    
    S->>B: SUBSCRIBE: grabber/telemetry/#
    B-->>S: SUBACK
    
    P->>B: PUBLISH: grabber/telemetry/battery (12.4V)
    B->>S: Forward: grabber/telemetry/battery (12.4V)
    
    P->>B: PUBLISH: grabber/telemetry/joint1 (45 deg)
    B->>S: Forward: grabber/telemetry/joint1 (45 deg)
```

## Ensuring Reliability
MQTT guarantees delivery through three Quality of Service (QoS) levels:
- **QoS 0:** "Fire and forget." The message might be lost.
- **QoS 1:** "At least once." The sender resends until an acknowledgment is received.
- **QoS 2:** "Exactly once." A slow but perfectly safe four-step handshake.

## Advanced Features
- **Retained Messages:** A publisher can tell the broker to "retain" the last message on a topic. New subscribers instantly receive this state upon connecting.
- **Last Will and Testament (LWT):** A client can register a "Will". If it disconnects unexpectedly, the broker automatically publishes the Will on the client's behalf, providing a built-in way to detect offline devices.
- **Topic Wildcards:** Use `+` for a single-level wildcard or `#` for a multi-level wildcard to subscribe to an entire hierarchy of topics at once!
