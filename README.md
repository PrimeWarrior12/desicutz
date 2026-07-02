# Desi Cutz — Website

A single-page marketing site for Desi Cutz (436 Montague Rd, Modbury SA 5092) with a working booking form and a lightweight staff admin panel.

## What's in here

```
index.html            The entire site — markup, styles, and JS in one file
assets/images/         Source photos used on the site (already embedded as base64 inside index.html)
```

`index.html` is fully self-contained — no build step, no external JS files. Open it directly in a browser or drop it on any static host (GitHub Pages, Netlify, Vercel, S3, etc.).

## Features

- Hero, services & pricing (matches the in-store price list), team, reviews, real shop photos, and location/map
- **Booking form** — visitors can request a spot; submissions are saved to persistent storage
- **Staff panel** ("Staff login" in the footer, demo passcode `modbury2026`) — view/complete/delete bookings and update the posted wait time shown on the homepage

## ⚠️ Important: the storage backend is Claude.ai–specific

The booking form and staff panel use `window.storage`, a persistent key/value API that **only exists inside Claude.ai's Artifacts runtime**. It will not work if you open `index.html` on your own web host — the `await window.storage.set(...)` calls will throw, since `window.storage` won't be defined.

To deploy this on your own domain with a real backend, swap the storage calls (search for `window.storage` in the `<script>` at the bottom of `index.html`) for calls to an actual backend. Reasonable options:

- **Firebase / Supabase** — quickest path, minimal backend code, free tier is plenty for a single shop
- **A small custom API** — e.g. a serverless function (Cloudflare Workers, Vercel Functions) backed by a database, if you want full control
- Keep the same shape: `set(key, value)`, `get(key)`, `delete(key)`, `list(prefix)` — the rest of the front-end logic doesn't need to change, just the implementation of those four calls

Everything else (layout, styles, copy, images) is plain HTML/CSS/JS and will run anywhere.

## Editing

- **Prices / services**: edit the `.dc-svc-card` blocks and the `<select id="dc-service">` options in `index.html`
- **Photos**: source files are in `assets/images/`. If you swap one out, re-encode it to base64 (`base64 -w0 file.jpg`) and paste it into the matching `<img src="data:image/jpeg;base64,...">` in `index.html`
- **Staff passcode**: currently a hardcoded string (`PASSCODE`) in the script — fine for a demo, not real security. Replace with proper auth before relying on it for anything sensitive.

## Deploying

Since it's a single static file, any of these work with zero configuration:

- **GitHub Pages**: push this repo, enable Pages, point it at `index.html`
- **Netlify / Vercel**: drag-and-drop the folder, or connect the repo
- Any web server: just serve `index.html`
