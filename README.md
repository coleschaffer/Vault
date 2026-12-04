# Vault — AI-Powered Video Ad Swipe File & Creative Breakdown Tool

[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS-4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Whisper + Gemini](https://img.shields.io/badge/AI-Whisper%20%2B%20Gemini%202.0-8E75B2?style=flat-square)](https://ai.google.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](#license)

> **Paste any X.com video ad URL → automatically download, transcribe with OpenAI Whisper, and generate a structured shot-by-shot direct-response breakdown with Google Gemini.**

**Vault (Ad Vault)** is a personal advertising swipe file and creative research workspace built for DTC marketers, media buyers, copywriters, and founders. Alongside video ad breakdowns, it includes an **Image Vault** for saving AI-generated creative with reusable prompts and a **Tweet Vault** for curating high-signal threads and hooks.

---

## How the AI Breakdown Pipeline Works

```mermaid
flowchart LR
    URL["Paste X.com Ad URL(s)"] --> FETCH["Fetch Video via FXTwitter API"]
    FETCH --> WHISPER["OpenAI Whisper<br/>Full Audio Transcript"]
    WHISPER --> GEMINI["Google Gemini 2.0 Flash<br/>Hooks, Tactics & Shot Breakdown"]
    GEMINI --> STORE["Store Video & JSON<br/>(Cloudflare R2/D1 or Postgres)"]
    STORE --> UI["Interactive Vault Player<br/>Click Any Shot to Seek"]
```

---

## Features

### Video Ad Vault
- **Batch URL Import:** Paste one or multiple X.com video URLs at once.
- **Automatic Whisper Transcription:** Accurate spoken transcript extracted automatically.
- **Structured AI Ad Breakdown (Gemini 2.0):**
  - Catchy title & product/vertical classification
  - **Hook identification** (both on-screen text overlay & spoken opening hook)
  - **5–8 direct-response tactics** explaining *why* the ad converts
  - Actionable key takeaways & lessons
  - **Timestamped shot-by-shot breakdown** linked to an interactive video player (click any shot to jump directly to that frame)
- **Tag & Vertical Filtering:** Search and slice your swipe file by niche, hook type, or tactic.

### Image Vault & Tweet Vault
- **Image Vault:** Store AI-generated ad concepts paired with their exact prompts, filter by tags, and download assets.
- **Tweet Vault:** Save, tag, search, and organize winning copywriting/marketing tweets by URL.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite 7, Tailwind CSS 4 |
| **Backend** | Node.js / Express (`server.js`) & Cloudflare Workers (`functions/`) |
| **Database** | PostgreSQL (`pg`) or Cloudflare D1 (SQLite) |
| **Media Storage** | Cloudflare R2 |
| **AI Pipeline** | OpenAI Whisper + Google Gemini 2.0 Flash |
| **Media Fetch** | FXTwitter API |

---

## Walkthrough: Local Setup & Deployment

### Prerequisites
- **Node.js 20+**
- **OpenAI API key** (`OPENAI_API_KEY`)
- **Google Gemini API key** (`GEMINI_API_KEY`)
- *(Optional)* Cloudflare account (Workers/Pages/D1/R2) or Railway account (Postgres)

### 1. Clone & install dependencies

```bash
git clone https://github.com/coleschaffer/Vault.git
cd Vault
npm install
cd app && npm install && cd ..
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and add your keys:

```env
OPENAI_API_KEY=your_openai_key
GEMINI_API_KEY=your_gemini_key
```

### 3. Run locally

```bash
# Terminal 1: Start API server (Cloudflare Wrangler or Express)
wrangler dev          # http://localhost:8788
# (or: npm run dev)

# Terminal 2: Start React frontend
cd app && npm run dev # http://localhost:5173
```

### 4. Deploy to Cloudflare (Pages + Workers + D1 + R2)

See [DEPLOY.md](DEPLOY.md) for the full guide, or run:

```bash
wrangler d1 create ad-vault-db
wrangler r2 bucket create ad-vault-storage
wrangler d1 execute ad-vault-db --file=./workers/schema.sql

wrangler secret put OPENAI_API_KEY
wrangler secret put GEMINI_API_KEY

wrangler deploy
cd app && npm run build && wrangler pages deploy dist --project-name=ad-vault
```

*(Also includes `railway.toml`, `nixpacks.toml`, and `Procfile` for one-click Railway deployment with PostgreSQL.)*

---

## Project Structure

```text
Vault/
├── app/                   # React 19 + Vite 7 + Tailwind 4 frontend
│   └── src/
│       ├── components/    # AdCard, AddAdForm, ShotBreakdown, ImageVault, TweetVault
│       ├── hooks/         # Data fetching hooks
│       └── services/      # API client
├── lib/                   # Ad processing pipeline, Whisper transcription & storage utilities
├── DEPLOY.md              # Step-by-step Cloudflare deployment guide
├── railway.toml           # Railway deployment config
└── package.json
```

---

## Database Schema

- **`ads`** — Video ads with metadata, transcripts, and structured Gemini analysis
- **`ad_tactics`** — Extracted direct-response tactics per ad (1-to-many)
- **`ad_shots`** — Timestamped shot-by-shot breakdown per ad (1-to-many)
- **`images`** — Saved AI-generated images paired with reusable prompts
- **`tweets`** — Curated tweet URLs with tags

## License

MIT License
