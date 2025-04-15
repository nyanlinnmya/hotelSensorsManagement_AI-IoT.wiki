# 🚀 Deployment Guide

Run everything with Docker Compose.

---

## 🧱 Requirements

- Docker
- Docker Compose
- Supabase account

---

## 🔧 Build and Run

```bash
cd docker-setup
docker-compose up -d --build
```

---

## 🧼 Shut Down

```bash
docker-compose down
```

---

## ✅ Services Launched

- RabbitMQ (15672 UI)
- TimescaleDB
- Supabase Updater
- Sensors Publisher
- Dashboard on [http://localhost:3000](http://localhost:3000)
