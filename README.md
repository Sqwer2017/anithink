<div align="center">

<h1>⚡ AniThink — Cyberpunk Anime Platform</h1>

<p>
  <strong>A full-stack futuristic anime streaming, discovery, and social Watch Party platform built with Next.js 14, Supabase Realtime, HLS.js, Live2D, and Gemini AI.</strong>
</p>

<p>
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a>
</p>

<p>
  <a href="https://anithink.vercel.app/">
    <img src="https://img.shields.io/badge/LIVE_DEMO-anithink.vercel.app-c7ff00?style=for-the-badge&logo=vercel&logoColor=000000" alt="Live Demo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js 14" />
  <img src="https://img.shields.io/badge/TypeScript-5.5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Supabase-Auth_%26_Realtime-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Framer_Motion-11-FF0055?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Gemini_AI-Live2D_Mascot-4285F4?style=flat-square&logo=google-gemini&logoColor=white" alt="Gemini AI" />
</p>

<br />

<a href="https://anithink.vercel.app/">
  <img src="./docs/screenshots/top-ranked.png" alt="AniThink Top 10 Podium Preview" width="100%" />
</a>

</div>

---

## ✨ Overview

**AniThink** is a modern, cyberpunk-inspired web application for discovering, tracking, and watching anime solo or synchronized with friends. Designed with a **Material You–style dynamic accent engine**, fluid **Framer Motion** micro-interactions, and an embedded **Live2D AI companion**, it bridges the gap between a sleek media catalog and a realtime social watch platform.

> *Note: The live UI and media metadata are currently in Russian (powered by Shikimori & AniLibria).*

