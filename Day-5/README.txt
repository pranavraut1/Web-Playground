# World Clock Dashboard

A responsive **World Clock Dashboard** built using **HTML, CSS, and JavaScript**.  
It shows real-time digital clocks for multiple cities and an **analog clock** that updates based on the selected city.

---

## Features

- Live time updates every second
- Multiple global time zones
- Interactive city selection
- Analog clock synced with selected city
- Clean glassmorphism UI
- Mobile & desktop responsive
- Single-page project (one HTML file)

---

##  Technologies Used

- **HTML** – Structure
- **CSS** – Styling & layout
- **JavaScript** – Logic & time handling
- `toLocaleTimeString()` – Time zone conversion
- `setInterval()` – Real-time updates

---

## Available Cities

- Pune 🇮🇳 (Asia/Kolkata)
- Singapore 🇸🇬 (Asia/Singapore)
- Manila 🇵🇭 (Asia/Manila)
- Los Angeles 🇺🇸 (America/Los_Angeles)
- Cali 🇨🇴 (America/Bogota)
- Atlanta 🇺🇸 (America/New_York)
- London 🇬🇧 (Europe/London)

---

##  How It Works

- Default city is **Pune**
- Clicking a city updates:
  - Active time zone
  - Analog clock hands
  - “Currently Showing” label
- Clock updates every second using JavaScript

**Clock hand rotation logic:**
- Hour → `(hours % 12) * 30 + minutes * 0.5`
- Minute → `minutes * 6`
- Second → `seconds * 6`

---

##  How to Run

1. Download or clone the repository
2. Open `index.html` in any browser
3. Click on a city to change the clock

-------------------------------------------------------

**Pranav Raut**  
Java Full Stack Developer  
ThinkSchool – Day 5 Task


Free to use for learning and educational purposes.
