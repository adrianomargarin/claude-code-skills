# Referência: Configuração Django

## requirements.txt

> **Regra:** sempre fixar a versão de cada lib. Use `pip show <lib>` ou `pip index versions <lib>` para obter a versão mais recente antes de gerar.

```
Django==5.1.4
django-summernote==0.8.20.0
django-storages==1.14.4
dj-database-url==2.3.0
python-decouple==3.8
psycopg2-binary==2.9.10
gunicorn==23.0.0
django-jazzmin==3.0.1
django-filter==24.3
django-auditlog==3.0.0
Pillow==11.1.0
redis==5.2.1
django-redis==5.4.0
celery==5.4.0
django-celery-beat==2.7.0
django-celery-results==2.5.1
whitenoise==6.9.0
sentry-sdk==2.20.0

# DEBUG
ipython==8.31.0
django-debug-toolbar==4.4.6
django-extensions==3.2.3

# Logging
loguru==0.7.3

# Tests
django-test-without-migrations==0.6
```

## requirements-dev.txt

```
-r requirements.txt

ruff==0.9.4
coverage==7.6.10
django-coverage==1.2.4
model-bakery==1.20.1
```

---

## {projeto}/settings.py — única settings, diferenciada via .env

```python
from pathlib import Path
from decouple import config, Csv
import dj_database_url
import sentry_sdk

BASE_DIR = Path(__file__).resolve().parent.parent

# ── Segurança ──────────────────────────────────────────────────────────────
SECRET_KEY = config('SECRET_KEY')
DEBUG = config('DEBUG', default=False, cast=bool)
ALLOWED_HOSTS = config('ALLOWED_HOSTS', default='localhost,127.0.0.1', cast=Csv())

# ── Apps ───────────────────────────────────────────────────────────────────
DJANGO_APPS = [
    'jazzmin',                           # DEVE vir antes de django.contrib.admin
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.sitemaps',
]

THIRD_PARTY_APPS = [
    'django_summernote',
    'django_filters',
    'django_celery_beat',
    'django_celery_results',
    'auditlog',
]

PROJECT_APPS = [
    '{projeto}.core',
    '{projeto}.pages',
    '{projeto}.contacts',
    '{projeto}.dashboard',
    # opcionais — descomentar conforme módulos solicitados
    # '{projeto}.blog',
    # '{projeto}.gallery',
    # '{projeto}.testimonials',
]

INSTALLED_APPS = DJANGO_APPS + THIRD_PARTY_APPS + PROJECT_APPS

if DEBUG:
    INSTALLED_APPS += ['debug_toolbar', 'django_extensions']

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'auditlog.middleware.AuditlogMiddleware',              # registra usuário nas entradas de log
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

if DEBUG:
    MIDDLEWARE.insert(0, 'debug_toolbar.middleware.DebugToolbarMiddleware')

ROOT_URLCONF = '{projeto}.urls'

# APP_DIRS=True faz o Django procurar templates em {app}/templates/ automaticamente
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
                '{projeto}.core.context_processors.site_settings',
                '{projeto}.core.context_processors.social_links',
                '{projeto}.pages.context_processors.seo_defaults',
            ],
        },
    },
]

WSGI_APPLICATION = '{projeto}.wsgi.application'

# ── Banco de dados ─────────────────────────────────────────────────────────
DATABASES = {
    'default': dj_database_url.config(
        default=config('DATABASE_URL'),
        conn_max_age=600,
    )
}

# ── Cache (Redis) ──────────────────────────────────────────────────────────
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': config('REDIS_URL', default='redis://redis:6379/1'),
        'OPTIONS': {'CLIENT_CLASS': 'django_redis.client.DefaultClient'},
    }
}

# ── Celery ─────────────────────────────────────────────────────────────────
CELERY_BROKER_URL = config('REDIS_URL', default='redis://redis:6379/0')
CELERY_RESULT_BACKEND = config('CELERY_RESULT_BACKEND', default='django-db')
CELERY_BEAT_SCHEDULER = config(
    'CELERY_BEAT_SCHEDULER',
    default='django_celery_beat.schedulers:DatabaseScheduler',
)
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'

# ── Static & Media ─────────────────────────────────────────────────────────
# Cada app serve seus próprios arquivos estáticos em {app}/static/{app}/
# Não existe pasta static/ na raiz do projeto
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'

MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'

# ── Email ──────────────────────────────────────────────────────────────────
EMAIL_BACKEND = config('EMAIL_BACKEND', default='django.core.mail.backends.console.EmailBackend')
EMAIL_HOST = config('EMAIL_HOST', default='')
EMAIL_PORT = config('EMAIL_PORT', default=587, cast=int)
EMAIL_USE_TLS = config('EMAIL_USE_TLS', default=True, cast=bool)
EMAIL_HOST_USER = config('EMAIL_HOST_USER', default='')
EMAIL_HOST_PASSWORD = config('EMAIL_HOST_PASSWORD', default='')
DEFAULT_FROM_EMAIL = config('DEFAULT_FROM_EMAIL', default='noreply@example.com')
CONTACT_EMAIL = config('CONTACT_EMAIL', default='')

# ── Segurança ─────────────────────────────────────────────────────────────
SECURE_HSTS_SECONDS = config('SECURE_HSTS_SECONDS', default=0, cast=int)
SECURE_HSTS_INCLUDE_SUBDOMAINS = config('SECURE_HSTS_INCLUDE_SUBDOMAINS', default=not DEBUG, cast=bool)
SECURE_HSTS_PRELOAD = config('SECURE_HSTS_PRELOAD', default=False, cast=bool)
SECURE_SSL_REDIRECT = config('SECURE_SSL_REDIRECT', default=not DEBUG, cast=bool)
SECURE_BROWSER_XSS_FILTER = config('SECURE_BROWSER_XSS_FILTER', default=True, cast=bool)
SECURE_CONTENT_TYPE_NOSNIFF = config('SECURE_CONTENT_TYPE_NOSNIFF', default=True, cast=bool)
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

SESSION_COOKIE_SECURE = config('SESSION_COOKIE_SECURE', default=not DEBUG, cast=bool)
SESSION_COOKIE_HTTPONLY = config('SESSION_COOKIE_HTTPONLY', default=True, cast=bool)
SESSION_COOKIE_SAMESITE = config('SESSION_COOKIE_SAMESITE', default='Lax')

CSRF_COOKIE_SECURE = config('CSRF_COOKIE_SECURE', default=not DEBUG, cast=bool)
CSRF_COOKIE_HTTPONLY = config('CSRF_COOKIE_HTTPONLY', default=True, cast=bool)
CSRF_COOKIE_SAMESITE = config('CSRF_COOKIE_SAMESITE', default='Lax')

X_FRAME_OPTIONS = config('X_FRAME_OPTIONS', default='SAMEORIGIN')

# ── Internacionalização ────────────────────────────────────────────────────
LANGUAGE_CODE = config('LANGUAGE_CODE', default='pt-br')
TIME_ZONE = config('TIME_ZONE', default='America/Sao_Paulo')
USE_I18N = config('USE_I18N', default=True, cast=bool)
USE_TZ = config('USE_TZ', default=True, cast=bool)
LOCALE_PATHS = [BASE_DIR / 'locale']

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

# ── Site ───────────────────────────────────────────────────────────────────
SITE_NAME = config('SITE_NAME', default='{projeto}')
SITE_URL = config('SITE_URL', default='http://localhost:8000')
GTM_ID = config('GTM_ID', default='')

# ── Cloudflare Turnstile ──────────────────────────────────────────────────
TURNSTILE_SITE_KEY = config('TURNSTILE_SITE_KEY', default='')
TURNSTILE_SECRET_KEY = config('TURNSTILE_SECRET_KEY', default='')

# ── Sentry ────────────────────────────────────────────────────────────────
SENTRY_DSN = config('SENTRY_DSN', default='')
if SENTRY_DSN:
    sentry_sdk.init(
        dsn=SENTRY_DSN,
        traces_sample_rate=0.1,
        send_default_pii=False,
        environment='production' if not DEBUG else 'development',
    )

if DEBUG:
    INTERNAL_IPS = ['127.0.0.1']
```

