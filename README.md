# Ulli Haus

Minimalist one-pager for **Ulli Haus** — private, invitation-only dinners in Vienna.

Single static HTML file. No build step. No framework. Drag-drop deploy.

## What's here

```
Ulli-Haus-Site/
├── index.html        # The entire site (HTML + CSS + JS, ~12 KB)
├── README.md         # This file
├── AGENTS.md         # Conventions + brief for AI assistants (Codex, Claude, etc.)
├── LICENSE           # MIT
├── vercel.json       # Zero-config Vercel deploy
├── netlify.toml      # Zero-config Netlify deploy
└── .gitignore
```

## Run locally

Just open `index.html` in any browser. No server needed.

Or with a quick dev server:
```bash
npx serve .
# → http://localhost:3000
```

## Deploy

### Vercel (recommended — fastest)
```bash
npm i -g vercel
vercel deploy --prod
```
Or drag the folder into [vercel.com/new](https://vercel.com/new).

### Netlify
```bash
npm i -g netlify-cli
netlify deploy --prod --dir=.
```
Or drag the folder into [app.netlify.com/drop](https://app.netlify.com/drop).

### Cloudflare Pages
Push to GitHub, connect via [pages.cloudflare.com](https://pages.cloudflare.com), build command empty, output `.`.

### Custom domain
After deploying, add your domain in the host's dashboard (DNS settings → CNAME to the deploy URL, or A records pointed at the provider's IP). Vercel and Netlify both walk through this automatically.

## Customize

All in `index.html`. Search-and-replace targets:

| What | Where |
|---|---|
| Form submissions email | Line 187 — `https://formsubmit.co/ajax/YOUR@EMAIL` |
| Hero wordmark | Line 176 — `<h1 class="wordmark">Ulli&nbsp;Haus</h1>` |
| Eyebrow tagline | Line 173 — `<div class="meta-top">By Invitation Only</div>` |
| CTA button text | Line 180 — `Request a Seat` |
| Footer location | Line 182 — `Vienna · MMXXVI` |
| Brand colors | Lines 23-30 (`:root` CSS vars: `--ink`, `--ivory`, etc.) |
| Fonts | Line 20 (Bodoni Moda + Inter from Google Fonts) |
| RSVP fields | Lines 187-228 |
| Meta tags / OG | Lines 4-16 |

## Backend: FormSubmit.co

The RSVP form posts to [FormSubmit.co](https://formsubmit.co) — zero-signup form forwarder. Replace the email in line 187 with yours. First submission triggers a confirmation email; click the link once and all future submissions land directly in your inbox.

## License

MIT — do whatever you want. Credit appreciated but not required.

---

*Built with help from Claude. Continue iterating with any AI assistant — see `AGENTS.md` for context they'll need.*
