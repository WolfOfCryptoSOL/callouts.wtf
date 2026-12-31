# callouts.wtf

Public static website and API documentation for [callouts.wtf](https://callouts.wtf).

## Pages

- `index.html` — Landing page, pricing cards, and live status banner
- `docs.html` — API documentation with multi-language code examples (Python, JavaScript, TypeScript, Go, Rust, CLI)
- `pumpfun-callouts-api.html` — Pump.fun Callouts API overview page
- `terms.html` — Terms of service
- `assets/` & `image/` — Static stylesheets, scripts, icons, and media assets
- `CNAME` — Custom domain binding (`callouts.wtf`)

## Local Preview

This is a static HTML/CSS/JS site with no build step. Preview locally with any static HTTP server:

```bash
python3 -m http.server 8000
```

## Notes

- This repository is **public**. Never commit secrets, credentials, API keys, private operational configs, or internal infrastructure details.
