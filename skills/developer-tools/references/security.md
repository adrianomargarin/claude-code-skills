# Referência: Segurança e Monitoramento

## Configurações de segurança no settings.py (tudo via decouple)

Adicionar ao final do `settings.py`. Todos os valores têm defaults seguros para produção.

```python
# ── Segurança Django ───────────────────────────────────────────────────────
SECURE_HSTS_SECONDS = config('SECURE_HSTS_SECONDS', default=31536000, cast=int)
SECURE_HSTS_INCLUDE_SUBDOMAINS = config('SECURE_HSTS_INCLUDE_SUBDOMAINS', default=True, cast=bool)
SECURE_HSTS_PRELOAD = config('SECURE_HSTS_PRELOAD', default=True, cast=bool)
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

# ── Django Axes ────────────────────────────────────────────────────────────
AXES_FAILURE_LIMIT = config('AXES_FAILURE_LIMIT', default=5, cast=int)
AXES_COOLOFF_TIME = config('AXES_COOLOFF_TIME', default=1, cast=int)   # horas
AXES_LOCKOUT_TEMPLATE = 'lockout.html'
AXES_RESET_ON_SUCCESS = config('AXES_RESET_ON_SUCCESS', default=True, cast=bool)
AXES_ENABLE_ADMIN = config('AXES_ENABLE_ADMIN', default=True, cast=bool)
AXES_IPWARE_PROXY_COUNT = config('AXES_IPWARE_PROXY_COUNT', default=1, cast=int)
AXES_IPWARE_META_PRECEDENCE_ORDER = [
    'HTTP_X_FORWARDED_FOR',
    'REMOTE_ADDR',
]
```

`.env.example` — adicionar:
```ini
# ── Segurança (defaults já são seguros para prod) ─────────────────────────
# SECURE_HSTS_SECONDS=31536000
# SECURE_SSL_REDIRECT=True
# SESSION_COOKIE_SECURE=True
# CSRF_COOKIE_SECURE=True

# ── Django Axes ───────────────────────────────────────────────────────────
AXES_FAILURE_LIMIT=5
AXES_COOLOFF_TIME=1
```

---

## INSTALLED_APPS e MIDDLEWARE para axes

Em `settings.py`:

```python
INSTALLED_APPS = [
    ...
    'axes',
    ...
]

AUTHENTICATION_BACKENDS = [
    'axes.backends.AxesStandaloneBackend',
    'django.contrib.auth.backends.ModelBackend',
]

MIDDLEWARE = [
    ...
    'axes.middleware.AxesMiddleware',   # após AuthenticationMiddleware
    ...
]
```

---

## Compressão de imagens (WebP automático)

`{projeto}/core/utils.py`:

```python
import io
from PIL import Image
from django.core.files.base import ContentFile


def convert_to_webp(image_field, quality=85):
    """Converter ImageField para WebP. Chamar no save() dos models."""
    img = Image.open(image_field)
    img = img.convert('RGBA' if img.mode in ('RGBA', 'P') else 'RGB')

    output = io.BytesIO()
    img.save(output, format='WEBP', quality=quality)
    output.seek(0)

    filename = image_field.name.rsplit('.', 1)[0] + '.webp'
    return ContentFile(output.read(), name=filename)


class WebPImageMixin:
    """Mixin para conversão automática de imagens para WebP no save()."""
    webp_fields: list[str] = []

    def save(self, *args, **kwargs):
        for field_name in self.webp_fields:
            field = getattr(self, field_name)
            if field and not str(field.name).endswith('.webp'):
                setattr(self, field_name, convert_to_webp(field))
        super().save(*args, **kwargs)
```

---

## Sentry

```python
# settings.py (já incluído no template principal)
import sentry_sdk

SENTRY_DSN = config('SENTRY_DSN', default='')
if SENTRY_DSN:
    sentry_sdk.init(
        dsn=SENTRY_DSN,
        traces_sample_rate=config('SENTRY_TRACES_SAMPLE_RATE', default=0.1, cast=float),
        send_default_pii=False,
        environment='production' if not DEBUG else 'development',
    )
```

---

## Django Debug Toolbar + Extensions (apenas dev)

```python
# settings.py — já condicionado por DEBUG
if DEBUG:
    INSTALLED_APPS += ['debug_toolbar', 'django_extensions']
    MIDDLEWARE.insert(0, 'debug_toolbar.middleware.DebugToolbarMiddleware')
    INTERNAL_IPS = ['127.0.0.1']
```

`{projeto}/urls.py`:
```python
from django.conf import settings

if settings.DEBUG:
    import debug_toolbar
    urlpatterns = [
        path('__debug__/', include(debug_toolbar.urls)),
    ] + urlpatterns
```

---

## Checklist de secrets

- [ ] `SECRET_KEY` gerada com `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"`
- [ ] `.env` no `.gitignore`
- [ ] `DEBUG=False` em produção
- [ ] `ALLOWED_HOSTS` explicitamente definido (sem `*`)
- [ ] Postgres com usuário dedicado (não `postgres`)
- [ ] Credenciais AWS apenas no `.env`, nunca no código
