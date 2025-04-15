# 🏗️ System Architecture

This system follows a **modular microservice-style architecture**, where each Python agent handles a specific responsibility. Services communicate via **RabbitMQ** using structured routing keys, while Supabase and TimescaleDB serve as cloud and historical backends.

---

## 🧩 Components Overview

### 1. **RabbitMQ**
- Serves as the central message bus.
- Used for publishing sensor data, fault alerts, and occupancy events.
- All agents are publishers and/or subscribers to different topics.

### 2. **Sensor Agents**
- `sensors_simulator.py`: Simulates IAQ, power, and presence values.
- `sensors_publisher.py`: Publishes those values to RabbitMQ at different intervals.

### 3. **Data Handlers**
- `sensors_subscriber.py`: Listens for sensor data and logs into TimescaleDB.
- `database_writer.py`: Used by all agents for Timescale and Supabase writes.

### 4. **Detection Agents**
- `fault_detection_agent.py`: Detects offline sensors or out-of-threshold readings.
- `occupancy_detection_agent.py`: Fuses CO₂ slope + presence logic for occupancy.

### 5. **State Updater**
- `supabase_updater_agent.py`: Updates Supabase `room_states` table periodically with latest values and health indicators.

### 6. **Frontend**
- React dashboard shows latest room status, historical health, and dials for CO₂, temperature, humidity, etc.

---

## 🌐 Architecture Diagram

```mermaid
graph TD
  subgraph Room Simulators
    SS[Sensor Simulator]
  end

  subgraph RabbitMQ
    MQ((Message Broker))
  end

  subgraph Agents
    PUB[Publisher Agent]
    SUB[Subscriber Agent]
    FAULT[Fault Detection]
    OCC[Occupancy Detection]
    UPDATER[Supabase Updater]
  end

  subgraph Storage
    TSDB[TimescaleDB]
    SUPA[Supabase]
  end

  subgraph UI
    DASH[React Dashboard]
  end

  SS --> PUB
  PUB --> MQ

  MQ --> SUB
  MQ --> FAULT
  MQ --> OCC

  SUB --> TSDB
  FAULT --> TSDB
  OCC --> TSDB
  UPDATER --> SUPA

  FAULT --> UPDATER
  OCC --> UPDATER

  SUPA --> DASH
```

## 💡 Benefits of This Architecture

- **Decoupled agents via RabbitMQ**  
  Each component operates independently and communicates through topic-based messaging, enabling loose coupling.

- **Easy to scale or replace individual agents**  
  You can modify or replace a single Python agent without affecting the rest of the system.

- **Hybrid storage model: historical + realtime**  
  - **TimescaleDB** stores long-term, queryable time-series data  
  - **Supabase** provides real-time snapshots and instant UI updates

- **Simple dashboard integration**  
  A React dashboard can subscribe directly to Supabase, with no need to manage WebSocket connections or message brokers directly.
