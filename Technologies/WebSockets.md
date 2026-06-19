# WebSockets (Real-Time Telemetry)

## 1. Overview
WebSockets provide a full-duplex, persistent communication channel over a single TCP connection. In IoT and robotics (like the Grabber project), they are essential for pushing real-time, high-frequency telemetry (like 10Hz joint angles or battery voltage) directly to web browsers and mobile apps without the overhead of HTTP polling.

## 2. HTTP Polling vs. WebSockets
- **HTTP Polling:** The client (browser) asks the server "Do you have new data?" every 100ms. The server replies "Yes/No". This generates massive HTTP header overhead, wastes bandwidth, and introduces latency.
- **WebSocket:** The client makes a single HTTP request asking to "Upgrade" to a WebSocket connection. If the server agrees, the HTTP connection is kept open. Now, the server can push data to the client *the exact millisecond* it arrives, with just a few bytes of framing overhead.

## 3. Practical Implementation: The Backend (Python/FastAPI)

In the `grabber-telemetry-service`, FastAPI is used to manage WebSocket connections.

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from typing import List
import asyncio
import json

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.active_connections: List[WebSocket] = []

    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)

    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)

    async def broadcast(self, message: dict):
        # Push data to all connected clients simultaneously
        for connection in self.active_connections:
            await connection.send_json(message)

manager = ConnectionManager()

@app.websocket("/ws/telemetry")
async def websocket_endpoint(websocket: WebSocket):
    await manager.connect(websocket)
    try:
        while True:
            # We keep the connection open. In a real app, an MQTT subscriber 
            # would trigger manager.broadcast(data) instead of this loop.
            data = await websocket.receive_text()
            print(f"Received from client: {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
```

## 4. Practical Implementation: The Frontend (React)

In the `grabber-web-dashboard`, React connects to the WebSocket to update the UI instantly.

```javascript
import React, { useState, useEffect } from 'react';

function TelemetryDashboard() {
  const [telemetry, setTelemetry] = useState({ voltage: 0, j1: 0 });

  useEffect(() => {
    // 1. Establish connection (wss:// for secure TLS)
    const ws = new WebSocket('ws://localhost:8000/ws/telemetry');

    // 2. Event listener for successful connection
    ws.onopen = () => {
      console.log('Connected to Telemetry Stream');
    };

    // 3. Event listener for incoming messages from the server
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      setTelemetry(data); // Instantly triggers a React re-render
    };

    // 4. Cleanup on unmount
    return () => {
      ws.close();
    };
  }, []);

  return (
    <div>
      <h2>Live Telemetry</h2>
      <p>Voltage: {telemetry.voltage} V</p>
      <p>Base Angle (J1): {telemetry.j1}°</p>
    </div>
  );
}

export default TelemetryDashboard;
```
