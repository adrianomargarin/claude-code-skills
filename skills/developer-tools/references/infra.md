# Referência: Infraestrutura Docker

## Dockerfile (único, na raiz)

- Usa **UV** para instalar dependências (mais rápido que pip)
- Sem `EXPOSE` — porta declarada no docker-compose
- O `command` do container é definido no docker-compose, não aqui

**Site Django puro:**

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV UV_NO_CACHE=1

WORKDIR /app

RUN apt-get update && apt-get install -y \
    libpq-dev gcc curl \
    && rm -rf /var/lib/apt/lists/*

# Instala UV
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

COPY requirements.txt .
RUN uv pip install --system -r requirements.txt

COPY . .
```

**Site com React** — estágio de build do frontend antes do Python:

```dockerfile
# ── Estágio 1: build do React ──────────────────────────────────────────────
FROM node:20-alpine AS frontend-builder

WORKDIR /frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ .
RUN npm run build

# ── Estágio 2: imagem Python ───────────────────────────────────────────────
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV UV_NO_CACHE=1

WORKDIR /app

RUN apt-get update && apt-get install -y \
    libpq-dev gcc curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

COPY requirements.txt .
RUN uv pip install --system -r requirements.txt

COPY . .

# Copia o build do React para ser servido pelo NGINX
COPY --from=frontend-builder /frontend/dist /app/frontend_dist
```

---

## docker-compose.dev.yml

Sem imagem pré-buildada — usa `build: .` e hot-reload.
Portas expostas apenas para o serviço `web` (acesso local) e `db`/`redis` opcionalmente.

```yaml
version: '3.9'

services:
  web:
    build: .
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/app
    ports:
      - "8000:8000"
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    volumes:
      - postgres_dev_data:/var/lib/postgresql/data
    env_file: .env
    ports:
      - "5432:5432"       # acesso local via psql/DBeaver
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  celery:
    build: .
    command: celery -A {projeto} worker --loglevel=info
    volumes:
      - .:/app
    env_file: .env
    depends_on:
      - web
      - redis

  celery-beat:
    build: .
    command: celery -A {projeto} beat --loglevel=info --scheduler django_celery_beat.schedulers:DatabaseScheduler
    volumes:
      - .:/app
    env_file: .env
    depends_on:
      - celery

volumes:
  postgres_dev_data:
```

---

## docker-compose.yml (produção)

- Usa imagem pré-buildada via `WEB_IMAGE` — nunca `build: .`
- Apenas o NGINX expõe porta ao host (80)
- Volumes mapeados apenas para `static` e `media`
- Todos os serviços na rede interna `proxy`

```yaml
version: '3.9'

networks:
  proxy:
    external: true       # criada pelo deploy.sh se não existir
  internal:
    internal: true       # rede isolada entre os serviços

services:
  web:
    image: ${WEB_IMAGE}
    command: >
      gunicorn {projeto}.wsgi:application
        --bind 0.0.0.0:8000
        --workers 3
        --timeout 120
        --access-logfile -
    volumes:
      - static_volume:/app/staticfiles
      - media_volume:/app/media
    env_file: .env
    networks:
      - internal
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    volumes:
      - postgres_prod_data:/var/lib/postgresql/data
    env_file: .env
    networks:
      - internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    networks:
      - internal
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  celery:
    image: ${WEB_IMAGE}
    command: celery -A {projeto} worker --loglevel=info --concurrency 2
    env_file: .env
    networks:
      - internal
    depends_on:
      - web
      - redis
    restart: unless-stopped

  celery-beat:
    image: ${WEB_IMAGE}
    command: celery -A {projeto} beat --loglevel=info --scheduler django_celery_beat.schedulers:DatabaseScheduler
    env_file: .env
    networks:
      - internal
    depends_on:
      - celery
    restart: unless-stopped

  nginx:
    image: nginx:1.25-alpine
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - static_volume:/app/staticfiles:ro
      - media_volume:/app/media:ro
      # Apenas projetos React — remover se Django puro:
      # - frontend_dist:/app/frontend_dist:ro
    ports:
      - "80:80"
    networks:
      - proxy
      - internal
    depends_on:
      - web
    restart: unless-stopped

volumes:
  postgres_prod_data:
  redis_data:
  static_volume:
  media_volume:
  # frontend_dist:    # apenas para projetos React
```

---

## nginx/nginx.conf — site Django puro

```nginx
upstream django {
    server web:8000;
}

server {
    listen 80;
    server_name _;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    location /static/ {
        alias /app/staticfiles/;
        expires 1y;
        add_header Cache-Control "public, immutable";
        gzip_static on;
    }

    location /media/ {
        alias /app/media/;
        expires 30d;
        add_header Cache-Control "public";
    }

    location / {
        proxy_pass http://django;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    client_max_body_size 10M;
    gzip on;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml image/svg+xml;
    gzip_min_length 1000;
}
```

---

## nginx/nginx.conf — site React + Django

```nginx
upstream django {
    server web:8000;
}

server {
    listen 80;
    server_name _;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    # Build do React
    root /app/frontend_dist;
    index index.html;

    location /static/ {
        alias /app/staticfiles/;
        expires 1y;
        add_header Cache-Control "public, immutable";
        gzip_static on;
    }

    location /media/ {
        alias /app/media/;
        expires 30d;
        add_header Cache-Control "public";
    }

    # ── Rotas Django ────────────────────────────────────────────────────────
    location /admin/ {
        proxy_pass http://django;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    location /painel/ {
        proxy_pass http://django;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    location /api/ {
        proxy_pass http://django;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    location ~* ^/(sitemap\.xml|robots\.txt) {
        proxy_pass http://django;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # ── React SPA fallback ──────────────────────────────────────────────────
    location / {
        try_files $uri $uri/ /index.html;
    }

    client_max_body_size 10M;
    gzip on;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml image/svg+xml;
    gzip_min_length 1000;
}
```

---

## vite.config.js — proxy em desenvolvimento

O proxy aponta para `http://web:8000` (nome do service no docker-compose),
não para `localhost` — funciona dentro e fora do container.

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    host: '0.0.0.0',
    port: 3000,
    proxy: {
      '/api': {
        target: 'http://web:8000',
        changeOrigin: true,
      },
      '/admin': {
        target: 'http://web:8000',
        changeOrigin: true,
      },
      '/painel': {
        target: 'http://web:8000',
        changeOrigin: true,
      },
      '/static': {
        target: 'http://web:8000',
        changeOrigin: true,
      },
      '/media': {
        target: 'http://web:8000',
        changeOrigin: true,
      },
      '/sitemap.xml': {
        target: 'http://web:8000',
        changeOrigin: true,
      },
      '/robots.txt': {
        target: 'http://web:8000',
        changeOrigin: true,
      },
    },
  },
  build: {
    outDir: 'dist',
    emptyOutDir: true,
  },
})
```

---

## deploy.sh

```bash
#!/bin/bash
set -e

IMAGE_TAG="${1:-latest}"
FULL_IMAGE="{projeto}:${IMAGE_TAG}"
PROXY_NETWORK="${PROXY_NETWORK:-proxy}"

echo "==> Garantindo rede proxy: ${PROXY_NETWORK}"
docker network inspect "${PROXY_NETWORK}" > /dev/null 2>&1 \
  || docker network create "${PROXY_NETWORK}"

echo "==> Buildando imagem: ${FULL_IMAGE}"
docker build -t "${FULL_IMAGE}" .

echo "==> Derrubando containers anteriores"
docker compose down

echo "==> Subindo serviços"
WEB_IMAGE="${FULL_IMAGE}" docker compose up -d

echo "==> Aguardando Postgres ficar pronto..."
until docker compose exec db pg_isready -U "${POSTGRES_USER:-postgres}" > /dev/null 2>&1; do
  sleep 1
done

# migrate e collectstatic ficam aqui no deploy.sh — nunca no command do docker-compose
echo "==> Aplicando migrations"
docker compose exec web python manage.py migrate --noinput

echo "==> Coletando arquivos estáticos"
docker compose exec web python manage.py collectstatic --noinput

echo "==> Compilando mensagens de tradução"
docker compose exec web python manage.py compilemessages -l pt_BR || true

echo ""
echo "==> Deploy concluído. NGINX disponível na rede '${PROXY_NETWORK}'."
```

---

## make backup — dump Postgres + upload S3

```makefile
backup:
	@set -e; \
	TIMESTAMP=$$(date +%Y%m%d_%H%M%S); \
	DB=$$(grep POSTGRES_DB .env | cut -d= -f2); \
	USER=$$(grep POSTGRES_USER .env | cut -d= -f2); \
	BUCKET=$$(grep AWS_BACKUP_BUCKET .env | cut -d= -f2); \
	FILENAME="backup_$${TIMESTAMP}.sql.gz"; \
	echo "==> Dump: $$FILENAME"; \
	docker compose exec -T db pg_dump -U $$USER $$DB | gzip > /tmp/$$FILENAME; \
	echo "==> Enviando para s3://$$BUCKET/backups/$$FILENAME"; \
	aws s3 cp /tmp/$$FILENAME s3://$$BUCKET/backups/$$FILENAME; \
	rm /tmp/$$FILENAME; \
	echo "==> Backup concluído."
```
