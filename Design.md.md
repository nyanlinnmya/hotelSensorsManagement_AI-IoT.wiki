# 🧠 Design Decisions

This system is modular, scalable, and designed for extensibility.

---

## ✅ Why RabbitMQ?

- Pub/Sub flexibility
- Multiple agents can consume the same message
- Works well with Docker and `aio-pika`

---

## ✅ Why Supabase?

- Simple setup
- REST + Realtime API out of the box
- PostgreSQL under the hood
- Works perfectly with dashboards via subscriptions

---

## ✅ Why TimescaleDB?

- Time-series optimized
- Fast queries over historical sensor data
- Native PostgreSQL compatibility

---

## ✅ Why Python Agents?

- Async-ready via `aio-pika`, `httpx`, `asyncio`
- Fast to prototype logic
- Each agent is replaceable or upgradable independently

---

## 🛠️ Why Docker?

- Portable
- Clean startup ordering
- Easy environment sharing and testing
