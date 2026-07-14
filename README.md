# Bird Log — landing site

A single-file, inline-styled static landing page for the **Bird Log** Android app: a cozy field notebook for logging bird sightings, with a species guide, a personal journal, and location/weather notes.

## Structure

- `index.html` — the entire site (all styles inline, no external CSS/JS/CDNs)
- `logo.png` — brand mark (referenced by the nav and footer)
- `package.json` — uses [`serve`](https://www.npmjs.com/package/serve) to host the static file
- `railway.json` — Railway deploy config (NIXPACKS + `npm start`)

## Run locally

```bash
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

The `PORT` env var is respected (Railway sets it automatically in production).
