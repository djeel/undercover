<div align="center">

# undercover

**Chacun reçoit un mot. Quelqu'un ment. Trouve qui.**

La version digitale du jeu de déduction sociale Undercover : direction artistique noir sombre, pensée mobile d'abord, en français et en anglais. En ligne entre amis, ou un seul téléphone qui tourne autour de la table.

![React 19](https://img.shields.io/badge/React-19-000000?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-7C3AED?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Realtime-7C3AED?style=flat-square)
![Capacitor](https://img.shields.io/badge/Capacitor-Android-7C3AED?style=flat-square)

[Pourquoi undercover](#pourquoi-undercover) · [Ce que ça fait](#ce-que-ça-fait) · [Installation](#installation) · [Comment ça marche](#comment-ça-marche) · [Configuration](#configuration) · [Limites connues](#limites-connues)

[English](README.md) · **Français**

</div>

---

## Pourquoi undercover

Le jeu fonctionne parce que personne ne peut rien prouver. En ligne, ça veut dire que le serveur est le seul à savoir : chaque joueur ne voit que son rôle et son mot, et le navigateur ne fait jamais confiance à l'état local.

## Ce que ça fait

- **Multijoueur en ligne** : API de jeu autoritaire FastAPI, vues filtrées par membre.
- **Temps réel privé** : canaux broadcast Supabase Realtime réservés aux membres actifs de la partie (`game:<id>`). Le client recharge en cas d'écart de version, de reconnexion et de retour au premier plan.
- **Pass & play** : mode local sur un seul appareil, mêmes règles qu'en ligne.
- **Rôles** : Civils, Undercovers, Mr. White, Jester et Bodyguard, avec règles de résolution explicites (votes complétés, devinette de Mr. White, protection du bodyguard, égalités).
- **Identité et social** : partie rapide anonyme, ou connexion Google/Discord pour un profil public, des amis et des statistiques persistées.
- **Paires de mots** : corpus EN/FR localisé, choisi par le serveur.
- **Codes de room** : liens d'invitation de six caractères en majuscules, partagés via `?code=<roomCode>`.

## Installation

Prérequis : Node.js et npm, Python 3.11+ et pip, un projet Supabase (Postgres + Auth + Realtime).

```bash
npm install
npm run build --workspace=shared

# Backend (terminal 1)
cd server-py
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env   # remplir DATABASE_URL etc.
uvicorn src.main:app --reload --port 8000

# Frontend (terminal 2)
cd client
npm run dev
```

`./start.sh` démarre les deux services (API sur :8000, Vite sur :5173).

```bash
cd server-py && pytest -q
cd client && npm run test -- --run
npm run build                      # shared + client
cd client && npm run build:mobile  # build Android Capacitor (APK)
```

## Comment ça marche

```
client (React 19, Vite, Astryx, Tailwind, Zustand, i18next)
  > FastAPI (asyncpg, PyJWT, JWT Supabase vérifié contre un JWKS en cache)
  > Supabase Postgres (état autoritaire, version incrémentée à chaque mutation)
  > broadcast Realtime privé {roomCode, version} > les membres rechargent leur vue
```

Les règles du jeu sont des modules purs côté serveur (`server-py/src/game/`), mirroir local dans `client/src/features/local-game/rules.ts`. Un package de contrat TypeScript (`shared/`) est consommé par le client et les vues serveur. La RLS Supabase garde profils, amitiés, memberships et résultats visibles par leurs seuls propriétaires ; l'API écrit via une connexion Postgres service-level. Accent sémantique : `#43544d`.

## Configuration

Seuls les noms de variables vivent dans le repo : voir `server-py/.env.example` et `DEPLOYMENT.md`. Aucun secret n'est versionné.

Déploiement, guide complet dans `DEPLOYMENT.md` (français) : migrations Supabase et redirections OAuth, Render pour l'API (`render.yaml`), Vercel pour le client web, `client/deploy.sh` pour GitHub Pages.

## Limites connues

- Le jeu en ligne exige un projet Supabase configuré de bout en bout (Postgres, Auth, Realtime, redirections OAuth) avant la première partie.
- Le pass & play local mirroir les règles serveur dans le client : un changement de règle doit atterrir aux deux endroits.
