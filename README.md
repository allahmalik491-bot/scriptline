# Scriptline — Cloudflare Pages version

Same tool, hosted entirely on Cloudflare Pages (free): frontend + backend
function together, no separate server, no cold-start sleep, global CDN.

## What's different from the Node/Express version

- `functions/api/transcript.js` replaces `server.js`. It's a **Cloudflare
  Pages Function** — same job (fetch the video's caption track and return
  clean JSON), but written with plain `fetch()` instead of Express, because
  Cloudflare Workers don't run a full Node.js runtime.
- `public/index.html` is unchanged — it already calls `/api/transcript`,
  and Pages automatically wires `/api/*` requests to the matching file in
  `functions/api/`.

## Deploy — no CLI needed

1. Push this whole folder to a GitHub repo.
2. Go to the [Cloudflare dashboard](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Pick your repo. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `public`
4. Click **Save and Deploy**. In ~30 seconds you'll get a URL like
   `https://scriptline.pages.dev`.

That's it — the transcript API and the frontend are live on the same
domain, so there's nothing extra to configure.

## Deploy — CLI instead (if you prefer)

```bash
npm install -g wrangler
wrangler pages deploy public --project-name=scriptline
```
(Wrangler auto-detects the `functions/` folder next to `public/`.)

## Using this on WordPress instead of Cloudflare's own domain

Since this already sends `Access-Control-Allow-Origin: *`, you can embed
`public/index.html`'s contents in a WordPress Custom HTML block and just
set, near the top of the `<script>`:

```js
const API_BASE = 'https://scriptline.pages.dev';
```

Everything else works exactly like the WordPress guide already given —
only the backend hosting changed.

## Why Cloudflare over Render for this

| | Render (free tier) | Cloudflare Pages (free tier) |
|---|---|---|
| Cold start after inactivity | ~20-30s | None |
| Global CDN | No (single region) | Yes |
| Cost at free tier | Free, sleeps | Free, no sleep, generous limits |
| Runtime | Full Node.js (Express works as-is) | Workers runtime (needed the rewrite above) |

## Limitation worth knowing

YouTube occasionally tweaks the internal page structure this function
regex-matches against (`captionTracks`). If transcripts suddenly stop
working, that's almost always the cause — check Cloudflare's function
logs for the actual error and adjust the regex in `transcript.js`.