> **Atenção:** todo `config()` fica **exclusivamente** no `settings.py`.
> Outros módulos (views, tasks, forms) importam via `from django.conf import settings` — nunca chamam `config()` diretamente.

---

## .env.example

```ini
# ── Django ────────────────────────────────────────────────
SECRET_KEY=troque-por-uma-chave-segura-gerada-com-django
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# ── Banco de dados ────────────────────────────────────────
DATABASE_URL=postgres://projeto_user:senha_forte@db:5432/projeto_db

# Usadas pelo serviço postgres no docker-compose
POSTGRES_DB=projeto_db
POSTGRES_USER=projeto_user
POSTGRES_PASSWORD=senha_forte

# ── Redis / Celery ────────────────────────────────────────
REDIS_URL=redis://redis:6379/0
# CELERY_RESULT_BACKEND=django-db

# ── Email ─────────────────────────────────────────────────
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
DEFAULT_FROM_EMAIL=noreply@seudominio.com.br
CONTACT_EMAIL=contato@seudominio.com.br

# ── Internacionalização ───────────────────────────────────
LANGUAGE_CODE=pt-br
TIME_ZONE=America/Sao_Paulo

# ── Site ──────────────────────────────────────────────────
SITE_NAME=Nome do Projeto
SITE_URL=https://seudominio.com.br

# ── Google Tag Manager (opcional) ─────────────────────────
GTM_ID=

# ── Cloudflare Turnstile ──────────────────────────────────
TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=

# ── Sentry (opcional) ─────────────────────────────────────
SENTRY_DSN=

# ── AWS (backup S3) ──────────────────────────────────────
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BACKUP_BUCKET=nome-do-bucket

# ── Segurança (ativar em produção) ────────────────────────
# SECURE_HSTS_SECONDS=31536000
# SECURE_HSTS_INCLUDE_SUBDOMAINS=True
# SECURE_SSL_REDIRECT=True
# SESSION_COOKIE_SECURE=True
# CSRF_COOKIE_SECURE=True
```

