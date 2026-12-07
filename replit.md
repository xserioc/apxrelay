# Apex Relay

Apex Relay is a browser-style web app with a URL/search home screen, games and app catalogs, tabs, appearance and privacy settings, and a Wisp-backed proxy.

## Run

- `pnpm --filter @workspace/interstellar run dev` — start the web app.
- `pnpm --filter @workspace/interstellar run build` — create the optimized, obfuscated asset bundle.

## Where things live

- `artifacts/interstellar/static/` — original HTML pages, styles, scripts, and media.
- `artifacts/interstellar/src/server.js` — Express routes, static serving, and WebSocket proxy.
- `artifacts/interstellar/src/filtering/` — block-list and hostname-filtering logic.
- `artifacts/interstellar/config.js` — app defaults and optional password gate.

The production build emits randomized asset and page routes into `artifacts/interstellar/dist/`; the server serves that bundle when present and otherwise serves `static/`.

## Deployment and network safety

- The app uses the managed `artifacts/interstellar: web` workflow and port supplied by its artifact configuration.
- The WebSocket proxy path `/wisp` must remain listed in the artifact service paths.
- Proxy access to loopback and private-network IP addresses is disabled to protect the Replit host and internal networks.
