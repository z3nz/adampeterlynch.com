# adampeterlynch.com

Personal site (currently a resume): plain static HTML/CSS/JS in `public/`, no build step, served by Cloudflare Pages. See README.md.

## Commands

- preview: `npx wrangler@4.83.0 pages dev public --ip 127.0.0.1 --port $PORT`
- previewReady: `Ready on`

## Conventions

- No build tooling or frameworks unless the task calls for them; keep pages fast and accessible.
- There's no test suite, so Paloma's test gate is skipped here.

## Notes for agents

- Paloma runs `install`, `test` and `lint` from a clean checkout in a Linux container (Node 24 with corepack, Python 3 with uv) before a PR is marked ready. Keep them passing there.
- Don't commit secrets or `.env` files. Don't deploy; deployment stays manual.
