# Portfolio — Personal Portfolio Website (Documentation)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Astro](https://img.shields.io/badge/Astro-7.0-FF5D01.svg)](https://astro.build)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6.svg)](https://typescriptlang.org)
[![Three.js](https://img.shields.io/badge/Three.js-r185-000000.svg)](https://threejs.org)
[![nginx](https://img.shields.io/badge/nginx-alpine-009639.svg)](https://nginx.org)

**Documentation only** — this repository contains docs, architecture diagrams, and sanitized deployment configs for the Portfolio service running on the home lab server. The actual application is an Astro + Three.js static site built with Docker multi-stage.

---

## 🎯 What is Portfolio?

**Portfolio** is a self-hosted **personal portfolio website** (Astro 7 + Three.js + TypeScript) served via nginx at port 3081 (localhost only). It showcases:

- **Interactive 3D background** — Three.js particle system with mouse interaction
- **Project showcase** — Featured projects with descriptions and links
- **Skills & tech stack** — Visual technology badges
- **Contact section** — Links to GitHub, email, LinkedIn
- **Responsive design** — Mobile-first, dark mode support
- **Static generation** — Pre-rendered at build time, served by nginx

> ⚠️ **This repo is documentation only.** The actual service runs as a Docker container (multi-stage: Node 22 builder → nginx alpine) on the home lab server. Source code for the portfolio itself is in `~/docker/portfolio/` on the server.

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Browser["🌐 Browser"]
        UI["Portfolio Website\nPort 3081 (nginx)\nlocalhost only"]
    end

    subgraph Build["🔨 Build Stage (Node 22)"]
        NPM["npm ci\nInstall deps"]
        ASTRO_BUILD["astro build\nStatic site generation\n→ /app/dist"]
    end

    subgraph Runtime["🚀 Runtime Stage (nginx:alpine)"]
        NGINX["nginx:alpine\nPort 80\nServes /usr/share/nginx/html"]
        STATIC["Static assets:\nHTML, CSS, JS, WASM\nThree.js bundle"]
        CONF["nginx.conf\nSPA fallback\nGzip, caching"]
    end

    subgraph Deploy["🐳 Docker Compose"]
        COMPOSE["docker-compose.yml\nBuild + run\nPort mapping: 3081:80"]
    end

    COMPOSE --> NPM
    NPM --> ASTRO_BUILD
    ASTRO_BUILD --> STATIC
    STATIC --> NGINX
    NGINX --> CONF
    NGINX --> UI
```

**Data flow:**
1. **Build**: `docker compose build` → Node 22 installs deps → `astro build` generates static site in `/app/dist`
2. **Runtime**: nginx:alpine copies `/app/dist` → `/usr/share/nginx/html` + custom `nginx.conf`
3. **Serve**: nginx listens on port 80 → mapped to host port 3081 (127.0.0.1 only)
4. **Access**: Browser → `http://192.0.2.10:3081` → nginx serves static files
5. **Three.js**: Loads WASM module for 3D graphics, interactive particles respond to mouse

---

## 📦 Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Framework** | Astro 7.0 | Static site generator, islands architecture |
| **Language** | TypeScript 5.0 | Type-safe components |
| **3D Graphics** | Three.js r185 | WebGL particle system, shaders |
| **Fonts** | @fontsource (Anton, JetBrains Mono, Space Grotesk) | Self-hosted web fonts |
| **Build** | Node 22 Alpine | Multi-stage Docker build |
| **Runtime** | nginx:alpine | Static file server, SPA fallback |
| **Container** | Docker Compose | Build + run orchestration |
| **Port** | 3081 (localhost) | `127.0.0.1:3081→80` |
| **License (this docs)** | **AGPL-3.0** | Copyleft for network use |

---

## 🚀 Deployment (sanitized)

### docker-compose.example.yml

```yaml
# Portfolio - Astro + Three.js static site
# docker compose up -d --build
# Access at http://localhost:3081 (or SERVER_IP:3081 if port exposed)

services:
  portfolio:
    build:
      context: .
      dockerfile: Dockerfile
    image: portfolio-gta6
    container_name: portfolio
    restart: unless-stopped
    ports:
      - "127.0.0.1:3081:80"  # localhost only
    # No environment variables needed for static site
    # No volumes needed (static files baked into image)
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost/ || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

### Dockerfile (multi-stage)

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
```

### nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # SPA fallback for client-side routing (if any)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Static asset caching
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|wasm)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml application/json application/wasm;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
    add_header Referrer-Policy "strict-origin-when-cross-origin";
}
```

### package.json (reference)

```json
{
  "name": "portfolio-gta6",
  "type": "module",
  "version": "0.0.1",
  "engines": { "node": ">=22.12.0" },
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "check": "astro check",
    "astro": "astro"
  },
  "dependencies": {
    "@fontsource/anton": "^5.2.7",
    "@fontsource/jetbrains-mono": "^5.2.8",
    "@fontsource/space-grotesk": "^5.2.10",
    "@types/three": "^0.185.0",
    "astro": "^7.0.3",
    "three": "^0.185.0"
  },
  "devDependencies": {
    "puppeteer-core": "^25.2.1"
  }
}
```

### Deploy on Home Lab

```bash
# 1. Clone & build
git clone https://github.com/MihaiGabrielLaudoiu/portfolio-docs.git
cd portfolio-docs
# Note: This docs repo doesn't include the Astro source code.
# You need the source from ~/docker/portfolio/ on the server.

# 2. Build & launch (requires source code)
# docker compose up -d --build

# 3. Access at http://localhost:3081 (or via SSH tunnel)
```

> **Note:** The actual Astro source code (`src/`, `public/`, `astro.config.mjs`, etc.) is not included in this documentation repo. It resides on the server at `~/docker/portfolio/`.

---

## 🖼 Screenshots (from production server)

| Portfolio — Interactive 3D Background |
|:-------------------------------------:|
| ![Portfolio Dashboard](docs/screenshots/portfolio-dashboard.png) |

> Captured at 1440×900 from live server (port 3081, via Docker network). See `docs/screenshots/` for full-size PNG.

---

## 🔒 Security Notes

- **Localhost only** — Port mapped to `127.0.0.1:3081`, not exposed to LAN
- **No secrets** — Static site, no environment variables, no database
- **Read-only filesystem** — nginx serves pre-built static files
- **Security headers** — X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- **Gzip compression** — Enabled for text assets
- **Static caching** — 1-year cache for immutable assets (JS, CSS, fonts, WASM)
- **AGPL-3.0** — this documentation

---

## 📁 Repository Structure

```
portfolio-docs/
├── docker-compose.example.yml    # Sanitized compose
├── Dockerfile                    # Multi-stage build (reference)
├── nginx.conf                    # nginx configuration (reference)
├── package.json                  # Dependencies (reference)
├── docs/
│   └── screenshots/
│       └── portfolio-dashboard.png
├── LICENSE                       # AGPL-3.0
├── README.md                     # This file (EN)
└── README.es.md                  # Spanish version
```

---

## 📄 License

**GNU Affero General Public License v3.0 (AGPL-3.0)** — for this documentation.

See [LICENSE](LICENSE) for full text.

---

## 👤 Contact

Mihai Gabriel Laudoiu — github.com/MihaiGabrielLaudoiu

---

## 📅 Origin & Configuration on This PC

- **Server:** 192.0.2.10 (home lab Ubuntu 24.04)
- **Port:** 3081 (mapped from container port 80, localhost only: `127.0.0.1:3081`)
- **Source code:** `~/docker/portfolio/` (Astro 7 + Three.js + TypeScript)
- **Build:** Multi-stage Docker (Node 22 Alpine → nginx Alpine)
- **Reverse proxy:** None (direct port access via SSH tunnel or local network)
- **Started:** June 2026 (deployed via docker-compose in `~/docker/portfolio/`)
- **Access:** `http://192.0.2.10:3081` (from LAN) or SSH tunnel to localhost:3081

**Purpose on this server:** Personal portfolio website showcasing projects, skills, and 3D interactive background — self-hosted, static, fast.

---

## Selector

[English](README.md) | [Español](README.es.md)
