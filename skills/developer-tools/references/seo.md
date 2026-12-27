# Referência: SEO Técnico Completo

## Model SEOPage (apps/pages/models.py)

```python
from django.db import models
from django.contrib.contenttypes.fields import GenericForeignKey
from django.contrib.contenttypes.models import ContentType

class SEOPage(models.Model):
    """
    Configuração SEO por página. Pode ser vinculada a qualquer model
    ou representar uma URL estática.
    """
    SCHEMA_CHOICES = [
        ('Organization', 'Organização'),
        ('LocalBusiness', 'Negócio Local'),
        ('WebPage', 'Página Web'),
        ('Article', 'Artigo'),
        ('Product', 'Produto'),
        ('Service', 'Serviço'),
        ('FAQPage', 'FAQ'),
    ]

    # Identificação da página
    slug = models.SlugField(unique=True, help_text="Identificador único (ex: home, sobre, contato)")
    page_label = models.CharField(max_length=100, help_text="Nome legível (ex: Página Inicial)")

    # Básico
    title = models.CharField(max_length=70, help_text="Máx. 60-70 caracteres. Inclui o nome do site.")
    meta_description = models.CharField(max_length=160, help_text="Máx. 155-160 caracteres.")
    canonical_url = models.URLField(blank=True, help_text="Deixe em branco para usar a URL atual")
    noindex = models.BooleanField(default=False, help_text="Marque para impedir indexação desta página")

    # Open Graph / Redes Sociais
    og_title = models.CharField(max_length=95, blank=True, help_text="Padrão: mesmo que title")
    og_description = models.CharField(max_length=200, blank=True, help_text="Padrão: mesmo que meta_description")
    og_image = models.ImageField(upload_to='seo/og/', blank=True, help_text="Recomendado: 1200x630px")
    og_type = models.CharField(max_length=50, default='website')

    # Twitter Card
    twitter_card = models.CharField(
        max_length=20,
        choices=[('summary', 'Summary'), ('summary_large_image', 'Summary Large Image')],
        default='summary_large_image'
    )

    # Schema.org
    schema_type = models.CharField(max_length=50, choices=SCHEMA_CHOICES, default='WebPage')
    schema_extra = models.JSONField(
        blank=True, null=True,
        help_text="Propriedades adicionais do Schema.org em JSON"
    )

    # Google Analytics / GTM (override por página)
    gtm_id_override = models.CharField(max_length=20, blank=True, help_text="Deixe em branco para usar o GTM global")

    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        verbose_name = 'Configuração SEO'
        verbose_name_plural = 'Configurações SEO'
        ordering = ['page_label']

    def __str__(self):
        return self.page_label

    def get_og_title(self):
        return self.og_title or self.title

    def get_og_description(self):
        return self.og_description or self.meta_description
```

---

## Template base com todos os meta tags