---

## Jazzmin — configuração recomendada (adicionar ao final de settings.py)

```python
JAZZMIN_SETTINGS = {
    "site_title": f"{SITE_NAME} Admin",
    "site_header": SITE_NAME,
    "site_brand": SITE_NAME,
    "site_logo": "images/logo.png",
    "login_logo": "images/logo.png",
    "welcome_sign": "Bem-vindo ao painel administrativo",
    "copyright": SITE_NAME,
    "topmenu_links": [
        {"name": "Ver site", "url": "/", "new_window": True},
        {"name": "Painel do cliente", "url": "/painel/", "new_window": True},
    ],
    "show_sidebar": True,
    "navigation_expanded": True,
    "icons": {
        "pages.SEOPage": "fas fa-search",
        "contacts.Lead": "fas fa-envelope",
        "blog.Post": "fas fa-pen",
        "gallery.Album": "fas fa-images",
        "testimonials.Testimonial": "fas fa-star",
    },
    "order_with_respect_to": ["pages", "contacts", "blog", "gallery", "testimonials"],
    "changeform_format": "horizontal_tabs",
}

JAZZMIN_UI_TWEAKS = {
    "navbar_fixed": True,
    "sidebar_fixed": True,
    "sidebar": "sidebar-dark-primary",
    "navbar": "navbar-dark",
    "accent": "accent-primary",
}
```

---

## Makefile

