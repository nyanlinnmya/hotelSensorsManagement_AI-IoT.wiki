# 🏨 HotelSensorsManagement – AI & IoT Based Room Monitoring

Welcome to the official documentation for the **Hotel Sensors Management** project – a modular, real-time AIoT system built to monitor hotel room conditions, detect sensor anomalies, infer guest occupancy, and display everything on a beautiful web dashboard.

## 🔧 Features
- Simulated IAQ + presence + power data
- Realtime event streaming via RabbitMQ
- Fault detection (sensor offline, CO₂/power spikes)
- Occupancy detection using fused CO₂ slope + presence logic
- Cloud-based data logging via Supabase
- Historical storage in TimescaleDB
- Fully dockerized setup for easy deployment
- React dashboard with meter dials and health indicators

## 📦 Core Technologies
- **Python 3.11**
- **RabbitMQ** (Pub/Sub bus)
- **Supabase** (Realtime cloud DB)
- **TimescaleDB** (Time-series logging)
- **React + Recharts** (Dashboard)
- **Docker Compose** (Orchestration)

## 📚 Wiki Structure

- [Architecture](./Architecture.md)
- [Flow & Sequence Diagrams](./Flow.md)
- [Database Design & ERD](./Database.md)
- [API Documentation](./APIs.md)
- [Python Agents](./Agents.md)
- [React Dashboard](./Dashboard.md)
- [Design Rationale](./Design.md)
- [Deployment Guide](./Deploy.md)
- [Demo Walkthrough](./Demo.md)

---

> Developed by Nyan with ❤️
