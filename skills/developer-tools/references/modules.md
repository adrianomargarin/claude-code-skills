# Referência: Módulos Opcionais

Cada módulo é um app Django dentro de `{projeto}/`.
Todos os models herdam de `AbstractBaseModel` e compartilham `WebPImageMixin` de `{projeto}/core/utils.py`.
Inclua apenas os módulos solicitados pelo usuário.

---

## Módulo: Blog (`{projeto}/blog/`)

### models.py

```python
from django.db import models
from django.urls import reverse
from django.utils.text import slugify
from django.utils.translation import gettext_lazy as _

from {projeto}.core.models import AbstractBaseModel
from {projeto}.core.utils import WebPImageMixin


class Category(AbstractBaseModel):
    name = models.CharField(_('name'), max_length=100)
    slug = models.SlugField(unique=True, blank=True)

    class Meta:
        verbose_name = _('Category')
        verbose_name_plural = _('Categories')
        ordering = ['name']

    def __str__(self):
        return self.name

    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

    def get_absolute_url(self):
        return reverse('blog:category', kwargs={'slug': self.slug})


class Post(WebPImageMixin, AbstractBaseModel):
    webp_fields = ['cover_image']

    STATUS_DRAFT = 'draft'
    STATUS_PUBLISHED = 'published'
    STATUS_CHOICES = [
        (STATUS_DRAFT, _('Draft')),
        (STATUS_PUBLISHED, _('Published')),
    ]

    title = models.CharField(_('title'), max_length=255)
    slug = models.SlugField(unique=True, blank=True)
    excerpt = models.CharField(_('excerpt'), max_length=300)
    content = models.TextField(_('content'))
    cover_image = models.ImageField(upload_to='blog/covers/', blank=True)
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='posts',
    )
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default=STATUS_DRAFT)
    published_at = models.DateTimeField(blank=True, null=True)

    # SEO próprio para posts
    meta_title = models.CharField(max_length=70, blank=True)
    meta_description = models.CharField(max_length=160, blank=True)

    class Meta:
        verbose_name = _('Post')
        verbose_name_plural = _('Posts')
        ordering = ['-published_at']

    def __str__(self):
        return self.title

    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)

    def get_absolute_url(self):
        return reverse('blog:post_detail', kwargs={'slug': self.slug})
```

### apps.py

```python
from django.apps import AppConfig, apps


class BlogConfig(AppConfig):
    name = '{projeto}.blog'

    def ready(self):
        from auditlog.registry import auditlog

        Post = apps.get_model('{projeto}.blog', 'Post')
        auditlog.register(Post)
```

### Sitemap

```python
from django.contrib.sitemaps import Sitemap
from django.apps import apps


class BlogSitemap(Sitemap):
    changefreq = 'weekly'
    priority = 0.6
    protocol = 'https'

    def items(self):
        Post = apps.get_model('{projeto}.blog', 'Post')
        return Post.objects.filter(status=Post.STATUS_PUBLISHED)

    def lastmod(self, obj):
        return obj.updated_at
```

---

## Módulo: Galeria (`{projeto}/gallery/`)

### models.py

```python
from django.db import models
from django.urls import reverse
from django.utils.text import slugify
from django.utils.translation import gettext_lazy as _

from {projeto}.core.models import AbstractBaseModel
from {projeto}.core.utils import WebPImageMixin


class Album(AbstractBaseModel):
    name = models.CharField(_('name'), max_length=100)
    slug = models.SlugField(unique=True, blank=True)
    description = models.TextField(blank=True)
    order = models.PositiveIntegerField(default=0)
    active = models.BooleanField(_('active'), default=True)

    class Meta:
        verbose_name = _('Album')
        verbose_name_plural = _('Albums')
        ordering = ['order']

    def __str__(self):
        return self.name

    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

    def get_absolute_url(self):
        return reverse('gallery:album_detail', kwargs={'slug': self.slug})


class GalleryImage(WebPImageMixin, AbstractBaseModel):
    webp_fields = ['image']

    album = models.ForeignKey(Album, on_delete=models.CASCADE, related_name='images')
    image = models.ImageField(upload_to='gallery/')
    caption = models.CharField(_('caption'), max_length=200, blank=True)
    alt_text = models.CharField(_('alt text'), max_length=200, blank=True)
    order = models.PositiveIntegerField(default=0)
    active = models.BooleanField(_('active'), default=True)

    class Meta:
        verbose_name = _('Image')
        verbose_name_plural = _('Images')
        ordering = ['order']

    def __str__(self):
        return self.caption or str(self.uuid)
```

### admin.py

```python
from django.contrib import admin
from django.utils.safestring import mark_safe

from .models import Album, GalleryImage


class GalleryImageInline(admin.TabularInline):
    model = GalleryImage
    extra = 0
    fields = ['thumbnail_preview', 'image', 'caption', 'alt_text', 'order', 'active']
    readonly_fields = ['thumbnail_preview']

    def thumbnail_preview(self, obj):
        if obj.image:
            return mark_safe(f'<img src="{obj.image.url}" height="50">')
        return '-'
    thumbnail_preview.short_description = 'Preview'


@admin.register(Album)
class AlbumAdmin(admin.ModelAdmin):
    list_display = ['name', 'slug', 'order', 'active']
    list_editable = ['order', 'active']
    prepopulated_fields = {'slug': ('name',)}
    inlines = [GalleryImageInline]
```

---

## Módulo: Depoimentos (`{projeto}/testimonials/`)

### models.py

