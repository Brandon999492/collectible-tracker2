# Collectible Tracker (Vercel-ready)

This repository is a full-stack collectible tracker (Pokémon cards, anime, sealed items, graded items) prepared for deployment to Vercel.

Structure:
- `client/` — React app (Create React App)
- `server/` — Express API adapted for Vercel serverless (`server/index.js`)
- `vercel.json` — Vercel configuration (builds + routes)

Quick deploy:
1. Push this repo to GitHub.
2. Create a Vercel account (https://vercel.com) and import the repo.
3. Set Environment Variable: `JWT_SECRET` (any long random string).
4. Deploy — Vercel will build the client and API. The frontend and API will share the same domain; API endpoints are under `/api`.

Note: This demo uses SQLite stored in a temporary location; for production use a managed DB.
