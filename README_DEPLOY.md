# EVP Energy Whispers — Netlify Deploy Guide (No Errors)

This package is structured to build cleanly on Netlify with Vite + React + TypeScript.
It includes:
- `netlify.toml` → Build command, publish dir, Node 20, SPA redirects
- `/src/main.tsx` → The entry that Rollup/Vite needs (do not rename)
- `/public/audio/bell.wav` → A default chime so the Spirit Bell sounds out-of-the-box

## 1) Upload to GitHub (root — **no extra nesting**)
On GitHub → New repository → **evp-energy-whispers** → **Create**.

Click **Add file → Upload files**, then **drag the *contents* of the folder** (not the folder itself)
so that your repo root looks like this:

```
index.html
netlify.toml
package.json
postcss.config.js
tsconfig.json
vite.config.ts
/public
  /audio
    bell.wav
/src
  App.css
  App.tsx
  index.css
  main.tsx
  /components
  /hooks
  /pages
  /contexts
```

> Common mistake: Uploading a folder inside a folder.
> If your GitHub shows `evp-energy-whispers/evp-energy-whispers/...`, move inner contents up to the ROOT.

## 2) Netlify settings
Netlify → **Add new site → Import from Git** → choose your GitHub repo.

- **Build command**: `npm run build`
- **Publish directory**: `dist`
- **Base directory**: leave blank
- **Environment variable**: add `NODE_VERSION=20` (Settings → Build & deploy → Environment)

Then **Deploy site**.

If you ever change Netlify settings, do **Deploys → Trigger deploy → Clear cache and deploy site**.

## 3) After deploy
Open your site URL → **Start Session** → the Bell will ring randomly.
Use **Test Ring** on the Bell card to hear it instantly.

If you still see `Rollup failed to resolve "/src/main.tsx"`:
- Confirm `src/main.tsx` exists **at the repo root** (not nested).
- Confirm `index.html` contains `<script type="module" src="/src/main.tsx"></script>`
- Confirm Netlify **Base directory** is blank (unless you intentionally put code in a subfolder).

