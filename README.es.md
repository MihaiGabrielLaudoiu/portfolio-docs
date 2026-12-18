# Portfolio — Sitio Web Personal Portfolio (Documentación)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Astro](https://img.shields.io/badge/Astro-7.0-FF5D01.svg)](https://astro.build)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6.svg)](https://typescriptlang.org)
[![Three.js](https://img.shields.io/badge/Three.js-r185-000000.svg)](https://threejs.org)
[![nginx](https://img.shields.io/badge/nginx-alpine-009639.svg)](https://nginx.org)

**Solo documentación** — este repositorio contiene docs, diagramas de arquitectura, y configs de despliegue sanitizadas para el servicio Portfolio que corre en el servidor home lab. La aplicación real es un sitio estático Astro + Three.js construido con Docker multi-stage.

---

## 🎯 Qué es Portfolio

**Portfolio** es un **sitio web portfolio personal auto-hospedado** (Astro 7 + Three.js + TypeScript) servido via nginx en el puerto 3081 (solo localhost). Muestra:

- **Fondo 3D interactivo** — Sistema de partículas Three.js con interacción de ratón
- **Showcase de proyectos** — Proyectos destacados con descripciones y enlaces
- **Habilidades y stack tecnológico** — Badges visuales de tecnologías
- **Sección de contacto** — Enlaces a GitHub, email, LinkedIn
- **Diseño responsivo** — Mobile-first, soporte modo oscuro
- **Generación estática** — Pre-renderizado en build time, servido por nginx

> ⚠️ **Este repo es solo documentación.** El servicio real corre como contenedor Docker (multi-stage: Node 22 builder → nginx alpine) en el servidor home lab. El código fuente del portfolio está en `~/docker/portfolio/` en el servidor.

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    subgraph Browser["🌐 Navegador"]
        UI["Portfolio Website\nPuerto 3081 (nginx)\nsolo localhost"]
    end

    subgraph Build["🔨 Build Stage (Node 22)"]
        NPM["npm ci\nInstalar deps"]
        ASTRO_BUILD["astro build\nGeneración sitio estático\n→ /app/dist"]
    end

    subgraph Runtime["🚀 Runtime Stage (nginx:alpine)"]
        NGINX["nginx:alpine\nPuerto 80\nSirve /usr/share/nginx/html"]
        STATIC["Assets estáticos:\nHTML, CSS, JS, WASM\nBundle Three.js"]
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

**Flujo de datos:**
1. **Build**: `docker compose build` → Node 22 instala deps → `astro build` genera sitio estático en `/app/dist`
2. **Runtime**: nginx:alpine copia `/app/dist` → `/usr/share/nginx/html` + `nginx.conf` custom
3. **Serve**: nginx escucha en puerto 80 → mapeado a puerto 3081 del host (127.0.0.1 solo)
4. **Acceso**: Navegador → `http://192.0.2.10:3081` → nginx sirve archivos estáticos
5. **Three.js**: Carga módulo WASM para gráficos 3D, partículas interactivas responden al ratón

---

## 📦 Stack Tecnológico

| Capa | Tecnología | Propósito |
|------|------------|-----------|
| **Framework** | Astro 7.0 | Generador sitio estático, arquitectura islands |
| **Lenguaje** | TypeScript 5.0 | Componentes type-safe |
| **Gráficos 3D** | Three.js r185 | Sistema partículas WebGL, shaders |
| **Fuentes** | @fontsource (Anton, JetBrains Mono, Space Grotesk) | Fuentes web self-hosted |
| **Build** | Node 22 Alpine | Build Docker multi-stage |
| **Runtime** | nginx:alpine | Servidor archivos estáticos, SPA fallback |
| **Contenedor** | Docker Compose | Orquestación build + run |
| **Puerto** | 3081 (localhost) | `127.0.0.1:3081→80` |
| **Licencia (esta docs)** | **AGPL-3.0** | Copyleft para uso en red |

---

## 🚀 Despliegue (sanitizado)

### docker-compose.example.yml

```yaml
# Portfolio - Astro + Three.js sitio estático
# docker compose up -d --build
# Acceder en http://localhost:3081 (o SERVER_IP:3081 si puerto expuesto)

services:
  portfolio:
    build:
      context: .
      dockerfile: Dockerfile
    image: portfolio-gta6
    container_name: portfolio
    restart: unless-stopped
    ports:
      - "127.0.0.1:3081:80"  # solo localhost
    # No variables de entorno necesarias para sitio estático
    # No volúmenes necesarios (archivos estáticos horneados en imagen)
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

    # SPA fallback para client-side routing (si existe)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cacheo assets estáticos
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|wasm)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Compresión Gzip
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml application/json application/wasm;

    # Headers de seguridad
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
    add_header Referrer-Policy "strict-origin-when-cross-origin";
}
```

### package.json (referencia)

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

### Desplegar en Home Lab

```bash
# 1. Clonar y build
git clone https://github.com/MihaiGabrielLaudoiu/portfolio-docs.git
cd portfolio-docs
# Nota: Este repo de docs NO incluye el código fuente Astro.
# Necesitas el source de ~/docker/portfolio/ en el servidor.

# 2. Build y lanzar (requiere código fuente)
# docker compose up -d --build

# 3. Acceder en http://localhost:3081 (o via SSH tunnel)
```

> **Nota:** El código fuente Astro real (`src/`, `public/`, `astro.config.mjs`, etc.) no está incluido en este repo de documentación. Reside en el servidor en `~/docker/portfolio/`.

---

## 🖼 Capturas (desde servidor en producción)

| Portfolio — Fondo 3D Interactivo |
|:--------------------------------:|
| ![Portfolio Dashboard](docs/screenshots/portfolio-dashboard.png) |

> Capturada a 1440×900 desde servidor real (puerto 3081, via red Docker). Ver `docs/screenshots/` para PNG a tamaño completo.

---

## 🔒 Notas de Seguridad

- **Solo localhost** — Puerto mapeado a `127.0.0.1:3081`, no expuesto a LAN
- **Sin secretos** — Sitio estático, sin variables de entorno, sin base de datos
- **Filesystem solo-lectura** — nginx sirve archivos estáticos pre-build
- **Headers de seguridad** — X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- **Compresión Gzip** — Habilitada para assets de texto
- **Cache estático** — 1 año cache para assets inmutables (JS, CSS, fuentes, WASM)
- **AGPL-3.0** — esta documentación

---

## 📁 Estructura del Repositorio

```
portfolio-docs/
├── docker-compose.example.yml    # Compose sanitizado
├── Dockerfile                    # Build multi-stage (referencia)
├── nginx.conf                    # Config nginx (referencia)
├── package.json                  # Dependencias (referencia)
├── docs/
│   └── screenshots/
│       └── portfolio-dashboard.png
├── LICENSE                       # AGPL-3.0
├── README.md                     # Este archivo (EN)
└── README.es.md                  # Versión en español
```

---

## 📄 Licencia

**GNU Affero General Public License v3.0 (AGPL-3.0)** — para esta documentación.

Ver [LICENSE](LICENSE) para texto completo.

---

## 👤 Contacto

Mihai Gabriel Laudoiu — github.com/MihaiGabrielLaudoiu

---

## 📅 Origen y Configuración en Este PC

- **Servidor:** 192.0.2.10 (home lab Ubuntu 24.04)
- **Puerto:** 3081 (mapeado desde puerto 80 del contenedor, solo localhost: `127.0.0.1:3081`)
- **Código fuente:** `~/docker/portfolio/` (Astro 7 + Three.js + TypeScript)
- **Build:** Multi-stage Docker (Node 22 Alpine → nginx Alpine)
- **Proxy reverso:** Ninguno (acceso directo a puerto via SSH tunnel o red local)
- **Inicio:** Junio 2026 (desplegado via docker-compose en `~/docker/portfolio/`)
- **Acceso:** `http://192.0.2.10:3081` (desde LAN) o SSH tunnel a localhost:3081

**Propósito en este servidor:** Sitio web portfolio personal mostrando proyectos, habilidades, y fondo 3D interactivo — auto-hospedado, estático, rápido.

---

## Selector

[English](README.md) | [Español](README.es.md)
