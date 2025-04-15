# 🗄️ Database Design & ER Diagram

This system uses a hybrid data model that combines:

- **TimescaleDB** for long-term time-series logging
- **Supabase** for realtime UI updates and room state tracking

---

## 🛢️ TimescaleDB: `raw_data` Table

Used by the `sensors_subscriber.py` to log all raw sensor data.

### 📐 Schema

| Column    | Type        | Description                       |
|-----------|-------------|-----------------------------------|
| timestamp | INTEGER     | Unix timestamp (seconds)          |
| datetime  | TIMESTAMPTZ | ISO format with timezone          |
| device_id | TEXT        | Room ID (e.g. `room101`)          |
| datapoint | TEXT        | Sensor type (e.g. `temperature`)  |
| value     | TEXT        | Raw value (stored as string)      |

> 📌 This table is optimized for time-series analysis, aggregations, and export.

---

## ☁️ Supabase: `room_sensors` Table

Tracks latest values of each room's sensors (IAQ, presence, power).

### 📐 Schema

| Column         | Type        | Description                            |
|----------------|-------------|----------------------------------------|
| room_id        | TEXT        | Room name (primary key part)           |
| timestamp      | INTEGER     | Unix time (used in primary key)        |
| datetime       | TIMESTAMPTZ | Time of reading                        |
| temperature    | NUMERIC     | Degrees Celsius                        |
| humidity       | NUMERIC     | % Relative humidity                    |
| co2            | NUMERIC     | CO₂ concentration in ppm               |
| presence_state | TEXT        | `occupied`, `unoccupied`, `passive`    |
| power_data     | NUMERIC     | Power consumption in kW                |

> Primary key: `(room_id, timestamp)`

---

## ☁️ Supabase: `room_states` Table

Stores the latest known occupancy/fault status per sensor per room.

### 📐 Schema

| Column                | Type        | Description                            |
|------------------------|-------------|----------------------------------------|
| room_id               | TEXT        | Room ID                                |
| is_occupied           | BOOLEAN     | True = occupied                        |
| vacancy_last_updated  | TIMESTAMPTZ | When the occupancy state changed       |
| datapoint             | TEXT        | Which sensor is being tracked          |
| health_status         | TEXT        | `healthy`, `warning`, `critical`       |
| datapoint_last_updated| TIMESTAMPTZ | Last change to this datapoint’s state  |

> Primary key: `(room_id, datapoint)`

---

## 📊 ER Diagram

```mermaid
erDiagram
  ROOM_SENSORS ||--o{ ROOM_STATES : has

  ROOM_SENSORS {
    text room_id
    integer timestamp
    timestamptz datetime
    numeric temperature
    numeric humidity
    numeric co2
    text presence_state
    numeric power_data
  }

  ROOM_STATES {
    text room_id
    boolean is_occupied
    timestamptz vacancy_last_updated
    text datapoint
    text health_status
    timestamptz datapoint_last_updated
  }
```

---

## 🔐 RLS Policies for Supabase

| Table         | Policy Name | Rule                         |
|---------------|-------------|------------------------------|
| room_sensors  | upsert_all  | `ALLOW ALL`                  |
| room_states   | upsert_all  | `ALLOW ALL`                  |

> Both tables have Row-Level Security (RLS) enabled with policies to allow public inserts and updates for unauthenticated access (via anon key).
