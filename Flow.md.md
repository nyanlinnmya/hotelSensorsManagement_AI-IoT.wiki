# 🔄 System Flow & Sequence Diagrams

This page documents how data flows through the system, from simulated sensor data to the dashboard, using RabbitMQ as the central event bus.

---

## 📊 High-Level Flow Diagram

```mermaid
graph TD
  SENSORS[Sensor Simulator (IAQ, Power, Presence)] --> PUBLISHER[Sensor Publisher]
  PUBLISHER --> RABBITMQ[RabbitMQ Exchange (sensor_data)]
  RABBITMQ --> SUBSCRIBER[Sensor Subscriber]
  RABBITMQ --> FAULT[Fault Detection Agent]
  RABBITMQ --> OCCUPANCY[Occupancy Detection Agent]
  SUBSCRIBER --> TIMESCALEDB[TimescaleDB (raw_data)]
  FAULT --> SUPABASE[Supabase (room_states)]
  OCCUPANCY --> SUPABASE
  SUPABASE --> DASHBOARD[React Dashboard]
```

---

## 🔁 Sequence Diagram: Room Event Processing

```mermaid
sequenceDiagram
  participant Sim as SensorSimulator
  participant Pub as SensorPublisher
  participant MQ as RabbitMQ
  participant Sub as SensorSubscriber
  participant Fault as FaultAgent
  participant Occ as OccupancyAgent
  participant Supa as Supabase
  participant Dash as ReactDashboard

  Sim->>Pub: Generate IAQ/Power/Presence data
  Pub->>MQ: Publish messages with routing keys
  MQ->>Sub: Forward messages to queues
  MQ->>Fault: Forward messages
  MQ->>Occ: Forward messages

  Sub->>TimescaleDB: Log raw sensor data
  Fault->>Supa: Upsert fault info (room_states)
  Occ->>Supa: Upsert occupancy status (room_states)

  Supa-->>Dash: Push realtime updates to frontend
```

---

## 🧠 Message Routing Pattern

Messages are routed using the following topic format:

```
<room_id>.<sensor_type>
```

Examples:
- `room101.iaq`
- `room102.presence`
- `room101.power`

Agents subscribe using wildcard bindings such as:
- `room101.*`
- `*.presence`
- `#` (all)

---

## 🔗 Message Queues

| Queue Name                      | Subscribed By         | Purpose                                 |
|---------------------------------|------------------------|------------------------------------------|
| `room101_iaq_queue`             | sensors-subscriber     | For logging IAQ to TimescaleDB          |
| `room101_presence_queue`        | sensors-subscriber     | For presence updates                    |
| `fault_detection_queue`         | fault_detection_agent  | For all sensor types                    |
| `occupancy_detection_queue`     | occupancy_agent        | For IAQ + presence                      |
| `room_states_occupancy_queue`   | supabase_updater_agent | Receives occupancy updates              |
| `room_states_fault_queue`       | supabase_updater_agent | Receives fault status updates           |

---

## 💡 Notes

- All messages are routed through topic-based RabbitMQ exchanges.
- Faults and occupancy status are published back into RabbitMQ for separation of concerns.
- Supabase uses RLS policies and Realtime subscriptions to notify the frontend.
