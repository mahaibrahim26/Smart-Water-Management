# Smart Water Management System

An IoT-to-Cloud data pipeline for real-time water flow monitoring 
and anomaly detection, built as a team project for Introduction to 
IoT & Cloud Computing at SRH Berlin.

## Overview

Water wastage and undetected leaks cause significant resource loss 
in cities and households. Traditional systems lack real-time 
monitoring. This project addresses that gap using a hybrid 
IoT → Cloud architecture that enables both real-time alerting 
and historical trend analysis.

---

## System Architecture

The pipeline flows through five stages:
### Edge / IoT Layer
- `simulator.py` — virtual IoT water flow sensor for three Berlin 
  locations (Center, North, South)
- Generates flow rate (0–12 L/min), GPS coordinates, device ID, 
  and UTC timestamp as JSON
- Publishes to HiveMQ MQTT broker over TLS (port 8883) every 2–5 
  seconds per sensor
- `mqtt_to_pubsub.py` — bridge that subscribes to `water/sensor` 
  topic and forwards messages to GCP Pub/Sub

### Cloud Layer (GCP)
| Component | Role |
|-----------|------|
| Cloud Pub/Sub | Ingests and queues MQTT messages |
| Cloud Function | Triggered per message — decodes JSON, applies anomaly logic, inserts to BigQuery |
| BigQuery | Stores structured sensor readings for analytics |
| Looker Studio | Visualizes flow trends and flags anomalies in near real-time |

### Anomaly Detection Logic
```python
anomaly = flow_rate > 10.0 or flow_rate < 0.1
```
Flags readings as leak or overuse automatically.

---

## Sample Payload
```json
{
  "device_id": "sensor_berlin_center",
  "flow_rate": 10.49,
  "timestamp": "2025-11-12T15:00:52Z",
  "latitude": 52.52,
  "longitude": 13.405
}
```

---

## Cloud Service Model

- **PaaS** — BigQuery, Pub/Sub, Looker Studio (fully managed by GCP)
- **FaaS** — Cloud Functions (serverless, event-driven)
- **Cost** — Pay-per-use; prototype runs for under €5/month using 
  GCP free tier

---

## Technologies

| Layer | Technology |
|-------|-----------|
| Sensor simulation | Python 3, paho-mqtt |
| Message transport | MQTT over TLS, HiveMQ |
| Cloud messaging | GCP Pub/Sub |
| Processing | GCP Cloud Functions |
| Storage | BigQuery |
| Visualization | Looker Studio |

---

## Scientific Method

- **Observation:** Water systems face undetected leaks and irregular 
  usage patterns
- **Hypothesis:** An IoT + Cloud pipeline can detect abnormal water 
  flow in near real-time
- **Result:** System reliably captured and flagged anomalies across 
  three simulated sensors
- **Conclusion:** Architecture validated for real-time water flow 
  monitoring

---

## Repository Contents

- `simulator/simulator.py` — IoT sensor simulator
- `mqtt_to_pubsub.py` — MQTT to GCP Pub/Sub bridge
- `cloud_function/` — GCP Cloud Function source
- `Iot_Smart_water_management.pdf` — Project presentation (PDF)
