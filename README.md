# security-obelisk

>Distributed perimeter surveillance network.  
The system consists of autonomous edge nodes ("obelisks") equipped with cameras and sensors, and a centralized hub that aggregates data, performs analysis, and provides visualization.

---

## Repository Structure

```yaml
obelisk-surveillance/
├── hub/ # Central control, aggregation, visualization
└── edge/ # Code and services running on each obelisk node
```

---

## Overview

Each **edge** node operates as an independent surveillance pillar equipped with:
- 360° cameras
- Wi-Fi and device detection modules
- Optional lighting and mechanical actuation
- Local compute (Jetson Nano, Raspberry Pi, etc.)

The **hub** aggregates feeds from all obelisks, processes video and telemetry in real time, and provides an operator dashboard with event logs, map visualization, and system health status.

---

## System Architecture

1. **Edge Nodes**
   - Capture and encode video streams
   - Perform optional on-device motion or object detection
   - Transmit compressed video and telemetry to the hub via LAN or mesh Wi-Fi
   - Respond to hub commands (status, light control, reboot, etc.)

2. **Hub Node**
   - Collects and synchronizes all video streams
   - Provides live view, playback, and alert dashboards
   - Handles data storage and network coordination
   - Optionally runs 3D reconstruction or SLAM modules

---

## Dependencies

### Edge
- Python 3.10+
- OpenCV
- FFmpeg / GStreamer
- Flask or FastAPI (for control API)
- Optional: TensorRT or PyTorch (for AI detection)
- MQTT or WebSocket client (for communication)

### Hub
- Python 3.10+
- Flask / FastAPI (API and dashboard)
- OpenCV + Numpy
- WebSocket / MQTT broker (e.g., Mosquitto)
- SQLite or PostgreSQL (data logging)
- RTSP or WebRTC server for live streaming
- Optional: RTAB-Map or Open3D for 3D mapping

---

## Network Configuration

- Each obelisk connects via LAN or mesh Wi-Fi.
- The hub acts as DHCP and DNS coordinator (static IPs recommended).
- Video streams use RTSP or WebRTC.
- Command and telemetry channels use MQTT over TLS.
- NTP synchronization ensures consistent timestamps.

---

## Deployment

1. **Prepare Edge Node**
   - Install OS (Ubuntu Server / Raspberry Pi OS Lite).
   - Clone this repository.
   - Navigate to `edge/` and install dependencies:
     ```
     cd edge
     pip install -r requirements.txt
     ```
   - Edit `config.yaml` with unique node ID, IP, and hub address.
   - Start services:
     ```
     python edge_main.py
     ```

2. **Prepare Hub**
   - Install OS on main PC or Jetson Orin.
   - Clone this repository.
   - Navigate to `hub/` and install dependencies:
     ```
     cd hub
     pip install -r requirements.txt
     ```
   - Configure `hub_config.yaml` with network and storage settings.
   - Start server:
     ```
     python hub_main.py
     ```
   - Access the web dashboard at `http://<hub-ip>:8080`.

---

## Data Flow

1. Cameras capture and encode video on each edge node.
2. Video is streamed via RTSP to the hub.
3. Wi-Fi, light, and status telemetry is sent via MQTT.
4. The hub synchronizes, records, and displays all inputs in a unified dashboard.

---

## Logging and Storage

- Edge nodes log locally in `/var/log/obelisk-edge/`.
- Hub stores:
  - Video recordings (`/data/recordings/`)
  - Event metadata (`/data/events.db`)
  - System logs (`/var/log/obelisk-hub/`)
- Rotation and cleanup are handled by daily cron tasks.

---

## Security

- All communication between nodes is encrypted (TLS 1.3).
- Hub authenticates edge nodes via key pairs.
- Video data is retained locally; no external cloud transmission by default.
- Optional firewall rules can restrict all traffic to LAN only.

---

## Future Extensions

- Integrate edge AI object tracking and classification.
- Add LIDAR or radar modules for enhanced detection.
- Implement 3D property mapping using SLAM.
- Mobile app integration for alerts and live view.

---

## License

MIT License. See `LICENSE` file for details.

---