`templates/base.html`:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    {% block seo %}
    {% if seo %}
        <title>{{ seo.title }}</title>
        <meta name="description" content="{{ seo.meta_description }}">
        {% if seo.noindex %}<meta name="robots" content="noindex, nofollow">{% endif %}
        {% if seo.canonical_url %}<link rel="canonical" href="{{ seo.canonical_url }}">{% endif %}

        {# Open Graph #}
        <meta property="og:title" content="{{ seo.get_og_title }}">
        <meta property="og:description" content="{{ seo.get_og_description }}">
        <meta property="og:type" content="{{ seo.og_type }}">
        <meta property="og:url" content="{{ request.build_absolute_uri }}">
        {% if seo.og_image %}<meta property="og:image" content="{{ request.scheme }}://{{ request.get_host }}{{ seo.og_image.url }}">{% endif %}
        <meta property="og:locale" content="pt_BR">
        <meta property="og:site_name" content="{{ SITE_NAME }}">

        {# Twitter Card #}
        <meta name="twitter:card" content="{{ seo.twitter_card }}">
        <meta name="twitter:title" content="{{ seo.get_og_title }}">
        <meta name="twitter:description" content="{{ seo.get_og_description }}">
        {% if seo.og_image %}<meta name="twitter:image" content="{{ request.scheme }}://{{ request.get_host }}{{ seo.og_image.url }}">{% endif %}

        {# Schema.org JSON-LD #}
        <script type="application/ld+json">
        {
            "@context": "https://schema.org",
            "@type": "{{ seo.schema_type }}",
            "name": "{{ seo.title }}",
            "description": "{{ seo.meta_description }}",
            "url": "{{ request.build_absolute_uri }}"
            {% if seo.schema_extra %}, {{ seo.schema_extra|safe }}{% endif %}
        }
        </script>
    {% endif %}
    {% endblock %}

    {# Google Tag Manager #}
    {% if GTM_ID %}
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','{{ GTM_ID }}');</script>
    {% endif %}

    {% compress css %}
    <link rel="stylesheet" href="{% static 'css/main.css' %}">
    {% endcompress %}
</head>
<body>
    {# GTM noscript #}
    {% if GTM_ID %}
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id={{ GTM_ID }}"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    {% endif %}

    {% block content %}{% endblock %}

    {% compress js %}
    <script src="{% static 'js/main.js' %}"></script>
    {% endcompress %}
</body>
</html>
```

---

## Sitemap (apps/pages/sitemaps.py)

```python
from django.contrib.sitemaps import Sitemap
from django.urls import reverse
from .models import SEOPage

class StaticViewSitemap(Sitemap):
    priority = 0.5
    changefreq = 'weekly'
    protocol = 'https'

    def items(self):
        return ['home', 'sobre', 'contato']  # names das URLs

    def location(self, item):
        return reverse(item)


class PageSitemap(Sitemap):
    changefreq = 'weekly'
    protocol = 'https'

    def items(self):
        return SEOPage.objects.filter(noindex=False)

    def lastmod(self, obj):
        return obj.updated_at

    def priority(self, obj):
        if obj.slug == 'home':
            return 1.0
        return 0.7
```

`config/urls.py`:
```python
from django.contrib.sitemaps.views import sitemap
from apps.pages.sitemaps import StaticViewSitemap, PageSitemap

sitemaps = {
    'static': StaticViewSitemap,
    'pages': PageSitemap,
}

urlpatterns = [
    ...
    path('sitemap.xml', sitemap, {'sitemaps': sitemaps}, name='django.contrib.sitemaps.views.sitemap'),
    path('robots.txt', views.robots_txt, name='robots_txt'),
]
```

---

## robots.txt via view Django

```python
from django.http import HttpResponse
from django.conf import settings

def robots_txt(request):
    lines = [
        "User-agent: *",
        "Disallow: /admin/",
        "Disallow: /painel/",
        f"Sitemap: {settings.SITE_URL}/sitemap.xml",
    ]
    return HttpResponse("\n".join(lines), content_type="text/plain")
```

---

## Context processor para injetar SEO nas views

`{projeto}/pages/context_processors.py`:
```python
from django.apps import apps
from django.conf import settings


def seo_defaults(request):
    slug = request.resolver_match.url_name if request.resolver_match else 'home'
    SEOPage = apps.get_model('{projeto}.pages', 'SEOPage')
    seo = SEOPage.objects.filter(slug=slug).first()
    return {
        'seo': seo,
        'GTM_ID': getattr(settings, 'GTM_ID', ''),
        'SITE_NAME': getattr(settings, 'SITE_NAME', ''),
        'SITE_URL': getattr(settings, 'SITE_URL', ''),
    }
```

---

## Admin SEO com Jazzmin

```python
@admin.register(SEOPage)
class SEOPageAdmin(admin.ModelAdmin):
    list_display = ['page_label', 'slug', 'title', 'noindex', 'updated_at']
    list_editable = ['noindex']
    search_fields = ['page_label', 'title', 'meta_description']
    fieldsets = (
        ('Identificação', {'fields': ('slug', 'page_label')}),
        ('SEO Básico', {'fields': ('title', 'meta_description', 'canonical_url', 'noindex')}),
        ('Open Graph / Redes Sociais', {
            'fields': ('og_title', 'og_description', 'og_image', 'og_type', 'twitter_card'),
            'classes': ('collapse',),
        }),
        ('Schema.org', {
            'fields': ('schema_type', 'schema_extra'),
            'classes': ('collapse',),
        }),
        ('Analytics', {
            'fields': ('gtm_id_override',),
            'classes': ('collapse',),
        }),
    )
```