```makefile
.PHONY: help dev dev-build prod prod-build migrate migrations superuser shell logs backup lint test

help:
	@echo "Comandos disponíveis:"
	@echo "  make dev          — Sobe ambiente de desenvolvimento"
	@echo "  make dev-build    — Rebuilda e sobe desenvolvimento"
	@echo "  make prod         — Sobe produção em background"
	@echo "  make prod-build   — Rebuilda e sobe produção"
	@echo "  make migrate      — Roda migrations"
	@echo "  make migrations   — Cria novas migrations"
	@echo "  make superuser    — Cria superusuário"
	@echo "  make shell        — Abre shell do Django"
	@echo "  make logs         — Acompanha logs de produção"
	@echo "  make backup       — Faz backup do banco de produção"
	@echo "  make lint         — Roda ruff"
	@echo "  make test         — Roda testes"

dev:
	docker compose -f docker-compose.dev.yml up

dev-build:
	docker compose -f docker-compose.dev.yml up --build

prod:
	docker compose up -d

prod-build:
	docker compose up -d --build

migrate:
	docker compose -f docker-compose.dev.yml run --rm web python manage.py migrate

migrations:
	docker compose -f docker-compose.dev.yml run --rm web python manage.py makemigrations

superuser:
	docker compose -f docker-compose.dev.yml run --rm web python manage.py createsuperuser

shell:
	docker compose -f docker-compose.dev.yml run --rm web python manage.py shell_plus

collectstatic:
	docker compose run --rm web python manage.py collectstatic --noinput

logs:
	docker compose logs -f web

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

lint:
	ruff check .

test:
	docker compose -f docker-compose.dev.yml run --rm web python manage.py test --no-migrations
```

---

## .gitignore

Usar o `.gitignore` padrão oficial do GitHub para Python:
https://github.com/github/gitignore/blob/main/Python.gitignore

Adicionar ao final as entradas específicas do projeto:

```gitignore
# Projeto
.env
media/
staticfiles/
*.sql

# Node (projetos React)
frontend/node_modules/
frontend/dist/
frontend/.env
```

---

## core/models.py — AbstractBaseModel (obrigatório em todos os models)

```python
import uuid
from django.db import models
from django.utils.translation import gettext_lazy as _


class AbstractBaseModel(models.Model):
    uuid = models.UUIDField(
        verbose_name=_('uuid'),
        default=uuid.uuid4,
        editable=False,
        unique=True,
        db_index=True,
    )
    created_at = models.DateTimeField(verbose_name=_('created at'), auto_now_add=True)
    updated_at = models.DateTimeField(verbose_name=_('updated at'), auto_now=True)

    class Meta:
        abstract = True
```

**Uso em todos os models de domínio:**

```python
from {projeto}.core.models import AbstractBaseModel

class Post(AbstractBaseModel):
    title = models.CharField(max_length=255)
    slug = models.SlugField(unique=True)
    ...

    def get_absolute_url(self):
        from django.urls import reverse
        return reverse('blog:post_detail', kwargs={'slug': self.slug})
```

**Regra:** nunca herdar de `models.Model` diretamente nos models de domínio — sempre de `AbstractBaseModel`.

---

## Auditlog — configuração

O `django-auditlog` já está no middleware (`AuditlogMiddleware`).
Registrar os models que devem ser auditados no `admin.py` ou `apps.py` de cada app:

```python
# {projeto}/pages/apps.py
from django.apps import AppConfig, apps


class PagesConfig(AppConfig):
    name = '{projeto}.pages'

    def ready(self):
        from auditlog.registry import auditlog

        SEOPage = apps.get_model('{projeto}.pages', 'SEOPage')
        Section = apps.get_model('{projeto}.pages', 'Section')
        auditlog.register(SEOPage)
        auditlog.register(Section)
```

Adicionar `AuditlogHistoryField` nos models que precisam de histórico visível no admin:

```python
from auditlog.models import AuditlogHistoryField

class Lead(AbstractBaseModel):
    history = AuditlogHistoryField()
    ...
```

---
