# Home Dashboard

A self-hosted family dashboard for a Raspberry Pi kiosk or any Docker-capable machine. Displays a shared Google Calendar, weather, and an RSS news ticker. A React web app lets family members sign in with Google and manage their calendars.

## Features

- Shared Google Calendar view (day / week / 2-week / month)
- Current weather via Open-Meteo (no API key required)
- RSS news ticker
- Family member management with per-user calendar colors
- Admin page for system settings
- Pi kiosk mode (full-screen Pygame display, no keyboard/mouse needed)

## Install options

### Docker (any machine)

**Prerequisites:** Docker + Docker Compose, a Google OAuth client ID/secret

```bash
git clone https://github.com/dmccollum-gl/home-dashboard.git
cd home-dashboard

# 1. Build the frontend
docker compose --profile build run --rm build-frontend

# 2. Copy and fill in your credentials
cp backend/.env.example backend/.env
# Edit backend/.env with your Google OAuth credentials and a random SECRET_KEY

# 3. Start
docker compose up -d
```

Open `http://localhost` in your browser.

### Raspberry Pi (bare metal)

Use the Pi image builder to flash a ready-to-run SD card:

```bash
cd pi
./build-image.sh
# Flash pi/output/family-dashboard-v2.img to your SD card
```

On first boot the Pi creates a `Dashboard-Setup` WiFi hotspot. Connect to it and visit `http://10.42.0.1` to enter your WiFi credentials and city.

## Google OAuth setup

1. Go to [console.cloud.google.com](https://console.cloud.google.com) → APIs & Services → Credentials
2. Create an OAuth 2.0 Client ID (Web application)
3. Add your dashboard URL as an **Authorized JavaScript origin** (e.g. `http://192.168.1.x` or `http://localhost`)
4. Copy the Client ID and Secret into `backend/.env`

## Development

```bash
# Backend
cd backend && python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8001

# Frontend
cd frontend && npm install && npm run dev
```

## Stack

- **Backend:** FastAPI + SQLite + Google Calendar API
- **Frontend:** React 18 + Vite + MUI
- **Display:** Python + Pygame (Pi only)
- **Proxy:** nginx
