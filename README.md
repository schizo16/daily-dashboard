<!-- TODO: thêm ảnh screenshot dashboard, rồi xoá dòng này -->
<p align="center">
  <img src="docs/screenshots/cover.png" alt="Atlas — personal daily dashboard" width="820">
</p>

<h1 align="center">Atlas</h1>

<p align="center">A personal daily dashboard: AI and GitHub trending, movie picks, daily games, music, radio and a set of small tools. Built with React, TypeScript and Tailwind v4 in an Apple Vibrancy visual language.</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3176C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind%20v4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/Zustand-2d2d2d" alt="Zustand">
</p>

---

## What it is

One page I open in the morning instead of twelve tabs. Everything I check daily, in one place, with the same visual language throughout.

| Page | Contents |
|---|---|
| **Home** | Clock, weather, search, quick notes, explore tiles |
| **Radar** | GitHub trending, AI models, Hacker News, tech news |
| **Movies** | TMDB trending, watchlist, detail dialog |
| **Games** | Steam deals, gaming news, esports, Wordle, movie quiz |
| **Watchlist** | Saved movies |
| **Media** | YouTube music player, radio browser |
| **Tools** | QR code, password generator, text counter, Base64, JSON formatter, typing test, colour converter |
| **Settings** | Theme, locale, API keys |

## Architecture

**Zustand over Context for shared state.** The dashboard has a lot of independent slices — theme, locale, watchlist, player state — and almost none of them are read by the whole tree. Zustand lets a component subscribe to one slice, so a watchlist change doesn't re-render the music player. With Context, every consumer re-renders on every change; that's the difference between a smooth app and a sluggish one.

**Local-first for user data.** The watchlist, notes and settings live in `localStorage`. No backend, no account, nothing to breach. A personal tool doesn't need a server, and adding one would have meant auth, a database and a deploy pipeline for zero user benefit.

**API keys are user-supplied.** TMDB, Gemini and YouTube keys go in `.env` at build time, and the settings page explains how to get each one. The app ships with no keys, so a clone doesn't burn someone else's quota.

**Design tokens rather than per-component styles.** Vibrancy, spacing and radii are defined once and consumed everywhere, which is what keeps eight very different pages looking like one product.

## Design language

- **Apple Vibrancy** — glassmorphism on `backdrop-filter: blur(40px)`
- **macOS-style sidebar** — collapsible, icon-first
- **3D tilt** — cards respond to cursor position with perspective transforms
- **Motion** — page transitions, staggered entries, spring easing (Framer Motion)
- **Theme** — dark/light, system-aware with manual override
- **i18n** — Vietnamese and English

## Stack

| Layer | Technology |
|---|---|
| Build | Vite |
| Framework | React 18 + TypeScript |
| Styling | Tailwind CSS v4, shadcn/ui, Base UI |
| Animation | Framer Motion, Paper Shaders |
| Routing | React Router v7 |
| State | Zustand |
| Deploy | Cloudflare Pages / Vercel |

## Setup

```bash
git clone https://github.com/schizo16/daily-dashboard.git
cd daily-dashboard
cp .env.example .env      # add your API keys
npm install
npm run dev
```

### API keys

| Key | Service | Used for |
|---|---|---|
| `VITE_TMDB_KEY` | TMDB | Movie data |
| `VITE_GEMINI_KEY` | Google Gemini | AI news rewrite |
| `VITE_YT_KEY` | YouTube Data API | Playlist and video search |
