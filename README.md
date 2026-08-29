# Aslamjon Ibragimov

Frontend / Full Stack Engineer — React, TypeScript, NestJS, PostgreSQL.
Based in Uzbekistan, open to remote.

Most of my work lives in private repositories, so here's what I've actually built.

---

### ELD compliance SaaS — ISM International Group (Dubai, remote) · 2025–2026

Frontend for a platform serving US trucking companies. Its core screen is the
hours-of-service log chart, and no charting library could handle the interaction
the design required — so I wrote a framework-agnostic TypeScript class that
generates the entire chart as SVG: timezone-accurate time-to-coordinate mapping,
connected multi-status segments, per-segment hover with tooltips on both edges
and live duty-hour totals.

The Flutter mobile team adopted it through a WebView after a native
implementation proved impractical. Still running in production.

Also built the admin and superadmin panels, fleet-monitoring dashboards fed by
in-truck IOSiX devices, and a Gemini-powered assistant that explains engine error
codes to dispatchers.

`React` `TypeScript` `MUI` `SVG` `Gemini API`

---

### Xaridor — point-of-sale SaaS · 2024–2026

My own product. CTO and sole engineer: I built it end to end.

Small shops lose sales every time the internet drops, so the desktop app is
offline-first — checkout keeps running with no connection and syncs automatically
once it returns. Behind it, a NestJS/PostgreSQL backend managing a 30,000+
product catalog, and a Linux server I set up and maintained myself.

Reached 8+ paying businesses and 19,000+ transactions a month.

`Electron.js` `React` `NestJS` `PostgreSQL` `Prisma` `Redis` `Linux` `nginx`

---

### ERP / LMS platform — PDP · 2021–2024

Led frontend for a multi-company ERP and LMS used by 130,000+ people across 17
modules, growing from developer to team lead of five engineers.

The part I'm proudest of is a config-driven layer we called the *generic view*: a
page is defined by a backend endpoint plus a view configuration, and saved
templates — column sets, ordering, filters — attach to that page and can be
shared between teams. Adding a new screen became a configuration job rather than
a frontend project. It now powers 100+ pages across five companies.

At its centre is a data grid I built from scratch: row virtualization for
thousands of rows, inline editing with rich field types, drag-and-drop and
pinnable columns, runtime column creation synced to the backend, a composable
filter system, and inline image/audio/PDF handling. Around it, a browser-style
tab shell and the permission layer behind 38+ roles.

`React` `Redux` `TypeScript` `CSS` `SCSS`

---

### Things I built for myself

**[Smart Flashcard](https://card.aslamjon.uz)** · [@smartflashcardbot](https://t.me/smartflashcardbot)
I kept forgetting English words I'd learned, so I wrote a spaced-repetition
scheduler — before I knew such algorithms had a name. It tracks each word by
repetition count rather than calendar date, which removes timezone handling from
the problem entirely. Server-cached pronunciation audio, a curated 4,000+ word
dataset with images and examples, shared decks. Runs as a web app and a Telegram
bot; currently being rebuilt on NestJS and PostgreSQL.

**[Ticket UZ](https://t.me/ticket_uz_bot)** · 1,700+ active users
Train tickets sell out, then quietly reappear when someone cancels or the railway
adds a wagon — and nobody is watching at that moment. This bot watches and tells
you instantly. No marketing behind it; it grew on its own.

---

### Stack

**Frontend** React · TypeScript · Redux · Redux Toolkit · React Query · HTML5 · CSS3 · SCSS · MUI · Ant Design
**Backend** Node.js · NestJS · Express · Prisma · PostgreSQL · MongoDB · Redis · REST · WebSocket
**Desktop** Electron.js (offline-first)
**Infra** Linux · nginx · Docker · Git

---

📫 [aslamjon.ibragimov@gmail.com](mailto:aslamjon.ibragimov@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/aslamjon-ibragimov) ·
[Telegram](https://t.me/Aslamjon_Ibragimov)
