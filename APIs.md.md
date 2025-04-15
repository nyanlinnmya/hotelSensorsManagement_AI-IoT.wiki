# 📡 API Documentation

This project uses RabbitMQ for internal communication and Supabase as an external API interface.

---

## 📬 RabbitMQ Topics

### 🧩 Exchange: `sensor_data_exchange`

Routes all sensor simulation data.

- **Routing keys**:
  ```
  room101.iaq
  room101.power
  room101.presence
  ```

- **Consumers**:
  - `sensors_subscriber`
  - `fault_detection_agent`
  - `occupancy_detection_agent`

---

### 🧩 Exchange: `fault_exchange`

Receives and broadcasts fault alerts.

- **Routing keys**:
  ```
  room101.fault
  ```

- **Consumer**:
  - `supabase_updater_agent`

---

### 🧩 Exchange: `occupancy_exchange`

Receives occupancy decisions from the occupancy detection agent.

- **Routing keys**:
  ```
  room101.occupancy
  ```

- **Consumer**:
  - `supabase_updater_agent`

---

## ☁️ Supabase Tables (via REST)

### `room_sensors`

- **Upsert Endpoint** (via SDK):
  ```
  POST /rest/v1/room_sensors
  ```

- Used by: `supabase_updater_agent`, `fault_detection_agent`

### `room_states`

- **Upsert Endpoint**:
  ```
  POST /rest/v1/room_states
  ```

- Used by: `fault_detection_agent`, `occupancy_detection_agent`

- Realtime Subscribed by: React Dashboard

---

## ⚠️ RLS Policy Notes

- Supabase uses row-level security (RLS)
- Each table has a permissive policy (`true`) to allow inserts/updates via the `anon` key