🔗 **Live Deployment:** [https://anithink.vercel.app/](https://anithink.vercel.app/)

---

## 🚀 Key Features

### 🎬 Streaming & Realtime Watch Party
- **Multi-Source Video Player** — Custom **ArtPlayer** + **HLS.js** streaming integration powered by the **AniLibria API**, alongside **Kodik** player switching right on each title's page.
- **Synchronized Watch Rooms (`/watch/[id]`)** — Create shareable rooms powered by **Supabase Realtime** (Presence & Broadcast) to synchronize `play`, `pause`, `seek`, and episode switching across all viewers, complete with live room chat and host control permissions.

### 🤖 Interactive Live2D AI Mascot
- **Thinko (Синко)** — An animated Live2D character rendered with **PixiJS** & `pixi-live2d-display` in the corner of the interface.
- **Gemini AI Backend (`/api/mascot/chat`)** — Conversational anime recommendations and chat powered by Google's **Gemini API** with resilient offline/timeout fallback responses.

### 🎨 Dynamic Material You Theming & Adaptive UI
- **Instant Accent Switching** — CSS variable–driven `[data-theme]` architecture supporting 4 cyberpunk presets (**Neon**, **Ice**, **Vapor**, **Blood**) plus a **Custom Hex Color Picker**, persisted in `localStorage`.
- **Responsive Multi-Layout Shell** — Top navigation bar with `Ctrl+K` global search, expandable animated right profile sidebar (`76px → 264px`) on desktop, and a native-feeling bottom navigation bar + slide-out drawer on mobile.

### 🔍 Rich Discovery & Shikimori Integration
- **Full Catalog Ecosystem** — Server-side **Shikimori API** integration with ISR caching powering the **Home**, **Top 10 Podium**, **Filterable Catalog**, **Ongoing**, **Genres**, and **Anime News** sections.
- **Detailed Title Pages (`/anime/[id]`)** — Full metadata, parsed Shikimori descriptions with character links, episode counts, personal ratings, status tracking, and community comments/reviews.

### 👥 Social Graph, Sync & Feedback
- **Auth & Profiles** — **Supabase Auth** (Email & Google OAuth) with guided onboarding, public user profiles (`/user/[tag]`), avatars, and privacy settings.
- **Lists & Cloud Sync** — Saved watchlists, custom playlists, and watch history that work offline in `localStorage` and seamlessly sync to PostgreSQL upon sign-in.
- **Friends, Direct Chat & Notifications** — Built-in friend requests, direct messaging (`/chat`), and activity notifications (`/notifications`).
- **Telegram Feedback Pipeline** — Floating feedback FAB forwarding bug reports and feature requests straight to a Telegram chat via Bot API.

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/catalog.png" alt="Filterable Anime Catalog" />
      <p align="center"><strong>Catalog & Filtering</strong> — Filter by type, sort order, and page size</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/anime-detail.png" alt="Anime Detail Page" />
      <p align="center"><strong>Title Details</strong> — Metadata, synopsis, ratings, and Watch Party CTA</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/player.png" alt="Custom HLS Player & Watchlist" />
      <p align="center"><strong>Custom HLS Player</strong> — AniLibria/Kodik switcher & watchlist controls</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/theme-vapor.jpg" alt="Vapor Theme & Expanded Sidebar" />
      <p align="center"><strong>Dynamic Theming</strong> — Vapor accent preset, profile lists & expanded sidebar</p>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 14 (App Router, ISR, Route Handlers), React 18, TypeScript 5 |
| **Styling & Motion** | Tailwind CSS, CSS Custom Properties (`[data-theme]`), Framer Motion, Lucide Icons |
| **Media & Graphics** | ArtPlayer, HLS.js, PixiJS v6, `pixi-live2d-display` |
| **Backend & Realtime** | Supabase (PostgreSQL, Auth, Realtime Presence & Broadcast, SQL Migrations) |
| **External APIs** | Shikimori API, AniLibria API, Google Gemini API, Telegram Bot API |
| **Deployment** | Vercel |

---

## 🎨 Accent Theme System

Themes are controlled via `[data-theme]` on `<html>` and stored under `animex-accent` in `localStorage`, updating Tailwind's `rgb(var(--accent))` tokens in real time:

| Preset | Attribute | Hex |
| :--- | :--- | :--- |
| 🟢 **Neon** *(default)* | `data-theme="green"` | `#c7ff00` |
| 🔵 **Ice** | `data-theme="blue"` | `#00e5ff` |
| 🟣 **Vapor** | `data-theme="violet"` | `#b000ff` |
| 🔴 **Blood** | `data-theme="red"` | `#ff2a2a` |
| 🌈 **Custom** | `data-theme="custom"` | Any user-selected hex |

---

## 📁 Project Structure

```text
AniThink/
├── docs/screenshots/          # README portfolio screenshots
├── supabase/migrations/       # PostgreSQL schemas (profiles, friends, reviews, playlists)
└── src/
    ├── app/
    │   ├── page.tsx           # Homepage (hero + Shikimori sections)
    │   ├── catalog/           # Filterable anime catalog
    │   ├── top/               # Top 10 ranked podium
    │   ├── ongoing/           # Currently airing anime
    │   ├── genres/            # Browse by genre
    │   ├── news/              # Anime news feed & article comments
    │   ├── anime/[id]/        # Title details, embedded player & reviews
    │   ├── watch/[id]/        # Synchronized Watch Party room
    │   ├── profile/ & user/   # Personal & public user profiles
    │   ├── friends/ & chat/   # Social graph & direct messaging
    │   ├── saved/ & playlists/# Watchlists, history & custom playlists
    │   ├── settings/          # Account, theme & privacy preferences
    │   ├── auth/              # OAuth callback & onboarding flow
    │   └── api/               # Route handlers (anilibria, search, catalog, mascot/chat, feedback)
    ├── components/
    │   ├── CustomPlayer.tsx   # ArtPlayer + HLS.js wrapper
    │   ├── Mascot.tsx         # Live2D PixiJS companion
    │   ├── anime/             # Cards, sections, stats, playlist dialogs
    │   ├── auth/              # Global auth modal
    │   ├── layout/            # Header, search bar, right sidebar, mobile nav
    │   ├── player/            # Kinobox/Kodik player integration
    │   └── providers/         # ThemeProvider & ToastProvider
    ├── hooks/
    │   └── useWatchRoom.ts    # Supabase Realtime Watch Party hook
    └── lib/
        ├── api/shikimori.ts   # Shikimori API client with required User-Agent
        ├── supabase.ts        # Supabase client setup
        └── syncLocalPlaylists.ts # Offline-to-cloud list synchronization
```

---

## ⚙️ Getting Started

### Prerequisites
- **Node.js** 18+ and **npm**
- A **Supabase** project *(optional for basic browsing, required for Auth, Watch Party, Social & Cloud Sync)*

### 1. Clone & Install

```bash
git clone https://github.com/Sqwer2017/anithink.git
cd anithink
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the project root:

```env
# Supabase (Auth, Database, Realtime Watch Party)
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Google OAuth (optional)
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your_google_client_id

# Gemini AI Mascot Chat (optional — falls back to preset replies if omitted)
GEMINI_API_KEY=your_gemini_api_key

# Telegram Feedback Bot (optional)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id
```

### 3. Apply Database Migrations *(Optional)*

Run the SQL migration scripts in `supabase/migrations/` inside your Supabase SQL Editor to enable profiles, friends, reviews, watchlists, and playlists.

### 4. Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

<div align="center">
  <p>Built with ⚡ by <a href="https://github.com/Sqwer2017">Sqwer2017</a></p>
  <p>
    <a href="https://anithink.vercel.app/">Live Demo</a> &nbsp;•&nbsp;
    <a href="https://github.com/Sqwer2017/anithink/issues">Report a Bug</a> &nbsp;•&nbsp;
    <a href="./README.ru.md">Читать на русском</a>
  </p>
</div>
