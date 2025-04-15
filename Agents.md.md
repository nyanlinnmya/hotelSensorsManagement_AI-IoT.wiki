# 🤖 Python Agents Overview

Each service is an independent Python process running in Docker, communicating via RabbitMQ.

---

## 🟢 Sensor Publisher

- Simulates and publishes:
  - IAQ (CO₂, temp, humidity) every 60s
  - Power consumption every 60s
  - Presence state every 1s
- Sends messages to `sensor_data_exchange`

---

## 🟠 Sensor Subscriber

- Subscribes to all sensor data
- Aggregates messages and logs them to TimescaleDB (`raw_data`)
- One log entry per datapoint (e.g., `temperature`, `co2`, etc.)

---

## 🔴 Fault Detection Agent

- Subscribes to sensor streams
- Detects:
  - Offline sensors
  - Abnormally high CO₂ or power spikes
- Publishes fault alerts to `fault_exchange`
- Logs alerts in Supabase (`room_states`)
- Also stores raw datapoints in TimescaleDB

---

## 🟡 Occupancy Detection Agent

- Subscribes to:
  - `presence` messages
  - `iaq` messages
- Uses CO₂ slope + presence state to infer occupancy
- Updates Supabase with:
  - `room_id`
  - `is_occupied = True/False`
  - `datapoint = co2/presence_state`

---

## 🟣 Supabase Updater Agent

- Subscribes to:
  - `fault_exchange`
  - `occupancy_exchange`
- Updates:
  - `room_states`: Realtime view of fault/occupancy status
  - `room_sensors`: Latest values for each room
- Designed for dashboard integration

---

## ⚙️ RabbitMQ Setup Script

- `setup_rabbitmq.py` runs once
- Declares:
  - Exchanges (`sensor_data_exchange`, etc.)
  - Queues (one per room or topic)
  - Bindings based on `config.py`
