# LoRa-Based IoT Sensor Monitoring with AWS Cloud Integration

An end-to-end Internet of Things (IoT) telemetry prototype that captures ultrasonic distance measurements at the edge, transmits them wirelessly over a 433 MHz LoRa link, and streams live sensor and radio-link metrics to a real-time web dashboard hosted on Amazon EC2.

---

## Architecture Overview

```text
[HC-SR04 Ultrasonic Sensor]
           │ (Trigger / Echo)
           ▼
[ESP8266 NodeMCU Transmitter] ──(SPI)──▶ [SX1278 Ra-02 LoRa @ 433 MHz]
                                                     │
                                             (Wireless LoRa Link)
                                             SF9 | 125 kHz | CR 4/5
                                                     │
                                                     ▼
[ESP32 DevKit Receiver] ◀─────(SPI)───── [SX1278 Ra-02 LoRa @ 433 MHz]
           │
           │ (Wi-Fi / HTTP POST JSON)
           ▼
[AWS EC2 Instance] ──▶ [Node.js + Express.js REST API] ──▶ [Live Web Dashboard]
```

---

## Key Features

- **Edge Sensing & Packetization:** Reads target distance via an HC-SR04 ultrasonic sensor on an ESP8266 NodeMCU and formats payloads as `DIST,<sequence>,<distance>` (e.g., `DIST,130,30.7`).
- **Long-Range Wireless Link:** Uses SX1278 Ra-02 LoRa transceivers over SPI at **433 MHz** (Spreading Factor `SF9`, Bandwidth `125 kHz`, Coding Rate `4/5`, Sync Word `0x12`, CRC enabled).
- **Gateway Processing & Radio Telemetry:** An ESP32 DevKit parses incoming LoRa packets, extracts **RSSI** (dBm) and **SNR** (dB) from the radio driver, and forwards structured JSON payloads over Wi-Fi via HTTP POST.
- **Cloud Ingestion & Live Dashboard:** A Node.js/Express.js server on **Amazon EC2** ingests telemetry and serves a browser-based dashboard displaying real-time distance, RSSI, SNR, packet sequence count, and a live distance-versus-time chart.

---

## Tech Stack

- **Hardware:** ESP8266 NodeMCU, ESP32 DevKit, HC-SR04 Ultrasonic Sensor, SX1278 Ra-02 LoRa Modules (433 MHz)
- **Embedded Firmware:** C/C++, Arduino Framework, PlatformIO (VS Code), SPI, I2C
- **Cloud & Backend:** Amazon EC2, Node.js, Express.js, REST APIs, JSON
- **Frontend:** HTML/CSS/JavaScript live telemetry dashboard

---

## Sample Payload Format

**LoRa Wireless Packet (Transmitter → Receiver):**
```text
DIST,173,30.7
```

**HTTP POST JSON Payload (ESP32 → AWS EC2):**
```json
{
  "deviceId": "LoRa-Transmitter-01",
  "distance": 30.7,
  "rssi": -34,
  "snr": 13,
  "sequence": 173
}
```

---

## Setup & Deployment

1. **Flash Transmitter Firmware:** Open the transmitter project in PlatformIO, verify GPIO/SPI pin mappings for the HC-SR04 and SX1278, and upload to the ESP8266 NodeMCU.
2. **Deploy Cloud Backend:** Launch an Amazon EC2 instance, open the application port (e.g., `3000`) in the Security Group, install Node.js dependencies (`npm install`), and start the Express server (`node server.js`).
3. **Flash Receiver Firmware:** Update `WIFI_SSID`, `WIFI_PASSWORD`, and `SERVER_URL` (your EC2 public IP/endpoint) in `main.cpp`, then build and upload to the ESP32 DevKit via PlatformIO.
4. **Monitor Live Data:** Open `http://<EC2-PUBLIC-IP>:3000` in a browser to view real-time telemetry and the distance-vs-time plot.

---

## Future Enhancements

- **Scalable AWS Ingestion:** Migrate from a single EC2 Node.js process to **AWS IoT Core (MQTT) → AWS Lambda → Amazon DynamoDB / Timestream** for persistent historical storage and multi-device scaling.
- **Security:** Add payload encryption and device authentication (TLS/X.509 certificates).
- **Adaptive Link Control:** Implement Adaptive Data Rate (ADR) / dynamic Spreading Factor adjustment based on observed RSSI, SNR, and packet delivery ratio.
