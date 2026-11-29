<div align="center">

<h1>⚡ AniThink — Киберпанк Аниме-Платформа</h1>

<p>
  <strong>Футуристическая full-stack платформа для просмотра, поиска и совместного просмотра аниме (Watch Party) на базе Next.js 14, Supabase Realtime, HLS.js, Live2D и Gemini AI.</strong>
</p>

<p>
  <a href="./README.md">English</a> &nbsp;·&nbsp; <strong>Русский</strong>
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
  <img src="./docs/screenshots/top-ranked.png" alt="AniThink Топ-10 Превью" width="100%" />
</a>

</div>

---

## ✨ О проекте

**AniThink** — современное веб-приложение в неоновой киберпанк-эстетике для поиска, отслеживания и просмотра аниме в одиночку или синхронно с друзьями. Динамическая система акцентов в стиле **Material You**, плавные анимации **Framer Motion** и встроенный **Live2D AI-маскот** превращают обычный каталог в полноценную социальную стриминг-платформу.

🔗 **Рабочий сайт:** [https://anithink.vercel.app/](https://anithink.vercel.app/)

---

## 🚀 Ключевые возможности

### 🎬 Стриминг и Watch Party в реальном времени
- **Мультиисточниковый плеер** — кастомный плеер на **ArtPlayer + HLS.js** с интеграцией **AniLibria API** и быстрым переключением на **Kodik** прямо на странице тайтла.
- **Совместный просмотр (`/watch/[id]`)** — комнаты с общими ссылками на **Supabase Realtime** (Presence & Broadcast): синхронизация `play`, `pause`, `seek`, переключения серий, права управления для зрителей и встроенный чат комнаты.

### 🤖 Интерактивный Live2D AI-маскот
- **Синко (Thinko)** — анимированный Live2D-персонаж на базе **PixiJS** и `pixi-live2d-display`.
- **Чат на Gemini AI (`/api/mascot/chat`)** — персональные рекомендации и обсуждение аниме через **Google Gemini API** с автоматическим fallback-режимом при отсутствии ключа или таймауте.

### 🎨 Динамические темы (Material You) и адаптивный UI
- **Мгновенная смена акцента** — архитектура на CSS-переменных (`[data-theme]`): 4 киберпанк-пресета (**Neon**, **Ice**, **Vapor**, **Blood**) + **собственный выбор HEX-цвета** с сохранением в `localStorage`.
- **Адаптивный интерфейс** — хедер с глобальным поиском (`Ctrl+K`), выдвижной анимированный правый сайдбар (`76px → 264px`) на десктопе и удобная нижняя панель навигации + drawer на мобильных устройствах.

### 🔍 Каталог и интеграция с Shikimori
- **Серверные запросы с ISR** — **Главная**, **Топ 10**, **Каталог с фильтрами**, **Онгоинги**, **Жанры** и **Новости аниме** с комментариями.
- **Страница тайтла (`/anime/[id]`)** — подробная мета-информация, парсинг описаний Shikimori со ссылками на персонажей, статистика, личные оценки и отзывы сообщества.

### 👥 Социальные функции, облачная синхронизация и фидбек
- **Авторизация и профили** — **Supabase Auth** (Email + Google OAuth), онбординг, публичные профили (`/user/[tag]`) и настройки приватности.
- **Списки и синхронизация** — сохранённое, история просмотров и пользовательские плейлисты работают локально в `localStorage` и автоматически синхронизируются с PostgreSQL после входа.
- **Друзья, личный чат и уведомления** — система друзей (`/friends`), личные сообщения (`/chat`) и центр уведомлений (`/notifications`).
- **Обратная связь в Telegram** — плавающая кнопка фидбека, отправляющая сообщения пользователей напрямую в Telegram через Bot API.

---

## 📸 Скриншоты

<table>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/catalog.png" alt="Каталог аниме с фильтрами" />
      <p align="center"><strong>Каталог и фильтры</strong> — сортировка, типы и сетка тайтлов</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/anime-detail.png" alt="Страница аниме" />
      <p align="center"><strong>Страница тайтла</strong> — описание, рейтинг, жанры и Watch Party</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/player.png" alt="Встроенный HLS-плеер" />
      <p align="center"><strong>Кастомный HLS-плеер</strong> — выбор AniLibria/Kodik и статус просмотра</p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/theme-vapor.jpg" alt="Тема Vapor и раскрытый сайдбар" />
      <p align="center"><strong>Динамические темы</strong> — пресет Vapor, списки профиля и раскрытый сайдбар</p>
    </td>
  </tr>
</table>

---

## 🛠️ Технологический стек

| Слой | Технологии |
| :--- | :--- |
| **Фреймворк** | Next.js 14 (App Router, ISR, Route Handlers), React 18, TypeScript 5 |
| **Стили и анимации** | Tailwind CSS, CSS-переменные (`[data-theme]`), Framer Motion, Lucide Icons |
| **Видео и графика** | ArtPlayer, HLS.js, PixiJS v6, `pixi-live2d-display` |
| **Бэкенд и Realtime** | Supabase (PostgreSQL, Auth, Realtime Presence & Broadcast, SQL-миграции) |
| **Внешние API** | Shikimori API, AniLibria API, Google Gemini API, Telegram Bot API |
| **Хостинг** | Vercel |

---

## 🎨 Система тем

Тема применяется через атрибут `[data-theme]` на `<html>` и сохраняется в `localStorage` (`animex-accent`), мгновенно обновляя токены Tailwind `rgb(var(--accent))`:

| Тема | Атрибут | Цвет |
| :--- | :--- | :--- |
| 🟢 **Neon** *(по умолчанию)* | `data-theme="green"` | `#c7ff00` |
| 🔵 **Ice** | `data-theme="blue"` | `#00e5ff` |
| 🟣 **Vapor** | `data-theme="violet"` | `#b000ff` |
| 🔴 **Blood** | `data-theme="red"` | `#ff2a2a` |
| 🌈 **Custom** | `data-theme="custom"` | Любой HEX-цвет |

---

## 📁 Структура проекта

```text
AniThink/
├── docs/screenshots/          # Скриншоты для README
├── supabase/migrations/       # SQL-миграции (профили, друзья, отзывы, плейлисты)
└── src/
    ├── app/
    │   ├── page.tsx           # Главная (hero + секции Shikimori)
    │   ├── catalog/           # Каталог с фильтрацией
    │   ├── top/               # Подиум Топ-10
    │   ├── ongoing/           # Текущие онгоинги
    │   ├── genres/            # Навигация по жанрам
    │   ├── news/              # Новости и комментарии
    │   ├── anime/[id]/        # Страница тайтла, плеер и отзывы
    │   ├── watch/[id]/        # Комната совместного просмотра (Watch Party)
    │   ├── profile/ & user/   # Личный и публичный профили
    │   ├── friends/ & chat/   # Друзья и личные сообщения
    │   ├── saved/ & playlists/# Сохранёнки, история и плейлисты
    │   ├── settings/          # Настройки аккаунта, тем и приватности
    │   ├── auth/              # OAuth callback и онбординг
    │   └── api/               # API-роуты (anilibria, search, catalog, mascot/chat, feedback)
    ├── components/
    │   ├── CustomPlayer.tsx   # Обёртка ArtPlayer + HLS.js
    │   ├── Mascot.tsx         # Live2D-маскот на PixiJS
    │   ├── anime/             # Карточки, секции, статистика, диалоги плейлистов
    │   ├── auth/              # Глобальная модалка авторизации
    │   ├── layout/            # Хедер, поиск, правый сайдбар, мобильная навигация
    │   ├── player/            # Интеграция плеера Kodik/Kinobox
    │   └── providers/         # ThemeProvider и ToastProvider
    ├── hooks/
    │   └── useWatchRoom.ts    # Хук комнаты Watch Party (Supabase Realtime)
    └── lib/
        ├── api/shikimori.ts   # Клиент Shikimori API (с обязательным User-Agent)
        ├── supabase.ts        # Инициализация клиента Supabase
        └── syncLocalPlaylists.ts # Синхронизация локальных списков с облаком
```

---

## ⚙️ Быстрый старт

### Требования
- **Node.js** 18+ и **npm**
- Проект **Supabase** *(опционально для базового просмотра; необходим для Auth, Watch Party, соцфункций и синхронизации)*

### 1. Клонирование и установка

```bash
git clone https://github.com/Sqwer2017/anithink.git
cd anithink
npm install
```

### 2. Переменные окружения

Создайте файл `.env.local` в корне проекта:

```env
# Supabase (авторизация, БД, Realtime Watch Party)
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Google OAuth (опционально)
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your_google_client_id

# Чат с AI-маскотом на Gemini (опционально — без ключа работают локальные реплики)
GEMINI_API_KEY=your_gemini_api_key

# Бот обратной связи в Telegram (опционально)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id
```

### 3. Миграции базы данных *(опционально)*

Выполните SQL-скрипты из папки `supabase/migrations/` в SQL Editor вашего проекта Supabase.

### 4. Запуск в режиме разработки

```bash
npm run dev
```

Откройте [http://localhost:3000](http://localhost:3000) в браузере.

---

<div align="center">
  <p>Сделано с ⚡ автором <a href="https://github.com/Sqwer2017">Sqwer2017</a></p>
  <p>
    <a href="https://anithink.vercel.app/">Живой сайт</a> &nbsp;•&nbsp;
    <a href="https://github.com/Sqwer2017/anithink/issues">Сообщить о баге</a> &nbsp;•&nbsp;
    <a href="./README.md">Read in English</a>
  </p>
</div>
