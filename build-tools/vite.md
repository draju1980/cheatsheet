# Vite

[Back to Build tools](README.md)

A dev server and bundler for web front ends. The output is a folder of static files.

## Commands

| Command | Use |
|---|---|
| `npm create vite@latest my-app -- --template react-ts` | New project |
| `npx vite` | Dev server on port 5173 |
| `npx vite build` | Production build in `dist/` |
| `npx vite build --mode staging` | Build with `.env.staging` |
| `npx vite preview` | Serve `dist/` to check it. **Not a production server** |
| `npx vite --force` | Start with a new dependency cache |
| `npx vite --debug` | Show what it does |

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "preview": "vite preview"
  }
}
```

`tsc --noEmit` is needed, because Vite removes types without checking them.

## Environment variables

| File | Loaded |
|---|---|
| `.env` | Always |
| `.env.local` | Always, not in Git |
| `.env.production` | With `vite build` |
| `.env.staging` | With `--mode staging` |

**Everything that starts with `VITE_` is written into the JavaScript that visitors download.** It is public. Never put a key, password or private address there.

```bash
VITE_API_URL=https://api.example.com       # fine: public anyway
VITE_STRIPE_SECRET=sk_live_...             # wrong: anyone can read it
```

A secret belongs on a server that the browser calls. Do not set `envPrefix: ''`, which exposes all variables. Take care with `define` too.

Check the result before you publish it:

```bash
npx vite build
grep -rnEi 'sk_live|secret|BEGIN .*PRIVATE KEY|AKIA[0-9A-Z]{16}' dist/ | cut -c1-200
gitleaks dir --redact dist/
```

## One build for all environments

`VITE_API_URL` is fixed at build time, so staging and production would need different builds. To promote one build, load the settings when the page starts:

```html
<script src="/config.js"></script>
```

The web server or container writes `config.js` for each environment. The app reads `window.APP_CONFIG`.

## Settings

```ts
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    sourcemap: 'hidden',
    outDir: 'dist',
  },
  server: {
    host: '127.0.0.1',
    allowedHosts: ['dev.example.com'],
    proxy: {
      '/api': 'http://localhost:8080',
    },
  },
});
```

| Setting | Why |
|---|---|
| `sourcemap: 'hidden'` | Makes maps for the error tracker, without a link in the public file. Do not deploy the `.map` files |
| `server.host` | `0.0.0.0` shows the dev server to your whole network |
| `server.allowedHosts` | Protects against DNS rebinding. Do not set it to `true` |
| `server.proxy` | Avoids CORS trouble in development only |

The dev server can read your source files. It has had several file-reading bugs. Keep Vite up to date, and **never put `vite dev` on the internet**.

## In a container

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.29-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
```

```nginx
server {
  listen 8080;
  root /usr/share/nginx/html;

  location /assets/ {
    add_header Cache-Control "public, max-age=31536000, immutable";
  }
  location ~ \.map$ { return 404; }
  location / {
    try_files $uri /index.html;
    add_header Cache-Control "no-cache";
    add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'" always;
    add_header X-Content-Type-Options "nosniff" always;
  }
}
```

Files in `assets/` have a hash in the name, so they can be cached for ever. `index.html` must not be.

## Problem to fix

| Problem | Fix |
|---|---|
| 404 after a page reload | The server must send `index.html` for unknown paths: `try_files` |
| Blank page, assets give 404 | App is in a sub-folder. Set `base: '/app/'` |
| Variable is `undefined` | It must start with `VITE_`, be set at **build** time, and be read as `import.meta.env.VITE_X` |
| `process is not defined` | Node code in the browser. Use `import.meta.env` |
| `Blocked request. This host is not allowed` | Add the name to `server.allowedHosts` |
| Works in `dev`, fails after `build` | Test with `vite build && vite preview` in CI |
| Old page after a deploy | `index.html` is cached. Set `no-cache` |
