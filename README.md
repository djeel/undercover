<div align="center">

# undercover

**Everyone gets a word. Someone is lying. Find them.**

The digital version of the social deduction game Undercover: dark noir artwork, mobile-first, in English and French. Play online with friends, or pass one phone around the table.

![React 19](https://img.shields.io/badge/React-19-000000?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-7C3AED?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Realtime-7C3AED?style=flat-square)
![Capacitor](https://img.shields.io/badge/Capacitor-Android-7C3AED?style=flat-square)

[Why undercover](#why-undercover) · [What it does](#what-it-does) · [Install](#install) · [How it works](#how-it-works) · [Configuration](#configuration) · [Known limits](#known-limits)

**English** · [Français](README.fr.md)

</div>

---

## Why undercover

The party game works because nobody can prove anything. Online, that means the server has to be the only one who knows: every player sees only their own role and word, and the browser never trusts local state.

## What it does

- **Online multiplayer**: FastAPI-authoritative game API with member-filtered views.
- **Private realtime updates**: Supabase Realtime broadcast channels scoped to active game members (`game:<id>`). The client refetches on version gaps, reconnect and app foreground.
- **Pass & play**: local mode on a single device, same rules as online.
- **Roles**: Civilians, Undercovers, Mr. White, Jester and Bodyguard, with explicit resolution rules (completed votes, Mr. White guess, bodyguard protection, vote ties).
- **Identity & social**: anonymous quick play, or Google/Discord sign-in for a public profile, friends and persisted statistics.
- **Word pairs**: a localized EN/FR pair corpus, selected by the server.
- **Room codes**: six-character uppercase invite links shared via `?code=<roomCode>`.

## Install

Prerequisites: Node.js and npm, Python 3.11+ and pip, a Supabase project (Postgres + Auth + Realtime).

```bash
npm install
npm run build --workspace=shared

# Backend (terminal 1)
cd server-py
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env   # fill in DATABASE_URL etc.
uvicorn src.main:app --reload --port 8000

# Frontend (terminal 2)
cd client
npm run dev
```

`./start.sh` boots both services (API on :8000, Vite on :5173).

```bash
cd server-py && pytest -q
cd client && npm run test -- --run
npm run build                      # shared + client
cd client && npm run build:mobile  # Capacitor Android build (APK)
```

## How it works

```
client (React 19, Vite, Astryx, Tailwind, Zustand, i18next)
  > FastAPI (asyncpg, PyJWT, Supabase JWT checked against a cached JWKS)
  > Supabase Postgres (authoritative state, version incremented per mutation)
  > private Realtime broadcast {roomCode, version} > members refetch their view
```

Game rules are pure modules on the server (`server-py/src/game/`), mirrored for local play in `client/src/features/local-game/rules.ts`. A TypeScript contract package (`shared/`) is consumed by client and server views. Supabase RLS keeps profiles, friendships, memberships and results visible only to their owners; the API uses a service-level Postgres connection for authoritative writes. Semantic accent: `#43544d`.

## Configuration

Variable names only live in the repo: see `server-py/.env.example` and `DEPLOYMENT.md`. No secrets are versioned.

Deployment, full guide in `DEPLOYMENT.md` (French): Supabase migrations and OAuth redirects, Render for the API (`render.yaml`), Vercel for the web client, `client/deploy.sh` for GitHub Pages.

## Known limits

- Online play needs a Supabase project configured end to end (Postgres, Auth, Realtime, OAuth redirects) before the first game.
- Local pass & play mirrors the server rules in the client: rule changes have to land in both places.
