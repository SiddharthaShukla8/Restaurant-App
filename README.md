# Siddhartha Restaurant — Full-Stack Dining, Booking & AI Voice Concierge Platform

A production-ready, full-stack restaurant web application for **Siddhartha Restaurant** (Connaught Place, New Delhi). It combines a responsive guest website, real-time table availability & reservation management, takeaway ordering, direct WhatsApp confirmation redirects, an AI-powered voice/chat host concierge, and a protected staff kitchen operations board.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
- [Environment Variables](#environment-variables)
- [Getting Started (Run Locally)](#getting-started-run-locally)
- [Deployment](#deployment)

---

## Features

### Guest Experience
- **Interactive Menu & Category Filtering:** Browse dishes with pricing, descriptions, and category filters on the home page and dedicated `/menu` page, with one-click takeaway ordering.
- **Table Reservations with Slot Availability:** Real-time capacity and holiday/hours validation before booking, with indoor/outdoor seating preferences and special requests.
- **Direct WhatsApp Confirmation Redirect:** Every table booking saves to the backend kitchen API and redirects the guest straight to a pre-filled WhatsApp chat (`wa.me/916387493836`) for instant confirmation.
- **Corporate, Private Dining & Gift Credits:** Dedicated inquiry flows for office lunches, private events, and meal credits.
- **Location & Live Kitchen Status:** Live open/closed kitchen indicator, Connaught Place map integration, and daily specials strip.

### AI Voice & Chat Concierge
- **Voice & Text Interface:** Built-in browser Speech Recognition (STT) and Speech Synthesis (TTS) for hands-free booking, plus optional OpenAI Whisper audio transcription.
- **Tool-Using Host Agent:** Checks live table availability, suggests nearby time slots when busy, books/modifies/cancels reservations by phone number, searches the menu, and generates WhatsApp booking links.
- **Dual Mode:** Runs with OpenAI function-calling (`gpt-4o-mini`) when `OPENAI_API_KEY` is configured, or falls back seamlessly to a deterministic local slot-filling concierge (`server/concierge.js`).

### Staff Kitchen Operations Board (`/kitchen`)
- **Password-Protected Dashboard:** Authenticated via `ADMIN_KEY` bearer token (`POST /api/auth/login`).
- **Live Operations Management:** View, confirm, seat, or cancel table reservations, track takeaway orders, and manage event/corporate inquiries in real time.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, Vite 5, React Router v6, Axios, React Hot Toast, React Icons, React Scroll |
| **Backend API** | Node.js, Express 4, CORS, dotenv |
| **Database** | MongoDB + Mongoose 8 (with automatic local JSON file-store fallback at `server/data/store.json`) |
| **AI Concierge** | Python 3, FastAPI, Uvicorn, Pydantic v2, HTTPX, OpenAI Chat Completions & Whisper API (optional), plus Node.js built-in concierge fallback |
| **Browser Speech** | Web Speech API (`SpeechRecognition` / `speechSynthesis`) |
| **Tooling & Deployment** | Concurrently, ESLint 9, Docker Compose (MongoDB), Vercel (`vercel.json` + `/api/index.js`) |

---

## Architecture

```text
Browser (React 18 + Vite :5173)
  ├── /api/*    ──► Express Backend (:5001) ──► MongoDB Atlas / Local MongoDB
  │                                            (falls back to server/data/store.json)
  └── /agent/*  ──► FastAPI Host Agent (:8001) ──► OpenAI GPT-4o-mini + Whisper (optional)
                      │                            or local slot-filling concierge
                      └── calls Express Kitchen API (:5001) for availability & bookings
```

- When a table is booked via the reservation form or the concierge, the reservation is persisted in MongoDB (or the JSON store) and the guest is redirected to `https://wa.me/916387493836?text=...` with the formatted booking summary.

---

## Project Structure

```text
.
├── api/                  # Vercel serverless entrypoint
├── agent/                # Python FastAPI voice/text concierge service
│   ├── app.py            # FastAPI routes (/agent/health, /turn, /reset, /transcribe)
│   ├── host_agent.py     # OpenAI tool-calling & slot-filling host agent
│   ├── knowledge.py      # Restaurant hours, menu search, holidays, specials
│   ├── tools.py          # Availability, booking, modify, cancel, WhatsApp link tools
│   └── requirements.txt
├── server/               # Express backend & kitchen API
│   ├── index.js          # REST endpoints, auth middleware, static serving
│   ├── models.js         # Mongoose schemas (Reservation, Order, Inquiry)
│   ├── availability.js   # Opening hours, holidays, and table slot capacity logic
│   ├── concierge.js      # Built-in Node.js concierge fallback
│   └── fileStore.js      # JSON file-store fallback when MongoDB is unavailable
├── src/                  # React frontend
│   ├── Pages/            # Home, MenuPage, Kitchen (staff board), Success, Notfound
│   ├── components/       # Navbar, HeroSection, Reservation, VoiceConcierge, etc.
│   ├── api.js            # Axios clients for /api and /agent
│   ├── restaurant.js     # Restaurant metadata, hours, WhatsApp helpers
│   └── restApi.json      # Menu items, testimonials, team, and site content
├── docker-compose.yml    # Optional local MongoDB container
├── vercel.json           # Vercel routing configuration
└── vite.config.js        # Vite dev/preview proxy (/api -> :5001, /agent -> :8001)
```

---

## API Reference

### Public & Guest Routes (`/api`)
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Service health check and active storage mode (`mongodb` or `file`) |
| `POST` | `/api/reservations` | Create a new table reservation (checks availability & hours) |
| `POST` | `/api/reservations/availability` | Check available seating slots for a date, time, and party size |
| `GET` | `/api/reservations/lookup` | Look up guest reservations by phone number |
| `PATCH` | `/api/reservations/:id/guest` | Modify party size, time, or cancel an existing guest reservation |
| `POST` | `/api/orders` | Submit a takeaway food order |
| `POST` | `/api/inquiries` | Submit a corporate, private dining, or gift credit inquiry |

### Concierge Agent Routes (`/agent`)
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/agent/health` | Concierge status, LLM availability (`OPENAI_API_KEY`), and kitchen hours |
| `POST` | `/agent/turn` | Send a user message and receive concierge reply + optional `whatsapp_url` |
| `POST` | `/agent/reset` | Reset conversation state for a `session_id` |
| `POST` | `/agent/transcribe` | Transcribe uploaded audio via OpenAI Whisper (`whisper-1`) |

### Staff Kitchen Routes (`/api`, requires `Authorization: Bearer <ADMIN_KEY>`)
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Authenticate staff user with `ADMIN_KEY` |
| `GET` | `/api/reservations` | List all reservations |
| `PATCH` | `/api/reservations/:id` | Update reservation status (`confirmed`, `seated`, `cancelled`, etc.) |
| `GET` | `/api/orders` | List all takeaway orders |
| `PATCH` | `/api/orders/:id` | Update order status |
| `GET` | `/api/inquiries` | List all inquiries |
| `PATCH` | `/api/inquiries/:id` | Update inquiry status |

---

## Environment Variables

### `server/.env` (see `server/.env.example`)
| Variable | Default / Example | Description |
| --- | --- | --- |
| `PORT` | `5001` | Port for the Express backend |
| `MONGO_URI` | `mongodb://127.0.0.1:27017/siddhartha-restaurant` | MongoDB local or Atlas connection string (optional; falls back to JSON store) |
| `ADMIN_KEY` | `siddhartha-kitchen` | Password for the `/kitchen` staff board |
| `RESTAURANT_WHATSAPP` | `916387493836` | WhatsApp number (with country code, no `+`) used for booking redirects |

### `agent/.env` (see `agent/.env.example`)
| Variable | Default / Example | Description |
| --- | --- | --- |
| `KITCHEN_API` | `http://127.0.0.1:5001` | Base URL of the Express kitchen API |
| `RESTAURANT_WHATSAPP` | `916387493836` | WhatsApp number used by concierge booking tools |
| `OPENAI_API_KEY` | *(optional)* | Enables OpenAI function-calling and Whisper audio transcription |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI chat model used by the host agent |

---

## Getting Started (Run Locally)

### Prerequisites
- **Node.js** v18+ and **npm**
- **Python** 3.10+ (for the FastAPI concierge agent)
- **MongoDB** *(optional — local via Docker or MongoDB Atlas)*

### Installation & Startup

```bash
# 1. Install Node.js dependencies
npm install

# 2. Set up Python virtual environment & install agent dependencies
python3 -m venv agent/.venv
agent/.venv/bin/pip install -r agent/requirements.txt

# 3. Create environment files
cp server/.env.example server/.env
cp agent/.env.example agent/.env

# 4. (Optional) Start local MongoDB via Docker
docker compose up -d

# 5. Start frontend (:5173), Express API (:5001), and FastAPI agent (:8001)
npm run dev
```

### Local URLs
- **Guest Website:** http://localhost:5173
- **Staff Kitchen Board:** http://localhost:5173/kitchen *(password: `ADMIN_KEY` from `server/.env`)*
- **Kitchen API Health:** http://localhost:5001/api/health
- **Concierge API Docs:** http://localhost:8001/docs

---

## Deployment

- **Production Build:** `npm run build` outputs the Vite bundle to `dist/`, which Express serves automatically when `NODE_ENV=production` or on Vercel.
- **Vercel:** Configured via `vercel.json` and `api/index.js` to route `/api/*` and `/agent/*` through the Express serverless function alongside the static React frontend.
