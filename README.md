# Karyon AI Labs — Guides

Static English guides site for **guides.karyonailabs.org**.
Each card links to its own Google Doc guide (not Notion).

## Deploy (Cloudflare Workers static assets)
- No build command needed. Deploy command: `npx wrangler deploy`
- Assets directory: `./public` (see `wrangler.toml`)
- Custom domain: `guides.karyonailabs.org` (remove any redirect rule for that hostname first)

## Edit guides
Edit the `guides` array in `public/index.html` (newest first). Each entry is
`{title, date, url}` where `url` is that guide's own Google Doc link.
Add a new entry for every published reel guide so the page does not go stale
(local copy last checked 2026-12-30: 43 guides, newest dated 2026-12-20).
