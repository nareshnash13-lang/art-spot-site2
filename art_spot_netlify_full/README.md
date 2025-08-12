# ART_SPOT — Netlify Deploy (React + Vite + Tailwind)

## Deploy with Netlify + GitHub
1. Push this folder to a new public GitHub repo (name like `art-spot-site`).
2. In Netlify → Add new site → Import from Git → select your repo.
3. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Deploy. Done.
(We set `NODE_VERSION=18` in `netlify.toml` to avoid Node mismatches.)

## Local dev
```bash
npm install
npm run dev
```
Open http://localhost:5173/

## Customize
Edit `src/App.jsx` to change services, products, portfolio, and contact info.