```python
from django.db import models
from django.utils.translation import gettext_lazy as _

from {projeto}.core.models import AbstractBaseModel
from {projeto}.core.utils import WebPImageMixin


class Testimonial(WebPImageMixin, AbstractBaseModel):
    webp_fields = ['photo']

    author_name = models.CharField(_('name'), max_length=100)
    author_role = models.CharField(_('role / company'), max_length=150, blank=True)
    photo = models.ImageField(upload_to='testimonials/', blank=True)
    content = models.TextField(_('testimonial'))
    rating = models.PositiveSmallIntegerField(
        _('rating'),
        choices=[(i, i) for i in range(1, 6)],
        default=5,
    )
    active = models.BooleanField(_('active'), default=True)
    featured = models.BooleanField(_('featured'), default=False)
    order = models.PositiveIntegerField(default=0)

    class Meta:
        verbose_name = _('Testimonial')
        verbose_name_plural = _('Testimonials')
        ordering = ['order', '-created_at']

    def __str__(self):
        return f"{self.author_name} — {'⭐' * self.rating}"
```

---

## Módulo: WhatsApp flutuante + Redes Sociais (`{projeto}/core/models.py`)

O `SocialLinks` é um singleton que vive no `core` — não precisa de app separado.

### models.py (adicionar em core)

```python
from django.db import models
from django.utils.translation import gettext_lazy as _

from {projeto}.core.models import AbstractBaseModel


class SocialLinks(AbstractBaseModel):
    """Singleton — apenas um registro permitido."""

    whatsapp_number = models.CharField(
        _('WhatsApp number'),
        max_length=20,
        blank=True,
        help_text=_('Apenas números com DDI. Ex: 5511999999999'),
    )
    whatsapp_message = models.CharField(
        _('default WhatsApp message'),
        max_length=200,
        blank=True,
        default='Olá! Vim pelo site e gostaria de mais informações.',
    )
    whatsapp_floating = models.BooleanField(_('show floating button'), default=True)
    instagram_url = models.URLField('Instagram', blank=True)
    facebook_url = models.URLField('Facebook', blank=True)
    linkedin_url = models.URLField('LinkedIn', blank=True)
    youtube_url = models.URLField('YouTube', blank=True)
    tiktok_url = models.URLField('TikTok', blank=True)

    class Meta:
        verbose_name = _('Social Links')
        verbose_name_plural = _('Social Links')

    def __str__(self):
        return 'Configuração de Redes Sociais'

    def save(self, *args, **kwargs):
        self.pk = 1
        super().save(*args, **kwargs)

    @classmethod
    def get_instance(cls):
        obj, _ = cls.objects.get_or_create(pk=1)
        return obj
```

### context_processors.py (adicionar em core)

```python
from django.apps import apps


def social_links(request):
    SocialLinks = apps.get_model('{projeto}.core', 'SocialLinks')
    return {'social': SocialLinks.get_instance()}
```

### Template — botão flutuante

Incluir no `base.html` antes de `</body>`:

```html
{% if social.whatsapp_number and social.whatsapp_floating %}
<a
    href="https://wa.me/{{ social.whatsapp_number }}?text={{ social.whatsapp_message|urlencode }}"
    class="whatsapp-float"
    target="_blank"
    rel="noopener noreferrer"
    aria-label="Fale conosco pelo WhatsApp"
>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="white" width="28" height="28">
        <path d="M16 0C7.163 0 0 7.163 0 16c0 2.822.736 5.472 2.027 7.77L0 32l8.437-2.01A15.93 15.93 0 0 0 16 32c8.837 0 16-7.163 16-16S24.837 0 16 0zm8.406 22.594c-.348.978-2.026 1.87-2.793 1.988-.713.11-1.613.156-2.601-.163a23.84 23.84 0 0 1-2.352-.87C13.014 22.18 10.5 19.5 9.5 17.9c-.588-.913-.763-1.663-.5-2.4.263-.738.875-1.138 1.375-1.313.5-.175.988-.088 1.338.275.35.363 1.288 1.6 1.4 1.713.113.112.188.275.025.5-.163.225-.25.35-.488.538-.237.188-.462.35-.287.663.175.312.775 1.275 1.663 2.062 1.15 1.025 2.113 1.338 2.413 1.488.3.15.475.125.65-.075.175-.2.75-.875.95-1.175.2-.3.4-.25.675-.15.275.1 1.75.825 2.05.975.3.15.5.225.575.35.075.125.075.712-.273 1.69z"/>
    </svg>
</a>
{% endif %}
```

CSS (adicionar em `static/css/main.css`):

```css
.whatsapp-float {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background-color: #25D366;
    width: 60px;
    height: 60px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
    z-index: 9999;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    text-decoration: none;
}

.whatsapp-float:hover {
    transform: scale(1.1);
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.3);
}
```

---

## Schema.org LocalBusiness (para negócios locais)

Adicionar em `SEOPage.schema_extra` via admin para a página home:

```json
{
    "telephone": "+55-11-99999-9999",
    "address": {
        "@type": "PostalAddress",
        "streetAddress": "Rua Exemplo, 123",
        "addressLocality": "São Paulo",
        "addressRegion": "SP",
        "postalCode": "01310-100",
        "addressCountry": "BR"
    },
    "openingHoursSpecification": [
        {
            "@type": "OpeningHoursSpecification",
            "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
            "opens": "09:00",
            "closes": "18:00"
        }
    ],
    "sameAs": [
        "https://instagram.com/...",
        "https://facebook.com/..."
    ]
}
```
