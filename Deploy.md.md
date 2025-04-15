# 🚀 Deployment Guide

This guide explains how to clone the repository and run the entire system using Docker Compose.

---

## 🧱 Requirements

- Docker
- Docker Compose
- Supabase account (cloud-hosted)

---

## 📥 Step 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/hotelSensorsManagement_AI-IoT.git
cd hotelSensorsManagement_AI-IoT/docker-setup
```

---

## 🏗️ Step 2: Build and Run All Services

```bash
docker-compose up -d --build
```

This will start all core services:
- RabbitMQ + Management UI
- TimescaleDB
- Python agents (fault, occupancy, publisher, subscriber)
- Supabase updater
- React dashboard via NGINX

---

## 🧼 Step 3: Shut Down the System

```bash
docker-compose down
```

---

## 🌐 Access Points

| Service          | URL                                 |
|------------------|--------------------------------------|
| React Dashboard  | [http://localhost:3000](http://localhost:3000) |
| RabbitMQ UI      | [http://localhost:15672](http://localhost:15672) |
| Supabase Studio  | [https://app.supabase.com](https://app.supabase.com) |
