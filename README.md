# Karyon AI Labs — Guides

Static English guides site for **guides.karyonailabs.org**.
Guide content lives in the Notion hub; cards link there.

## Deploy (Cloudflare Workers static assets)
- No build command needed. Deploy command: `npx wrangler deploy`
- Assets directory: `./public` (see `wrangler.toml`)
- Custom domain: `guides.karyonailabs.org` (remove any redirect rule for that hostname first)

## Edit guides
Edit the `series` / `launches` lists in `public/index.html`.
