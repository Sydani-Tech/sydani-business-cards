# Sydani Contact Card Frontend

Vue 3 + Vite frontend for Sydani public digital contact cards.

## Local setup

```bash
npm install
cp .env.example .env
npm run dev
```

Open:

```text
http://localhost:5173/c/xt_mA
```

## Environment variables

```text
VITE_FRAPPE_API_BASE=https://erp.sydani.org
VITE_CONTACT_BASE_URL=https://contacts.sydani.org
```

## Build

```bash
npm run build
```

The static output is in `dist/`.

## Coolify

Use a static site / Nixpacks setup:

Build command:

```bash
npm install && npm run build
```

Publish directory:

```text
dist
```

For SPA fallback, make sure all routes fallback to `index.html`, especially `/c/:slug`.
