# 📽️ Demo Walkthrough

Follow these steps to test the live system.

---

## 🟢 Step 1: Start the System

```bash
docker-compose up -d
```

---

## 🧪 Step 2: View Dashboard

Visit: [http://localhost:3000](http://localhost:3000)

- You’ll see cards for each room
- Health indicators (red/yellow/green)
- Meter dials (temp, humidity, CO₂)

---

## 📡 Step 3: RabbitMQ Monitoring

Visit: [http://localhost:15672](http://localhost:15672)

- Username: `admin`
- Password: `secret`
- See queues, exchanges, bindings

---

## ☁️ Step 4: Supabase Studio

- View live updates to:
  - `room_states`
  - `room_sensors`
- Access via Supabase dashboard online

---

## 📷 Screenshots

> You can add screenshots here of:
- Dashboard cards
- RabbitMQ UI
- Supabase Table updates
