# webbridge-docs

Documentation site for [browser-use-webbridge](https://github.com/PalmPalm7/browser-use-webbridge): operator guide for the LinkedIn Easy Apply automation system plus the distilled learnings from two generations of building it (the heartbeatloop predecessor's 393 commits and the current system's E2E loop).

- `public/` — static site (single page, no build step, no dependencies)
- `server.js` — zero-dependency Node static server (honors `PORT`, serves `/healthz`)

## Run locally

```bash
node server.js   # http://localhost:3000
```

## Deploy

Hosted on Railway. Nixpacks detects the Node app and runs `npm start`; no other configuration needed.
