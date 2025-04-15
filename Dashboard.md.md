# 📊 React Dashboard

A simple React app displays live sensor status and room occupancy with visual indicators.

---

## 🔧 Tech Stack

- React + Recharts
- Supabase client SDK (`@supabase/supabase-js`)
- NGINX (via Docker) to serve static build

---

## 🧠 Features

- Realtime occupancy status from Supabase
- Meter-style dials for:
  - CO₂
  - Temperature
  - Humidity
- Health status: red/yellow/green based on sensor state
- Renders data per room, with separate cards

---

## 🧩 Supabase Integration

```js
const supabase = createClient(
  'https://your-project.supabase.co',
  'your-anon-key'
)

supabase
  .channel('room_updates')
  .on('postgres_changes', { event: '*', table: 'room_states' }, payload => {
    // live update
  })
  .subscribe()
```

---

## 🚀 How to Run

```bash
cd hotel-iot-dashboard/react-app
npm install
npm run build
```

Served via Docker using NGINX on port `3000`.

Visit: [http://localhost:3000](http://localhost:3000)
